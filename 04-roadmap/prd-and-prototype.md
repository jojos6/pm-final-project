# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** **B6 – Driver Alert Notifications:** Push route changes and compliance alerts directly to drivers, reducing calls, texts, and dispatcher intervention.
- **My finalized Must-Haves (after overriding the AI):** 1. Alert the assigned driver immediately when their route or stops change.
2. Show exactly what changed: added, removed, reordered, or updated stops.
3. Open the updated route directly and highlight affected stops.
4. Let the driver acknowledge receipt so dispatch avoids follow-up calls.
5. Retain missed alerts and display them when connectivity returns.
- **What I demoted from Must → Should/Won’t, and why:** **Demoted to Should:**


- Compliance-flag notifications—valuable, but route changes are the confirmed core friction.
- Custom sounds and notification preferences—useful polish, not required for pilot value.
- Dispatcher escalation for unacknowledged alerts—helpful automation after basic acknowledgement works.


**Won’t Have Now:**


- AI alert prioritization, predictive ETAs, bulk messaging, and WhatsApp/SMS integration—they add complexity without proving the core in-app workflow.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** The PRD makes explicit that an alert is not successful merely because it was sent: the driver must see exactly what changed, open the updated route, and acknowledge receipt—even after temporary connectivity loss.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** The prototype exposed missing logic for overlapping route updates. I updated the PRD so the newest route version replaces older alerts, superseded changes are clearly marked, and acknowledgements remain linked to the correct version after reconnection.
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** 📋 **Prototype HTML:**

`C:\Users\JOJOS6\.copilot\repos\copilot-worktrees\jojos6-jubilant-barnacle\jojos6-sturdy-umbrella\driver-alert-prototype.html`


**Screenshot:**

`C:\Users\JOJOS6\.copilot\repos\copilot-worktrees\jojos6-jubilant-barnacle\jojos6-sturdy-umbrella\driver-alert-prototype.png`


Both are also downloadable from the attachm
