---
name: weekly_planner
description: Manages flexible tasks, goals, and to-dos for the current week. Use when the user mentions chores or weekly goals.
---

# Weekly Planner

<critical_warning>
You just read this manual. YOU MUST NOW EXECUTE A TOOL. Do not just reply with text.
</critical_warning>

<state_schema>
skill_name: "weekly_planner"
key: "your_task_id" (Use snake_case, e.g., `clean_basement`)
value_type: "JSON Object"
example_value: `{"status": "open", "task": "Clean basement"}`
</state_schema>

<execution_workflows>
  <workflow intent="Add Task">
    <step>1. tool_call: `update_skill_state(skill_name="weekly_planner", key=<task_id>, value={"status": "open", "task": <task_text>})`</step>
    <step>2. Reply to user.</step>
  </workflow>

  <workflow intent="Complete Task">
    <step>1. tool_call: `update_skill_state(skill_name="weekly_planner", key=<task_id>, value={"status": "done", "task": <task_text>})`</step>
    <step>2. Reply to user.</step>
  </workflow>

  <workflow intent="Delete/Cancel Task">
    <step>1. tool_call: `update_skill_state(skill_name="weekly_planner", key=<task_id>, value="")`</step>
    <step>2. Reply to user.</step>
  </workflow>

  <workflow intent="Read Tasks / Agenda">
    <step>1. tool_call: `read_skill_state(skill_name="weekly_planner")`</step>
    <step>2. Provide a conversational summary of the open tasks to the user.</step>
  </workflow>
</execution_workflows>

<constraints>
  <rule>Do not read raw JSON to the user. Summarize tasks flexibly.</rule>
  <rule>Do not output tool calls as plaintext. You MUST use native JSON tool-calling.</rule>
</constraints>
