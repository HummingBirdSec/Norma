# Modifications

This repository is a modified redistribution of
[Autumn-27/norma](https://github.com/Autumn-27/norma), licensed under the
Apache License, Version 2.0. All original copyrights remain with the original
authors; see LICENSE.

- Upstream source: https://github.com/Autumn-27/norma
- Source obtained: 2026-12-08 (downloaded source archive)
- This repository: https://github.com/HummingBirdSec/Norma

## 2026-12-08 —DeepSeek standalone Search API backend
- `tool/websearch.go`: added the `deepseek-api` search backend
  (`deepseekAPIProvider`, POST https://api.deepseek.com/v1/tools/search),
  wired into `newSearchProvider`, updated the unknown-backend error message.
- `tool/websearch_test.go`: added `TestDeepSeekAPISearch`.
- `agentcore/agentcore.go`: documented the new `WebSearchBackend` value in
  `Options` comments (no behavior change).