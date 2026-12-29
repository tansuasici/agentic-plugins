# tansuasici Claude Code plugins

One marketplace for six discipline kits. Adding it installs nothing; you
pick the kits you want.

```
/plugin marketplace add tansuasici/agentic-plugins
```

Then install any of them:

| Kit | Install | For |
| --- | --- | --- |
| [Agentic Code Kit](https://agenticcodekit.tansuasici.com) | `/plugin install code-kit@tansuasici` | Software work: plan, confirm, implement, verify |
| [Agentic Design Kit](https://agenticdesignkit.tansuasici.com) | `/plugin install design-kit@tansuasici` | Interface work: brief, direction, build, audit |
| [Agentic Research Kit](https://agenticresearchkit.tansuasici.com) | `/plugin install research-kit@tansuasici` | Scholarly writing: evidence, draft, verify, cite |
| [Agentic Marketing Kit](https://agenticmarketingkit.tansuasici.com) | `/plugin install marketing-kit@tansuasici` | Marketing your own product: research, position, create, gate, measure |
| [Agentic Video Kit](https://agenticvideokit.tansuasici.com) | `/plugin install video-kit@tansuasici` | Editing your own video: ingest, select, cut, compose, render, QC |
| [Agentic Playbook Kit](https://agenticplaybookkit.tansuasici.com) | `/plugin install playbook-kit@tansuasici` | Team standards: process, conventions, architecture, checklists |

Each kit lives in its own repository and is also published on npm
(`npx @tansuasici/agentic-<name>-kit init`) if you'd rather copy it into a
project than run it as a plugin.

## License

MIT. Each kit carries its own license and notices.
