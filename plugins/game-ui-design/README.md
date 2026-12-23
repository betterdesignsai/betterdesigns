# Game UI Design

Design or redesign game UI that matches your game's art and reflects your taste. Use it for menus, HUDs, shops and inventories.

Subframe gives you screens to review and React code styled with Tailwind. You can save generated icons and art as images and use the code directly in a web game.

Use `build-in-roblox` to rebuild an approved design in Roblox Studio. You'll need Roblox Studio on Windows or Mac and Claude Code or Claude Desktop on the same computer. Turn on Studio's own connection to Claude. This plugin doesn't include that connection. Claude can then read and change the place you confirm.

## Try asking

- "Make the lobby and win screen match the art in my game."
- "Redo my Roblox HUD for a landscape phone with chat open."
- "Design a creature reveal that shows rarity and how the stats compare with my current pet."
- "Turn my approved Subframe shop design into a ScreenGui in Roblox Studio."

## What's inside

| Skill | What it does |
| --- | --- |
| **game-ui-design** | Design or redesign game menus with matching buttons, panels and icons. |
| **game-hud** | Design or redesign the HUD players see while they play. |
| **game-shop-and-inventory** | Design or redesign an in-game shop, inventory or item reveal. |
| **build-in-roblox** | Rebuild an approved screen as native UI in Roblox Studio. |

You see the design first. For a web game, Claude changes your code only with your approval. There's no export to Unity, Unreal or Godot. For those engines, you rebuild the screens yourself. The plugin contains no scripts.

## Install

Add it from the plugin directory in Claude, or in Claude Code:

```
/plugin install game-ui-design --marketplace betterdesignsai/betterdesigns
```

## How it uses Subframe

New designs are made in [Subframe](https://subframe.com), a design tool. The plugin includes the Subframe connector, at `https://mcp.subframe.com/mcp`. Claude asks you once to connect it, which needs a Subframe account. It's free to start.

Connecting is optional. If you say no, Claude makes a simple mockup as a web page instead. Reviews, plans and advice don't need it. In Subframe you can compare versions side by side and edit them by hand.

## What it sends

The skills are written instructions. On their own they send nothing to Subframe. Once you connect Subframe, what Claude shares through the connector goes to Subframe, such as your request, page content and images. See Subframe's [privacy policy](https://policies.subframe.com/privacy) and [terms](https://policies.subframe.com/tos).

Claude asks before uploading images to Roblox. The images belong to the game's owner and Claude can't delete them.

## Help

For a problem with the plugin, [report it on GitHub](https://github.com/betterdesignsai/betterdesigns/issues). For questions about Subframe, see [its FAQ](https://docs.subframe.com/faq).

Part of [Better Designs](https://github.com/betterdesignsai/betterdesigns). MIT license.
