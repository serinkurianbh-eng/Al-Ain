# Campsite Comeback Score for Liwa
### One Portal for Booking, Proof, and Refund — From Punish After to Prove Before

> Liwa hosts thousands of family and festival camps every winter around Tal Moreeb and the Liwa Festival, yet booking, permission, and cleanliness are handled in separate places with no proof of what a site looked like before and after a visit.

**Campsite Comeback Score** unifies the whole journey in one portal: discover a site, book it, hold a refundable **50 AED** deposit, check in with 5 guided photos, camp, check out with the same 5 photos, and get an AI-verified refund plus a score.

📄 Full one-page abstract: [`abstract/Campsite_Comeback_Score_One_Page_Abstract.pdf`](abstract/Campsite_Comeback_Score_One_Page_Abstract.pdf)

---

## Core Loop

```
Discover > Book > Pay Deposit > 5 Photos In > Camp > 5 Photos Out > AI Compares > Refund + Score
```

## Current System vs Our System

| Aspect | Current System | Our System |
|---|---|---|
| Booking | 4 ways, disconnected: just go, festival app for spot rental only, WhatsApp / operator package, TAMM permit for permission only | One portal: Map + Book + Deposit in one flow |
| Proof | No before photo, no after photo | 5 guided photos before and after, GPS + timestamp locked, offline-first |
| Deposit & Refund | No cleanliness deposit in Liwa. Elsewhere: binary lose-all or flat $25-$50 fee | 50 AED held. Clean 100% back, Minor 50% back, Major 0% to cleanup fund |
| Verification | Reactive fines (AED 10,000-20,000) if caught | AI visual diff + ranger review for low confidence |
| Data & Reward | No site health data | Campsite Comeback Score (0-100) + Camper Trust Score (starts 70), badges, leaderboard |

## Features

- **Map + Discovery:** Pins for Tal Moreeb, festival grounds, user-created pins. Comeback Score badge: Green 80-100, Yellow 50-79, Red below 50. Filters: Cleanest near me, Has fire pit, Family friendly, 4x4 needed, Fire ban today.
- **Booking + Check-in:** Select dates, people, tents. 50 AED held, not charged. Photo guide overlay: Ghost outline for North, East, South, West + fire pit close-up. GPS, compass, timestamp locked. Cannot use gallery, must be live camera.
- **During Camp Toolkit:** Timer, Leave-No-Trace tips in Arabic + English, Report previous mess on arrival, Extra cleanup bonus.
- **Check-out:** Same 5-photo guide with arrival photo faintly behind camera. Self-declare: fire pit restored, trash packed, no tracks on plants. Works offline, syncs later.
- **AI Verifier:** Flags plastic bags, cans, bottles, charcoal, food waste, new tyre tracks, displaced stones, broken branches. Ignores shadows, wind-shifted sand, clouds.
- **Wallet + Deposit:** Held / Refunded / Partially kept / Donated. Receipt with before/after photos.
- **Scores:** Campsite Comeback Score + Camper Trust Score (+5 clean checkout, +2 report waste, -20 major mess). Badges: Dune Guardian, Fire Pit Fixer, 5 Clean Camps in a Row.
- **Ranger Dashboard:** Heatmap, verification queue, cleanup tasks, impact stats (kg waste prevented, sites restored).
- **Profile + Settings:** Visits history, Arabic / English toggle, faces auto-blurred, emergency ranger number, offline map.

## Impact

**Community:** Good behaviour becomes visible and rewarded. Families choose cleanest sites before booking. Locals adopt sites and earn as stewards / cleanup crew.

**Environment:** Prevents waste at source. Protects dune plants, wildlife, and dune stability from plastic, charcoal, and tyre damage.

**Government Administration:** Replaces blind patrols and disputed fines with verified, timestamped, location-based data for DMT, Al Dhafra Municipality, EAD and Tadweer. Booking data enables capacity control and cleaner planning.

## Repo Structure

```
/campsite-comeback-score
  README.md
  abstract/
    Campsite_Comeback_Score_One_Page_Abstract.pdf
  docs/
    wireframes.md
  app/  (demo - coming soon)
```

## For Judges / Demo

**Must have for 19-day demo:** Map + 3 demo sites, Check-in 5-photo flow, Check-out flow, Fake AI comparison with 3 test cases (clean, minor, major), Comeback Score, Wallet simulation.

**Nice to have:** Ranger dashboard, Leaderboard, Offline sync.

**Skip for now:** Real payment gateway, real AI training. Use rule-based demo + vision model API.

## Team / Contact

Built for Liwa, Al Dhafra, Abu Dhabi.
