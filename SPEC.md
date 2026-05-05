# SPEC.md - Stranger Things Science Quiz

## Project Overview
- **Name**: The Upside Down Quiz
- **Type**: Interactive web game (single HTML file)
- **Core Functionality**: Kahoot-style quiz with 3 questions based on textbook images
- **Target Users**: 9-year-old children

## Visual & Rendering Specification

### Theme & Aesthetic
- **Style**: Stranger Things / Upside Down world
- **Color Palette**:
  - Primary: Dark charcoal (#1a1a2e) - background
  - Accent 1: Neon red (#e50914) - Upside Down energy
  - Accent 2: Electric blue (#00d4ff) - Portal glow
  - Accent 3: Warning yellow (#ffba08) - Monster eyes / highlights
  - Text: Off-white (#f0f0f0)
- **Typography**:
  - Headings: "Creepster" (Google Fonts) - monster/horror feel
  - Body: "Nunito" (Google Fonts) - kid-friendly, readable

### Layout
- **Mobile-first responsive design**
- **Full-screen game container**
- **Sections**:
  1. Start Screen (portal entrance)
  2. Question screens (3 total)
  3. Results screen

### Visual Effects
- Animated portal/ripple effect on start
- Glowing borders on answer buttons
- Screen shake on wrong answer
- Pulse effect on correct answer
- Particle-like fog effect (CSS only)
- Upside Down distortion filter on transition

## Game Specification

### Questions (from images)

**Q1: World War II**
- Question: "When did World War II end?"
- Options: 1945 (correct), 1939, 1940, 1944
- Image reference: kahoot1.jfif

**Q2: Human Body**
- Question: "Which organ pumps blood to the whole body?"
- Options: Heart (correct), Lungs, Brain, Stomach
- Image reference: kahoot2.jfif

**Q3: States of Matter**
- Question: "Which statement is TRUE?"
- Options showing three states.
- Correct: "Steam is water in gas form" OR "All substances can be solid, liquid or gas"
- Image reference: kahoot3.jfif

### Game Flow
1. Start screen with "Enter the Portal" button
2. Each question: 30 seconds to answer
3. After each answer: immediate feedback (correct/wrong)
4. After all 3 questions: show score and rating

### Scoring
- +100 points per correct answer
- Time bonus: extra points for fast answers
- Final rating based on score:
  - 300+: " Hawkins Hero!"
  - 200: "Dungeon Master"
  - 100: "Demogorgon Survivor"
  - 0-100: "Lost in Upside Down"

## Interaction Specification

### Controls
- Tap/click on answer buttons
- Visual feedback on hover/tap
- Sound effects (optional, CSS animation fallback)

### Animations
- Portal swirl on start
- Question fade-in
- Button highlight on selection
- Correct: green glow + confetti-like particles
- Wrong: red shake + monster face flash

## Technical Implementation
- Single HTML file with embedded CSS and JS
- No external dependencies except Google Fonts
- Vanilla JS, no frameworks
- CSS animations only (no Canvas needed)

## Acceptance Criteria
1. ✅ Displays start screen with Stranger Things theme
2. ✅ Shows 3 questions with correct options
3. ✅ Timer counts down from 30 seconds per question
4. ✅ Immediate feedback on answer selection
5. ✅ Final score displayed with rating
6. ✅ Responsive on mobile (min 320px width)
7. ✅ Child-appropriate (no scary content, just theme)
8. ✅ All 3 images usable in quiz context