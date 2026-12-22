# classess — Android-installable web prototype

A responsive timetable-planning prototype that can be hosted over HTTPS and installed from Chrome on Android (Add to Home screen / Install app).

## Try it
Open `index.html` in a browser. For installability and offline caching, host the folder on an HTTPS web host, then open it in Chrome on Android and choose **Install app** or **Add to Home screen**.

## Included
- The 19 classes: Grades 4, 5 and 7 A–E; Grade 6 A–D.
- Teacher register and teacher-to-subject-to-class allocations.
- School day 08:00–14:00, Monday–Friday.
- 11 periods: first 8 are 30 minutes; last 3 are 25 minutes.
- Breaks: 10:00–10:20, 12:20–12:30, 12:30–12:45.
- Draft timetable generation per class and CAPS time report.
- Local browser storage and basic offline caching when hosted on HTTPS.

## Important limitations
- This is a prototype, not a signed native Android APK and not yet a complete school-wide scheduling engine.
- Data is stored only in the browser/device where it is entered; it does not sync across staff devices.
- Timetable generation is a basic per-class draft. It does not yet optimize all 19 classes together or guarantee that teachers are never double-booked. Check allocations and schedules before use.
- The CAPS values are phase-level planning references in the prototype. The school should validate the exact subject allocation breakdown against its applicable DBE/CAPS timetable before official adoption.
- The configured school day provides 1,575 teaching minutes per week, 75 minutes below the 1,650-minute reference used here; the app flags the shortfall and does not alter school hours.

## Production work still required
1. Verify subject-minute allocations with the school's CAPS timetable.
2. Add a whole-school constraint solver for all 19 classes, teacher availability and teacher clash prevention.
3. Add backup/export, printable reports, secure accounts and multi-device sync.
4. Package, test and sign a native Android APK if Play Store or direct APK distribution is required.
