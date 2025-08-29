# CoffeeBeanAI - Coffee Bean Analysis System

## Author : Randi Hansani

---

# Bean Pulze - Mobile Application

Bean Pulze is a React Native mobile application built with Expo, designed to help users capture, analyze, and perfect their coffee beans using AI-powered tools. The app provides features for disease detection, quality analysis, user authentication, and reporting, all integrated with Firebase and Redux for state management.

## Features
- **AI-Powered Coffee Bean Analysis**: Capture images and analyze bean quality and diseases.
- **Disease Detection**: Select symptoms or use image analysis to detect common coffee bean diseases.
- **User Authentication**: Sign up, log in, and manage your profile securely (Firebase Auth, Google login supported).
- **Reports & Advice**: View historical reports and receive actionable advice for bean care.
- **Modern UI**: Custom modals, splash screens, and themed components for a smooth user experience.

## Screens
- SplashScreen
- Authentication (Welcome, Login, Signup)
- Home (Quick Actions)
- Capture (Image picker, AI analysis)
- Disease (Symptom selection, AI prediction)
- Report (History, filtering)
- Advice (Care tips)
- EditProfile (Profile management)
- More (Contact, Privacy Policy)

## Tech Stack
- **React Native** (0.76.9)
- **Expo** (52.0.46)
- **Firebase** (Firestore, Auth)
- **Redux Toolkit**
- **React Navigation**
- **Date-fns**
- **Expo Image Picker, Haptics, Toast Message**

## Project Structure
```
├── App.js
├── index.js
├── app.json
├── babel.config.js
├── package.json
├── assets/
├── components/
├── constants/
├── redux/
├── screens/
├── src/
└── ios/
```

## Getting Started

### Prerequisites
- Node.js & npm
- Expo CLI (`npm install -g expo-cli`)

### Installation
1. Clone the repository:
   ```sh
   git clone https://github.com/Radeee21/CoffeeBeans_Frontend.git
   cd CoffeeBeans_Frontend
   ```
2. Install dependencies:
   ```sh
   npm install
   ```
3. Start the Expo development server:
   ```sh
   npm start
   ```
4. Run on your device:
   - Android: `npm run android`
   - iOS: `npm run ios`
   - Web: `npm run web`

### Firebase Setup
- The app uses Firebase for authentication and Firestore. Configuration is in `src/firebaseConfig.js`.
- Ensure your Firebase project credentials are set correctly.

## Usage
- Launch the app and sign up or log in.
- Use the Home screen to capture images or check diseases.
- View reports and get advice for your beans.
- Edit your profile and access more options from the More screen.

## Assets
- All images and icons are stored in the `assets/` folder.

## Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

