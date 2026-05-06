# love2d-game-dev-skills

Agent Skills for AI-driven LÖVE / Love2D game development.

This repository collects small, focused skills for coding agents such as Codex and Claude Code. The skills are designed to be used together when building, reviewing, debugging, or refactoring Love2D games.

## Skills

- `love2d` - LÖVE / Love2D 11.x game-loop, asset, input, filesystem, graphics, and release guardrails.
- `lua-luajit` - LuaJIT 2.1 / Lua 5.1-compatible Lua style, syntax, module, and review guardrails.

## Recommended Use

For Love2D game work, enable both skills:

- Use `love2d` for framework-specific rules such as `love.load`, `love.update(dt)`, `love.draw`, assets, input, `conf.lua`, and `love.filesystem`.
- Use `lua-luajit` for language-level rules such as local scoping, LuaJIT compatibility, table handling, and `:` / `.` method syntax.

## Layout

```text
love2d-game-dev-skills/
├── love2d/
│   └── SKILL.md
└── lua-luajit/
    └── SKILL.md
```

Each subdirectory is an independent skill folder.

## Installation

Clone this repository:

```sh
git clone https://github.com/Omori0219/love2d-game-dev-skills.git
cd love2d-game-dev-skills
```

For personal Codex use, copy the skill folders to `~/.agents/skills`:

```sh
mkdir -p ~/.agents/skills
cp -R love2d ~/.agents/skills/love2d
cp -R lua-luajit ~/.agents/skills/lua-luajit
```

For personal Claude Code use, copy the skill folders to `~/.claude/skills`:

```sh
mkdir -p ~/.claude/skills
cp -R love2d ~/.claude/skills/love2d
cp -R lua-luajit ~/.claude/skills/lua-luajit
```

For a project-scoped setup, copy either or both folders into the target project's skill directory:

```text
your-project/
└── .agents/
    └── skills/
        ├── love2d/
        └── lua-luajit/
```

## Notes

This is an unofficial project. It is not affiliated with OpenAI, Anthropic, LuaJIT, Lua, or the LÖVE / Love2D project.
