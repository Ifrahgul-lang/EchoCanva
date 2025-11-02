This is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load Inter, a custom Google Font.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.
## Project Overview
Echo Canvas is an innovative, fully accessible web application that transforms sounds into beautiful visual art through AI. Built with cutting-edge accessibility features, it enables users to create art using multiple interaction methods including voice commands, touch gestures, and traditional mouse/keyboard inputs.

##  Key Features
🎯 Multi-Modal Accessibility
Voice Commands: Full voice control on every screen

Touch Gestures: Tap patterns for quick actions

Hover Automation: Auto-select options by hovering

Keyboard Navigation: Full keyboard accessibility

Screen Reader Support: Comprehensive ARIA labels

## Visual Styles
Default Style: Full color spectrum with artistic nuance

Accessible Style: High contrast design for visual clarity

##  Voice Control System
Screen-Specific Commands: Context-aware voice processing

Real-time Feedback: Live voice command display

Confirmation Dialogs: Voice-activated button confirmations

Continuous Listening: Always-on voice recognition

## Gesture Controls
Single Tap: Update artwork

Double Tap: Generate share link

Triple Tap: Describe artwork

Press & Hold: Record sound (creation screen)

 
 ## Audio Features
Text-to-Speech: AI art companion descriptions

Accessibility Tones: Audio feedback for interactions

Audio Menus: Voice-guided navigation

Recording Visualization: Real-time waveform display
State Management
Screen Navigation: Welcome → Selection → Creation → Reveal

Voice Recognition: Web Speech API integration

Recording Control: Timer-based sound capture

Modal Management: Update, create, share modals

Chat System: AI art companion conversations

## Accessibility Implementation

WCAG 2.1 Compliance: Full accessibility standards

ARIA Attributes: Comprehensive screen reader support

Focus Management: Logical tab navigation

Color Contrast: Accessible color palettes

Text Alternatives: Descriptive labels throughout

🎮 User Interaction Flow
##  Welcome Screen
Automatic transition to selection

Loading animations

App introduction

##  Style Selection
Voice: Say "Default Style" or "Accessible Style"

Hover: Auto-select after 2 seconds

Click: Direct selection

Visual feedback with selection confirmation

##  Creation Screen
Voice: "Start recording" / "Stop recording"

Touch: Press and hold anywhere

Keyboard: Enter/Space to record

Auto-stop: Leaves orb area

Real-time recording timer

Gesture control indicators

##  Reveal Screen
Tap Controls:

👆 Once: Update art

👆👆 Twice: Share link

👆👆👆 Thrice: Describe art

## Voice Commands:

"Update art" / "One"

"Share link" / "Two"

"Describe again" / "Three"

"Create new"

Hover Automation: Create New button (2 seconds)

Art Companion Chat: Interactive AI conversations
