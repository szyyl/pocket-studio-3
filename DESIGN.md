# Pocket Studio 3 Design System

Use this file as the source of truth when continuing the current design in Stitch.
This is an existing design system. Extend it instead of restarting from a generic template.

## Product Intent

Pocket Studio 3 is a premium mobile creative camera concept.
It should feel cinematic, tactile, focused, and slightly futuristic.

The product is a hybrid of:

- an iPhone-like camera shell
- an AI prompt interface
- a floating visual canvas of circular media cards

## Core Visual Identity

- Present the experience inside a black phone shell
- Keep the top Dynamic Island style capsule
- Keep the subtle green camera/live indicator
- Use a dark, moody, premium aesthetic
- Use circular media cards as the main visual language
- Use a frosted dark prompt bar near the bottom

Do not turn this into a dashboard, feed, or generic SaaS app.

## Current Layout Model

Device frame:

- 390 x 844
- shell background: `#000000`
- shell radius: `40px`
- inset ring: dark charcoal

Three main regions:

- top camera chrome
- center stage for floating circular cards
- bottom prompt bar

The stage should remain the visual center of the screen.

## Color Palette

Core:

- black: `#000000`
- charcoal: `#1e1e1e`
- border charcoal: `#222222`
- page gray: `#f0f0f0`
- white: `#ffffff`

Accents:

- active mode yellow: `#f5c518`
- live indicator green: `#34C759`

Transparent layers:

- glass panel: `rgba(30, 30, 30, 0.85)`
- stronger gang-mode glass: `rgba(50, 50, 50, 0.95)`
- soft icon white: `rgba(255, 255, 255, 0.6)`
- placeholder white: `rgba(255, 255, 255, 0.7)`
- thin glass border: `rgba(255, 255, 255, 0.15)`

## Primary Components

### Phone Shell

- always centered
- black matte feel
- strong visual separation from outer page background

### Stage

- full area inside the phone frame
- center-based composition
- supports scaling during state changes

### Rock Cards

These are the core objects in the interface.

- perfect circles
- current size in focus mode: `300 x 300`
- image fill with `background-size: cover`
- strong soft shadow
- never convert these into rectangles

### Prompt Bar

- centered near bottom
- dark frosted pill
- current width: around `320px`
- radius: `30px` in single mode, `20px` in gang mode
- left action: camera
- right actions: mic and plus

### Camera Chrome

- subtle top controls
- mode labels such as `超级夜景`
- active mode highlight in yellow
- should fade back in expanded mode instead of disappearing

## Interaction States

### Single Mode

- one hero rock centered
- side rocks peek in from left and right
- horizontal drag changes the active rock

### Gang Mode

- stage scales down to about `0.65`
- camera chrome fades to low opacity
- five rocks form a loose circular cluster
- prompt bar shifts slightly lower
- tapping a rock returns to focused mode

Important:

- arrangement should feel spatial and curated
- slight rotations matter
- do not make it a rigid grid

## Motion Principles

- motion should feel physical, not mechanical
- prefer transform and opacity transitions
- state change should feel like zooming out into a constellation
- return should feel like selecting a hero object and re-centering it

Current timing cues:

- base transition around `0.6s`
- expanded transition around `0.8s`

## What Must Not Change

- do not remove the black phone-shell framing
- do not replace circular cards with rectangular cards
- do not turn the UI into a dashboard or settings-heavy app
- do not brighten it into a generic white interface
- do not remove the camera-like atmosphere

## Good Next Screens To Extend

- generation results
- asset detail view
- capture to edit transition
- multi-output selection
- style preset picker
- progress / rendering state

## Implementation Reference

Primary reference file:

- `rock-demo/index.html`

## One-Paragraph Summary For Stitch

Pocket Studio 3 is a premium dark-mode mobile creative camera concept. Keep the black iPhone-like shell, circular floating media cards, subtle camera chrome, and frosted bottom prompt bar. The interface should feel cinematic, tactile, and spatial. Extend the current design system rather than replacing it with a generic modern app layout.
