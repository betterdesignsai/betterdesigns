# Data-Driven Design

Use your product analytics to find where people leave or get stuck, then redesign that part. Compare a few versions and pick one before Claude builds it. Once the change is live, check the same numbers to see whether it helped.

## Try asking

- "What should I track to see if my signup page is working?"
- "Look at PostHog. Where do people give up on booking a lesson?"
- "Here are our checkout charts. Which step should we fix first?"
- "People keep trying to upload a file and then quit. Show me two ways to fix that screen."
- "Did more people finish setting up their account after we changed the form?"
- "Tell me if signups drop."

## What's inside

| Skill | What it does |
| --- | --- |
| **choose-what-to-track** | Pick a few events, track only what you approve and check what gets sent. |
| **find-what-to-fix** | Pick one step from the numbers. Look at the screen and separate what people did from a guess about why. |
| **redesign-from-data** | Show two or three versions beside the current screen or full page. |
| **check-the-result** | Build on request. Compare results by traffic source and across the product, or run an A/B test if traffic allows. Get regular emails or alerts on counts or rates. |

Claude asks before changing your live site or your analytics account. That includes setting up experiments and feature flags. The plugin contains no scripts.

## Install

Add it from the plugin directory in Claude, or run this in Claude Code.

/plugin install data-driven-design --marketplace betterdesignsai/betterdesigns

## How it uses PostHog

The plugin includes the PostHog connector. Claude asks once to connect it. If you use another analytics service, connect it or share an export or screenshots of your charts.

If you don't have data yet or a step is missing, Claude can help you decide what to track and set it up.

## How it uses Subframe

With the included [Subframe](https://subframe.com) connector, Claude copies your live screen onto an editable canvas when possible. Otherwise it works from a screenshot or code. If you skip Subframe, Claude makes a simple mockup.

## What it sends

The skills are written instructions. On their own they send nothing.

Claude asks your analytics service for counts. If you approve tracking, your site sends the approved events to your analytics service.

If you use Subframe, Claude sends it the design request and the screen content. Claude also tells Subframe what people had trouble doing. If Claude copies a screen, the copy goes to Subframe. Claude replaces users' private details with realistic stand-ins and keeps public content. See Subframe's [privacy policy](https://policies.subframe.com/privacy) and [terms](https://policies.subframe.com/tos).

## Help

For a problem with the plugin, [report it on GitHub](https://github.com/betterdesignsai/betterdesigns/issues). For questions about Subframe, see [its FAQ](https://docs.subframe.com/faq).

Part of [Better Designs](https://github.com/betterdesignsai/betterdesigns). MIT license.
