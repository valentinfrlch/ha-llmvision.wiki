## Capture an image from a camera entity and ask about it
This script will
1. Get the input (prompt)
2. Capture a snapshot
3. Process the image along with your prompt
Send the response to a tts entity
```yaml
alias: Example
fields:
  prompt:
    selector:
      text: null
    name: prompt
    required: true
sequence:
  - service: camera.snapshot
    metadata: {}
    data:
      filename: >-
        /config/www/tmp/f51fbdc6f87267b1346efccc796dd6c450ff71b66ec5e795921d442a0305a0ac.jpg
    target:
      entity_id: camera.front_door
  - service: gpt4vision.image_analyzer
    metadata: {}
    data:
      max_tokens: 100
      model: gpt-4o
      target_width: 1280
      image_file: >-
        /config/www/tmp/f51fbdc6f87267b1346efccc796dd6c450ff71b66ec5e795921d442a0305a0ac.jpg
      message: "{{ prompt }}"
    response_variable: response
  - service: tts.speak
    metadata: {}
    data:
      cache: true
      media_player_entity_id: media_player.entity_id
      message: "{{response.response_text}}"
    target:
      entity_id: tts.piper
```



## Check for a car in the driveway based on license plates
Thanks to @WouterJN for sharing this script!  
This script can recognize cars based on their license plates.  
You could also use this as a rough blueprint to check if the person at the front door is from UPS, DHL etc.
1. Capture a snapshot on your front door camera
2. Send the image to GPT along with a prompt to check for your license plate
3. Return a JSON with a key `car_in_driveway` which is `true` if a car with your license plate has been detected, `false` otherwise.
4. If the key is `true`, set `input_boolean.car_in_driveway` to true. (You'll need to create the input boolean in the helpers section in Home Assistant).

```yaml
alias: Carport Cam
sequence:
  - service: camera.snapshot
    data:
      filename: /config/www/tmp/carport.jpg
    target:
      entity_id:
        - camera.entity_id
  - service: gpt4vision.image_analyzer
    data:
      max_tokens: 100
      image_file: /config/www/tmp/carport.jpg
      provider: OpenAI
      model: gpt-4o
      target_width: 512
      temperature: 0.5
      detail: low
      message: >-
        Please check if there is a car in the driveway with the license plate "<your_license_plate_number>" and respond with a
        JSON object. The JSON object should have a single key,
        "car_in_driveway," which should be set to true if - and only  if - there is a car with the license number provided above in the 
        driveway and false otherwise.
    response_variable: response
  - choose:
      - conditions:
          - condition: template
            value_template: >-
              {{ (( response.response_text |regex_replace(find='```json

              ', replace='', ignorecase=False) |regex_replace(find='

              ```', replace='', ignorecase=False)  ) |
              from_json).car_in_driveway }}
            enabled: true
        sequence:
          - service: input_boolean.turn_on
            target:
              entity_id: input_boolean.car_in_driveway
            data: {}
    default:
      - service: input_boolean.turn_off
        target:
          entity_id: input_boolean.car_in_driveway
        data: {}
    enabled: true
mode: single
```