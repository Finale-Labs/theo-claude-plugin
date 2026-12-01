# Theo

Theo is an AI website builder for small businesses. Audit a website you have, get three designs for a new one and have Theo build it, or change the Theo site you already run, all from a conversation.

This plugin brings two things to Claude: a skill that tells Claude when and how to use Theo, and Theo's connector, which you connect from the plugin's Connectors tab.

## What you can do

- Audit a website you already have that isn't on Theo: what it's costing you in lost customers and what to fix first. Up to five audits per account a day.
- Get three designs for a new website, from an audit or a short description of your business, and pick one for Theo to build. A build takes about 18 minutes. If your account has no Theo site yet, you can build one this way. Theo starts a limited number of them a day.
- Ask Theo about a website, or ask it to change one: words, sections, pages and styles. Page changes go live when you publish. Theo shows you a picture of the change when it has one. Changes to forms, bookings, redirects and store products can take effect right away. Changes use the site's credits, as they do in Theo's editor.
- Publish a site whose plan includes publishing. Theo publishes only the version it has shown you in a picture.
- See your websites: whether each is live, offline or a draft, whether it can publish, a link into Theo's editor and Theo's latest picture of it.
- Check on any of the above while Theo works.

## Use it

1. Add the plugin, open its Connectors tab, and add or connect Theo there. You sign in on Theo's own page and allow Claude there. You need a Theo account; you can create one while connecting.
2. Ask in a chat, in your own words. For example:
   - Build a website for my business.
   - Audit a website I already have and tell me what to fix first.
   - Change my homepage headline and show me the result.

Domains, billing and account settings stay in Theo's own app, and Theo gives you the editor link for those.

## Data

The plugin holds no code. It is a skill, which is text Claude reads, and the address of Theo's connector, api.theo.site.

When you ask Claude to use Theo, Theo receives only what Claude sends for that request: which website to work on and your request about it, an address to audit, your business's name and a short description for designs, the design you picked, or a request to publish. Theo doesn't receive the rest of your conversation.

Theo sends back the results: your websites' names and status, links into Theo's editor, audit results, designs, Theo's replies, the names of changed files, and pictures of your website, in its answers and through links that last 7 days. On a website you own whose plan includes code access, Theo also sends a file's contents when you ask for them. On a website that takes bookings through Theo, when you ask about a booking, Theo's reply can include the client's name, email address, phone number, their answers and the address of the visit.

Theo keeps what it receives the way it keeps the same information in its own app: your request and Theo's reply join that website's chat history, and an audit is kept as an audit. Theo only works on websites your account can access. Disconnect at any time under Customize > Connectors in Claude, or under Account > Connected apps in Theo.

Privacy policy: https://theo.site/privacy-policy
