---
layout: post
title: "Securing a customer-facing MCP server"
date: 2026-08-11
---

*Notes from shipping the first MCP server we handed to a customer rather than
kept for ourselves.*

---

Every MCP server I had built until this one was internal. It read the whole
platform, because we own the whole platform. Scope was not a feature; it was
the absence of one.

Then a customer asked for the same thing for themselves — a connector they
could add to Claude, ask their own questions of their own phone system and
their own account with us, and stop emailing us for exports. The tools barely
changed. The threat model inverted completely.

Internally, an over-broad query returns extra data to someone already entitled
to it. Externally, the identical bug is a breach notification. Same code, same
backends, same service accounts. Different blast radius.

This is what I ended up with, including the part I am least comfortable with,
which turns out to be the most useful part to talk about.

---

## The trap: scope enforced per-tool

The obvious design is to check scope inside each tool. It works, and it decays.
Tool three is careful. Tool eleven is written six weeks later against a
backend query that already has a filter on it and *looks* scoped. Tool
nineteen is written by someone else, or by a model, from the pattern of tools
one through eighteen — including whichever one had the subtlest mistake.

The failure mode is not that anyone is careless. It is that the guarantee has
no single place to live, so it cannot be read, reviewed, or tested as one
thing. You cannot point at it. Reviewers end up auditing nineteen tools and
concluding "looks right", which is not the same as a proof.

So: **one module. Every backend query in the server passes through it.** In
mine it is 120 lines and it is the only file in the repo I would ask a
reviewer to read line by line. Everything else is plumbing.

```python
"""THE customer boundary. Every backend query in this server passes through here.

That guarantee is not spread across the tools — it lives in this one module,
so it can be read, reviewed and tested in isolation.
"""
```

The two functions it exposes:

- `require_domain(name)` — the platform tenant the caller asked for is one of
  theirs, or the call raises. No wildcard. No `reseller='*'`. No tool that
  omits the filter.
- `partner_domain()` — every billing-system query is AND-ed with a
  parent-scoped filter over the customer's account records.

Both lists are environment-driven, so granting or revoking a tenant is a
deployment-variable change rather than a code change. That matters more than it
sounds: a boundary you have to edit code to adjust is a boundary people route
around under time pressure.

---

## Put the id and the scope filter in the same query

This is the single highest-value line in the design, and it is almost invisible
in a diff.

The natural way to write a by-id read is fetch, then check:

```python
record = backend.get(record_id)          # ← the record is now in your process
if record.owner not in scope:            # ← and now you decide
    raise Denied()
```

That code is correct and I do not want it anywhere near a customer boundary.
Between line one and line two, another customer's record exists in your
process memory, in your logs if anything logs the fetch, in your traces, in
your exception handler if line two throws, and in whatever a future refactor
does with `record` before reaching the check.

Instead, the id and the scope filter go into the *same* query:

```python
rows = backend.search([("id", "=", record_id)] + scope.partner_domain())
```

An out-of-scope id now returns zero rows *from the database*. The record was
never fetched. It was never in the process at all. The difference between
"we checked and refused" and "it was never retrievable" is the difference
between a control and a guarantee — and it is the version that survives a
refactor by someone who does not know why the check was there.

---

## Refuse to guess

The customer has three tenants. An early version of `require_domain(None)`
defaulted to the first one.

Consider what that does. Someone asks "how many calls did we miss yesterday?",
the server silently picks tenant one, and returns a confident, precise,
completely wrong answer about a different part of their business. No error. No
warning. A number they will act on.

Now it raises, and names the choice:

> This account has more than one phone-system domain, so `domain` is required.
> Choose one of: …

Ambiguity resolves to a question, never to a default. The exception is a scope
of exactly one, where there is nothing to guess.

That is a correctness rule, not a security rule — but it lives in the security
module, because the security module is where the "which customer are we talking
about" question already lives. Splitting them would mean two places to be
wrong.

---

## Build the output up; never copy it down

Two ways to control what a customer sees.

**Denylist:** take the backend record, delete the fields you don't want, return
the rest.

**Allowlist:** build a new dictionary containing only the fields you name.

They look equivalent on the day you write them. They diverge the first time
someone adds a column to the backend table. With a denylist, that new column is
customer-visible immediately, silently, and nobody involved in adding it was
thinking about your MCP server. With an allowlist, the default for anything new
is hidden, and widening it is a visible edit to one file that a reviewer will
see.

Every projector in mine builds a new dict. None of them copy the source record
and delete keys.

Getting concrete about a support ticket: the customer sees the id, the title,
their own company name, the creation date, and the public conversation. What
never leaves the projector — all of which exists on the record, none of which
is theirs — is the reporter's original write-up (frequently verbatim internal
commentary), our workflow stage, which engineer owns it, which internal team,
our triage priority, our routing tags, other contacts' email addresses, and
internal activity timestamps.

That list is worth writing down explicitly in the file, because it is also the
list of things a well-meaning future change might add back "for context."

One more, easy to miss: the query and the projection are separate lists, and
they should not be identical. My invoice query *asks* for a portal access
token, because the client uses it to build a no-login payment link — and then
drops it. It is queried and never projected. If your projection is just "the
fields we asked for," you will eventually hand a bearer credential to a
language model.

---

## No write path — absent, not disabled

The package contains no mutation surface at all. Not a disabled one, not one
behind a flag. The backend clients have `read` and `count` and nothing else;
there is no POST path in the module to begin with.

A `WRITE_ENABLED=false` default is one environment variable away from being
true — and environment variables get copied between deployments by people
solving a different problem at 11pm. Code that does not exist cannot be
enabled by a config change.

---

## Test the boundary with the exposures you actually found

The leak tests are not hypotheticals. Each one corresponds to a real exposure
found while building against the live systems: a projection that let an
internal field through, a query that returned more than its caller needed.

They assert two things, and the second is the one people skip:

```python
def test_ticket_projection_drops_every_internal_field():
    out = project_ticket(FULL_TICKET)
    blob = repr(out).lower()
    for field in INTERNAL_FIELDS:
        assert field not in out
    # And the internal CONTENT is gone, not merely renamed.
    assert "escalate to john" not in blob
    assert "tier 2" not in blob
```

Checking that the *key* is absent passes trivially if someone maps
`description` to `summary`. Checking that the *content* is absent does not.

The scope tests are parameterised against the attacks I could think of:
our own tenant name, a different customer on the same platform, a near-miss on
an in-scope name, prefix games (`acmecorp2`, `acmecor`), and the wildcards
(`*`, `%`) the platform itself understands.

### Negative-control rot

Here is the one I have not seen written down anywhere, and it cost me nothing
only because I caught it by accident.

You prove a boundary works by having something *outside* it that stays outside.
Mine was a third tenant, used as the out-of-scope negative control in both the
test suite and the live smoke test.

Then the customer confirmed that tenant was in fact part of the same account,
and it was added to scope. Correctly. Deliberately.

Every test still passed. And every test still using that tenant as the negative
control was now asserting **nothing at all** — a green suite proving that an
in-scope value is in scope.

A negative control that gets promoted into scope is a test that silently stops
testing. Nothing fails. Coverage doesn't drop. The only defence I know is to
write the negative control's *identity* down next to the scope definition, so
that changing the scope forces you past the note:

```python
# NOTE: this tenant was previously the out-of-scope NEGATIVE CONTROL in the
# tests and the live smoke test. Anything still using it to prove the boundary
# holds is now asserting nothing — the current negative control is <other>.
```

If your test suite has a negative control anywhere, go and check right now
whether it is still negative.

---

## The uncomfortable part, which is the interesting part

**The backend service accounts behind all of this are fully privileged.**

The platform account can read every tenant on the switch. The billing account
can read every customer. Neither is read-only. The customer boundary is
*entirely* in the code I described above.

The orthodox position is that this is unacceptable — that you wait for
read-scoped credentials, per-customer API keys, database record rules, and only
then expose anything. I understand the argument. I also think it is why a lot of
teams have shipped nothing.

Here is the case for shipping anyway, made honestly:

Backend-enforced scope is a *better* guarantee than code-enforced scope. It is
not a *different kind* of guarantee. Both are "some layer refuses the query."
The backend version is better because it survives a bug in my layer, and
because it does not depend on every future contributor understanding the
design. That is a real and significant difference, and I am not going to
pretend otherwise.

But code-enforced scope is not *nothing*, and what makes it defensible is
structural, not aspirational:

- The boundary is **one module**, not a convention. It can be read in full in
  ten minutes.
- Out-of-scope reads return **zero rows from the database**, so there is no
  window where foreign data is in the process.
- Output is an **allowlist**, so backend drift defaults to invisible.
- There is **no write path in the package**, so the worst case is a read bug,
  not a mutation.
- The boundary has **its own test file**, with a named negative control and a
  note guarding against its promotion.

The honest accounting is this: I have replaced "the credential cannot do it"
with "the code does not do it, in one auditable place, proven by tests." That
is a downgrade. It is a *bounded* downgrade, I can describe its exact shape,
and it let a customer have the thing this quarter instead of next year.

And it is a stepping stone rather than an excuse. A read-scoped platform user
and a record-rule-limited billing user would turn every one of those code
guarantees into a backend guarantee, without changing a line of the tools.
**That work is queued, and it should land before this pattern is cloned for a
second customer** — because the risk of the pattern is not the first
deployment, where I was paying attention. It is the fifth, copied by someone
who read the tools and not the boundary.

If you are sitting on a customer-facing integration waiting for perfect
credentials: the choke point, the same-query filter, the allowlist projection,
and the absent write path get you most of the way there today, and none of them
have to be undone when the credentials arrive. They compose.

---

## What the protocols don't do for you

None of this is in MCP. MCP standardises how a model reaches a tool. It has
nothing to say about which *rows* that tool may return, or which *fields* of
those rows, or what happens when a caller supplies an id belonging to someone
else. The same gap exists in the agent-to-agent protocols: they can express
that a call happened and that it was authenticated, not that it was
*authorised to a subset of a shared dataset.*

That is not a criticism of the protocols — it is correctly outside their scope.
But it means the multi-tenant boundary is application code today, every time,
in every server. Right now everyone building one is inventing it privately, and
most are inventing the fetch-then-check version.

The next thing I want to build is that layer as a reusable piece: per-principal
scope, allowlist projections, same-query id resolution, provable absence of
write paths, and boundary tests you get for free. Every customer-facing MCP
server is going to need it, and there is currently nothing to copy.

---

*If you are building a customer-facing MCP server and want to compare notes, I
would like to hear how you handled the credential question in particular.*
