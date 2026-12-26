---
title: Stabilità strutturale
source: content/N10-dynamical-systems/04-structural-stability/index.md
source_hash: "5f8e60d6"
translator: agent
reviewed_by: ""
---

Il sistema $x' = 1 - x^2$, $y' = xy$ ha due punti di sella, in $(-1, 0)$ e $(1, 0)$, e il segmento che li congiunge è un'orbita che esce da una sella ed entra nell'altra. Aggiungi una costante $\varepsilon$ alla seconda equazione, come nella @fig:sst-opening. Per ogni $\varepsilon \ne 0$, per piccola che sia, l'orbita che esce dalla prima sella a metà strada manca l'altra separatrice di $\pi\varepsilon$. Il ritratto è cambiato, e le orbite che terminavano sopra la seconda sella ora terminano sotto. Un modello con un'orbita di questo tipo non è affidabile, poiché ogni coefficiente misurato è leggermente sbagliato. Quali sistemi conservano il loro ritratto dopo ogni piccola perturbazione?

::: figure fig:sst-opening {fig=n10-sst-opening panels=3 width=1.0}
Il sistema $x' = 1 - x^2$, $y' = xy + \varepsilon$ con le sue due selle (punti), la varietà instabile della sella sinistra (tratto spesso) e la varietà stabile della sella destra (tratteggiata). Le rette verticali $x = -1$ e $x = 1$ sono le altre separatrici: la varietà stabile della sella sinistra e la varietà instabile della destra. (b) Per $\varepsilon = 0$ coincidono in una connessione tra selle. (a) Per $\varepsilon = -0.15$ e (c) per $\varepsilon = 0.15$ la connessione si spezza, e le orbite grigie tra i rami vanno da parti diverse della sella destra.
:::

Questo capitolo risponde alla domanda per applicazioni e flussi in dimensione bassa. Un sistema è strutturalmente stabile quando ogni sistema vicino, con derivate vicine alle sue, gli è coniugato.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare la distanza $C^1$ tra due applicazioni e spiegare perché la distanza $C^0$ è troppo debole per la stabilità;
- dimostrare che un punto fisso iperbolico persiste dopo piccole perturbazioni di classe $C^1$, stimare di quanto si sposta e seguirlo in una famiglia;
- dimostrare che un diffeomorfismo crescente di un intervallo con punti fissi iperbolici è strutturalmente stabile;
- contare i punti periodici dell'applicazione del gatto e calcolare il suo periodo su una griglia $N \times N$, come nell'@alg:sst-cat-period;
- dimostrare che l'applicazione del gatto è strutturalmente stabile ed espansiva, e che le sue rette stabile e instabile sono dense;
- dimostrare che un'applicazione espandente della circonferenza è coniugata a $x \mapsto dx$, e calcolare la coniugazione con l'@alg:sst-circle-conjugacy;
- stabilire se un flusso nel piano può essere strutturalmente stabile, in base ai suoi equilibri, alle orbite periodiche e alle connessioni tra selle;
- verificare se un flusso gradiente sul toro è un sistema di Morse-Smale.

## Prerequisiti

Dal Capitolo 1 ti servono la coniugazione (@def:orb-conjugacy, @thm:orb-conjugacy-keeps), i sollevamenti e i gradi delle applicazioni della circonferenza (@def:orb-lift, @def:orb-degree) e le rotazioni della circonferenza (@thm:orb-irrational-rotation). Dal Capitolo 2 ti servono i punti fissi iperbolici (@def:hgr-hyperbolic-fixed-point), la norma adattata (@thm:hgr-adapted-norm), la coniugazione di due perturbazioni (@lem:hgr-unique) e i moltiplicatori di un'orbita periodica (@prop:hgr-cycle-multipliers). Dal Capitolo 3 ti servono le intersezioni trasversali (@def:stm-transverse). Da N4 ti servono la coniugazione dei flussi (@def:lzn-conjugate), gli insiemi limite (@def:pbt-omega-limit), il teorema di Poincaré-Bendixson (@thm:pbt-poincare-bendixson) e i sistemi gradiente (@def:lyap-gradient-system). Da N3 ti serve il teorema delle contrazioni (@thm:cmap-banach) e il teorema della funzione implicita (@thm:bder-implicit-function). Da G1 ti serve il toro come quoziente del quadrato (@fig:spq-torus).
