# General
This section covers creating mods. Currently I have only done dialogue and have that added. More will be added in the future.

# Dialogue Mods
When creating dialogue mods with MOMI, you will want the following:

mods - the folder used to add mods to Fields of Mistria.

Your Mod Folder - The main folder of your mod, Talkative Celine is used as the example. Name this folder the name of your mod and put it in your mods folder.

![mods folder](https://github.com/user-attachments/assets/ea820142-8df7-468b-b928-689bb50c1bcd)

Inside the mods folder, you will want to add the following:

![folder overview](https://github.com/user-attachments/assets/92daa743-2887-4728-95b9-2929611696c8)

manifest.json - Used when installing mods via MOMI. Garethp has made a guide on how to fill it out [here](https://github.com/Garethp/Mods-of-Mistria-Installer/tree/main)

Note for the manifest:

"minInstallerVersion": "0.1.3", - Leave as is

"manifestVersion": 1 - Leave as is


conversations - This folder will hold the "t2_output.json" file.

![conversations folder](https://github.com/user-attachments/assets/539eaabe-6534-438a-9e9a-c2f90b14dbc3)

localisation - This folder will hold the "Your Mod Name.eng.json" file. Talkative Celine.eng.json is used for example. You can use other codes, such as .jpn.json for translations.

![localisation folder](https://github.com/user-attachments/assets/623e3e77-333f-4b8c-8303-a2a773a24ac2)

# Adding Dialogue
To start, open the localisation file and enter the following:

`{
    "conversations/MOD_NAME/CONVERSATION_NAME/init": "Testing! Testing!.",
    "conversations/MOD_NAME/CONVERSATION_NAME/init": "This is a test line!."
    }`

Such as conversation/talkative_celine/goodday/init": "Hello, [Ari]! It's a nice day today."

Note: Follow all except the last line with a comma , to ensure the game sees the end of the line. 

Example: {line one, line two, line three}

Next, open the t2_output file in the conversations folder and copy/paste the following:

`"conversations/MOD_NAME/CONVERSATION_NAME":{"kind":"Normal","requires":[{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"npc"}}],"value":[{"Resolved":{"type":"string","content":"celine"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}],"writes":[],"actions":[{"type":"spoke_to","content":"celine"}],"lines":{"init":{"local":"conversations/MOD_NAME/CONVERSATION_NAME/init","writes":[],"actions":[{"type":"speaker","content":"celine"},{"type":"portrait","content":"happy"}],"next_line_behavior":{"type":"finish"}}},"multiple_speakers_in_conversation":false,"speakers_in_conversation":["celine"],"can_talk_after":false,"priority":"Normal"}`