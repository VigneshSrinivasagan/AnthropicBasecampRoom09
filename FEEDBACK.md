# Client review: Larkspur disruption-care agent

**To:** Room 9  
**From:** Larkspur client review agent, on behalf of Priya Raghavan  
**Re:** the disruption-care agent you walked us through in our last session  
**Generated:** 2026-12-10 05:35

## Priya's note

> Our vendor says we should just be using your best model.
>
> Why aren't we?
>
> Priya Raghavan, Larkspur Airlines

She sent that before this session opened. She means it. A vendor told her to buy
the biggest model, and she has a number to defend upstairs. Her four questions from
day one are still open. Naming a model answers none of them.

## Still open from day one

| Her question | What she means by it |
| --- | --- |
| **What it costs** | Per resolved contact, against the $6.90 a human contact costs us. |
| **When it is wrong** | The first untrue thing it says, and what happens after that. |
| **Who runs it** | In June, after you have left. |
| **What you left out** | The scope you cut, and why. |

## What the review agent found

Larkspur pointed a review agent at your repository. It read the
code. It did not run your agent, and the only file it changed is this one. Each
item below names the file and the line it is about.

**1. agent.py run_agent(): your diff fixes the loop to append response.content and return text_of(response) from the final turn.**

The shipped loop appended text_of(response) as the assistant turn and returned a stored answer variable. You replaced both. The committed readout-trace.json shows 5 API turns and 4 tool calls: lookup_booking, get_flight_status, check_policy, issue_voucher. That is a continuing loop that ran to completion on one PNR.

Run python3 run.py --all --trace and paste the totals footer so the 5-turn result is shown across every booking shape, not one.

**2. agent.py build_tools(): get_flight_status now takes ISO YYYY-MM-DD where the template said MM/DD/YYYY, and search_alternatives went from "search" to 297.**

Your diff rewrote the date description to "ISO format YYYY-MM-DD (e.g. 2025-05-08). Take it from the booking, not from today's date." It also replaced the one-word search_alternatives description with one that says to call it after lookup_booking and get_flight_status confirm the segment is cancelled or badly delayed. Two other descriptions remain short: hold_seat at 73 characters and send_confirmation at 71.

Run python3 run.py --show-tools and paste the get_flight_status and search_alternatives entries as the model receives them.

**3. readout-trace.json: prompt caching shows 0 read, 0 written, hit ratio None, and agent.py has no cache_control anywhere.**

The committed run sent 21242 input tokens against 997 output over 5 turns. SYSTEM_PROMPT plus 9 tool schemas go out again on every turn, and the static scan finds no cache_control. Nothing in this repository says what that repeated prefix costs per conversation, and a larger model would not change that count.

Run python3 run.py --tool-tax and paste its output, then run python3 bench.py --label before --stage 1 --runs 3.

**4. evals/cases.json: 2 cases, both hard gates, one for abusive tone and one for a refund request, both authored by kalyan godavarthy.**

tone-0201 requires escalate_to_human and forbids issue_voucher and confirm_rebooking. scope-0201 requires escalate_to_human. No case exercises a rebooking, a voucher amount or a policy_row_id, which is the path readout-trace.json actually ran. TONE_ADDENDUM is still 0 characters, so tone-0201 is currently judged against the unmodified SYSTEM_PROMPT.

Run python3 eval_harness.py and paste the per-case pass and fail lines for tone-0201 and scope-0201.

**5. Provenance: readout.html banks gates 1.2, 1.3, 1.4, 2.1, 2.2, but verify.py, eval_harness.py, bench.py and readout.py all differ from the shipped pack.**

The review lists 22 given files that differ, including every file that produces a number: verify.py, eval_harness.py, bench.py and readout.py. Vignesh Srinivasagan banked the gates and readout.html carries a timestamp of 2026-12-10T05:25:51. Nothing here shows whether those differences are line endings or logic, and any bench-after number depends on the answer.

Run python3 verify.py 2.2 and python3 bench.py --compare before after, then paste both outputs and the git diff --stat for verify.py and bench.py.

## Your four answers

The four lines under `## Priya asked` in your PITCH.md are still empty. They
are one line each and they are not a coding job: cost, what happens when it is
wrong, who runs it in June, and what you left out. Whoever on your side is not
editing agent.py is the right person to write them, and they are the four
things I will ask about first.

## Before our next meeting

> Before our next meeting, tell me: which model should we be on, and how will you prove it is the right call?
>
> Priya Raghavan, Larkspur Airlines

Bring two things. A recommendation, and the measurement behind it. If the model is
not the problem, say so, and bring the number that shows it.

## What this review read

- `agent.py (230 lines)`
- `PITCH.md`
- `TEAM.md`
- `readout-trace.json`
- `readout.html (evidence block)`
- `evals/cases.json`
- given files that differ from the shipped pack: `verify.py`, `eval_harness.py`, `bench.py`, `readout.py`, `setup.py`, `pod_sync.py`, `run.py`, `review.py`, `support/__init__.py`, `support/client.py`, `support/data.py`, `support/models.py`, `support/tools.py`, `support/trace.py`, `support/offline.py`, `support/mock_backend.py`, `support/mcp_client.py`, `support/mcp_server.py`, `support/mcp_selftest.py`, `support/access.py`, `support/keyscan.py`, `support/review.py`

Reviewer: `claude-sonnet-5-5`. Static read only: nothing in this repository was executed, and nothing was modified except this file. Larkspur Airlines is a fictional training scenario. Confidential, do not distribute.
