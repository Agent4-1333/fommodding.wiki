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



**Always** have all WorldFactChecks in the brackets, such as [WorldFactCheck] or [WorldFactCheck1,WorldFactCheck2]

# Any
The Any option is used to check for multiple of the same World Fact Check, such as if the season is Summer or Autumn.

{"Any":[[WorldFactCheck1,WorldFactCheck2],false]}

{"Any":[[

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"season"}}],"value":[{"Resolved":{"type":"i64","content":2419200}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"season"}}],"value":[{"Resolved":{"type":"i64","content":7257600}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}

],false]}

# NPC
Should be included with every conversation and gift check. Confirms that the player is talking to the correct NPC.

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"npc"}}],"value":[{"Resolved":{"type":"string","content":"celine"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},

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
Similar to Day Time. Used for general dialogue.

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

# Day Time
Used to compare the current time to the entered amount. Still confirming how it works but seems to change by 3600, likely one in game hour.

Greater or equal

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"day_time"}}],"value":[{"Resolved":{"type":"i64","content":57600}}],"comparator":"GreaterThanOrEqual","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},

Less than or equal

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"day_time"}}],"value":[{"Resolved":{"type":"i64","content":50400}}],"comparator":"LessThanOrEqual","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},

## Options
21600

28800

32400

36000

39600

43200

46800

50400

54000

57600

61200

64800

68400

72000

75600

82800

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

# Location and Traveling to/from
Used to check where the NPC is located. Similar to checking the NPCs Activities and Routines.

## At Location
Inn

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"location"}}],"value":[{"Resolved":{"type":"string","content":"inn"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}

## Traveling To Location
General Store

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"celine_is_traveling_to_location"}}],"value":[{"Resolved":{"type":"string","content":"general_store_store"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},

## Traveling From Location
Bathhouse

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"celine_is_traveling_from_location"}}],"value":[{"Resolved":{"type":"string","content":"bathhouse_change_room"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},

# Activities 
Used for seeing what the NPC is doing, similar to seeing the NPCs Routine and where the NPCs Location is. 

Replace celine_activity with the "npc"_activity of the npc you want to check.

## Saturday Stalls
Louis

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"celine_activity"}}],"value":[{"Resolved":{"type":"string","content":"visit_louis_stall"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},

Vera

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"celine_activity"}}],"value":[{"Resolved":{"type":"string","content":"visit_vera_stall"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},

Darcy

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"celine_activity"}}],"value":[{"Resolved":{"type":"string","content":"visit_darcy_stall"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},

Merri

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"celine_activity"}}],"value":[{"Resolved":{"type":"string","content":"visit_merri_stall"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},

## Drinks & Food
Having a drink

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"celine_activity"}}],"value":[{"Resolved":{"type":"string","content":"drink"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},

Eating

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"celine_activity"}}],"value":[{"Resolved":{"type":"string","content":"eat"}}],"comparator":"NotEqual","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},

# Routine
Used to see what the NPC is doing, similar to checking Activities and Locations.

Note: Replace Celine_route with "npc"_route of the npc you want to check. And replace manor_house_gardening with the routine the npc should be doing.

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"celine_routine"}}],"value":[{"Resolved":{"type":"string","content":"manor_house_gardening"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}

## Gardening
Checks to see if Celine is gardening at the manor or her house.

{"Any":[[{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"celine_routine"}}],"value":[{"Resolved":{"type":"string","content":"manor_house_gardening"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"celine_routine"}}],"value":[{"Resolved":{"type":"string","content":"celine_gardening"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}],false]}

## Foraging
Checks to see if Celine is foraging at the Eastern Road or Haydens Farm

{"Any":[[{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"celine_routine"}}],"value":[{"Resolved":{"type":"string","content":"eastern_road_foraging_north"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"celine_routine"}}],"value":[{"Resolved":{"type":"string","content":"haydens_farm_foraging"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}],false]}

# Expiration
There are two parts of the expiration tag. The WorldFactCheck checks if the Dialogue Block is available or has been used. The second part goes into the first write[] option and sets the expiration date for when the Dialogue Block can be used again

Note: Replace MISSING/EXAMPLE/TEXT with the dialogue tag, such as conversation/talkative_celine/goodday

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"MISSING/EXAMPLE/TEXT"}}],"value":[{"Resolved":{"type":"undefined"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":0,"numeric_must_be_positive":false}},

{"name":[{"Resolved":{"type":"string","content":"MISSING/EXAMPLE/TEXT"}}],"value":{"type":"float","content":1.0},"expires":9676800}

## Example

![goodday example](https://github.com/user-attachments/assets/654079e6-ec94-47e8-94e6-be0d46c6e79e)

# Effects
Used after the speaker and portrait section but within the same brackets.

**Example:** "actions":[
{"type":"speaker","content":"celine"},{"type":"portrait","content":"happy"},{"type":"**effect**","content":"**_hearts_**"}
],


Angry

{"type":"effect","content":"angry"}

![angry](https://github.com/user-attachments/assets/e6230b19-4772-4ff4-9215-33ad07ecfb35)

Cheery

{"type":"effect","content":"cheery"}

![cheery](https://github.com/user-attachments/assets/e5cafe37-e46c-4e48-9164-434226952a59)

Drop

{"type":"effect","content":"drop"}

![drop](https://github.com/user-attachments/assets/9f9f085d-ff45-43fe-9a8c-c69f593026b1)

Hearts

{"type":"effect","content":"hearts"}

![hearts](https://github.com/user-attachments/assets/d366bdaa-fea9-4f38-ac21-639177d2a3cb)

Intensity

{"type":"effect","content":"intensity"}

![intensity](https://github.com/user-attachments/assets/80a289de-bab3-459f-ae23-5011fc0b610b)

Loud

{"type":"effect","content":"loud"}

![loud](https://github.com/user-attachments/assets/0f211d75-0c15-4c17-a63f-b1b16f49cca1)

Music Notes

{"type":"effect","content":"music_notes"}

![music notes](https://github.com/user-attachments/assets/37f48c32-404d-4db5-87c4-728abc5c5990)

None
*Not used


Shock

{"type":"effect","content":"shock"}

![shock](https://github.com/user-attachments/assets/f94fe68c-9487-4651-9000-afe74eb6851c)

Sick

{"type":"effect","content":"sick"}

![sick](https://github.com/user-attachments/assets/5e07739d-9dbd-44c3-b092-eb3825d08a98)

Sigh

{"type":"effect","content":"sigh"}

![sigh](https://github.com/user-attachments/assets/2282a12e-1659-4425-ae91-bb7b06d166d5)

Sparkles

{"type":"effect","content":"sparkles"}

![sparkles](https://github.com/user-attachments/assets/b95fc0d2-3c1a-41b2-82fc-6505c87b8afe)

Sparkles Dark

{"type":"effect","content":"sparkles_dark"}

![sparkles dark](https://github.com/user-attachments/assets/e5287dc5-dc12-445c-8628-39a301fceb69)

Surprise

{"type":"effect","content":"surprise"}

![surprise](https://github.com/user-attachments/assets/ebfa1254-2d14-479d-a83e-b93496ddf2d7)

Sweat

{"type":"effect","content":"sweat"}

![sweat](https://github.com/user-attachments/assets/d7619c25-f9c2-4ac1-8dd2-fd4a71c1157b)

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

# Gift Responses
Gift responses use the king Gift, and two main World Fact Checks. Gift Given, and Gift Desire.

Example:

"Conversations/Bank/Celine/Gift Lines/gift_lines/lilac":
{"kind":"**Gift**","requires":[
{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"npc"}}],"value":[{"Resolved":{"type":"string","content":"celine"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},
{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"**gift_given**"}}],"value":[{"Resolved":{"type":"string","content":"_**lilac**_"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}},
{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"**gift_desire**"}}],"value":[{"Resolved":{"type":"string","content":"_**liked**_"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}
],
"writes":[{"name":[{"Resolved":{"type":"string","content":"Conversations/Bank/Celine/Gift Lines/gift_lines/lilac"}}],"value":{"type":"float","content":1.0},"expires":1209600}],"actions":[],"lines":{"init":{"local":"conversations/talkative_celine/gift/lilac/init","writes":[],"actions":[{"type":"speaker","content":"celine"},{"type":"portrait","content":"happy"},{"type":"effect","content":"sparkles"}],"next_line_behavior":{"type":"finish"}}},"multiple_speakers_in_conversation":false,"speakers_in_conversation":["celine"],"can_talk_after":true,"priority":"Normal"}

# Gift Check
Checks the given gift to see if it matches. All gift items are named in the t2_input file.

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"**gift_given**"}}],"value":[{"Resolved":{"type":"string","content":"_**plum_blossom**_"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}

# Gift Desire
_Note: Unsure fully on this part. Just following the code._

Gift desire checks how much the NPC likes the gift and helps ensure the correct dialogue is chosen in response.

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"gift_desire"}}],"value":[{"Resolved":{"type":"string","content":"loved"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}

## Options
loved

liked

neutral

disliked

hated