# Contributing to 6529 Release Coordinator

Help maintainers reason about one release decision at a time. Read [the
design](docs/design.md) and [implementation progress](docs/progress.md) to distinguish
proposed behavior, sandbox evidence and product behavior.

## Contributing inference

Keep the work offline. Start with
[`apps/coordinator/test/additive-browser-admission.test.mjs`](apps/coordinator/test/additive-browser-admission.test.mjs).

### Trace a proposed browser check through admission

Choose a fictional request from the tests. Write down the expected decision and its
reason. Change one browser requirement while holding the proposed source and the other
checks fixed. Cite the rule behind the new decision.

Turn a genuine discrepancy into a focused fixture, with the original request as a
control. Use the standalone source here. Leave generated copies, real tickets, branches
and environments alone. Do not submit a release request or dispatch a workflow.

You can give an AI agent this starting prompt.

> Check whether adding a browser check changes only the intended admission decision.
> Identify the relevant source and one counterexample to try. Give me a plan, the
> expected result and what remains unverified. Use only public material. Do not post,
> push or take any live action.

## Share your work

Use a development pull request for a fix. Keep the release inbox for actual release
work. Include the revision, a small example, how you checked it and any limits. For a
larger effort, share one result before asking people or agents to divide the rest.
Review every suggestion yourself. Sign off your own commits under the [Developer
Certificate of Origin](https://developercertificate.org/). Keep private data and
security concerns out of public reports.
