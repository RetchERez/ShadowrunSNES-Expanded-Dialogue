# Shadowrun: Expanded Dialogue

By RetchERezzed

> A carefully written dialogue expansion for Shadowrun on SNES that preserves the original story, pacing, character voices, and progression

**[Download the latest version](https://github.com/RetchERez/ShadowrunSNES-Expanded-Dialogue/releases/latest)**

Version 1.1

A dialogue expansion for Shadowrun (SNES) supplied in three standalone
configurations. The expansion adds characterful responses where they add
useful personality, context, or story texture, while leaving short vanilla
responses alone when an extension would only add filler.

Heavy Bouncer and the ordinary talking Dog remain completely vanilla. Dog
Spirit is separate and retains its expanded shamanic dialogue.

Gameplay balance, combat, quests, maps, item behavior, shop prices, runner
costs, and keyword acquisition are not intentionally changed.

The Akimi response that quotes 10,000 nuyen is excluded from all three
options. Expanded Dialogue does not overwrite that response or its pointer.

## Target ROM

Name: Shadowrun (USA)  
Format: Clean, unheadered SNES ROM  
Size: 1,048,576 bytes  
CRC32: 3F34DFF0

## Included Options

## Option A: Full Expansion

Expanded_Dialogue_v1_1_Option_A_Full_Expansion.ips

Expands 511 existing responses and adds 88 Ask About answers.

Patched ROM size: 2,097,152 bytes  
Patched ROM CRC32: F6921F33

## Option B: Response Expanded

Expanded_Dialogue_v1_1_Option_B_Response_Only.ips

Expands 511 existing responses without the separate Ask About additions.

Patched ROM size: 2,097,152 bytes  
Patched ROM CRC32: 4B24BE20

## Option C: Ask About Expanded

Expanded_Dialogue_v1_1_Option_C_Ask_About_Only.ips

Adds 88 Ask About answers while leaving existing response pointers unchanged.

Patched ROM size: 2,097,152 bytes  
Patched ROM CRC32: 7BF93E47

## Transcript

Transcript.txt contains the complete final dialogue change list for Option A:
all 511 vanilla responses beside their expanded versions, plus all 88 added
Ask About answers and their topics.

## Installation: Expanded Dialogue Only

1. Back up the original ROM and any save files
2. Open Floating IPS or another standard IPS patcher
3. Choose Apply Patch
4. Select one Expanded Dialogue IPS
5. Select a clean, unheadered USA Shadowrun ROM
6. Save the patched ROM as a new file

Apply only one option. Do not stack Options A, B, and C.

## Using With Shadowrun: Rebalanced 1.0

All three options work with the same standalone Rebalanced v1.0 IPS. No
combined patch or option-specific compatibility patch is required.

1. Begin with a clean, unheadered USA ROM with CRC32 3F34DFF0
2. Apply one Expanded Dialogue v1.1 option
3. Apply Shadowrun_Rebalanced_v1_0.ips to the expanded ROM

Compatibility with the supplied Rebalanced v1.0 patch was verified for all
three exact combinations. The patches have no overlapping IPS writes, and
applying them in either order produces the same final ROM. Rebalanced changes
only balance-related numbers in vanilla text; it does not rewrite surrounding
dialogue.

Final CRC32 values with Rebalanced installed:

Option A: Full Expansion: 25865234  
Option B: Response Expanded: 9830F327  
Option C: Ask About Expanded: A8ED7340

## Final Dialogue Pass

The final pass removes speculative lore, nonexistent-mechanic implications,
over-explicit puzzle hints, and generic filler. Ask About answers were checked
for speaker knowledge and story timing.

Six additional Ask About gaps were filled in this final pass: Wastelands
Manager on Anders and Steelflight, Kitsune on Heal and Shaman, and Dances with
Clams on Shaman and Rat. Three other candidates were deliberately not added
because the game already provides responses for those exact topics: Longhorn
Jack on Mermaids, Pushkin on Raitsov, and Vladimir on Dark Blade.

Expanded text was checked against the game's variable-width font data. No
reachable added word is wider than words already handled by vanilla Shadowrun's
dialogue renderer.

## Implementation

Each option expands the ROM from 1 MiB to 2 MiB. Expanded text uses the
existing game decoder and renderer through a 24-bit pointer loader in expanded
LoROM space. Option A and Option B use extended response IDs. Option A and
Option C include the Ask About lookup additions.

## Compatibility

These patches target the clean, unheadered USA ROM with CRC32 3F34DFF0. They
are compatible with the supplied Shadowrun: Rebalanced v1.0 patch when
installed as described above. Compatibility with other ROM hacks is not
guaranteed.

## Credits

Created by RetchERezzed

Motron Games for inspiration from the expanded Mass Effect dialogue video
series

## Legal

Patch only. You need your own copy of the game; no ROM is included. See [LEGAL.md](LEGAL.md).

\*AI-Directed by Retch
