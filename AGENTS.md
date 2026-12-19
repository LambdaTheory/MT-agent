# MT-agent 项目入口

本仓库的主项目记忆是 [`AGENT.md`](AGENT.md)，长期决策记录在 [`docs/adr/`](docs/adr/README.md)，代码证据索引在 [`openwiki/`](openwiki/quickstart.md)。

- `MT-agent` 与 `MT-agent-pi` 是两个独立仓库，文档、ADR 和 OpenWiki 不合并、不互相复制。
- 改代码前先读 `AGENT.md` 和相关的 `docs/adr/`；高风险写操作必须保留 preview → confirmation → execute → verify → audit 路径。
- 不得在文档、Issue 或 PR 中写入 `.env`、API key、token、浏览器 profile 或真实商户敏感数据。

<!-- OPENWIKI:START -->

## OpenWiki

This repository has a generated `openwiki/` evidence index. It is optional just-in-time context, not required startup reading.

- Do not enumerate, preload, or search wikis at task start. Use retrieval when the user asks for it, when unfamiliar architecture or dependency behavior materially affects the task, or when source inspection leaves an important uncertainty. Stop once the question is grounded.
- When those conditions apply and OpenWiki retrieval tools are available, use `openwiki_search` for just-in-time context and `openwiki_read` for the relevant complete sections. If search returns `workspace_required`, ask which listed workspace to use and retry with its ID.
- Use `openwiki_list_workspaces` or `openwiki_list_wikis` when workspace membership itself needs to be discovered.
- If the retrieval tools are unavailable, read `openwiki/quickstart.md` and follow its links to the relevant pages.
- Treat source code and tests as authoritative. A brief's unknowns and review items are verification gaps, not automatic requirements.
- Prefer the narrowest quiet validation that proves the changed behavior. Preserve complete failure output.

Use the repository's documented maintenance process to refresh generated pages after source changes. Check its configuration and completed runs before relying on automatic updates. Do not hand-edit generated OpenWiki pages unless explicitly asked; prefer updating source code/docs and letting OpenWiki regenerate.

<!-- OPENWIKI:END -->
