Here's how I set up Home Assistant to make changes to the espresso recipe values. I only run Home assistant locally, and you can probably reuse the Post commands in other implementations. 

### Create input_text helpers for each value
It's tedious, but you have to create like 30 input texts to store the values in home assistant. Use the names from the rest command. Ex weight1, grind1, tempIn1, etc...)

### Copy the below Rest Command into Home Assistant configurations.yaml
```
#espresso website API calls
rest_command:
  update_espresso:
    url: "http://<serverIP-of-espresso-api-project>:3000/update-texts"
    method: POST
    headers:
      Content-Type: application/json
    payload: '{"weight1": "{{ states(''input_text.weight1'') }}",
    "grind1": "{{ states(''input_text.grind1'') }}",
    "tempIn1": "{{ states(''input_text.tempin1'') }}",
    "soak1": "{{ states(''input_text.soak1'') }}",
    "notes1": "{{ states(''input_text.notes1'') }}",
    "time1": "{{ states(''input_text.time1'') }}",
    "weightOut1": "{{ states(''input_text.weightOut1'') }}",
    "weight2": "{{ states(''input_text.weight2'') }}",
    "grind2": "{{ states(''input_text.grind2'') }}",
    "tempIn2": "{{ states(''input_text.tempIn2'') }}",
    "soak2": "{{ states(''input_text.soak2'') }}",
    "notes2": "{{ states(''input_text.notes2'') }}",
    "time2": "{{ states(''input_text.time2'') }}",
    "weightOut2": "{{ states(''input_text.weightOut2'') }}",
    "weight3": "{{ states(''input_text.weight3'') }}",
    "grind3": "{{ states(''input_text.grind3'') }}",
    "tempIn3": "{{ states(''input_text.tempIn3'') }}",
    "soak3": "{{ states(''input_text.soak3'') }}",
    "notes3": "{{ states(''input_text.notes3'') }}",
    "time3": "{{ states(''input_text.time3'') }}",
    "weightOut3": "{{ states(''input_text.weightOut3'') }}",
    "beanName1": "{{ states(''input_text.beanName1'') }}",
    "beanName2": "{{ states(''input_text.beanName2'') }}",
    "beanName3": "{{ states(''input_text.beanName3'') }}",
    "roastDate1": "{{ states(''input_text.roastDate1'') }}",
    "roastDate2": "{{ states(''input_text.roastDate2'') }}",
    "roastDate3": "{{ states(''input_text.roastDate3'') }}"
    }'
```

### Create a new dashboard 
Create a new dashboard and create an entity for each container, the below code is for the first container. 
```
type: entities
entities:
  - entity: input_text.weight1
  - entity: input_text.grind1
  - entity: input_text.tempin1
  - entity: input_text.soak1
  - entity: input_text.notes1
  - entity: input_text.time1
  - entity: input_text.weightout1
  - entity: input_text.beanname1
  - entity: input_text.roastdate1
'''

### Add a submit button

```
show_name: true
show_icon: true
type: button
tap_action:
  action: perform-action
  perform_action: rest_command.update_espresso
  target: {}
entity: automation.submit_dashboard_espresso_changes
icon: mdi:send
```