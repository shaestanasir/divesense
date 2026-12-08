# DiveSense: A Button-Operated App for Recreational Divers

**Individual project:** University of Greenwich, COMP1649 Human-Computer Interaction and Design

DiveSense is a phone app for snorkelers and amateur scuba divers. The phone goes inside a waterproof case with **three physical buttons: UP, OK and DOWN**. Underwater, the touchscreen is switched off and the buttons control everything. Back on the surface, touch turns on again.

👉 **[Open the clickable Figma prototype]([FIGMA_LINK](https://www.figma.com/proto/H05LyTlQGvQQlpFufOUPr8/DiveSense_Prototype_001421798?node-id=0-1&t=AczWvFYhFRbvQ1tp-1))**

## The problem

Touchscreens hardly work underwater, especially through a waterproof case and with gloves on. Divers are also busy: they have to control their buoyancy, watch their buddy and keep an eye on depth and air. So the app has to be quick to read and very simple to control.

## The design

I designed three journeys for a persona called Maya, a new Open Water diver:

1. **Before the dive:** plan the dive and do a 5-step buddy check. "Start dive" stays locked until all 5 checks are ticked.
2. **During the dive:** see depth, air and ascent rate at a glance. Press OK to take a photo, then tag what you saw (Turtle, Fish, Coral or Other). If you rise too fast, an amber "SLOW" warning turns into a red "SLOW DOWN" alert, and a countdown helps you hold a 5 m safety stop.
3. **After the dive:** touch turns back on, and you see a summary of your dive plus badges for diving safely.

### Storyboard
![Storyboard of Maya's reef dive](fig2-storyboard.png)

### Surface screens (touch on)
<img src="fig8-home.png" width="200"> <img src="fig8-predive.png" width="200"> <img src="fig8-summary.png" width="200"> <img src="fig8-badge.png" width="200">

### Underwater screens (buttons only)
<img src="fig9-camera.png" width="200"> <img src="fig9-tag.png" width="200"> <img src="fig9-alert.png" width="200"> <img src="fig9-safetystop.png" width="200">

### How the screens connect
![Prototype flow in Figma](fig7-flow.png)

## How research shaped it

- I read **8 sources** on underwater interaction and mental workload.
- A study on typing underwater (Čejka et al., 2021) showed that touch through a case and gloves works badly. That's why DiveSense uses large physical buttons.
- Research on working memory (Sweller, 1988) led to **one decision per screen**, big single readings and short prompts like "OK = I'm slowing down".
- I used **Norman's 5 design principles**: visibility, feedback, constraints, consistency and affordance. For example, the button meanings are always shown in a bar at the top, and warnings use text and icons as well as colour.

## What I did

- Built a **clickable mid-fidelity Figma prototype with 20+ screens** covering all 3 journeys
- Made a **storyboard**, a light theme for the surface and a dark theme for underwater, and reusable components
- Found and fixed 5 design issues, such as a warning banner that covered the depth reading
- Planned a **12-person usability study** comparing buttons with touch while wearing gloves, measuring task time, errors, workload (NASA-TLX) and ease of use (SUS)
- Wrote all the study materials: information sheet, consent form, task script, questionnaires and interview guide

## Limitations

The prototype uses made-up data. In Figma, the buttons are tapped on screen, so it can't test real buttons in water. The study has been planned but not run yet.

## Built with

Figma
