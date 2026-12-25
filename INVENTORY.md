# pursuer: Bedrock to Starling 0.9.3 inventory

Based on a skim of the addon, not a line-by-line read. No Starling API has been checked yet: grep the SDK before relying on any of it.

## Contents
**Babies (health 99999, hitbox 0.8 x 1.0)**
- `aliencat` "My baby pursuer" and `suitdog` "My baby suit". Each model is 1 cube; the look comes from swapping textures.

**Other entities**
- `mr_avoider` (shop), `bar_ted`, `ice_tea` (5 stages), `domain_shrine`
- `baby_computer`, `baby_computer2` (frame-by-frame video with sound)

**Items:** baby remote, spawn eggs.

**Extras:** blood rain particle, blood fog, custom font glyph, Ted and computer sounds, music tracks.

**Behaviour**
- Care: feed, grow (10 levels), shrink, sleep, pick up, rename, ownership.
- Faces: normal, mad, scared, cry, sleep, fight, chop, injured, forever alone.
- Movement: walk, sprint, jump, come, follow, stay, void rescue, zoomies.
- Jobs: chop, mine ores, mine blocks, fetch, guard, kill mobs, attack players, dig a hole.
- Fun: talk, dance, spin, play dead, jokes, quizzes, tag, hide and more.
- Chat: typed commands, replies, argue mode, comfort mode, speech styles.
- Menus: welcome, control, fun, music, shop; 10 languages.

## Phases (one testable .smod each)
1. Mod loads. `aliencat` spawns from its egg and renders.
2. Ownership, pick up, rename, feed, grow/shrink.
3. Come, follow, stay, sleep, void rescue.
4. Faces and sounds.
5. `suitdog`.
6. Remote and control menu (English first).
7. Chat commands and replies.
8. Jobs: chop, fetch, mine.
9. Combat: guard, mobs, players.
10. Fun menu and music.
11. Mr Avoider shop.
12. Ted's bar, computers, domain effects.
13. Other 9 languages.

## Check first
- Can a mod read chat messages? Phase 7 depends on it.
- Button menus: Java has no Bedrock forms, so these become custom screens.
- Video playback: 896 frame images may be too heavy on a phone.

## Licence
If it's only for you, no action needed. The music includes other artists' songs, so don't publish the `.smod` with them.

## Differences from Bedrock
To be filled in after each phase.
