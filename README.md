# Verdict

Installers for **Verdict**, an Android app that finds what's worth watching: films and series with their scores from
IMDb, Rotten Tomatoes, Metacritic and TVmaze combined into one verdict, reviews and critics' consensus, top lists,
search in any language, and reading a title from a photo of a poster. In English and Hebrew. By Shmilovitz.

This repository holds only the released installers. Download them from
[Releases](https://github.com/nachum-shmilovitz-66/verdict-releases/releases/latest).

## Install

| Phone | File | How |
|---|---|---|
| Android 7 or later | `Verdict-<version>-arm64.apk` | Open it on the phone and tap Install. If Android asks, allow installing apps from your browser or Files app. |

Check a download against `SHA256SUMS`: `shasum -a 256 -c SHA256SUMS --ignore-missing`.

## Updates

From version 0.1.4 on, Verdict updates itself: once a day it checks this page for a newer version, puts a green dot on
the Settings tab when there is one, and Settings ▸ Updates downloads it and hands it to Android, which asks you to
confirm. Before that, Verdict checks the file's size and GitHub's checksum, that it's Verdict, that it's signed with the
same key as the Verdict you have, and that it's newer. The first time, Android asks whether Verdict may install apps:
allow it once. Versions before 0.1.4 have to be updated by hand from this page.

## Privacy

Looking up films and series needs no account and sends nothing about you: the scores and stories come from public
sources (Wikidata, Wikipedia, TVmaze). Photos you scan are read on the phone and deleted afterwards.

Signing in with Google is optional and only for the list of what you've seen. That list, and the suggestions picked
from it, are kept in a hidden folder in your own Google Drive that only Verdict can open. Verdict has no server and
never sees them. Settings ▸ Account ▸ Delete my data removes them and withdraws Verdict's access.
