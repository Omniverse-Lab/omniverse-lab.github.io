---
layout: doc
title: ReCall · Privacy Policy for version 1.1.1
heading: Privacy policy for version 1.1.1
permalink: /apps/recall/privacy-1-1-1/
app: ReCall
app_slug: recall
doc: privacy
summary: ReCall 1.1.1 places and answers calls. It keeps your call history and contacts on your phone and has no internet access.
effective: 2026-07-16
updated: 2026-12-19
applies_to: ReCall 1.1.1 for Android
package: io.github.omniverse_lab.recall
publisher: Omniverse Labs
contact: visualtales8@gmail.com
facts_scope: ReCall 1.1.1 for Android
facts:
  - label: Call log and contacts
    value: On your phone
    note: ReCall checks for the default Phone role and both permissions before reading this data.
  - label: Network access
    value: None
    note: No account, ads, tracking or automatic uploads. Android and your carrier connect calls.
  - label: Weekly recap
    value: You decide
    note: Review your profile name and photo before sharing the image with another app.
  - label: Deletion
    value: Settings → Data & privacy
    note: Reset ReCall to keep the system call log. Clearing call history erases the log for every phone app.
revisions:
  - date: 2026-12-19
    summary: Clarified permissions, lock screen visibility, recap previews, cleanup timing and deletion choices for the offline 1.1.1 dialer. Kept the separate Caller names notice available.
  - date: 2026-11-26
    summary: Added disclosures for versions with optional Caller names.
  - date: 2026-10-07
    summary: Updated the policy for the default phone app.
  - date: 2026-07-16
    summary: First published for the original call statistics app.
---

**Check your version.** For version 1.1.2, see the [current policy](../privacy/). This page covers ReCall 1.1.1. For the version with
optional online lookups, see the [Caller names privacy policy](../privacy-caller-names/).
For version 1.0, see [earlier versions](../privacy-caller-names/#earlier-versions).

## Your choices

As your default phone app, ReCall uses phone access to place and answer calls.
It reads your call log and contacts to identify callers and show recent calls.

It stores call details on this device to show your history and summaries.
ReCall has no internet access.

When ReCall detects that you switched phone apps or turned off Call logs or
Contacts access, it stops reading that data and starts deleting its local call
data, including notes and favorites. If closed, ReCall checks when it next opens.

You can read this policy before you decide. Choose **Not now** to leave your
current phone app in place. You can change your default phone app or manage
permissions in Android Settings at any time.

## Calls and contacts

Android handles your choice of default phone app. ReCall checks for that role
and access to both Call logs and Contacts before reading your history or
address book. If a permission is missing, ReCall can ask you to restore it.

**Phone.** ReCall uses `CALL_PHONE` and `READ_PHONE_STATE` to start calls,
handle SIM selection and detect missed calls. Android and your carrier process
the numbers you call. ReCall uses the SIM or network country to format numbers.
Android or a registered phone service may handle a special code as you enter it.

**Call logs.** ReCall uses `READ_CALL_LOG` to show recent and missed calls,
return calls and summarize your activity. It uses `WRITE_CALL_LOG` to mark
missed calls as read when you view Recents, dismiss the alert or call back,
and to delete calls you choose to remove from the phone's call log.

**Contacts.** ReCall uses `READ_CONTACTS` to match incoming calls, display names
and photos, search your directory and show favorites. Your contacts app handles
edits. When you block or unblock a number, ReCall updates Android's blocked list.

**During a call.** Android connects ReCall to your calls so you can answer,
decline, mute, hold and hang up. ReCall uses a foreground phone service and
call notifications to keep controls available. It can show incoming calls
full screen, including caller details on a locked phone. Missed-call alerts
show just a count when Android hides sensitive content. You can change
notification and full-screen access in Android Settings.

ReCall does not record calls or request microphone access.

## On this device

ReCall keeps the following in its private app storage.

- A working copy of call details such as numbers, dates, times, duration, call type and phone account identifiers.
- Contact names, numbers, labels, identifiers and references to photos, plus notes, labels and favorites you save by number.
- Up to 500 recent actions, such as opening ReCall or changing a setting. This journal excludes names and phone numbers.
- Your settings and any profile name, birth date or profile photo you add. ReCall saves its own copy of the photo.

ReCall does not request Android's `INTERNET` permission. There is no account,
no advertising, no export of your call log and no analytics or crash-reporting
SDK. ReCall never uploads your contacts or call history to Omniverse Labs.
We do not sell your data. Google Play services may supply a font requested by
name without receiving your call log or contacts from ReCall.

## Sharing and other apps

**Numbers and contacts.** Copy number puts a number on Android's clipboard.
Paste reads the clipboard when you tap it. Message opens your messaging app
with a number. Saving or editing a contact sends the number or contact
reference to your contacts app. Those apps and Android control their own copies.

**Weekly recap.** Tapping Share prepares an image with your score, its change,
call totals, talk time and any profile name and photo you added. It excludes
contacts' names, numbers and photos. Android can preview the image. The app
you choose gets temporary read access and may keep its own copy.

Canceling the share sheet can leave the image in ReCall's cache. ReCall
removes the previous image when it prepares a new one and clears this cache
with its local call data. Deleting a local file cannot remove a recipient's copy.

**Support.** If you email us, we receive your address and anything you choose
to send. We use it to respond to your request. Please leave out phone numbers
and call details unless necessary. You can request deletion of your correspondence.

## Retention and deletion

ReCall keeps its local call data while it has access. It checks again on
startup, when you return and when Android reports a change. Cleanup runs in
the background after detected access loss. If you restore access between
checks, ReCall can miss the change or stop an unfinished cleanup. Your profile
and preferences stay until you reset them or remove the app.

Open **Settings → Data & privacy** in ReCall to choose what to remove.

**Delete all ReCall data** removes local call and contact copies, notes,
labels, favorites, the activity journal and cached recap. It resets your
settings and profile. Android's call log, contacts and blocked list stay
intact. If access continues, ReCall reads your calls and contacts again.

**Clear call history** deletes every entry from Android's call log for all
phone apps. Deleting one call or a number's history also changes the system
log. ReCall cannot undo these actions.

**Uninstalling** removes ReCall's local storage. Android manages its own call
log and contacts separately. ReCall excludes its database and preferences
from Android cloud backup and device transfer. The profile photo is stored
outside Android backup.

**Updating from version 1.0** removes earlier local call data, including
notes and favorites, on first launch. Android's call history stays intact.

## Questions and updates

ReCall is intended for phone users and is not directed at children. We publish
changes in the app and on our policy page with a new revision date.

For questions about privacy, access, correction or deletion, contact
Omniverse Labs at **visualtales8@gmail.com**.

## Your choices and rights

You can review, correct and delete the data on your phone. If you contact us,
you may also request a copy, correction or deletion of correspondence. You can
contact your local data protection authority about a privacy concern.

If your version offers Caller names, see [your rights for that service](../privacy-caller-names/#your-choices-and-rights)
and [how to delete a listing](../delete/). ReCall 1.1.1 has no such service.

## This website

This website, where our policies live, is hosted on GitHub Pages.
It sets no cookies, runs no analytics and loads nothing from other
websites. GitHub, which hosts it, logs visitors' IP addresses to
keep its service secure, as the
[GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)
describes.
