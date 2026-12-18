---
title: thoughtbot Meetings, a scheduling assistant you copy on an email
description: Copy @Meetings on an email and it finds a time, books it, and makes sure people show up. It only pulls you in when something needs your judgment.
date: 2026-12-18
kind: making
question: "Can an email assistant replace Calendly for a whole company?"
topics: [team]
series: Tools for my team
meta: Email assistant
image: /assets/images/experiments/meetings.png
image_alt: Illustration of thoughtbot Meetings scheduling a call from an email thread
---

Scheduling a call with a client usually means sending a Calendly link and hoping. The link feels a little cold in a friendly email, and a booked time is no promise anyone shows up. I wanted something that works the way you'd work with a good assistant. You copy them on the email, ask in plain words, and get on with your day.

thoughtbot Meetings is that assistant, for everyone at thoughtbot. Copy @Meetings on an email, and it finds a time, books it, and makes sure people show up. It only pulls you in when something needs your judgment.

## How it works

Anyone at thoughtbot can copy meetings@thoughtbot.com on a thread and ask, like "can you find time for Jim and me next week?" It reads the thread from your own Gmail, checks the calendars of everyone at thoughtbot on it, and replies from your account with a few open times and a link to pick another.

When the guest answers with a time, a day, or a shorter length, it books a Google Calendar invite with a Meet link and confirms in the thread. Asking for more times or a different week just works, because it keeps the conversation going the way a person would. Replies go only to the people on the latest message, so nobody gets added back in.

## When it asks you

Guessing is how an assistant loses your trust, so it messages you in Slack instead when

- there's no room in the time someone asked for, and you can pick a time, send the next open times, or handle it yourself
- a booking would land on something already on your calendar, which always waits for your OK
- something is unclear, like who the meeting is for
- a guest replies without @Meetings on the email, so you don't assume it's being handled
- a guest calls it off before anything is booked, and it closes the thread and asks you to follow up directly

If a Slack question sits for 15 minutes, it emails you a backup.

## Getting people to show up

No-shows were the reason I started [Meeting Prep](/making/meeting-prep/), and they shaped this one too.

- A reminder the day before, and another shortly before the call. You can adjust both, and the wording changes depending on whether the guest accepted the invite.
- A nudge if a guest hasn't picked a time after 24 hours.
- A Slack heads-up if a guest declines, or if they're late to the Meet. You decide whether they get a "we're here" note.
- For first meetings, the day-before reminder links to recent thoughtbot work.

## Booking links

There are one-off links that close after someone books, plus an always-on link you share yourself. It never puts the always-on link in an email on its own. The booking page shows end times, lets guests change their time zone, and lets them move or cancel. After booking, guests see a note from you and links to learn about thoughtbot.

## Your settings

When you sign in with Google, it starts from your usual working hours. From there you can change your meeting lengths and hours, your own instructions in plain words, your meeting color, reminders and their wording, how long it holds offered times on your calendar, a profile link and a note guests see after they book, and whether links are on at all. There's also a switch to turn the whole thing off.

You can also message the app in Slack to see what's coming up, get a one-off booking link, or get your always-on link.

## Safe by default

An assistant that reads calendars and email has to be careful about who it works for.

- Only thoughtbot Google accounts can sign in.
- Only a thoughtbot sender can start a thread, so outsiders can't use it to see calendars or book time.
- In Gmail it reads only threads where @Meetings was mentioned.
- Thread details are deleted after 90 days.
- Usage reports for our Experiments catalog send only what happened, under anonymous ids. No guests, times, or message text.

## Under the hood

The scheduler runs as a Supabase function that checks the inbox every minute and handles reminders every few minutes. It uses Claude to read threads and write replies, with the smaller model doing the writing to keep costs down. The pages live on GitHub Pages, and it's listed in thoughtbot's Experiments catalog.

## Still open

- Moving the site to meetings.thoughtbot.com, which is waiting on DNS.
- Holidays. It only knows US holidays, which matters for teammates in Mexico and Brazil.
- Connecting it to our sales tools, which waits on deciding whether Freshsales or Hub should be the record.
- Slack outages. If Slack is down when a booking needs your OK, the email backup still points you to Slack.

What I'm watching is whether people stop reaching for Calendly, and how often it gets the thread right without asking.
