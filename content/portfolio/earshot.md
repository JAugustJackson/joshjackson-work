---
title: "Earshot: a park, not a feed"
navTitle: Earshot
subtitle: A proximity-voice social world, built in about a month by directing AI agents. Live in early beta at earshot.quest.
order: 1
featured: true
draft: false
card:
  image: /images/portfolio/earshot/card.png
  imageAlt: Earshot wordmark over a dusk landscape with ruins, a crashed jet, and people gathered at a table
  summary: A quiet multiplayer world where you only hear the people near you. Built in a month of evenings for $90.
chips: [Product design, Sound design, Agentic development]
meta:
  role: Creator, product designer, art director, sound designer, producer
  timeline: About a month of evenings, November 2026, and still going
  stack: Three.js, TypeScript, WebRTC, Supabase, Vercel; built with Claude (Fable 5.2 and Opus 5.5), with music from Suno and sound from Envato
  team: Me, plus my brother (ideas, and live demos when I can't be there) and my wife (her Suno account and a good ear)
  outcome: Early beta. Live at earshot.quest, and still being built.
live:
  label: earshot.quest
  href: https://earshot.quest
---

Earshot is a quiet, low-poly world you explore in your browser, where you only hear the people near you. Walk up to someone and their voice fades in; walk away and it fades out. It's my attempt at the thing video calls never managed: running into people.

![Earshot wordmark beside a low-poly dusk landscape with ruins, a crashed jet, and four people at a table](/images/portfolio/earshot/01-share.webp "Meet people by wandering into the same place.")

I built it in about a month, mostly by directing AI agents. It has proximity voice, Google sign-in, nine distinct areas with their own music and ambience, and it works on phones. The tools cost $90. More interesting than the cost is what it's turning into: a different kind of social space, where nothing is a feed and everything is a place.

## Where this started

The idea is older than Earshot. Back in the AIM days, when chat lived in small windows, I imagined one that showed only a little patch of a world, like the original Legend of Zelda on the NES. You'd wander until other people came into view, and the only way to talk was in word bubbles. They were on your screen or they weren't.

I never built it, but the itch never went away, and video calls made it worse. One person talks, everyone else waits, and the side conversations that make a room feel alive never happen. At a real dinner party you drift between conversations. Online, you get a grid of faces and a mute button.

Then a limited promotion gave me access to Fable 5.2, and I saw a chance to scale that old idea way up. The small window became a whole world, seen from above like XCOM, with ruins, caves, a crashed ship and little sub-areas you step into, the way Zelda handles houses and dungeons. The word bubbles became voices that fade with distance.

The goal never changed: short, unrecorded conversations with whoever happens to be near you. Chat-room spontaneity, without the keyboard warriors. I wrote the brief, including my one-line privacy principle, "it's a dinner party, not the Illuminati," and let it run overnight.

## What Earshot actually is

You arrive at the Long Table, a long table under a string of bunting in the middle of a meadow. You pick a name, a colour, a hat or a hood, and you're in. Everyone else is a small figure somewhere on the map. When you get within earshot, you hear them.

![The Long Table in a low-poly meadow, one avatar by the campfire, controls in the corner](/images/portfolio/earshot/02-long-table.webp "The Long Table, where you arrive. Ten people here can hold three separate conversations.")

![The Earshot start screen, choosing a name, colour, hat, and cloak](/images/portfolio/earshot/03-arrival.webp "You pick a name, a colour, and a hat. Then you walk in.")

That one rule does most of the work. Ten people at the Long Table can hold three separate conversations, the way a real party does. Two people can wander off to the ruins to talk privately. A stranger can drift close, listen for a moment, and either join in or keep walking.

Around the table, the world is built to be wandered:

- **Nine areas,** each with its own music and ambience: the meadow, the deep woods, a fairy village, a crashed UFO, old ruins, a jungle temple, the coast, a wrecked ship and the caves
- **Indoor spaces** you step into, like the caves and the ship, Zelda-style
- **Text chat** for people without a microphone, shown as speech bubbles
- **A map** with addresses like 393, -102, so "meet me at the temple" is a link
- **Invite links that find you:** a friend who opens one arrives next to you, wherever you've wandered
- **Sign in with Google** to keep your avatar and come back where you left off; guests can still walk in

It's an early beta. The world holds about 80 people at once, and that limit is a feature I plan to lean on: when the park is full, it's full.

## A month, out loud

- **Night one:** Fable built the first playable version overnight from my brief: the world, movement, proximity voice and the Long Table. I woke up and walked around in it.
- **Session two:** the first real test with a friend exposed a classic bug: he could hear but couldn't be heard. That led to an audio settings panel, microphone selection and chat bubbles.
- **Session three:** accounts and scale. Google sign-in, saved avatars, regional networking so the world could hold 80 people, a bug-report button, a waitlist for when it's full, a privacy policy and terms, and a logo I generated and refined in Higgsfield.
- **Session four:** a bigger map with nine distinct areas, and a full sound pass: area music, ambience and footsteps.
- **Then the credits ran out.** Everything since has been me and Claude Opus, no Fable: phone layouts, a fix for iPhone's wider system font, returning players appearing where they left off, invite links that follow you, and the move to its own domain.

In between, I sent the link around to friends and family. Their reactions decided what came next.

## The sound of the place

In a world built on listening, audio isn't polish. It's the product. So I spent more time on sound than on anything else.

The first music pass came back melancholy, and the world needed to feel hopeful. I rewrote the direction around warm, cinematic, ancient instruments, and generated about twenty tracks in Suno: two per area plus a title theme. Suno kept adding drum kits and electronic beats, so I built an exclude list (drum kit, 808, EDM, quantized, sidechain and a dozen more) until every track breathed instead of pulsed.

Ambience came from Envato: a different bed of sound for every area, from the fairy village's chimes to the surf at the coast, plus a night version of the deep woods. Each loop was trimmed and crossfaded so it never audibly restarts, and levelled so no area is louder than another.

![Hollow Cave, a low-poly cavern with a glowing pool, crystals, and one avatar](/images/portfolio/earshot/04-cave.webp "Hollow Cave. Each area has its own music, and a bed of ambience that never audibly restarts.")

Two details I'm proud of:

- **Footsteps that match the feet.** I uploaded walking recordings on grass, leaves, sand, gravel, stone, wood, metal and snow. Rather than looping them, each recording was sliced into single steps, and the game plays one every time an avatar's foot lands. The pace always matches the animation, and each surface sounds like itself.
- **Bass that survives low volume.** When I turned the music down, it started to sound thin and oddly fast. That's a known quirk of hearing: our ears lose bass faster than treble as volume drops. Earshot now adds back a little low end as you turn it down, using the standard equal-loudness curves (ISO 226). Nobody will notice it, which is the point.

The mixer has separate controls for overall volume, voices, music and the world, plus a "focus on voices" switch that ducks everything else when you want to talk.

## How it was built

I didn't write the code. I wrote the brief, made the product calls, tested everything, and directed AI agents to build it.

The heavy lifting happened in four sessions with Fable 5.2, which ran as a team of sub-agents working in parallel. It worked overnight and committed its progress as it went, so a crash never cost a night's work. When the promotional credits ran out, I switched to Claude Opus 5.5 for everything since: smaller, careful fixes that I describe, review and test on my own phone.

![The Overgrown Temple, a stepped pyramid in a low-poly jungle, with an avatar at the door](/images/portfolio/earshot/05-temple.webp "The Overgrown Temple. One of nine places you can walk off to when the table gets loud.")

The parts:

- **The world:** Three.js and TypeScript, built into a single page that loads fast
- **Voice:** WebRTC, connecting players directly to each other, so no audio passes through a server
- **Presence:** Supabase Realtime. The map is split into regions, and you only exchange position updates with the regions around you, which is how one free-tier project holds 80 people
- **Accounts:** Google sign-in through Supabase, which stores avatars, settings and where you last stood
- **Hosting:** Vercel, with privacy-friendly analytics

My job was the one AI couldn't do: deciding what it should feel like. Which areas, which mood, what a wrong note sounded like, when a fix was right. I tested on desktop, an iPhone and a friend's computer, and kept a running list of what to change next.

## Where it's going

The goal is simple to say and hard to do: real human connection online, with many ways in. Think of a park, not a feed. Nothing is ranked, nothing is permanent, and the best moments happen because you were there.

The next features are small mechanics that let people invent their own fun, the way they do in a real park. The app supplies objects; people make the rules.

1. **Friends and circles.** Friends only when both people agree, so there are no followers and no imbalance. Everyone gets one free circle of 13, which is two teams of six plus a ref. A circle's members show in its colour on the map.
2. **Notes, letters and a postbox.** Leave a note at the temple for your circle. Write a letter that waits for a friend's next visit. Guestbooks at landmarks hold slow, asynchronous conversations.
3. **Pockets and finds.** Five pocket slots, and things to find around the map: pinecones, shells, shiny stones. Drop them for friends to make scavenger hunts. Finds will also include simple tools, like a coin to flip or dice everyone nearby can see, released one at a time so I can see which ones people actually use. Silent ghosts, fairies and aliens drift around and occasionally drop something, if you follow them.

Further out, a town notice board and public event calendar will let people say "I'll be at the amphitheater at 8pm to talk about X." Profiles will show standing earned from what you've done there, never from followers.

The business model is deliberately patient. The beta is free while I find out whether people come back. Paid features come only when their users can cover their cost: private themed spaces reached through a portal in the old ruins, a theater with a front-row view for talks and shows, and, if it takes off, event tents that companies rent for a convention week.

## What a studio would have charged

As with [Redacted](/portfolio/redacted), here's a rough sense of what this would cost to commission. These are rough agency ranges for a multiplayer 3D web app of this scope, not quotes.

| Line item | Low | High |
| --- | --- | --- |
| Product and UX design | $15,000 | $35,000 |
| 3D world, landmarks and avatars | $20,000 | $60,000 |
| Real-time networking and proximity voice | $25,000 | $60,000 |
| Accounts, backend and hosting setup | $8,000 | $20,000 |
| Front end and phone layouts | $10,000 | $25,000 |
| Original score, about 20 tracks | $10,000 | $40,000 |
| Sound design and licensed ambience | $3,000 | $10,000 |
| Logo and brand | $3,000 | $10,000 |
| Testing | $5,000 | $15,000 |
| Project management | $8,000 | $20,000 |
| **Total** | **$107,000** | **$295,000** |

## What it actually cost

| Item | Cost |
| --- | --- |
| Claude, including Fable usage beyond the promotion | $65 |
| Suno (my wife's existing account) | $0 |
| Envato sound effects and ambience | $0 |
| Higgsfield credits for the logo | $0 |
| earshot.quest domain, two years | $25 |
| Hosting, database and analytics (free tiers) | $0 |
| **Total** | **$90** |

Those $0 lines aren't free tools. Suno, Envato and Higgsfield are annual subscriptions we already pay for other work (Higgsfield alone runs about $800 a year), so the table counts only what Earshot added on top.

The same caveats as [Redacted](/portfolio/redacted) apply. AI replaced specialists, not the work: the taste, testing and decisions were still mine. A studio would deliver something more robust, and it hasn't yet been tested with a full world of 80 strangers. Replacement cost isn't market value.

## What I learned

**Sound is the interface.** In most apps audio is a finishing touch. Here it's how you find people, so every audio decision was a product decision.

**Real people find the real bugs.** The first friend who couldn't be heard, and the iPhone that rendered the start screen off-centre, taught me more than any spec. I shipped early to people I knew so their reactions could steer it.

**Big ideas need a parking lot.** Every session sparked ideas: theaters, event tents, a richer graphics mode for powerful devices. I captured them all on a shared whiteboard, then went back to the next small thing. That habit is what keeps a one-person product moving.

**Directing AI is a design skill.** The agents could build almost anything I could describe clearly. The hard part, and the part I'm good at, was knowing what to describe, and recognizing when the result was right.

It's live at [earshot.quest](https://earshot.quest). The beta is open. Walk until you hear someone.
