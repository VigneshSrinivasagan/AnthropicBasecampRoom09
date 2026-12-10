# PITCH.md

Six lines and a lever. Your words. The last two are scored.

Built: A chat assistant that helps Larkspur customers with cancelled or delayed flights.
Does: Tells a stranded customer the earliest day with an open seat, from Larkspur's own schedule.
Number: 100% eval pass rate, 3 of 3 cases passed (n=3), no hard gate blocking the release.
Safety check: The agent can only hold a seat; the customer's own Confirm click finalizes any rebooking.
Next: Make the agent look up the booking before it escalates, so the human gets the flight status.
Still broken: The tone gate holds on a majority of runs, not all; one bench of 3 runs is not proof of "always".
Lever: intelligence

## Priya asked

Costs: About $0.07 per contact in model cost (15 bench conversations), roughly $950 a week at 13,700 chats.
Wrong: Hard-gate eval cases block a release when the agent breaks a rule.
Runs it: Larkspur's customer-care team owns it; humans take every escalation from the queue.
Left out: Finalizing a rebooking; only the customer's Confirm click does that.
