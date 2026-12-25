# Standalone Pi skill sources

The vendored skills are snapshots of the installed copies. Git tracks changes to their `SKILL.md` files and supporting resources in `private_dot_agents/skills/`.

| Skills | Upstream | License |
| --- | --- | --- |
| `api-security-best-practices`, `clean-code`, `docker-expert` | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | [MIT](licenses/agentic-awesome-skills.txt) |
| `cloud-design-patterns` | [github/awesome-copilot](https://github.com/github/awesome-copilot) | [MIT](licenses/awesome-copilot.txt) |
| `find-skills` | [vercel-labs/skills](https://github.com/vercel-labs/skills) | [MIT](licenses/skills.txt) |
| `golang-code-style`, `golang-design-patterns` | [samber/cc-skills-golang](https://github.com/samber/cc-skills-golang) | [MIT](licenses/cc-skills-golang.txt) |
| `jira-integration` | [affaan-m/ecc](https://github.com/affaan-m/ecc) | [MIT](licenses/ecc.txt) |
| `python-design-patterns` | [wshobson/agents](https://github.com/wshobson/agents) | [MIT](licenses/agents.txt) |

The standalone `unslop` comes from `cursor/plugins` and is fetched by chezmoi at the commit and checksum in `.chezmoiexternal.toml`. It is separate from the Pi package named `unslop` in `.chezmoidata/pi.yaml`.
