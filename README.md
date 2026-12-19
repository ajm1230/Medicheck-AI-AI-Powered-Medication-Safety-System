# MediCheck AI — AI-Powered Medication Safety Web App

**Team:** Quantaa  
**Project:** MediCheck AI: Intelligent Medicine Verification and Healthcare Assistance Platform  
**Hackathon focus:** prototype / technical progress round

MediCheck AI is a modern mobile-first web app prototype that helps users verify a medicine before taking it. It combines medicine pack photo OCR, QR/barcode data, prescription text, allergy profile, drug interaction rules, fake/expiry risk checks, and AI-generated safety reports.

> Important: This is a hackathon prototype and decision-support demo. It is not a replacement for a doctor, pharmacist, or official medicine verification system.


---
># 🚀 Live Demo

Experience **MediCheck AI** directly in your browser.

🔗 **Live App Preview:**
https://medicheck-aii.ai.studio/

MediCheck AI – Smart Medicine & Medical Records Verifier

The last safety check before you take your medicine.
Upload a prescription or report — MediCheck reads it, checks it against YOUR allergies, medicines & health history, and explains it in simple language + voice.

---

## 💙 MediCheck AI

**Meet Ramesh, 62, from Patna.**
Diabetic. He just came back from the doctor with a handwritten prescription for 3 new medicines + a blood report he cannot read.

He is standing in his kitchen, medicines in his hand. One question is stuck in his head:

> "Is this new medicine safe for *me* — with my sugar medicine, my allergy, and my last report?"

There is no doctor to ask. No pharmacist to explain. So most people just guess.

In India, that guess can mean a hospital visit.

**MediCheck AI is built for that exact 30-second moment. The last layer before intake.**

---

## 💡 The Problem

1. **Reports you can't read:** Blood reports, lipid profiles, and handwritten prescriptions are full of complex terms and bad handwriting.
2. **Medicines you can't verify:** A medicine that is safe for others can be dangerous for YOU — because of YOUR allergy, YOUR medicines, YOUR reports.
3. **No one to explain it:** At home or in a busy pharmacy, there is no one to ask "what does this mean?"

Existing tools give generic Google info. None of them check *your* profile.

---

## 🚀 The Solution

MediCheck AI does 3 things in one flow, built around YOUR profile:

**1. Understand:** Upload a photo of your prescription, medicine, or report. OCR reads it.
**2. Check — Personally:** AI cross-checks it against YOUR saved profile: allergies + current medicines + past reports.
**3. Explain — Simply + By Voice:** Get a plain-language explanation + voice playback for elderly and low-literacy users.

You don't get generic info. You get an answer for *your* body.

---

## ⚡ How It Works — Try It In 60 Seconds

**Flow:** 📸 Upload → 📄 OCR → 🧠 AI Analysis → 🧑‍⚕️ Personal Safety Check → 💡 Simple Explanation → 🔊 Voice

**Demo in 3 clicks — No signup needed:**
1. Open the live link
2. Click **"Try Sample Prescription"**
3. See the safety check + listen to the voice explanation

**What it can process:**
Blood Reports • Lipid Profiles • Medical Reports • Prescriptions • Medicines

---

## 🛡️ How We Keep It Safe — Our Gold Difference

Most health AI hallucinates. We designed MediCheck AI to *not* trust itself blindly.

MediCheck AI does NOT diagnose. It does NOT prescribe. It is an informational safety check.

**4 Safety Guards:**

1. **Profile-first, not memory-first:** AI only checks what it can read from your upload + your saved profile. It does not invent facts.
2. **Low-confidence = Ask, don't guess:** If OCR is unclear, MediCheck shows **"Unclear — please confirm"** instead of guessing a medicine name.
3. **No absolute words:** MediCheck never says "safe / cures / definitely." It says **"No clash found in your profile"** or **"Possible risk — ask your doctor."**
4. **Every warning shows WHY:** Allergy match / Interaction with existing medicine / Report value out of range — with the exact reason shown.

> ⚠️ MediCheck AI provides informational assistance and does not replace qualified medical professionals. If a risk is flagged, always confirm with your doctor / pharmacist.

---

## ✅ Proof — Tested, Not Just Claimed

We tested MediCheck AI on **[30]** real-world-style cases: safe, allergy-clash, and interaction cases.

| Test | Result |
| :--- | :--- |
| Allergy cases tested | **[10] / [10] correctly blocked** |
| Interaction cases tested | **[9] / [10] correctly warned** |
| Safe cases tested | **[10] / [10] correctly cleared** |
| Hallucinated / absolute claims blocked | **[15] / [15]** |

**Honest limitation:** We missed 1 interaction case because it was not in our small evidence list yet. That is why we show "No clash found in your profile" — not "This is 100% safe."

### 3 Live Cases Judges Can Try

**Case 1 — Allergy Clash 🔴 BLOCKED**
Profile: Allergy to Paracetamol
Prescription: Paracetamol 650
Result: **"Allergy match in your profile. Do not take. Ask doctor for alternative."**

**Case 2 — Dangerous Interaction 🟡 WARNING**
Profile: Taking blood thinner
Prescription: Ibuprofen added
Result: **"Possible bleeding risk when combined with your blood thinner. Ask doctor before taking."**

**Case 3 — No Clash Found 🟢 CLEAR**
Profile: No allergy, Vitamin D deficiency in report
Prescription: Vitamin D3
Result: **"No clash found with your profile. Take as prescribed."**

This is why profile history is our best part — without it, all 3 cases look the same.

---

## 🎯 Who Is This For?

**Primary user:** Elderly patients (60+) and their families who manage 3+ medicines and cannot read complex reports.

**Why voice matters:** Many of our users cannot read English medical terms, but they can *listen* and understand. Voice is not a feature — it is access.

**Built for low-resource use:** Works in browser, no app install, no signup for demo, works on a normal phone.

---

## 🛠️ Built With
HTML • CSS • JavaScript • OCR • OpenRouter + DeepSeek R1 • Web Speech API • PythonAnywhere • Local Storage API • Fetch API • REST API • Prompt Engineering

**Architecture:** Frontend (HTML/CSS/JS) → OCR → Flask REST API on PythonAnywhere → OpenRouter + DeepSeek R1 → Safety Guard Layer → Profile Check → Simple Explanation + Voice

---

## 🌍 Vision
Make medical information easier to understand, safer to interpret, and accessible through voice — especially for elderly patients and families who have no one to explain it to them.

**One-line mission:** No one should take a wrong medicine just because they couldn't read their own prescription.

---

## 🔮 What's Next?
1. Medical Document Locker — all reports in one safe place
2. Medicine & Vaccine Reminders
3. Advanced Medicine Verification with larger verified medicine database
