# Changelog

## 0.3.9

- The VS Code extension now requires VS Code 1.91 or newer (previously 1.75), as required by `vscode-languageclient` 12.
- Update the language server and client libraries to `vscode-languageserver` 11 and `vscode-languageclient` 12, along with other dependency updates.
- Fix all open Dependabot security alerts (`cross-spawn`, `glob`, `minimatch`). The affected `cross-spawn` and `glob` versions were only used by development tooling and were not part of the published extension, npm package or standalone binaries.
- Pin GitHub Actions to commit SHAs.

## 0.3.8

- Fix Go to Definition for modifier names: it now resolves the modified component's type, including inherited, nested and qualified modifiers, aliases and instance redeclarations, instead of falling back to unrelated declarations with the same name. Unsaved edits are taken into account.
- Run the OMEdit GUI navigation tests against the server under review in CI, alongside the existing OMEdit Qt client compatibility job.
- Releases are now started manually from the **Release** GitHub Actions workflow instead of by pushing a tag. See "Releasing" in the README.
- Update root development dependencies while keeping TypeScript on 6.0.x, which typescript-eslint supports.

## 0.3.7

- Add Go to Type Definition: from a component such as `FirstOrder filter;`, invoking it on `filter` opens `FirstOrder`. Built-in types such as `Real` have no source destination.
- Add Go to Implementation, which uses the same targets as Go to Definition, including model and function bodies. It does not list concrete subclasses of partial classes.
- Update `vscode-languageserver` and `vscode-languageclient` to 10.1.2, and `brace-expansion` to 5.0.12.

## 0.3.6

- Add document and range formatting, with optional formatting of embedded HTML/XML documentation.
- Add opt-in syntax diagnostics, completion and document highlights. These features are off by default and can be enabled without restarting the server.
- Add semantic highlighting for locally resolved classes/types and matching `end` names. Colors follow the editor theme.
- Add MSL grammar sanity checks and an OMEdit Qt client compatibility job covering initialization, hover, cross-file definitions and unsaved edits. Release publication requires these checks to pass.
- Strip Linux standalone binaries to reduce their size.
- Refresh installation and client configuration documentation, and exclude test/build leftovers from published packages.

These features use tree-sitter and local symbol resolution; they do not provide compiler-level type checking or complete inherited/imported symbol resolution. See the README for each feature's scope and settings.
