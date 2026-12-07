# Graph Report - personel-takip  (2026-12-07)

## Corpus Check
- 3 files · ~9,527 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 1 file(s) not represented in the graph (top: .webmanifest 1)

## Summary
- 34 nodes · 78 edges · 10 communities (5 shown, 5 thin omitted)
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 4 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `5e20fa94`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- ortak.js
- yoneticiOp
- personelOp
- doPost
- haftaSatiri
- cevap
- dbYukle
- kirlet
- README.md
- sw.js

## God Nodes (most connected - your core abstractions)
1. `yoneticiOp()` - 15 edges
2. `personelOp()` - 14 edges
3. `hata()` - 7 edges
4. `doPost()` - 6 edges
5. `isle()` - 6 edges
6. `kirlet()` - 5 edges
7. `haftaSatiri()` - 5 edges
8. `haftaKontrol()` - 4 edges
9. `gunKontrol()` - 4 edges
10. `saatKontrol()` - 4 edges

## Surprising Connections (you probably didn't know these)
- `doPost()` --calls--> `cevap()`  [EXTRACTED]
  ortak.js → ortak.js  _Bridges community 3 → community 5_
- `doPost()` --calls--> `dbYukle()`  [EXTRACTED]
  ortak.js → ortak.js  _Bridges community 3 → community 6_
- `doPost()` --calls--> `isle()`  [EXTRACTED]
  ortak.js → ortak.js  _Bridges community 3 → community 0_
- `personelOp()` --calls--> `hata()`  [EXTRACTED]
  ortak.js → ortak.js  _Bridges community 1 → community 2_
- `yoneticiOp()` --calls--> `rastgeleKod()`  [EXTRACTED]
  ortak.js → ortak.js  _Bridges community 0 → community 1_

## Import Cycles
- None detected.

## Communities (10 total, 5 thin omitted)

### Community 0 - "ortak.js"
Cohesion: 0.48
Nodes (6): gorunum(), isle(), kimlik(), normKod(), rastgeleKod(), yoneticiKodu()

### Community 1 - "yoneticiOp"
Cohesion: 0.60
Nodes (6): fiyatKontrol(), gunKontrol(), haftaKontrol(), hata(), saatKontrol(), yoneticiOp()

### Community 2 - "personelOp"
Cohesion: 0.40
Nodes (5): kiyafetBul(), metin(), pazartesiOf(), personelOp(), yeniId()

### Community 3 - "doPost"
Cohesion: 0.67
Nodes (3): dbKaydet(), doPost(), googleSimdi()

### Community 4 - "haftaSatiri"
Cohesion: 0.67
Nodes (3): haftaSatiri(), odendiMi(), personelBul()

## Knowledge Gaps
- **5 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `yoneticiOp()` connect `yoneticiOp` to `ortak.js`, `personelOp`, `haftaSatiri`, `kirlet`?**
  _High betweenness centrality (0.062) - this node is a cross-community bridge._
- **Why does `personelOp()` connect `personelOp` to `ortak.js`, `yoneticiOp`, `haftaSatiri`, `kirlet`?**
  _High betweenness centrality (0.052) - this node is a cross-community bridge._
- **Why does `doPost()` connect `doPost` to `ortak.js`, `cevap`, `dbYukle`?**
  _High betweenness centrality (0.009) - this node is a cross-community bridge._