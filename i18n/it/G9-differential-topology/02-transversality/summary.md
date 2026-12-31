---
title: Riepilogo
source: content/G9-differential-topology/02-transversality/summary.md
source_hash: "c177f592"
translator: agent
reviewed_by: ""
---

- Se $f$ e $\partial f$ sono trasversali a $Z$, allora $f^{-1}(Z)$ è una sottovarietà con bordo, di codimensione di $Z$, e il suo bordo sta in $\partial X$. Quasi ogni elemento di una famiglia trasversale è trasversale (@thm:trnv-preimage-boundary, @thm:trnv-parametric).
- Una sottovarietà di $\mathbb{R}^K$ ha un intorno con una retrazione liscia. Quindi le applicazioni continue sono omotope a applicazioni lisce vicine, relativa a un insieme chiuso dove sono già lisce (@lem:trnv-retraction, @thm:trnv-whitney-approximation, @cor:trnv-smooth-homotopy).
- Ogni applicazione liscia è omotopa a un'applicazione trasversale vicina. L'omotopia può essere costante vicino a un insieme chiuso dove l'applicazione è già buona (@thm:trnv-homotopy, @thm:trnv-extension).
- Sia una sottovarietà un sottoinsieme chiuso. Se la sua codimensione è almeno 2, non disconnette una varietà connessa, e se è almeno 3, non cambia il gruppo fondamentale (@prop:trnv-complement).
- In dimensione almeno 5 un'applicazione di una superficie compatta può essere trasformata in un embedding, tenendo ferma l'applicazione vicino al bordo (@prop:trnv-discs).
- Su una varietà compatta le immersioni, le submersioni, gli embedding, i diffeomorfismi e le applicazioni trasversali a un chiuso $Z$ sono insiemi aperti nella topologia $C^1$ (@thm:trnv-stability). Se la codimensione di $Z$ è $\dim M$, il numero delle controimmagini di $Z$ non cambia lungo un'omotopia di applicazioni trasversali (@cor:trnv-constant-count).
- Una piccola perturbazione rende il $r$-getto di un'applicazione trasversale a una quantità numerabile di sottovarietà di $J^r(M, N)$ (@thm:trnv-jet).
- Le matrici di rango $i$ hanno codimensione $(m - i)(n - i)$. Quindi le applicazioni con $n \geq 2m$ sono in generale immersioni, le funzioni hanno solo punti critici con una hessiana invertibile, e le applicazioni di superfici hanno pieghe e cuspidi (@prop:trnv-rank, @cor:trnv-generic, @def:trnv-fold-cusp).
- L'aritmetica di intervalli certifica il numero di intersezioni di due curve, e di tutte le coppie vicine (@alg:trnv-crossings, @alg:trnv-certificate).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $f \pitchfork Z$ | l'applicazione $f$ è trasversale alla sottovarietà $Z$ | @sec:trnv-opening |
| $\partial f$ | la restrizione di $f$ al bordo del suo dominio | @sec:trnv-opening |
| $\nu_Z$ | il fibrato normale di $Z$ in una varietà | @sec:trnv-approximation |
| $D_c\nu_Z$ | i vettori normali di lunghezza minore di $c$ | @sec:trnv-approximation |
| $d_r(f, g)$ | la distanza tra due applicazioni con le loro derivate fino all'ordine $r$ | @sec:trnv-stability |
| $J^r(M, N)$ | la varietà degli $r$-getti di applicazioni da $M$ a $N$ | @sec:trnv-jets |
| $j^r f$ | l'$r$-getto di $f$, un'applicazione da $M$ alla varietà dei getti | @sec:trnv-jets |
| $L_i(M, N)$ | gli 1-getti di rango $i$ | @sec:trnv-generic |
| $S(f)$ | la curva dei punti di rango $1$ di un'applicazione di superfici | @sec:trnv-generic |
