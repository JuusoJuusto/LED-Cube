---
title: "LED Cube"
github: "https://github.com/JuusoJuusto/LED-Cube"
description: "A cube with 6 LED panels. Yes, six. One for each side. That's basically 6 screens having a meeting and deciding to become a cube. It lights up, shows cool stuff, reacts to movement, and serves absolutely no purpose other than looking ridiculously cool.\n\nTechnical specifications:\n- Shape: Cube (surprisingly)\n- Displays: 6 LED panels\n- Intelligence: Questionable\n- Brightness: Yes\n- Dimensions: Cube-shaped\n- Purpose: Because why not?\n\nOkey well real purpose is to look cool obviously and also get more experience with PCB's!"
created_at: "2026-12-26"
total_time: "1h 12m"
---

# December 26, 2026: Component Selection & Schematic Design
<!-- fabricate:entry 7925 -->

## Component Selection

Today I started researching and selecting the electronic components for my LED Cube project.

One of the main decisions was choosing the LEDs. I decided to use WS2812B-2020 V7 individually addressable RGB LEDs. This allows me to control the colour and brightness of every single LED independently.

I also decided on a 5×5 LED matrix for each of the 6 sides of the cube.

## Starting the Schematic

After selecting the main components, I installed KiCad and started working on the electronics schematic.

I'm currently figuring out how all the components should connect, how to distribute power across the six panels, and how to organize everything into a design that can eventually be manufactured as custom PCBs.

I'm also considering how to integrate the electronics with the 3D-printed enclosure.

One of the mechanical features I'm planning is a physical push-button mechanism where the entire panel moves down a few millimetres when pressed, activating a tactile switch underneath it. Ideally, it should work regardless of where on the panel you press.

## Next Steps

- [x] Research and select the main LED component.
- [x] Decide on the 5×5 LED panel configuration.
- [x] Start selecting electronic components.
- [x] Install KiCad and begin schematic development.
- [ ] Finish the complete BOM.
- [ ] Complete the KiCad schematic.
- [ ] Calculate LED power requirements.
- [ ] Design the custom PCBs.
- [ ] Start designing the 3D-printed enclosure.

**Current progress:** Component selection is underway, the LED configuration is decided, and schematic development has officially begun.

More updates soon!
![](https://fabricate.hackclub-assets.com/93f62a7a69ce12706bfa1c847c3fffb764d5cfc207f4d94c387eea143454429f/image-png/N%C3%A4ytt%C3%B6kuva%202026-12-26%20174331.png)

**Total time spent: 1h 12m**
