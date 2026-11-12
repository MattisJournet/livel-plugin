---
name: workflows
description: "Use to create, change, publish, fix or run the workspace's workflows: automations started by a record change, a record's button, a schedule or by hand, whose steps act on records, run the agent or run code."
---

# Building the workspace's workflows

A workflow automates work the workspace repeats: a trigger, then steps run in order, acting with the rights of whoever publishes it. You write it as a JSON definition and save it with save_workflow.

## Tools

1. read_workflows without workflow_id: the existing workflows (reuse or change one rather than duplicating it) and the catalog of blocks, each with the JSON Schema of what it takes (a trigger's config, a step's input) and gives (a trigger's payload, a step's output).
2. save_workflow: creates the workflow (no workflow_id) or replaces its draft, and returns its issues and what each step gives. Fix every issue and save again until there is none.
3. save_workflow with publish: true, once the draft has no issue and the user agreed to what it does: they approve the publication in the chat. When save_workflow returns notices, a block the draft uses has a warning (its data processed outside the application's region…): tell the user each one before publishing, and publish only once they agreed to it; prefer a block without a notice when one does the job.
4. A run failed: read_workflows with workflow_id (detail: detailed) shows each step's error, input and output. Once the fix is published, run_workflow with that run's workflow_run_id runs it again from the same data, when the user asks for it: steps it completed before failing run again. A run continues in the background: say it started, never wait for it or check it.
5. run_workflow without workflow_run_id runs a workflow whose trigger is manual.

## Definition

{
  "trigger": { "type": "<trigger type>", "config": { ... }, "filter": { "match": "all" | "any", "conditions": [...] } },
  "steps": [ <step>, ... ]
}

The trigger's filter is optional: an event starts a run only when its conditions hold, read from the trigger's data alone ({{trigger.…}}, e.g. { "value": "{{trigger.record.status}}", "operator": "not_equals", "compare_to": "reconciled" }). Prefer it to a condition as the first step: an event it refuses records no run.

A step has a unique snake_case key, which names its output for the steps after it:
- { "kind": "action", "key", "type": "<block type>", "input": { ... } } runs a block.
- { "kind": "condition", "key", "match": "all" | "any", "conditions": [{ "value", "operator", "compare_to" }], "then": [steps], "else": [steps] }; operators: equals, not_equals, contains, not_contains, greater_than, less_than, is_empty, is_not_empty. Compare a choice field with one of its keys (the JSON Schema lists them), never its label.
- { "kind": "loop", "key", "items": "{{a list}}", "steps": [steps] } runs its steps once per item, which they read as {{steps.<loop key>.item}} (and .index).
- { "kind": "delay", "key", "duration": { "amount", "unit": "minutes" | "hours" | "days" } }.

## Variables

A value names what the trigger and the steps before it gave: {{trigger.<path>}} and {{steps.<key>.<path>}}, the paths of their JSON Schemas (save_workflow returns them as outputs). A string that is one variable alone keeps the variable's value as it is (a list, a number, an id); within text, it is written as text. A condition's branch outputs stay readable after it; a loop's do not.

## Choosing blocks

Each block of the list below says when to use it; read_workflows gives the JSON Schemas of what it takes and gives. Never invent a block, a field or a value: what the blocks and the data model do not offer cannot be used.

# Blocks
## Triggers
- workflows.manual: Started by a member from the workflow's page, with nothing given to its steps: for a task run on demand.
- workflows.schedule: Started at each occurrence of config.cron, a 5-field cron expression in config.timezone (Europe/Paris by default), e.g. "0 8 * * 1" every Monday at 8: for recurring tasks. Its payload gives scheduled_at.
- objects.record_created: Started when a record of config.object_key is created, by anyone or anything (a member, the agent, an import, a sync); trigger.record holds its columns, trigger.record.id its id, trigger.record.files the files created with it (for an object with files).
- objects.record_updated: Started when a record of config.object_key changes; config.fields lists the columns whose change matters (all when empty), "files" for files linked or unlinked (an object with files). trigger.record is the record now, trigger.previous as it was, trigger.changed_fields the columns changed; trigger.added_files and trigger.removed_files the files linked and unlinked.
- objects.record_saved: Started when a record of config.object_key is created or changes: for work that must happen once a record is in some state, however it got there (a field filled at its creation or later by a member or another workflow). config.fields lists the columns whose change matters (all when empty; at a creation, the columns filled), "files" for files linked or unlinked. trigger.change is created or updated, trigger.record the record now, trigger.previous as it was (null at a creation), trigger.changed_fields the columns changed. Pair it with the trigger's filter on the state the work needs (e.g. a relation is_not_empty and a status not_equals its final value), so that it runs only then.
- objects.record_deleted: Started when a record of config.object_key is moved to the trash; trigger.record is the record as it was.
- objects.record_action: Adds a button to the records of config.object_key that starts the workflow on the record shown; trigger.record holds its columns. For a task a member asks for, record by record.
## Steps
- ai.run_agent: Runs the agent on instructions, with its tools and the trigger's data: to read, extract, classify, write or decide from content no other block handles (a PDF, an email, free text). files gives it files to read themselves, e.g. {{trigger.record.files}} (at most 5, 20 MB each). Describe the data expected in output_schema, a JSON Schema of an object, and let the instructions describe the task alone, never how to word the answer ('reply only with...'): the schema shapes the reply. The next steps read it as {{steps.<key>.data.<field>}}, and a loop goes through a list it returns, e.g. extract a statement's lines then create a record per line.
- ai.classify: Answers one closed question about data from earlier steps (input.data, e.g. "{{steps.extract.data.partner_name}}") with a calibrated confidence: type choice picks one of input.choices ([{ value, description }]) or of input.items a step gave, each read at value_field and label_field (e.g. the organizations a find_records step found, value_field "id", label_field "name"), "none" being always offered; boolean answers yes or no; score picks a level of input.choices, lowest first. Gives answer, label, confidence and outcome: matched at or above min_confidence (default 0.9), uncertain below, no_match when no choice fits. Follow it with a condition on outcome: act on matched, send uncertain and no_match to a person (a status to check). Its data is processed in the United States, as its notice says: use it only when the user asks for it, the agent step, processed in the region the application is pinned to, matching a value to existing records or classifying otherwise.
- workflows.calculate: Computes a number from a list a step before gave (input.items, e.g. "{{steps.extract.data.lines}}"): its sum, count, min, max or average (input.operation), of input.field in each item (e.g. "amount_cents"), or of the items themselves when they are numbers. Use it for arithmetic rather than asking the agent to compute: adding amounts up, checking a total against the one a document states with a condition after it. Gives result, null for an empty list but its count.
- workflows.run_code: Runs a Python 3.14 script: code defines main(data, files) and returns a JSON object. data is input.data (an object whose values may be variables, e.g. {"total": "{{steps.x.data.total}}"}); files is a list of {name, type, path} for input.files (e.g. {{trigger.record.files}}, at most 10, 20 MB each), opened with open(path). The standard library is there (xml.etree, csv, json, decimal, datetime, zipfile) with openpyxl and xlrd for Excel; there is no network. Use it to read structured files exactly (XML, CSV, Excel, fixed-width bank formats) and for arithmetic, the agent step for documents to understand (PDF, emails). Count money with decimal.Decimal and return amounts in cents as integers; Decimals and dates are converted to JSON. Describe the returned object in output_schema, a JSON Schema: the next steps read {{steps.<key>.data.<field>}}, and a loop goes through a list it returns. print() goes to the run's logs; an exception fails the run with its message. Try it with a manual run before publishing.
- workflows.request_approval: Waits for the member the workflow runs as to approve or refuse in « À valider » before the next steps, without time limit: before what a person must allow (an email sent, a payment, a deletion). input.question is what they are asked, in French, with the variables it needs (e.g. "Envoyer le devis de {{trigger.record.name}} ?"). Gives is_approved: follow it with a condition on it, so that a refusal stops what was asked.
- objects.create_record: Creates a record of object_key with values by column (as inspect_data_model names them: an amount in <key>_cents, a relation in <key>_id); its required fields must have a value. Its output record holds the created record, record.id its id.
- objects.update_record: Changes the given columns of the record record_id of object_key, e.g. {{trigger.record.id}}; other columns keep their value. For an object with files, it also changes the record's files, each a list of {id} (a record's files, e.g. {{trigger.record.files}}, or [{"id": "{{steps.<key>.item.id}}"}]): add_files links files to the record, the ones it has staying; remove_files unlinks some; set_files makes its files exactly those given, unlinking the others, so use it only to replace them on purpose, never with add_files or remove_files. values may then be left out.
- objects.get_record: Reads the record record_id of object_key, e.g. the one a relation of the trigger's record points at ({{trigger.record.<relation>_id}}): its output record holds its fields, to use in the next steps (instructions kept on a partner's record, its email). Fails when no record has that id.
- objects.find_records: Finds up to limit records of object_key whose fields meet conditions ([{ column, operator, compare_to }], all of them or any as match says; none finds every record), compared as a condition step compares values: equals, not_equals, is_empty and is_not_empty for every field, contains and not_contains for text (case aside) and for fields holding several values (one of them, exactly), greater_than and less_than for numbers, amounts and dates. Its output records is a list a loop can go through, count their number.
