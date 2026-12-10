---
name: oases-organize
description: Reorganize what is already in Oases - group elements into sub-Oases, move, reorder, pin, rename, set a cover. Use when the user asks to tidy, sort, clean up, restructure or put order in an Oasis. Not for adding new content (use oases-keep). Deletes only after an explicit yes.
---

# Organize

Change the order of things without losing any of them. Plan first, touch second.

## Workflow

1. **Read everything.** `get_oasis` on the Oasis and on each sub-Oasis, following `nextCursor` to the end. Note the total number of elements.
2. **Propose a short plan.** Sub-Oases to create, what moves where, the order, what gets pinned, a new title or cover if useful. Nothing is touched yet.
3. **Wait for a yes.** Every time. A deletion cannot be undone in Oases, and a move changes the Oasis for every member.
4. **Apply in this order.**
   1. `create_oasis` for the new sub-Oases
   2. `move_elements`, `move_oasis`
   3. `reorder_elements`, `reorder_sub_oases`
   4. `pin_element`, `pin_oasis`, `set_cover`, `update_oasis` (title only)
5. **Verify.** Read the Oasis again. The total number of elements must equal the count from step 1, minus what the user agreed to delete. Summarize what changed and give the link.

## Rules

- Duplicates: a duplicate is the same content twice **in the same Oasis or sub-Oasis**. The same link in two different sub-Oases is two ways of filing it, not a duplicate: do not offer to delete it. If you mention it, say exactly that ("also filed in Restaurants") and leave both.
- Report each duplicate with where both copies are and which one you would keep (the one with a caption, otherwise the older). Then offer to delete the others.
- Deleting, for duplicates or on request: list exactly what will go, say it is permanent (Oases has no trash), wait for a yes, then `delete_elements`. Never delete as part of the plan's general yes: deletion gets its own yes.
- Empty sub-Oases: report them; let the user decide.
- Two levels of sub-Oases at most. Three to seven groups read better than fifteen.
- Group by what the user would look for (city, person, project), not by element type.
- Pin at most three things per Oasis.
- In a shared Oasis, say that the new order applies to every member.
- Never change visibility here. That is oases-share.

## Never

- Never start moving before the plan is accepted.
- Never report success if the final count differs. Say which elements are unaccounted for.
