# Website Security Checker

Check a vibe coded website for 38 security holes, in plain words, with evidence, then get a fix draft for owner review.

Give Claude one website, what the business does, and who uses the site. Claude checks 38 holes in 8 groups: secrets and keys, auth and accounts, inputs and injection, data and database, browser and transport, shop and money, AI assistant, and production. Each hole is marked Checked, Missing, or Not confirmed. Checked and Missing need evidence pasted into the conversation, quoted in the report, so you can see what is closed, what is open, and what is still unknown.

This plugin is read only. It never attacks a live site, never changes a live site, and never runs a live test by itself. The output ends with a fix draft, labelled DRAFT, NOT SENT, plus a missing checks list, so nothing is hidden and nothing goes live without owner approval.

## Example prompts

1. "Check my site for security holes with website-security-checker. Here is what the site does, who uses it, and the code and settings I can paste as evidence."
2. "I built a shop site with an AI agent. Check if a buyer can change the price, reuse a coupon, or see another customer's details. Mark anything without pasted evidence as Not confirmed."
3. "A builder is handing over my website tomorrow. Run the 38 hole check on the evidence I paste, then draft the fixes in order, secrets first, for my approval."

## How to use it

1. Install the plugin.
2. Tell Claude what the site does, who uses it, and paste the evidence you have, such as settings, rules, or code with secret values removed.
3. Read the check first. Every Checked and every Missing item quotes its evidence.
4. Read the gaps. A hole with no evidence is Not confirmed, not closed.
5. Read the fix draft. Approve the first fix before anything goes live.

Never paste a real password, API key, or customer record as evidence. Replace secret values with REDACTED and keep the setting name visible.

## Data handling

This plugin is instructions only. It collects no data, stores no data, and sends nothing to any outside service. It uses only what you paste into your Claude conversation.

## What it will not do

- It will not attack a site, test a live site, or change a live site without separate approval from the owner.
- It will not invent a tool name, a price, a link, a stat, a partner, a testimonial, or a result.
- It will not mark a hole Checked or Missing without evidence pasted in the conversation.
- A fix draft is not a promise of a safe site, more sales, more calls, more visitors, or a higher rank.

## Files

- `skills/website-security-checker/SKILL.md` - the full skill: instructions, the 38 holes in 8 groups, the security check, and the fix draft format.
- `SKILL.md` - the same skill at the repository root, for AI agents that read a root skill file.

## Optional paid fix kit

This free plugin gives the full check and a fix draft. A separate paid version adds ready templates, checklists, and a hole by hole fix guide:

- Agensi: https://www.agensi.io/skills/website-security-checker
- PromptBase: https://promptbase.com/skill/websitesecuritychecker

## License

MIT - free to use and adapt. If you improve it, a credit is appreciated but not required.
