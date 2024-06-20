## Integration with Extended OpenAI Conversation
### Getting Started
Check out [Extended OpenAI Conversation](https://github.com/jekalmin/extended_openai_conversation) created by [jekalmin](https://github.com/jekalmin) and make sure you install and set it up correctly. (You'll need an OpenAI API key for this)

> [!IMPORTANT]
With the default prompt template, you need to expose the camera entities you want GPT-4 to see in _Home Assistant Settings > Assist > Expose_

### Examples
**Example 1:** “Is someone at the front door?”
The LLM understands that you want to know about the front door and therefore only passes your front door camera to gpt4vision.  
**Example 2:** “What’s happening around the house?”
The LLM will pass all available cameras to gpt4vision and respond appropriately.

### Overview
1. Take `message `and `entity_ids` as inputs
2. Call gpt4vision with all images at once along with the `message`

> [!NOTE]
> You may also want to change the `provider`, `max_tokens`, `temperature` and `model`. See the README for possible values.


```yaml
- spec:
    name: describe_camera_feed
    description: Get a description whats happening on security cameras around the house
    parameters:
      type: object
      properties:
        message:
          type: string
          description: The prompt for the image analyzer
        entity_ids:
          type: array
          description: List of camera entities
          items:
            type: string
            description: Entity id of the camera
      required:
      - message
      - entity_ids
  function:
    type: script
    sequence:
    - service: gpt4vision.image_analyzer
      data:
        provider: Ollama
        max_tokens: 100
        temperature: 0.3
        image_entity: "{{entity_ids}}"
        message: "{{message}}"
      response_variable: _function_result
```
