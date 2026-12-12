# Documentation

- **[How to understand Assembly/Relay applications][applications]:** start
  with the node list and five questions that reveal an application's behavior.
- [framework.md][framework]: application composition, routing, callbacks, and the API in `nom`.
- [event_suppression.md][event-suppression]: events without a final consumer,
  consumed at relay boundaries.
- [tests.md][tests]: a learning path through the unit suites, test commands,
  and a worked application inventory.
- [kit/][kit]: the docs every Nomisma repo shares: build, conventions, recipes, new repos
  and syncing, and the agent rules. The public API in this repository uses `nom` directly, as
  described in [AGENTS.md][agents].

[applications]: assembly/understanding_applications.md
[framework]: assembly/framework.md
[event-suppression]: assembly/event_suppression.md
[tests]: assembly/tests.md
[kit]: kit/README.md
[agents]: ../AGENTS.md
