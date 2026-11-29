# Daily lock screen + morning notification

Every day at 6:00 AM, your iPhone will set today’s lock screen and pop a notification with the matching line. There are 14 wallpapers. The shortcut picks one by the day of the year (day 1 → 01.png, day 14 → 14.png, day 15 → 01.png, and so on).

The files live here (public, no login):

`https://raw.githubusercontent.com/joshualsmith0817-rgb/wolverine-lockscreens/main/`

Examples: `01.png`, `14.png`, and `lines.txt` (the 14 lines in the same order).

You do not need a Photos album. You do need a normal photo lock screen already set (not a Color, Emoji, or Astronomy wallpaper), so Shortcuts has something to replace.

---

## 1. Build the shortcut

Open the **Shortcuts** app. Tap **+** to make a new shortcut. Rename it **Morning Lock Screen**. Then add these actions, in this order.

**1. Date**
Add **Date**. Leave it on Current Date.

**2. Format Date**
Add **Format Date**. The date should be the Date action above. Tap **Date** (the format style) and choose **Custom**. In the format box, type a single capital **D**. That is the day of the year, 1–366.

**3. Get today’s number (1–14)**
Add a **Calculate** action. Tap the first number and pick the formatted date (the day of the year). Change the operator to **−** and the second number to **1**.

Add a second **Calculate**. Use the result of the first one. Change the operator to **Modulus** (sometimes labeled **Remainder**). Set the second number to **14**. If you don’t see Modulus, add a **Calculate Expression** action instead and type: `(DayOfYear - 1) % 14 + 1`, then skip the next Calculate.

Add a third **Calculate**: take the modulus result and **+ 1**. This number is 1 on January 1, 14 on January 14, 1 again on January 15.

**4. Turn that number into 01, 02, … 14**
Add a **List** action. Add 14 items, in order: `01` `02` `03` `04` `05` `06` `07` `08` `09` `10` `11` `12` `13` `14`.

Add **Get Item from List**. Set it to Get **Item at Index**. For the list, pick your List. For the index, pick the number from the last Calculate (1–14).

**5. Download today’s wallpaper**
Add **Get Contents of URL**. For the URL, type this, then tap where `01` would go and insert the Item from List variable so it reads:

`https://raw.githubusercontent.com/joshualsmith0817-rgb/wolverine-lockscreens/main/` + *Item from List* + `.png`

It should look like: `https://raw.githubusercontent.com/joshualsmith0817-rgb/wolverine-lockscreens/main/01.png` when the item is 01.

**6. Set the lock screen**
Add **Set Wallpaper Photo**. The photo should be **Contents of URL**. Tap **Wallpaper** and choose your existing photo lock screen. Turn **Lock Screen** on. Turn **Home Screen** off unless you also want it on the home screen. Tap the small arrow (or ›) on that action and turn **Show Preview** off and **Crop to Subject** off. If Show Preview stays on, the shortcut will wait for a tap and will not finish at 6:00 AM.

**7. Download today’s line and notify you**
Add a second **Get Contents of URL**. The URL is:

`https://raw.githubusercontent.com/joshualsmith0817-rgb/wolverine-lockscreens/main/lines.txt`

Add **Split Text**. Split the contents of that URL by **New Lines**.

Add **Get Item from List**. Get **Item at Index**, using the Split Text result as the list, and the same 1–14 number from step 3 as the index.

Add **Show Notification**. Set the body (or message) to that item — the day’s line. Title can be **Wolverine** or left blank. This is the pop-up you want. Do not use **Show Alert**; that puts up a box and waits for you to tap OK, which will stall the morning run.

Tap the play button once now, while the phone is unlocked, and jump to section 3.

---

## 2. Run it every day at 6:00 AM

The steps differ slightly by iOS version. Check **Settings → General → About**.

**iOS 26 and earlier**

1. In Shortcuts, tap **Automation** at the bottom, then **+**.
2. Choose **Time of Day**. Set **6:00 AM**. Repeat **Daily**.
3. Select **Run Immediately**. On some iPhones (including the 17 Pro Max) this choice sits just below the bottom of the screen. The default is **Run After Confirmation**. Swipe up on the Daily row to reveal **Run Immediately** — don’t swipe on the time wheels, that only changes the time.
4. Tap **Next**, then pick the **Morning Lock Screen** shortcut.
5. Open the automation again and confirm the top line says **Run Immediately**, not **Run After Confirmation**. Turn off **Notify When Run** if you see it (that is a generic “automation ran” banner, not your daily line).

**iOS 27**

Automations live inside the shortcut, not in a separate tab.

1. Open **Morning Lock Screen**. Tap **Search**, then the **Automation** chip, then **Time of Day**.
2. Set the time to **6:00 AM**. Repeat should be **Every Day**.
3. Tap the arrow next to the time. Leave **Automation** on. Turn **Confirm Before Run** off (this is the iOS 27 name for Run Immediately). Turn **Notify** off (again, that’s the generic banner).
4. Tap **ⓘ** at the bottom, then **Privacy**, and turn on **Allow Running When Locked**.

---

## 3. First run — permissions

With the phone unlocked, open the shortcut and tap **Play** once. Approve whatever it asks for:

- Setting your wallpaper
- Notifications from Shortcuts (needed for the daily line to pop up)
- Network access, if asked

If **Set Wallpaper** is greyed out, your current lock screen is not a photo wallpaper. Go to **Settings → Wallpaper → Add New Wallpaper**, pick any photo, set it, then come back and choose that wallpaper in the Set Wallpaper Photo action.

---

## 4. Gotchas

- **Sleep Focus / Do Not Disturb** can swallow the 6:00 AM notification. In the Focus settings, allow notifications from **Shortcuts**, or add it as an allowed app.
- **Low Power Mode** can skip a morning automation. It’s more reliable if the phone is charging at 6:00.
- The phone needs a network connection (Wi-Fi or cellular) to fetch the image and the line.
- After a restart, unlock the phone once so automations can run again.
- If the wallpaper looks zoomed in, turn off **Crop to Subject** and **Perspective Zoom** (in the wallpaper editor).
- If nothing happens at 6:00 but Play works, the automation is still set to ask first. Go back to step 2 and set **Run Immediately** / turn **Confirm Before Run** off, and make sure **Show Preview** is off.
- To swap in a different wallpaper later, replace that numbered file in the GitHub repo and keep `lines.txt` in the same order. If you add a 15th image, change **14** to **15** in the Modulus step, add `15` to the List, and add one line to `lines.txt`.

---

## The 14 lines (same order as the files)

1. Be the best there is at what you do.
2. I wake with a focus that makes hell nervous.
3. I build what a client can see and buy.
4. I train like the man I am becoming.
5. I keep building when nothing shows yet.
6. When I am with her, the phone stays down.
7. Nobody hires a plan. They hire proof.
8. I keep my word. I get the job done.
9. What I do unseen is who I am.
10. I build a life first. The business serves it.
11. Faith as a mustard seed moves mountains. — Matthew 17:20
12. Be still, and know that I am God. — Psalm 46:10
13. When my feet hit the floor, the devil says: Oh no.
14. I'm the best at what I do. But what I do isn't always very nice.

Reminders and Calendar alerts can fire a fixed reminder, but they cannot change the lock screen or rotate a new line each day. One Shortcuts automation does both: it sets the wallpaper and shows the matching line.
