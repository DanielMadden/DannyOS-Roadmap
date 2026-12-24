# VoiceOS — DannyOS Voice Assistant

**Status:** Proposed / future exploration (not scheduled).

## Goal

Make DannyOS available wherever the user goes through natural, hands-free conversation on a phone, wearable devices, and home endpoints. A dedicated assistant should be able to understand personal context, provide information, and carry out authorized workflows rather than merely answer questions or set timers.

## Inspiration and references

- [Echo Dot Assist introduction — canwe.ai](https://www.instagram.com/reel/DhTM5CJokIY/) — repurposing compatible older Echo hardware as a Home Assistant voice satellite.
- [Mars — Nathan Bolda](https://www.instagram.com/reel/Dgb6BTdAZPr/) — a personal assistant with a distinct voice and personality, using a repurposed Echo Dot and Home Assistant as the interface to connected systems.
- [Echo Dot Assist — Gamer92000](https://github.com/Gamer92000/echo-dot-assist) — open-source project to evaluate for compatible Echo hardware.
- [Echo Dot Assist getting started](https://github.com/Gamer92000/echo-dot-assist/wiki/Getting-started) — upstream setup and device-support documentation.

- [VisionClaude — Frames Explains reel](https://www.instagram.com/reel/DgszdfpBpap/?dmpr=MTNsdnpxMDB6emp3NQ==) — wearable AI assistant inspiration: ask about the world in view and receive spoken answers.
- [VisionClaude — original repository](https://github.com/mrdulasolutions/visionclaude) — open-source iPhone and Meta Ray-Ban camera/voice integration with Claude Code.
- [VisionClaude Glasses — Nathan Bolda fork](https://github.com/nathanbolda/visionclaude-glasses) — updated implementation to evaluate for current Meta SDK compatibility.

## Wearable vision assistant (VisionClaude exploration)

**Goal:** Extend VoiceOS beyond audio into a hands-free, context-aware assistant that can see the user's surroundings when explicitly asked and use authorized DannyOS services to help.

- Prototype with an iPhone camera and Mac-hosted assistant before considering optional Meta Ray-Ban glasses.
- Ask spoken questions about surroundings, identify objects, read or translate signs, and receive spoken responses.
- Explore image-assisted note capture, task creation, and other authorized DannyOS workflows.
- Evaluate the original and updated VisionClaude repositories for compatibility, maintenance, licensing, latency, and security.
- Explore a shared orchestration layer with interchangeable Claude, OpenAI, and local AI backends rather than requiring one model provider for all VoiceOS endpoints.
- Keep visual capture on-demand and clearly indicated; avoid passive recording, minimize retention, and respect bystander privacy.
- Review authentication, transport security, and network exposure before connecting the Mac server to any network. Use trusted local networking for the prototype, and do not expose an unauthenticated service publicly.

This is a future exploration alongside the Echo Dot/Home Assistant project, not a hardware purchase or an implementation commitment. Verify current SDK and developer-mode requirements before choosing glasses.

## Mobile-first, always-available assistant

The primary ambition is a personal AI assistant that travels with the user, not a home-bound smart speaker. The same identity, memory, conversation state, and permission-aware actions should follow the user between home, phone, earbuds, and glasses.

### Portable architecture

- Use an Android phone as the preferred mobile gateway, using its own cellular data or Wi-Fi. Connect supported wearable endpoints through Bluetooth or their documented companion app/SDK; a continuously broadcasting hotspot should not be required for Bluetooth devices.
- Run lightweight invocation, capture, connection management, and permitted offline functions on the phone where feasible. Connect to self-hosted DannyOS services through authenticated, encrypted networking, and route suitable requests to authorized local or cloud models.
- Evaluate a dedicated pocket-sized compute device, battery pack, or mobile hotspot only if phone or wearable constraints justify extra hardware. Avoid adding another device by default.
- Keep the Echo Dot/Home Assistant concept as a home endpoint of the same assistant, rather than a separate assistant.
- Support quick invocation from a headset button, wearable gesture, or supported wake word. Explore Android's [VoiceInteractionService](https://developer.android.com/reference/android/service/voice/VoiceInteractionService) as a possible system-assistant path; verify hardware, lock-screen, permission, and background audio constraints rather than assuming any app can record continuously.
- Aim for all-day availability, not continuous recording or streaming. Prefer local wake detection or explicit invocation; capture only during authorized interactions, indicate active capture, and support mute and pause.
- Handle cellular loss, poor signal, roaming, battery depletion, Bluetooth disconnection, and transitions between Wi-Fi and cellular gracefully. Preserve pending low-risk captures for later sync and clearly distinguish offline, pending, and completed states.
- Test actual battery draw, wake latency, reconnection reliability, and privacy behavior before targeting all-day use.

### Wearable candidates to evaluate

- **[Even Realities G1](https://www.evenrealities.com/g1)** — early everyday smart glasses with a monochrome green heads-up display; inspiration for subtle glanceable information.
- **[Even Realities G2 / Even Hub SDK](https://hub.evenrealities.com/docs/guides/display)** — green binocular display, microphones, touch input, and phone-hosted third-party apps. No built-in camera or speaker; evaluate earbuds or another audio endpoint for private spoken responses.
- **[MentraOS](https://github.com/Mentra-Community/MentraOS)** — open-source smart-glasses platform with a hardware abstraction/SDK; evaluate supported devices and current G2 support for a provider-independent implementation.
- **[Meta Wearables Device Access Toolkit](https://developers.meta.com/wearables/device-access-toolkit/)** — official mobile integration for supported Meta glasses; evaluate device-specific camera, audio, display, and invocation capabilities alongside the VisionClaude experiments.
- **Bluetooth earbuds / headset** — lowest-friction initial audio endpoint. Prototype the mobile assistant before committing to glasses, and preserve a phone-only fallback.

### Target interactions

- Talk to DannyOS without taking a phone out of a pocket; receive a spoken response through a supported audio endpoint.
- See brief reminders, directions, translations, decisions, or workflow status in a glanceable display without needing to open a phone.
- Where a camera is available, explicitly invoke visual assistance for a scene, object, document, or sign.
- Carry conversation context between wearable, phone, and home endpoints without granting every device unrestricted access.

## Intended experience

- A configurable assistant identity, voice, conversation style, and wake word where supported.
- Natural conversation using shared DannyOS context and user-controlled persistent memory.
- Hands-free capture of thoughts, notes, tasks, and reminders.
- Queries about plans, calendars, priorities, and other authorized DannyOS information.
- Trigger approved routines and automations across DannyOS, computers, connected devices, and smart-home services.
- Use Home Assistant for home-device control rather than duplicating its integration layer.
- Support multiple voice and optional vision endpoints, with consistent context and device-specific permissions.
- Use local AI for suitable private and routine workloads; evaluate cloud models (including Claude and ChatGPT) for complex requests when authorized.

## Proposed architecture

Voice endpoint → speech recognition → conversation/orchestration layer → permission-aware DannyOS services and Home Assistant → speech synthesis.

The initial endpoint should be a phone with an optional Bluetooth audio accessory; a computer can host early experiments. Compatible Echo devices are an optional hardware path, not a dependency. Reuse shared platform services described in [Platform Direction](PLATFORM.md).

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
6. Prototype the wearable vision workflow with iPhone and Mac; compare the VisionClaude implementations, then evaluate optional smart glasses and integration with the shared VoiceOS backend.
7. Validate an Android cellular-connected mobile gateway with earbuds and then a wearable display; test reliable invocation, all-day battery, offline behavior, reconnection, and shared context before adding a dedicated tether or compute device.

## Open questions

- Can the vision endpoint use the same permission-aware, provider-independent orchestration layer as home and mobile voice endpoints?
- What capture controls, device compatibility, and authenticated connection model are appropriate for wearable vision?

- Which Echo models are reliably supported, and is a purpose-built Home Assistant voice endpoint a better choice?
- Which speech recognition, synthesis, model routing, and wake-word options offer acceptable responsiveness, privacy, and cost?
- How should the assistant identify the speaker, handle guests, and protect sensitive requests?
- How should voice-triggered actions enter the existing approval and audit workflows?

Hardware modifications may irreversibly damage an Echo. Verify the exact model and upstream guidance before attempting them. Cloud model API costs and credentials are separate considerations from consumer chat subscriptions. No hardware or model choice is final.
