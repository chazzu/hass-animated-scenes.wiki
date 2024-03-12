I will use this wiki space to share animations which people have created and want to share.

- [Recommended Setup](#recommended-setup)
  - [Stopping All Animations](#stopping-all-animations)
- [Sample Animations](#sample-animations)
  - [Breathing Red](#breathing-red)
  - [Candlelight](#candlelight)
  - [Glint of Gold](#glint-of-gold)

# Recommended Setup

One way you can set up your animations is using scripts. This makes the animation reusable with multiple lights very easily. Here is a base script to get started with:

```yaml
alias: Start Your Animation
sequence:
  - service: animated_scenes.start_animation
    data:
      # animation config goes here
      name: "{{ identifier }}"
      lights: "{{ lights }}"
mode: single
fields:
  identifier:
    selector:
      text: null
    name: Identifier
    description: A unique identifier for the instance of this scene
    required: true
  lights:
    selector:
      entity:
        multiple: true
        domain: light
    name: Lights
    required: true
```

Now, you can call script.start_your_animation with fields `lights` and `identifier` to start that specific animation, on those lights, with that given name.

## Stopping All Animations

Here is a simple script for stopping all animations:

```yaml
alias: Stop All Animations
sequence:
  - variables:
      animations: "{{ state_attr('sensor.activity', 'active')|list }}"
  - alias: Repeat for each animation
    repeat:
      sequence:
        - alias: Stop animation
          service: animated_scenes.stop_animation
          data:
            name: "{{ repeat.item }}"
      for_each: "{{ animations }}"
mode: single
```

# Sample Animations

## Breathing Red

Lights will change red, and then slowly fade in and out.

```yaml
alias: Start Breathing Red
sequence:
  - service: animated_scenes.start_animation
    data:
      priority: 0
      transition: 3
      change_frequency: 3
      ignore_off: true
      restore: true
      restore_power: true
      change_sequence: true
      animate_brightness: true
      animate_color: false
      colors:
        - color_type: rgb_color
          color:
            - 255
            - 0
            - 0
          brightness: 1
        - color_type: rgb_color
          color:
            - 255
            - 0
            - 0
          brightness: 255
          one_change_per_tick: false
          weight: 10
      name: "{{ identifier }}"
      change_amount: all
      lights: "{{ lights }}"
mode: single
fields:
  identifier:
    selector:
      text: null
    name: Identifier
    description: A unique identifier for the instance of this scene
    required: true
  lights:
    selector:
      entity:
        multiple: true
        domain: light
    name: Lights
    required: true
```

## Candlelight

This is just a basic animation to cycle through some warm colors and feel a bit like you're reading by candlelight. The animation is too slow to give you that flickering effect that Hue has, though.

```yaml
alias: Start Candlelight
sequence:
  - service: animated_scenes.start_animation
    data:
      priority: 0
      transition: 2
      change_frequency: 3
      ignore_off: true
      restore: true
      restore_power: true
      change_sequence: false
      animate_brightness: true
      animate_color: true
      colors:
        - color_type: rgb_color
          color:
            - 255
            - 79
            - 0
          brightness:
            - 50
            - 80
          one_change_per_tick: false
          nearby_colors: 2
          weight: 10
        - color_type: rgb_color
          color:
            - 255
            - 169
            - 0
          brightness:
            - 50
            - 80
          one_change_per_tick: false
          nearby_colors: 1
          weight: 10
      name: "{{ identifier }}"
      change_amount: "1"
      lights: "{{ lights }}"
mode: single
```

## Glint of Gold

To celebrate St. Patrick's Day. This will change most lights to green, but will have a roughly 1/20 chance of turning gold. In practice, if you have 5 lights, this means that usually only one light will be gold some of the time.

```yaml
alias: Start Glint of Gold
sequence:
  - service: animated_scenes.start_animation
    data:
      transition: 1
      change_frequency: 3
      change_amount: all
      ignore_off: true
      restore: true
      restore_power: true
      change_sequence: false
      animate_brightness: true
      animate_color: true
      name: "{{ identifier }}"
      lights: "{{ lights }}"
      colors:
        - color_type: rgb_color
          color:
            - 0
            - 255
            - 0
          brightness:
            - 200
            - 255
          one_change_per_tick: true
          weight: 20
          nearby_colors: 2
        - color_type: rgb_color
          color:
            - 255
            - 215
            - 0
          brightness: 255
          weight: 1
          one_change_per_tick: true
          nearby_colors: 0
        - color_type: rgb_color
          color:
            - 29
            - 219
            - 0
          brightness:
            - 200
            - 255
          one_change_per_tick: false
          weight: 20
          nearby_colors: 2
mode: single
```