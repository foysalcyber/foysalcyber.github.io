# PULSE refresh — wrapped surprises

- Removed Arpa from the live app account list and from the admin account/conversation maps.
- Added a custom wrapped-surprise composer: gift or heart wrapper, sender-written question, custom positive and runaway negative labels, and a hidden note or photo.
- Added the playful reveal gate. The negative option dodges taps; the positive option reveals the note/photo with a bloom, shimmer and sparkles.
- The recipient's open is recorded on the message and as a small event document so the sender gets a heart-mail animation live or on a later visit. A browser-local marker prevents the same sender device replaying the same event.
- Added message arrival/tap glow animations, updated playful quick notes and the moonlit-rose visual pass.
- Replaced emoji wrappers with custom drawn gift/heart card artwork and moved the Surprise Card action into the toolbar; constrained flex sizing and added narrow-screen composer rules to keep the send button inside the layout.
- Fixed surprise removal so the owner-authored card is deleted first; optional photo and open-receipt cleanup is best-effort and can no longer block card removal.
- Added a Firestore rules requirements note. The deployed rules were not in the repo, so merge and emulator-test the narrow member-only rules before release; no permissive rules are included.
- Added a dry-run-first Firebase Admin SDK cleanup script/runbook for the permanent Arpa account/data purge.

## Important

The reveal is a fun interface, not encryption: a chat member or project administrator with Firestore access can inspect message data. The sender-open animation requires the `surpriseOpens` read/create access described in `SURPRISE-FIRESTORE.md`. Firebase credentials are not included.
