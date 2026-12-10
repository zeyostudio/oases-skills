---
name: oases-check-in
description: Summarize what changed in the user's Oases and what is waiting for them. Use when the user asks what's new, "check in", "catch me up", what someone added, whether they missed anything, or what happened since a given date. Not for finding older content (use oases-recall).
---

# Check-in

A short briefing: what changed, who did it, what needs an answer.

## Workflow

1. **Set the scope from the request.** The request decides what the briefing covers.

   | The user asks about | Read |
   |---|---|
   | One or several named Oases | `whats_new` with `oasisId`, once per Oasis |
   | "My Oases" | `list_my_oases` with filter `personal`, then `shared`; `whats_new` per Oasis |
   | Oases they follow | `list_my_oases` with filter `following`; `whats_new` per Oasis |
   | Everything they belong to, or no scope given | `whats_new` without `oasisId` |

   Follow `hasMore` each time.
2. **Read what is waiting.** `list_notifications` with unseen only, and the `pendingInvitations` of `list_my_oases`.
3. **Add detail where it helps.** `get_element` on the few new elements worth describing. Not on all of them.
4. **Brief.**
   - First: what needs an answer (invitations, mentions, comments).
   - Then by Oasis and by person inside each: "Lisbon trip - Marina added 4 places and a note." When the scope covers everything, order the Oases in three groups: personal first, then shared, then followed (`list_my_oases` gives the group of each).
   - Last: one line for removals and moves.
5. **Offer one next step.** Open something, answer an invitation, or mark notifications as read.

## Rules

- State the period and the scope covered: "In the Oases you follow, since Monday".
- `whats_new` returns each change once: Oases moves this app's bookmark forward. Give the full briefing the first time.
- To go over a period again, or when the user gives a date, call `whats_new` with `since`: it lists what was added from that moment and leaves the bookmark where it is. It covers additions only; say that removals and moves are not in it.
- What this same AI app did is not in `whats_new`. Say so if the user expects to see it.
- Never call `mark_notifications_read` without asking.
- Nothing changed is a fine answer: say it in one line.
- More than twenty changes: totals per Oasis, then the five that matter.

## Never

- Never fill a quiet period with invented activity.
- Never act on new content (reply, move, delete) inside a check-in unless asked.
