# Fool’s Mate

*TryHackMe · Web application security*

Fool’s Mate uses a mate-in-one chess puzzle to show what happens when a rule is enforced only in the browser. The chess position was straightforward. Figuring out where the app rejected the winning move was the interesting part.

## 1. Find the chess app

I started by identifying the services the lab exposed. The notes list SSH on port 22 and HTTP on port 80. I followed the HTTP lead in the browser and found EndgameTrainer, which presented a mate-in-one puzzle with White to move.

## 2. Work out the winning move

| Side | Starting position |
| --- | --- |
| White | Rook on a1, king on g1, pawns on f2, g2, and h2 |
| Black | King on g8, pawns on f7, g7, and h7 |

Black’s own pawns boxed the king in on the back rank. White’s rook could travel from a1 to a8 and give check along that rank. When I tried the move, the page displayed a Windows-style shutdown warning and the board stayed put.

## 3. Trace where the move stopped

I opened the browser’s developer tools with `F12`, switched to **Network**, and retried the move. The warning appeared without a corresponding HTTP request. That gave me a reason to inspect the page’s JavaScript before drawing any conclusions about what the server would accept.

In **Sources**, I found `app.js` and followed how it handled a move. The browser created a temporary copy of the current board, tried the move on that copy, and checked whether the result was checkmate. On checkmate it displayed the warning and stopped processing before submission. That matched what I saw in the Network panel.

## 4. Confirm the outcome

The notes record that the backend accepted the legal move, returned a checkmate status, and recorded White as the winner. That result established a separate fact from the Network check. The Network panel showed where the original attempt stopped, and the backend result showed that the same restriction was absent at the server.

## What I learned

- The Network panel helps distinguish a browser-side rejection from a server response. Checking it gave me a concrete place to start reading the code.
- Chess legality and application policy are separate checks. A move can be legal under the rules of chess while violating a rule the application intends to enforce.
- When a rule matters, enforce it on the server using the current server-side state. The browser can provide immediate feedback, and server-side tests should verify that a legal move which violates application policy leaves the board state unchanged.
