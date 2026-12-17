# Permanently remove Arpa from Firebase

The app source has already been updated to remove Arpa from the sign-in account list, conversation map, admin filters, and conversation viewer. The Firebase Auth account and data live in the remote Firebase project, so updating static GitHub Pages files alone cannot erase them.

## What the script targets

- Firebase Authentication user found by the exact email `arpa@gmail.com` (the script looks up the UID; it does not guess one).
- Complete Firestore trees for `pulse_rooms/private-room-01/threads/anik-arpa` and `.../threads/nusrat-arpa`, including nested messages, chat settings, media, media indexes, presence, and call signaling.
- Any Arpa-authored messages/media indexes/media and calls found in the main room.
- Arpa's main-room presence/profile record.
- Matching records in `pulse_admin_login_logs` and `pulse_admin_password_changes`.
- Arpa removed from the welcome-message recipient list, while preserving the message and other recipients.

The app currently stores chat photos/voice data in Firestore documents. If you later add separate Firebase Storage uploads, extend the cleanup before applying it.

## Run safely

1. Export a Firestore backup first if there is any chance you will need these conversations later.
2. On a trusted machine with Node.js, install the Admin SDK in a temporary project: `npm install firebase-admin`.
3. Use a Firebase project-owner/admin service account. Prefer Application Default Credentials; otherwise set `GOOGLE_APPLICATION_CREDENTIALS` to a service-account JSON file stored securely **outside the public repo**. Never commit that file.
4. Put `purge-arpa.mjs` in that temporary project and run a read-only preview first:

   ```bash
   node purge-arpa.mjs
   ```

5. Only after reviewing the dry-run counts, run the permanent operation:

   ```bash
   node purge-arpa.mjs --apply --confirm=DELETE-ARPA
   ```

The script is deliberately dry-run by default. It uses Firebase Admin privileges and cannot be executed from the static browser admin page. If it stops part-way due to a permission/network issue, rerun it; the deletion steps are designed to be safe to repeat.
