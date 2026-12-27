# ontofora

An open-source tool with which anyone can become a knowledge engineer and an application developer: describe your domain and workflows, and run it as an app. It rests on open standards, RDF 1.2, SPARQL, [SHACL](https://github.com/w3c/data-shapes) and [RML](https://github.com/kg-construct) among them.

This repository brings together the repositories the product is made of.

| Repository | Is |
| --- | --- |
| `scytale` | one SHACL 1.2 engine to validate RDF, derive data, render forms and serve GraphQL |
| `edric` | one RML engine to turn data of any format into RDF |

*Planned: nothing to run yet.*

## Work on it

[meta](https://github.com/gitkb/meta) reads `.meta.yaml` and does the rest. With [mise](https://mise.jdx.dev/getting-started.html) activated in your shell:

```sh
git clone https://github.com/ontofora/ontofora.git && cd ontofora
mise trust && mise install
meta git update            # Clones the repositories.
meta git pull --ff-only    # Brings them up to date.
```

The tools we build it with are on [our organization's page](https://github.com/ontofora).
