---
title: 2026-12-17 infra-interest minutes
description: Infra-interest meeting agendas and minutes template
published: true
date: '2026-12-18T07:48:35.592Z'
tags: []
editor: markdown
dateCreated: '2026-12-14T00:17:07.142Z'
---

---
title: infra-interest agenda 2026-12-17
---

[Collaborative meeting minutes](https://wikijs.pawprintprototyping.org/n/LNP6yBnnLkieUkubzJRJx1vy).

Please help us take notes by joining this document from your laptop.

- Meeting topics: 
  - Federated Protocols (by @potato)

# Attendance

* Host: Rechner
* In-person: NIC, Geo, Nohi, Potato, Nohi
* Online: Gatchi

# Introductions. Name, background, goals or interests for the meeting.

 - Rechner (he/him): CTO @ Pawprint, Infra-wrangler in default life, helping people homelab

# Lesson or demo

## Federated Protocols

*Semi-technical presentation about federated protocols, e.g. SMTP, Matrix, and ActivityPub.*

**Federation**: (it's like email!) - interoperability between different piecese of software, based a common specification.  A cluster of specifications is called a **protocol**.
  - Examples from email: SMTP, POP, IMAP

### Why does it matter?

It matters when we can't talk to eachother.  e.g. if I'm on Gmail and you're on Yahoo, back in the good old days you weren't garanteed to be able to talk between different servers.

The principle of communication is that it should work with no friction.  A common protocol achieves interoperability.

A developer can make software based on a spec and now we live in a world where everyone can email eachother.

### Birdsite (The Siren Song of Platforms)

* There's a popular service formerly known as Twitter, if I have an account on twitter I can browse my feed of memes from other birdsite users.
* But I can only talk to other twitter users on Twitter.
  * Twitter users can't talk to Facebook users
* To solve this problem we need everyone to agree on a common protocol

Enter:

### ActivityPub

* John (Garon) Mastodon (implementation)
  * Many Instances (fosstodon.org, tech.lgbt, furry.engineer)
  * Because all instances talk ActivityPub, users can exchange messages and follow eachother easily
* Other forms of implementation to AP exist, as open protocol itself, many implementers, such @potato or just about anyone can disagree & agree to specific part of the specification. For example, Mastodon is a flavour of ActivityPub server itself, vs. Misskey, vs. Flohmarkt, etc.
* Not all AP server serve the purpose of social media (or communication in general), some servers offers events hosting, products for sales, geolocation coordinates, etc.

#### Moderation at scale is hard

* Common protocol grants the user the ability to disagree and leave the platform without sacrificing those connections
* Unfortunately migrating content isn't specified in the AP spec
  * However, you can at least take your followers with you
* Any federated platform (IRC) can suffer the same issue, where owners change hands and users may need to flee.  Being federated means you can jump ship without totally scuttling your ecosystem (clients, software, process, followers).

#### ActivityPub can do other things too!  Not just social media

### What about people that stay on birdsite?

SOL?

* There's a way!  Remember open source always finds a way.
* Even for places we can't open source, we can build a bridge
  * A bot account can stream content between platforms.
* The healthy internet is supposed to be all about interoperability.

[Basically it's like this](https://xkcd.com/3338/).

# Questions & discussion

* Federated events platforms
  * [Gancio](https://gancio.org/)
  * [Mobilizon]()
*[Good matrix homeserver implementation](https://continuwuity.org/)
* Secure Scuttlebutt Protocol
* What do you think about nostr?
* Teamspeak had permissions???

# Readings & exercises for future meetings

* [Matrix for Discord users](https://joinmatrix.org/guide/matrix-vs-discord/)

