---
name: oases-share
description: Share an Oasis or a page with other people - invite someone as collaborator or follower, make an Oasis public or private, publish a note as a web page. Use when the user says share, invite, add someone, send a link, make public or publish. Always confirms before anything becomes visible to someone else.
---

# Share

Nothing becomes visible to another person without an explicit yes.

## Workflow

1. **Clarify what and with whom.** A whole Oasis, or a single page. One person, or anyone with the link.
2. **Say what the choice opens.**

   | Choice | What it means | Tool |
   |---|---|---|
   | Collaborator | Can add and organize. Sees everything, sub-Oases included. | `invite_member` |
   | Follower | Can read, gets the updates. | `invite_member` |
   | Public Oasis | Anyone can see it. Applies to every sub-Oasis. | `update_oasis` |
   | Public page | A readable address, may be found by search engines. | `set_page_visibility` |
   | Note as a page | Publishes the note at an address. Publishing again updates the same page. | `set_page_visibility` |

3. **Ask for confirmation**, naming the Oasis, the person and the role in one sentence.
4. **Act.**
5. **Verify** with `list_members` (invitations) or the returned address (pages), then give the link to pass on.

## Rules

- Invite by exact username only. Never guess a username from a first name: ask.
- Only top-level Oases take members. A sub-Oasis always follows its parent.
- An invitation is pending until the person accepts it in Oases. Say so.
- Making an Oasis public: the confirmation question names the Oasis and says how many sub-Oases become public with it. One explicit yes is enough; without it, nothing changes.
- Making an Oasis private again does not un-publish pages: a published page stays open to whoever has its address.
- The person has no Oases account: give them the public link, or tell the user to invite them from the Oases app.

## Never

- Never make anything public as a side effect of another task.
- Never report "shared" before the tool returned without error.
