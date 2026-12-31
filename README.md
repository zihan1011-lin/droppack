<div align="center">

<img src="icon.svg" width="88" alt="droppack icon">

<h1>droppack</h1>

**Fill in your release once. Copy it to every distributor.**

English · [中文](README.zh.md)

### [Open droppack](https://zihan1011-lin.github.io/droppack/)

<sub>Works in the browser · Free beta · English and Chinese</sub>

</div>

<img src="docs/form-en.png" alt="The DistroKid form in droppack, ready to copy row by row">

Every distributor asks for the same things in a different order and under different names. droppack asks you once, checks your files and titles, and lays out the answers the way each site wants them. It's for artists who release their own music, including people doing it for the first time.

**Contents:** [How it works](#how-it-works) · [What it asks](#what-it-asks) · [What it checks](#what-it-checks) · [The download](#the-download) · [Distributors](#distributors) · [Privacy](#privacy) · [Questions](#questions) · [About this beta](#about-this-beta)

## How it works

1. **Start with the artist.** Enter your name and, if you have them, your artist pages. droppack remembers them for next time.
2. **Add your songs and cover.** Choose the files or drag them onto the page. Several songs make an EP or album.
3. **Answer one question at a time.** The list on the right shows every step. You can jump to any of them and come back later.
4. **Choose a distributor.** This comes last. If you don't have one, droppack asks what matters to you and suggests one.
5. **Download the pack.** It holds your renamed files, lyrics, credits and forms.
6. **Copy the form.** Open the distributor's site next to droppack and copy it row by row. On a computer, the space bar copies the next row.

To look around first, open droppack and choose **see an example**.

Already have the details in a document? Import a Word (`.docx`), Pages or text file, or paste the text. droppack picks out titles, credits, lyrics and artist links. Check the result, since every document is laid out differently.

## What it asks

| Part | Questions |
| :-- | :-- |
| **Artist** | Artist name, a different name for NetEase and QQ Music if you use one, services, artist pages |
| **Release** | Files, song titles and order, album title, text on the cover, other artists, language and genre, date, rights |
| **Songs** | Lyrics, language, explicit lyrics, original or cover, version, earlier releases, AI, credits, songwriters' real names |
| **Sending** | Distributor, plan, who uploads to NetEase and QQ Music |

Some questions only appear when you need them. If you don't know what something means, use the **i** next to it.

<img src="docs/step-en.png" alt="A question with its explanation open">

## What it checks

**Titles.** Distributors send releases back when a title holds something that belongs in another field. droppack points it out and offers a corrected title. It also moves the name to the right field. You can keep your own version and carry on.

| You type | droppack suggests | Moved to |
| :-- | :-- | :-- |
| `Slow Exit (prod. Kit)` | `Slow Exit` | Producer: Kit |
| `Slow Exit feat. Ann` | `Slow Exit` | Artists: Ann |
| `Slow Exit (Live)` | `Slow Exit` | Version: Live |

It also looks for track numbers, BPM, "type beat", "Official Video", web addresses, emoji, service names and titles that are too general, such as "Track 1".

<img src="docs/title-en.png" alt="Two song titles with suggested corrections">

**Names.** Artist names with extra words in them, one person listed as both main and featured artist, and names with a comma, such as Tyler, the Creator.

**Cover.** It needs to be a square JPG of at least 1000 × 1000. 3000 × 3000 is recommended. droppack can crop and resize it, or make a simple cover from your title and artist name.

**Audio.** MP3 and other compressed files, sample rates under 44.1 kHz, songs under 30 seconds, very quiet files, long silence at the start, and the same recording added twice.

## The download

<img src="docs/ready-en.png" alt="A finished release, ready to download">

Everything goes into one ZIP file:

```text
Artist - Title/
├── Artist - Title (cover).jpg
├── 01 First Song.wav
├── 02 Second Song.wav
├── lyrics/            one text file per song
├── forms/             the answers for each distributor
│   └── other services/
├── stems/             if you added any
├── sheet.html         all forms on one page, with copy buttons
├── songs.csv          song details as a table
├── artists.csv        artist names and links
└── files.txt          original file names and formats
```

For RouteNote, which takes FLAC or MP3, 16-bit and 24-bit WAV files are also saved as FLAC.

## Distributors

| Service | Based on |
| :-- | :-- |
| DistroKid, TuneCore, Amuse, RouteNote | Their public help pages |
| CD Baby, UnitedMasters, Ditto | Their public help pages, which cover only part of the form |
| NetEase Cloud Music | Draft |

All of them were put together in December 2026. You can switch between them at any time without filling anything in again.

**droppack doesn't upload for you.** You copy the details across, add the files and submit the release yourself.

## Privacy

- Songs, covers, lyrics and names stay in your browser. droppack doesn't upload them.
- There is no account and no tracking.
- Your details are saved on this device as you type. Audio and cover files are kept for your most recent releases only.
- Clearing your browser data deletes everything, so download the pack when you finish.

## Questions

**Does it cost anything?**
droppack is free during the beta. Distributors have their own prices.

**Can I use it on a phone?**
Yes, you can fill everything in on a phone. A computer is easier for adding files and copying into a distributor's site.

<img src="docs/phone-en.png" alt="Three steps on a phone">

**Can I stop halfway?**
Yes. Open droppack again in the same browser and choose **continue**.

**I use a different name on NetEase and QQ Music.**
Enter your main name first, then the other one under it. The main name goes to your distributor. The other is used only in the NetEase form.

**Will my release be accepted?**
droppack can't promise that. It catches common reasons for a release being sent back, but each distributor and service makes its own decision.

## About this beta

- The forms haven't been checked against the real upload pages yet, so some names may differ.
- The layout has been tested at 22 window sizes, but not yet on a range of real phones.
- Check everything before you submit.

Something wrong or missing? [Report a problem](https://github.com/zihan1011-lin/droppack/issues). A screenshot of the distributor's form helps a lot. Please hide personal details first.

<br>

<sub>The pictures are a demo, filled in from public information about the album *Pray for Paris* by Westside Gunn. Some answers and titles were changed to show how droppack works. droppack has no connection to the artist or label. The painting is not the album cover. It is Caravaggio's *David with the Head of Goliath*, Kunsthistorisches Museum, Vienna, public domain. droppack is not affiliated with any distributor or streaming service named here, and their names belong to their owners. Fonts: Host Grotesk and Noto Sans SC, [SIL Open Font License](fonts).</sub>

<sub>© 2026 droppack. All rights reserved. droppack is not open source. Please don't modify, resell or upload it elsewhere.</sub>