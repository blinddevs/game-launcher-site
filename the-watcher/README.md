# The Watcher

A field of six rows and six columns. Something is in it with you, and it is not fast, it is attentive: it keeps a record of which way you move after which, and it walks to the square that record says you will be on next. Collect the beacons, then reach the exit. Move the way it does not expect.

What it is: an evasion game against an opponent that learns your habits, on a six by six field, three lives, three beacons to a field and one more each field after.

- Keys: Arrow keys move one square, Space waits a turn, Enter starts, Escape stops, J turns screen reader mode on and off.
- It moves one square for your one. When it has read you correctly it steps onto where you went; when it guesses wrong it walks to a square you have already left, and that wasted step is the space you buy by varying. From field two it takes a second step every time it reads you.
- It keeps what it learned when it catches you, so the next run on the same field is harder than the last. Your best field is kept in this browser.
- Everything is announced: your square, how many beacons are left, where it is and how far, whether it read your move, and where the exit is once it opens.

Built here for Arvin's collection.

- Source: original, written for this collection.
- Licence: MIT.
- Sounds: generated in the browser with Web Audio (a step tone panned to your column and pitched by your row, a low pulse for how close it is, a chime per beacon, a fall when it catches you, a rising figure on clearing a field). No recorded audio.
- Offline: yes. One file, no external requests.
