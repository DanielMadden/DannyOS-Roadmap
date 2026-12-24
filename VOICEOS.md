# VoiceOS — DannyOS Voice Assistant

**Status:** Proposed / future exploration (not scheduled).

## Goal

Make DannyOS accessible through natural, hands-free conversation on a phone and eventually throughout the home. A dedicated assistant should be able to understand personal context, provide information, and carry out authorized workflows rather than merely answer questions or set timers.

## Inspiration and references

- [Echo Dot Assist introduction — canwe.ai](https://www.instagram.com/reel/DhTM5CJokIY/) — repurposing compatible older Echo hardware as a Home Assistant voice satellite.
- [Mars — Nathan Bolda](https://www.instagram.com/reel/Dgb6BTdAZPr/) — a personal assistant with a distinct voice and personality, using a repurposed Echo Dot and Home Assistant as the interface to connected systems.
- [Echo Dot Assist — Gamer92000](https://github.com/Gamer92000/echo-dot-assist) — open-source project to evaluate for compatible Echo hardware.
- [Echo Dot Assist getting started](https://github.com/Gamer92000/echo-dot-assist/wiki/Getting-started) — upstream setup and device-support documentation.

## Intended experience

- A configurable assistant identity, voice, conversation style, and wake word where supported.
- Natural conversation using shared DannyOS context and user-controlled persistent memory.
- Hands-free capture of thoughts, notes, tasks, and reminders.
- Queries about plans, calendars, priorities, and other authorized DannyOS information.
- Trigger approved routines and automations across DannyOS, computers, connected devices, and smart-home services.
- Use Home Assistant for home-device control rather than duplicating its integration layer.
- Support multiple voice endpoints, with consistent context and device-specific permissions.
- Use local AI for suitable private and routine workloads; evaluate cloud models (including Claude and ChatGPT) for complex requests when authorized.

## Proposed architecture

Voice endpoint → speech recognition → conversation/orchestration layer → permission-aware DannyOS services and Home Assistant → speech synthesis.

The initial endpoint should be a phone or existing computer. Compatible Echo devices are an optional hardware path, not a dependency. Reuse shared platform services described in [Platform Direction](PLATFORM.md).

## Security, privacy, and accessibility

- Local processing where practical; disclose when audio or context is sent to a cloud provider.
- Minimize audio retention, support conversation-memory review and deletion, and provide a reliable microphone mute.
- Identify listening, processing, success, and failure states with adjustable audio/visual feedback.
- Keep device and service credentials separately secured; grant narrowly scoped access with revocation and auditing.
- Avoid reading private information aloud in shared spaces by default.
- Require explicit confirmation or a suitable authenticated approval step for purchases, messages, financial actions, security changes, and other consequential operations.
- Support interruption, cancellation, and recovery without repeating the entire request.

## Suggested delivery sequence

1. Research supported Echo models, firmware, unlocking risks, and maintained alternatives. Test the Home Assistant voice pipeline on a phone first.
2. Prototype speech input/output and a configurable assistant identity with a local or authorized cloud model.
3. Connect read-only DannyOS context and low-risk capture actions (notes, tasks, and reminders).
4. Add permission-aware Home Assistant and DannyOS workflow execution with clear approval boundaries and action history.
5. Test compatible dedicated hardware on a spare device, then evaluate multi-room deployment.

## Open questions

- Which Echo models are reliably supported, and is a purpose-built Home Assistant voice endpoint a better choice?
- Which speech recognition, synthesis, model routing, and wake-word options offer acceptable responsiveness, privacy, and cost?
- How should the assistant identify the speaker, handle guests, and protect sensitive requests?
- How should voice-triggered actions enter the existing approval and audit workflows?

Hardware modifications may irreversibly damage an Echo. Verify the exact model and upstream guidance before attempting them. Cloud model API costs and credentials are separate considerations from consumer chat subscriptions. No hardware or model choice is final.
