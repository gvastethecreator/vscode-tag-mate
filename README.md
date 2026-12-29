<div align="center">
  <a href="https://github.com/gvastethecreator/vscode-tag-mate"><img src="media/icon.png" alt="Tag Mate" width="256" /></a>

# Tag Mate

**Change, match, wrap, and remove paired HTML tags.**

[Try the interactive demo](https://tag-mate.gvaste.dev/)

<p align="center">
  <a href="https://github.com/gvastethecreator/vscode-tag-mate/releases"><img alt="Release" src="https://shieldcn.dev/github/gvastethecreator/vscode-tag-mate/release.png?size=xs&color=111111" /></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=gvastethecreator.tag-mate"><img alt="VS Code Marketplace" src="https://shieldcn.dev/badge/vscode-marketplace-abcde3.png?size=xs&logo=ri%3ATbBrandVscode&color=111111" /></a>
  <a href="LICENSE"><img alt="MIT license" src="https://shieldcn.dev/github/license/gvastethecreator/vscode-tag-mate.png?variant=secondary&color=111111&size=xs" /></a>
  <a href="https://github.com/gvastethecreator/vscode-tag-mate"><img alt="GitHub" src="https://shieldcn.dev/badge/github-111.png?size=xs&logo=github" /></a>
  <a href="https://github.com/gvastethecreator/vscode-tag-mate/actions/workflows/ci.yml"><img alt="CI status" src="https://shieldcn.dev/github/ci/gvastethecreator/vscode-tag-mate.png?workflow=ci.yml&branch=main&variant=secondary&color=111111&size=xs" /></a>
</p>
</div>

<img src="media/preview.png" alt="Tag Mate before and after renaming a paired HTML tag" width="100%" />

## Highlights

- Rename opening and closing tags together.
- Jump to or select a matching tag pair.
- Remove a wrapper without removing its content.
- Wrap one or more selections with a tag.

## Use

If a tag edit fails, use the action on the warning to jump to the opening tag or the affected cursor when available.

Open an HTML file and run a **Tag Mate** command from the Command Palette. **Change Tag** is also available from the editor context menu.

Tag Mate handles nested, custom, void, multiline, and mixed-case HTML tags. Unsafe or malformed operations stop without editing. No webview, telemetry, workspace scan, or automatic rename behavior.

More details: [parser design](docs/adr/001-html-parser-strategy.md) · [development](docs/development.md)

---

<p align="center">
  <a href="https://github.com/sponsors/gvastethecreator"><img src="https://shieldcn.dev/badge/support%20this-project.png?size=xs&amp;logo=ri%3APiHeartFill&amp;logoColor=b85a90&amp;brand=github&amp;mode=dark&color=111111"></a>
  <a href="https://github.com/gvastethecreator/vscode-tag-mate/stargazers"><img alt="GitHub stars" src="https://shieldcn.dev/github/stars/gvastethecreator/vscode-tag-mate.png?variant=secondary&color=111111&size=xs" /></a>
  <a href="https://github.com/gvastethecreator"><img src="https://shieldcn.dev/badge/follow%20me-/gvastethecreator.png?size=xs&amp;logo=github&amp;brand=github&amp;mode=dark&color=111111"></a>
  <a href="https://x.com/gvastebb"><img src="https://shieldcn.dev/x/follow/gvastebb.png?size=xs&color=111111&mode=dark"></a>
</p>
