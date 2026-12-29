# Quiet House

A house of eight rows and eight columns, dark, with someone walking it. There is a key somewhere and a door in a corner. Take the key, reach the door.

What it is: a stealth game where the danger is the noise you make. Striding covers two squares and can be heard four squares away; creeping covers one and is only heard by someone right beside you. Whoever is walking the house comes to where it heard you and searches there, so a loud move buys you distance and costs you cover.

- Keys: Arrow keys stride two squares, Shift with an arrow creeps one, Enter starts, Escape stops, J turns screen reader mode on and off.
- Every move is announced: your square, how far the key or the door is and which way, how far the nearest person is and which way, and whether that move was heard. Each of them also has a tone, panned to its column and pitched by how close it is, so the ears can follow the room while you decide.
- Three lives. Being caught puts you back at the door, keeping any key you already have. Each house you clear has one more person walking it, so the difficulty comes from what you have already got through. Best houses cleared is kept in this browser.

Built here for Arvin's collection.

- Source: original, written for this collection.
- Licence: MIT.
- Sounds: generated in the browser with Web Audio (a step tone, a softer creep tone, a low panned tone per person walking that rises as they close, a two-note chime for the key, a three-note figure per house cleared, a fall when caught). No recorded audio.
- Offline: yes. One file, no external requests.
