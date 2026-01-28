# ReadWord - Chinese Learning App for Kids

## Overview

ReadWord is an iOS educational app designed to help children learn Chinese characters through an interactive image-based learning system. The app displays images paired with Chinese text, pinyin, and text-to-speech pronunciation, creating an immersive learning experience for young learners.

## Core Features

### 1. Interactive Image-Based Learning
- **Visual Learning**: Display images with corresponding Chinese characters
- **Automatic Cycling**: Images automatically switch every 10 seconds (configurable)
- **Manual Navigation**: Tap anywhere on the screen to switch to the next image
- **Smart Shuffle Algorithm**: Ensures all images in a library are shown before repeating

### 2. Text Display Modes
- **Pinyin Mode**: Shows romanized pronunciation (e.g., "hóng sè" for red)
- **Chinese Character Mode**: Displays actual Chinese characters (e.g., "红色")
- **One-Tap Toggle**: Switch between modes with a single button press
- **Syllable Highlighting**: Real-time highlighting of syllables during speech playback

### 3. Text-to-Speech Integration
- **Automatic Pronunciation**: Speaks Chinese text when displaying new images
- **Replay Functionality**: Floating replay button to repeat current pronunciation
- **Synchronized Highlighting**: Visual feedback shows which syllable is being spoken
- **Natural Speech Rate**: Optimized speed (0.18x) for language learning

### 4. Resource Library System
- **Multiple Libraries**: Support for different vocabulary sets (beginner, intermediate, etc.)
- **Extensible Design**: Easily add new vocabulary libraries via JSON configuration
- **Current Default**: Beginner vocabulary with 100 basic words (colors, family, objects, etc.)
- **Library Switching**: Seamlessly switch between different learning content sets

### 5. Favorites Management
- **Bookmark Words**: Mark difficult or important words for focused practice
- **Favorites-Only Mode**: Practice only bookmarked content
- **Persistent Storage**: Favorites saved across app sessions
- **Smart Queue**: Separate shuffle queue for favorites list

### 6. Customizable Settings
- **Auto-Switch Toggle**: Enable/disable automatic image cycling
- **Library Selection**: Choose from available vocabulary sets
- **Persistent Preferences**: Settings saved using UserDefaults
- **Countdown Timer**: Visual indicator showing time until next image

### 7. Lifecycle Management
- **Background Pause**: Automatically pauses when app goes to background
- **Auto-Resume**: Resumes playback when returning to foreground
- **Settings Pause**: Timer pauses when entering settings screen
- **Debouncing**: Prevents accidental rapid taps (0.5s threshold)

### 8. Localization Support
- **Bilingual Interface**: Support for English and Simplified Chinese
- **Locale-Aware**: Automatically adapts to device language settings
- **Localizable Strings**: All UI text properly localized

## License

Copyright © 2026. All rights reserved.

## Contact

For questions or feedback about this app, please contact the development team.