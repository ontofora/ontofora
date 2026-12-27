---
status: draft
because: [need-host-it-myself, risk-installation-leaks]
---

# The product here, an installation elsewhere

We keep what everyone gets in this repository, and what one organization runs in a private repository of its own, because only the first is the same for all.

| Here | In an installation |
| --- | --- |
| the list of repositories | the version that it runs |
| the versions that belong together, and later how to run them | its settings, and where its secrets are |
| what was agreed about the product as a whole | its servers, as OpenTofu or Ansible |
| tests of everything together | its backups |

## Alternatives

**Workspace, deployment and infrastructure apart:** split by tool. The settings of one organization would then sit beside the release that all others use.

## Consequences

Preliminary: nothing runs yet. An installation gets its repository with the first server. The list moves out once a second product shares it.
