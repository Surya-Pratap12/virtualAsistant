# Troubleshooting

<cite>
**Referenced Files in This Document**
- [index.html](file://index.html)
- [script.js](file://script.js)
- [style.css](file://style.css)
- [index1.html](file://index1.html)
- [about.html](file://about.html)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
This document provides comprehensive troubleshooting guidance for the Bhishma Virtual Assistant. It focuses on diagnosing and resolving voice command recognition issues, browser compatibility problems, microphone permission errors, and related user experience concerns. The goal is to help users quickly identify causes and apply practical fixes across browsers and devices.

## Project Structure
The assistant consists of a minimal front-end implementation with a single JavaScript module handling speech synthesis and speech recognition, and several HTML pages for presentation and navigation.

```mermaid
graph TB
A["index.html<br/>Main landing page"] --> D["script.js<br/>Voice commands and speech APIs"]
B["index1.html<br/>Minimal demo page"] --> D
C["about.html<br/>About page"] --> D
D --> E["style.css<br/>UI styles and animations"]
```

**Diagram sources**
- [index.html](file://index.html#L1-L208)
- [index1.html](file://index1.html#L1-L22)
- [about.html](file://about.html#L1-L255)
- [script.js](file://script.js#L1-L269)
- [style.css](file://style.css#L1-L1446)

**Section sources**
- [index.html](file://index.html#L1-L208)
- [index1.html](file://index1.html#L1-L22)
- [about.html](file://about.html#L1-L255)
- [script.js](file://script.js#L1-L269)
- [style.css](file://style.css#L1-L1446)

## Core Components
- Voice activation and recognition: The assistant uses the Web Speech API for speech recognition and speech synthesis. Recognition is initialized on button click and listens for voice input.
- Command parsing: The assistant parses recognized text and executes actions such as opening websites, telling time/date, and responding via speech synthesis.
- UI and UX: The pages include animated visuals and a microphone button to trigger voice input.

Key implementation references:
- Speech recognition initialization and event handling
- Command routing and action execution
- Speech synthesis for responses

**Section sources**
- [script.js](file://script.js#L29-L51)
- [script.js](file://script.js#L52-L267)
- [script.js](file://script.js#L5-L12)

## Architecture Overview
The assistant relies on browser-native Web Speech APIs. The flow below maps the actual code paths for voice activation and command execution.

```mermaid
sequenceDiagram
participant U as "User"
participant P as "Page (index.html)"
participant JS as "script.js"
participant SR as "SpeechRecognition"
participant SS as "SpeechSynthesis"
U->>P : Click microphone button
P->>JS : Event handler triggers
JS->>SR : start()
SR-->>JS : onresult(event) transcript
JS->>JS : takeCommand(transcript)
JS->>SS : speak(response)
SS-->>U : Audio playback
```

**Diagram sources**
- [index.html](file://index.html#L175-L188)
- [script.js](file://script.js#L29-L51)
- [script.js](file://script.js#L52-L267)
- [script.js](file://script.js#L5-L12)

## Detailed Component Analysis

### Voice Recognition and Command Execution
- Initialization: The assistant initializes a SpeechRecognition instance using vendor-prefixed properties to ensure cross-browser compatibility.
- Activation: The microphone button starts recognition and reveals associated visuals.
- Parsing: The assistant converts the transcript to lowercase and routes it to specific handlers for supported commands.
- Speech synthesis: Responses are spoken aloud using SpeechSynthesis.

```mermaid
flowchart TD
Start(["User clicks microphone"]) --> Init["Initialize SpeechRecognition"]
Init --> Listen["Start listening"]
Listen --> Result{"Transcript received?"}
Result --> |Yes| Parse["Lowercase and parse command"]
Parse --> Route{"Known command?"}
Route --> |Yes| Action["Execute action (open site, speak, etc.)"]
Route --> |No| Fallback["Fallback search on Google"]
Action --> Speak["Speak response via SpeechSynthesis"]
Fallback --> Speak
Speak --> End(["Done"])
```

**Diagram sources**
- [script.js](file://script.js#L29-L51)
- [script.js](file://script.js#L52-L267)
- [script.js](file://script.js#L5-L12)

**Section sources**
- [script.js](file://script.js#L29-L51)
- [script.js](file://script.js#L52-L267)
- [script.js](file://script.js#L5-L12)

### Browser Compatibility and Feature Detection
- The assistant detects SpeechRecognition using standard and prefixed properties to maximize compatibility.
- SpeechSynthesis is used for audio output.

Practical implications:
- If a browser lacks either API, voice features will not work.
- Prefer modern browsers that support both APIs.

**Section sources**
- [script.js](file://script.js#L29-L12)

### UI and Interaction Elements
- The main page includes a microphone button and animated visuals to guide the user.
- The assistant section contains the microphone wrapper and text prompt.

UX considerations:
- Ensure the microphone button is visible and clickable.
- Provide feedback during listening and speaking.

**Section sources**
- [index.html](file://index.html#L175-L188)
- [style.css](file://style.css#L688-L783)

## Dependency Analysis
The assistant’s runtime depends on:
- Web Speech Recognition API for capturing voice input
- Web Speech Synthesis API for audio output
- DOM elements for UI interaction

Potential failure points:
- Missing APIs in the browser
- Disabled microphone permissions
- Network restrictions blocking new windows
- Page context (HTTPS vs HTTP) affecting API availability

```mermaid
graph TB
JS["script.js"] --> API1["SpeechRecognition"]
JS --> API2["SpeechSynthesis"]
JS --> DOM["DOM Elements"]
DOM --> UI["Microphone Button"]
UI --> User["User Interaction"]
```

**Diagram sources**
- [script.js](file://script.js#L29-L12)
- [index.html](file://index.html#L175-L188)

**Section sources**
- [script.js](file://script.js#L29-L12)
- [index.html](file://index.html#L175-L188)

## Performance Considerations
- Minimize repeated calls: The code duplicates a command invocation; consolidating to a single call avoids redundant processing.
- Reduce DOM updates: Updating innerText after innerHTML can be simplified to avoid unnecessary reflows.
- Network latency: Opening external sites introduces latency; consider caching or preloading where appropriate.

Recommendations:
- Consolidate command handling to prevent duplicate processing.
- Simplify DOM manipulation for smoother UI updates.

**Section sources**
- [script.js](file://script.js#L34-L41)

## Troubleshooting Guide

### 1) Microphone Permission Errors
Symptoms:
- The microphone button does not activate voice input.
- No audio is captured; the assistant remains silent.

Common causes:
- Browser blocks microphone access.
- Site is served over HTTP (some browsers restrict speech APIs).
- Device microphone is disabled or in use by another app.

Step-by-step resolution:
- Allow microphone access when prompted by the browser.
- Serve the site over HTTPS if possible.
- Close other apps using the microphone.
- Test in an incognito/private tab to bypass cached permissions.
- Try a different browser to isolate device or OS issues.

Verification:
- After granting permission, click the microphone button again and speak clearly.

**Section sources**
- [script.js](file://script.js#L29-L51)

### 2) Speech Recognition Not Working
Symptoms:
- Clicking the microphone button does nothing.
- No transcript appears in the UI.

Common causes:
- Browser lacks SpeechRecognition support.
- SpeechRecognition is disabled or blocked.
- The page is not focused or interactive enough to start recognition.

Step-by-step resolution:
- Confirm the browser supports SpeechRecognition (Chrome, Edge, Opera, Safari on iOS).
- Reopen the page and try again; sometimes recognition needs a fresh start.
- Speak clearly and pause after “OK” if your browser requires a wake word.
- Try a different browser to confirm the issue is environment-specific.

Verification:
- After starting recognition, speak a known command (e.g., time or date) to test parsing.

**Section sources**
- [script.js](file://script.js#L29-L51)

### 3) Voice Commands Are Misrecognized or Ignored
Symptoms:
- Assistant responds with a generic fallback search instead of performing the requested action.
- Partial words or accents cause misinterpretation.

Common causes:
- Accent or dialect not understood by the recognizer.
- Background noise interfering with recognition.
- Commands not included in the assistant’s keyword set.

Step-by-step resolution:
- Speak slowly and clearly in English or Hindi as supported.
- Reduce ambient noise and use a headset if possible.
- Use supported commands (e.g., open sites, time/date, greetings).
- Repeat the command if it was cut off.

Verification:
- Try supported commands like “open YouTube,” “tell me the time,” or “what can you do.”

**Section sources**
- [script.js](file://script.js#L52-L267)

### 4) Browser-Specific Issues
Symptoms:
- Works on one browser but not another.
- SpeechSynthesis works but SpeechRecognition does not, or vice versa.

Common causes:
- Vendor-specific API differences or feature flags.
- Different policies for speech APIs across browsers.

Step-by-step resolution:
- Use a modern desktop browser that supports both APIs (e.g., Chrome, Edge).
- Enable experimental flags if necessary (not recommended for production).
- Test on mobile Safari (iOS) for SpeechRecognition support.

Verification:
- Compare behavior across browsers using the same command.

**Section sources**
- [script.js](file://script.js#L29-L12)

### 5) Website Opening or Navigation Failures
Symptoms:
- Clicking a command like “open YouTube” does not open the site.
- Pop-up blockers prevent new tabs/windows.

Common causes:
- Pop-up blockers or browser policies preventing new windows.
- Network restrictions or firewall interference.

Step-by-step resolution:
- Allow pop-ups for the site.
- Try opening the link manually in a new tab.
- Use a different browser or device to test.

Verification:
- Manually open a supported site URL to confirm network access.

**Section sources**
- [script.js](file://script.js#L86-L217)

### 6) Assistant Does Not Speak Responses
Symptoms:
- Voice input is recognized but no audio response is heard.

Common causes:
- SpeechSynthesis not supported or disabled.
- Audio output muted or volume low.
- Browser audio policy restrictions.

Step-by-step resolution:
- Ensure the browser supports SpeechSynthesis.
- Check system volume and speaker/headphones.
- Try a different browser to confirm the issue.
- Speak a simple phrase to test audio output.

Verification:
- Ask a simple question and listen for the synthesized response.

**Section sources**
- [script.js](file://script.js#L5-L12)

### 7) Diagnosing and Testing Across Browsers and Devices
Recommended checklist:
- Browser: Chrome, Edge, Safari (desktop and iOS), Firefox.
- Device: Desktop, laptop, tablet, smartphone.
- Environment: Quiet room, good lighting for camera-free testing.
- Network: Stable Wi-Fi or cellular data.

Testing commands:
- Time and date
- Supported site opens (e.g., YouTube)
- Greetings and small talk
- Stop or goodbye

**Section sources**
- [script.js](file://script.js#L52-L267)

### 8) Error Messages and Their Meanings
Observed behaviors in code:
- No explicit error handling for missing APIs or permissions.
- Recognition events return transcripts; unknown commands trigger a fallback search.

Actionable interpretation:
- If nothing happens on microphone click, check permissions and browser support.
- If a fallback search occurs, the command was not recognized as a known action.

Mitigation:
- Add explicit checks for API availability and user permission prompts.
- Provide user-friendly messages for unsupported environments.

**Section sources**
- [script.js](file://script.js#L29-L51)
- [script.js](file://script.js#L52-L267)

## Conclusion
Most issues with the Bhishma Virtual Assistant stem from browser support for Web Speech APIs, microphone permissions, and environmental factors like background noise. By following the step-by-step resolutions and verification steps outlined above, users can quickly diagnose and fix voice recognition and speech synthesis problems. For persistent issues, testing across browsers and devices helps isolate environment-specific causes.

## Appendices

### A) Supported Commands Reference
- Greetings and introductions
- Assistant information and capabilities
- Time and date retrieval
- Opening popular websites (social media, education, entertainment, productivity)
- Goodbye and stop commands
- Fallback web search for unrecognized queries

**Section sources**
- [script.js](file://script.js#L52-L267)

### B) UI Interaction Notes
- The microphone button is central to activation.
- Visual feedback (animated waves and pulses) indicates readiness.
- Ensure the button is visible and not overlapped by other elements.

**Section sources**
- [index.html](file://index.html#L175-L188)
- [style.css](file://style.css#L688-L783)