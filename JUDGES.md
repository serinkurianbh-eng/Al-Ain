# Campsite Comeback — Working MVP proof for judges

**Live MVP:** https://serinkurianbh-eng.github.io/Al-Ain/
**Poster:** https://serinkurianbh-eng.github.io/Al-Ain/poster.html
**Demo video:** https://youtu.be/u2Zpk-KQcJY
**Team:** Team Al Ain — Serin Kurian (leader), Ann Maria Joseph, Aiswarya Sudheer

Book a campsite, prove you left it clean with photos, earn your AED 1,000 deposit back.

## Hardware: the system working on a real phone

No special hardware is needed — the camper's own phone is the hardware:

- **Rear camera** — live camera capture for the 5 guided check-in / checkout photos (North, East, South, West, fire pit), with preview and retake.
- **GPS** — checked once per check-in and once per checkout, attached to all 5 photos; denied location saves as "unverified" for ranger review instead of blocking.
- **Face detection** — faces in evidence photos are detected and blurred automatically on capture; if the detector is unavailable the photo is not saved until the camper retries, blurs manually, or confirms no faces (fail-closed for privacy).
- **Demo video** of the working flow: https://youtu.be/u2Zpk-KQcJY
- Tested live on a real Android phone and desktop through the full journey: search → select → book → booking-ref login → camera check-in → checkout → refund animation, plus the ranger queue. Real-phone testing found and fixed real bugs (photo-page jumping, Compare-during-checkout checking the camper out) — fixes are in the version history in README.md.

## How it works: data flow

```mermaid
flowchart TD
    A[Camper searches campsites<br/>EN / AR, filters, ratings] --> B[Select camp + dates + campers]
    B --> C[Book: AED 100 fee + AED 1,000<br/>refundable deposit shown upfront]
    C --> D[Booking reference generated<br/>e.g. LW-ABC123, saved in browser]
    D --> E[Arrival day: log in with<br/>booking ref + phone]
    E --> F[Check-in: 5 guided photos<br/>camera + GPS once + face blur]
    F --> G[Photos LOCKED view-only<br/>pre-existing litter can be flagged]
    G --> H[Departure day: same 5 photos<br/>GPS once + face blur]
    H --> I{AI compares arrival<br/>vs departure}
    I -->|Clean| J[Full refund AED 1,000]
    I -->|Minor litter| K[Partial refund AED 500]
    I -->|Unclear / disputed| L[Ranger queue]
    L --> M[Ranger compares photo pairs,<br/>sees customer details, uploads own<br/>site-inspection evidence]
    M --> N[Ranger decision with reason:<br/>1,000 / 500 / 0]
    J --> O[Refund within 7 business days<br/>to original payment method]
    K --> O
    N --> O
```

Data structure (all in the browser for this prototype):

- **Booking record** — keyed by booking reference in `localStorage`: camp, pitch, dates, campers, guest name/email/phone, deposit status, check-in/checkout photo sets, GPS status, lock state, refund state.
- **Photo evidence** — 5 angles per check-in and checkout, compressed before saving; lock state stored separately so a storage-full save cannot silently unlock photos after reload.
- **Ranger cases** — 8 labelled sample cases with AI confidence, GPS status, trust score, customer details, ranger-uploaded inspection evidence (max 6 photos/case), decision + required reason; decisions persist across reloads/tabs and cannot be made twice from a stale tab.
- **Scores** — Campsite Comeback Score (0–100, site condition) and Camper Trust Score (starts at 70).

## Technical notes

- **Single self-contained HTML file** (`index.html`) — no build step, no server, no database. Open the live link, or download `index.html` and open it in any modern phone/desktop browser.
- **How to run:** visit https://serinkurianbh-eng.github.io/Al-Ain/ on a phone. Search, select a camp (orange button), book, copy the booking reference, then use **Already booked? Log in with booking ref** — for the demo any reference and any phone number works, and labelled demo buttons open check-in/checkout on any day so judges can test the full flow immediately. **Ranger sign-in** opens the populated sample queue.
- English/Arabic with full RTL, mobile-first, always-on-screen Emergency button (999 / 997 / 998) plus Contact ranger (call / WhatsApp / SMS with prefilled booking details, send-my-location).
- Cross-tab sync via browser storage: two tabs with the same booking ref stay consistent; a placed refund or photo lock cannot be repeated from a stale tab.
- Rigid adversarial testing was done (two users/two tabs, cleared history after check-in, double refund attempt, GPS denied, camera denied, storage full) — known limits are stated honestly below instead of hidden.

## Novelty: what is new, and where to see it

1. **Deposit-back accountability loop** — the refundable AED 1,000 deposit is earned back with photo proof, not fines after the fact. See pricing on every camp card and the refund tiers.
2. **Same-angle before/after evidence** — 5 guided compass views at check-in and checkout make the comparison fair and hard to game. See the check-in/checkout photo flow.
3. **Locked evidence** — once check-in is confirmed, arrival photos are view-only and cannot be retaken, replaced or deleted, so evidence cannot be rewritten later. Try it after finishing check-in.
4. **Pre-existing litter protection** — litter already there at arrival is flagged in the arrival photos and is not the camper's fault; the ranger verifies. Explained on the poster.
5. **Ranger uploads their own evidence** — because the camper has left, the ranger does not ask them for more photos; the ranger uploads site-inspection photos into the case before deciding. See any ranger case detail.
6. **Privacy by default** — automatic face blur, fail-closed if detection is unavailable, GPS once per check-in/out instead of tracking. See photo capture.
7. **Trust that travels** — Camper Trust Score rewards repeat clean exits across sites, not just one deposit.

## What is real vs sample/simulated

**Real and working now:**
- Full booking flow with generated booking reference and booking-ref login (same browser)
- Live rear-camera photo capture, preview/retake, photo locking after confirmation
- GPS check once per check-in/checkout (with unverified fallback)
- Automatic face detection/blur with fail-closed fallback
- Date gating for check-in/checkout, with labelled demo overrides for judging
- Ranger queue workflow: filters, case detail, customer details, ranger evidence upload, decisions with reasons, persistence, double-decision protection
- English/Arabic RTL, emergency tap-to-call, contact-ranger messages
- Refund animation and tiers (1,000 / 500 / 0)

**Sample / simulated (labelled in the product):**
- Campsite availability, reviews, ratings, nearby-place data and the 8 ranger cases are sample prototype data; ranger customer phone/email/plate details are mock
- AI litter comparison and confidence scores are simulated for the prototype — unclear cases are designed to go to a human ranger before any deduction
- No real payment, booking, permit or refund is processed; restaurant and ranger phone numbers are mock
- Demo login accepts any booking reference and any phone number
- Bookings live in the same browser only (`localStorage`): clearing site data or switching phones loses the real booking. A production pilot needs a backend with operator-provisioned ranger logins, server-side checks, real payments and a trained litter-detection model — the flows above are built so that backend slots in behind them.
- No partnership with any authority is implied.
