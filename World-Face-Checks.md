World Fact Checks are used to determine weather, seasons, time of day, day of the week, dialogue events, and the character being talked to. Below are a few examples, while all specifics (for viewing and copying) can be found farther in the document.

_Note: The talking to character WorldFactCheck is required for all dialogue as it tells the game who owns the dialogue_


Talking to Celine

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"npc"}}],"value":[{"Resolved":{"type":"string","content":"celine"}}

_*Checks the NPC to ensure it’s Celine_



Winter Season

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"season"}}],"value":[{"Resolved":{"type":"i64","content":7257600}}

_*Checks the Season to be 7257600, the winter season ID_



Friday

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"day_of_the_week"}}],"value":[{"Resolved":{"type":"i64","content":345600}}

_*Checks the Day to be 345600, the ID for Friday_




# Weather

Rainy

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"weather"}}],"value":[{"Resolved":{"type":"string","content":"rainy"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


Pleasant

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"weather"}}],"value":[{"Resolved":{"type":"string","content":"pleasant"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}

## Options

rainy

pleasant


# Seasons

Spring

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"season"}}],"value":[{"Resolved":{"type":"i64","content":0}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


Summer

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"season"}}],"value":[{"Resolved":{"type":"i64","content":2419200}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


Autumn

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"season"}}],"value":[{"Resolved":{"type":"i64","content":4838400}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


Winter

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"season"}}],"value":[{"Resolved":{"type":"i64","content":7257600}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


## Options

0 - Spring

2419200 - Summer

4838400 - Autumn/Fall

7257600 - Winter


# Time of Day

Morning

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"time_of_day"}}],"value":[{"Resolved":{"type":"string","content":"morning"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


Afternoon

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"time_of_day"}}],"value":[{"Resolved":{"type":"string","content":"afternoon"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


Evening

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"time_of_day"}}],"value":[{"Resolved":{"type":"string","content":"evening"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


Night

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"time_of_day"}}],"value":[{"Resolved":{"type":"string","content":"night"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


## Options

morning

afternoon

evening

night


# Day of the Week

Monday

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"day_of_the_week"}}],"value":[{"Resolved":{"type":"i64","content":0}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


Tuesday

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"day_of_the_week"}}],"value":[{"Resolved":{"type":"i64","content":86400}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


Wednesday

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"day_of_the_week"}}],"value":[{"Resolved":{"type":"i64","content":172800}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


Thursday

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"day_of_the_week"}}],"value":[{"Resolved":{"type":"i64","content":259200}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


Friday

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"day_of_the_week"}}],"value":[{"Resolved":{"type":"i64","content":345600}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


Saturday

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"day_of_the_week"}}],"value":[{"Resolved":{"type":"i64","content":432000}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


Sunday

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"day_of_the_week"}}],"value":[{"Resolved":{"type":"i64","content":518400}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}


## Options

0 - Monday

86400 - Tuesday

172800 - Wednesday

259200 - Thursday

345600 - Friday

432000 - Saturday

518400 - Sunday

# Effects
Used after the speaker and portrait section but within the same brackets.
Example: "actions":[
{"type":"speaker","content":"celine"},{"type":"portrait","content":"happy"},{"type":"effect","content":"hearts"}
],


Angry

{"type":"effect","content":"angry"}


Cheery

{"type":"effect","content":"cheery"}


Drop

{"type":"effect","content":"drop"}


Hearts

{"type":"effect","content":"hearts"}


Intensity

{"type":"effect","content":"intensity"}


Loud

{"type":"effect","content":"loud"}


Music Notes

{"type":"effect","content":"music_notes"}


None
*Not used


Shock

{"type":"effect","content":"shock"}


Sick

{"type":"effect","content":"sick"}


Sigh

{"type":"effect","content":"sigh"}


Sparkles

{"type":"effect","content":"sparkles"}


Sparkles Dark

{"type":"effect","content":"sparkles_dark"}


Surprise

{"type":"effect","content":"surprise"}


Sweat

{"type":"effect","content":"sweat"}


## Options

angry

cheery

drop

hearts

intensity

loud

music_notes

none

shock

sick

sigh

sparkles

sparkles_dark

surprise

sweat

