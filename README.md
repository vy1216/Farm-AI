# Farm-AI
You are an expert product designer and full-stack developer.

⚡ GOAL
Design and implement a beautiful, realistic, fully functional prototype of a **rural livestock health assistant** app.

The app is a **responsive web app** (desktop + mobile) built with:
- Frontend: React (TypeScript preferred, but JS is okay)
- Backend: Node.js + Express (APIs only, AI logic can be placeholders/mock)
- Styling: modern, clean design (no “AI-generated generic” look)

The app’s purpose:
A small livestock farmer can:
1. See what the app does (landing/intro screen).
2. Sign up/login via phone.
3. Add animals.
4. Perform an **AI Health Check** using photo + symptoms.
5. Get a triage result (risk/possible issue/advice).
6. Connect with vets/para-vets.
7. View basic health history & reminders.
8. See future (coming soon) modules like animal trading & machine sharing.

You are designing BOTH:
- The UI/UX layout (all screens + navigation).
- The data flow and React/Node structure with placeholder APIs.

==================================================================
🎨 DESIGN & THEME
==================================================================
Overall vibe:
- Rural, trustworthy, health-oriented, modern.
- Should feel like a serious product, not a “toy project”.

Color palette (suggested):
- Primary: deep green (#1B5E20 or similar) → trust, agriculture, health.
- Secondary: warm earthy beige/sand (#F5F0E6 or similar) → rural warmth.
- Accent: soft yellow/orange (#FFC857) → highlights and CTAs.
- Danger: red (#C62828) for high risk.
- Success: green (#2E7D32) for low risk.

Typography:
- Use a clean, readable sans-serif (e.g., Inter, Roboto, or similar).
- Larger font sizes for rural usability: do NOT make text tiny.
- Good contrast for readability.

Icons:
- Use icons that fit the theme:
  - Cow/buffalo/goat → animal features.
  - Stethoscope/doctor → vet.
  - Camera → photo capture.
  - Mic → voice input.
  - Bell/clock → reminders.
  - Tractor → future machine sharing.
  - Market/shop → future marketplace.
- Icons must be consistent in style (same icon set).

Layout:
- Big buttons.
- Clear spacing.
- Avoid clutter.
- Everything should be usable on a mobile screen with thumb.

==================================================================
📱 MAIN SCREENS & FLOWS
==================================================================

The app should have these main routes:

1. `/` → Landing / Overview screen
2. `/login` → Login (phone + OTP)
3. `/signup` → Signup (phone + OTP + name + village)
4. `/app/home` → Main Home Screen (after login)
5. `/app/health-check` → Health Check flow
6. `/app/vets` → Vet list
7. `/app/animals` → Animal list + profiles
8. `/app/learn` → Educational content
9. `/app/about` (optional) → About / app info (can reuse landing content)

Use React Router for navigation where appropriate.

--------------------------------------------------
1️⃣ LANDING / OVERVIEW SCREEN (`/`)
--------------------------------------------------
Purpose: This is what judges see first in a demo. It explains:
- What the app does now
- How it uses AI
- Future integrations
- Then shows Login/Signup.

Layout:

Top:
- App logo + name (e.g., “GaaySahayak AI” or “RuralVet AI”).
- Tagline: “AI-powered animal health assistant for small farmers.”

Middle: “What this app does NOW”
- Show 3–4 feature cards with icon + title + one-line description:
  1. 🐄 AI Health Check  
     “Take a photo and speak symptoms to get instant risk assessment.”
  2. 👨‍⚕️ Vet Connection  
     “High-risk cases connect to nearby vets or para-vets.”
  3. 📒 Health Records & Reminders  
     “Store animal health history and get vaccine/medicine reminders.”
  4. 🔊 Local Language & Voice  
     “Use the app in your language, no typing needed.”

Below that: “Coming Soon” (Future Integrations)
- Smaller “Coming Soon” section with cards:
  1. 🛒 Verified Animal Trading  
     “Buy/sell animals with health history verified by the app.”
  2. 🚜 Machine Sharing  
     “Rent tractors and farm machines from nearby farmers.”
  3. 💰 Credit & Insurance  
     “Use verified animal health data to access better loans and insurance.”

Bottom:
- Two big buttons:
  - “Login”
  - “Sign up”
- On click → routes to `/login` or `/signup`.

Make this screen visually stunning but still fast to render.

--------------------------------------------------
2️⃣ AUTH: LOGIN & SIGNUP (`/login`, `/signup`)
--------------------------------------------------
Authentication is via phone number + OTP (mock OTP is fine for demo).

Signup flow:
- Fields:
  - Phone number (with basic validation)
  - Name
  - Village / district dropdown or free text
  - Preferred language (e.g., Hindi/English selection)
- “Send OTP” button → simulate OTP (hardcode 123456).
- “Enter OTP” input → on success, redirect to `/app/home`.

Login flow:
- Phone number
- OTP (same 123456)
- After success: `/app/home`.

UI:
- Clean, minimal cards.
- Rural-friendly background (subtle, not cheesy).

Backend:
- Node/Express:
  - `/api/auth/send-otp` (mock)
  - `/api/auth/verify-otp` (mock)
- Store user data in memory or a simple JSON/mock DB for prototype.

--------------------------------------------------
3️⃣ MAIN HOME SCREEN (`/app/home`)
--------------------------------------------------
After login, the farmer sees:

Top:
- Greeting:
  - e.g., “Namaste, Ramesh ji 👋”
- Sub-text: “What would you like to do today?”

Center: Main actions as big buttons/cards:
1. “Check Animal Health” (primary CTA, large, with cow + stethoscope icon)
2. “My Animals” (list and add animals)
3. “Talk to a Vet”
4. “Learn” (educational content)

Bottom: Important info:
- “Upcoming reminders” card:
  - e.g., “Deworming due for Gai #1 tomorrow.”
- A small note: “Prototype: using base AI models. Future version trained on real field data.”

Navigation:
- Bottom navigation bar (especially for mobile) with icons:
  - Home
  - Animals
  - Vets
  - Learn
  - Profile/More

--------------------------------------------------
4️⃣ ANIMALS SCREEN (`/app/animals`)
--------------------------------------------------
Purpose: Let users add and manage animals.

Layout:
- Top: “Your Animals”
- List of animal cards:
  - Photo (small)
  - Name/type (Cow/Buffalo/Goat)
  - Age/breed (if provided)
  - Simple status pill:
    - Green: “OK”
    - Yellow: “Needs attention”
    - Red: “Under treatment”
- “Add Animal” button.

Add Animal popup/screen:
- Fields:
  - Photo (upload or capture)
  - Animal type (dropdown: cow, buffalo, goat)
  - Approx age
  - Breed (optional)
  - Milk per day (optional)
- Save → adds to list and returns to `/app/animals`.

Animal detail page:
- Timeline of events (AI checks, vet visits, reminders).
- Button: “Check Health Now” → goes to health check pre-filled with that animal.

Backend:
- Mock `/api/animals` endpoints for list/add/update.
- Data can be in memory for prototype.

--------------------------------------------------
5️⃣ HEALTH CHECK FLOW (`/app/health-check`)
--------------------------------------------------
This is the core of the app.

Flow:
1. User chooses an animal (dropdown or from cards).
2. Takes/Uploads a photo (and optionally a short video).
3. Speaks or types symptoms.
4. Presses “Analyze”.
5. Sees AI output: risk + possible issue + advice.
6. Option to “Talk to vet”.

UI details:

Step 1: Select Animal
- Show cards or dropdown of user’s animals.
- Option: “New animal” (if they haven’t added it yet).

Step 2: Photo Capture
- Show camera or file input with:
  - A **transparent overlay** silhouette as guidance:
    - e.g., outline of a side view of a cow.
  - Tip text:
    - “Tip 1: Stand 1–2 meters away.”
    - “Tip 2: Try to capture full body from the side.”
    - “Tip 3: Ensure there is enough light.”

- After image selection:
  - Basic client-side quality checks:
    - If image is too dark or blurry (can simulate check), show:
      - “The photo is not clear. Please retake for better analysis.”

Step 3: Symptom Input
- Big mic button:
  - On click: simulate recording, then show placeholder transcribed text.
  - Label: “Press and speak symptoms (e.g., ‘Milk is less, not eating, fever’).”
- Also provide a text box for manual typing.
- Optional checkboxes for common symptoms:
  - “Fever”
  - “Not eating”
  - “Limping”
  - “Milk reduced”
  - “Coughing”

Step 4: Analyze Button
- Large button: “Analyze Health”.
- On click:
  - Show loading state with text like:
    - “Analyzing your animal’s condition…”
  - Call backend `/api/health-check` with:
    - `animalId`
    - `imageUrl` (or file)
    - `symptomsText`

Step 5: Result Screen
- Big colored card:
  - Risk level:
    - Green: “Low risk”
    - Yellow: “Moderate risk”
    - Red: “High risk”
- Possible issue:
  - e.g., “Possible mastitis” or “Possible digestive problem”.
- Advice:
  - Short, non-medical language:
    - e.g., “Observe for 24 hours, ensure clean water and proper feed.”
    - Or “Call a vet within 6 hours. Do not delay.”
- Buttons:
  - Primary: “Talk to a Vet”
  - Secondary: “Save to Animal History”

Backend (for prototype):
- `/api/health-check` can use:
  - Simplified logic: keyword based triage on `symptomsText` +
    - random or simple risk mapping.
  - Return mocked data:
    - `{ risk: "HIGH", probableIssue: "Mastitis (suspected)", advice: "...", confidence: 0.7 }`

--------------------------------------------------
6️⃣ VET LIST & CONNECTION (`/app/vets`)
--------------------------------------------------
Purpose:
Show available vets/para-vets and allow user to call/contact them.

UI:
- List of vet cards:
  - Name
  - Qualification (Vet/Para-vet)
  - Distance (e.g., 3 km)
  - Phone call icon
  - Optional rating stars or “Trusted”.

- On clicking “Call”:
  - Use `tel:` link to open phone dialer in mobile.
  - For web demo, just show a modal:
    - “Calling Dr. Sharma…”

Backend:
- `/api/vets` returns a static list of 3–5 vets.
- Can be filtered by district or animal type (for realism).

Integration:
- From health result page, “Talk to a Vet” button navigates to `Vets` screen and pre-highlights recommended vet.

--------------------------------------------------
7️⃣ HEALTH HISTORY & REMINDERS
--------------------------------------------------
In animal detail or a separate “Reminders” section on home:

Show:
- Upcoming events:
  - Next vaccine date
  - Deworming
  - Follow-up check date

- Past events:
  - “AI health check – Mastitis suspected – 20 Feb”
  - “Vet consultation – 21 Feb”

This can be simple for prototype:
- Hardcode 1–2 reminders per animal.

Backend:
- `/api/reminders` mock endpoint.

--------------------------------------------------
8️⃣ LEARN / EDUCATIONAL CONTENT (`/app/learn`)
--------------------------------------------------
Purpose:
Show short, simple educational content.

UI:
- List of cards:
  - “How to detect early mastitis”
  - “Heat stress in summer”
  - “Basic hygiene for milk”
- Each card:
  - Title
  - Short description
  - “Play audio” button (can just simulate audio or use short sample audio).

Goal:
This shows judges you care about education + adoption, not just AI.

--------------------------------------------------
9️⃣ FUTURE TABS (PLACEHOLDERS)
--------------------------------------------------
Do NOT implement full marketplaces but show placeholders for future:

In navigation or a separate section:
- “Market (Coming Soon)”
  - Explain: “Will allow farmers to list animals with verified health history.”
- “Machines (Coming Soon)”
  - Explain: “Will allow renting tractors and machines between farmers.”

You can show these as disabled tabs/cards with “Coming soon” labels.

==================================================================
🧠 AI INTEGRATION (FOR PROTOTYPE)
==================================================================
For a hackathon prototype:
- You can use mock logic or very simple AI logic, but structure code so it’s easy to plug real models later.

Health check logic (simplified for now):
- If `symptomsText` contains:
  - “milk less” / “दूध कम” → risk: HIGH, issue: mastitis
  - “not eating” / “खाना नहीं” → risk: MEDIUM
  - “limping” → risk: MEDIUM, issue: lameness
  - Otherwise → risk: LOW

Return structured JSON to frontend.

Design the system as if:
- Image will be processed by a CV model in the future.
- Voice → STT (like Whisper) → text.
But for hackathon, you can simulate this.

==================================================================
🧩 CODE QUALITY & UX POLISH
==================================================================
- Use reusable components for:
  - Buttons
  - Cards
  - Modals
  - Forms
- Keep everything mobile-first responsive.
- Ensure all important actions are reachable with **1–2 taps**.
- Always show clear feedback:
  - Loading spinners with short messages.
  - Success states (“Health check saved”).
  - Error states (“Network error, please try again.”).

The app must feel:
- Thoughtful,
- Targeted to rural farmers,
- Yet professional enough that judges can imagine it becoming a real product.

Build it as if it’s going to be shown to a real rural stakeholder and a serious investor.
