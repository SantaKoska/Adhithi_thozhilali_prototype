# Adhithi Thozhilali: Architecture Video Script

**Length:** about 5 minutes (about 780 spoken words at a calm pace)
**Format:** 1920×1080, narration over animated slides and diagrams
**Tone:** calm, confident, made for government officials

---

## How to record the audio (so I can build the video)

1. **Record one audio file per scene**, named `scene01.mp3`, `scene02.mp3` … `scene13.mp3`. The `.m4a` and `.wav` formats also work.
   - Easiest option: read one scene, stop, save the file, then do the next scene.
   - If you prefer one long recording, leave about **2 seconds of silence** between scenes and I will split it.
2. Read the **NARRATION** lines only. The **ON SCREEN** lines tell me what to show; don't read them aloud.
3. The timings below are approximate. The video will follow your audio, so you don't have to match them exactly.
4. You can translate the narration into Malayalam or Hindi if you like. The visuals stay the same.

---

## Scene 1: Opening (≈ 0:00 – 0:20)

**ON SCREEN:** Dark title card. Kerala map outline fades in, then dots appear across all 14 districts. Title: **"Adhithi Thozhilali"**, subtitle *"Verified Work. Safe Hiring. Fair Wages."*

**NARRATION:**
> Kerala is home to an estimated thirty lakh guest workers from other states. They build our homes, work on our farms, and keep our cities running. But today, when we hire them, we know almost nothing about who they are.

---

## Scene 2: The problem (≈ 0:20 – 0:55)

**ON SCREEN:** Four problem cards appear one by one, each with an icon:
1. "Who is this person?": an ID card with a question mark
2. "Any criminal history?": a police shield with a question mark
3. "Where are they working?": map pins scattered without labels
4. "₹1,200 paid → ₹800 received": a coin flow, with ₹300–400 going to a middleman

**NARRATION:**
> A family that hires a worker to clean their house has no ID, no address, and no history. They have no way to know if the person has a criminal record.
> The police cannot see who is working where.
> And the workers are exploited too. A hirer pays twelve hundred rupees for a day's work, but an agent keeps three or four hundred and the worker gets around eight hundred.
> When something goes wrong, neither side has anyone to complain to.

---

## Scene 3: The solution (≈ 0:55 – 1:15)

**ON SCREEN:** Logo, then a simple four-step strip animates left to right:
**Register → Police Verify → Get Work Card → Get Hired Directly**

**NARRATION:**
> Adhithi Thozhilali is a single, government-backed portal. Every guest worker who wants to work in Kerala registers here. Kerala Police verifies them. Only verified workers get a digital Work Card, and only then can citizens and government agencies hire them, directly.

---

## Scene 4: The worker's journey (≈ 1:15 – 1:45)

**ON SCREEN:** Phone mock-up of the worker app: language picker (Hindi, Bengali, Odia, Assamese, Tamil, Malayalam), then OTP login, Aadhaar eKYC tick, skill selection (cleaning, construction, plumbing, farm work), then a status of "Under police review". Small inset: a person at an **Akshaya centre** helping a worker register.

**NARRATION:**
> A worker registers on their own phone, in their own language, with voice help for people who cannot read. Or they can register with help at any Akshaya centre, labour camp, or railway station help-desk.
> They log in with a mobile OTP, verify their identity with Aadhaar eKYC, and add their skills, languages, home-state address and Kerala address.

---

## Scene 5: Police verification (≈ 1:45 – 2:15)

**ON SCREEN:** Police console screenshot showing a verification queue for "Perumbavoor Police Station". Animated checks: ✓ Aadhaar matched → ✓ CCTNS crime records: clear → ✓ Home-state police: confirmed, then a **Work Card** with photo, QR code, masked Aadhaar and "Valid till Dec 2027". A phone scans the QR and shows a green "VERIFIED" result.

**NARRATION:**
> The application goes automatically to the police station that covers the worker's Kerala address.
> The officer checks the crime-records network, CCTNS, and the system sends a verification request to the police in the worker's home state.
> Once everything is clear, the worker gets a digital Work Card with a QR code. Anyone, a hirer or a police officer on patrol, can scan it and instantly see whether the worker is verified. Verification is renewed every year.

---

## Scene 6: Hiring a worker (≈ 2:15 – 2:50)

**ON SCREEN:** Hirer portal. A search bar types *"House cleaning · Today · Female preferred · within 5 km"*. A map of Kochi shows green pins for nearby verified workers. Click one profile: photo, name, **"Aadhaar verified ✓ XXXX-XXXX-4821"**, **"Police verified ✓"**, languages, 4.7★ rating, 63 jobs completed. Then a "Book" button and a "Worker accepted" notification.

**NARRATION:**
> Now, say I need someone to clean my house today. I open the portal, type my requirement, and choose whether I prefer a female or male worker.
> The map shows verified workers near my location. On each profile I can see that their Aadhaar is verified, that they are police-cleared, their languages, their ratings, and their full work history on the platform.
> I book. The worker gets the offer by SMS or app notification and accepts.

---

## Scene 7: Government agencies (≈ 2:50 – 3:05)

**ON SCREEN:** Agency portal showing a work order: *"Kakkanad Municipality · 40 workers × 10 days · Drain cleaning"*. A shortlist fills with verified workers, then the daily attendance grid, then "Wages paid via DBT".

**NARRATION:**
> Government departments, local bodies and public sector firms can do the same at scale. They post a short-term or daily-wage work order, pick a team of verified workers nearby, mark attendance, and pay wages through direct benefit transfer.

---

## Scene 8: No more middlemen (≈ 3:05 – 3:25)

**ON SCREEN:** Side-by-side comparison.
Left, "Today": Hirer ₹1,200 → Agent keeps ₹300–400 → Worker gets ₹800–900.
Right, "With Adhithi Thozhilali": Hirer ₹1,200 → **Worker gets ₹1,200** (directly to their UPI / bank). A small note: *"Minimum wage set by Labour Department"*.

**NARRATION:**
> Because hiring is direct, the payment is too. The wage goes straight from the hirer to the worker's own bank or UPI account. The Labour Department sets a minimum wage, and both sides see exactly what is paid. Nobody takes a cut in the middle.

---

## Scene 9: Grievance cell (≈ 3:25 – 3:45)

**ON SCREEN:** Two phones, one for the worker ("Wages not paid") and one for the hirer ("Worker misbehaved"). Both tickets flow into one **Grievance Cell** dashboard with SLA timers. Escalation arrow: Labour Officer → District Labour Officer → Police.

**NARRATION:**
> Both sides have a grievance cell. A worker can complain about unpaid wages or harassment. A hirer can report misconduct. Every complaint has a deadline, is tracked, and is escalated automatically, to the District Labour Officer and to the police if it is a criminal matter. Two-way ratings keep both sides accountable.

---

## Scene 10: System architecture (≈ 3:45 – 4:25)

**ON SCREEN:** The full **architecture diagram** (`docs/diagrams/architecture.png`). Each layer is highlighted as it is mentioned: Users, then Frontend, API Gateway, Backend Modules, Async Jobs, Data Layer, and finally the External Integrations panel.

**NARRATION:**
> Here is how we build it.
> The frontend is a single Next.js application with separate areas for workers, hirers, agencies, police and the Labour Department. The worker app is a lightweight progressive web app that works on low-cost phones and slow networks.
> All requests go through a secure API gateway built with Python and FastAPI, with OTP login and role-based access.
> Behind it are modules for identity, the worker registry, verification, location-based search, jobs, payments, attendance, grievances and notifications. Background tasks run on Celery and Redis.
> Data lives in PostgreSQL with PostGIS for location search. Aadhaar numbers are kept in a separate, encrypted Aadhaar Data Vault, and every profile view is recorded in an audit log.

---

## Scene 11: Data and the prototype (≈ 4:25 – 4:50)

**ON SCREEN:** Zoom into the **External Integrations** panel, where each item flips from "MOCK" to "REAL". Then the "Prototype data" card: *2,000 fake workers · 300 hirers · 20 agencies · 50 police stations*, with a heat-map of Kerala that is densest around Ernakulam and Perumbavoor.

**NARRATION:**
> Every outside system sits behind its own adapter: Aadhaar eKYC, the CCTNS crime records, home-state police, e-Shram, UPI payments and SMS.
> In this prototype, those adapters return realistic fake data. We have generated two thousand fake workers across all fourteen districts, with hirers, agencies and police stations. No real personal data is used.
> For the pilot, we simply swap each fake adapter for the real government API.

---

## Scene 12: Privacy and safety (≈ 4:50 – 5:05)

**ON SCREEN:** Three icons with captions: a lock ("Masked Aadhaar for hirers"), a shield ("Case details: police only"), a document ("DPDP Act 2023 compliant").

**NARRATION:**
> Privacy is built in. Hirers see only a masked Aadhaar number and a simple police-verified status. Full identity and case details are visible only to authorised police officers, and every access is logged, in line with the Aadhaar Act and the Digital Personal Data Protection Act.

---

## Scene 13: Roll-out and close (≈ 5:05 – 5:25)

**ON SCREEN:** Timeline: **Prototype → Ernakulam pilot → All 14 districts → Mandatory registration**. Then the closing title card: **"Adhithi Thozhilali: Verified Work. Safe Hiring. Fair Wages."**

**NARRATION:**
> We propose to start with a pilot in Ernakulam, expand to all fourteen districts, and then make registration mandatory for guest workers.
> Adhithi Thozhilali: safer homes for Kerala, fair wages for every worker, and a clear view for the police.
> Thank you.
