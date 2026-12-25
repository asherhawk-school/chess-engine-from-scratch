# Chess engine from scratch

**[Play it here](https://asherhawk-school.github.io/chess-engine-from-scratch/)**, on a computer or a phone.

A chess engine built from nothing, one idea at a time. Each idea was tested by playing the version with it against the version without it, and kept only if it clearly won.

On the page you can:

- play any version, from one that moves at random to the strongest
- watch two versions play each other
- see how strong each version is, and what changed
- read every test, including the ideas that failed

The engine is written in Rust, compiled to WebAssembly, and runs in your browser. Since version 19 it judges positions with a small neural network, which learned only from the engine's own games. Version 21 also has a small opening book, made from its own games, so it starts in many different ways. Nothing you do on the page is sent anywhere.

This repository holds the finished page. The ratings come from games against Stockfish, held back to set strengths, at a few hundredths of a second a move. They roughly match the CCRL Blitz rating list for chess programs, not ratings on chess websites. The font is Schibsted Grotesk, under the [Open Font License](font-license.txt).
