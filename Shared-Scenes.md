I will use this wiki space to share scenes which people have created and want to share.

- [Recommended Setup](#recommended-setup)
  - [Stopping All Animations](#stopping-all-animations)

# Recommended Setup

One way you can set up your scenes is using scripts. This makes the scene reusable with multiple lights very easily. Here is a base script to get started with:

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