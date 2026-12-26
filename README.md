<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
    <img src="docs/assets/banner-light.svg" alt="MyPodcastListener: podcast notes, the way I would have taken them" width="100%">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20personal%20testing-1d5c4d?style=flat-square" alt="Status: in personal testing">
  <img src="https://img.shields.io/badge/source-YouTube%20playlist-16211d?style=flat-square&logo=youtube&logoColor=white" alt="Source: a YouTube playlist">
  <img src="https://img.shields.io/badge/languages-English%20%2B%20Hindi-16211d?style=flat-square" alt="English and Hindi">
  <img src="https://img.shields.io/badge/this%20repo-the%20idea%2C%20not%20the%20code-1d5c4d?style=flat-square" alt="This repo holds the idea, not the code">
</p>

<p align="center">
  <b>A podcast note-taker that learns what I find worth writing down.</b><br>
  I save a video. It writes the notes I would have written, emails me the best of the week, and feeds my second brain.
</p>

<p align="center">
  <a href="#the-problem">The problem</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#the-emails">The emails</a> ·
  <a href="#the-second-brain">The second brain</a> ·
  <a href="#does-it-work">Does it work?</a>
</p>

> **Want the full code?** [Message me on LinkedIn](https://www.linkedin.com/in/sooraj-ram-4a206a162), more than happy to share it.<br>
> I'd rather teach people than feed bots that copy everything and learn nothing from it.<br>
> So this came through my gateway ([know more about it here](https://github.com/soorajramjs/myopensource)): the idea is open to everyone, the code goes person to person.

## First, I haven't stopped watching podcasts

I still watch the ones I care about. Now I can **focus on those few**, without bothering to make notes as much. For the rest of my list, I read the notes and don't lose what was good in it.

## The problem

I listen to a lot of podcasts on YouTube, and I make notes while I do.

People ask why I bother, when I could just ask AI for a summary. I was never a fan of that. **AI doesn't know what is important to me, or what adds value to me.** It tells me what the podcast was about. My notes hold what I want to remember.

But taking notes that way is slow, and my Watch Later list only grows. Everything I don't get to never reaches my notes at all.

So I wanted a tool that takes notes like me, clears the list, and keeps feeding my second brain.

## What is this

MyPodcastListener learned from podcasts I had already watched, paired with the notes I had written for them. It looked at what I kept and, just as important, at what I left out.

Now I give it a podcast I haven't watched, and it writes the notes in my format.

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/how-it-works-dark.svg">
    <img src="docs/assets/how-it-works-light.svg" alt="Save, read, choose, keep, send. My replies teach it what to choose." width="100%">
  </picture>
</p>

1. **Save.** I add a video to one YouTube playlist. That is the whole interface.
2. **Read.** It goes through the full transcript, not a clip or the description.
3. **Choose.** It keeps what I would have written down and skips the rest.
4. **Keep.** The notes are saved as plain text, named by who spoke and where. The ones I approve join my second brain.
5. **Send.** Every Friday, one short email with only the important points.

## The emails

They go from my own mailbox to my own inbox, so there is no new app to open.

**The Friday email** is one list for the whole week. There is no section for each podcast, only the points that matter, with the source in brackets. It leans towards numbers, how someone built their business, and examples from their company. If nothing is new, no email comes.

**The teaching email** comes every day for the first two weeks. It has one podcast with every note numbered. I reply in plain words:

```
Boring 4, 9. More on 12. Missed: how they priced it.
```

The next email starts with the answers, and what it changed because of my reply.

## The second brain

My second brain is a folder of notes I have written on books, reports and podcasts. I go back to it when I'm thinking through an idea or writing something.

It is only useful if I trust what is inside. So a note from this tool waits outside until I say it can come in, without the points I found boring. After that it can be searched like anything I wrote myself.

That is the real goal. The email is for this week, and the second brain is for the day I need that one number or example again.

## What you get

| | |
|---|---|
| **Notes that sound like mine** | Short, plain points in my own format. No headings, no "key takeaways" |
| **One email a week** | The best points across all the week's podcasts, not one long summary for each |
| **Teach it by replying** | No app and no settings page. An email reply is enough |
| **No repeats** | A video is done once, even if it stays in the playlist |
| **It knows what I've noted before** | Points already in my older notes are left out |
| **English and Hindi** | Hindi podcasts come back as English notes. This is the newest part, and the least tested |
| **A second brain that grows** | Approved notes join everything else I've written, and nothing gets in without my yes |

## Does it work?

I hid three podcasts that I had already written notes for, let MyPodcastListener write its own, and compared the two.

- **It touched on 83 of my 88 points (94%).** It caught 71 of them fully.
- **About 4 in 10 of its notes were not in mine.** Some are useful extras and some are noise. That is what the replies are for.

It was a small test on three podcasts, and an AI did the scoring, not me.

## Caveats

- **It reads, it doesn't watch.** Anything shown only on screen, like a chart, is missed.
- **Captions make mistakes.** Names can be misspelt, and numbers are as spoken, not fact-checked.
- **It is tuned to one person.** My notes would be wrong for you. Yours would need your own examples.
- **It is early.** I built it for myself and I'm still testing it.

## What's next

- One place to search everything my podcasts have said on a topic, before a meeting or while writing
- Maybe a small website for it

## About this repo

This is the idea and how it works. The code, the rules it learned and my notes stay private.

If you take notes like this too, I'd love to hear how you do it.
