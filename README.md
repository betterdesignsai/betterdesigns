# Better Designs

We want the world to get better designs using AI.

The goal is one place for the best design skills and plugins, from all over the internet, using any tool.

| Plugin | What it's for | Skills |
| --- | --- | --- |
| [Product Design](plugins/product-design) | Design a new app or feature before you build it | product-design, user-flow, design-decisions, product-review |
| [SaaS Dashboard Design](plugins/saas-dashboard-design) | Design, redesign or review a SaaS dashboard or web app | saas-dashboard-design, dashboard-metrics, dashboard-redesign, saas-dashboard-review |
| [Mobile UI Design](plugins/mobile-ui-design) | Design, redesign or review iPhone and Android app screens | mobile-app-design, mobile-flow, mobile-review |
| [Android App Design](plugins/android-app-design) | Design, redesign or review an Android app | android-app-design, android-navigation, android-app-redesign, android-app-review |
| [UI Design](plugins/ui-design) | Improve the UI of any app or website, or design a new screen | ui-design, ui-polish, ui-review |
| [Internal Tool Design](plugins/internal-tool-design) | Design, redesign or review admin panels and back-office tools | internal-tool-design, admin-panel, dashboard-layout, internal-tool-review |
| [App Redesign](plugins/app-redesign) | Redesign an app or website that looks generic or dated | app-redesign, website-redesign, design-audit |
| [Homepage Design](plugins/homepage-design) | Design, redesign or review a homepage or landing page | homepage-design, hero-section, homepage-redesign, homepage-review |
| [Marketing Design](plugins/marketing-design) | Design a marketing website where every page looks like one brand | marketing-site-design, pricing-page, brand-style, marketing-site-review |
| [Client Website Design](plugins/client-website-design) | Design client websites, from first brief to approved design | client-website-design, client-brief, homepage-directions |
| [Design Variations](plugins/design-variations) | See several design options and pick one | design-variations, compare-designs, combine-designs |
| [E-Commerce Design](plugins/ecommerce-design) | Design, redesign or review an online store | ecommerce-design, product-page, cart-checkout, ecommerce-review |
| [Small Business Website Design](plugins/small-business-website-design) | Design, redesign or review a website for your small business or community group | small-business-website-design, quote-and-booking-page, small-business-website-review |
| [Learning App Design](plugins/learning-app-design) | Design or redesign a learning app, quiz, lesson or course page | learning-app-design, lesson-and-quiz-design, course-page-design |
| [Game UI Design](plugins/game-ui-design) | Design or redesign game menus, HUDs, shops and inventories. Claude can rebuild approved designs in Roblox Studio on your computer. | game-ui-design, game-hud, game-shop-and-inventory, build-in-roblox |
| [Portfolio Website Design](plugins/portfolio-website-design) | Design or redesign your own portfolio website, case studies or gallery | portfolio-website-design, portfolio-projects |
| [Storefront Builder](plugins/storefront-builder) | Design or redesign your Shopify store. Claude can build the approved design in your store with Shopify's own connector. | store-design, build-in-shopify |
| [Data-Driven Design](plugins/data-driven-design) | Use your product analytics to find where people leave or get stuck, then redesign that part | choose-what-to-track, find-what-to-fix, redesign-from-data, check-the-result |

## Install in Claude Code

```
/plugin marketplace add betterdesignsai/betterdesigns
/plugin install ecommerce-design@betterdesigns
```

## Working on the plugins

Run `python3 scripts/check.py` before pushing. It checks the files, names, links between skills, and description lengths. Raise `version` in a plugin's `plugin.json` with every release.

MIT license.
