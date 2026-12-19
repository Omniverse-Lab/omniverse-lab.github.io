---
layout: doc
title: TallyTalk · Privacy policy
description: How TallyTalk for Android handles expenses, notes, voice recordings, optional online dictation, backups and deletion.
permalink: /apps/tallytalk/privacy/
app: TallyTalk
app_slug: tallytalk
doc: privacy
summary: TallyTalk keeps your ledger and notes on your phone. Quick recordings are transcribed on the device. An editor can use Android’s online speech service only when you allow it for that dictation.
effective: 2026-12-19
updated: 2026-12-19
applies_to: TallyTalk for Android
package: io.github.omniverse_lab.tallytalk
publisher: Omniverse Labs
contact: visualtales8@gmail.com
facts:
  - label: Expenses and notes
    value: Saved on your phone
    note: No account is required. Omniverse Labs does not receive a copy of your ledger.
  - label: Voice input
    value: Quick recordings stay local
    note: In an editor, you can choose Allow online once or Use on device each time online dictation is available.
  - label: Ads and tracking
    value: None
    note: TallyTalk has no advertising or analytics SDKs.
  - label: Android backups
    value: Controlled by your settings
    note: Backups can include entries and profile text. Recordings and profile photos are excluded from cloud backup.
  - label: Deleting data
    value: You control the originals
    note: Delete entries individually or clear app storage. Manage backups and shared copies separately.
retention:
  - item: Expenses, income, budgets and notes
    purpose: Show your history, calculate totals, organize notes and provide reminders
    duration: Until you delete the information or clear app storage
  - item: Optional name, date of birth, profession and profile photo
    purpose: Display your profile. TallyTalk saves a smaller copy of the photo you select
    duration: Until you edit or remove the details or clear app storage
  - item: Preferences and notification history
    purpose: Remember currency, appearance, voice choices and which alerts you have read
    duration: Until replaced or cleared with app storage
  - item: Submitted recordings, transcripts and processing results
    purpose: Process pending recordings, create entries and let you listen again
    duration: Audio can remain while queued or linked to a saved entry. Text and processing results stay with the entry
  - item: Optional speech and language models
    purpose: Transcribe, translate or interpret input on your device
    duration: Until removed, replaced or cleared with app storage
revisions:
  - date: 2026-12-19
    summary: Clarified one-time online dictation choices, widget recording and how Insights uses your ledger.
  - date: 2026-12-19
    summary: First policy for TallyTalk on Android.
---

## Who runs TallyTalk

Omniverse Labs provides TallyTalk for Android. This policy covers the app, including its widgets and optional voice features. You can type entries without providing a profile, granting microphone access or signing in.

## What the app stores

TallyTalk uses a private database for your financial entries, notes, profile text and settings. Entries may include dates, amounts, currencies, categories, recurrence details, original wording, transcripts and generated summaries. The app stores audio as separate files. It does not upload this database to Omniverse Labs. On-device models can process entries to identify expenses, organize notes and produce summaries. Review the results for accuracy.

In the Google Play version, Insights uses calculations on your phone to answer questions about your ledger in your selected currency. It does not send your questions or financial entries to an online chatbot.

{% include site/table.html rows=page.retention cols="item:Information|purpose:How TallyTalk uses it|duration:How long it stays" caption="Information on your device" %}

## When you use your voice

TallyTalk asks for microphone access when you use a recording feature. You can revoke it in Android’s app permissions and keep using text entry.

**The center microphone** starts a quick recording. Tap **Stop** to review it. Choose **Listen** to play it back, **Discard** to remove the draft or **Submit** to queue it for processing on your phone. The app clears abandoned temporary drafts when it next starts.

**The Quick record widget** queues the recording for on-device transcription as soon as you tap **Stop**. Leaving the recording window before tapping **Stop** cancels the recording. Submitted audio can finish processing in the background. You can check the queue for either recording method in **Profile → Pending recordings**.

**Dictation in an expense or note editor** uses on-device recognition in Auto and Offline modes. Choosing Online in **Profile → Voice engine** lets TallyTalk offer online dictation when available. The setting alone does not authorize audio transfer. Each time the app asks **Use online dictation?**, you can choose either option.

- **Allow online once** lets Android’s speech provider process this dictation. The provider may receive your language setting and audio, including any personal or financial details you say, on its servers for transcription. Its own privacy policy and retention rules apply.
- **Use on device** keeps this dictation on your phone. Closing the prompt cancels dictation.

Your choice applies to that session only. Quick recordings and translation always run on your phone.

## Downloads, sharing and support

Optional model downloads use HTTPS. Download hosts, including [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) and [Hugging Face](https://huggingface.co/privacy), receive the requested file path and network information such as your IP address. A download does not include your ledger, notes or recordings.

When you export or share a CSV, the location or app you select receives that copy. Exports can include financial details, note text, tags and summaries. They do not contain voice recordings. Temporary export files older than 24 hours are cleared the next time you export.

If you email support, Omniverse Labs receives your email address, message and any attachments you choose to send. We use them to respond and resolve your request. We keep that correspondence for as long as needed to handle the request or meet applicable obligations. Please leave out financial records and recordings unless they are necessary.

TallyTalk does not sell personal data, use it for advertising or include third-party analytics or tracking tools.

## Backups and moving to another phone

If Android backup is enabled, the system can back up your database, including expenses, notes, transcripts, profile text and preferences. Your backup provider controls the backup under its own settings and policies.

TallyTalk excludes original recordings, the saved profile photo and downloaded models from Android cloud backup. On Android 12 and later, a direct transfer between devices can include recordings for playback. The photo and downloaded models are excluded from that transfer.

## Protecting and deleting your information

Android limits access to the app’s private storage. Anyone with access to your unlocked phone may be able to see your entries. Widgets and notifications can also show information outside the app. Use your screen lock and notification settings to control what others can see.

Delete individual entries, remove your profile details or discard pending recordings in the app. A recording used by multiple entries can remain until you delete the last linked entry. To remove all local app data, clear TallyTalk’s storage in Android settings or uninstall the app. Copies you exported, shared or backed up are separate. See [how to delete your data](/apps/tallytalk/delete/) for instructions.

## Your choices and contact

You can review and change your information in the app. Omniverse Labs cannot retrieve the contents of your local database for you. For questions about this policy or requests about information you sent to support, contact [visualtales8@gmail.com](mailto:visualtales8@gmail.com). Include “TallyTalk privacy” in the subject. Rights to access, correct, delete or restrict use of information depend on where you live.

We will update this page and its revision history when the way TallyTalk handles information changes.
