## Integration with Extended OpenAI Conversation
Check out [Extended OpenAI Conversation](https://github.com/jekalmin/extended_openai_conversation) created by [jekalmin](https://github.com/jekalmin)

This spec by Simone77 [as seen here](https://community.home-assistant.io/t/custom-component-extended-openai-conversation-lets-control-entities-via-chatgpt/636500/229?u=valentinfrlch) allows extended openai conversation to call gpt4vision so you can ask Home Assistant Assist things like:
- whats going on around the house?
- Has there been a delivery today?
- How many parking spots are available?
and so on. 

You will need to write a separate script to save snapshots of your cameras to a folder for gpt4vision to access.

```yaml
- spec:
    name: vision
    description: Analyze images
    parameters:
      type: object
      properties:
        message:
          type: string
          description: Analyze the images as requested by the user
      required:
      - request
  function:
    type: script
    sequence:
    - service: gpt4vision.image_analyzer
      data:
        max_tokens: 400
        message: "{{request}}"
        image_file: |-
          /media/Allarme_Camera.jpg
          /media/Allarme_Sala1.jpg
          /media/Snapshot_Giardino1_20240425-090813.jpg
        provider: OpenAI
        model: gpt-4-vision-preview
        target_width: 1280
        temperature: 0.5
      response_variable: _function_result
```
