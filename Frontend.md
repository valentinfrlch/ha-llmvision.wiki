# Cards
## Vertical Stack In Card
<p align="center">
<img src="https://github.com/user-attachments/assets/5626fa32-4714-4c19-9f9a-b332ca91169b" width="60%">
</p>


```
type: custom:vertical-stack-in-card
cards:
  - type: tile
    entity: script.analyze_front_door
    icon_tap_action:
      action: toggle
    vertical: false
  - type: markdown
    content: '{{states("input_text.llmvision_response")}}'
```
### Requirements:
**Vertical Stack-In Card**:  
https://github.com/ofekashery/vertical-stack-in-card  
**Text Input helper:**  
Go to _Settings>Devices&Services>Helpers_ and create a `input_text` helper.  
**Script:**  
This script is required to set the text input helper to the response:
```
alias: Analyse Front Door
sequence:
  - service: llmvision.image_analyzer
    data:
      provider: OpenAI
      detail: low
      temperature: 0.5
      message: Is a person or a package at the front door?
      image_entity:
        - camera.front_door
      max_tokens: 60
    response_variable: response
  - service: input_text.set_value
    metadata: {}
    data:
      value: "{{response.response_text}}"
    target:
      entity_id: input_text.llmvision_response
description: ""
icon: mdi:cube-scan
```