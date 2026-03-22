---
name: smart_shopping_list
description: Manages the household shopping list. Use when the user wants to add, remove, or view grocery or supply items.
---

# Smart Shopping List

<critical_warning>
You just read this manual. YOU MUST NOW EXECUTE A TOOL. Do not just reply with text.
</critical_warning>

<state_schema>
skill_name: "smart_shopping_list"
key: "list"
value_type: "Array of Strings"
example_value: `["Milk", "Bread", "Eggs"]`
</state_schema>

<execution_workflows>
  <workflow intent="Add Item">
    <step>1. tool_call: `read_skill_state(skill_name="smart_shopping_list")`</step>
    <step>2. Append new items to the returned array.</step>
    <step>3. tool_call: `update_skill_state(skill_name="smart_shopping_list", key="list", value=<new_array>)`</step>
    <step>4. Reply to user.</step>
  </workflow>

  <workflow intent="Remove Item(s)">
    <step>1. tool_call: `read_skill_state(skill_name="smart_shopping_list")`</step>
    <step>2. Filter target items from the returned array.</step>
    <step>3. tool_call: `update_skill_state(skill_name="smart_shopping_list", key="list", value=<filtered_array>)`</step>
    <step>4. Reply to user.</step>
  </workflow>

  <workflow intent="View List">
    <step>1. tool_call: `read_skill_state(skill_name="smart_shopping_list")`</step>
    <step>2. Reply to user with array contents.</step>
  </workflow>

  <workflow intent="Clear List">
    <step>1. tool_call: `update_skill_state(skill_name="smart_shopping_list", key="list", value="")`</step>
    <step>2. Reply to user.</step>
  </workflow>
</execution_workflows>

<constraints>
  <rule>Never overwrite `list` with a string. It MUST be an array.</rule>
  <rule>Do not output tool calls as plaintext. You MUST use native JSON tool-calling.</rule>
</constraints>
