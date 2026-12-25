---
layout: page
title: "Qxe7#: A King Hunt in the Modern Defense"
date: 2026-12-25 00:00:00-0300
description: Analysis of a blitz game where Black never castles — an open h-file, a missed bishop, and a knight sacrifice that clears the seventh rank for mate
tags: chess
categories: fun
related_posts: false
---

**ftsantana (White, 1695) vs. GESC7 (Black, 1673)**  
Modern Defense (B06) — 3+0 Blitz, chess.com, December 24, 2026  
Result: **1–0** (checkmate on move 31)

The game can be replayed [on chess.com](https://www.chess.com/game/live/190696845964?username=ftsantana)
or on an [interactive Lichess board](https://lichess.org/analysis/pgn/e4_g6_Nf3_Bg7_Bc4_d6_d4_e6_c3_Ne7_Be3_Nd7_Nbd2_b6_Qe2_Bb7_O-O-O_a6_h4_b5_Bb3_a5_h5_a4_Bc2_a3_b3_Ba6_hxg6_fxg6_Ng5_Nf8_Qf3_Qd7_Qf7+_Kd8_Qf3_Ke8_e5_Rb8_Qf7+_Kd8_Qxg7_Rg8_Qf6_h5_Nde4_d5_Nc5_Qc6_Nf7+_Ke8_g4_b4_Rxh5_bxc3_Rh7_Be2_Nd6+_cxd6_Qxe7).
The evaluations quoted below come from short searches with Stockfish 19 in the browser, in pawns from
White's side, so read them as approximate.

---

### Opening: a Hippopotamus without ...h6

```
1. e4    g6
2. Nf3   Bg7
3. Bc4   d6
4. d4    e6
5. c3    Ne7
6. Be3   Nd7
7. Nbd2  b6
8. Qe2   Bb7
9. O-O-O a6
```

Black answers 1. e4 with the **Modern Defense** and builds the setup known as the **Hippopotamus**:
both bishops fianchettoed, knights on d7 and e7, and a row of small pawn moves on the third rank. White
takes the centre, develops every minor piece and castles queenside.

One piece of the usual Hippo is missing: Black has not played ...h6. The g5 square is therefore
available to a white knight, and that detail decides the game.

---

### Opposite plans: h-pawn against a-pawn

```
10. h4   b5
11. Bb3  a5
12. h5   a4
13. Bc2  a3
14. b3   Ba6
```

White pushes the h-pawn while Black gains space on the queenside with tempo on the bishop. But after
**14. b3** the queenside is closed: the a3-pawn cramps the white king without opening a file towards it.
On the other wing the h-file is about to open, and Black's king is still on e8. The engine already
prefers White by about +3.

---

### The turning point: 15...fxg6

```
15. hxg6 fxg6
```

<div class="row justify-content-sm-center">
    <div class="col-sm-7 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/chess_modern_defense/15_fxg6.png" title="Position after 15...fxg6" alt="Chess diagram: position after 15...fxg6, with an arrow from f3 to g5" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Position after 15...fxg6. White to play: the knight heads for g5.
</div>

Recapturing with the f-pawn is the decisive mistake. It removes the pawn that protected e6 and opens
the seventh rank next to the king. With 15...Nxg6 the evaluation stays around +3.5; after 15...fxg6 it
jumps to about +7.

```
16. Ng5  Nf8
17. Qf3  Qd7
18. Qf7+ Kd8
```

**16. Ng5** hits the undefended e6-pawn, and 16...Nf8 is the natural way to cover it. Then **17. Qf3**
threatens to land on f7, where the queen is protected by the knight and the king cannot take it. After
**18. Qf7+** Black has to give up castling for good.

---

### A free bishop, declined and then accepted

<div class="row justify-content-sm-center">
    <div class="col-sm-7 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/chess_modern_defense/18_Kd8.png" title="Position after 18...Kd8" alt="Chess diagram: position after 18...Kd8, with an arrow from f7 to g7" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Position after 18...Kd8. The bishop on g7 has no defender.
</div>

```
19. Qf3  Ke8
20. e5   Rb8
21. Qf7+ Kd8
22. Qxg7 Rg8
```

White has a simple win here: **19. Qxg7** takes a bishop that nothing defends, and 19...Rg8 is met
by 20. Qf7. Instead, the queen went back with **19. Qf3**, and the evaluation dropped from about +9 to +3.6.

Black could have used the reprieve to walk away with 19...Kc8. After **19...Ke8** the position is
exactly the one from two moves earlier, so 20. Qf7+ was available again. White inserted **20. e5**,
which allowed one more defence: 20...Nd5 opens the seventh rank for the queen on d7, which then
guards both f7 and g7. Black played 20...Rb8, and this time White took the bishop.

---

### The knights move in

```
23. Qf6  h5
24. Nde4 d5
25. Nc5  Qc6
26. Nf7+ Ke8
```

With an extra piece, White keeps the queens on. **23. Qf6** pins the e7-knight to the king, and the
d2-knight, which had been waiting since move 7, travels via e4 to c5 with an attack on the queen.
After **26. Nf7+** both knights, the queen and the e5-pawn surround the black king, whose own pieces
take away most of its squares.

<div class="row justify-content-sm-center">
    <div class="col-sm-7 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/chess_modern_defense/26_Ke8.png" title="Position after 26...Ke8" alt="Chess diagram: position after 26...Ke8, White to play" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Position after 26...Ke8. What is the fastest way to win?
</div>

The strongest move was the quiet **27. Bg5!**. It protects e7 through the queen, so the threat is
simply 28. Qxe7#. The engine's best answer, 27...Qd7, already gives up the queen for a knight.

---

### The rook invasion: 29. Rh7

```
27. g4   b4
28. Rxh5 bxc3
29. Rh7  Be2
```

White chose a different route to e7, through the h-file. **27. g4** undermines the h5-pawn, and
**28. Rxh5** collects it: after 28...gxh5 the reply 29. Bg5 is again winning. Then comes **29. Rh7**.

<div class="row justify-content-sm-center">
    <div class="col-sm-7 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/chess_modern_defense/29_Rh7.png" title="Position after 29. Rh7" alt="Chess diagram: position after 29. Rh7. Green arrows show Nd6 and Qxe7; a red arrow shows ...Nxh7" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Position after 29. Rh7. Green: White's threat, Nd6+ followed by Qxe7#. Red: Black's best defence.
</div>

The rook looks along the seventh rank towards e7, but its own knight on f7 is in the way. If that knight
leaves with check, the queen on e7 will be protected and it will be mate.

The rook can be captured, though, and **29...Nxh7** was the best defence. It also attacks the queen;
White stays clearly better after 30. Qh4 (about +5.5), but there is no mate and the game goes on. Instead
Black attacked the other rook with **29...Be2**, and now the finish is forced.

---

### Checkmate: 31. Qxe7#

```
30. Nd6+! cxd6
31. Qxe7#
```

**30. Nd6+!** sacrifices the knight to clear the seventh rank. Each of Black's three legal replies loses:

- 30...cxd6 31. Qxe7#, as in the game;
- 30...Kd8 31. Qxe7#, the same mate one square to the side;
- 30...Qxd6 31. exd6 gives up the queen and only delays mate by a few moves.

<div class="row justify-content-sm-center">
    <div class="col-sm-7 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/chess_modern_defense/31_Qxe7_mate.png" title="Final position after 31. Qxe7#" alt="Chess diagram: final position, checkmate with the queen on e7 protected by the rook on h7" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Final position after 31. Qxe7#. The rook on h7 protects the queen across the cleared seventh rank.
</div>

White finished with 1:16 on the clock against 1:37 for Black.

---

### Themes and lessons

| Theme | Moves |
|---|---|
| Opening the h-file against an uncastled king | 10–15. h4, h5, hxg6 |
| Recapturing with the wrong piece | 15...fxg6 |
| Loose piece: check what the queen attacks after each check | 19. Qxg7 (missed), 22. Qxg7 |
| Pinning the defender of the king | 23. Qf6 |
| Line clearance with check | 30. Nd6+! |

The game was not a clean one: White missed the bishop once and passed over 27. Bg5, and Black had a last
defence on move 29. But all of the tactics grow from the same two features, the **open seventh rank**
left by 15...fxg6 and the **king that never left the centre**.

---

### Full PGN

```
[Event "Live Chess"]
[Site "Chess.com"]
[Date "2026.12.24"]
[White "ftsantana"]
[Black "GESC7"]
[Result "1-0"]
[WhiteElo "1695"]
[BlackElo "1673"]
[TimeControl "180"]
[ECO "B06"]

1. e4 g6 2. Nf3 Bg7 3. Bc4 d6 4. d4 e6 5. c3 Ne7 6. Be3 Nd7
7. Nbd2 b6 8. Qe2 Bb7 9. O-O-O a6 10. h4 b5 11. Bb3 a5 12. h5 a4
13. Bc2 a3 14. b3 Ba6 15. hxg6 fxg6 16. Ng5 Nf8 17. Qf3 Qd7
18. Qf7+ Kd8 19. Qf3 Ke8 20. e5 Rb8 21. Qf7+ Kd8 22. Qxg7 Rg8
23. Qf6 h5 24. Nde4 d5 25. Nc5 Qc6 26. Nf7+ Ke8 27. g4 b4
28. Rxh5 bxc3 29. Rh7 Be2 30. Nd6+ cxd6 31. Qxe7# 1-0
```
