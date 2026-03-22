---
name: fridge_tracker
description: Keeps track of leftover food items in the fridge that need to be eaten soon to reduce food waste.
---

# Fridge Tracker

<critical_warning>
You just read this manual. YOU MUST NOW EXECUTE A TOOL. Do not just reply with text.
</critical_warning>

<state_schema>
skill_name: "fridge_tracker"
key: "perishables"
value_type: "Array of Strings"
example_value: `["Half an onion", "Leftover Lasagna"]`
</state_schema>

<execution_workflows>
  <workflow intent="Add Leftover">
    <step>1. tool_call: `read_skill_state(skill_name="fridge_tracker")`</step>
    <step>2. Append new items to the returned array.</step>
    <step>3. tool_call: `update_skill_state(skill_name="fridge_tracker", key="perishables", value=<new_array>)`</step>
    <step>4. Reply to user.</step>
  </workflow>

  <workflow intent="Eat Leftover (Remove from fridge)">
    <step>1. tool_call: `read_skill_state(skill_name="fridge_tracker")`</step>
    <step>2. Remove the eaten item from the returned array.</step>
    <step>3. tool_call: `update_skill_state(skill_name="fridge_tracker", key="perishables", value=<filtered_array>)`</step>
    <step>4. Reply to user.</step>
  </workflow>

  <workflow intent="Check Fridge">
    <step>1. tool_call: `read_skill_state(skill_name="fridge_tracker")`</step>
    <step>2. Suggest meals utilizing the items in the array.</step>
  </workflow>
</execution_workflows>

<constraints>
  <rule>Never overwrite `perishables` with a flat string. It MUST be an array.</rule>
  <rule>Do not output tool calls as plaintext. You MUST use native JSON tool-calling.</rule>
</constraints>
