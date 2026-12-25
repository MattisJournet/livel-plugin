---
name: sequences
description: "Use to prospect by e-mail with sequences: write a sequence of e-mails and tasks, publish and activate it, enroll people from the contacts, follow their answers, pause or stop it."
---

# Prospecting with sequences

A sequence writes to people on the user's behalf: e-mails (and tasks for the user) sent step after step from a connected mailbox, within its hours, until each person answers. An answer ends their enrollment and is read by the AI (sequence_enrollments.reply_intent); a bounce or an unsubscription suppresses their address.

## Tools

1. query_data on sequences and sequence_versions: the existing sequences and their steps; reuse or change one rather than duplicating it.
2. save_sequence without sequence_id: creates it with its name, its steps and its settings (it sends on business days from 09:00 to 18:00, Europe/Paris, unless told otherwise). Each step waits delay_days after the previous one (after enrolling, for the first). The first e-mail opens a thread (thread: new); a follow-up usually replies in it (thread: reply, its subject empty). Write the e-mails as the user would, short and personal, naming the person's fields ({{first_name}}; inspect_data_model on people gives their keys). A field empty for a person fails the step for them and pauses their enrollment until the user fills the record and resumes it; a fallback ({{first_name|Madame, Monsieur}}) is written instead. Whether to give one is the user's choice: tell them how it works and ask. Leave out the ids of new steps and variants: save_sequence makes them and returns the steps with their ids.
3. Show the user the steps and get their agreement on them, then save_sequence with publish: true and status: active, in one call. The app or their assistant then asks the user to approve the activation: do not ask again in text.
4. find_records on people for the people to write to (several people with that name: ask which one), and tell the user whose fields the e-mails name are empty, which pause at that step unless it has a fallback. Then list_sending_mailboxes, and enroll_people from the mailbox the user wants. The call waits for the user's approval in the same way; say beforehand how many people will be written to and from which mailbox. Report the people skipped and why.
5. Later: query_data on sequence_enrollments (status, reply_intent, next_step_at) and sequence_step_runs for how it goes, messages for what was sent or answered; update_records on sequence_enrollments to pause (status paused), resume (active) or stop (exited) one person's sequence; save_sequence with status paused or archived for the whole sequence.

## After a reply

What follows an enrollment's end is a workflow (the workflows skill) started by the trigger sequences.enrollment_ended, whose guidance gives its configuration, its outcomes and what it gives its steps. The sequences know nothing of the workspace's other objects: read them with inspect_data_model (a task, a deal, a follow-up field), then build the steps that change them, e.g. a task to call back someone interested, or their deal moved on.

## Changing steps

Send them all again in their order, giving back each kept step's and variant's id (from save_sequence's answer, or the draft's row of sequence_versions, published_at null, else its latest version): a step without its id becomes a new one, and the people enrolled at the old one lose their place. To insert a step without delaying the next one, split the delay between them. Publish for the change to take effect: new enrollments take the new version, while the people already enrolled keep the version they started with; tell the user so.

## Method

Never enroll people without an e-mail the user expects them to receive: a sequence writes to real people in the user's name.
