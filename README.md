# swdx-mod-docs

Documentation for Sonic World DX Modding

## Requirements
- Python 3.X

## Installation
Install `mkdocs` and its dependencies using pip:


This site also uses the `mike` versioning plugin and `meta-descriptions` plugin:

```sh
pip install mike mkdocs mkdocs-material mkdocs-meta-descriptions-plugin
```

## Testing
When installed, you can view your changes as you edit via `mkdocs serve`.

## Building

`mkdocs build`

## Deployment

The published site is hosted at <https://oakwoodwolf.github.io/swdx-mod-docs/>. This repository uses [`mike`](https://github.com/jimporter/mike) to publish versioned documentation.

### Latest

```sh
mike deploy 1.2.7 latest --push
```

### Beta

```sh
mike deploy 2.0.0.Beta140 beta --push
```

To check which documentation versions and aliases are published, run `mike list`.

## Contributions
Contributions are welcome! Please help expand this to contain everything SWDX 1.2.7 has to offer.
