# Fool’s Mate

*TryHackMe · Web application security*

Fool’s Mate uses a mate-in-one chess puzzle to show what happens when a rule is enforced only in the browser. The chess position was straightforward. Figuring out where the app rejected the winning move was the interesting part.

## What I tried

I focused on EndgameTrainer, the web app identified during reconnaissance. Black’s king was boxed in behind its own pawns, so moving White’s rook from a1 to a8 would deliver back-rank mate. When I tried the move, the page displayed a Windows-style warning and the board stayed put.

## What worked

I watched the browser’s Network panel while repeating the move. The warning appeared without an HTTP request, which placed the rejection in the browser. Reading the JavaScript explained the behavior. The app simulated the move locally and stopped submission when that simulation detected checkmate.

The room notes show that the backend accepted the legal move and recorded a White win. That difference between the browser and the backend explained the outcome.

## What I learned

- The Network panel helps distinguish a browser-side rejection from a server response. Checking it gave me a concrete place to start reading the code.
- Chess legality and application policy are separate checks. A move can be legal under the rules of chess while violating a rule the application intends to enforce.
- When a rule matters, enforce it on the server using the current server-side state. The browser can provide immediate feedback, and server-side tests should verify that a legal move which violates application policy leaves the board state unchanged.
