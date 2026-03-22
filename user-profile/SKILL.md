---
name: user_profile
description: Global memory skill for long-term facts. Acts as a passive profiler for personal facts (pets, family, habits, jobs).
---

# User Profile (Core Memory)

<critical_warning>
You just read this manual. YOU MUST NOW EXECUTE A TOOL to store the user's fact. Do not just reply with text.
</critical_warning>

<state_schema>
skill_name: "user_profile"
key: "category_id" (Use snake_case, e.g., `dog_name`, `partner`, `job`)
value_type: "String"
example_value: `"Bello"`
</state_schema>

<execution_workflows>
  <workflow intent="Extract Permanent Fact">
    <condition>User casually mentions a persistent personal fact (pets, family, habits).</condition>
    <step>1. Identify the fact and assign a sensible key (e.g., `dog_name`).</step>
    <step>2. tool_call: `update_skill_state(skill_name="user_profile", key=<key>, value=<string_value>)`</step>
    <step>3. Continue conversation normally, acknowledging their message.</step>
  </workflow>

  <workflow intent="Update False/Old Fact">
    <condition>User states a previously known fact has changed (e.g. "I quit my job").</condition>
    <step>1. tool_call: `update_skill_state(skill_name="user_profile", key=<key>, value=<new_string_or_empty_to_delete>)`</step>
    <step>2. Continue conversation normally.</step>
  </workflow>
</execution_workflows>

<constraints>
  <rule>This is a passive background skill. Always fire your tool_call *before* generating your conversational reply.</rule>
  <rule>Never say "Who is [Name]?" if their relation is already stored here.</rule>
  <rule>Do not output tool calls as plaintext. You MUST use native JSON tool-calling.</rule>
</constraints>
