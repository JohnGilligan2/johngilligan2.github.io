---
layout: home
---

I build AI into production, and I help the people around me actually use it.

Most of my time goes to applied AI on infrastructure that already has real
users on it: about twenty MCP servers in production over a carrier switch, a
helpdesk, RMM, Microsoft 365 and a hypervisor cluster; an LLM-as-judge
evaluation stack with golden sets mined from operational history and a human
gate on anything that changes itself; and self-hosted agent runtimes, so
sessions execute inside our own network rather than someone else's.

Underneath that is twenty years of production systems: a three-datacenter ISP
backbone, hosted voice, and being the final escalation point when something
breaks in a customer's environment at two in the morning. That part is what
decides whether the AI holds up.

The thing I find most interesting is measurement. I hand-checked our LLM judge
instead of trusting it, and it agreed with human review on six verdicts out of
ten, every miss grading good work too low. Both causes turned out to be in the
rubric I had written, not in the model. Most of what I publish here comes out
of that habit: check the instrument before you believe the reading.

Code lives at [github.com/johngilligan2](https://github.com/johngilligan2),
including [mcp-telemetry-kit](https://github.com/johngilligan2/mcp-telemetry-kit),
which gives any MCP server a Grafana presence, including the context-window
cost each tool imposes on every connected client.

Writing lives below.
