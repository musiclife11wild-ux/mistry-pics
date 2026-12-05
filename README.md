# 🎁 Mistry Pics

**Mistry Pics** is an interactive, credit-based Mystery Gift photo gallery platform where users express and share their favorite moments inside clickable mystery boxes. Each account owns one unique Mystery Gift box, giving visitors visual hints of what lies inside before they choose to unlock it — either as a standard gallery or as a **Snap (One-Time View)** experience.

---

## ✨ Key Features

### 🎁 Mystery Gift Gallery (1 Account = 1 Mystery Gift)
- **Clickable Mystery Boxes:** Engaging, curiosity-driven Mystery Gifts arranged on an interactive gallery home page.
- **Content Hints & Previews:** Each Mystery Gift displays visual cues (custom mystery icon, title, category tags, or teaser hints) so viewers get an idea of what is inside before spending credits to open it.
- **18+ Age Verification:** Mystery Gifts tagged as `18+` trigger an explicit age-confirmation prompt before revealing any content.

### 📸 Snap Mode (One-Time View)
- **View-Once Photos:** Uploaders can mark photos as **One-Time View (Snap)** so each viewer can open and view them only once before the gift locks/expires for that viewer.
- **Auto-Timer & Hold-to-View:** Optional timed reveal (e.g., 5–10 seconds) and press-and-hold viewing to make the reveal feel ephemeral and discourage screen captures.
- **Server-Verified View Tracking:** View states and short-lived signed media URLs are tracked server-side so viewed snaps cannot be replayed by refreshing.

### 🪙 Credit & Referral Economy
- **500 Free Welcome Credits:** Visitors immediately see a **500 Free Credits** top-up notification/banner when entering the site.
- **Unlocking Gifts (-50 Credits):** Opening another user's Mystery Gift deducts **50 credits** from the viewer's balance.
- **Upload Rewards (+50 Credits):** Creating a new account and uploading photos to a Mystery Gift adds **50 credits** to the uploader's account.
- **Referral Rewards:** Sharing an invite link rewards the referrer with free bonus credits whenever new users join through that link.

### 🔐 Simple Onboarding & Customization
- **Quick Sign-Up / Login:** Register or sign in with just a **username** and **password**.
- **Mystery Icon Selector:** Pick a custom Mystery Icon during setup to represent your Mystery Gift box on the gallery.

### 🛡️ Content Protection & Admin Controls
- **Anti-Download & Screenshot Deterrents:** Built-in browser protections — including disabled right-click/drag, canvas-based rendering, blur on window focus loss, shortcut blocking, Hold-to-View snaps, and subtle viewer-username watermarks — to deter unauthorized saving or captures.
- **Admin Inspection & Data Export:** Authorized administrators can access any Mystery Gift for moderation and securely download/export stored data via role-based server-side controls (disclosed clearly in platform terms).

---

## 🛠️ Planned Architecture
- **Frontend:** Static web app hosted on **GitHub Pages** (HTML / CSS / JavaScript or React).
- **Backend & Storage:** Cloud backend (e.g., **Supabase**, **Firebase**, or **Cloudflare Workers + R2**) to power user accounts, credit transactions, referral tracking, one-time view enforcement, expiring signed image URLs, and secure admin data exports.
