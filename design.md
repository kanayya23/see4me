# See For Me - Design Document

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        User Interface                        │
│  (React Components - App, LiveView, Settings, Onboarding)   │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────┴────────────────────────────────────────┐
│                     Application Layer                        │
│  - State Management (React Hooks)                           │
│  - Media Stream Management                                   │
│  - Audio Processing Pipeline                                 │
│  - Event Handlers & User Interactions                        │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────┴────────────────────────────────────────┐
│                      Service Layer                           │
│  - geminiService: AI API Integration                        │
│  - navigationService: GPS & Compass                          │
│  - audio utils: Encoding/Decoding                            │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────┴────────────────────────────────────────┐
│                    External Services                         │
│  - Google Gemini Live API                                    │
│  - Browser APIs (WebRTC, Audio, Geolocation)                │
│  - LocalStorage                                              │
└─────────────────────────────────────────────────────────────┘
```

## Component Architecture

### 1. App Component (App.tsx)

**Purpose**: Root component that will manage application lifecycle and initial user interaction

**State to Implement**:
- `started`: Boolean to track if user has initiated the app
- `showTutorial`: Boolean to control tutorial visibility

**Responsibilities**:
- Display splash screen with accessibility-friendly start button
- Initialize AudioContext on user gesture (browser requirement)
- Manage tutorial flow
- Announce app title via speech synthesis
- Route to LiveView after start

**Key Features to Build**:
- Full-screen touch target for easy activation
- Keyboard navigation support (Enter/Space)
- Auto-announcement for screen readers
- Tutorial version tracking

### 2. LiveView Component (components/LiveView.tsx)

**Purpose**: Main application interface that will manage real-time AI interaction

#### State Management to Implement

**Connection State**:
- `status`: 'connecting' | 'connected' | 'error'
- `sessionRef`: Reference to Gemini Live session
- `connectedRef`: Boolean tracking connection status

**Mode State**:
- `isGuideMode`: Boolean for current operational mode
- `isGuideModeRef`: Ref for mode access in callbacks

**Media State**:
- `videoRef`: Reference to video element
- `canvasRef`: Reference to canvas for frame capture
- `mediaStreamRef`: Reference to MediaStream
- `audioContextRef`: AudioContext for playback
- `audioInputContextRef`: AudioContext for capture

**Audio State**:
- `isMicOn`: Boolean for microphone status
- `isMicOnRef`: Ref for mic status in callbacks
- `isUserSpeaking`: Boolean indicating voice activity
- `sourcesRef`: Set of active AudioBufferSourceNodes
- `audioQueueRef`: Promise chain for sequential playback
- `nextStartTimeRef`: Timestamp for next audio playback
- `playbackEpochRef`: Counter for interruption handling

**UI State**:
- `liveCaption`: String showing AI response text
- `isHazard`: Boolean for hazard alert state
- `lastSavedFace`: String showing recently saved face name
- `showSettings`: Boolean for settings overlay

**Location State**:
- `location`: Location object with GPS data
- `compassHeading`: Number for device heading
- `compassHeadingRef`: Ref for heading in callbacks

**Settings State**:
- `settings`: Settings object
- `settingsRef`: Ref for settings in callbacks

#### Core Functions to Implement

**startLiveSession()**:
This function will:
- Request camera/microphone permissions
- Initialize video stream (environment-facing, 640x480, 30fps)
- Create AudioContext instances for input/output
- Set up audio processing pipeline with ScriptProcessorNode
- Configure Gemini Live session with:
  - System instructions including known faces
  - Audio response modality
  - Function declarations (saveFace, toggleGuideMode)
  - Voice configuration
- Establish WebSocket connection
- Register callbacks for connection events

**startLoops(session)**:
This function will manage frame capture intervals based on mode:
- Guide Mode:
  - Capture frames at configured speed (300ms/800ms/1500ms)
  - Downscale to 50% size
  - Encode as JPEG (quality 0.5)
  - Send with timestamp and heading
  - Request clock position and distance descriptions
- Conversation Mode:
  - Capture frames every 1 second
  - Downscale to 40% size
  - Encode as JPEG (quality 0.4)
  - Send heartbeat every 5 seconds

**toggleGuideMode()**:
This function will:
- Switch between Conversation and Guide modes
- Update state and refs
- Provide audio/haptic feedback
- Restart loops with new configuration
- Send mode switch message to AI

**Audio Processing Pipeline to Build**:
1. Capture: ScriptProcessorNode (4096 buffer, 1 channel)
2. Voice Activity Detection: Amplitude analysis
3. Downsampling: Native rate → 16kHz
4. Conversion: Float32 → Int16 PCM
5. Encoding: ArrayBuffer → Base64
6. Transmission: Realtime input to Gemini

**Audio Playback Pipeline to Build**:
1. Reception: Base64 audio from Gemini
2. Decoding: Base64 → Uint8Array
3. Conversion: PCM Int16 → Float32
4. Buffer Creation: AudioBuffer (24kHz, 1 channel)
5. Queueing: Sequential playback via promise chain
6. Interruption: Epoch-based cancellation

**Hazard Detection to Implement**:
The system will:
- Monitor AI responses for "WARNING" keyword
- Trigger multi-modal alert:
  - Visual: Red pulsing overlay
  - Haptic: Aggressive vibration pattern [200, 100, 200, 100]
  - Audio: High-pitch warning tones (880Hz, 660Hz)
- Auto-clear after 2 seconds

**Face Memory to Implement**:
The system will:
- Receive tool calls from AI
- Store face data in localStorage
- Inject known faces into system prompt
- Provide visual confirmation

**Location Services to Implement**:
The system will:
- Watch GPS position continuously
- Monitor device orientation for compass
- Update heading in real-time
- Include heading in AI prompts

#### UI Structure to Build

**Top Bar**:
- Close button
- Compass heading indicator
- Settings button

**Main Visualizer**:
- Live caption overlay
- Central status circle with mode-specific styling:
  - Connecting: Spinning loader
  - Hazard: Pulsing red with warning icon
  - Guide Mode: Green with radar sweep animation
  - Conversation: Blue with eye icon
- Voice activity rings
- Status text and description

**Bottom Controls**:
- Guide Mode toggle button
- Microphone toggle button

### 3. OnboardingTutorial Component (components/OnboardingTutorial.tsx)

**Purpose**: Interactive tutorial for first-time users

**State to Implement**:
- `currentStep`: Index of current tutorial step

**Features to Build**:
- 4-step walkthrough with icons and descriptions
- Auto-narration using Speech Synthesis API
- Replay audio functionality
- Navigation (Next/Back)
- Progress indicators
- Skip option

**Steps to Create**:
1. Welcome and introduction
2. Mode selection explanation
3. Guide mode and safety features
4. Live mode functionality

### 4. SettingsView Component (components/SettingsView.tsx)

**Purpose**: Configuration interface for user preferences

**Settings Categories to Implement**:

**Voice Selection**:
- 5 preset voices (Puck, Charon, Kore, Fenrir, Zephyr)
- Visual selection with checkmarks
- Trigger session reconnection on change

**Guide Speed**:
- Three options: Relaxed, Normal, Fast
- Affect frame capture interval
- Segmented control UI

**Haptic Feedback**:
- Toggle switch for vibration effects
- Control all haptic feedback in app

**Data Management**:
- Clear known face.ts

**getAI()**:
- Creates fresh GoogleGenAI instance
- Retrieves API key from environment
- Supports multiple env variable formats

**createChatSession()**:
- Creates chat session with vision model
- Enables Google Search tool
- Configures system instructions

**sendMessage()**:
- Sends text/image to chat API
- Extracts grounding metadata (web sources)
- Returns response text and sources

**transcribeAudio()**:
- Converts audio blob to base64
- Sends to Gemini for transcription
- Returns transcribed text

**synthesizeSpeech()**:
- Generates audio from text using TTS model
- Returns base64 audio data

#### navigationService.ts

**watchLocation()**:
- Starts GPS position watching
- Configures high accuracy mode
- Returns watch ID

**clearWatch()**:
- Stops GPS position watching

#### utils/audio.ts

**Encoding/Decoding Functions**:
- `base64ToUint8Array()`: Decodes base64 to binary
- `arrayBufferToBase64()`: Encodes binary to base64
- `decodeAudioData()`: Converts PCM to AudioBuffer
- `blobToBase64()`: Converts Blob to base64
- `float32To16BitPCM()`: Converts Float32 to Int16 PCM
- `downsampleTo16k()`: Resamples audio to 16kHz

## Data Models

### Types (types.ts)

```typescript
enum AppMode {
  CAMERA, ANALYSIS, LIVE
}

enum TaskMode {
  SCENE, TEXT, FIND, SOCIAL, GUIDE
}

interface Message {
  id: string
  role: 'user' | 'model'
  text: string
  image?: string
  webSources?: WebSource[]
  timestamp: number
}

interface WebSource {
  uri: string
  title: string
}

interface CameraDevice {
  deviceId: string
  label: string
}

type TtsState = 'idle' | 'speaking' | 'paused'

interface Location {
  latitude: number
  longitude: number
  accuracy: number
  speed: number | null
  heading: number | null
}

interface Settings {
  voiceName: string
  guideSpeed: 'fast' | 'normal' | 'relaxed'
  hapticsEnabled: boolean
}

interface SavedFace {
  name: string
  description: string
  timestamp: number
}
```

## AI Integration Design

### System Instruction

The AI operates with a dual-mode personality:

**Conversation Mode**:
- Friendly, descriptive, responsive
- Waits for user questions
- Warm, conversational tone
- Detailed explanations

**Guide Mode**:
- Rapid, robotic, concise
- Continuous proactive descriptions
- Clock position notation (1-12 o'clock)
- Distance in meters
- Hazard warnings with "WARNING:" prefix
- No filler words, under 15 words per response

### Function Calling (Tools)

**saveFace**:
- Parameters: name (string), description (string)
- Stores visual description for future recognition
- Triggered when user asks to remember someone

**toggleGuideMode**:
- Parameters: active (boolean)
- Switches operational mode
- Triggered by voice commands like "Start Guide Mode"

### Prompt Engineering

**Guide Mode Prompts**:
```
[GUIDE MODE {timestamp}] Heading: {degrees}°. 
Describe scene using CLOCK POSITIONS (1-12) and METERS. 
If danger, start with WARNING.
```

**Conversation Mode Prompts**:
```
[CONVERSATION MODE] Heading={degrees}°. Waiting for user.
```

**Known Faces Context**:
```
KNOWN PEOPLE:
- {name}: {description}
- {name}: {description}
```

## User Experience Design

### Accessibility Features

**Visual**:
- High contrast colors (yellow, green, red on dark background)
- Large touch targets (minimum 44x44px)
- Clear status indicators
- Animated feedback

**Auditory**:
- Speech synthesis for all major actions
- AI voice responses
- Warning tones for hazards
- Confirmation sounds

**Haptic**:
- Mode switches: [50, 100]
- Hazard warnings: [200, 100, 200, 100]
- Face saved: [50, 100, 50]
- Mic toggle: [50] or [50, 50]

**Interaction**:
- Voice-first design
- Large button targets
- Keyboard navigation
- Screen reader compatible
- Touch-optimized

### Visual Design System

**Colors**:
- Background: Slate-900 (#0f172a)
- Primary: Yellow-400/500 (warnings, accents)
- Guide Mode: Green-400/500
- Conversation: Blue-400/500
- Hazard: Red-500/600
- Text: White, Slate-300/400

**Typography**:
- Headers: Bold, uppercase, tracking-wide
- Body: Regular, readable sizes
- Monospace: Compass heading

**Animations**:
- Radar sweep in Guide Mode
- Pulsing hazard alerts
- Voice activity rings
- Smooth transitions

## Performance Considerations

### Optimization Strategies

**Frame Capture**:
- Downscale before encoding (40-50% size)
- JPEG compression (0.4-0.5 quality)
- Configurable intervals to balance responsiveness and bandwidth

**Audio Processing**:
- Efficient downsampling algorithm
- Optimized PCM conversion (no DataView overhead)
- Sequential playback queue to prevent overlap

**Memory Management**:
- Cleanup on unmount
- Stop all media tracks
- Close audio contexts
- Clear intervals and timeouts
- Remove event listeners

**Network**:
- Base64 encoding for binary data
- Streaming audio input
- Efficient frame transmission

### Error Handling

**Connection Errors**:
- Display error status
- Provide audio feedback
- Allow retry via reconnection

**Permission Errors**:
- Clear error messages
- Guidance for granting permissions

**API Errors**:
- Graceful degradation
- User-friendly error messages
- Automatic retry where appropriate

## Security Considerations

**API Key Management**:
- Environment variables only
- Never committed to version control
- Support for multiple env formats

**Permissions**:
- Explicit user consent for camera
- Explicit user consent for microphone
- Explicit user consent for location

**Data Privacy**:
- Local storage for face data
- No server-side storage
- User control over data deletion

**Network Security**:
- HTTPS for API communication
- Secure WebSocket connections

## Deployment Architecture

**Build Process**:
- Vite for bundling
- TypeScript compilation
- React optimization
- Environment variable injection

**Runtime Requirements**:
- Modern browser with WebRTC
- Camera and microphone access
- Internet connectivity
- Gemini API key

**Hosting**:
- Static file hosting (CDN)
- HTTPS required for media access
- Environment configuration

## Testing Strategy

### Unit Testing
- Audio utility functions
- Data transformations
- State management logic

### Integration Testing
- Gemini API integration
- Media stream handling
- Audio pipeline

### Accessibility Testing
- Screen reader compatibility
- Keyboard navigation
- Voice interaction
- Haptic feedback

### User Testing
- Real-world navigation scenarios
- Hazard detection accuracy
- Response time measurements
- User satisfaction surveys

## Future Architecture Considerations

**Scalability**:
- Support for multiple AI models
- Plugin architecture for new features
- Modular component design

**Extensibility**:
- Custom voice training
- Additional language support
- Third-party integrations

**Performance**:
- WebAssembly for audio processing
- Web Workers for frame processing
- Service Workers for offline capability

**Analytics**:
- Usage metrics
- Error tracking
- Performance monitoring
