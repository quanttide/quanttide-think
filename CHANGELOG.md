# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### 变更

- 移出重复技能 `.agents/skills/devops-release-publish`：唯一正本在 qtcloud-github 仓 `assets/skills/qtcloud-github-release/`
- 实验室子模块改名：`examples/default` → `examples/quanttide-think-lab`（仓 quanttide-laboratory-of-cognitive-engineering → quanttide-think-lab）


### Added

- Registered submodule `data/history`（认知工程历史，quanttide-history-of-cognitive-engineering）
- Registered submodule `docs/bylaw`（认知工程章程，quanttide-bylaw-of-cognitive-engineering）
- Registered submodule `docs/tutorial`（认知工程教程，quanttide-tutorial-of-cognitive-engineering）

## [0.1.0-alpha.1] - 2026-06-09

### Added

- data models: Thought, Intention, Situation, Schema with serde derives
- integration tests for all four models
- CI and publish workflows for Rust crate
