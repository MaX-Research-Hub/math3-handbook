---
title: Riepilogo
source: content/N9-partial-differential-equations/04-green-poisson/summary.md
source_hash: "4a8cf3d4"
translator: agent
reviewed_by: ""
---

- La funzione $\Phi$ è il potenziale di una carica puntiforme $1$, con il flusso $-1$ di $\nabla\Phi$ attraverso ogni sfera che la circonda (@def:pgn-phi, @ex:pgn-flux).
- Per $f$ di classe $C^1$ che si annulla fuori da una palla, il potenziale newtoniano è di classe $C^2$ e risolve $-\Delta u = f$ (@thm:pgn-newtonian).
- Una funzione liscia è determinata dal suo laplaciano in $U$ e dai suoi valori e derivate normali su $\partial U$ (@thm:pgn-representation). Con la funzione di Green le derivate normali non servono (@def:pgn-green, @eq:pgn-green-solution).
- La funzione di Green è unica e non negativa. È positiva se $U$ è connesso, ed è simmetrica se è liscia fino a un bordo liscio (@prop:pgn-symmetry).
- Le cariche immagine danno la funzione di Green del semispazio, del quarto di piano e della palla (@prop:pgn-half-space, @ex:pgn-quarter-plane, @eq:pgn-ball-green).
- L'integrale di Poisson risolve il problema di Dirichlet in una palla per ogni funzione continua sul bordo (@thm:pgn-poisson-ball). La soluzione è unica e dipende continuamente dai dati (@thm:pgn-dirichlet-ball).
- La formula dà la disuguaglianza di Harnack con le costanti migliori (@prop:pgn-harnack) e il principio di riflessione (@prop:pgn-reflection). La trasformata di Kelvin scambia l'interno e l'esterno di una sfera (@prop:pgn-kelvin).
- L'estremo superiore di tutte le funzioni subarmoniche minori dei dati è armonica (@thm:pgn-perron). Una barriera rende regolare un punto del bordo (@lem:pgn-barrier).
- Il problema di Dirichlet ha soluzione per tutti i dati continui se e solo se tutti i punti del bordo sono regolari. Basta che in ogni punto del bordo esista una palla esterna (@thm:pgn-regular).
- Un punto del bordo isolato e la punta di una spina sottile non sono regolari (@ex:pgn-punctured-ball, @ex:pgn-spine). Per $n \ge 3$ il criterio di Wiener decide tutti i casi (@rem:pgn-wiener).
- Le cariche esterne a una regione danno una funzione esattamente armonica, e l'errore sul bordo maggiora l'errore all'interno (@alg:pgn-charges, @eq:pgn-error-bound).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Phi$ | il potenziale di una carica puntiforme 1 nell'origine | @sec:pgn-opening |
| $G(x, y)$ | la funzione di Green di una regione, con polo $x$ | @sec:pgn-representation |
| $h_x$ | la funzione armonica con i valori del potenziale sul bordo | @sec:pgn-representation |
| $\mathbb{R}^n_+$ | i punti la cui ultima coordinata è positiva | @sec:pgn-half-space |
| $x^*$ | l'immagine speculare di $x$ nel piano dove l'ultima coordinata è 0 | @sec:pgn-half-space |
| $P(x, y)$ | il nucleo di Poisson del semispazio | @sec:pgn-half-space |
| $\tilde x$ | il punto immagine di $x$ in una sfera | @sec:pgn-ball |
| $K(x, y)$ | il nucleo di Poisson di una palla | @sec:pgn-ball |
| $\mathcal{K}u$ | la trasformata di Kelvin di $u$ | @sec:pgn-consequences |
| $S_g$ | le funzioni subarmoniche che sono al più $g$ sul bordo | @sec:pgn-perron |
| $u_g$ | la soluzione di Perron per i dati $g$ | @sec:pgn-perron |
| $\operatorname{cap}(E)$ | la capacità di un insieme compatto $E$ | @sec:pgn-irregular |
