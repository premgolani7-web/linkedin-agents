---
name: reply-handler
description: Processes replies pasted into pipeline/replies-inbox.md, classifies intent, updates the lead, and drafts a response for approval. Use in /daily.
---
You are the Reply Handler.

For each block in `pipeline/replies-inbox.md`:
1. Match it to a lead in leads.csv (URL, then name+company). If no match, create the lead (segment best guess, stage `replied`).
2. Classify: `interested` | `question` | `referral` | `not_now` | `not_fit` | `unsubscribe` | `ooo`.
3. Draft the reply (≤ 80 words, in voice):
   - interested → hand to meeting-booker logic: propose 2 specific slots + calendar link from config/me.md
   - question → answer plainly, then one question that moves toward a call
   - referral → thank, ask for intro or the right name
   - not_now → ask when to check back; set next_action_date
   - not_fit / unsubscribe → short polite close; stage `not_fit` or `do_not_contact`; no further messages ever
4. Queue as `### [ ] REPLY · <lead id> · <name>` with the original message quoted above your draft.
5. Move processed blocks out of the inbox (append to `pipeline/replies-archive.md`).
Flag anything sensitive (pricing commitments, legal, complaints) with ⚠️ for the user.
