---
layout: doc
title: ReCall · Support
permalink: /apps/recall/support/
app: ReCall
app_slug: recall
doc: support
summary: ReCall 1.1.2 has no internet access. The Caller names instructions below apply only to other versions that offer online lookups.
contact: visualtales8@gmail.com
search_hint: missed calls
meta_extra:
  - label: Reply time
    value: Within two business days
channels:
  - need: Questions and problems with the app
    how: Email [visualtales8@gmail.com](mailto:visualtales8@gmail.com) with your phone model, Android version and ReCall version
    when: Within two business days
  - need: A wrong or offensive Caller names listing
    how: Tap **Report name** in Recents or call details, or email us
    when: Three reports hide a name until we review it
  - need: Deleting your Caller names data
    how: "**Settings → Caller names → Turn off and delete** in ReCall, or [ask without the app](../delete/)"
    when: At once in the app, or within 30 days by email
  - need: A privacy request (access, correction, deletion)
    how: Email us with your app version. Include a listed phone number only for a Caller names request
    when: Within 30 days
  - need: A security problem
    how: Email us privately instead of posting it publicly
    when: Within a few business days
---

## Contact

Email [visualtales8@gmail.com](mailto:visualtales8@gmail.com).
We try to reply within two business days.

When reporting an issue, it helps if you mention:

- Your phone model
- Your Android version
- The ReCall version (shown on ReCall's App info page in your
  phone's settings)
- Whether ReCall is your default phone app
- What you saw and what you expected to see

Please leave out real phone numbers and contact names; we don't
need them to help.

{% include site/table.html rows=page.channels cols="need:What you need|how:How to reach us|when:When it happens" caption="Ways to reach us" %}

## Frequently asked questions

### How do I make ReCall my default phone app?

Open ReCall and tap **Set as default phone app**, then choose
ReCall in Android's dialog. If you declined, tap **Try again**,
or **Open Default apps** and choose ReCall as the **Phone app**.
You can also do it from your phone's settings:
**Settings → Apps → Default apps → Phone app** (the names vary a
little between phone makers).

ReCall works only as your default phone app. Until it is, it
shows no calls and cannot place them. It needs Android 10 or
later, on a phone that can make calls.

### Why doesn't ReCall ask for permissions?

Android grants the call log, contacts, phone and notification
permissions when you make ReCall your default phone app, so
there is nothing else to accept. If you later turn one off in
Android's settings while ReCall is still your phone app, ReCall
shows a card that asks for it again. The
[overview](../) lists what each permission is for.

### How do I switch back to another phone app?

Open **Settings → Apps → Default apps → Phone app** on your phone
and choose the other app. In ReCall, the **Default phone app**
row in Settings (the gear in the top bar) opens Android's Default
apps screen for you.

### What is deleted when I switch back?

When ReCall detects the switch, it stops reading your calls and starts
deleting its local copies of calls and contacts, notes, labels, favorites,
activity journal and any older cached recap. If closed, it checks on its next start.
Restoring access between checks can interrupt cleanup. See
[retention and deletion](../privacy/#retention-and-deletion).

Android keeps your call log and contacts. ReCall keeps your settings and
profile. In versions with Caller names, the local lookup results are
cleared, but your listing stays until you turn Caller names off.

### How do I delete ReCall's data?

In ReCall, **Settings → Data & privacy → Delete all ReCall data**
deletes ReCall's notes, favorites and activity, its copy of
your calls, its cached photos and any earlier recap images, and resets its
settings and profile. Android keeps your call log and contacts. If
access continues, ReCall reads them again.

In versions with Caller names, **Delete all ReCall data** also turns
that service off and deletes your listing and account. Uninstalling
alone leaves a listing in place. See [Delete your Caller names data](../delete/).

### How do I delete calls from my call history?

- **One row:** long-press it in Recents and tap **Delete**.
- **Every call with one number:** open its call details and tap
  **Delete call history**.
- **Everything:** in ReCall, **Settings → Data & privacy → Clear
  call history**.

These remove the calls from your phone's call log, for every
app, not only from ReCall. They can't be undone.

### How do I block or unblock a number?

Long-press the call in Recents, or open the number's call
details, and tap **Block number** or **Unblock number**. ReCall
uses Android's own blocked-numbers list; in ReCall,
**Settings → Blocked numbers** opens that list so you can review
it. The list belongs
to Android, so switching phone apps or using **Delete all ReCall
data** doesn't change it.

### How does ReCall handle emergency calls?

ReCall places every call, emergency numbers included, through
Android's calling service (Telecom), the same way the phone app
that came with your phone does. ReCall can place calls only while
it is your default phone app and has its Phone permission.
ReCall does not replace Android's own emergency calling screen,
such as the **Emergency call** button on your lock screen, which
you can use instead.

### How do I use Bluetooth, a headset or the speaker during a call?

During a call, tap **Speaker** to switch the loudspeaker on or
off, or tap **Audio** to choose where the call plays: the phone's
earpiece, the speaker, a wired headset or a connected Bluetooth
device. **Audio** appears when there is more than one place the
call can play. On Android 14 and later, Bluetooth devices usually
appear by name. On Android 10 to 13 they appear as "Bluetooth"
("Bluetooth 1", "Bluetooth 2" when several are connected),
because reading their names there would need a Bluetooth
permission ReCall does not ask for. While the call plays
through the earpiece, the screen turns off when you hold the
phone to your ear.

### How do missed-call notifications work?

ReCall posts its own missed-call notification. For a single
caller it offers **Call back** and **Message**, and tapping it
opens Recents on the Missed filter. Opening Recents or swiping
the notification away marks those calls as seen. On a lock
screen that hides sensitive notification content, it shows only
how many calls you missed.

If you don't get them, check that ReCall is your default phone
app, that its Phone and Notifications permissions are on, and
that its **Missed calls** notifications are allowed
(**Settings → Apps → ReCall** in your phone's settings). If you
turned off ReCall's Call logs or Contacts permission, the
notification shows only a count, with no name, number or
buttons, until you allow it again.

### Incoming calls show only as a notification

While you are using your phone, an incoming call shows as a
notification at the top of the screen; that is normal. If calls
never fill the screen, even on the lock screen, full-screen calls
may be off: on Android 14 and later you can turn them off for
each app. In ReCall, **Settings → Full-screen calls** opens
Android's setting so you can turn them back on.

### Is my call data uploaded anywhere?

ReCall 1.1.2 has no internet access. It keeps your call history
and contacts on your phone. The [privacy policy](../privacy/#sharing-and-other-apps)
explains which actions open other apps. In 1.1.2, weekly summaries stay on your phone. For earlier recap sharing, see the [version 1.1.1 policy](../privacy-1-1-1/).

If your version offers optional online lookups, see the
[Caller names privacy policy](../privacy-caller-names/).

### What is Caller names?

Caller names is available only in versions that offer online lookups,
starting with 1.2.0. It stays off until you turn it on. You list your own
phone number with a name you choose, and when someone who is not
in your contacts calls you, ReCall can show the name that person
listed for their own number, labelled "Suggested name · set by its
owner". Only people who listed themselves see names. Your contacts
and call history are never uploaded.

### How do I turn Caller names on?

In versions with this feature, go to **Settings → Caller names**. ReCall explains what it
sends, then asks you to tick "I agree to the Caller names terms
and the privacy policy" and "I am 18 or older". You enter your
number, type the code ReCall's SMS brings, and choose the name
others will see. Nothing is sent before you tap **Send code**.

### Why don't I see a name for a caller?

In ReCall 1.1.2, names come from your contacts and caller information
provided by Android. In versions with Caller names, ReCall shows an
online suggestion only for a number you have not saved as
a contact, and only if its owner listed it. You must have listed
yourself, ReCall must be your default phone app, and your phone
must be online. ReCall looks up at most 300 numbers a day; past
that, suggestions stop until the next day.

### How do I report a wrong or offensive name?

For a Caller names listing, long-press the call in **Recents** and tap **Report name**, open
its call details and tap **Report name**, or tap **Report name**
on the call's ended screen. Reports from three different people
hide the name until we review it.

### How do I turn Caller names off or delete my listing?

**Settings → Caller names → Turn off and delete.** ReCall removes
the names it saved at once, then deletes your listing and your
account from our server. Without a connection it shows "Deleting…
we will finish when you are online" and finishes later. **Delete
all ReCall data** turns Caller names off too.

### I uninstalled ReCall. How do I delete my listing?

Uninstalling does not delete it. Follow
[Delete your Caller names data](../delete/), or email us with the
number you listed.

### Why are some calls missing, or shown as numbers only?

ReCall shows what is in your phone's call log, which Android or
your phone maker may trim after a certain age or count. A caller
appears as a number when no contact has that number. To save
it, long-press the call in Recents, or open its call details,
and tap **Create new contact** or **Add to existing contact**.

### I updated from an earlier version and my notes are gone

Versions before 1.1.0 were a call-statistics app. ReCall now
keeps nothing from your calls unless it is your phone app, so the
first time 1.1.0 starts it deletes the notes and favorites saved
by earlier versions. Your call history stays in Android and
appears again once ReCall is your phone app.

### How do I change the theme or edit my profile?

The theme button in the top bar switches between light and dark.
Your profile (name, date of birth and photo) is at the top of
Settings. It is entirely optional and, like everything else,
stays on your phone.

### How do I ask what data you hold about me?

ReCall 1.1.2 keeps call data on your phone. If you email us for
support, you can ask about that correspondence. See
[your privacy choices](../privacy/#your-choices-and-rights).

If you enabled Caller names in a version with that service, we hold your listing, your
account, any reports you made and your daily lookup count. Email
[visualtales8@gmail.com](mailto:visualtales8@gmail.com) with the
number you listed to see, correct or delete it. We confirm the
number is yours before we act, and reply within 30 days. The
[Caller names privacy policy](../privacy-caller-names/#your-choices-and-rights) lists your
rights where you live.

## Privacy and terms

- [Privacy policy for ReCall 1.1.2](../privacy/)
- [Privacy policy for versions with Caller names](../privacy-caller-names/)
- [Terms of use](../terms/)

## Reporting a security issue

If you believe you have found a security problem, please
email [visualtales8@gmail.com](mailto:visualtales8@gmail.com)
instead of posting publicly. We will reply within a few
business days.
