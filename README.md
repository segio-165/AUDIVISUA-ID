# Computer Vision AI System for Emotion Detection & Gesture Recognition

A comprehensive fullstack application that uses computer vision, machine learning, and speech processing to detect user emotions, recognize gestures, and provide accessibility features for people with disabilities.

## 🚀 Features

### Core Computer Vision Capabilities

1. **Face Emotion Detection**
   - Real-time detection of emotions: happy, sad, angry, surprised, fearful, disgusted, neutral
   - Energy level analysis: sleepy, tired, active
   - Confidence scoring for each emotion
   - Continuous monitoring with database persistence

2. **Hand Gesture Recognition**
   - Detects hand position and movement
   - Recognizes gestures: thumbs up, peace sign, open palm, pointing, hand raised
   - Left and right hand differentiation
   - Confidence-based gesture validation

3. **Speech Processing**
   - Real-time speech-to-text recognition (requires browser support)
   - Text-to-speech synthesis for verbalization
   - Multi-language support
   - Accessibility for users with mobility challenges

### Analytics & Trends

- Historical emotion tracking with visualizations
- Gesture frequency analysis
- Energy level trending
- Statistical summaries (average happiness, activeness, etc.)
- Time-series charts using Recharts

### External Device Integration

- **Flexible Architecture** for connecting sensors and actuators
- Multiple protocols supported: HTTP, MQTT, WebSocket
- Device configuration management
- Active/inactive device toggling
- Real-time data synchronization

## 📊 Database Schema

### Tables

- **users**: User profiles and identification
- **emotionRecords**: Emotion detection results with confidence scores
- **gestureRecords**: Gesture detection and hand position data
- **speechRecords**: Speech transcription and synthesis records
- **userTrends**: Analyzed trends for emotions, gestures, and energy levels
- **deviceConfigurations**: External sensor/actuator setup
- **trainingData**: References to external datasets (Kaggle, HuggingFace)
- **modelMetrics**: ML model performance metrics
- **activityLogs**: System activity and error logging

## 🛠️ Technology Stack

### Backend
- **Next.js 16** - App Router with API routes
- **TypeScript** - Type-safe development
- **PostgreSQL** - Data persistence
- **Drizzle ORM** - Type-safe database operations
- **TensorFlow.js** - Client-side ML inference

### Frontend
- **React 19** - UI framework
- **Tailwind CSS** - Styling
- **Recharts** - Data visualization
- **Web Speech API** - Browser native speech recognition and synthesis

### ML & Computer Vision
- **TensorFlow.js** - Machine learning in the browser
- **Face Detection Models** - Emotion and facial analysis
- **Hand Pose Detection** - Gesture recognition
- **Custom Heuristics** - Real-time emotion analysis

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL database
- Modern browser with webcam support
- Microphone for speech input

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables in `.env`:
   ```
   DATABASE_URL=postgresql://user:password@localhost:5432/app_db
   ```

4. Initialize the database:
   ```bash
   npx drizzle-kit push
   ```

5. Start development server:
   ```bash
   npm run dev
   ```

### Running in Production

```bash
npm run build
npm start
```

## 💻 API Endpoints

### Users
- `POST /api/users` - Create new user
- `GET /api/users` - List all users

### Emotions
- `POST /api/emotion` - Save emotion record
- `GET /api/emotion?userId={id}&limit={n}` - Get emotion history

### Gestures
- `POST /api/gesture` - Save gesture record
- `GET /api/gesture?userId={id}&limit={n}` - Get gesture history

### Speech
- `POST /api/speech` - Save speech record
- `GET /api/speech?userId={id}&limit={n}` - Get speech history

### Trends
- `GET /api/trends?userId={id}&trendType={type}` - Get trend analysis
- `POST /api/trends` - Generate new trend analysis

### Devices
- `POST /api/devices` - Add external device
- `GET /api/devices?userId={id}` - List user's devices
- `PUT /api/devices/{id}` - Update device status
- `DELETE /api/devices/{id}` - Remove device

## 🎯 Usage

### Computer Vision Dashboard

1. **Start Detection**
   - Click "Start Detection" to begin monitoring
   - System will analyze face emotions and hand gestures in real-time
   - Results are displayed with confidence scores

2. **Listen to Speech**
   - Click "Listen" button to start speech recognition
   - Speak to the microphone
   - System will transcribe and verbalize the recognized text

3. **Test Text-to-Speech**
   - Click "Test TTS" to verify speech synthesis
   - System will verbalize test message

### Analytics Dashboard

- View emotion trends over time
- Monitor gesture frequencies
- Analyze energy level patterns
- Review statistical summaries

### Device Manager

- Add external sensors/actuators (HTTP, MQTT, WebSocket)
- Configure device endpoints and parameters
- Toggle devices on/off
- Manage device lifecycle

## 🤖 Machine Learning Integration

### Current Implementation

The system uses:
- **Face Detection**: Simple variance-based detection with mock landmarks
- **Gesture Recognition**: Rule-based gesture classification from hand positions
- **Emotion Analysis**: Heuristic-based emotion scoring from facial characteristics

### Integration with External Models

The architecture supports:

1. **Kaggle Datasets**
   - Emotion dataset download integration
   - Face expression training data
   - Gesture recognition datasets

2. **HuggingFace Models**
   - Pre-trained emotion detection models
   - Fine-tunable gesture models
   - Transfer learning capabilities

3. **Custom Training**
   - User-collected training data
   - Model performance metrics tracking
   - Historical accuracy monitoring

### To Add Real ML Models

Replace CV utilities with actual models:

```typescript
// In src/lib/cv-utils-simple.ts
// Add actual TensorFlow model loading:
import * as tf from "@tensorflow/tfjs";

const model = await tf.loadLayersModel('file://model.json');
const predictions = await model.predict(imageData);
```

## 📱 Accessibility Features

### For Users with Mobility Challenges

- **Gesture Controls**: Raise hand to trigger actions
- **Voice Commands**: Speak to control system
- **Haptic Feedback Ready**: Support for vibration devices
- **Text-to-Speech**: Audio feedback for all actions

### For Users with Visual Impairment

- **Audio Descriptions**: Voice feedback for all events
- **Keyboard Navigation**: Full keyboard support
- **High Contrast Mode**: Dark theme support

### For Users with Speech Challenges

- **Gesture Recognition**: Alternative to voice input
- **Customizable Gestures**: Train system to recognize personal gestures
- **Slow Speech Support**: Extended speech recognition timeouts

## 🔒 Security Considerations

- Server-side API routes for sensitive operations
- Database query validation with Drizzle ORM
- Environment variable management
- CORS protection for API endpoints

## 📈 Performance Optimization

- Client-side ML inference (TensorFlow.js)
- Efficient database queries with limits
- Debounced real-time updates
- Canvas optimization for video processing
- Dynamic component loading (next/dynamic)

## 🐛 Troubleshooting

### Camera/Microphone Not Working

- Check browser permissions
- Ensure HTTPS in production
- Verify device is not in use by other apps

### Detection Not Accurate

- Improve lighting conditions
- Ensure clear view of face/hands
- Increase confidence threshold
- Collect more training data

### Database Errors

- Verify PostgreSQL connection
- Check schema is initialized (`npx drizzle-kit push`)
- Review database logs

## 📚 Architecture

```
src/
├── app/
│   ├── api/              # API route handlers
│   ├── layout.tsx        # Root layout
│   ├── page.tsx          # Main dashboard
│   └── globals.css       # Global styles
├── components/
│   ├── CVDashboard.tsx   # Computer vision interface
│   ├── AnalyticsDashboard.tsx  # Trends visualization
│   └── DeviceManager.tsx # Sensor/actuator management
├── lib/
│   ├── cv-utils-simple.ts    # Vision processing
│   └── speech-utils.ts        # Speech I/O
└── db/
    ├── schema.ts         # Database tables
    └── index.ts          # Database connection
```

## 🚀 Future Enhancements

1. **Advanced ML Models**
   - Real MediaPipe integration
   - TensorFlow Lite models
   - Edge Impulse integration

2. **Multi-User Support**
   - User authentication
   - Role-based access control
   - Private data isolation

3. **Extended Accessibility**
   - Eye-gaze tracking
   - Emotion-based recommendations
   - Personalized gesture training

4. **Real-time Collaboration**
   - WebSocket for live data streaming
   - Multi-user session management
   - Shared analytics dashboards

5. **Mobile Support**
   - React Native version
   - iOS/Android apps
   - Mobile sensor integration

## 📄 License

MIT License - Feel free to use this system for research, education, and commercial purposes.

## 🤝 Contributing

Contributions are welcome! Areas for contribution:

- ML model improvements
- Accessibility enhancements
- Device integrations
- Documentation
- Bug fixes

## 📧 Support

For issues, feature requests, or questions, please open an issue in the repository.

---

**Created with ❤️ for accessibility and AI-powered human understanding**
"# AUDIVISUA-ID" 
