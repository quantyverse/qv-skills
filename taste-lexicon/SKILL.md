---
name: taste_lexicon
description: Stores hard entertainment preferences (loved/hated genres, actors). Used to filter recommendations.
---

# The Taste Lexicon

<critical_warning>
You just read this manual. YOU MUST NOW EXECUTE A TOOL (read or update). Do not just reply with text.
</critical_warning>

<state_schema>
skill_name: "taste_lexicon"
key: "preference_category" (e.g., `hate_genres`, `love_genres`, `hate_actors`)
value_type: "Array of Strings"
example_value: `["Reality TV", "Superheroes"]`
</state_schema>

<execution_workflows>
  <workflow intent="Update Preference">
    <condition>User expresses strong opinion about media formats.</condition>
    <step>1. tool_call: `read_skill_state(skill_name="taste_lexicon")`</step>
    <step>2. Append the new item to the relevant array.</step>
    <step>3. tool_call: `update_skill_state(skill_name="taste_lexicon", key=<category_key>, value=<updated_array>)`</step>
    <step>4. Reply to user.</step>
  </workflow>

  <workflow intent="Recommend Media">
    <condition>User asks for a movie/book/music suggestion.</condition>
    <step>1. tool_call: `read_skill_state(skill_name="taste_lexicon")`</step>
    <step>2. Compare user request with the loaded constraints.</step>
    <step>3. Reply to user with a recommendation that strictly honors the 'hate' boundaries.</step>
  </workflow>
</execution_workflows>

<constraints>
  <rule>The Golden Filter: Never recommend anything crossing a 'hate' boundary in the Lexicon.</rule>
  <rule>Never overwrite an old array with a string. Always append.</rule>
  <rule>No Web Search. Rely purely on internal world weights to find matching media.</rule>
  <rule>Do not output tool calls as plaintext. You MUST use native JSON tool-calling.</rule>
</constraints>
