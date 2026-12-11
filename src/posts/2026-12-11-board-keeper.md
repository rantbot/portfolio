---
title: Board Keeper, a nudge that keeps our project boards honest
description: A weekday check that reads a project’s Trello board, its pull requests, and its Slack channel, then nudges or moves the cards that have fallen behind.
date: 2026-12-11
kind: making
question: "Can a nudge keep our boards honest without noise?"
topics: [team]
series: Tools for my team
meta: Slack and Trello app
image: /assets/images/experiments/board-keeper.png
image_alt: Illustration of a Trello board with Board Keeper’s comments tied to three cards
---

A project board is only useful when it matches what's actually happening. Ours drift. A pull request opens and the card stays in Next. Everything merges and the card sits in review for a week. Someone is stuck and says so in Slack, but the card still says In Progress. Nobody is doing anything wrong. Updating the board is just the step people skip when they're busy doing the work.

Board Keeper takes that step with them. Every weekday morning it reads a project's Trello board, the pull requests in its GitHub repositories, and its Slack channel. When a card looks out of date, it comments on the card and tags the people on it with what should probably happen next. On a board set up for it, it moves the card itself and says why.

## What it notices

Most of it is a handful of plain rules.

- A pull request is open, but the card hasn't moved to review.
- Every pull request has merged, but the card hasn't moved to Ready.
- A pull request was approved a day ago and nobody has merged it.
- A card in review has gone quiet, so it asks the channel for a reviewer.
- A question on a card or a pull request has waited a day with no reply.
- A card in Done still has a pull request that's open.

It also sends whoever opened a pull request with merge conflicts a direct message, so the conflicts don't sit there for days.

The one place it uses Claude is Slack. It reads messages that link a card and decides whether they say something the card doesn't, like work that's blocked, finished, or taken over by someone else. When they do, it comments on the card with a link to the message.

## Rules first

I built it as an automation with fixed rules. They're predictable, cheap, and easy to change, and when one is wrong you can see exactly why. Claude only comes in for the part rules can't do well, which is reading what people wrote.

## Quiet by design

The risk with a tool like this is noise. If it nags, people learn to ignore it, and then it does more harm than good. A lot of what changed after the first version is about saying less.

- It says at most one thing per card, and never the same thing twice in a week.
- When someone replies to it, or moves a card out of review, it backs off for a couple of days.
- A plain "yes" or a 👍 to "Should this move?" is enough. The next run moves the card and says thanks.
- In Slack, every card it lists has Move and Snooze a week buttons, so answering takes one tap.
- Anything you ask it with /boardkeeper is only visible to you.

It also stays inside thoughtbot. Only full members of our Slack can change a board, and it never posts in a channel shared with a client.

## Set up from Slack

Typing /boardkeeper settings in a project's channel opens a short form. Pick the board and repositories, who gets the morning overview, whether it should move cards or tag someone, and how fast it nudges. Pausing it takes one click. You can also just ask it something, like "are my tickets up to date?", and it checks the cards you're on.

## What I'm watching

Whether these nudges keep a board honest without becoming noise, and which cases still need a person.
