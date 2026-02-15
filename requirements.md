# See For Me - Requirements Document

## Project Overview

See For Me will be an intelligent visual assistant application designed for blind and low-vision users. The application will leverage Google's Gemini AI models to provide real-time visual interpretation, navigation assistance, and environmental awareness through multimodal interaction (video, audio, and location data).

## Target Users

The application will serve:
- Blind and low-vision individuals
- Users requiring real-time environmental awareness and navigation assistance
- Users who need hands-free, voice-driven interaction with visual information

## Core Functional Requirements

### 1. User Onboarding

**FR-1.1** The system must provide an interactive tutorial on first launch explaining:
- Application purpose and capabilities
- Mode selection and switching
- Guide mode and safety features
- Live mode functionality

**FR-1.2** The tutorial must include:
- Audio narration for each step
- Visual indicators and icons
- Replay functionality for audio
- Skip option
- Progress indicators

**FR-1.3** The system must remember tutorial completion status using local storage

### 2. Live Vision Mode

**FR-2.1** The system must establish a real-time connection with Gemini Live API for continuous visual interpretation

**FR-2.2** The system must support two operational modes:
- Conversation Mode (default): Responsive, descriptive interaction
- Guide Mode: Proactive, continuous environmental scanning

**FR-2.3** The system must capture and transmit:
- Video frames from device camera (environment-facing)
- Audio input from microphone
- Device compass heading
- GPS location data (when available)

**FR-2.4** The system must provide real-time audio responses from the AI assistant

**FR-2.5** The system must display live captions of AI responses on screen

### 3. Guide Mode (Proactive Navigation)

**FR-3.1** The system must continuously analyze video frames when Guide Mode is active

**FR-3.2** Frame analysis frequency must be configurable:
- Fast: 300ms intervals
- Normal: 800ms intervals
- Relaxed: 1500ms intervals

**FR-3.3** The system must describe obstacles and navigation using:
- Clock position notation (1-12 o'clock relative to user)
- Distance measurements in meters
- Directional information based on compass heading

**FR-3.4** The system must detect and warn about hazards including:
- Stairs and steps
- Moving vehicles
- Head-height obstacles
- Wet floors
- Other safety concerns

**FR-3.5** Hazard warnings must:
- Begin with "WARNING:" prefix
- Trigger haptic feedback (vibration patterns)
- Display visual alerts
- Play warning tones

### 4. Conversation Mode

**FR-4.1** The system must wait for user voice input in Conversation Mode

**FR-4.2** The system must provide detailed, conversational responses to user queries

**FR-4.3** The system must send periodic video frames (1 second intervals) to maintain visual context

**FR-4.4** The system must send heartbeat messages every 5 seconds to keep connection alive

### 5. Mode Switching

**FR-5.1** Users must be able to switch modes via:
- Voice commands ("Start Guide Mode", "Stop Guide Mode", "Conversation Mode")
- UI button toggle

**FR-5.2** The system must provide audio confirmation when switching modes

**FR-5.3** The system must provide haptic feedback when switching modes

**FR-5.4** The AI must automatically invoke the mode switching tool when user requests mode change

### 6. Face Recognition and Memory

**FR-6.1** The system must allow users to save facial descriptions with names

**FR-6.2** The AI must be able to invoke the "saveFace" tool to store:
- Person's name/label
- Visual description of permanent features

**FR-6.3** Saved faces must be stored in local storage

**FR-6.4** The system must inject known faces into AI context on session start

**FR-6.5** The system must provide visual and haptic confirmation when a face is saved

### 7. Audio Management

**FR-7.1** The system must support microphone on/off toggle

**FR-7.2** The system must provide visual indicator when user is speaking

**FR-7.3** The system must:
- Capture audio at device sample rate
- Downsample to 16kHz for transmission
- Convert to 16-bit PCM format
- Encode as base64 for API transmission

**FR-7.4** The system must receive and play audio responses from AI:
- Decode base64 audio data
- Convert to AudioBuffer
- Queue and play sequentially
- Support interruption for new responses

### 8. Location and Compass Services

**FR-8.1** The system must request and track:
- GPS coordinates (latitude, longitude)
- Location accuracy
- Speed and heading (when available)

**FR-8.2** The system must monitor device orientation for compass heading

**FR-8.3** The system must display current compass heading in UI

**FR-8.4** The system must include heading information in AI prompts

### 9. Settings and Customization

**FR-9.1** The system must provide configurable settings:
- AI voice selection (Puck, Charon, Kore, Fenrir, Zephyr)
- Guide mode speed (fast, normal, relaxed)
- Haptic feedback enable/disable

**FR-9.2** Settings must persist in local storage

**FR-9.3** Changing voice must trigger session reconnection

**FR-9.4** The system must provide option to clear all saved faces

### 10. User Interface Requirements

**FR-10.1** The UI must be optimized for accessibility:
- Large touch targets
- High contrast colors
- Screen reader compatible
- Keyboard navigation support

**FR-10.2** The UI must provide visual feedback for:
- Connection status (connecting, connected, error)
- Current mode (Conversation, Guide)
- Hazard detection
- Microphone status
- User speech activity

**FR-10.3** The UI must include:
- Central visualizer with mode-specific animations
- Compass heading display
- Settings access button
- Mode toggle button
- Microphone toggle button
- Live caption overlay

## Non-Functional Requirements

### Performance

**NFR-1.1** Video frame capture and transmission must not exceed configured intervals

**NFR-1.2** Audio latency must be minimized for real-time conversation

**NFR-1.3** The application must handle network interruptions gracefully

**NFR-1.4** Memory usage must be optimized to prevent leaks from audio/video streams

### Reliability

**NFR-2.1** The system must automatically reconnect on connection loss

**NFR-2.2** The system must properly cleanup resources on unmount

**NFR-2.3** The system must handle API errors without crashing

### Security

**NFR-3.1** API keys must be stored in environment variables

**NFR-3.2** Camera and microphone access must require user permission

**NFR-3.3** Location access must require user permission

### Usability

**NFR-4.1** The application must be operable entirely through voice and touch

**NFR-4.2** Audio feedback must be clear and concise

**NFR-4.3** Haptic feedback must be meaningful and not excessive

**NFR-4.4** The interface must work in various lighting conditions

### Compatibility

**NFR-5.1** The application must support modern web browsers with:
- WebRTC (getUserMedia)
- Web Audio API
- Geolocation API
- Device Orientation API
- Vibration API

**NFR-5.2** The application must work on mobile devices (iOS, Android)

**NFR-5.3** The application must handle browser-specific audio context requirements

## Technical Requirements

### API Integration

**TR-1.1** The system will integrate with Google Gemini API:
- Model: gemini-2.5-flash-native-audio-preview-09-2025 (Live mode)
- Model: gemini-2.5-flash (Chat/Vision)
- Model: gemini-2.5-flash-preview-tts (Text-to-Speech)

**TR-1.2** The system will use Gemini Live API with:
- Realtime input streaming
- Audio response modality
- Function calling (tools)
- System instructions

### Data Storage

**TR-2.1** The system will use localStorage for:
- Tutorial completion flag
- User settings
- Saved face descriptions

### Media Handling

**TR-3.1** Video capture will use:
- Environment-facing camera
- 640x480 resolution (ideal)
- 30fps frame rate (ideal)

**TR-3.2** Video frames will be:
- Downscaled before transmission (40-50% of original)
- Encoded as JPEG with quality 0.4-0.5
- Transmitted as base64

**TR-3.3** Audio will use:
- Echo cancellation
- Noise suppression
- Auto gain control

## Constraints

**C-1** The application will require an active internet connection

**C-2** The application will require a valid Gemini API key

**C-3** The application will require camera, microphone, and location permissions

**C-4** The application will be designed for mobile/portable use cases

**C-5** The application will rely on browser support for modern web APIs

## Future Enhancements (Out of Scope)

- Offline mode with cached responses
- Multi-language support
- Object detection training/customization
- Integration with smart glasses
- Social media sharing
- Cloud storage for face memory
- Voice customization beyond preset voices
- Advanced navigation with turn-by-turn directions
