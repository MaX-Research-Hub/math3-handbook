---
title: Riepilogo
source: content/G1-topology/02-maps-and-homeomorphisms/summary.md
source_hash: "e2dc1a20"
translator: agent
reviewed_by: ""
---

- Un'applicazione $f \colon X \to Y$ è continua quando la controimmagine di ogni insieme aperto è aperta (@def:tmap-continuous). Questo vale esattamente quando la controimmagine di ogni insieme chiuso è chiusa, quando $f$ è continua in ogni punto e quando la controimmagine di ogni elemento di una base è aperta (@thm:tmap-equivalent-forms). Per gli spazi metrici coincide con la continuità di N3.
- Le applicazioni costanti, l'identità e le composte di applicazioni continue sono continue (@prop:tmap-composition), così come le restrizioni. Le applicazioni che sono continue sugli insiemi di un ricoprimento chiuso finito o di un ricoprimento aperto e che coincidono dove gli insiemi si incontrano si incollano in un'applicazione continua (@thm:tmap-pasting). Basta controllare una sottobase (@prop:tmap-subbasis-test).
- Un omeomorfismo è una biiezione continua con inversa continua, e $X \cong Y$ significa che ne esiste uno (@def:tmap-homeomorphism). L'intervallo $(0, 1)$ è omeomorfo a $\mathbb{R}$, così come la circonferenza senza un punto, per proiezione stereografica (@prop:tmap-stereographic). L'applicazione che avvolge $[0, 1)$ attorno alla circonferenza è una biiezione continua ma non un omeomorfismo (@ex:tmap-wrap). Un'immersione è un omeomorfismo sulla propria immagine (@def:tmap-embedding).
- Le applicazioni aperte mandano insiemi aperti in insiemi aperti, e le applicazioni chiuse mandano insiemi chiusi in insiemi chiusi (@def:tmap-open-map, @def:tmap-closed-map). Una biiezione continua è un omeomorfismo esattamente quando è aperta, ed esattamente quando è chiusa (@prop:tmap-open-bijection). La proiezione del piano su una retta è aperta e non chiusa (@ex:tmap-projection).
- La topologia iniziale delle applicazioni $f_i \colon X \to Y_i$ è quella più grossolana che le rende continue, e un'applicazione verso $X$ è continua quando le sue composte con le $f_i$ lo sono (@thm:tmap-initial-universal). La topologia finale delle applicazioni $g_i \colon X_i \to Y$ è quella più fine, e un'applicazione da $Y$ è continua quando le sue composte con le $g_i$ lo sono (@thm:tmap-final-universal).
- Le applicazioni continue conservano i limiti delle successioni (@prop:tmap-sequential). L'identità dalla retta conumerabile alla retta discreta li conserva e non è continua (@ex:tmap-cocountable).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $X \cong Y$ | gli spazi $X$ e $Y$ sono omeomorfi | @sec:tmap-homeomorphisms |
| $f^{-1}(V)$ | la controimmagine di $V$ tramite $f$, i punti che $f$ manda in $V$ | @sec:tmap-continuity |
