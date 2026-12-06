**English** | [中文](./README.md)

# MusicFree Skills

A collection of AI Agent Skills for the [MusicFree](https://github.com/maotoumao/MusicFree) music player. Skills are packaged instructions and reference documents that extend AI coding agent capabilities.

Skills follow the [Agent Skills](https://agentskills.io/) format.

## Available Skills

### musicfree-plugin-dev

Develop MusicFree plugins (Android and desktop). The AI handles site analysis, data integration, coding and testing.

Use when:

- Writing or creating music source plugins for MusicFree
- Adapting a music website or API into a MusicFree plugin
- Analyzing a site's public interfaces and generating data integration code

Capabilities covered:

- Plugin protocol: attributes, 14 methods, media types (MusicItem / AlbumItem / ArtistItem / PlaylistItem, etc.), structured / word-by-word lyrics
- Runtime: built-in modules and the differences between Android and desktop
- Site analysis (static HTML parsing / API integration / Playwright network capture)
- Local testing, publishing and updates

### musicfree-themepack-dev

Develop MusicFree desktop theme packs. The AI proposes color schemes, the user confirms the result, and they build the theme together.

Use when:

- Creating or designing custom themes for MusicFree desktop
- Generating theme packs from reference images, colors, or style keywords
- Building advanced themes with dynamic effects (iframe animations)

Capabilities covered:

- CSS variables (every variable with its default and override rules)
- Dark / light / pure black themes, background images and dynamic (iframe) backgrounds
- Packaging, install testing and troubleshooting
- Theme market submission (validation rules, tags, PR process)

## Installation

```bash
npx skills add maotoumao/musicfree-skills
```

## Usage

Skills are automatically available once installed. The agent will use them when relevant tasks are detected.

Example prompts:

```
Build a MusicFree plugin using https://example.com as the data source
```

```
Create a cyberpunk-style theme for MusicFree desktop
```

```
I have a music API doc — adapt it into a MusicFree plugin
```

## Skill Structure

Each skill contains:

- `SKILL.md` — Instructions for the AI agent
- `references/` — Supporting documentation (protocol definitions, variable references, development playbooks, etc.)

```
skills/
├── musicfree-plugin-dev/
│   ├── SKILL.md
│   └── references/
│       ├── plugin-protocol.md
│       └── site-analysis-playbook.md
└── musicfree-themepack-dev/
    ├── SKILL.md
    └── references/
        ├── css-variable-reference.md
        ├── iframe-guide.md
        └── packaging-checklist.md
```

## License

AGPL-3.0
