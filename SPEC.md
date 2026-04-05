# StreakStack - Accountability First Goal Tracker

## Project Overview
- **Project Name:** StreakStack
- **Type:** Single-page web app (Vite + vanilla JS)
- **Core Functionality:** Identity-based goal tracking with failure recovery instead of punishment
- **Target Users:** People who struggle with consistency and want a kinder approach to goals

---

## Pain & Solution
- **Pain:** Only 9% of people keep New Year's resolutions. Traditional trackers punish failure.
- **Solution:** Identity-based framing ("I am a person who..."), failure recovery flows, no guilt trips.

---

## UI/UX Specification

### Layout Structure
- **Header:** Logo + tagline, minimal navigation
- **Main Area:** Tab-based interface (Goals / Dashboard / Recovery)
- **Footer:** Motivational quote, minimal

### Responsive Breakpoints
- Mobile: < 640px (single column, stacked cards)
- Tablet: 640px - 1024px (2-column grid)
- Desktop: > 1024px (3-column grid, sidebar)

### Visual Design

#### Color Palette (Bold, Energetic)
- **Background:** `#0D0D0D` (near black)
- **Card Background:** `#1A1A1A` (dark gray)
- **Primary:** `#FF4D00` (energetic orange-red)
- **Secondary:** `#00E5CC` (teal accent)
- **Success:** `#39FF14` (neon green)
- **Recovery:** `#FFD700` (gold, hopeful)
- **Text Primary:** `#FFFFFF`
- **Text Muted:** `#888888`

#### Typography
- **Headings:** "Bebas Neue", sans-serif (bold, impactful)
- **Body:** "DM Sans", sans-serif (clean, readable)
- **Sizes:** H1: 48px, H2: 32px, Body: 16px, Small: 14px

#### Spacing System
- Base unit: 8px
- Card padding: 24px
- Section gaps: 32px
- Element gaps: 16px

#### Visual Effects
- Glassmorphism cards with subtle blur
- Neon glow on active streaks (`box-shadow: 0 0 20px`)
- Smooth transitions (300ms ease)
- Streak flame animation on active goals

### Components

#### Goal Card
- Identity statement ("I am a person who...")
- Goal title
- Current streak (flame icon + count)
- Last check-in date
- Color accent bar based on streak status

#### Check-in Button
- Large, prominent button
- Glows on hover
- Success animation on click

#### Streak Counter
- Animated flame icon when active
- Pulsing glow when streak is burning
- Recovery mode when streak broken

#### Recovery Modal
- Non-punishing messaging
- "Come back stronger" framing
- Skip day option (no guilt)
- Quick restart button

#### Dashboard
- Total active goals
- Combined streak stats
- Weekly progress chart (simple bars)
- Motivation streak (consecutive days checked in)

---

## Functionality Specification

### Core Features

1. **Goal Creation**
   - Input: Identity statement ("I am a person who...")
   - Input: Goal title
   - Optional: Daily reminder time
   - Output: Goal card with 0-day streak

2. **Daily Check-in**
   - One-click check-in per goal
   - Updates streak count
   - Records timestamp
   - Shows success feedback

3. **Streak Tracking**
   - Increments on daily check-in
   - Resets to 0 if missed a day (before recovery flow)
   - Shows current streak prominently

4. **Failure Recovery Flow**
   - Triggered when streak would break (missed a day)
   - Messaging: "Every comeback starts with a single step"
   - Options: "Jump back in today" or "Take a breath, try tomorrow"
   - No guilt, no punishment

5. **Dashboard**
   - All goals overview
   - Total streak days
   - "Motivation Streak" (checked in at least once per day)
   - Weekly bar chart

### Data Handling
- LocalStorage for persistence
- Data structure:
```json
{
  "goals": [
    {
      "id": "uuid",
      "identity": "I am a person who...",
      "title": "Exercise daily",
      "streak": 5,
      "lastCheckIn": "2026-04-05",
      "createdAt": "2026-04-01"
    }
  ],
  "motivationStreak": 3,
  "lastActiveDate": "2026-04-05"
}
```

### Edge Cases
- Multiple check-ins same day: count only once
- Streak broken: show recovery, not reset
- No goals: show empty state with CTA

---

## Acceptance Criteria

1. ✅ User can create a goal with identity-based framing
2. ✅ User can check-in daily to grow streak
3. ✅ Broken streaks trigger recovery flow (not reset with guilt)
4. ✅ Dashboard shows all goals and streak stats
5. ✅ Data persists across page reloads (localStorage)
6. ✅ Visually distinctive with bold color palette (no generic AI look)
7. ✅ Responsive on mobile, tablet, desktop
8. ✅ Streak flame animation visible on active goals
