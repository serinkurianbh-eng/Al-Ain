# Campsite Comeback — Liwa & UAE Camping

**Environment project:** book a campsite, prove you left it clean with photos, and earn your deposit back.

- **Live site:** https://serinkurianbh-eng.github.io/Al-Ain/
- **Poster (how it works, where it applies, who it is for):** https://serinkurianbh-eng.github.io/Al-Ain/poster.html
- **Current build:** v4.9 (18 Dec 2026) — check the footer stamp on the site to confirm you have the latest version.

## The problem

Popular desert and mountain campsites in the UAE are left with litter after weekends and festivals like Liwa. There is no accountability — nobody knows who left the mess, cleanup costs fall on authorities, and clean campers get no credit.

## Who it is for

- **Campers** booking designated sites in Liwa and across the UAE
- **Rangers** who inspect sites and review unclear photo evidence
- **Authorities** such as Al Dhafra Municipality / Environment Agency – Abu Dhabi who manage the land

This is an **environment project first** — the outcome is cleaner land. Community (campers, rangers and authorities working together) is how it works.

## How it works

1. **Search & discover** — type in the search box and a dropdown shows campsites with photo, ★ rating and review count. Filter by emirate, landscape (desert / mountain / beach) and activity (e.g. boating), sort by rating, condition or reviews. Nothing is preselected; selecting a camp reflects its name in the search box, but all listings stay visible and filters keep working — pick another camp any time to change.
2. **Camp details** — actual photographs, About, "Why campers love this" with review cards, and **Good to know**: activities, firepit, food trucks nearby, water source / toilets, mosquito level, shade, parking and mobile signal.
3. **The area** — nearby restaurants (with tap-to-call buttons) and attractions with ratings and distance, plus location pin buttons for Google Maps and Apple Maps.
4. **Book** — dates, campers and personal details (name, email, phone). Price is shown upfront on every card: **AED 1,100 total = AED 100 booking fee + AED 1,000 refundable deposit**. The bright orange **"Select this camp →"** button makes selection obvious; Confirm sits below the review tick and always reacts — if something is missing it shakes and says what.
5. **Check in** — 5 guided photos (North, East, South, West, fire pit) with the live rear camera. Faces are **detected and blurred automatically** — no manual marking in the normal path. If the automatic face check is unavailable, the photo is **not saved** until you retry the check, blur faces manually / blur the whole photo, or confirm no faces are visible (fail-closed for privacy). After the 5th photo you review all views first; photos lock only when you tap Finish check-in. **GPS is checked once** for the whole check-in and attached to all 5 photos. A **"Checked in successfully"** animation leads to a checked-in screen; checkout only starts when you tap it. Once check-in is confirmed the 5 arrival photos are **locked** — you can view them, but cannot retake, replace or delete them.
6. **Check out** — the same 5 photos again, GPS checked once. AI compares arrival and departure photos for new litter; unclear cases go to a ranger **before any deduction**.
7. **Ranger queue (sample test data)** — open **Ranger sign-in** to see a populated demo queue of 8 clearly-labelled sample cases (uncertain shadow, disputed major litter, clean-but-GPS-unverified, manual face blur, overdue checkout, damaged fire pit, repeat offender, Arabic-name minor litter). Filter by Pending / Decided / All / Overdue / Disputed, open a case to compare check-in vs checkout photos side by side with AI confidence, GPS status, trust score and AED 1,000 deposit at stake, then record a decision (full AED 1,000 / partial AED 500 / no refund / keep pending) with a required reason. Decisions update counts, persist in the same browser across reloads and tabs, a case already decided in another tab cannot be decided twice, and **Reset demo data** (tap twice) restores the sample cases. Deciding the linked uncertain-evidence case also resolves the camper's pending-review refund in the same browser.
8. **Refund** — "Checked out successfully" animation, then **"Refund request placed"**: you will receive your refund **within 7 business days to your original payment method**.

An always-on-screen red **Emergency** button gives tap-to-call Police **999**, Civil Defence **997** and Ambulance **998** on every screen.

The site is in **English and Arabic** (full RTL), resets cleanly after each use / when idle, and is a single self-contained HTML file.

## Deposit & refund tiers

| Result | Refund |
|---|---|
| Clean exit — no new litter | **AED 1,000** (full deposit) |
| Minor litter left behind | **AED 500** |
| Major litter left behind | **AED 0** — deposit applied to cleanup |

## Scores

- **Campsite Comeback Score (0–100):** how clean and well-kept each campsite is.
- **Camper Trust Score:** every camper starts at **70**; leaving sites clean builds trust, leaving mess lowers it.

## How real people tested it

Tested live on phone and desktop through the full journey — searching, selecting, booking, taking real camera photos, checkout and refund animation. Real feedback shaped it: no preselected campsite, search dropdown with ratings, orange select button, automatic face blur instead of manual marking, GPS once instead of per photo, no page jumping on photo tabs, and an always-visible emergency button.

## Version history

- **v3** — Liwa / Tal Moreeb focus, simplified site, details moved to poster, AED 1,000 deposit, Confirm spinner → tick
- **v3.2** — no campsite preselected
- **v3.3** — selection reflected in search box; session reset, 10-minute idle auto-reset, Reset button
- **v3.4** — Confirm reservation directly below the review tick
- **v3.5** — actual hero and campsite photographs
- **v3.6** — live rear camera as default for check-in photos
- **v3.7** — checkout refund animation (7 business days, original payment method)
- **v3.8** — price on cards (AED 1,100 total), landscape filter, more sorts, cancellation/trust box, sticky mobile booking bar
- **v3.9** — search dropdown with ratings, reviews, Good to know, nearby restaurants/attractions with map pins, personal details at booking
- **v4.0** — bright orange "Select this camp →" button
- **v4.1** — restaurant call buttons (mock number), always-on-screen Emergency button (999 / 997 / 998)
- **v4.2** — photo tabs no longer jump; all five views capture and save
- **v4.3** — automatic face detection and blur; manual marking optional
- **v4.4** — GPS checked once per check-in / checkout, attached to all 5 photos
- **v4.5** — checked-in screen (no jump straight to checkout), "Checked in / Checked out successfully" animations, no-jump photo page
- **v4.6** — phone scrolling fix on photo page (scroll position preserved, no jumping on tabs/capture/save)
- **v4.7** — check-in photos locked once check-in is confirmed: view-only gallery, no retake/replace/sample/extra/delete; checkout photos likewise locked after checkout is confirmed
- **v4.8** — rigid-QA High fixes: locked checkout gallery no longer crashes saving; face blur fails closed when the detector is unavailable (retry / manual blur / whole-photo blur / confirm no faces before saving); 5th photo no longer auto-confirms — review first, then Finish; selecting a camp no longer collapses the directory or breaks filters; photo lock is stored separately and photos are compressed smaller, so a storage-full save cannot silently unlock photos after reload

- **v4.9** — ranger account populated with 8 labelled sample test cases (uncertain/disputed/GPS-unverified/face-blur/overdue/damaged-firepit/repeat-offender/Arabic-name), queue filters and counts, case detail with check-in vs checkout photos, full/partial/no-refund decisions with required reason, persistence across reload/tabs with double-decision protection, two-tap reset demo data, and ranger decision resolving the camper pending-review refund

Previous versions are kept in the [`archive/`](archive/) folder, not deleted.

## Disclaimer

Hackathon concept prototype. Availability, reservations, reviews, nearby-place data, AI decisions and payments are simulated / sample data — restaurant phone number 0123456789 is a mock number. No real booking, permit or payment is made, and no partnership with any authority is implied.
