# Definition of Ready & Definition of Done

This page defines the quality gates used before work begins and before work is considered complete.

---

# Definition of Ready

An issue is Ready for Development when:

* [ ] The requirement is understandable.
* [ ] The user story identifies the required outcome.
* [ ] Acceptance criteria are defined.
* [ ] Dependencies are known.
* [ ] The affected service is identified.
* [ ] The relevant REST/JMS contract is known or can be defined as part of the issue.
* [ ] Testing expectations are clear.
* [ ] No major unanswered design question blocks implementation.

---

# Definition of Done

An issue is Done when:

## Implementation

* [ ] The required behaviour is implemented.
* [ ] Code follows the project's conventions.
* [ ] Responsibilities are kept within the appropriate service/component.

## Testing

* [ ] Unit tests cover important business rules.
* [ ] Boundary cases are tested where relevant.
* [ ] Invalid input is tested.
* [ ] Integration tests exist where the issue crosses service boundaries.
* [ ] Tests pass using Maven.

## Contracts

* [ ] REST contract is updated where applicable.
* [ ] JMS contract is updated where applicable.
* [ ] Validation behaviour is documented.

## Failure Handling

* [ ] Relevant failure cases are considered.
* [ ] Invalid input does not produce invalid application state.
* [ ] Integration failures are handled appropriately.

## Documentation

* [ ] Relevant wiki documentation is updated.
* [ ] Architectural decisions are documented where necessary.
* [ ] Known limitations are recorded.

## Git

* [ ] Changes are committed.
* [ ] Commit message clearly describes the change.
* [ ] Tests are included with the functionality they protect where practical.
* [ ] No unrelated changes are included.

---

# Iteration-Level Definition of Done

An iteration is Done when:

* [ ] All committed iteration scope is complete.
* [ ] All required issues meet their individual Definition of Done.
* [ ] Automated tests pass.
* [ ] Integration behaviour is verified.
* [ ] Documentation is updated.
* [ ] The system remains runnable.
* [ ] No known critical defect blocks the next iteration.

---

# Project-Level Definition of Done

The complete project is Done when:

* [ ] Core ingestion capability is complete.
* [ ] REST integration is complete.
* [ ] ActiveMQ event-driven integration is complete.
* [ ] AlertBot is completed if included in the final scope.
* [ ] Automated tests cover critical behaviour.
* [ ] Integration flow is demonstrated.
* [ ] Service contracts are documented.
* [ ] Architecture decisions are documented.
* [ ] The repository can be built from a clean checkout.
* [ ] The final Git history demonstrates genuine incremental development.