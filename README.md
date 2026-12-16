<div align="center">

# Gruha · ಗೃಹ

### A smartphone that listens, understands and helps.

**What if using a smartphone was as simple as talking to someone you trust?**

[![Android](https://img.shields.io/badge/Android-8.0%2B-1746A2?style=for-the-badge&logo=android&logoColor=white)](#getting-started)
[![Kotlin](https://img.shields.io/badge/Kotlin-Native-14213D?style=for-the-badge&logo=kotlin)](#technology-stack)
[![Stage](https://img.shields.io/badge/Stage-Early%20development-E1E9F9?style=for-the-badge&labelColor=1746A2&color=E1E9F9)](#roadmap)

[Explore the experience](#meet-gruha) · [See the designs](docs/GRUHA_DESIGNS.md) · [Under the hood](#how-it-works) · [Build locally](#getting-started)

<a href="docs/GRUHA_DESIGNS.md"><img src="docs/gruha/mvp-1.jpg" width="920" alt="Explore Gruha's accessible mobile interface concepts"></a>

*An accessible, voice-first Android assistant for older adults and people with limited digital literacy.*

</div>

---

## Imagine this.

Your grandmother wants to send you a message. She knows exactly what she wants to say, but finding the right app, contact and button is another story.

**Why should she have to learn the phone's language when the phone could learn hers?**

Gruha aims to bridge that gap: speak naturally, let the assistant navigate, and stay in control.

## Meet Gruha

<table>
<tr>
<td width="50%" valign="top">

### 🎙️ Just speak

“Send a message to my daughter.”

Voice-first interaction and screen control are the foundation of the experience.

<a href="docs/gruha/mvp-3.jpg"><img src="docs/gruha/mvp-3.jpg" alt="Voice interaction concepts"></a>
</td>
<td width="50%" valign="top">

### 👁️ Understand the world

“Read this appointment slip aloud.”

Planned camera assistance for reading, translation and everyday objects.

<a href="docs/gruha/features-2.jpg"><img src="docs/gruha/features-2.jpg" alt="Camera assistance concepts"></a>
</td>
</tr>
<tr>
<td valign="top">

### 🤝 Help from someone you trust

“Ask my family to help me.”

Planned consent-based family assistance and accessible service navigation.

<a href="docs/gruha/mvp-4.jpg"><img src="docs/gruha/mvp-4.jpg" alt="Trusted help concepts"></a>
</td>
<td valign="top">

### 🧭 Find your way

“Help me get to the pharmacy.”

Planned and evolving guidance for everyday digital services and travel.

<a href="docs/gruha/features-5.jpg"><img src="docs/gruha/features-5.jpg" alt="Navigation concepts"></a>
</td>
</tr>
</table>

*The illustrations above are proposed designs, not screenshots of the current build. Select any image to inspect it.*

## Explore the experience

<details>
<summary><b>01 · First time using Gruha — onboarding and language selection</b></summary>

![Onboarding concepts](docs/gruha/mvp-2.jpg)

</details>
<details>
<summary><b>02 · Everyday conversations and phone control</b></summary>

![Phone control concepts](docs/gruha/features-4.jpg)

</details>
<details>
<summary><b>03 · Communication and suspicious-message guidance</b></summary>

![Communication and safety concepts](docs/gruha/features-3.jpg)

</details>
<details>
<summary><b>04 · Accessible settings and alternative assistant designs</b></summary>

![Settings](docs/gruha/mvp-5.jpg)
![Alternative designs](docs/gruha/mvp-6.jpg)

</details>
<details>
<summary><b>05 · All real-world feature scenarios</b></summary>

![Feature scenarios](docs/gruha/features-1.jpg)

</details>

**[Discover all 25 interface concepts →](docs/GRUHA_DESIGNS.md)**

---

## From vision to reality

> **Where we are today:** Gruha builds on the open-source Jarvis Android assistant. The inherited voice and phone-control engine is present in the repository. Gruha branding, regional-language expansion, camera assistance, family support and safety features are planned or in development. The APK may still show the original name and wake phrase. Target-device testing remains necessary.

<details>
<summary><b>See the existing Android foundation — original Jarvis screenshots</b></summary>

### Jarvis — existing Android foundation

These are the original upstream project screenshots, showing the inherited app before the Gruha redesign.

<p align="center">
  <img src="docs/images/home.png" alt="Jarvis home" width="175" />
  <img src="docs/images/models.png" alt="Jarvis models" width="175" />
  <img src="docs/images/settings.png" alt="Jarvis settings" width="175" />
  <img src="docs/images/downloads.png" alt="Jarvis speech-model setup" width="175" />
</p>

**Existing floating task assistant**

<p align="center">
  <img src="docs/images/island-listening.png" alt="Listening for a voice command" width="280" />
  <img src="docs/images/island-speaking.png" alt="Responding to a voice command" width="280" />
</p>

<p align="center">
  <img src="docs/images/island-expanded.png" alt="Expanded Jarvis task overlay showing a WhatsApp command and progress" width="540" />
</p>

<p align="center"><img src="docs/images/onboarding.png" width="220" alt="Onboarding"><img src="docs/images/model-edit.png" width="220" alt="Model setup"></p>

Source: [judejulius/jarvis](https://github.com/judejulius/jarvis). These images document the upstream app; they do not imply that all Gruha concepts are implemented.


</details>

## What can Gruha do?

| Feature | Experience | Status |
| --- | --- | --- |
| Voice interaction | Speak a natural command and listen to the response | Upstream foundation |
| Screen control | Open apps, tap buttons, scroll, swipe and type | Upstream foundation |
| Floating assistant | See the current task and stop execution while using another app | Upstream foundation |
| Guided navigation | Highlight relevant controls and guide users through supported settings | Upstream foundation |
| Conversation and routines | Follow-up commands, local routines and calendar drafts | Upstream foundation |
| Regional languages | Improve Kannada, Hindi, English and additional Indian-language support | Planned expansion |
| Accessible interface | Large controls, readable text and a royal-blue-and-ivory design | Planned redesign |
| Camera assistance | Read documents, translate signs and identify objects | Planned |
| Digital services | Assist with directions, ticket booking and everyday service workflows | Planned integration and testing |
| Message safety | Explain potentially suspicious messages and offer safe next steps | Planned |
| Family assistance | Request consent-based help from a trusted family member | Planned |

Upstream functionality is inherited from Jarvis and still needs to be tested on Gruha's target devices. Planned features describe the intended product, not completed integrations.

## Try imagining these commands

- **Communication:** “Help me send a message to my daughter.”
- **App navigation:** “Open my photos and find yesterday's pictures.”
- **Phone settings:** “Show me how to make the text larger.”
- **Travel:** “Help me find the way to the pharmacy.”
- **Daily routines:** “Remind me to water the plants every morning.”
- **Camera (planned):** “Read this appointment slip aloud.”
- **Family support (planned):** “Ask my daughter to help me with this screen.”

For consequential actions, the intended experience is to preview the action and ask for explicit user confirmation. Availability depends on the Android version, application, permissions and model configuration.

## How it works

```mermaid
flowchart TD
    A["User speaks a command"] --> B["Wake detection and speech recognition"]
    B --> C["Task planner"]
    C --> D["Read current screen and accessible UI elements"]
    D --> E["Select next action"]
    E --> F{"Confirmation needed?"}
    F -->|Yes| G["Ask user to review or confirm"]
    F -->|No| H["Execute permitted Android action"]
    G -->|Approved| H
    G -->|Declined| K["Stop or request clarification"]
    H --> I{"Task complete?"}
    I -->|No| D
    I -->|Yes| J["Show progress and speak result"]
```

The inherited engine combines Android AccessibilityService with a tool-calling AI model. It reads the available UI hierarchy, selects an action, executes it and observes the screen again. Narrow, deterministic actions can also run without an external AI model.

The floating task overlay keeps the assistant available while the user works in another application. An explicit stop control lets the user interrupt ongoing tasks.

## Technology stack

| Layer | Technology |
| --- | --- |
| Mobile application | Kotlin, Android SDK, Material Components |
| Screen understanding and execution | Android AccessibilityService, accessibility tree, optional screen capture |
| Wake phrase and speech recognition | sherpa-onnx, streaming Zipformer, Android speech recognition fallback |
| Voice output | Kokoro, Android Text-to-Speech and optional cloud voices |
| Agent and model integration | Tool-calling LLMs; configured OpenAI-compatible or Anthropic endpoints |
| Local model options | Supported on-device runtime or local Ollama / LM Studio endpoints |
| Planned camera features | Camera input, OCR and multimodal AI |
| Planned family support | Consent-based remote guidance and trusted-contact workflows |

## Design direction

Gruha is intended to use large, clearly labelled interactive elements, simple language, visible progress, high contrast and voice feedback.

| Color | Hex |
| --- | --- |
| Royal blue | `#1746A2` |
| Light blue | `#E1E9F9` |
| Ivory | `#F8F6EF` |
| Dark navy | `#14213D` |

The current user interface is inherited from Jarvis until the Gruha redesign is implemented.

## Getting started

### Requirements

- Android Studio with JDK 17 or newer and Android SDK API 35.
- Android 8.0 (API 26) or newer on a device or emulator.
- A compatible AI provider or configured local model for agentic tasks.
- Microphone and phone-control permissions, with informed user consent.

### Clone and build (Windows PowerShell)

```powershell
git clone https://github.com/lochanharishwar/Mane-Mobile-Helper.git
cd Mane-Mobile-Helper
.\gradlew.bat assembleDebug
```

Open the repository in Android Studio to sync Gradle, select a connected Android device or emulator, and run the app. The first build and first-time voice setup may download required dependencies and speech models.

### Test

```powershell
.\gradlew.bat testDebugUnitTest
.\gradlew.bat lintDebug
```

The upstream setup details and architecture are available in [docs/INSTALL.md](docs/INSTALL.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and the [original Jarvis repository](https://github.com/judejulius/jarvis).

### Current project structure

```text
app/
  src/main/java/com/jarvis/assistant/
    agent/          AI task planning and tool execution
    accessibility/  Screen reading and interaction
    voice/          Speech input and output
    service/        Background assistant lifecycle
    ui/             Android screens and floating overlay
  src/main/res/     Layouts, strings and visual resources
docs/               Technical documentation
gradle/             Gradle wrapper configuration
scripts/            Development and testing utilities
```

The current package names are inherited from Jarvis and will be migrated during the rebranding.

## Privacy, safety and accessibility

- Users must knowingly enable microphone and accessibility permissions.
- The phone should remain unlocked for screen-control operations; protected screens and application restrictions must be respected.
- Cloud model configurations may send active application text, enabled screenshots or voice content to the selected provider. Offline mode and local processing options should be preferred when appropriate.
- Sensitive information, passwords, OTPs and payment credentials must not be exposed or handled without explicit user control.
- AI actions may be incorrect. Keep an accessible stop button, request confirmation before consequential operations and test on a spare device before real-world use.
- Family assistance will require explicit authorization, session visibility and the ability to end a session.
- Google Play imposes restrictions on autonomous use of the AccessibilityService API. Distribution and eligibility must be reviewed before any public release. See [Google Play guidance](https://support.google.com/googleplay/android-developer/answer/10964491).

## Roadmap

- [x] Import the open-source voice and Android phone-control foundation.
- [ ] Complete the Gruha branding, application identity and wake-phrase migration.
- [ ] Build the original elderly-friendly onboarding and assistant experience.
- [ ] Test voice and screen-control workflows on target Android devices.
- [ ] Expand and evaluate Kannada, Hindi and other regional-language support.
- [ ] Implement camera document reading, translation and object recognition.
- [ ] Add consent-based trusted family assistance.
- [ ] Implement suspicious-message guidance and safe digital-service workflows.
- [ ] Evaluate accessibility, privacy, responsiveness and task success with target users.

## Contributing

Contributions are welcome. Open an issue with a feature request or reproducible bug, and submit changes through a pull request. Please avoid committing API keys, credentials, personal data or captured screens containing sensitive information.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## Acknowledgements

The upstream Jarvis project uses these open-source projects and models. Each keeps its own licence.

| Project | Used for | Licence |
|---|---|---|
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | On-device wake word, speech recognition and text-to-speech engine | Apache-2.0 |
| [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | The voice | Apache-2.0 |
| [Zipformer keyword spotter](https://k2-fsa.github.io/sherpa/onnx/kws/index.html) (gigaspeech 3.3M) | "Hey Jarvis" detection | See model page |
| [Kroko streaming Zipformer](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models) | Speech recognition | See model page |
| [Anthropic Java SDK](https://github.com/anthropics/anthropic-sdk-java) | Claude API | MIT |
| [OkHttp](https://github.com/square/okhttp) | OpenAI-compatible APIs | Apache-2.0 |
| [Apache Commons Compress](https://commons.apache.org/proper/commons-compress/) | Unpacking model downloads | Apache-2.0 |
| [Material Components](https://github.com/material-components/material-components-android) | UI | Apache-2.0 |

The voice and speech models aren't included in this repository. The app downloads them from the sherpa-onnx releases on first use.

*Jarvis is an independent project. It is not affiliated with or endorsed by Marvel, Disney, Anthropic, OpenAI or Google.*

## Attribution and license

Gruha is a derivative development project based on [judejulius/jarvis](https://github.com/judejulius/jarvis).

Original Jarvis copyright © 2026 Mohammad Joud Julius. The imported source retains its original notices and is distributed under the [GNU General Public License v3.0](LICENSE) (GPL-3.0-only). See [NOTICE](NOTICE) for licensing history, attribution and information about earlier MIT-licensed versions. Third-party projects retain their respective licenses.

Gruha's project-specific concept, interface design and future development are distinct from the upstream implementation. The project is independent and is not endorsed by the referenced AI providers.
