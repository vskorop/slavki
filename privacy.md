---
title: Slavki Privacy Policy
permalink: /privacy/
---

<!--
Source of https://vskorop.github.io/slavki/privacy/ (TD-052).
Before publishing:
- replace the two [placeholders] below;
- PostHog → Project settings → turn on "Discard client IP data" (the policy says
  statistics are stored without the IP address);
- turn on billing_live, or sync runs for every signed-in account, not only Plus.
Publish: copy this file to privacy.md in the public `slavki` repository and enable
GitHub Pages (Settings → Pages → Deploy from branch → main, root). Jekyll uses the
permalink above.
-->

# Slavki Privacy Policy

Effective: 26 November 2026

Slavki is an ebook reader that helps you learn the words you meet while reading. This
policy explains what the app stores, what leaves your device, and why.

## Short version

- Your books stay on your device. We never upload book files.
- Without an account, everything stays on your device.
- When you're signed in, your vocabulary and progress sync through our server so
  they're on all your devices.
- When you look up a word or translate a sentence online, that text and its sentence
  are sent to translate it.
- Anonymous usage statistics are on by default, never include your words or books, and
  can be turned off.
- We don't sell your data and don't show ads.

## What stays on your device

Books you import, your vocabulary, study progress, reading positions, bookmarks and
settings are stored on your device. Reminders are scheduled on your device.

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
  bookmarks (not the book files);
- short excerpts of the text around your reading positions, bookmarks and saved words,
  so the app can find those places again;
- an identifier for each of your devices;
- your reminders and app settings.

The server is run by Supabase ([region placeholder]). Only your account can read this
data.

## Word lookups

When you look up a word and it isn't in a dictionary downloaded on your device, the app
sends **the word and the sentence it appears in** to our server. When you translate a
whole sentence, it sends **the sentence**. Our server, which asks a
translation service and returns the answer. The services are DeepL and Anthropic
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

When you share a folder or set, the app creates a file with those words and sentences
and hands it to the app you choose. We don't receive it.

## Keeping and deleting data

Delete your account in **Profile → Account → Delete account**. This removes your account
and everything synced to our server. Records of past purchases are kept by Apple or
Google and RevenueCat as required for billing. Data on your device is removed when you
delete the app.

## Children

Slavki is not directed at children under 13, and we don't knowingly collect their data.

## Your rights

You can ask to see, correct, export or delete your data. Write to [contact email].

## Changes

If this policy changes, we'll update this page and its date; significant changes will
be shown in the app.

## Contact

[contact email]
