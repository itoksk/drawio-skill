# drawio - Claude Code Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Generate [draw.io](https://www.drawio.com/) diagrams directly from Claude Code. Supports native `.drawio` files and export to **PNG**, **SVG**, and **PDF** with embedded XML (exported files remain fully editable in draw.io).

## Features

- Generate diagrams from natural language descriptions
- Native `.drawio` file output (mxGraphModel XML)
- Export to PNG, SVG, or PDF with embedded diagram XML
- Automatic file naming based on diagram content
- Cross-platform support (macOS, Linux, Windows)
- Compatible with Japanese text and Unicode content

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- [draw.io Desktop](https://github.com/jgraph/drawio-desktop/releases) installed (required for PNG/SVG/PDF export)

## Installation

Clone this repository and symlink it into your Claude Code skills directory:

```bash
git clone https://github.com/itoksk/drawio-skill.git
mkdir -p ~/.claude/skills
ln -s "$(pwd)/drawio-skill" ~/.claude/skills/drawio
```

Or, if you already have the repo somewhere:

```bash
mkdir -p ~/.claude/skills
ln -s /path/to/drawio-skill ~/.claude/skills/drawio
```

## Usage

Invoke the skill with `/drawio` followed by a description of the diagram you want:

```
/drawio create a flowchart for user registration
```

### Specify an export format

Prefix the description with a format keyword to export automatically:

| Command | Output |
|---------|--------|
| `/drawio create a flowchart` | `flowchart.drawio` |
| `/drawio png login flow` | `login-flow.drawio.png` |
| `/drawio svg ER diagram` | `er-diagram.drawio.svg` |
| `/drawio pdf architecture overview` | `architecture-overview.drawio.pdf` |

### Supported export formats

| Format | Embedded XML | Notes |
|--------|:------------:|-------|
| PNG | Yes | Viewable everywhere, editable in draw.io |
| SVG | Yes | Scalable vector, editable in draw.io |
| PDF | Yes | Print-ready, editable in draw.io |

Exported files contain the full diagram XML, so opening them in draw.io recovers the editable diagram.

## How it works

1. Claude Code generates draw.io XML in mxGraphModel format based on your description
2. The XML is written to a `.drawio` file
3. If an export format is specified, the draw.io CLI exports with `--embed-diagram` and removes the intermediate `.drawio` file
4. The result is opened automatically

## Examples

```
/drawio flowchart for CI/CD pipeline with build, test, and deploy stages
/drawio png database schema for an e-commerce app
/drawio svg sequence diagram for OAuth2 authorization code flow
/drawio pdf system architecture with load balancer, app servers, and database cluster
```

## License

[MIT](LICENSE)
