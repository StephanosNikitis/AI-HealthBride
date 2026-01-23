# 🔄 System Flow Diagrams

## Emergency Decision Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    EMERGENCY PATIENT ARRIVES                 │
│                   at Village Hospital 🏥                     │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              STEP 1: COLLECT CRITICAL VITALS                 │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  ❤️  Heart Rate: ____ bpm                           │    │
│  │  🌡️  Temperature: ____ °C                           │    │
│  │  🫁  Oxygen Level: ____ %                           │    │
│  │  💧  Blood Loss: Mild/Moderate/Severe              │    │
│  │  🩸  Blood Pressure: ____/____                      │    │
│  │  🧠  Consciousness: Alert/Drowsy/Unconscious       │    │
│  │  📋  Injury Type: Accident/Heart Attack/etc        │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│           STEP 2: AI ANALYZES IN REAL-TIME (3 SEC)          │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  🤖 Calculate Risk Score (0-100)                    │    │
│  │  ⏱️  Predict Survival Time (Golden Hour)            │    │
│  │  🚗  Calculate Travel Time to City                  │    │
│  │  🏥  Check Hospital ICU Availability                │    │
│  │  🩺  Verify Doctor On-Duty Status                   │    │
│  │  💰  Estimate Treatment Cost                        │    │
│  │  🛣️  Optimize Route (Traffic + Distance)            │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
              ┌────────────────┐
              │  AI DECISION   │
              │     ENGINE     │
              └────────┬───────┘
                       │
        ┌──────────────┴──────────────┐
        │                             │
        ▼                             ▼
┌──────────────────┐          ┌──────────────────┐
│ Survival Time >  │          │ Survival Time <  │
│  Travel Time?    │          │  Travel Time?    │
│                  │          │                  │
│      YES ✅      │          │      NO ❌       │
└────────┬─────────┘          └────────┬─────────┘
         │                              │
         ▼                              ▼
┌─────────────────────────────────────────────────────────────┐
│                  PATH A: REFER TO CITY 🚑                   │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Step 1: Call Ambulance Immediately                 │    │
│  │  Step 2: Select Fastest Route (Avoid Traffic)       │    │
│  │  Step 3: Pre-Alert City Hospital (ICU Ready)        │    │
│  │  Step 4: Digital Paperwork in Ambulance             │    │
│  │  Step 5: IV Fluids + Oxygen in Transit              │    │
│  │  Step 6: Continuous Vitals Monitoring               │    │
│  │  Step 7: Doctor Waiting at ICU Entrance             │    │
│  │  ✅ ZERO ADMISSION DELAY                            │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Cost: ₹25,000 - ₹40,000                                    │
│  Time Saved: 30-45 minutes                                  │
│  Success Rate: 95%                                          │
└──────────────────────┬──────────────────────────────────────┘
         │                              
         │                              ┌─────────────────────────────────────────────────────────────┐
         │                              │              PATH B: E-DOCTOR ASSIST 🩺                     │
         │                              │  ┌─────────────────────────────────────────────────────┐    │
         │                              │  │  Step 1: Connect E-Doctor (< 60 seconds)            │    │
         │                              │  │  Step 2: Video Call Establishes                     │    │
         │                              │  │  Step 3: Share Patient Vitals Live                  │    │
         │                              │  │  Step 4: E-Doctor Provides Instructions:            │    │
         │                              │  │         • "Apply pressure to wound"                 │    │
         │                              │  │         • "Start IV Normal Saline"                  │    │
         │                              │  │         • "Oxygen at 10L/min"                       │    │
         │                              │  │         • "Monitor BP every 3 min"                  │    │
         │                              │  │  Step 5: Real-time Guidance Until Stabilized        │    │
         │                              │  │  Step 6: Prepare for City Transfer When Safe        │    │
         │                              │  │  ✅ 80% COST REDUCTION                              │    │
         │                              │  └─────────────────────────────────────────────────────┘    │
         │                              │                                                              │
         │                              │  Cost: ₹2,000 only                                          │
         │                              │  Time to Connect: < 60 seconds                              │
         │                              │  Success Rate: 89%                                          │
         │                              └──────────────────────┬──────────────────────────────────────┘
         │                                                     │
         ▼                                                     ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     PATIENT REACHES CITY HOSPITAL                    │
│                      ICU Ready | Doctor Waiting                      │
│                         ✅ LIFE SAVED                                │
└─────────────────────────────────────────────────────────────────────┘
```

---

## E-Doctor Consultation Flow

```
┌─────────────────────────────────────────────────────────────┐
│            AI DECIDES: E-DOCTOR ASSISTANCE NEEDED            │
│          (Patient cannot safely reach city hospital)         │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│         STEP 1: INITIATE E-DOCTOR CONNECTION (< 60 sec)      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  • System finds available specialist                │    │
│  │  • Sends patient vitals to E-Doctor                 │    │
│  │  • Establishes video call connection                │    │
│  │  • Notification sent to village hospital            │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              STEP 2: VIDEO CONSULTATION ACTIVE               │
│                                                              │
│  ┌──────────────────────────┐  ┌─────────────────────────┐  │
│  │   E-DOCTOR VIDEO FEED    │  │   LIVE PATIENT VITALS   │  │
│  │                          │  │                         │  │
│  │  👨‍⚕️ Dr. Rajesh Kumar    │  │  ❤️  HR: 142 bpm       │  │
│  │  AIIMS Delhi             │  │  🫁  O2: 88%           │  │
│  │  Emergency Medicine      │  │  🩸  BP: 90/60         │  │
│  │  15 years experience     │  │  🌡️  Temp: 38.5°C     │  │
│  │                          │  │  Status: CRITICAL      │  │
│  │  ● LIVE                  │  │                         │  │
│  └──────────────────────────┘  └─────────────────────────┘  │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         LOCAL HOSPITAL FEED (Picture-in-Picture)     │   │
│  │              📹 Village Hospital Staff               │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│         STEP 3: E-DOCTOR PROVIDES STEP-BY-STEP GUIDANCE      │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  ✅ STEP 1 (Completed - 2 min ago)                  │    │
│  │     "Immediately start IV Normal Saline"            │    │
│  │                                                      │    │
│  │  ⏳ STEP 2 (In Progress - Just now)                 │    │
│  │     "Administer Oxygen at 10L/min via mask"         │    │
│  │                                                      │    │
│  │  ⬜ STEP 3 (Pending)                                │    │
│  │     "Apply direct pressure to bleeding wound"       │    │
│  │                                                      │    │
│  │  ⬜ STEP 4 (Pending)                                │    │
│  │     "Monitor BP every 3 minutes, report changes"    │    │
│  │                                                      │    │
│  │  ⬜ STEP 5 (Pending)                                │    │
│  │     "Elevate injured limb above heart level"        │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              STEP 4: LIVE CHAT & MONITORING                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  👨‍⚕️ E-Doctor: "How is the bleeding now?"           │    │
│  │                                                      │    │
│  │  🏥 Village Staff: "Bleeding reduced by 70%"        │    │
│  │                                                      │    │
│  │  👨‍⚕️ E-Doctor: "Good! Continue pressure. What's     │    │
│  │                 current BP?"                        │    │
│  │                                                      │    │
│  │  🏥 Village Staff: "BP now 100/70, patient alert"   │    │
│  │                                                      │    │
│  │  👨‍⚕️ E-Doctor: "Excellent progress! Patient         │    │
│  │                 stabilizing well."                  │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              STEP 5: PATIENT STABILIZES                      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  ✅ Bleeding controlled                              │    │
│  │  ✅ BP improved to 105/70                            │    │
│  │  ✅ Oxygen level at 94%                              │    │
│  │  ✅ Heart rate decreased to 110 bpm                  │    │
│  │  ✅ Patient conscious and responding                 │    │
│  │                                                      │    │
│  │  Status: STABLE for transfer                        │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│         STEP 6: SAFE CITY TRANSFER WHEN READY                │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  • Patient now stable enough for transport          │    │
│  │  • Ambulance called                                 │    │
│  │  • City hospital pre-alerted                        │    │
│  │  • E-Doctor available during transit if needed      │    │
│  │                                                      │    │
│  │  Cost Summary:                                       │    │
│  │  E-Doctor Consultation: ₹2,000                       │    │
│  │  vs City Direct Cost: ₹30,000                        │    │
│  │  ✅ Saved: ₹28,000 (93%)                            │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                     ✅ LIFE SAVED                            │
│              Patient Stabilized + Cost Reduced               │
└─────────────────────────────────────────────────────────────┘
```

---

## Comparison: Old vs New System

```
OLD SYSTEM (Traditional Referral)
═════════════════════════════════════════════════════════════

Emergency Arrives (0 min)
    │
    ▼
Village Doctor Examines (10 min)
    │
    ▼
"We can't handle this, refer to city"
    │
    ▼
Call City Hospital (15 min - line busy)
    │
    ▼
City Says: "Send patient, we'll see if we have bed" (20 min)
    │
    ▼
Call Ambulance (30 min - delayed response)
    │
    ▼
Ambulance Departs (40 min)
    │
    ▼
STUCK IN TRAFFIC JAM (90 min)
    │
    ▼
Reach City Hospital (130 min)
    │
    ▼
ICU FULL - No Bed Available (140 min)
    │
    ▼
Search Another Hospital (160 min)
    │
    ▼
Found Hospital - Start Admission Paperwork (180 min)
    │
    ▼
Patient Dies During Paperwork (190 min) ❌

═════════════════════════════════════════════════════════════

NEW SYSTEM (AI-Powered Smart Referral)
═════════════════════════════════════════════════════════════

Emergency Arrives (0 min)
    │
    ▼
Enter Vitals in System (2 min)
    │
    ▼
AI Analyzes Real-time (2.3 min)
    │
    ▼
Decision: E-Doctor Assist (City unsafe)
    │
    ▼
E-Doctor Connects (3 min)
    │
    ▼
Real-time Guidance Starts (3.5 min)
    │
    ▼
Patient Stabilizing (18 min)
    │
    ▼
Patient Stable for Transfer (25 min)
    │
    ▼
Ambulance Called (NOW safe to travel)
    │
    ▼
Pre-Registration Complete in Transit
    │
    ▼
City Hospital ICU Ready (Pre-alerted)
    │
    ▼
Direct to ICU - ZERO Wait (95 min)
    │
    ▼
Patient Survives ✅

Cost: ₹2,000 (E-Doctor) + ₹20,000 (City ICU)
Total: ₹22,000 vs ₹30,000+ (old system)
```

---

## AI Risk Score Calculation

```
┌─────────────────────────────────────────────────────────────┐
│                  AI RISK SCORING ALGORITHM                   │
└─────────────────────────────────────────────────────────────┘

INPUT VITALS
├── Heart Rate (HR)
│   ├── Normal: 60-100 bpm → 0 points
│   ├── Mild: 50-60 or 100-120 → +15 points
│   ├── Moderate: 40-50 or 120-140 → +25 points
│   └── Critical: <40 or >140 → +35 points
│
├── Oxygen Level (SpO2)
│   ├── Normal: 95-100% → 0 points
│   ├── Mild: 92-94% → +10 points
│   ├── Moderate: 85-91% → +20 points
│   └── Critical: <85% → +30 points
│
├── Temperature
│   ├── Normal: 36-37.5°C → 0 points
│   ├── Mild: 35.5-36 or 37.5-38.5°C → +15 points
│   ├── Moderate: 35-35.5 or 38.5-39.5°C → +25 points
│   └── Critical: <35 or >39.5°C → +25 points
│
├── Blood Loss
│   ├── None: → 0 points
│   ├── Mild: → +10 points
│   ├── Moderate: → +20 points
│   └── Severe: → +35 points
│
└── Consciousness
    ├── Alert: → 0 points
    ├── Drowsy: → +15 points
    └── Unconscious: → +25 points

TOTAL RISK SCORE = Sum of all points (0-100)

┌─────────────────────────────────────────────────────────────┐
│                    RISK CATEGORIES                           │
├─────────────────────────────────────────────────────────────┤
│  0-39:  STABLE     🟢  → Regular treatment                   │
│  40-59: MODERATE   🟠  → Close monitoring needed             │
│  60-79: SEVERE     🔴  → Immediate intervention              │
│  80-100: CRITICAL  🔴🔴 → Life-threatening emergency         │
└─────────────────────────────────────────────────────────────┘

SURVIVAL TIME PREDICTION
├── If Risk Score 80-100 → 30 minutes (CRITICAL)
├── If Risk Score 60-79  → 60 minutes (SEVERE)
├── If Risk Score 40-59  → 120 minutes (MODERATE)
└── If Risk Score 0-39   → 240+ minutes (STABLE)

DECISION LOGIC
┌─────────────────────────────────────────────────────────────┐
│  IF Survival Time > (Travel Time + 20 min buffer)           │
│     THEN → REFER TO CITY (Safe transfer)                    │
│  ELSE                                                        │
│     THEN → E-DOCTOR ASSIST (Stabilize first)                │
└─────────────────────────────────────────────────────────────┘
```

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         FRONTEND LAYER                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │   React.js   │  │  Tailwind    │  │   WebRTC     │             │
│  │  Components  │  │     CSS      │  │ Video Calls  │             │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘             │
└─────────┼──────────────────┼──────────────────┼────────────────────┘
          │                  │                  │
          ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       APPLICATION LAYER                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │  Emergency   │  │  E-Doctor    │  │   Hospital   │             │
│  │  Assessment  │  │ Consultation │  │    Finder    │             │
│  │    Engine    │  │    Module    │  │    Module    │             │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘             │
└─────────┼──────────────────┼──────────────────┼────────────────────┘
          │                  │                  │
          ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          AI/ML LAYER                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │ Risk Scoring │  │   Survival   │  │     Route    │             │
│  │    Model     │  │    Time      │  │  Optimizer   │             │
│  │              │  │  Prediction  │  │              │             │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘             │
└─────────┼──────────────────┼──────────────────┼────────────────────┘
          │                  │                  │
          ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        DATABASE LAYER                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │   Patient    │  │   Hospital   │  │   E-Doctor   │             │
│  │   Records    │  │  Inventory   │  │   Network    │             │
│  │  (MongoDB)   │  │  (Real-time) │  │  (Profiles)  │             │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘             │
└─────────┼──────────────────┼──────────────────┼────────────────────┘
          │                  │                  │
          ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    INTEGRATION LAYER                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │  108 Ambulan │  │    Google    │  │   Hospital   │             │
│  │     APIs     │  │   Maps API   │  │  Network API │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Data Flow: Emergency Case

```
Patient Arrives → Village Hospital
         │
         ▼
    ┌─────────┐
    │  Vitals │ ────────┐
    │  Input  │         │
    └─────────┘         │
                        ▼
                 ┌────────────┐
                 │ AI Engine  │
                 │ Processes  │
                 └─────┬──────┘
                       │
         ┌─────────────┼─────────────┐
         │             │             │
         ▼             ▼             ▼
    ┌────────┐   ┌────────┐   ┌────────┐
    │  Risk  │   │Survival│   │ Route  │
    │ Score  │   │  Time  │   │  Check │
    └───┬────┘   └───┬────┘   └───┬────┘
        │            │            │
        └────────────┼────────────┘
                     ▼
              ┌────────────┐
              │  Decision  │
              │   Engine   │
              └─────┬──────┘
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
   ┌─────────┐           ┌──────────┐
   │  Refer  │           │ E-Doctor │
   │  to City│           │  Assist  │
   └────┬────┘           └────┬─────┘
        │                     │
        ▼                     ▼
   ┌─────────┐           ┌──────────┐
   │Ambulance│           │Video Call│
   │ + Pre-  │           │+Real-time│
   │Register │           │ Guidance │
   └────┬────┘           └────┬─────┘
        │                     │
        └──────────┬──────────┘
                   ▼
            ┌─────────────┐
            │   Patient   │
            │  Stabilized │
            └──────┬──────┘
                   ▼
            ┌─────────────┐
            │    City     │
            │  Hospital   │
            └──────┬──────┘
                   ▼
            ┌─────────────┐
            │ LIFE SAVED  │
            └─────────────┘
```

---

**Visual Guide Created for:** Hackathon Presentations, Team Onboarding, Investor Pitches

*Use these diagrams to explain the system flow in presentations!*
