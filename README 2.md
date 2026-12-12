# NexusWorks NFC digital business card: Phase 1 prototype

A static digital business card for NFC cards, hosted free on GitHub Pages.
The demo profile (Alex Morgan, Nova Digital) is fictional.

Live URL (after deployment): https://nexusworksca.github.io/nfc-demo/

## Files

```
nfc-demo/            (repository root)
├── index.html       the complete card page: design, profile config, QR generator
├── contact.vcf      the vCard opened by "Save contact"
└── README.md        this file
```

There are no other dependencies, fonts, images or build steps.

## Editing the profile

1. Open `index.html` and find the `PROFILE CONFIGURATION` block near the bottom.
2. Change the fields (name, title, phone, email, website, location, social links, `profileUrl`).
   - Social links: set `url: 'https://…'` to link a profile; `url: null` shows a demo placeholder.
   - Photo: upload an image (for example `alex.jpg`) next to `index.html` and set `photo: 'alex.jpg'`.
   - Set `isDemo: false` to remove the "fictional details" line.
3. **Also update `contact.vcf`** with the same details. The page uses this file because it opens most reliably on iPhone.
   - To skip that step, set `vcardFile: null`. The page will then generate the vCard in the browser (iPhone behaviour for that path is untested).

## Deploying from an iPhone (Safari, no app needed)

1. In Safari, go to https://github.com/NexusWorksCA/nfc-demo and sign in.
   The GitHub iPhone app can't upload files, so use the website.
2. Tap **Add file → Upload files** (if you can't see it, tap **aA → Request Desktop Website**).
3. Choose `index.html`, `contact.vcf` and `README.md` from the Files app, then tap **Commit changes**.
4. Go to **Settings → Pages**.
   Under **Build and deployment**, set **Source: Deploy from a branch** and **Branch: main / (root)**, then **Save**.
5. Wait 1–3 minutes, then open https://nexusworksca.github.io/nfc-demo/.
   The **Actions** tab shows the deployment progress.

To update later: upload the changed file with the same name (it replaces the old one) and commit. Changes go live in 1–3 minutes, though phones may cache the old page for a few minutes.

## Writing the NFC card

In NFC Tools: **Write → Add a record → URL/URI** → `https://nexusworksca.github.io/nfc-demo/` → **Write**.
Keep **only this one URL record** on the card. Extra records (such as the old contact record) can stop the iPhone from opening the link.
Don't lock the tag yet: locking is permanent.

## Test checklist

Test on at least one iPhone (Safari) and one Android phone (Chrome), each in light mode and dark mode.

**NFC tap**
- [ ] iPhone: tapping the card (screen on, unlocked) shows the notification, and tapping it opens the page in Safari.
- [ ] Android: tapping the card (NFC on, screen unlocked) opens the page in Chrome.
- [ ] Note how far and how long the phone must be held near the card for a reliable read.

**Save contact**
- [ ] iPhone: the "Save contact" button shows the contact preview; **Create New Contact** saves the name, company, title, phone, email, website and address correctly.
- [ ] Android: the vCard downloads; opening it offers Contacts (or Google Contacts) and imports all fields.
- [ ] "Founder & CEO" keeps its ampersand; no stray backslashes appear.

**Actions**
- [ ] Call opens the dialler with +1 902-555-0142. (555-01xx numbers are reserved fictional numbers, so the call won't connect.)
- [ ] Email opens the mail app addressed to alex@example.com.
- [ ] Website opens example.com in a new tab.
- [ ] Location opens Google Maps for Halifax.
- [ ] Share opens the system share sheet, and sharing to Messages sends the link.
- [ ] On a browser without a share sheet (such as desktop Firefox), Share copies the link and shows "Profile link copied".
- [ ] Copy contact details: paste it into Notes, and all lines are present.
- [ ] QR code: scan it with a second phone's camera, and it opens the profile.
- [ ] Copy link in the QR panel works; Done, ✕ and tapping outside all close the panel.
- [ ] Social buttons show the "demo placeholder" message and open nothing.

**Quality**
- [ ] The page loads in under 1 second on 4G after the first visit.
- [ ] Light/dark mode follows the phone's setting (switch it in Control Centre and reload).
- [ ] With the largest text size enabled, nothing overlaps or is cut off.
- [ ] VoiceOver (iPhone) and TalkBack (Android) read every button sensibly.
- [ ] Rotating to landscape and using a tablet both look correct.

## Known limitations

- **Internet required.** The card holds only a link, so the profile needs a data connection.
- **iPhone NFC:** iPhone XS/XR and newer read tags in the background. iPhone 7 to X need the NFC Tag Reader in Control Centre. Background reading needs the screen on and unlocked.
- **Save contact:** tested in desktop Chrome (the file downloads with the correct content). Real iPhone/Android behaviour is **not yet tested** and is the first thing to check.
- **Two copies of the contact data:** `index.html` and `contact.vcf` must be kept in sync by hand. Phase 3 would generate both from one record.
- **Public repository:** anything committed is public, including history. Use fictional data only. Real customer data needs a different setup (Phase 3).
- **Search engines:** the page asks not to be indexed (`noindex`). Remove that line for real customer pages if search visibility is wanted.
- **Link previews:** no preview image is set, so Messages/WhatsApp show a plain link preview.
- **GitHub Pages URL:** cards programmed with this URL depend on it forever. Move to a custom domain before selling cards.
- **Privacy:** no analytics, cookies, fonts or third-party scripts. External services are contacted only when a visitor taps Website, Location or a social link.
