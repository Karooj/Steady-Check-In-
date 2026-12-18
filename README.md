# Daily Check-In: A Private Mental Health Journal with Streaks
**Try it:** [https://karooj.github.io/Steady-Check-In-/](https://karooj.github.io/Steady-Check-In-/)

A web app for a quick daily mood check-in with a positive quote and a streak counter, built to keep a mental health habit going the same way streaks kept me going with steps and the gym. Everything stays private on my own device.

## 1. About Me

I'm Karo, a Computer Information Systems student at Lehman College. I stay motivated by streaks. When I was hitting 10k steps and going to the gym every day, not wanting to break the streak kept me going. I have never had anything like that for my mental health.

**A moment the problem happened:** During the college application process, I did not get into my dream program, which I had been working toward since the moment I stepped into high school. It was years of work. The application needed 5 recommendation letters and 3 personal essays, and I earned my CNA (certified nursing assistant) license in my sophomore year to make my application stronger. When I did not get in, I was devastated. I lost a lot of confidence in myself, and it felt like the end of the world and like I was not good enough. I bottled up my emotions and sometimes took them out on my loved ones, which was unfair to them and unhealthy for me. Looking back, I wish I had a simple daily way to check in with myself and a reminder that it was not the end of the world.

**What it costs me:** My confidence took a hit, I put stress on the people I love, and I handled a hard moment worse than I wanted to.

## 2. Problem Statement

When I feel low or unmotivated, such as after a big disappointment, I struggle to process my feelings in a healthy way, which costs me my confidence and sometimes affects the people close to me. This happens because I don't have a simple daily habit for checking in with myself, and the things I have tried did not stick. Right now I use a physical journal, but I have lost it, and once someone went through it without my consent. I want something quick, private, and motivating that I would actually keep up with.

**I'll know this is solved when…** I can check in with my mood in under a minute every day, I see a streak that makes me want to come back the next day, and I feel safe that nobody else can read what I put in.

## 3. Existing Solutions

| Solution | What it does well | Why it falls short for me |
|---|---|---|
| Physical journal | Personal and free | I have lost it, and someone once read it without my consent, so it is not private or reliable |
| Social media quotes (TikTok and similar) | Quick pick-me-ups | Feels inauthentic and influencer-driven, and it has no daily check-in or habit |
| Fitness streaks (steps, gym) | A streak kept me motivated every day | They only cover fitness, with nothing like them for my mental health |

None of these combine a quick daily check-in, a streak to keep me coming back, and real privacy.

## 4. Features & Benefits

| Feature | Benefit | Status |
|---|---|---|
| Daily mood check-in (rate how I feel from 1 to 5) | A fast way to check in with myself, under a minute | **MVP** |
| Positive quote shown after each check-in | A small pick-me-up that comes at the end of every check-in | **MVP** |
| Streak counter (current streak and best streak) | Motivation to keep the habit, like my steps and gym streaks | **MVP** |
| Private by default, with data saved only on my device | Nobody else can read it | **MVP** |
| Optional private note each day, saved automatically as I type | A place to put feelings into words instead of bottling them up | **MVP** |
| "Your entries" list showing every past day's mood and note, with delete and a clear-all option | I can look back on past days and stay in control of my own data | **MVP** |

**Later**
- Gratitude note
- Mood history chart
- Daily reminder
- Passcode lock

**Not doing**
- Accounts or logins
- Sharing, social features, or anything with other people
- Medical advice or diagnosis (this is a habit tool, not a substitute for care)
- Storing data on a server

## 5. Tech Stack & Architecture

**Surface:** a web page that works on my phone, with nothing to install.

| Layer | Choice | Why |
|---|---|---|
| Front end | HTML, CSS, and vanilla JavaScript | Simple, works on any phone, and I can explain every line |
| Data | The browser's localStorage | Keeps everything on my device, which solves my privacy problem, and needs no server |
| Quotes | A built-in list of quotes in the code | No outside service or account needed |
| Hosting | GitHub Pages | Free, and gives a link I can open on my phone |

There is no back end on purpose. A server would mean my entries live somewhere else, which is what I wanted to avoid.

### Architecture

```mermaid
flowchart LR
    A[Open the page] --> B[Rate my mood 1-5]
    B --> C[Save today's check-in to localStorage]
    C --> D[Count streak from saved dates]
    D --> E[Show streak and a positive quote]
    E --> F[Optional private note, saved as I type]
```

### How the streak works

- Each check-in is saved with today's date.
- Checking in again on the same day does not add to the streak.
- If the last check-in was yesterday, the streak goes up by 1.
- If the last check-in was earlier than yesterday, the streak starts over at 1.
- The best streak is saved so it never goes down.

## 6. Demo

**Screen recording:** a full walk-through of the app on my phone, from picking a mood to saving a private note and seeing the streak and past entries. [Watch the recording](screenshots/demo-walkthrough.mov)

**Checked in with a private note:** the streak counter, a mood, a positive quote, and a note that only shows on my device.

<img src="screenshots/checked-in-with-note.png" alt="Steady app after a check-in, showing a 1 day streak, a positive quote and a private note" width="300">
