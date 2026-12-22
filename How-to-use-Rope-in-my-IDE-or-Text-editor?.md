Audience: all rope users

This page documents all known first and third party projects that supports rope, links to documentation on how to use rope in that environments, what features are supported, and whether or not the project is still maintained. 

Use this page to help you decide the best option for you to integrate rope to your development environment.


## Language Server Protocol (LSP)

LSP is a cross-editor interface to add tooling support to IDE/text editors. Rope can be used with pylsp-rope with any text editors or IDE that supports LSP.

- [rope-language-server (rols)](https://codefloe.com/mcepl/rope-language-server) ([GitHub mirror](https://github.com/python-rope/rope-language-server)): a standalone language server built on Rope. It is not a plugin for `pylsp`, and pylsp plugins such as `pylsp-rope` do not work with it. It provides completion, go to definition, implementations, references, hover, signature help, symbols, renaming and Rope refactorings as code actions, plus optional autoimport. Optional plugins add linting and formatting with Pyflakes, pycodestyle, McCabe, pydocstyle, flake8, pylint, autopep8 and YAPF. Configure your editor's LSP client to launch `rols`, which communicates over stdin/stdout. Rope can only analyse libraries installed in the Python environment that runs `rols`.
  - [Set up guide](https://codefloe.com/mcepl/rope-language-server#installation): `pip install rope-language-server`
  - [Usage guide](https://codefloe.com/mcepl/rope-language-server/src/branch/main/docs/using-rope-in-editors.md)
  - [Supported features matrix](https://codefloe.com/mcepl/rope-language-server#lsp-features)

- [python-lsp-server (pylsp)](https://pypi.org/project/python-lsp-server/): a lightly maintained, community fork of `python-language-server`. Out of the box, `pylsp` supports basic renaming and code completion using Rope; but you can also install [pylsp-rope](https://github.com/python-rope/pylsp-rope) which is a first-party plugin for python-lsp-server to extend the built-in refactoring capabilities of Rope in pylsp. pylsp-rope is in early development, it does not yet support all features of Rope and do expect some bugs. If you're new to Rope, we recommend Rope using pylsp-rope as a starting point before delving into native integrations.
  - Set up guide: `pip install python-lsp-server pylsp-rope`
  - Usage guide: TODO
  - Supported features matrix: See https://github.com/python-rope/rope/wiki/Rope-in-Vim-or-Neovim

- [python-language-server (pyls)](https://github.com/palantir/python-language-server): **Deprecated and not recommended**. You should switch to `python-lsp-server` if you're still using `pyls`.


## Vim

- Using LSP. Also see [Language Server Protocol section](#language-server-protocol-lsp).
  - [Setting up LSP for Vim/Neovim](https://github.com/python-rope/rope/wiki/Rope-in-Vim-or-Neovim)

- [ropevim](https://github.com/python-rope/ropevim): reference implementation, currently the most feature complete rope plugin that can be used in vim. New users are recommended to use [pylsp-rope](https://github.com/python-rope/rope/wiki/How-to-use-Rope-in-my-IDE-or-Text-editor%3F#language-server-protocol-lsp) with your preferred Emacs LSP plugin.
  - [Set up guide](https://github.com/python-rope/ropevim#installation)
  - Usage guide: TODO
  - [Supported features matrix](https://github.com/python-rope/ropevim#keybinding)

- [python-mode](https://github.com/python-mode/python-mode): implements most of rope functionality. The UI is a bit more polished than ropevim and it already implements most of rope, but it's missing a few of the more advanced refactoring options. 
  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: TODO

- [ropify](https://github.com/niqodea/ropify): this CLI wrapper for rope's core functionality also provides ready-to-use bindings for Neovim, allowing the user to move and autoimport symbols.
  - [Set up guide](https://github.com/niqodea/ropify#getting-started-)
  - Usage guide: TODO
  - [Supported features matrix](https://github.com/niqodea/ropify#current-commands-)

## Emacs

- Using LSP. Also see [Language Server Protocol section](#language-server-protocol-lsp).
  - via [eglot](https://github.com/joaotavora/eglot)
    - [example config for python-lsp-server](https://gist.github.com/doolio/8c1768ebf33c483e6d26e5205896217f) ([discuss](https://github.com/joaotavora/eglot/discussions/1096)): *this doesn't include any specific configuration for rope or pylsp-rope*
  - via [lsp-mode](https://github.com/emacs-lsp/lsp-mode) (After installing [pylsp-rope](https://github.com/python-rope/pylsp-rope), you can call the plugin functions by running `M-x:` `lsp-execute-code-action` in emacs. It will show any plugin code actions available at the current cursor position. You can also add [this emacs package](https://github.com/sonofhypnos/pylsp-rope.el/blob/main/pylsp-rope.el) to your config for separate commands for each pylsp-rope code action.

- [ropemacs](https://github.com/python-rope/ropemacs): reference implementation, currently the most feature complete rope plugin that can be used in emacs. New users are recommended to use [pylsp-rope](https://github.com/python-rope/rope/wiki/How-to-use-Rope-in-my-IDE-or-Text-editor%3F#language-server-protocol-lsp) with your preferred Vim LSP plugin.
  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: TODO

- [elpy](https://github.com/jorgenschaefer/elpy): ...
  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: TODO

- [traad](https://github.com/abingham/traad): ...
  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: TODO

## VSCode/VSCodium

**TODO: help needed by regular users of this IDE/editor to expand on this section**

- vscode-python: vscode-python has recently removed its native rope integration in favor of LSP integration (TODO: add last supported vscode-python version that still supports native rope)
  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: TODO

- If you're a VSCode user and you know how to set up python-lsp-server with Rope in VSCode/VSCodium, please help update this documentation

## Sublime text

**TODO: help needed by regular users of this IDE/editor to expand on this section**

- [LSP-pylsp](https://github.com/sublimelsp/LSP-pylsp)
  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: TODO

- [PyRefactor](https://github.com/dnatag/PyRefactor)
  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: TODO

- [SublimeRope](https://github.com/JulianEberius/SublimeRope)
  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: TODO

- [SublimePythonIDE](https://github.com/JulianEberius/SublimePythonIDE)
  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: TODO

## Spyder

**TODO: help needed by regular users of this IDE/editor to expand on this section**

## Eric

**TODO: help needed by regular users of this IDE/editor to expand on this section**

## kakoune

**TODO: help needed by regular users of this IDE/editor to expand on this section**

- [kak-rope](https://pypi.org/project/kak-rope/)
  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: TODO

## Lapce

**TODO: help needed by regular users of this IDE/editor to expand on this section**

- [lapce-python](https://github.com/superlou/lapce-python)
  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: TODO

## CLI/Shell

**TODO: help needed by regular users of this IDE/editor to expand on this section**

- [roper](https://pypi.org/project/roper/)
  - Set up guide: Just run with `uvx roper`.
  - Usage guide: Use `uvx roper --help` to see usage.
  - Supported features matrix: find, move-by-name, move-module, renamy-by-name, rename-module.

- [ropecli](https://github.com/aevri/ropecli)

  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: TODO

- [asunder](https://github.com/lalmei/asunder)

  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: TODO

- [pymv](https://github.com/Ridecell/pymv)
  - Set up guide: TODO
  - Usage guide: TODO
  - Supported features matrix: Can only move modules

## Atom

The Atom editor itself is already unmaintained and out of life, and the plug-in website is likely to break sometime soon as well. You probably shouldn't continue using this editor. 

- [ide-python](https://atom.io/packages/ide-python): this wraps over the old Palantir's `pyls`, it may be possible to switch over the LSP server to `pylsp`, but it seems to have been last updated before `pylsp-rope`, so it's unknown if it exposes any pylsp CodeAction.

## TextMate

- [RopeMate](https://github.com/JulianEberius/RopeMate.tmbundle): This plugin seems no longer maintained.

## ropeide

A standalone IDE originally developed to showcase the use of Rope. This project is no longer maintained and is not recommended for use.

# How to help?

If your favorite IDE/text editor or integration is not listed in this page, feel free to add them to this page. Also if you believe some information here is is missing or incorrect, you're welcome to edit this page. 

# See also

- [Refactoring using the internal Rope API](Refactoring-using-the-Rope-API)