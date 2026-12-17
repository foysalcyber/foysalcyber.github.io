# Firestore rule requirements for wrapped surprises

The repository snapshot did not include the deployed Firestore rules, so this feature does **not** replace or weaken them. Before publishing, merge narrowly scoped rules into the existing ruleset and test with the Firebase Emulator. Do not deploy a blanket `allow read, write: if true` rule.

The UI uses the selected conversation's existing `messages` collection and adds:

- A `type: "surprise"` message with `surprisePrompt`, `surpriseYesLabel`, `surpriseNoLabel`, `surpriseStyle`, `surpriseKind`, and either `surpriseText` or photo metadata.
- On the recipient's positive choice only, `openedBy` and `openedAt` are written once to that message document.
- A small event document at the same conversation's `surpriseOpens/{messageId}` path lets the sender see an opening animation even if they were away and come back later.
- For photo surprises, the full photo is stored in the conversation's `media/{messageId}` document; the small preview remains on the wrapped message.

Rules should keep all operations limited to the two authenticated members of that conversation. In particular:

1. Permit a member to create a valid `type == "surprise"` message, while binding `sender` to that member's verified app identity.
2. Permit only the other member (the recipient) to add `openedBy`/`openedAt`, only once, while rejecting changes to the payload, sender, prompt, option labels, or media IDs during that update.
3. Permit the recipient to create exactly one matching `surpriseOpens/{messageId}` event for that message; permit only conversation members to read it. Validate that the event sender matches the parent message and `openedBy` matches the authenticated recipient.
4. Keep existing message/media access boundaries intact. The normal chat message loader already reads message documents, so this UI reveal is **not encryption** and should not be described as a secure secret vault.

If these narrowly scoped writes/reads are denied by the current rules, the recipient may still see a local reveal, but the sender's persistent acknowledgement animation will not sync until the rules are safely merged.
