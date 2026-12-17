# Design Decisions

## What I chose to build
- **Single HTML file with `localStorage`:** Nonprofits and volunteer teams rarely have budget or IT staff to maintain servers. A single file runs anywhere, costs $0, and requires zero logins.
- **Human-in-the-loop AI brief:** Instead of wiring up a paid API key that exposes private volunteer names, the tool generates a clean prompt coordinators can review and paste into Claude when they want help drafting messages.

## What I chose NOT to build
- **User accounts / cloud database:** Added complexity without real value for a single-event coordinator who already shares updates in WhatsApp or email.
- **Automated SMS/email blasts:** Higher risk of mistakes and spam; keeping a human in the loop is safer for community groups.
