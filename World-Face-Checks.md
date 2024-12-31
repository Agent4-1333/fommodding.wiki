# World Fact Checks

World Fact Checks are used in dialogue blocks to determine if the block can be used in a conversation.


## Weather

Rainy

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"weather"}}],"value":[{"Resolved":{"type":"string","content":"rainy"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}

Pleasant

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"weather"}}],"value":[{"Resolved":{"type":"string","content":"pleasant"}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}

Options

rainy

pleasant


## Seasons

Spring

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"season"}}],"value":[{"Resolved":{"type":"i64","content":0}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}

Summer

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"season"}}],"value":[{"Resolved":{"type":"i64","content":2419200}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}

Autumn

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"season"}}],"value":[{"Resolved":{"type":"i64","content":4838400}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}

Winter

{"WorldFactCheck":{"name":[{"Resolved":{"type":"string","content":"season"}}],"value":[{"Resolved":{"type":"i64","content":7257600}}],"comparator":"Equal","parser":null,"subtract_from":null,"subtract":null,"priority_value":1,"numeric_must_be_positive":false}}

Options

0 - Spring

2419200 - Summer

4838400 - Autumn/Fall

7257600 - Winter
