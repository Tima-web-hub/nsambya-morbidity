# Weekly Surgical Morbidity Register

Department of Surgery, St. Francis Hospital Nsambya.
Morbidity only, no mortality audit. Record hospital inpatient numbers only, never patient names.

## How it works

- `index.html` is the whole website. GitHub Pages serves it from this repository.
- Colleagues sign in with Google. Only email addresses on the member list can open the register.
- Entries are kept in a Google Firebase (Firestore) database, so everyone sees the same register.
  Each phone keeps a copy, so entries can be added offline and sync when the network returns.
- `firestore.rules` is the database's access rule. It is pasted into the Firebase console.

## Setup (done 23 Dec 2026)

- Firebase project `nsambya-morbidity`: Firestore database in africa-south1 (Johannesburg),
  Google sign-in enabled, access rule from `firestore.rules` published.
- Admin (manages the member list and targets, and is the only one who can delete entries): sagaljosmar@gmail.com.
- Website: GitHub Pages from the `main` branch, root folder:
  https://tima-web-hub.github.io/nsambya-morbidity/
- `tima-web-hub.github.io` is an authorized sign-in domain in Firebase Authentication → Settings.

To let a colleague in: open the site, sign in as the admin, go to **Targets and data → Members**,
and add their Gmail address. If `firestore.rules` changes, paste it into
Firebase → Firestore Database → Rules and press Publish.

## Moving entries from the claude.ai version

On the claude.ai page: Targets and data → **Back up all data** (saves a .json file).
On the website, signed in: Targets and data → **Restore from backup** → choose that file.

## Cloud copies

The first time the admin opens the register online each week (Friday to Thursday), a full copy is
saved in Firestore under `backups`. **Targets and data → Cloud copies** (admin only) lists the
copies, shows what was changed or deleted since, and restores one entry at a time. The website
cannot change or delete a copy; old ones can be removed in the Firebase console.
Keep a downloaded backup file outside Firebase as well.

## Updating the website

Every change to `index.html` on the `main` branch goes live within about a minute.
Entries in the database are not affected by updates.

## Weekly use

Fill in patients through the week (Friday to Thursday). On Friday, open Indicators for the
summary, the shareable image and the printable report.
