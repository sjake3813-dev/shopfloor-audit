# ShopFloor Audit: video directions (Track B)

The video is you clicking through the app over the voiceover. There are no slides. `VOICEOVER.txt` is the spoken words only, ready to paste into ElevenLabs. It's timed to the screen recording of 29 November 2026 (4 minutes 17 seconds), with one paragraph per page. The table below is the click order that recording follows.

**App:** https://shopfloor-audit.fly.dev. Press **Demo admin** on the sign-in page (no password).

## Before you record (5 minutes)

1. **Browser.**
   - Use Chrome at about 1440 × 900, at 100% zoom.
   - Close other tabs, and hide the bookmarks bar (Cmd+Shift+B).
2. **Sign in.**
   - Sign in with **Demo admin**.
   - Set **Reviewing as** (top right) to **Teresa Lindgren**.
   - Use the light theme. The **◐ Theme** button is at the bottom of the menu.
3. **Fold the supplier list.** If the list under **Suppliers** is open, click the **▾** so you can open it on camera.
4. **Go to the start.** Open **Today** and scroll to the very top.
5. **Recorder.**
   - Record the browser window with QuickTime: File → New Screen Recording → pick the window.
   - Talking while clicking is fine. If it's easier, record the clicks silently first and read the script over them afterwards.

## Click order

| # | Page | What to do | Say (starts with…) |
|---|---|---|---|
| 1 | **Today** | Point at the **Money at risk · High** box | "Hi, I'm Jacob…" |
| 2 | Today | Point at the **search bar** at the top | "The search bar finds…" |
| 3 | Today | Point at the headline and **Stage 1 audit proposed for March 2027** | "Avonbrook isn't audit-ready yet…" |
| 4 | Today | Back to the money box: **63% of yearly sales** | "And here's why the money matters…" |
| 5 | Today | The **Audit readiness** gauge (36 out of 100) | "Audit readiness is thirty-six…" |
| 6 | Today | Scroll slowly through **Days to Stage 1**, the three number tiles, **Priority 1**, **Time and money**, the tiles, then **Red tags** | "The Stage one audit is about ninety days away…" |
| 7 | **Review queue** | Rest on the first **Critical** card's reason and its "Why it's critical" line. Hover **Approve** (don't click it) | "The review queue is for the owner…" |
| 8 | **Inbox and scanner** | Point at the QR code | "This is the scanner…" |
| 9 | **Suppliers ▾** | Click the arrow beside Suppliers to open the list | "Suppliers drop down…" |
| 10 | **Alumarel** | Click the top supplier. Show the summary, then scroll its problems | "Each supplier gets a summary…" |
| 11 | **Readiness** | Click **▾** to close the list, click **Readiness**, then scroll slowly to the bottom (blockers, clause list, live evidence) | "Readiness goes clause by clause…" |
| 12 | **Coach** | The numbers at the top, then the bars per person | "The coach splits the work…" |
| 13 | **Beyond ISO 9001** | Quick look, 3–4 seconds | "Beyond ISO nine thousand one…" |
| 14 | **Contradictions** | Rest on the first few cards | "Contradictions are where…" |
| 15 | **Welding and forming** | Drag to turn the 3D floor, then click a red station | "Welding and forming maps…" |
| 16 | **Crosswalks** | Rest on the Alumarel mill certificate row | "Crosswalks show one record…" |
| 17 | **Evidence room** | Scroll the list a little | "The evidence room holds…" |
| 18 | **Data control** | Point at **Withheld from AI: 1** and **AI calls**, then hold | "And data control shows…" |

## Length

The full script is about 600 words, roughly 4 minutes at a calm pace. If the submission must be under 3 minutes, drop these lines (about 150 words) and keep everything else:

- **Step 6:** "Time and money shows what certification costs…" and "Every tile opens its page."
- **Step 7:** "The proof is one click away…"
- **Step 10:** "Each one says why it matters, how to fix it, and links to the proof."
- **Step 11:** "Then all twenty-eight requirements, each partly proven, missing, or in doubt."
- **Step 12:** "Everyone gets their own next tasks, quickest wins first."
- **Step 15:** "Click a station to see what's wrong, with the proof."
- **Step 18:** "Every AI call is logged, file by file, and every decision is saved with a name."

Tips:

- **Mouse.** Move it slowly, and rest it on whatever you're talking about.
- **Day counts.** These change daily, so the script says "about ninety days".
- **Numbers.** If a number on screen differs from the script, say what the screen says.
- **Card order.** If someone has approved cards on the live app, the first review-queue card may be different. Any **Critical** card works.

## After recording

1. **Upload.** Upload to YouTube as **Unlisted**, titled *ShopFloor Audit – K-Dub Hacks 2026 (Track B)*.
2. **Submit.** Paste the link into the README and the submission form.
3. **Check the video.** No password or personal email should be visible.

## After judging

Run this to remove the demo button:

```bash
fly secrets set SFR_DEMO_BUTTONS=0 --app shopfloor-audit
```
