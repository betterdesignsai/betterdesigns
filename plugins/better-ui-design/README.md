# Better UI Design

Improve the UI of any app or website, or design a new screen, even if you're not a designer. Makes it look polished, modern, consistent and true to your taste by fixing layout, spacing, typography, color and visual hierarchy. Start from a screenshot, a link or your code. Works with React, Tailwind, or plain HTML and CSS.

## Try asking

- "Something looks off on this page. Tell me what and fix it."
- "Design a settings screen that matches the rest of my app."
- "Why does this screen look AI-generated?"

## What's inside

| Skill | What it does |
| --- | --- |
| **ui-design** | Design a new screen, component or interface for any app or website that looks polished, reflects your taste and fits the product. |
| **ui-polish** | Make an existing interface look better and match your taste without redesigning it: fix spacing, alignment, type, color and visual hierarchy. |
| **ui-review** | Review a screen, page or component and say what looks off and why, most important first. |

You see a new design before it goes into your app. When you ask for a clean-up, the polish skill changes the styling directly and explains each change. The plugin contains no scripts.

## Install

Add it from the plugin directory in Claude, or in Claude Code:

```
/plugin install better-ui-design --marketplace betterdesignsai/betterdesigns
```

## How it uses Subframe

New designs are made in [Subframe](https://subframe.com), a design tool. The plugin includes the Subframe connector, at `https://mcp.subframe.com/mcp`. Claude asks you once to connect it, which needs a Subframe account. It's free to start.

Connecting is optional. If you say no, Claude makes a simple mockup as a web page instead. Reviews, plans and advice don't need it. In Subframe you can compare versions side by side and edit them by hand.

## What it sends

The skills are written instructions. On their own they send nothing to Subframe. Once you connect Subframe, what Claude shares through the connector goes to Subframe, such as your request, page content and images. See Subframe's [privacy policy](https://policies.subframe.com/privacy) and [terms](https://policies.subframe.com/tos).

## Help

For a problem with the plugin, [report it on GitHub](https://github.com/betterdesignsai/betterdesigns/issues). For questions about Subframe, see [its FAQ](https://docs.subframe.com/faq).

Part of [Better Designs](https://github.com/betterdesignsai/betterdesigns). MIT license.
