# JARVIS — Bilingual AI Phone Assistant & Device Command Hub

JARVIS is an installable mobile-first Progressive Web App (PWA) and desktop command center that lets you control phone actions, communications, navigation, reminders, and external device automations in natural Bengali or English via voice and text.

## User Review & Critical Decisions

> [!IMPORTANT] Because the clarifying questions were skipped, the plan below uses our recommended defaults. Please review these key architectural choices before clicking **Proceed**.

- **Browser Sandbox vs. True OS Control (Hybrid 3-Layer Execution)**: Web browsers and PWAs cannot directly toggle protected OS settings (like system Wi-Fi, Bluetooth, or silent mode) or read third-party app screens natively. To deliver the "full phone control" experience safely and realistically, JARVIS combines:
  1. **Direct Device Deep-Links & Web APIs** (calls, SMS, WhatsApp, email, Maps navigation, web/media search, camera/flashlight preview, geolocation, battery status, clipboard, and share sheet).
  2. **Tasker / MacroDroid / Apple Shortcuts Webhook Bridge** so you can connect real OS-level phone toggles and custom phone routines via one-tap webhook triggers.
  3. **Built-in Assistant Hub** for contacts, notes, timers/alarms, and interactive device state.
- **Data Persistence (Firebase Firestore Recommended)**: Storing your saved contacts, custom voice macros, Tasker/Shortcut webhook URLs, notes, alarms, and command history in **Firebase Firestore** with Google Sign-In keeps your phone and desktop synchronized. When you approve this plan, Firebase provisioning will be requested so your data persists securely across devices (with graceful local fallback if you prefer not to sign in).
- **Language & Voice Defaults**: Configured for **Bilingual Bengali & English** (`bn-BD` and `en-US`) voice recognition, speech synthesis, and AI responses, with a one-tap language switch in the assistant controls.
- **Visual Direction**: A high-contrast **Precision Dark Slate Command Center** (obsidian dark canvas, subtle hairline surfaces, electric ice-blue focal accents) optimized for one-handed mobile thumb ergonomics and full-width desktop control.

---

## 1. Overview & Core Concept

- **What It Does**: JARVIS acts as a conversational AI operating layer for your phone. You speak or type a command in Bengali or English—such as *"আম্মুকে ফোন দাও"*, *"রাহুলকে WhatsApp-এ মেসেজ পাঠাও যে আমি ১০ মিনিটে আসছি"*, *"ধাকার ট্রাফিক কেমন আর মিরপুর যাওয়ার ম্যাপ খোলো"*, or *"Wi-Fi অফ করে ফ্ল্যাশলাইট জ্বালাও"*—and JARVIS uses Gemini function calling to understand intent, resolve contacts or parameters, and immediately execute the matching device deep-link, Web API, Google Search lookup, or external phone automation webhook.
- **Target Audience & Context**: Mobile-first everyday users who want a natural Bengali-speaking personal AI assistant on their Android or iPhone home screen (via PWA install), alongside a synchronized desktop control view.
- **Key Value**: Bridges the gap between conversational AI chat and real-world phone execution—turning natural Bengali/English voice commands into one-tap or automated phone actions without rigid command syntax.

---

## 2. User Experience & Visual Design

### Key User Flows

1. **First Launch & PWA Install**: Opening JARVIS displays the live Voice Orb and command bar immediately—zero onboarding walls. On Android/Chrome or iOS Safari, an unobtrusive **Install App** action in the top bar lets you add JARVIS to your phone's home screen in standalone mode.
2. **Voice or Text Command Execution**:
   - Tap the central **Voice Orb** (or type in the bottom command bar) and speak in Bengali or English.
   - Live speech-to-text streams into the input bar; JARVIS processes the request through Gemini, displays a concise response, and renders an **Action Execution Card** (e.g., ready-to-launch `tel:` call button, pre-filled WhatsApp launch, live countdown timer, or Google Search grounded answer with source links).
   - Hands-free **Auto-Execute** mode can automatically launch safe deep-links and speak the Bengali/English reply aloud.
3. **Phone Hub & Hardware Controls**: Switch to **Phone Hub** to view real-time device signals (battery level, charging state, network status, GPS coordinates), use the live Camera/Torch viewfinder, start quick timers/alarms, or trigger one-tap app launchers (Phone, Messages, WhatsApp, Maps, YouTube, Gmail, Camera).
4. **External OS Automation Setup**: Open **Automations** to register custom webhooks from Android **Tasker / MacroDroid** or **Apple Shortcuts**. Once saved, simply saying *"আমার রুমের লাইট অন করো"* or *"সাইলেন্ট মোড চালু করো"* triggers that webhook automatically via Gemini tool calling.
5. **Memory & Contacts**: Open **Memory** to manage saved contacts (so *"মা-কে কল দাও"* resolves the exact phone number), persistent notes, reminders, and custom voice command shortcuts.

### Visual Identity & Theme

- **Aesthetic Direction**: *Precision Dark Slate Command Center* — crisp, calm, utilitarian intelligence rather than cluttered sci-fi tropes or neon cyberpunk glow.
- **Color Palette (60-30-10 Discipline)**:
  - *60% Dominant Canvas*: Deep Obsidian Slate (`#0B0F17`) for zero-glare mobile OLED ergonomics and desktop focus.
  - *30% Structural Surfaces*: Elevated Charcoal Slate (`#131A26`) and Panel Surface (`#182232`) separated by crisp `1px` hairline borders (`rgba(255, 255, 255, 0.08)`).
  - *10% Accent Budget*: Electric Sky Blue (`#38BDF8` / `#0EA5E9`) reserved strictly for the active Voice Orb, primary buttons, and active navigation states. Semantic Emerald (`#10B981`), Amber (`#F59E0B`), and Crimson (`#EF4444`) appear strictly alongside explicit text labels for live execution outcomes.
- **Typography & Hierarchy**:
  - *Display*: `Outfit` for headings, orb states, and hero prompts (`text-wrap: balance`).
  - *Body & Bengali Support*: `Plus Jakarta Sans` paired with `Noto Sans Bengali` for crisp, balanced bilingual legibility.
  - *Telemetry & Numbers*: `JetBrains Mono` with `tabular-nums` for timers, phone numbers, battery percentages, and timestamps.
- **Responsive Layout & Ergonomics**:
  - *Mobile (`375px–430px`)*: Thumb-zone optimized layout with a compact `52px` top bar, scrollable conversation & action feed in the center, and a bottom sticky command bar + 4-tab navigation (`Assistant`, `Phone Hub`, `Automations`, `Memory`) kept strictly under 15% of viewport height with $\ge 44\times44\text{px}$ touch targets.
  - *Desktop (`1440px`)*: Full-width 3-zone command workspace featuring a `240px` left navigation rail, central Voice Orb & bilingual conversation stream, and a `360px` right-side Live Phone Hub & Action Log inspector.
  - *Anti-Slop Discipline*: Clean 3-zone top bar (`Jarvis` wordmark — single-line navigation — `Install App` / Account CTA), zero static pill badges on metadata (using `·` separators), no decorative pulsing dots, and no nested card-inside-card clutter.

---

## 3. Key Product Decisions & Trade-Offs

- **Decision 1: Server-Side Gemini Tool Loop (`gemini-4-hydrogen`) + Client Action Dispatcher**
  - *Chosen Approach*: Gemini runs exclusively on the Express backend using `ai.interactions.create` with combined `google_search` grounding and structured custom function tools (`call_contact`, `send_message`, `open_maps`, `manage_memory`, `trigger_webhook`, `device_control`). The server resolves tool calls or returns structured client execution payloads for browser/phone intents.
  - *Why*: Keeps `GEMINI_API_KEY` secure on the server, supports low-latency bilingual reasoning, and guarantees deterministic JSON action intents rather than brittle regex parsing of chat text.
  - *Alternatives Considered*: Client-side prompt parsing with regex (fragile for Bengali natural speech) or exposing API keys in the browser (insecure).
- **Decision 2: Native Web Speech API + Optional Gemini Audio Fallback**
  - *Chosen Approach*: Use browser-native Web Speech API (`SpeechRecognition` + `SpeechSynthesis` supporting `bn-BD` and `en-US`) for instantaneous zero-latency voice input and spoken replies, paired with text input and quick-action chips.
  - *Why*: Instantaneous feedback on mobile Chrome/Safari without round-trip audio upload latency on every utterance.
- **Decision 3: PWA Standalone Installability + Tasker/Shortcuts Webhook Bridge**
  - *Chosen Approach*: Configure `vite-plugin-pwa` with a full Web App Manifest, custom SVG/PNG icons, offline indicator, and an in-app install prompt, alongside a user-configurable Webhook Bridge for Android Tasker/MacroDroid and Apple Shortcuts.
  - *Why*: Gives the user a true home-screen phone app experience immediately, while unlocking real OS-level automation when paired with native automation apps.

---

## 4. Technical Architecture & Data Strategy *(Technical Reference)*

### System Architecture & Component Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    PWA CLIENT (React + Tailwind CSS)                    │
│                                                                         │
│  ┌──────────────┐   ┌───────────────────────┐   ┌────────────────────┐  │
│  │ Voice & Text │──▶│  Jarvis Orchestrator  │──▶│  Device Dispatcher │  │
│  │ Command Bar  │   │  (State & History)    │   │  (tel/sms/wa/maps/ │  │
│  │ (bn-BD/en)   │   └───────────┬───────────┘   │   camera/battery)  │  │
│  └──────────────┘               │               └────────────────────┘  │
│                                 │                                       │
│  ┌──────────────────────────────▼────────────────────────────────────┐  │
│  │  Views: [Assistant] · [Phone Hub] · [Automations] · [Memory]      │  │
│  └──────────────────────────────┬────────────────────────────────────┘  │
└─────────────────────────────────┼───────────────────────────────────────┘
                                  │ HTTPS / JSON
          ┌───────────────────────┴───────────────────────┐
          ▼                                               ▼
┌───────────────────────────────────┐   ┌─────────────────────────────────┐
│   EXPRESS BACKEND (server.ts)     │   │  FIREBASE FIRESTORE & AUTH      │
│                                   │   │                                 │
│  POST /api/jarvis/command         │   │  /users/{uid}/                  │
│   ├─ Gemini Interactions API      │   │   ├─ contacts/{id}              │
│   │  (gemini-4-hydrogen)          │   │   ├─ notes/{id}                 │
│   │   ├─ Custom Function Tools    │   │   ├─ alarms/{id}                │
│   │   └─ Google Search Grounding  │   │   ├─ automations/{id} (webhooks)│
│  POST /api/jarvis/webhook-proxy   │   │   └─ commandLogs/{id}           │
│   └─ Dispatches Tasker/Shortcuts  │   └─────────────────────────────────┘
└───────────────────────────────────┘
```

### Data Model & State

- **Contact**: `{ id, name, aliases, phone, whatsapp, email, relationship }` — lets JARVIS resolve natural Bengali/English references like *"আম্মু"* or *"Boss"* to exact numbers.
- **AutomationRule**: `{ id, name, triggerPhrase, webhookUrl, method, payloadTemplate, category, enabled }` — maps natural voice commands to Tasker / MacroDroid / Apple Shortcuts HTTP endpoints.
- **MemoryNote & Alarm**: `{ id, title, content, dueAt, completed }` and `{ id, label, triggerTime, active }` — managed directly by JARVIS tools and visible in the Memory & Phone Hub views.
- **CommandLog**: `{ id, transcript, language, replyText, actions[], sources[], createdAt }` — stores conversation history and executed device intents.

### Interactive Component & State Mapping

- **Voice Orb & Command Composer**: Captures microphone audio via Web Speech API (with clear unsupported-browser fallback), displays live interim transcript, and dispatches requests to `/api/jarvis/command` with optimistic pending states and retry handling on errors.
- **Action Execution Cards**: Rendered inline within the conversation stream whenever Gemini invokes a tool; provides one-tap deep-link launch buttons (or automatic execution when Auto-Launch is toggled on), copy-to-clipboard, and execution status confirmation.
- **Server-Side Webhook Proxy (`/api/jarvis/webhook-proxy`)**: Validates user-supplied HTTPS webhook URLs against SSRF (blocking private/loopback IP ranges) and dispatches configured triggers to external phone automation endpoints with timeout protection and clear error reporting.
- **Phone Hub Hardware Inspector**: Subscribes to real browser APIs (`navigator.getBattery`, `navigator.onLine`, `navigator.geolocation`, `navigator.mediaDevices` for live Camera/Torch preview) and manages live countdown timers with Web Audio API alarm chimes.
