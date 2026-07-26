# WeWatch

**Safety without a trail: privacy engineering a community safety app.**

A privacy-first community safety platform, engineered so that a full database breach
yields nothing usable. The precise location and social graph of at-risk users stay
sealed even against an adversary holding a complete dump.

Presented at the DEF CON 34 Crypto and Privacy Village.

---

## The talk

<!-- Once the recording exists, replace the thumbnail below with a link to it. -->
[![Watch the talk](assets/talk-thumbnail.png)](LINK_TO_VIDEO)

*Safety Without a Trail: Privacy Engineering a Community Safety App*
DEF CON 34, Crypto and Privacy Village.

## Slides

<!-- A PDF cannot render inline in Markdown; this links the deck via its cover image. -->
[![View the slide deck](assets/deck-cover.png)](assets/WeWatch_DEFCON34.pdf)

[Download the slides (PDF)](assets/WeWatch_DEFCON34.pdf)

## The thesis, in three screens

Assume the adversary obtains the entire database. A name and phone number are treated
as public; the protected secrets are the precise location and who is connected to whom.

**The public map shows only a fuzzed point.**
![Fuzzed public map](assets/screenshot-fuzzed-map.png)

**The exact location stays sealed, decryptable only with the victim's safeword key.**
![Sealed exact location](assets/screenshot-sealed-location.png)

**A database dump yields only wrapped values.**
