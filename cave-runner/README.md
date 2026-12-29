# Cave Runner

Three tunnels, and you run down one of them. A rock comes at you through one tunnel: its tone rises as it gets closer, and it is panned to the tunnel it is in. Move out of its way before it arrives.

What it is: an endless run through three tunnels with rocks you hear coming, three shields, and a best distance to beat.

- Keys: Left and Right change tunnel, Enter starts, Escape stops.
- Three shields. A rock that hits takes one. The further you run the faster and more often they come, so the run gets harder because of how far you have got, not because a round counter went up.
- Your best distance is kept in this browser, so a lost run is a reason to press Enter again.
- Every ten seconds it tells you your distance, your shields and which tunnel you are in, without interrupting the run.

Built here for Arvin's collection.

- Source: original, written for this collection.
- Licence: MIT.
- On a phone: the button row works, but this one is faster than a tap through a screen reader. Rocks arrive every two and a half seconds and the warning shrinks to about one second, so it wants a keyboard past the first stretch.
- Sounds: generated in the browser with Web Audio (a rising sawtooth per rock, panned to its tunnel, a short blip when you change tunnel, a low noise burst on a hit, a falling tone at the end). No recorded audio.
- Offline: yes. One file, no external requests.
