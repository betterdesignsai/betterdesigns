# Storefront Builder

Design or redesign your Shopify store around what makes your products different. Claude can build the design you approve in your store as a theme you can edit.

Start with your home page and product page. See how they look on a computer and a phone. Claude leaves your theme alone until you approve the design.

## Try asking

- "I'm opening a Shopify store. Can you design the home page from these photos and product descriptions?"
- "My store looks like a template. Can you make it feel more like the packaging we use?"
- "Show a few favorites up front and make it easy to browse the rest of the collection."
- "Build the Subframe design I approved in my Shopify store. Leave it unpublished."

## What's inside

| Skill | What it does |
| --- | --- |
| **store-design** | Design a Shopify home page and product page from your catalog and photos, ready to build as a theme. |
| **build-in-shopify** | Build the approved design in Shopify with text and pictures you can change in the theme editor. |

## Install

Add it from the plugin directory in Claude, or run this in Claude Code.

```
/plugin install storefront-builder --marketplace betterdesignsai/betterdesigns
```

## How it uses Subframe

The plugin includes the [Subframe](https://subframe.com) connector at `https://mcp.subframe.com/mcp`. Connect it to see the pages on a design canvas and edit them by hand. It's optional. If you skip it, Claude makes a simple mockup instead.

Subframe can generate scenes from your product photos. Tell Claude if you want no AI-generated images. If a scene needs a view, part or use your photos don't show, Claude asks for a photo. Claude checks each scene against the originals and points out AI-generated pictures for you to review before approval.

## How it uses Shopify

Building in your store requires Shopify's own connector for Claude. Add it separately in Claude's connectors. You can start the design without a store or connector by sharing your photos and product details.

The theme gets products, prices and links from Shopify. Claude compares screenshots of the store with the design. It can't click through the store, so it tells you what it couldn't check. Try choosing an option and adding a product to the cart on your phone. Claude asks before publishing.

## What it sends

The skills are written instructions. On their own they send nothing.

Through Shopify's connector, Claude reads your product details and photos. If you use Subframe, Claude sends it your design request, product details and photos. See Subframe's [privacy policy](https://policies.subframe.com/privacy) and [terms](https://policies.subframe.com/tos).

When you ask Claude to build the approved design, it sends the theme changes to Shopify and copies the pictures into your store's own files.

## Help

For a problem with the plugin, [report it on GitHub](https://github.com/betterdesignsai/betterdesigns/issues). For questions about Subframe, see [its FAQ](https://docs.subframe.com/faq).

Shopify is a trademark of Shopify Inc., and this plugin isn't made or endorsed by Shopify.

Part of [Better Designs](https://github.com/betterdesignsai/betterdesigns). MIT license.
