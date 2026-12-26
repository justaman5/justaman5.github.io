---
title: middleman.nvim
summary: "Active · A Neovim plugin to manage building projects."
weight: 1          # lower goes first, so use 1 for your pinned one
---

> **WARNING** 
> middleman.nvim is in very early development. The API and the config format may change.

## Introduction
**middleman.nvim** is a plugin for the code editor `Neovim` that acts as a **"middleman"** between the user project builders like CMake and go.mod.
Instead of running different commands for each and needing to use the terminal for each, middleman.nvim offers easier communication with editr commands like
`:MiddlemanRun`, `:MiddlemanBuild`, `:MiddlemanConfigure`

I made this plugin to learn the internals of Neovim's Lua API, coming from VS Code a few weeks ago from the current date I'm writing this (December 2026). 
Plugins like overseer.nvim already cover a lot of this ground and are much more powerful. middleman.nvim aims to be something smaller: the same verbs in every project, no complex task menus, and a clear summary of what worked and what didn't.

## Features
* Same commands everywhere: `:MiddlemanBuild`, `:MiddlemanRun` and `:MiddlemanTest` work in any supported project.
* Project detection via : finds the workspace root via markers like `.git` (fallsback to `CWD`) and searches from the workspace root subprojects with providers (CMakeLists.txt, go.mod, cargo.toml...).
* Several tools in one repo: if more than one provider is found for the same workspace, you choose which ones to run.
* Results at a glance: a short summary per provider and project (success, failure, time).
* Single-file helpers: run or compile the current file by filetype.
* Presets: Some languages already have built-in presets, and you can override or add your own.
## Requirements
* Neovim >= 0.10
* The tools you want to use (`cmake`, `go`...) available in your `PATH`

## Roadmap
- [ ] Adding more providers (python, rust...)
- [ ] Parallel runs and reordering the selection of actions
- [ ] Delegating actions to other more specific plugins per provider (for example cmake-tools.nvim for CMake)
- [ ] Reporting errors as diagnostics
- [ ] `:help middleman` documentation
- [ ] a simple and user-friendly tasks menu (similar to [overseer.nvim](https://github.com/stevearc/overseer.nvim))
- [ ] maybe add support for external programs like [valgrind](https://valgrind.org/)
