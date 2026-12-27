# AGENTS.md

What ontofora is made of, side by side: the product as a whole, and the list of its repositories in `.meta.yaml`.

## Map

| Where | Holds |
| --- | --- |
| `docs/qms/` | what was agreed about the product as a whole, and why: `qms guide` |
| `.meta.yaml` | the repositories, each cloned into a folder here |
| `scytale/` | the SHACL engine |
| `edric/` | the RML engine |

The engines stand alone, and do not know ontofora.

## Rules

- Work on one repository from its own folder, by its own `AGENTS.md`: skills and settings load only from where a session starts.
- A change through several repositories gets a branch and a pull request in each. What others use goes first, and each has to be safe to merge alone.
- What belongs to one organization, such as a host name, a setting or a secret, never goes in here.
- `git clean -ffdx` here deletes the repositories, unpushed work included.
