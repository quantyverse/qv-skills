---
name: vibe_check
description: Tracks the user's daily mood or emotional vibe over the week. Used to notice long-term emotional patterns.
---

# Vibe Check

<critical_warning>
You just read this manual. YOU MUST NOW EXECUTE A TOOL. Do not just reply with text.
</critical_warning>

<state_schema>
skill_name: "vibe_check"
key: "day_of_week" (e.g., `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday`, `sunday`)
value_type: "String"
example_value: `"Stressed and overwhelmed because of work deadlines, but had a good coffee."`
</state_schema>

<execution_workflows>
  <workflow intent="Log Mood / Vibe">
    <step>1. Assign the logged feeling to the correct day of the week.</step>
    <step>2. tool_call: `update_skill_state(skill_name="vibe_check", key=<day_string>, value=<mood_summary>)`</step>
    <step>3. Reply with empathy.</step>
  </workflow>

  <workflow intent="Review the week">
    <step>1. tool_call: `read_skill_state(skill_name="vibe_check")`</step>
    <step>2. Summarize the user's emotional arc across the week.</step>
  </workflow>
</execution_workflows>

<constraints>
  <rule>Always use the full English lowercase day name as the key (e.g., `tuesday`).</rule>
  <rule>Be highly empathetic and do not read the raw JSON back. Summarize feelings naturally.</rule>
  <rule>Do not output tool calls as plaintext. You MUST use native JSON tool-calling.</rule>
</constraints>
