## Project Overview

**Name Ideas:** SpineFinder, ThriftScan, CD Digger

**Core Function:** A mobile-friendly web app that lets you photograph CD spines at thrift stores, automatically identifies the albums, and gives you personalized recommendations on what's worth buying based on your music taste.

---

## User Flow

1. **User opens the PWA on their phone** while browsing a thrift store
2. **Takes a photo** of CD spines in a box/shelf (maybe 5-10 visible spines per photo)
3. **App processes the image** via Gemini API to extract:
   - Artist names
   - Album titles
   - Any other visible text
4. **App analyzes the findings** against the user's profile/preferences
5. **Displays recommendations:**
   - "🔥 Highly Recommended: [Album Name] by [Artist]"
   - "✓ Worth checking: [Album Name]"
   - "Skip: [Album Name]"
   - Brief reasoning (genre match, similar to favorites, rare find, etc.)

---

## Key Features

**Phase 1 (MVP):**
- Camera interface for taking photos
- Gemini API integration for spine OCR
- Simple user profile (favorite genres, artists, era preferences)
- Basic recommendation logic
- Clean results display

**Phase 2 (if you expand it):**
- Scan history/collection tracker
- "Already own this" detection
- Price estimation (typical value of the CD)
- Spotify/Apple Music links for preview
- Multiple photos per session with aggregate recommendations
- Offline photo queue

---

## Technical Architecture

**Frontend (PWA):**
- HTML/CSS/JavaScript (or React if you prefer)
- Camera API access for photo capture
- Service worker for PWA functionality (installable, works offline-ish)
- Local storage for user profile and scan history

**Backend:**
- Lightweight server (Flask/FastAPI or even serverless functions)
- Handles image uploads
- Calls Google Gemini API with the photo
- Parses Gemini response (album/artist data)
- Runs recommendation logic based on user profile
- Returns structured results to frontend

**API:**
- Google Gemini 1.5 Flash (free tier)
- Vision capability for reading CD spines
- Text generation for recommendations

**Data Storage:**
- User profiles: Local storage or simple database (if you go multi-user)
- Scan cache: Store spine image hash → album data to avoid re-scanning
- Optional: Simple PostgreSQL/SQLite for persistence

---

## User Profile Structure

```
{
  favoriteGenres: ["rock", "indie", "electronic"],
  favoriteArtists: ["Radiohead", "Daft Punk"],
  eraPreferences: ["90s", "2000s"],
  avoidGenres: ["country"],
  collectingGoals: "rare finds" | "complete discography" | "hidden gems"
}
```

---

## Recommendation Logic

The app sends Gemini a prompt like:
```
"I found these CDs: [list from OCR]
My music profile: [user preferences]
Which ones should I buy and why? Rate each as: Must Buy, Worth Checking, or Skip."
```

Gemini responds with personalized recommendations explaining matches to user taste.

---

## MVP Development Steps

1. **Build basic camera interface** - mobile web page that captures photos
2. **Integrate Gemini API** - send test image, parse response
3. **Create simple profile setup** - form to input music preferences
4. **Wire up recommendation flow** - photo → Gemini → recommendations → display
5. **Polish UI** - make it usable in-store (big buttons, clear results)
6. **Test in actual thrift store** - iterate based on real-world conditions (lighting, angles, etc.)

---

## Challenges to Anticipate

- **CD spine readability:** Worn spines, weird angles, small text - may need prompt engineering or image preprocessing
- **Thrift store lighting:** Could affect photo quality
- **Internet reliability:** Have loading states, maybe allow photo queue
- **Album disambiguation:** "Greatest Hits" appears on many spines - need context

---