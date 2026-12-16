---
layout: privacy
title: Slavki Privacy Policy
description: What the Slavki app stores, what leaves your device, and why.
permalink: /privacy/
updated: 14 December 2026
---

<nav class="toc" aria-label="Contents" markdown="1">
<p class="toc__title">On this page</p>

* toc
{:toc}

</nav>

Slavki is an ebook reader that helps you learn the words you meet while reading. This
policy explains what the app stores, what leaves your device, and why.

## Short version

- Without an account, everything stays on your device, including your books.
- When you're signed in, we keep a private copy of the book files you import, so your
  library is on all your devices. Only your account can download them.
- When you're signed in, your vocabulary and progress sync through our server so
  they're on all your devices.
- When you look up a word or translate a sentence online, that text and its sentence
  are sent to translate it.
- Your reading statistics are counted on your device; only daily totals sync.
- A share code keeps a copy of the shared words on our server for 7 days.
- Anonymous usage statistics are on by default, never include your words or books, and
  can be turned off.
- We don't sell your data and don't show ads.

## What stays on your device

Books you import, your vocabulary, study progress, reading positions, bookmarks and
settings are stored on your device. When you're signed in, a copy of your book files is
also kept on our server (see **Your books in the cloud**). Reminders are scheduled on your device.

Your reading statistics are counted on your device: each reading session (when it
started and ended, active reading time, pages turned) and how often you looked up each
word. Sessions and look-up counts never leave your device; look-up counts older than a
year are merged into monthly totals there.

## Your account

You can use Slavki without an account. If you sign in, we store your **email address**
to send you sign-in links and to identify your account.

You can also sign in with **Apple** or **Google**. Apple or Google confirms who you are
and gives us your email address (with Apple's "Hide My Email", a relay address that
forwards to you). Our sign-in service also keeps what Google includes in the sign-in,
such as your name and a link to your profile picture; the app doesn't use them. We
don't ask Apple for your name. Apple's and Google's own privacy policies cover what
happens on their side.

## Sync

When you're signed in (sync is part of Slavki Plus), the app copies the following to
our server so your other devices get them:

- your vocabulary: words, translations, definitions, the sentences you saved them from;
- folders, sets and study history (answers and review dates);
- the titles, authors, language and chapter names of your books, a fingerprint of each
  book file (to recognise the same book on another device), your reading positions and
  bookmarks (the book files themselves are covered under **Your books in the cloud**);
- short excerpts of the text around your reading positions, bookmarks and saved words,
  so the app can find those places again;
- daily reading totals for each book and device: minutes read, pages turned, number
  of sessions, the longest session and how far into the book you got (not when, or
  what you read);
- your last unfinished Learn session, so you can continue it on another device;
- an identifier for each of your devices;
- your reminders and app settings.

The server is run by Supabase, in the European Union (Ireland). Only your account can
read this data. Reading statistics are never sent to usage statistics (below) or used
for anything but showing them to you.

## Your books in the cloud

When you're signed in, with or without Slavki Plus, the app uploads **the book files you
import** to our server, so the same books are on your other devices and come back if you
sign out and in again. Free accounts keep up to 3 books; Slavki Plus keeps up to 2 GB.
Each file can be up to 100 MB.

For each book we store:

- the original file, as you imported it;
- its fingerprint (a SHA-256 hash), size and format;
- its title, author, language and cover colour, so it can be listed before it is
  downloaded.

The files are stored by Supabase, in the European Union (Ireland), in private storage.
Only your account can download them: each download uses a link that works for 10
minutes. Your files are never shared with other users, even when someone else has the
same book. We don't read, analyse or use the contents of your books; the server checks
only their size.

Books from **Shelves** (below) are not uploaded: your account only notes which ones you
added, with their title and author, so your other devices can list them.

**Removing a book from the cloud.** **Remove from cloud** (on the book's page) or
deleting the book removes its cloud copy. The file is kept for up to 30 days, so it
comes back if you add the same book again, and is then deleted. After that we keep only
the book's fingerprint, title and author, so your other devices don't upload it again.
These are deleted with your account. **Remove download** deletes the file from your
device only.

If your Slavki Plus subscription ends, your files stay in the cloud and can still be
downloaded; new books aren't uploaded while you're over the free limit.

## Word lookups

When you look up a word and it isn't in a dictionary downloaded on your device, the app
sends **the word and the sentence it appears in** to our server. When you translate a
whole sentence, it sends **the sentence**. Our server asks a translation service and
returns the answer. The services are DeepL and Anthropic
(Claude). They receive the text only, not your email or account. Results are saved on
your device so the same lookup isn't sent twice. To prevent abuse and apply the free
limit, our server counts lookups by your IP address and, when you're signed in, by your
account. These counters are deleted after about two days; the server doesn't keep the
words or sentences.

To find idioms and phrasal verbs ("held its breath"), the app also sends **the word you
tapped and its sentence** to our server, which asks Anthropic (Claude). This happens
even when the word itself comes from an offline dictionary, and the answer is saved on
your device. It doesn't happen when lookups are set to **Only offline dictionaries**.

With **Only offline dictionaries**, lookups work without sending anything.

## Purchases

Subscriptions are processed by Apple (App Store) or Google (Google Play); we never see
your payment details. RevenueCat manages subscription status and receives your Slavki
account identifier (not your email) and your purchase history for Slavki.

## Usage statistics

By default, the app sends anonymous usage events to PostHog, such as "a word was saved"
or "a study session finished, 12 words". They contain no words, sentences, book titles
or email, use a random identifier for your installation, and are stored without your
IP address. Turn this off any time in
**Profile → Privacy → Share anonymous usage**; then nothing is sent.

## Crash reports

If the app crashes, a technical report (device model, system version, the error) is
sent to Sentry so we can fix it. Book text, words and your email are removed before
it's sent.

## Sharing vocabulary

When you share a folder or set **as a file**, the app creates a file with those words
and sentences and hands it to the app you choose. We don't receive it.

When you **create a share code** (signed in only), the app uploads a copy of what the
file would contain — the set or folder name, the words, translations, definitions and
the sentences with their book and chapter titles; never your study progress, email or
book files — and keeps it on our server under that code for **7 days**. Anyone who
enters the code while signed in can add a copy. **Stop sharing** deletes the words at
once; after 7 days the code is deleted. To prevent guessing, the server counts wrong
codes per account for an hour; the counters are deleted within a day.

## Free books (Shelves)

Books from Shelves are public-domain titles downloaded from our server. Downloading one
sends nothing about you beyond what any download needs (such as your IP address, to
deliver it); the book is then imported like any other book. When you're signed in, your
account notes that you added it (not a copy of the file; see **Your books in the
cloud**).

## Keeping and deleting data

Delete your account in **Profile → Account → Delete account**. This removes your account
and everything stored on our server for it, including your book files in the cloud,
reading totals and share codes. Records of past purchases are kept by Apple or
Google and RevenueCat as required for billing. Data on your device is removed when you
delete the app.

## Children

Slavki is not directed at children under 13, and we don't knowingly collect their data.

## Your rights

You can ask to see, correct, export or delete your data. Write to vvvskorop@gmail.com.

## Changes

If this policy changes, we'll update this page and its date; significant changes will
be shown in the app.

## Contact

vvvskorop@gmail.com
