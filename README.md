# Opiate - Adaptive Study Companion

An intelligent iOS application that uses real-time physiological and emotional data to provide personalized study guidance through LLM-powered recommendations.

## 🎯 Overview

Opiate is designed to detect student distress using multimodal sensing (heart rate, HRV, facial expressions) and provide dynamic, personalized study technique suggestions, break recommendations, and guided relaxation exercises to optimize learning outcomes.

## ✨ Features

### iPhone App
- **Real-time Vital Monitoring**: Continuous tracking of heart rate, HRV, and stress levels
- **Beautiful Analytics Dashboard**: Interactive charts showing stress trends and study patterns
- **Guided Relaxation Sessions**: Apple Breathe app-style breathing exercises and meditation
- **AI-Powered Study Guidance**: Personalized recommendations based on current stress levels
- **Modern, Intuitive UI**: Stunning interface with smooth animations and gradients

### Apple Watch App
- **Quick Vital Access**: Real-time heart rate and stress monitoring on your wrist
- **Instant Actions**: Quick access to breathing exercises, focus sessions, and break reminders
- **Emergency Relaxation**: Immediate stress relief when stress levels are critically high
- **Study Session Tracking**: Monitor study time and receive gentle reminders

## 🏗️ Architecture

### Core Components

1. **HealthKitManager**: Handles all health data collection and processing
2. **VitalMonitoringView**: Real-time vital signs display with beautiful charts
3. **AnalyticsView**: Comprehensive analytics with interactive charts
4. **RelaxationView**: Guided relaxation sessions with breathing animations
5. **StudyGuidanceView**: AI-powered study recommendations and session management

### Data Flow

```
Wearable Sensors → HealthKit → HealthKitManager → UI Components → LLM API → Personalized Guidance
```

## 🚀 Getting Started

### Prerequisites

- Xcode 15.0+
- iOS 17.0+
- watchOS 10.0+
- Apple Watch (for full functionality)

### Installation

1. Clone the repository
2. Open `Opiate.xcodeproj` in Xcode
3. Select your development team in project settings
4. Build and run on your device

### HealthKit Setup

The app requires HealthKit permissions for:
- Heart Rate
- Heart Rate Variability
- Resting Heart Rate
- Respiratory Rate
- Body Temperature
- Blood Oxygen Saturation

## 📱 Screenshots

### iPhone App
- **Home Dashboard**: Overview of current stress levels and quick actions
- **Vital Monitoring**: Real-time health data with animated charts
- **Analytics**: Historical trends and AI insights
- **Relaxation**: Guided breathing exercises with beautiful animations
- **Study Guidance**: Personalized recommendations based on stress levels

### Apple Watch App
- **Home**: Quick stress level overview and study session controls
- **Vitals**: Detailed health metrics at a glance
- **Quick Actions**: Instant access to breathing, focus, and break features

## 🧠 AI Integration

### Stress Detection Algorithm
The app uses a sophisticated algorithm combining:
- Heart Rate Variability (HRV) analysis
- Resting Heart Rate comparison
- Real-time physiological patterns
- Machine learning models for personalization

### LLM-Powered Guidance
- Contextual study recommendations
- Personalized break suggestions
- Adaptive learning technique suggestions
- Crisis detection and intervention

## 🎨 Design Philosophy

The app follows Apple's Human Interface Guidelines with:
- **Accessibility First**: High contrast, large text, and voice-over support
- **Minimalist Design**: Clean, uncluttered interface focusing on essential information
- **Smooth Animations**: Delightful micro-interactions that enhance user experience
- **Color Psychology**: Strategic use of colors to convey stress levels and emotions

## 🔧 Technical Implementation

### Key Technologies
- **SwiftUI**: Modern declarative UI framework
- **HealthKit**: Health data integration
- **Charts**: Beautiful data visualization
- **Combine**: Reactive programming for data flow
- **Core ML**: On-device machine learning (future enhancement)

### Performance Optimizations
- Efficient HealthKit queries with proper caching
- Smooth animations using SwiftUI's animation system
- Memory-efficient chart rendering
- Background processing for continuous monitoring

## 📊 Data Privacy

- All health data remains on-device
- No personal information is transmitted without explicit consent
- HealthKit provides secure, encrypted data storage
- Optional data sharing with ML backend (user-controlled)

## 🚧 Future Enhancements

- **Facial Expression Recognition**: Camera-based emotion detection
- **Advanced ML Models**: Custom stress detection algorithms
- **Social Features**: Study groups and peer support
- **Integration**: Calendar and productivity app integration
- **Wearable Support**: Additional smartwatch compatibility

## 🤝 Contributing

We welcome contributions! Please see our contributing guidelines for details.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Team

- **Anirudh R.** (22MIA1094)
- **Himani S Kumar** (22MIA1092)  
- **Raazi Faisal Mohiddin** (22MIA1103)

## 📚 Research References

1. Hosseini et al. (2023): Multimodal Stress Detection Using Facial Landmarks and Biometric Signals
2. Choksi et al. (2024): SensEmo: Enabling Affective Learning through Real-time Emotion Recognition with Smartwatches
3. Yu et al. (2025): Multimodal Sensing-Enabled Large Language Models for Automated Emotional Regulation
4. Xu et al. (2024): An Adaptive System for Wearable Devices to Detect Stress Using Physiological Signals

---

*Built with ❤️ for students everywhere*