# 📊 ha-what-happened-card - See What Happened and Why

[![Download ha-what-happened-card](https://img.shields.io/badge/⬇️%20Download%20Now-ha--what--happened--card-8A2BE2?style=for-the-badge&labelColor=2E8B57)](https://github.com/carotteramene-droid/ha-what-happened-card)

Visit this link to download the application: https://github.com/carotteramene-droid/ha-what-happened-card

---

## 👋 What Is This Card?

ha-what-happened-card is a timeline card built for Home Assistant. A "card" in Home Assistant is a small panel you place on your dashboard — the screen you look at every day to see your home. This particular card shows a running timeline of what happened in your home, when it happened, and why it happened.

If you have ever opened your dashboard in the morning and thought, "Why is the living room light on? Who changed the thermostat? Why did the alarm go off at 3 a.m.?" — this card is the answer. Instead of guessing, you get a clean, scrollable story of your home's activity.

It is built for everyone, not just technical people. You install it once, place it on your dashboard, and from then on it explains your home's history in plain, readable moments.

---

## ✨ Why You Will Love It

The card is designed around one simple idea: your smart home should be able to explain itself.

- **📜 See everything in one place.** Doors, lights, sensors, switches, automations — all listed on a single timeline instead of scattered across different screens.
- **🕐 Know the exact moment.** Every entry is stamped with a time, so you can follow the order of events like a story.
- **🤔 Understand the "why".** The card highlights the reason behind a change — a schedule, a person, a sensor, or an automation — so you are never left wondering.
- **👀 Readable at a glance.** Colours, icons, and short summaries make the timeline easy to scan, even on a phone.
- **🏠 Fits your existing dashboard.** It behaves like any other Home Assistant card, so you place it wherever you like.
- **🔧 Built for HACS.** The card is packaged for the Home Assistant Community Store (HACS), which is the standard, friendly way to add extras to Home Assistant.

---

## 📥 Download & Setup

Getting started takes only a few minutes. Follow these steps in order and do not skip any.

**Step 1 — Open the download link.**

Visit this link to download the application:

👉 https://github.com/carotteramene-droid/ha-what-happened-card

[![Get ha-what-happened-card](https://img.shields.io/badge/⬇️%20Visit%20Download%20Page-FF4500?style=for-the-badge&labelColor=1E90FF)](https://github.com/carotteramene-droid/ha-what-happened-card)

**Step 2 — Save what you need from that page.**

The link above is the main page for the card. From there you can reach the download area and grab the files. Keep the page open in a browser tab while you finish the steps below — it is handy to have it nearby if you need to check something.

**Step 3 — Open HACS inside Home Assistant.**

In Home Assistant, look at the left-hand sidebar and click **HACS**. This is the Community Store where add-ons and cards live.

**Step 4 — Add the card to HACS.**

Inside HACS, open the menu (the three dots in the top corner) and choose the option to add a custom repository. Paste the link from Step 1 into the repository field and confirm. Give it a moment to appear in your HACS list.

**Step 5 — Download the card.**

Find **ha-what-happened-card** in the HACS list and choose to download it. Wait until the download finishes — HACS will show a progress indicator.

**Step 6 — Refresh your browser.**

After downloading, refresh your Home Assistant page. In some cases you also need to reload the browser cache (hold Ctrl and press F5). This makes Home Assistant aware of the new card.

That is the whole download and setup process. Nothing else is required.

---

## 🧩 Adding the Card to Your Dashboard

Now that the card is downloaded, you need to place it on a dashboard so you can actually see it.

1. Open the dashboard where you want the timeline to appear.
2. Click the pencil icon in the top-right corner to enter editing mode.
3. Choose **Add Card**.
4. Search the card list for **What Happened** (or ha-what-happened-card) and select it.
5. A preview appears. If it looks right, click **Save**.
6. Exit editing mode. Your timeline is now live.

If you prefer a visual editor, open the card's three-dot menu and choose the edit option — every setting has a friendly description next to it, so you do not need to write any code.

---

## 🕰️ How the Timeline Works

The timeline reads your home's history and turns it into a readable list. Each row in the list is one moment, and each moment includes:

- **An icon** that matches the type of thing that changed — a light bulb, a door, a thermometer, a person, and so on.
- **A short description** of what happened, written in everyday language.
- **A time** showing exactly when it happened.
- **A reason** when one is available, so you can trace the change back to its cause.

Entries are grouped by day, with the newest events shown first by default. Long stretches of quiet are collapsed, so you are not scrolling past hundreds of "no change" moments. When something interesting happens, it stands out clearly.

The result feels less like a database and more like a diary your house wrote for you.

---

## 🎛️ Card Options You Can Change

Every card setting is optional. The defaults work well, and you can change them any time later from the visual editor.

- **Title** — the heading shown at the top of the card.
- **Number of entries** — how many moments to show before the list ends or asks to load more.
- **Time range** — show only the last hour, the last day, or a longer window.
- **Entities to include** — pick the specific lights, doors, sensors, or people you care about.
- **Entities to ignore** — hide noisy devices that change constantly and add clutter.
- **Reason labels** — turn the explanation text on or off.
- **Icons** — choose whether each entry shows an icon or a simple dot.
- **Compact mode** — squeeze more entries onto the screen for small displays.
- **Colours** — match the card to your dashboard's light or dark theme.

If you are unsure, leave the defaults alone for a week and adjust afterwards based on what you find useful.

---

## 🧠 Tips for Best Results

- **Start small.** Add the card with only a few important devices first. It is easier to read and easier to trust.
- **Ignore the noisy ones.** Some sensors update every few seconds. Excluding them makes the timeline far more useful.
- **Give it a real name.** Rename your devices in Home Assistant to friendly names like "Front Door" instead of technical ones. The timeline will read much better.
- **Check it after a strange event.** When something unexpected happens, open the card and look at the minutes before it. The cause is usually right there.
- **Keep the card near the top.** A timeline is most helpful when it is one glance away.

---

## 🛠️ Troubleshooting

**The card does not appear in the list.**
Refresh the page completely (Ctrl + F5). If it still does not appear, check that the download in HACS completed and that you restarted Home Assistant afterwards.

**The card appears but is empty.**
An empty timeline usually means the chosen devices have not changed recently. Widen the time range or add more entities.

**The timeline is full of noise.**
Add the chatty devices to the ignore list. This is the single most effective fix.

**Times look wrong.**
Check that your Home Assistant time zone is set correctly in your general settings. The card follows whatever Home Assistant uses.

**The card looks cramped on my phone.**
Turn on compact mode and reduce the number of entries shown.

---

## 🙋 Frequently Asked Questions

**Do I need to know how to program?**
No. Downloading, placing the card, and changing its settings are all done with clicks.

**Will this slow down my home?**
No. The card only reads the history that Home Assistant already keeps.

**Can I use more than one copy?**
Yes. Many people place one timeline in the living room dashboard and a smaller one on a mobile dashboard.

**Can I undo a change?**
The card shows history; it does not change your devices. Use it to understand what happened, then act in Home Assistant as usual.

**Is it free?**
Yes. It is an open project hosted on the page linked above.

---

Keywords: hacs, hacs-dashboard, hacs-default, hacs-integration, home, home-assistant, home-automation, timeline, timeline-component, timelines