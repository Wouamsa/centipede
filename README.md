# 🐛 Centipède

A free, standalone browser snake game where you play as a growing centipede eating insects. No server, no install, no dependencies — open and play.

![Game Preview](preview.png)

## 🎮 Play

Open `centipede.html` in any modern browser. That's it.

▶ [**Live Demo**](https://wouam.fr/centipede.html) *(if you have a hosted version)*

---

## 🕹️ How to Play

| Control | Action |
|--------|--------|
| `↑` `↓` `←` `→` | Move the centipede |
| `Z` `Q` `S` `D` | Alternative (AZERTY) |
| On-screen pad | Mobile / touch |

- Guide the centipede to eat insects
- Each insect eaten adds one body segment
- Avoid running into yourself — game over!
- Score **100+** to enter the Hall of Fame with a nickname

### Scoring

| Target | Points |
|--------|--------|
| Regular insect | +10 pts × speed level |
| VIP insect ⭐ | +50 pts × speed level |

Speed increases every 8 insects eaten (up to level 10).

---

## ✨ Features

- Pure HTML5 Canvas — zero dependencies
- 5 insect species drawn procedurally: fly, ladybug, butterfly, beetle, ant
- Animated centipede with segmented body, legs, antennae and eyes
- Earthy garden background (textured soil, grass, pebbles)
- Hall of Fame — top 5, stored in `localStorage`
- Nickname / pseudo entry for high scores
- Scrolling HOF ticker bar
- Mobile-friendly with on-screen directional pad
- Sound effects via Web Audio API

---

## 🗂️ Files

```
centipede.html   ← single file, everything included
README.md
```

All scores are saved locally in the browser via `localStorage`. No backend required.

---

## 🔧 Integrate with a PHP backend (optional)

To share leaderboards across all players on a server:

1. Create a `scores.php` endpoint handling:
   - `POST {score, wagons, pseudo}` → insert score
   - `GET ?action=hof` → return top 10 as JSON `[{pseudo, score, wagons, played_at}]`

2. In `centipede.html`, replace `saveScore()` and `loadTicker()` with `fetch()` calls to your endpoint.

Example SQL table:
```sql
CREATE TABLE centipede_scores (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  score      INT         NOT NULL DEFAULT 0,
  wagons     INT         NOT NULL DEFAULT 0,
  pseudo     VARCHAR(12) DEFAULT NULL,
  ip_address VARCHAR(45),
  played_at  DATETIME    DEFAULT NOW()
);
```

---

## 📄 License

MIT — free to use, modify and redistribute.
