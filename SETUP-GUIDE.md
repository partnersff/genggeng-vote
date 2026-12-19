# 🎄 AP Christmas Party: Best in Genggeng Outfit (iPad-only, works offline)

One iPad. You walk around the venue, each guest taps their **top 3** outfits, locks it in, and you move to the next person.
**No internet needed during the party**, no accounts, no Google Sheet, no Firebase. All votes are saved **on the iPad itself**.

---

## What's in the folder

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `sw.js`, `manifest.webmanifest` | Make it work offline and install like an app |
| `ap-logo.png`, `icon-*.png`, `apple-touch-icon.png` | Logo and the Home Screen icon |

Upload **all** of these together, as they are.

---

## 1. Put it online once (free, about 10 minutes, use a computer)

The iPad has to open the app from a web link **one time**. After that it works with no internet.
Easiest free option: **GitHub Pages**.

1. Go to <https://github.com> → **Sign up** (free) and verify your email.
2. Top right **＋ → New repository**. Name: `genggeng-vote`. Choose **Public**. Click **Create repository**.
3. On the new page, click **uploading an existing file**.
4. Unzip `genggeng-vote-ipad.zip`, open the folder, select **all the files inside** (not the folder itself) and drag them into the page. Wait until they're all listed → **Commit changes**.
5. Go to **Settings** (tab at the top) → **Pages** (left menu) → under *Branch* pick **main** and **/ (root)** → **Save**.
6. Wait 1–2 minutes and refresh. The page shows your link, like `https://YOUR-NAME.github.io/genggeng-vote/`.

> Other free options work too (Netlify, or Firebase Hosting if you set it up). Just upload the same files.
> The link only shares the **empty app**. Votes and nominees never leave your iPad.

## 2. Install it on the iPad

1. On the iPad open **Safari** → go to your link.
2. Tap the **Share** button (square with arrow) → **Add to Home Screen** → **Add**.
3. Close Safari and open **Genggeng Vote** from the Home Screen. It opens full screen like an app.

> ⚠️ **Always use the Home Screen icon**, not Safari. On iPad, the Home Screen app keeps its **own** saved data. Nominees you add in a Safari tab won't show in the Home Screen app, and vice versa.

**Check offline:** turn on **Airplane Mode**, close the app (swipe it away), open it again from the Home Screen. It should open normally. Turn Airplane Mode off again.

## 3. Set it up (organizer)

1. Tap the small **⚙︎** in the bottom-right corner → PIN **1234**.
2. **Nominees → ＋ Add nominee**: type the name, **📷 Take photo** (or **🖼️ Choose photo**) → **Add**. The form opens again for the next one; tap **Done** when finished. Use **Edit** to fix a name or photo.
3. **Settings → Change PIN** to your own PIN (recommended).
4. When it's time: turn **🗳️ Voting** ON (Results or Settings tab) → **Done**.

## 4. Practice first

1. **Settings → Add 10 test nominees** → turn Voting ON → **Done** → vote a few times.
2. **Settings → Add 15 random votes**.
3. ⚙︎ → **Results → 🎉 Reveal winners** → **Copy results**.
4. Clean up: **Settings → Wipe test data**, then **Reset all votes** if needed. Voting OFF until party time.

---

## 5. Party day ✅

**Before**
- [ ] iPad **fully charged**. Settings → Display & Brightness → **Auto-Lock → Never**.
- [ ] Real nominees added, with photos. Test data wiped, votes reset.
- [ ] Optional: **Guided Access** keeps guests inside the app (Settings → Accessibility → Guided Access → ON → set a passcode; in the app triple-click the top/Home button → Start).

**Walking around**
1. On the start screen, tap **🗳️ Vote now** and hand the iPad over.
2. The guest taps **3** photos (numbers 1-2-3 appear; tap again to remove) → **Next** → **🔒 Lock it in**.
3. "Thanks, AP fam!" shows, then it goes back to the start by itself after about 3 seconds.
4. The start screen shows **votes so far**. Compare it with the number of guests.
- The iPad can't tell who's holding it, so **the person carrying it** makes sure each guest votes once.
- Left alone for 90 seconds in the middle of a vote, it goes back to the start.

**Awarding**
1. ⚙︎ → PIN → **Settings → Save backup file** (just in case).
2. Turn **Voting** OFF.
3. **Results → 🎉 Reveal winners.** If there's a ⚠️ **tie**, do a tie-breaker (dance-off! 🕺).
4. **Copy results** → paste in the group chat.

---

## 6. Keep the votes safe 💾

- Votes are stored **only on this iPad**. Don't use **Settings → Safari → Clear History and Website Data**, and don't delete the Home Screen app, until after the awarding.
- **Settings → Save backup file** creates a small file with all nominees and votes. Save it to Files, AirDrop it, or send it to yourself. Do it a few times during the party.
- **Restore from file** loads a backup back in (it replaces what's on the iPad). You can also restore it on another iPad that has the app.

## 7. Troubleshooting

| Problem | Fix |
|---|---|
| No "Add to Home Screen" | Use **Safari** (not Chrome/Messenger), then Share → scroll down → Add to Home Screen. |
| My nominees disappeared | You probably opened it in Safari instead of the Home Screen icon (they keep separate data). Open the Home Screen app. |
| The Vote now button doesn't show | Voting is OFF, or there are fewer than 3 nominees. |
| Forgot the PIN | Use the default `1234` if you never changed it. If you did, restore a backup made before the change, or delete and re-add the Home Screen app (this **erases** its votes and nominees, so only before the party). |
| "Storage is full" | Remove photos you don't need, or use smaller photos. About 50+ nominees with photos fit fine. |
| The page doesn't open offline | Open it once **with internet** from the Home Screen icon, wait a few seconds, then try Airplane Mode again. |
