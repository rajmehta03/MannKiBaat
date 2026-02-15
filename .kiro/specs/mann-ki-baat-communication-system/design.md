# Design Document: MaNN Ki BAAT Communication System

## Overview

The MaNN Ki BAAT Communication System is a web-based real-time communication platform that bridges the communication gap between mute and speaking individuals through advanced AI-powered sign language recognition, speech-to-text conversion, and optional voice synthesis. The system leverages modern web technologies, machine learning models, and real-time communication protocols to deliver a seamless, low-latency meeting experience.

This design document outlines the system architecture, component interactions, data flows, technology choices, and implementation strategies for building a scalable, secure, and accessible communication platform.

## System Architecture Overview

The MaNN Ki BAAT system follows a client-server architecture with real-time bidirectional communication capabilities. The architecture is composed of four primary layers:

1. **Presentation Layer (Frontend)**: React.js-based web application providing the user interface
2. **Application Layer (Backend)**: Node.js/Express.js server handling business logic and orchestration
3. **AI Processing Layer**: TensorFlow and OpenCV-based modules for sign language recognition and speech processing
4. **Data Layer**: MongoDB database for persistent storage of user data and session information

The system utilizes WebRTC for peer-to-peer video/audio streaming and Socket.IO for real-time signaling and messaging, creating a hybrid architecture that balances server load with direct peer communication.

## High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                          CLIENT BROWSER                              │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    React.js Frontend                          │  │
│  │  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐    │  │
│  │  │   Video UI  │  │  Chat UI     │  │  Caption Display │    │  │
│  │  └─────────────┘  └──────────────┘  └──────────────────┘    │  │
│  │  ┌─────────────────────────────────────────────────────────┐ │  │
│  │  │           WebRTC Media Streams (P2P)                    │ │  │
│  │  └─────────────────────────────────────────────────────────┘ │  │
│  │  ┌─────────────────────────────────────────────────────────┐ │  │
│  │  │      MediaPipe (Client-side Gesture Detection)          │ │  │
│  │  └─────────────────────────────────────────────────────────┘ │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                              │                                       │
│                              │ Socket.IO / HTTPS                     │
└──────────────────────────────┼───────────────────────────────────────┘
                               │
┌──────────────────────────────┼───────────────────────────────────────┐
│                              ▼                                       │
│                    APPLICATION SERVER                                │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │              Node.js + Express.js Backend                     │  │
│  │  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐    │  │
│  │  │   Auth      │  │  Room        │  │  WebRTC          │    │  │
│  │  │   Service   │  │  Manager     │  │  Signaling       │    │  │
│  │  └─────────────┘  └──────────────┘  └──────────────────┘    │  │
│  │  ┌─────────────────────────────────────────────────────────┐ │  │
│  │  │              Socket.IO Server                           │ │  │
│  │  └─────────────────────────────────────────────────────────┘ │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                              │                                       │
│                              │                                       │
│  ┌───────────────────────────┼───────────────────────────────────┐  │
│  │                           ▼                                   │  │
│  │                   AI PROCESSING LAYER                        │  │
│  │  ┌──────────────────────┐  ┌──────────────────────────────┐ │  │
│  │  │  Sign Language       │  │  Speech-to-Text              │ │  │
│  │  │  Recognition Module  │  │  Module                      │ │  │
│  │  │  (TensorFlow)        │  │  (Web Speech API/External)   │ │  │
│  │  └──────────────────────┘  └──────────────────────────────┘ │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │  Voice Synthesis Module (Text-to-Speech API)            │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                              │                                       │
│                              │                                       │
│  ┌───────────────────────────┼───────────────────────────────────┐  │
│  │                           ▼                                   │  │
│  │                      DATA LAYER                              │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │                  MongoDB Database                        │ │  │
│  │  │  - User Accounts    - Meeting Sessions                  │ │  │
│  │  │  - Authentication   - Chat History                      │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```


## Component Breakdown

### Frontend Components (React.js)

#### 1. Authentication Module
**Responsibility**: Handle user registration, login, and session management

**Key Components**:
- `LoginForm`: User login interface with email/password validation
- `RegisterForm`: New user registration with input validation
- `AuthContext`: React Context for managing authentication state globally
- `ProtectedRoute`: Higher-order component for route protection

**Technologies**:
- React.js for UI components
- React Router for navigation
- JWT tokens for session management
- LocalStorage for token persistence

#### 2. Video Meeting Interface
**Responsibility**: Display video streams, manage meeting layout, and handle user interactions

**Key Components**:
- `MeetingRoom`: Main container for meeting interface
- `VideoGrid`: Dynamic grid layout for participant video streams
- `VideoTile`: Individual participant video component with controls
- `LocalVideo`: User's own video feed with preview
- `ScreenShare`: Component for displaying shared screens

**Technologies**:
- WebRTC for video/audio streaming
- MediaStream API for camera/microphone access
- CSS Grid for responsive layout

#### 3. Sign Language Detection Module (Client-Side)
**Responsibility**: Capture video frames and perform initial gesture detection

**Key Components**:
- `GestureCapture`: Captures video frames from user's camera
- `MediaPipeProcessor`: Integrates MediaPipe Hands for hand landmark detection
- `GestureBuffer`: Buffers gesture sequences for recognition
- `GestureVisualizer`: Displays hand landmarks overlay for user feedback

**Technologies**:
- MediaPipe Hands (Google's hand tracking solution)
- Canvas API for frame processing
- WebGL for GPU-accelerated processing

**Implementation Details**:
```javascript
// MediaPipe integration for hand detection
const hands = new Hands({
  locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`
});

hands.setOptions({
  maxNumHands: 2,
  modelComplexity: 1,
  minDetectionConfidence: 0.7,
  minTrackingConfidence: 0.7
});

// Process video frames
hands.onResults((results) => {
  if (results.multiHandLandmarks) {
    // Extract hand landmarks (21 points per hand)
    const landmarks = results.multiHandLandmarks;
    // Send to backend for gesture recognition
    sendGestureData(landmarks);
  }
});
```

#### 4. Caption Display Module
**Responsibility**: Display real-time captions for both sign language and speech

**Key Components**:
- `CaptionOverlay`: Floating caption display with customizable position
- `CaptionHistory`: Scrollable history of all captions
- `CaptionSettings`: User preferences for font size, color, position
- `SpeakerLabel`: Identifies who is speaking/signing

**Features**:
- Auto-scrolling caption history
- Speaker identification with color coding
- Adjustable font size and contrast
- Persistent user preferences

#### 5. Chat Module
**Responsibility**: Text-based messaging between participants

**Key Components**:
- `ChatPanel`: Sidebar panel for chat interface
- `MessageList`: Scrollable list of chat messages
- `MessageInput`: Text input with send button
- `MessageBubble`: Individual message component with timestamp

**Technologies**:
- Socket.IO client for real-time messaging
- Emoji support via emoji-mart library
- Message sanitization to prevent XSS

#### 6. Screen Share Module
**Responsibility**: Enable participants to share their screens

**Key Components**:
- `ScreenShareButton`: Control to start/stop screen sharing
- `ScreenShareDisplay`: Full-screen display of shared content
- `ScreenShareControls`: Controls for screen share presenter

**Technologies**:
- Screen Capture API (`getDisplayMedia`)
- WebRTC for screen stream transmission

### Backend Components (Node.js + Express.js)

#### 1. Authentication Service
**Responsibility**: Manage user accounts, authentication, and authorization

**Key Modules**:
- `authController`: Handles registration and login requests
- `jwtService`: Generates and validates JWT tokens
- `passwordService`: Hashes and verifies passwords using bcrypt
- `sessionManager`: Manages active user sessions

**API Endpoints**:
```
POST /api/auth/register - Create new user account
POST /api/auth/login - Authenticate user and return JWT
POST /api/auth/logout - Invalidate user session
GET /api/auth/verify - Verify JWT token validity
POST /api/auth/refresh - Refresh expired token
```

**Security Measures**:
- Password hashing with bcrypt (10 rounds)
- JWT tokens with 24-hour expiration
- Refresh tokens for extended sessions
- Rate limiting on authentication endpoints

#### 2. Room Management Service
**Responsibility**: Create, manage, and coordinate meeting rooms

**Key Modules**:
- `roomController`: Handles room creation and management
- `roomStore`: In-memory store for active rooms (Redis for production)
- `participantManager`: Tracks participants in each room
- `permissionManager`: Manages host privileges and permissions

**API Endpoints**:
```
POST /api/rooms/create - Create new meeting room
GET /api/rooms/:roomId - Get room details
POST /api/rooms/:roomId/join - Join existing room
POST /api/rooms/:roomId/leave - Leave room
DELETE /api/rooms/:roomId - End meeting (host only)
PUT /api/rooms/:roomId/settings - Update room settings
```

**Room State Management**:
```javascript
// Room data structure
{
  roomId: "unique-room-id",
  hostId: "user-id",
  participants: [
    {
      userId: "user-id",
      socketId: "socket-id",
      role: "host|participant",
      audioEnabled: true,
      videoEnabled: true,
      screenSharing: false
    }
  ],
  settings: {
    waitingRoomEnabled: false,
    maxParticipants: 10,
    allowScreenShare: true
  },
  createdAt: "timestamp",
  active: true
}
```

#### 3. WebRTC Signaling Server
**Responsibility**: Facilitate WebRTC peer connection establishment

**Key Modules**:
- `signalingHandler`: Manages WebRTC signaling messages
- `iceServer`: Provides STUN/TURN server configuration
- `peerConnectionManager`: Tracks peer connections

**Signaling Flow**:
1. Client A sends offer to server
2. Server forwards offer to Client B
3. Client B sends answer to server
4. Server forwards answer to Client A
5. ICE candidates exchanged through server
6. Direct P2P connection established

**Socket.IO Events**:
```javascript
// Signaling events
socket.on('offer', (data) => { /* Forward offer */ });
socket.on('answer', (data) => { /* Forward answer */ });
socket.on('ice-candidate', (data) => { /* Forward ICE candidate */ });
socket.on('peer-disconnect', (data) => { /* Handle disconnect */ });
```

#### 4. Socket.IO Real-Time Communication Server
**Responsibility**: Handle real-time bidirectional communication

**Key Features**:
- Room-based message broadcasting
- Presence detection (user online/offline)
- Automatic reconnection handling
- Message queuing for offline users

**Socket Events**:
```javascript
// Chat events
socket.on('chat-message', (data) => { /* Broadcast to room */ });

// Caption events
socket.on('caption-update', (data) => { /* Broadcast caption */ });

// Room events
socket.on('participant-joined', (data) => { /* Notify room */ });
socket.on('participant-left', (data) => { /* Notify room */ });

// Control events
socket.on('mute-participant', (data) => { /* Host control */ });
socket.on('end-meeting', (data) => { /* Close room */ });
```

### AI Processing Layer

#### 1. Sign Language Recognition Module
**Responsibility**: Convert hand landmarks to text interpretations

**Architecture**:
```
Hand Landmarks → Feature Extraction → Gesture Classification → Text Output
```

**Key Components**:
- `landmarkProcessor`: Normalizes and preprocesses hand landmark data
- `featureExtractor`: Extracts relevant features from landmark sequences
- `gestureClassifier`: TensorFlow model for gesture recognition
- `languageModel`: Converts gesture sequences to coherent text

**Model Architecture**:
```
Input: Hand landmarks (21 points × 3 coordinates × 2 hands = 126 values)
       ↓
Normalization Layer (center and scale landmarks)
       ↓
LSTM Layer (128 units) - captures temporal patterns
       ↓
LSTM Layer (64 units) - refines temporal features
       ↓
Dense Layer (128 units, ReLU activation)
       ↓
Dropout Layer (0.3) - prevents overfitting
       ↓
Dense Layer (num_gestures, Softmax activation)
       ↓
Output: Gesture probabilities
```

**Training Data**:
- Pre-trained on sign language datasets (ASL, ISL)
- Fine-tuned with custom gesture recordings
- Minimum 1000 samples per gesture class
- Data augmentation (rotation, scaling, noise)

**Inference Pipeline**:
```javascript
// Receive landmarks from client
app.post('/api/ai/recognize-gesture', async (req, res) => {
  const { landmarks, sequence } = req.body;
  
  // Preprocess landmarks
  const normalized = normalizeLandmarks(landmarks);
  
  // Run inference
  const prediction = await model.predict(normalized);
  
  // Get top prediction
  const gesture = getTopPrediction(prediction);
  
  // Convert to text
  const text = gestureToText(gesture);
  
  // Return result
  res.json({ text, confidence: gesture.confidence });
});
```

**Performance Optimization**:
- Model quantization for faster inference
- Batch processing for multiple frames
- GPU acceleration when available
- Caching for repeated gestures

#### 2. Speech-to-Text Module
**Responsibility**: Convert spoken audio to text captions

**Implementation Options**:

**Option A: Web Speech API (Client-Side)**
```javascript
const recognition = new webkitSpeechRecognition();
recognition.continuous = true;
recognition.interimResults = true;
recognition.lang = 'en-US';

recognition.onresult = (event) => {
  const transcript = event.results[event.results.length - 1][0].transcript;
  sendCaption(transcript);
};
```

**Option B: External API (Server-Side)**
- Google Cloud Speech-to-Text API
- Azure Speech Services
- AWS Transcribe

**Chosen Approach**: Hybrid
- Use Web Speech API for low-latency initial transcription
- Send audio to server for higher-accuracy transcription
- Display interim results immediately, update with final results

**Audio Processing Pipeline**:
```
Microphone → Audio Stream → VAD → Speech Recognition → Text Output
```

**Voice Activity Detection (VAD)**:
- Detects when user is speaking vs. silence
- Reduces unnecessary processing
- Improves caption timing

#### 3. Voice Synthesis Module
**Responsibility**: Generate natural-sounding speech from text

**Implementation**:
- **Primary**: Web Speech Synthesis API (browser-based)
- **Fallback**: External TTS API (Google Cloud TTS, Amazon Polly)

**Client-Side Implementation**:
```javascript
const synth = window.speechSynthesis;

function speakText(text, voiceSettings) {
  const utterance = new SpeechSynthesisUtterance(text);
  utterance.voice = voiceSettings.selectedVoice;
  utterance.rate = voiceSettings.rate || 1.0;
  utterance.pitch = voiceSettings.pitch || 1.0;
  utterance.volume = voiceSettings.volume || 1.0;
  
  synth.speak(utterance);
}
```

**Voice Customization**:
- User can select preferred voice
- Adjustable speech rate (0.5x to 2x)
- Adjustable pitch and volume
- Voice settings persist across sessions

**Server-Side TTS (Fallback)**:
```javascript
// Using Google Cloud TTS
const textToSpeech = require('@google-cloud/text-to-speech');
const client = new textToSpeech.TextToSpeechClient();

async function synthesizeSpeech(text) {
  const request = {
    input: { text },
    voice: { languageCode: 'en-US', ssmlGender: 'NEUTRAL' },
    audioConfig: { audioEncoding: 'MP3' }
  };
  
  const [response] = await client.synthesizeSpeech(request);
  return response.audioContent;
}
```

### Data Layer (MongoDB)

#### Database Schema

**Users Collection**:
```javascript
{
  _id: ObjectId,
  email: String (unique, indexed),
  passwordHash: String,
  name: String,
  profilePicture: String (URL),
  preferences: {
    captionFontSize: Number,
    captionPosition: String,
    voiceSynthesisEnabled: Boolean,
    selectedVoice: String,
    theme: String
  },
  createdAt: Date,
  lastLogin: Date
}
```

**Rooms Collection** (for persistent room data):
```javascript
{
  _id: ObjectId,
  roomId: String (unique, indexed),
  hostId: ObjectId (ref: Users),
  roomName: String,
  settings: {
    waitingRoomEnabled: Boolean,
    maxParticipants: Number,
    allowScreenShare: Boolean,
    recordingEnabled: Boolean
  },
  createdAt: Date,
  endedAt: Date,
  active: Boolean
}
```

**ChatMessages Collection** (optional, for history):
```javascript
{
  _id: ObjectId,
  roomId: String (indexed),
  userId: ObjectId (ref: Users),
  userName: String,
  message: String,
  timestamp: Date,
  type: String (enum: ['text', 'system'])
}
```

**Sessions Collection** (for active sessions):
```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref: Users),
  token: String (indexed),
  refreshToken: String,
  expiresAt: Date,
  createdAt: Date,
  ipAddress: String,
  userAgent: String
}
```


## Data Flow Description

### Complete System Data Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                        USER INTERACTION                              │
└────────────┬────────────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────────────┐
│  AUTHENTICATION FLOW                                                 │
│  1. User enters credentials                                          │
│  2. Frontend sends POST /api/auth/login                             │
│  3. Backend validates credentials      