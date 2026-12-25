# Livel for Claude

Read and update your Livel CRM from the conversation: find clients, analyze deals, create, update and delete records, move pipeline stages, design new pipelines, send emails from your mailbox, publish applications and manage access in the workspaces you grant.

This plugin connects Claude to Livel's MCP server (https://www.livel.app/mcp). You sign in to Livel and choose which workspaces and rights Claude receives when you connect; you can disconnect it at any time from Livel's settings.

The server also serves its skills, which explain how to carry out each type of task in Livel (modeling objects, building dashboards…): Claude loads them through MCP's skills extension, and any client reads them with the `list_skills` and `read_skill` tools. They are always those of the version online.

## What the server's tools can change

Besides its tools that only read, the server has tools that send, publish, delete and change access in your workspaces. Each one acts with your own permissions in the workspaces you granted, and appears in the workspace's history. Those that send beyond the workspace or may delete or overwrite data are marked destructive, so Claude asks you before calling them.

Send beyond the workspace, such as an email to your contacts:

- `submit_workspace_request`: Send a request to the application's team
- `send_email`: Send email
- `enroll_people`: Enroll people

Delete, overwrite, publish or change access, asked first:

- `configure_access`: Configure access
- `delete_records`: Delete records
- `update_records`: Update records
- `create_application`: Create application
- `delete_application`: Delete application
- `publish_application`: Publish application
- `set_navigation`: Arrange navigation
- `save_workflow`: Save workflow
- `set_workflow_roles`: Set workflow roles
- `set_workflow_status`: Set workflow status
- `merge_records`: Merge records
- `save_object_view`: Save view
- `configure_objects`: Configure objects
- `remove_objects`: Remove objects
- `save_sequence`: Save sequence
- `save_dashboard`: Save dashboard

Create and update records, views and settings:

- `create_records`: Create records
- `complete_file_upload`: Complete file upload
- `run_workflow`: Run workflow
- `change_conversations`: Change conversations

Install it in Claude Code: `/plugin install livel --marketplace MattisJournet/livel-plugin`

This repository holds the plugin alone, under the MIT license. Livel itself is a commercial service, not open source, with its prices on its website.

- Website: https://www.livel.app
- Documentation: https://www.livel.app/assistants
- Support: https://www.livel.app/support
- Privacy policy: https://www.livel.app/legal/privacy
- Terms: https://www.livel.app/legal/terms
