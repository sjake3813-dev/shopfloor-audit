# ShopFloor Audit: video directions (Track B, 2–3 minutes)

What you need open:

- **The app:** https://shopfloor-audit.fly.dev. Press **Demo admin** on the sign-in page (no password).
- **The deck:** the ShopFloor Audit presentation, for slides 1, 2, 4 and 9.
- **The script:** `VOICEOVER.txt`. Each paragraph goes with one row of the table below.

## Before you record (10 minutes)

1. **Browser.**
   - Use one Chrome window, about 1440 × 900, at 100% zoom.
   - Close other tabs, and hide the bookmarks bar (Cmd+Shift+B).
2. **Sign in.** Sign in with **Demo admin**. Set **Reviewing as** (top right) to **Teresa Lindgren**.
3. **Theme.** Use light theme. The **◐ Theme** button is at the bottom of the left menu.
4. **Warm up the rehearsal.**
   - Open **Readiness**, click **9.3 Management review**, then **Rehearse this clause with the auditor**.
   - Type: *We held it on 25 June 2026 with Meg, Raj and Teresa*.
   - Press **Check my answer** and wait for the reply (about 20 seconds the first time).
   - After this, the same answer comes back instantly while you record.
5. **Fold the suppliers list.** If the list under **Suppliers** in the left menu is open, click the **▾** to fold it, so you can open it on camera.
6. **Go to the start.** Open **Today** and scroll to the top.
7. **Recorder.**
   - Record the browser window only (QuickTime: File → New Screen Recording → pick the window), with your mic on.
   - Or record the screen silently and read `VOICEOVER.txt` over it afterwards. That's easier to get right.
8. **Rehearse.** Read the script once out loud. It's about 410 words, roughly 2 minutes 45 seconds at a calm pace.

## Shot by shot

| # | Say (paragraph starts with…) | Do on screen | About |
|---|---|---|---|
| 1 | "Hi, I'm Jacob…" | Deck, **slide 1** (cover) | 0:08 |
| 2 | "Avonbrook Precision Works is…" | Deck, **slide 2** (Avonbrook's story). Optional: slide 3 (the data room) on "messy folder" | 0:20 |
| 3 | "ShopFloor Audit reads that folder…" | Deck, **slide 4** (how it works) | 0:15 |
| 4 | "This is today's view…" | App, **Today**: hover the **36 out of 100** gauge, then the **Days to Stage 1** gauge, then the **Money at risk · High** box (63% of yearly sales) | 0:25 |
| 5 | "The review queue puts the worst first…" | **Review queue**: the first card, **Critical · Equipment not calibrated**. Point at the **Why it's critical:** line, press **▸ Details**, then hover **Approve** (don't click it) | 0:20 |
| 6 | "Suppliers fold out right in the menu…" | Click the **▾** beside **Suppliers**, then click **Alumarel** in the list. Point at the first row: **Critical · Certificate expired**, its fix, and its proof chip | 0:18 |
| 7 | "Now the audit rehearsal…" | **Readiness** → click **9.3** → **Rehearse this clause with the auditor** → **Check my answer**. Show the major finding, then close the drawer. Under "Do next", click **Draft management review minutes template**, then **Download as Word** | 0:30 |
| 8 | "The coach does the honest math…" | **Coach**: the **days of work left / days to Stage 1 / days a week for Teresa** numbers, then Teresa's bar and the **Start here** list | 0:15 |
| 9 | "Audit-ready, faster…" | Deck, **last slide** (slide 9) | 0:08 |

Tips:

- **Mouse.** Move it slowly, and rest it on the thing you're talking about. Don't circle.
- **Pace.** Keep clicks brisk, so the video stays under 3 minutes.
- **Day counts.** These change every day, so the script says "about three months" and "about ninety days".
- **"112 days of work".** This barely moves. If the screen shows 111 or 113, say what the screen says.
- **Card order.** If someone approved cards on the live app, the first review-queue card may be different. Any **Critical** card works: read its reason, then its "Why it's critical" line.

## After recording

1. **Upload.** Upload to YouTube as **Unlisted**, titled *ShopFloor Audit – K-Dub Hacks 2026 (Track B)*.
2. **Submit.** Paste the YouTube link into the README and the submission form.
3. **Check the video.**
   - It's under 3 minutes.
   - The sound is clear.
   - No password or personal email is shown on screen.

## After judging

Run this to remove the demo button:

```bash
fly secrets set SFR_DEMO_BUTTONS=0 --app shopfloor-audit
```
