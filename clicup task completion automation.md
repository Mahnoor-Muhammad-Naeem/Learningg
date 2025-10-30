# ClickUp Task Completion Automation

## Overview
This automation workflow tracks ClickUp task completions and automatically sends email notifications to task creators while updating completion timestamps.

## Workflow Description
The automation consists of 4 connected modules that execute sequentially when a task is updated in ClickUp:

### 1. Watch Tasks (Trigger)
- **Module**: `clickup:watchTasks`
- **Purpose**: Monitors ClickUp tasks for any updates/changes
- **Trigger**: Webhook-based, activates when any task in the workspace is modified

### 2. Get Task Details  
- **Module**: `clickup:getATask`
- **Purpose**: Retrieves complete task information using the task ID from the trigger
- **Data Retrieved**: Task name, status, creator details, custom fields, URL, etc.

### 3. Filter Logic
- **Condition**: Task status equals "done" OR "complete" (case-insensitive)
- **Purpose**: Only processes tasks that have been marked as completed
- **Next Steps**: If filter passes, continues to email and field update modules

### 4. Send Email Notification
- **Module**: `google-email:ActionSendEmail` 
- **Recipient**: Task creator (using creator.email from task details)
- **Subject**: "Resolved: {Task Name}"
- **Content**: Includes direct link to the completed task
- **Purpose**: Notifies the original task creator that their task has been completed

### 5. Update Completion Timestamp
- **Module**: `clickup:editATaskWithCustomFieldsAdvanced`
- **Action**: Updates the "Completed At" custom field with current timestamp
- **Field Type**: Date field with time included
- **Purpose**: Records exactly when the task was marked as complete for reporting/tracking

## Technical Details

### Connections Required
- ClickUp API connection (for watching tasks and updating fields)
- Google Gmail connection (for sending email notifications)

### Custom Fields
- A date/time custom field named "Completed At" must exist in the ClickUp workspace
- This field gets automatically populated when tasks are completed

### Webhook Configuration
- ClickUp webhook monitors all task updates in the specified workspace
- Webhook ID: 3262696 (as configured in this implementation)

