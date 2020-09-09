# Choreographer API

**POST** /choreographer/choreographer/

Body request:

```json
{
  "responseId": "", 
  "queryResult": {
     "queryText": "", 
     "parameters": {
        "subject": "", 
        "poi_activity_from": "", 
        "comune": "", 
        "checkin": "", 
        "region": "", 
        "poi_activity_to": "", 
        "path_number": "", 
        "information": [], 
        "shop_enum": "", 
        "path_difficulty": [], 
        "info_equipment": ""
      }, 
      "allRequiredParamsPresent": "", 
      "fulfillmentText": "The service is not available.", 
      "fulfillmentMessages": [
         {
            "text": {
                      "text": ["The service is not available."]
                    }
         }], 
      "outputContexts": [
        {
            "name": "projects/travelando-yeavpa/agent/sessions/6ceee97b-be59-3412-8d99-4410d06b5206/contexts/conversation_context",
            "lifespanCount": 5, 
            "parameters": {
                  "subject": "", 
                  "subject.original": "", 
                  "poi_activity_from": "", 
                  "poi_activity_from.original": "", 
                  "comune": "", 
                  "comune.original": "", 
                  "checkin": "", 
                  "checkin.original": "", 
                  "region": "", 
                  "region.original": "", 
                  "poi_activity_to": "", 
                  "poi_activity_to.original": "", 
                  "path_number": "", 
                  "path_number.original": "", 
                  "information": [], 
                  "information.original": [], 
                  "shop_enum": "", 
                  "shop_enum.original": "", 
                  "path_difficulty": [], 
                  "path_difficulty.original": [], 
                  "info_equipment": "", 
                  "info_equipment.original": ""
            }
        }, 
        {
          "name": "projects/travelando-yeavpa/agent/sessions/6ceee97b-be59-3412-8d99-4410d06b5206/contexts/__system_counters__", 
          "parameters": {
              "no-input": 0.0, 
              "no-match": 0.0, 
              "subject": "", 
              "subject.original": "", 
              "poi_activity_from": "", 
              "poi_activity_from.original": "", 
              "comune": "", 
              "comune.original": "", 
              "checkin": "", 
              "checkin.original": "", 
              "region": "", 
              "region.original": "", 
              "poi_activity_to": "", 
              "poi_activity_to.original": "", 
              "path_number": "", 
              "path_number.original": "", 
              "information": [], 
              "information.original": [], 
              "shop_enum": "", 
              "shop_enum.original": "", 
              "path_difficulty": [], 
              "path_difficulty.original": [], 
              "info_equipment": "", 
              "info_equipment.original": ""
            }
     }], 
     "intent": {"name": "projects/travelando-yeavpa/agent/intents/33f9f46a-1893-4e64-be1f-71fe5bb63888", "displayName": ""},   
     "intentDetectionConfidence": 0.73475534, "languageCode": "en"
  }, 
  "originalDetectIntentRequest": {
      "source": "telegram", 
      "payload": {
            "data": {
                "date": 1599585655.0, 
                "from": {"language_code": "en", "id": 0, "username": "", "first_name": ""}, 
                "text": "", 
                "message_id": 680.0, 
                "chat": {"type": "private", "id": "0"}
              }
        }
  }, 
  "session": "projects/travelando-yeavpa/agent/sessions/6ceee97b-be59-3412-8d99-4410d06b5206"
}
```

Response: **200**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["LIST OF RESULTS"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["LIST OF SEARCHES"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No results to show"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No search to show"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["Result is saved successfully!"]
     }
  }] 
}
```

or 

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["Search is saved successfully!"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["The result is already saved!"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["The search is already saved!"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No result found to save!"]
     }
  }] 
}
```


or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No search found to save!"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["The result is successfully deleted!"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["The search is successfully deleted!"]
     }
  }] 
}
```
or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No result to delete"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No search to delete"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["Result not found!"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["Search not found!"]
     }
  }] 
}
```

or

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["ERROR: Something was wrong!"]
     }
  }] 
}
```
