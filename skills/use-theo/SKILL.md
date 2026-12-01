---
name: use-theo
description: Build, audit or change a website with Theo. Use when the user wants a website made or designed for their business, asks how a website they already have is doing or what to fix on it first, or wants to see, change or publish a website they run on Theo.
---

Theo works on websites for their owners. Use it in this order:
1. Call list_sites first. It gives the site_id of each of the person's sites.
2. Start one thing: start_audit for a free audit of a website that isn't on Theo, start_designs for three designs of a new website, pick_design to build the design the person picked, chat_with_theo to ask about one site or have Theo change it, or publish_site to put a site live when its owner asks.
3. If a start says Theo is still working, call wait_for_theo with the run_id it gave you. Waiting is free, and you can wait as many times as it takes.

Page changes Theo makes go live when the owner publishes, in Theo or by asking you to call publish_site. Changes to forms, bookings, redirects and store products can take effect right away.

Once a start has given you a run_id, that run_id is how you get its result. Never start that work again: if a call ends early or times out after that, Theo is still working, so wait on the same run_id.

If Theo refuses a start and says why, tell the person what Theo said. If a start ends any other way without a run_id, you can't tell whether Theo began, and there is no run_id to wait on. Don't send it again on your own: tell the person, and try again only if they ask.

If Theo answers that a site's credits are used or that the day's audits have been run, stop. Tell the person what Theo said and don't try again.
