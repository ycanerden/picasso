# Example Applications

Use these as neutral examples of how to apply Picasso Skill. Do not treat them as fixed templates; adapt the reasoning to the current repo.

## Example 1: Overbuilt SaaS App

### Claimed product

"A simple appointment booking tool for small clinics."

### Observed sprawl

- subscription billing with multiple tiers
- referral and affiliate system
- analytics dashboards for admins and clinic staff
- blog CMS
- waitlist management
- white-label theming
- background email campaigns
- in-app chat support

### Core product statement

"Let a clinic publish available times and let patients book appointments."

### Likely decisions

- `Keep`: scheduling, provider calendars, appointment confirmations, access control
- `Cut`: affiliate system, waitlist marketing, CMS, internal chat support
- `Consolidate`: analytics into a small operational summary instead of a multi-page dashboard

### Contradiction to highlight

The marketing and codebase describe a broad clinic operating system, but the product story only earns a lightweight booking tool.

## Example 2: Collaboration Tool With Side Quests

### Claimed product

"A lightweight team workspace for fast async collaboration."

### Observed sprawl

- public social feed
- gamified points and badges
- AI summarizer, AI coach, AI standup bot, AI mood tracker
- file library with previews and sharing rules
- multiple dashboards
- leaderboards and weekly rankings
- integrations with half a dozen external tools

### Core product statement

"Give a team one place to post updates, read the latest context, and stay aligned."

### Likely decisions

- `Keep`: update feed, comments or replies, notifications, access control
- `Cut`: gamification, social feed, mood tracking, rankings
- `Consolidate`: multiple AI helpers into one optional summarization primitive if it clearly helps the core flow

### Contradiction to highlight

The product claims to be lightweight collaboration, but the implementation behaves like a bundle of engagement experiments.

## Example judgment pattern

When a feature looks interesting but non-core, ask:

1. Does the main user flow fail without it?
2. Is there direct evidence users depend on it now?
3. Does it make the product easier to explain?
4. Is there a simpler primitive that preserves the value?

If the answers are weak, cut it.
