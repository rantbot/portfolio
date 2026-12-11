---
title: Experiments, a home for what thoughtbot people build
description: A catalog where thoughtbot people share what they’re trying, each experiment led by the question it’s asking and a date to decide what’s next.
date: 2026-08-24
updated: 2026-12-11
kind: making
question: "Will sharing what we try help all of us go further?"
topics: [team]
series: Tools for my team
meta: Web app
image: /assets/images/experiments/experiments-site.png
image_alt: Illustration of Experiments in use
---

The first thing I built wasn't a tool. It was a place to put tools.

People at thoughtbot were building useful things on their own, and almost none of it traveled. A great prompt stayed in one person's notes. An extension that saved someone an hour a week never reached the person sitting next to them in Slack.

I'd already created [Space Station](/leading/building-the-next-chapter-of-thoughtbot/) to organize work between client engagements, along with an experiment framework to help people turn ideas into tangible work and shared learning. That work needed a home. So I built Experiments, an internal catalog where every experiment gets a card, a page, an install button, and a few honest numbers.

Today it holds 33 experiments, and dozens of people at thoughtbot are using them.

## How it works

It's a plain static site with no framework and no build step. Each experiment is a folder with a short description, a picture, and a download. Adding one means adding a folder, and a GitHub Action does the rest. It lists the folders, publishes the downloads, and announces new versions in our #experiments channel.

The only thing that needs a database is what a static file can't know. Visits, hearts, which version each person is running, and which features get used inside each tool.

## Question first

Experiments used to look like products. Each card led with a name and a pitch, so sharing one felt like shipping something, and that kept people from sharing what they were only trying.

Now every experiment leads with what it's trying to find out. Hub Search asks "Is re-ranking enough to make Hub searchable?" Board Keeper asks "Can a nudge keep our boards honest without noise?" The question is the headline on the card, with the name and a few words about what it is underneath.

Each card also shows its stage. A new one is Exploring. Once three people have tried it, it's In use. When the team comes to rely on it, it graduates to a permanent home. When it has answered its question, it stops, and that's a good outcome too.

## Every experiment has a check-in

Experiments shouldn't run forever. Each one gets a check-in about 90 days out, when its owner decides to keep going, stop, or ask to graduate. In the three weeks before, it shows up under Deciding soon on the homepage, and the weekly post in Slack names whose turn it is.

What it found goes on its page under What we've learned so far, so the next person starts from the answer. Anything left 30 days past a missed check-in stops on its own, and one edit brings it back.

## Sharing should take a minute

Most people will never build a Chrome extension, and the catalog shouldn't need them to. A lot of the best experimenting at thoughtbot happens in passing, a technique someone tried on a client project, and it rarely felt like it counted.

So sharing now takes a title, a link, and a few sentences, either through a short form or by asking Claude. Claude drafts the card and its picture, and takes out anything that names a client or anyone outside thoughtbot, so work from client projects can be shared too. It goes live without waiting on me.

## What I learned

- **Lead with the question.** A card that leads with a name looks finished. A card that leads with a question asks for help answering it.
- **Give every experiment an end date.** A check-in turns "still running" into a decision someone has to make.
- **Ask questions people will answer.** Each card used to ask "Should this become real software?" Almost nobody answered. Replacing it with a simple like got real signal.
- **Count people, not builds.** The first version counted every version anyone had ever run, so one person testing fourteen builds looked like fourteen users. Now it counts the version each person last reported.
- **Close doors you don't need open.** I removed comments. A public form posting to a public endpoint invites spam, and feedback works better as a button into Slack anyway.

The catalog is an experiment too. If the numbers on it are the wrong numbers, I'd rather hear that than work around it.
