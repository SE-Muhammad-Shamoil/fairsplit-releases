# FairSplit privacy policy

_Last updated: 1 January 2027 (the assistant remembers chats, and what it sends)_

FairSplit helps people who live or travel together split expenses, share duties and manage their
own money. This page explains what the app stores, where, and who can see it.

## What we store

| Data | Where | Who can see it |
|---|---|---|
| Your name, email and profile picture | Google Firebase (Firestore) | People in your home |
| Shared expenses, payments, groups and duties | Firestore, inside your home | Members of that home, or of that group or 1-on-1 ledger |
| Your personal ledger, budgets, goals and accounts | Firestore, under your account | Only you |
| Photos you attach | Firestore, compressed (WebP, under 700 KB), and on the phones that open them | The people the item is shared with (for a personal entry, only you) |
| Voice notes you attach | **Only on phones**, never uploaded | The people the item is shared with, copied phone to phone over Bluetooth or Wi-Fi |
| A tiny blurred preview of attached photos | Firestore | The same people as the photo |
| A push token for each phone you sign in on | Firestore, under your account | Only you, and the FairSplit notification service |

Sign-in uses your Google account through Firebase Authentication. We don't receive your password.
Your profile picture is copied from your Google account the first time, unless you change it. It's
resized and re-encoded on your phone before it's stored.
Attached photos are shrunk and re-encoded on your phone before upload, which also removes their
location and other hidden details.

## Notifications

When someone adds a shared expense, records a payment, asks to be excused or finishes a duty,
the app asks FairSplit's notification service to tell the people involved. The service runs on
Cloudflare Workers. It receives your sign-in token and the address of the item you saved, never
the text you typed. It reads that item from Firestore, writes a short notification itself (for
example "Ali added Groceries · you owe Rs 300") and sends it through Google's Firebase Cloud
Messaging. It keeps nothing except a one-day marker that stops the same notification being sent
twice. You can turn notifications off in Settings; signing out removes the phone's token.

Once a week the same service checks that each shared ledger's balances add up. It reads who paid
and who owes on each expense and payment (amounts and people, not titles or notes), keeps nothing,
and if the numbers are off it sends a silent message so the phone of someone in that ledger fixes
them. Nothing is shown to you when this happens.

## What we don't do

- No ads, no tracking, no analytics SDKs, no selling or sharing data.
- No access to your contacts or SMS, and no location tracking. Bluetooth and nearby-device
  permissions are used only to copy attachments between phones in the same home. On Android 12
  and older, Android files Bluetooth scanning under the location permission, so the app asks for
  it there. FairSplit never reads your location.

## Security

- Every read and write is checked by Firestore security rules: you can only reach your own homes
  and your own personal data, and stored values are validated for type and size.
- Data is encrypted in transit (TLS) and at rest by Google Cloud.
- Attachments are verified with a SHA-256 fingerprint before a phone accepts them.

## Your choices

- **Leave a home** in Settings. Your shared history stays with that home, because other people's
  balances depend on it.
- **Delete your account** in Settings. This removes you from your home and permanently deletes
  your personal ledger, budgets, goals, accounts and sign-in.
- **Export** your personal ledger as CSV from the Personal screen.

## Contact

Questions or deletion requests: open an issue at
https://github.com/SE-Muhammad-Shamoil/fairsplit-releases/issues

## The AI assistant (Ask)

It only runs when you use it. What happens depends on how you use it:

| You use | What is sent | To whom |
|---|---|---|
| The shared assistant | Your sentence and the recent lines of the same chat; the names of the groups and people you can add expenses with; the notes you asked it to remember; and facts it may need to answer: balances, spending totals, recent shared and personal entries, budgets, goals, account balances, repeating bills and chores (no passwords, no ids) | FairSplit's Worker, which passes it to Google Gemini, or to Groq when Gemini's daily limit is used up. FairSplit doesn't store it; we only count how many requests you made today |
| Your own key | The same text | Straight to your provider (Groq, Gemini or OpenAI), under your key and their terms. The key stays on your phone, encrypted, and never reaches FairSplit |
| A model on your phone (questions only) | Nothing | It runs entirely on the phone. The model file is downloaded once from Hugging Face and checked against a fixed fingerprint |
| The Speak button | Your voice, to your phone's voice typing | That is Google's speech service or the one your phone uses; FairSplit never receives the audio. The words appear in the box and nothing happens until you tap Ask |

**Google may use what is sent to Gemini.** FairSplit uses Gemini's free plan, and Google's terms for that plan let
it use the content to improve its products, which can include people reading it. If you don't want that, use a model
on your phone for questions, or your own key from a provider whose terms you prefer, or don't use the assistant.

**Your chats and notes stay on your phone.** Saved chats and the things you asked it to remember are kept only in
the app's private storage, separately for each account, and are not backed up or uploaded. The recent lines of a
chat travel with your next message in that chat. Delete a chat from "Your chats", or a note from the assistant's
settings. Deleting your account or uninstalling the app removes them all.

**"Look closer with AI" in Personal** runs only when you tap it. It sends that month's personal figures: totals, categories,
the biggest entries with their names, budgets, goals and repeating costs. It goes the same way as your messages (see the table
above). The answer is kept on your phone with your chats. The short insights above the button are worked out on your phone.

The assistant states facts from your records and lists options. It does not give financial advice.

Nothing is ever added, changed or paid without you tapping "Add it" (or "Add all") on a preview.
