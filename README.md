# XR Design Guide

How to design AR and VR that people can use without getting tired, lost or sick. Six diagrams, clear numbers with their sources, and checklists to use on your own project.

![Main content belongs in the central 41 degrees of view](docs/01-field-of-view.svg)

| Before you start | |
| --- | --- |
| **Who it's for** | Designers, developers and students planning an AR or VR idea. No code needed |
| **Know first** | Nothing |
| **Why it matters** | If people feel sick or lost, it doesn't matter how good your 3D looks |
| **At the end** | Clear sizes and distances, and checklists you can use on your own project |
| **Time and cost** | About 1 hour, free |

> **About the numbers.** Where a number comes from a platform's own guidance, it is linked. The rest is labelled as a rule of thumb. Test everything on a real person wearing a real headset.

![See it, hit it, stay comfortable, test it, fix one thing](docs/how.jpg)

## Contents

1. [Five rules to remember](#five-rules-to-remember)
2. [Where to put things](#1-where-to-put-things)
3. [How far away](#2-how-far-away)
4. [Buttons and targets](#3-buttons-and-targets)
5. [Text](#4-text)
6. [Moving around](#5-moving-around)
7. [Feedback](#6-feedback)
8. [AR in a real room](#7-ar-in-a-real-room)
9. [Accessibility](#8-accessibility)
10. [Checklists](#checklists)
11. [Testing with people](#testing-with-people)

## Five rules to remember

1. **Never move the camera for the user.** Their head is the camera.
2. **Put the main thing in front, slightly below eye level.**
3. **Make targets bigger than feels necessary.**
4. **Everything must react the moment it is touched.** In the air there is nothing to feel.
5. **Always offer a seated way to do it, with one hand.**

## 1. Where to put things

People turn their eyes easily, their heads less happily, and their bodies only with a reason. Android's XR guidance puts primary content inside the [central 41° of the view](https://developer.android.com/design/ui/xr/guides/visual-design).

| Area | Use it for |
|---|---|
| Central 41° | The thing they came to do |
| Just outside | Status, toolbars, extras |
| Behind them | Atmosphere only. Nobody will find a button there |

**Do** place content when the user arrives, relative to where they are facing.
**Don't** glue panels to their face. A locked panel can't be looked away from. If something must follow, let it drift after them slowly.

## 2. How far away

![Panels are comfortable from 0.75 to 5 metres](docs/02-distance.svg)

Android XR's defaults keep panels between [0.75 m and 5 m from the user](https://developer.android.com/design/ui/xr/guides/spatial-ui). As a rule of thumb, start at 1 to 2 m for reading. Closer than about half a metre, eyes strain to focus, so keep that space for brief, hand-held things.

## 3. Buttons and targets

![A 22 millimetre target with a 12 millimetre gap](docs/03-targets.svg)

| Input | Minimum size | Source |
|---|---|---|
| Finger touching a panel | 22 × 22 mm, with 12 mm between | [Meta, touch](https://developers.meta.com/horizon/design/touch_bp/) |
| Looking with your eyes | 3° of view | [Meta, eyes](https://developers.meta.com/horizon/design/eyes-best-practices/) |
| Android XR panels | 48 dp, and 56 dp recommended | [Android](https://developer.android.com/design/ui/xr/guides/visual-design) |

The target can be bigger than the picture of the button. Keep destructive actions away from common ones, and make them undoable.

**The tired arm problem.** Hold your arm straight out for one minute. That is how your interface feels. Let people rest their elbows: use pointing from the hip, or place controls low.

## 4. Text

![Letters at 1, 2 and 4 metres that all appear the same size](docs/04-text-size.svg)

Letters are measured by the angle they fill, not by points. At 1°, a letter is 17 mm tall at 1 m and 70 mm at 4 m.

- Rule of thumb: 1° for comfortable reading, and no less than about 0.6° for small labels.
- Use medium or bold weights. Thin strokes shimmer.
- Put text on a solid panel. In AR the wall behind may be white, patterned or in sunlight.
- Keep it short. Nobody wants to read paragraphs in a headset.

## 5. Moving around

![Movement methods from most to least comfortable](docs/05-movement.svg)

Sickness mostly comes from eyes that see movement while the body feels none.

- Offer teleport and snap turning by default. Let people switch to smooth movement in settings.
- If you use smooth movement, keep speed constant and darken the edges of the view.
- Never shake, zoom or tilt the view, including in cutscenes.
- Hold the frame rate. A stutter in VR isn't only ugly, it is felt.

## 6. Feedback

![Idle, hover, press, held and off states](docs/06-states.svg)

With no physical button, your design has to answer three questions: *Can I use this? Am I aiming at it? Did it work?*

Use two signals together: a change in shape or light, plus a sound or a vibration. Hands have no vibration, so sound matters more there. Don't rely on colour alone.

## 7. AR in a real room

- **Explain scanning.** Ask people to move the phone slowly, and show them when a surface is found.
- **Add a contact shadow.** Without one, objects look as if they float.
- **Use true size,** and say so. A sofa that can be pinched larger tells the shopper nothing.
- **Expect mess.** Small rooms, glass tables, poor light, pets and other people.
- **Never ask people to walk backwards** or look through the phone while crossing a road.
- **Say what happens to the camera picture** before you ask for permission.

## 8. Accessibility

- Everything works seated and with either hand.
- Nothing needs a fast reaction, unless there is a slower option.
- Captions stay near the speaker and point to sounds outside the view.
- Text size and contrast can be changed.
- Anything done with a gesture can also be done another way.
- No flashing.

The W3C keeps a detailed list of [XR accessibility user requirements](https://www.w3.org/TR/xaur/), and [XR Access](https://xraccess.org) publishes research and examples.

## Checklists

**Before you build**
- [ ] I can say why this needs AR or VR and not a normal screen.
- [ ] I have acted out the main task in a real room, with paper for the panels.
- [ ] I know how much space the user has.

**Comfort**
- [ ] The camera is never moved by the app.
- [ ] Movement and turning can be changed in settings.
- [ ] Nothing important is closer than 0.5 m for long.
- [ ] The frame rate stays steady in the heaviest scene.

**Interaction**
- [ ] Every object has idle, hover, press and off states.
- [ ] Targets are at least 22 mm for touch.
- [ ] It works with one hand, seated.
- [ ] If tracking is lost while holding something, nothing breaks.

**Clarity**
- [ ] A new person knows what to do in the first 10 seconds.
- [ ] Text is readable by someone who isn't on the team.
- [ ] There is always an obvious way out.

## Testing with people

Five people will show you most of the big problems.

1. Ask how they feel **before** they put the headset on, so you can compare afterwards.
2. Give a goal, not instructions: "Find a chair you like and put it by the window."
3. Say nothing. Write down where they look first and where they reach.
4. Stop at once if someone feels unwell. Don't let them push through.
5. Ask: "What did you think would happen?" It is more useful than "Did you like it?"

## Three ideas to try

- **Easy:** Take one phone screen you know and draw where its parts would go in VR.
- **Medium:** Use the checklists on any VR app and write down three problems.
- **Harder:** Test a paper version of your idea on five people, change one thing, and test again.

## Where this is used at work

XR designers use it directly. Developers in small teams make these decisions too, often without a designer.

## Next step

Try the ideas in [WebXR Lessons](https://github.com/chhavi-gg/webxr-lessons), or see the whole route in [the AR/VR path](https://github.com/chhavi-gg/xr-developer-roadmap).

## Official guidance

- [Apple: spatial layout](https://developer.apple.com/design/human-interface-guidelines/spatial-layout)
- [Android XR design](https://developer.android.com/design/ui/xr)
- [Meta design guidelines](https://developers.meta.com/horizon/design/)

## Licence

MIT. See [LICENSE](LICENSE). The linked guidelines belong to their publishers. Numbers were checked in December 2026.

Headset photo on the cover: "Vision Pro - Facing right" by Hay Kranen, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), from [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Vision_Pro_-_Facing_right.jpg), cropped and placed on white.
