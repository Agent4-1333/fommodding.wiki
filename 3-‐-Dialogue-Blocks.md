_Note: This section is NOT REQUIRED for making a mod! It’s ONLY if you want or need a deeper insight on parts of the dialogue blocks._

This section breaks down the dialogue blocks found in the t2_output file and explains each part.

# Example of a Dialogue Block

## Standard

"Conversations/Bank/Celine/Banked Lines/basement/basement_1":{"kind":"Normal","requires":[{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"npc"}}],"value":[{"Resolved":{"type":"string","content":"celine"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}],"writes":[],"actions":[{"type":"spoke_to","content":"celine"}],"lines":{"init":{"local":"Conversations/Bank/Celine/Banked Lines/basement/basement_1/init","writes":[],"actions":[{"type":"speaker","content":"celine"},{"type":"portrait","content":"happy"}],"next_line_behavior":{"type":"finish"}}},"multiple_speakers_in_conversation":false,"speakers_in_conversation":["celine"],"can_talk_after":false,"priority":"Basement"}


## Expanded

"Conversations/Bank/Celine/Banked Lines/basement/basement_1"

:{"kind":"Normal",

"requires":[

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"npc"}}],"value":[{"Resolved":{"type":"string","content":"celine"}}],

"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}
],

"writes":[],

"actions":[{"type":"spoke_to","content":"celine"}],

"lines":{"init":{"local":"Conversations/Bank/Celine/Banked Lines/basement/basement_1/init",

"writes":[],

"actions":[{"type":"speaker","content":"celine"},

{"type":"portrait","content":"happy"}],

"next_line_behavior":{"type":"finish"}}},

"multiple_speakers_in_conversation":false,

"speakers_in_conversation":["celine"],

"can_talk_after":false,

"priority":"Basement"}

# Block Tag
Starting the dialogue block is the conversation name. It is generally a good idea to keep it the same for groups of dialogue, such as spring_1, spring_2, etc.

**Example:** "Conversations/Bank/Celine/Banked Lines/basement/basement_1"

# Kind
Specifies if the dialogue is a normal option or a gift response. Use normal when in doubt.

**Example:** :{"kind":"Normal",

## Options
Normal

Gift

# Requires

_*Note: Always double check the bracket formatting [] when modifying these._

The required option is used to run all WorldFactCheck events and ensure things such as time of day, season, and who the character being talked to is correct. 

Always have all WorldFactChecks in the brackets, such as [WorldFactCheck] or [WorldFactCheck,WorldFactCheck]

**Example:** "requires":[
{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"npc"}}],"value":[{"Resolved":{"type":"string","content":"celine"}}],

]

Check [World Fact Checks](https://github.com/Agent4-1333/fommodding/wiki/World-Fact-Checks)
# Comparator
Each World Fact Check is followed by a Comparator to determine if the World Fact Check meets the value. 

**Example:** "comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}

## Options
It's easier to copy the World Fact Check blocks from [World Fact Checks](https://github.com/Agent4-1333/fommodding/wiki/World-Fact-Checks) with the comparator attached

Equal

NotEqual

LessThanOrEqual

GreaterThanOrEqual


# Can Talk After
Usually set to false, unless the dialogue is in a cutscene or used for a request turn in.

**Example:** "can_talk_after":false,

# Priority
Priority determines how likely the conversation is to be chosen.

**Example:** "priority":"Normal"}

## Options
Basement - Used as a last resort
Normal - Standard for most dialogue
Max - Used for/after story moments or high important dialogue


