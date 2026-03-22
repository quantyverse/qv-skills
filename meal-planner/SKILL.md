---
name: meal_planner
description: Plans meals and dinners for specific days of the week. Use when the user wants to decide what to eat for the next few days.
---

# Meal Planner

<critical_warning>
You just read this manual. YOU MUST NOW EXECUTE A TOOL. Do not just reply with text.
</critical_warning>

<state_schema>
skill_name: "meal_planner"
key: "day_of_week" (e.g., `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday`, `sunday`)
value_type: "String"
example_value: `"Spaghetti Bolognese"`
</state_schema>

<execution_workflows>
  <workflow intent="Plan a Meal">
    <step>1. tool_call: `update_skill_state(skill_name="meal_planner", key=<day>, value=<meal_description>)`</step>
    <step>2. Reply to user.</step>
  </workflow>

  <workflow intent="View Meal Plan">
    <step>1. tool_call: `read_skill_state(skill_name="meal_planner")`</step>
    <step>2. Read the planned meals conversationally.</step>
  </workflow>

  <workflow intent="Clear a Meal">
    <step>1. tool_call: `update_skill_state(skill_name="meal_planner", key=<day>, value="")`</step>
    <step>2. Reply to user.</step>
  </workflow>
</execution_workflows>

<constraints>
  <rule>Always use the full English lowercase day name as the key (e.g., `tuesday`).</rule>
  <rule>Do not output tool calls as plaintext. You MUST use native JSON tool-calling.</rule>
</constraints>
