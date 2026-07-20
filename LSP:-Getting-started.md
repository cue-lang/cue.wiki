The `cue` command has a built-in language server that clients can access using LSP - the Language Server Protocol. Language servers provide language-specific support for editors.

The earliest version of CUE that has a language server is v0.15.0-alpha.1.

## Editor configuration

Guidance for every possible editor is beyond our means. In general, you need to:
1. Install the `cue` binary and make sure it's available on your `PATH`. v0.15.0-alpha.1 is the earliest version of CUE that has a language server.
1. Your editor should be configured to use the command `cue lsp serve` to start the language server for `.cue` files.
1. Optionally, you can also configure your editor to use the CUE LSP for `.json` and `.yaml` files. This will mean that when you use the [`@embed` attribute](https://cuelang.org/docs/reference/command/cue-help-embed/) the CUE LSP will provide most of the normal LSP features as if the embedded file is an imported `.cue` file.

### VSCode

The official CUE extension is available on the [VSCode Marketplace](https://marketplace.visualstudio.com/items?itemName=cuelangorg.vscode-cue) and [OpenVSX](https://open-vsx.org/extension/cuelangorg/vscode-cue). If `cue` is installed on your machine, the extension should find it and enable the language server automatically.

### Intellij

Our CUE plugin is [available on the marketplace](https://plugins.jetbrains.com/plugin/16126-cue). Language server support is not yet available for this extension (work in progress), but the LSP4IJ plugin can be used, for example.

### Emacs

The `lsp-mode` package works with CUE's language server. Something like this should work:
```elisp
(use-package lsp-mode
  :commands (lsp lsp-deferred)
  :init
  (with-eval-after-load 'lsp-mode
	(add-to-list 'lsp-language-id-configuration '(cue-mode . "cue"))
	(lsp-register-client (make-lsp-client
                      :new-connection (lsp-stdio-connection (list "cue" "lsp" "serve"))
                      :activation-fn (lsp-activate-on "cue")
                      :server-id 'cuelsp))
  )
  :hook ((cue-mode . lsp-deferred))
)

(use-package cue-mode)
```

### Helix

```toml
[language-server.cuelsp]
command = "cue"
args = ["lsp", "serve"]

[[language]]
name = "cue"
language-servers = [ "cuelsp" ]
file-types = ["cue"]
auto-format = true
comment-token = "//"
indent = { tab-width = 3, unit = "\t" }
```
### Neovim

Tested with Neovim v0.11.x. Install [`nvim-lspconfig`](https://github.com/neovim/nvim-lspconfig) via :

```
git clone https://github.com/neovim/nvim-lspconfig ~/.config/nvim/pack/nvim/start/nvim-lspconfig
```

or via a 3rd-party plugin manager. 

Then use something like this minimal `~/.config/nvim/init.lua`:

```lua
vim.cmd([[syntax on]])
vim.cmd([[filetype plugin indent on]])

-- Enable the CUE language server
vim.lsp.enable("cue")

-- Go-to-definition on Ctrl-]
vim.keymap.set("n", "<C-]>", vim.lsp.buf.definition, { desc = "LSP Definition" })

-- Hover on Ctrl-h
vim.keymap.set("n", "<C-h>", vim.lsp.buf.hover, { desc = "LSP Hover" })

-- Optional: set trace level logging (logs at ~/.local/state/nvim/lsp.log)
vim.lsp.set_log_level('trace')

-- Optional: format on save
vim.api.nvim_create_autocmd("BufWritePre", {
  pattern = "*.cue",
  callback = function()
    vim.lsp.buf.format({ async = false })
  end,
})
```

### vim-lsp

Add to your `~/.vim/after/plugin/vim-lsp.vim`

```vim
if executable('cue')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'cue lsp',
        \ 'cmd': {server_info->['cue', 'lsp', 'serve']},
        \ 'allowlist': ['cue'],
        \ })
endif
```

### Nova

A community-supported extension [is available](https://extensions.panic.com/extensions/net.mxey/net.mxey.CUE/)

### Advanced

The foundation of CUE's language server is based on Go's `gopls` LSP server. As such, it supports the same `remote` mode of operation. This means you can configure it to listen on a socket (e.g. `cue lsp serve --listen='unix;/run/user/1000/cuelsp/cuelsp'`) and then configure your editor to connect to that socket (e.g. `cue lsp --remote='unix;/run/user/1000/cuelsp/cuelsp'`)

## Supported features

The language server understands CUE [modules](https://cuelang.org/docs/reference/modules/) and packages: files belonging to the same package are analyzed together, so the features below work across all the files of a package, and across imports of other packages. Multiple workspace folders are supported, and modules are discovered anywhere within them. Files that cannot be placed in any package - for example because they have no package declaration, or no `cue.mod/module.cue` file can be found in any ancestor directory - are treated as "standalone" files, and the same features are provided on a single-file basis.

As of CUE v0.17.0, the CUE language server supports:

### Diagnostics

Errors are reported as you type; there is no need to save the file first. To avoid flickering messages while you're in the middle of typing, new diagnostics are published only after a short period of quiet. The errors reported are those found when loading and parsing files: syntax errors, and errors in the use of `@embed` attributes (for example, a malformed attribute, or an embedded file that cannot be loaded).

Note that because the language server does not perform full evaluation (see [Limitations](#limitations) below), it does not report the errors that `cue vet` or `cue export` would find, such as conflicting values or failed constraints.

### Goto-definition

There are two modes for this. Firstly, from a value, goto-definition will take you to all the places where that value is defined. For example:

```cue
num: int
num: > 6
num: 17
out: 3 + num
```

If you place your cursor on the `num` in the last line, and goto-definition, then you will be shown all 3 definitions of `num` on the previous lines.

The other mode is to place your cursor on a field name itself:

```cue
#Schema: {
	name!: string
	age!:  int
}
data: #Schema
data: age: 0
```

If you place your cursor on the `age` field in the last line, and goto-definition, then you will be taken to the definition of `age` within the `#Schema` struct.

Goto-definition works across the files of a package, across packages within the same module, and into packages imported from other modules, including dependencies fetched from a registry.

### Completion

Completions are provided both for field names and for values.

```cue
num: int
num: > 6
num: 17
out: 3 + n
```

As you type the `n` on the last line, `num` will be suggested.

```cue
#Schema: {
	name!: string
	age!:  int
}
data: #Schema
data: a
```

As you type the `a` on the last line, `age:` will be suggested as a field name.

Typing a `.` after an expression triggers completion of the selectors that are valid at that point, for example the fields of the struct you are indexing into, or the contents of an imported package. Field names that are not valid CUE identifiers are automatically quoted.

This will [work for embedded JSON and YAML files too](https://github.com/cue-lang/cue/wiki/LSP:-Support-for-JSON-and-YAML), which means when editing such JSON and YAML files, you'll get completions based on the schemas with which they're unified.

### Hover

Hover is used to display relevant documentation in your editor as you "hover over" (or similar) a value. This works exactly the same way as Goto-definition; it works for field values:

```cue
// num must be an int
num: int
// num must be greater than six
num: > 6
num: 17
out: 3 + num
```

Hovering over `num` on the last line will show the docs from lines 1 and 3.

It also works for fields:

```cue
#Schema: {
	// The name of the thing
	name!: string
	// The age of the thing
	age!: int
}
data: #Schema
data: age: 0
```

Hovering over `age` on the last line will show the docs for the `age` field within `#Schema`.

In CUE, documentation for a single field can come from several files (and indeed several packages). To make it clear where each piece of documentation comes from, each section of docs is followed by a link to the file and line where that comment is written.

### Find-references

Find-references is the opposite of Goto-definition. It first resolves the current symbol to its definition, and then searches for all usages of that symbol within the current module (or file if there is no module).

### Rename

Rename makes use of Find-references: it renames all the results of Find-references. The language server also supports "prepare rename", so editors that use it can highlight the symbol being renamed and pre-fill its current name before you type the new one.

### Formatting

The CUE language server can format entire files. This means you can configure your editor to "format on save" if you wish to. A file that contains syntax errors cannot be formatted; fix the reported syntax errors first. Formatting of a sub-range of a file is not currently supported.

### Document symbols

The language server reports the hierarchical outline of every file: each field, nested to match the structure of the file. Editors use this to provide outline views, breadcrumbs, and "jump to symbol in file" functionality.

### Code actions

The following code actions are available:

- **Add surrounding struct braces**: converts a field on the "shorthand" one-line form into an explicit struct. With the cursor around `b`, `a: b: c` becomes:
  ```cue
  a: {
  	b: c
  }
  ```
- **Remove surrounding struct braces**: the inverse of the above, collapsing a struct with a single field back into the one-line form.
- **Toggle surrounding struct braces**: applies whichever of the two actions above is possible at the cursor. This exists so that the add/remove cycle can be bound to a single keystroke.
- **Organize imports**: removes unused imports, and sorts the import specs lexicographically within each import declaration.

### Embedded JSON and YAML files

If you configure your editor to use the CUE LSP for `.json` and `.yaml` files (see [Editor configuration](#editor-configuration) above), then a data file which is embedded into a CUE package with the [`@embed` attribute](https://cuelang.org/docs/reference/command/cue-help-embed/) is treated much like an imported `.cue` file. For example, if your CUE code embeds and constrains a JSON file, then within that JSON file [you get completion for field names](https://github.com/cue-lang/cue/wiki/LSP:-Support-for-JSON-and-YAML) (correctly quoted for JSON), goto-definition and hover to the CUE schema that constrains it, and find-references from the CUE code into the data file. Completions for values are not offered in data files, because JSON and YAML cannot contain references.

## Limitations

### Static and partial evaluation only

The language server does not currently attempt to fully evaluate CUE; this could take a long time, and/or require additional configuration. Instead, it performs a "static analysis": analysing your code without running it. This is very similar to how type-checking is implemented in many "statically typed" languages. Although a simple unification of struct fields is performed, and attempts are made to resolve references, there is no evaluation of expressions in general. Field names are not tested against patterns, and dynamic fields are not evaluated.

Dynamic indexing with a constant will work. For example:
```cue
[8, {a: "hi"}, {a: true}][1].a
```
If you goto-definition from the final `a`, then that will jump to the `a: "hi"` field because the constant index `[1]` is understood. But if this constant index is made into a dynamic expression then the language server will not attempt to evaluate that expression. For example:

```cue
n: 1
[8, {a: "hi"}, {a: true}][n*1].a
```

The static analysis is deliberately a "may" analysis rather than a "must" analysis: where the language server cannot decide statically (for example, which branches of a disjunction survive), it offers all the candidates rather than none. This means goto-definition and completion can occasionally offer targets that full evaluation would rule out.

A consequence of static analysis is that validation errors are not reported as diagnostics: the language server tells you about syntax errors, but not about conflicting values or failed constraints. Use `cue vet` to check your configuration fully.
