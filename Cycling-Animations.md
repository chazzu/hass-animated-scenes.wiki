This is an advanced blueprint for cycling between scenes. If you have scripts set up as recommended in the [Shared Scenes](/shared-scenes#recommended-setup) page, then this blueprint can help you set it up so that you can use a button or some other trigger to cycle through multiple animations.

First, create the following:

- At least one animation script as laid out on the [Shared Animations](/shared-animations#recommended-setup) page
- A stop script as shown [here](#stop-script)
- A 'Dropdown' helper as documented [here](https://www.home-assistant.io/integrations/input_select/)
- A 'Text' helper as documented [here](https://www.home-assistant.io/integrations/input_text/)
- Import the below blueprint into a yaml file under /config/blueprints/automation

Once you have created your helpers, you should set up the Dropdown helper such that each 'option' in the helper looks like this:
`script.animation_start_script|script.stop_animation` wherein the animation_start_script is the name of an animation you want to cycle through. Note that you can use any script here that accepts identifier and lights.

Now you can go to your Automations and add a new automation using this blueprint. This blueprint was made with my setup in mind, so it looks for an Innovelli Blue lightswitch which sends the "double_up" action to trigger. Once triggered, it determines if the the "sensor" text helper has any content. If it does not, it finds the first item in the Dropdown helper, and runs it. If it does have content, it finds the item in the Dropdown helper that exists after the one stored in the "sensor" text helper.


## Stop Script

This is just an easy way to stop an animation.

```yaml
alias: Stop Animation
sequence:
  - service: animated_scenes.stop_animation
    data:
      name: "{{ identifier }}"
mode: single
```

## Blueprint

```yaml
blueprint:
  name: Cycle Animations
  description: Iterate through shared animations on the given lights
  domain: automation
  input:
    switch:
      name: Light Switch Action
      selector:
        entity:
          domain: sensor
          multiple: true
    scenes_list:
      name: Scenes List
      selector:
        entity:
          domain: input_select
          multiple: false
    scene_tracker:
      name: Scene Tracker
      selector:
        entity:
          domain: input_text
          multiple: false
    lights:
      name: Lights
      selector:
        entity:
          domain: light
          multiple: true

mode: single
    
trigger:
  - platform: state
    entity_id: !input switch
    to: up_double
    variables:
      action: "switch"
  - platform: state
    entity_id: !input lights
    to: "off"
    variables:
      action: "off"
  - platform: state
    entity_id: !input switch
    to: config_single
    variables:
      action: "cancel"
condition: []
action:
  - alias: Setup
    variables:
      scene_tracker: !input scene_tracker
      identifier: "{{ 'shared_scenes_' ~ this.entity_id|regex_replace(find='[^A-Za-z]', replace='_')|lower }}"
      current_scene: "{{ states(scene_tracker) }}"
      scenes_list: !input scenes_list
      options: "{{ state_attr(scenes_list, 'options') }}"
      action: "{{ action if action is defined else 'cancel' }}"
      lights: !input lights
      next_selected: |
        {% set selected=namespace(value='none') %}
        {% if current_scene != 'none' %}
          {% for option in options %}
            {% if option == current_scene and loop.index != loop.length %}
              {% set selected.value=options[loop.index] %}
            {% endif %}
          {% endfor %}
        {% else %}
          {% set selected.value=options[0] %}
        {% endif %}
        {% if triggered_by == 'off' or triggered_by == 'cancel' %}
          {% set selected.value='none' %}
        {% endif %}
        {{ selected.value }}
      next_scene: "{{ next_selected.split('|')[0] }}"
      stop_scene: |
        {% if current_scene != 'None' %}
          {% set split=current_scene.split('|') %}
          {% if split|length > 1 %}
            {{ split[1] }}
          {% else %}
            {{ '' }}
          {% endif %}
        {% else %}
          {{ '' }}
        {% endif %}
  - alias: Stop old scene if necessary
    if:
      - condition: template
        value_template: "{{ stop_scene|length > 0 }}"
    then:
      - service: "{{ stop_scene }}"
        data:
          lights: "{{ lights }}"
          identifier: "{{ identifier }}"
      - delay:
          hours: 0
          minutes: 0
          seconds: 1
          milliseconds: 0
  - alias: Start next scene if applicable
    if:
      - condition: template
        value_template: >-
          {{ (action != 'off') and (action != 'cancel') and
          next_scene|length > 0 and next_scene != 'none' }}
    then:
      - service: "{{ next_scene }}"
        data:
          lights: "{{ lights }}"
          identifier: "{{ identifier }}"
  - alias: If no scene, turn the light normal
    if:
      - condition: template
        value_template: "{{ next_scene == 'none' and action != 'off' }}"
    then:
      - service: light.turn_on
        target:
          entity_id: "{{ lights }}"
        data:
          brightness_pct: 100
          kelvin: 3506
  - alias: Save state
    service: input_text.set_value
    data:
      value: "{{ next_selected if action != 'cancel' and action != 'off' else 'none' }}"
      entity_id: "{{ scene_tracker }}"
```