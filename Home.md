# Choreographer API

**POST** /choreographer/choreographer/

Body request:

Response: 200

> `{"fulfillmentMessages": [{"text": {"text": ["Result is saved successfully!"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["The result is already saved!"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["No result found to save!"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["ERROR: Something was wrong!"]}}]}`

**GET** /business_logic_db_layer/search/

GET parameters:
* ordinal
* number
* info
* subject
* path_difficulty
* shop_enum

Response: 200

> `{"fulfillmentMessages": [{"text": {"text": [LIST OF SEARCH]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["No search to show"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["ERROR: Something was wrong!"]}}]}`
