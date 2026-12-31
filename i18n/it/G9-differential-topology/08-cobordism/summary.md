---
title: Riepilogo
source: content/G9-differential-topology/08-cobordism/summary.md
source_hash: "d8bb2cc5"
translator: agent
reviewed_by: ""
---

- Due varietà chiuse di dimensione $n$ sono cobordanti se formano insieme il bordo di una varietà compatta (@def:cobd-cobordism). Le classi formano i gruppi $\mathfrak{N}_n$, in cui $2x = 0$, e $\Omega_n$ con orientazione. Con il prodotto formano anelli graduati (@thm:cobd-group). Una somma connessa ha la classe della somma (@eq:cobd-sum).
- $\mathfrak{N}_0 = \mathbb{Z}/2$, $\mathfrak{N}_1 = 0$, $\mathfrak{N}_2 = \mathbb{Z}/2$ con generatore $[\mathbb{R}P^2]$, $\Omega_0 = \mathbb{Z}$ e $\Omega_1 = \Omega_2 = 0$ (@prop:cobd-low).
- Due varietà sono cobordanti esattamente quando un numero finito di chirurgie le trasforma una nell'altra (@thm:cobd-surgery). In dimensione $m \geq 4$ ogni classe orientata contiene una varietà semplicemente connessa (@prop:cobd-simply-connected).
- Le classi di omotopia di applicazioni $M \to S^k$ sono le classi di cobordismo con framing di sottovarietà con framing di codimensione $k$ (@thm:cobd-pontryagin). La classe di un'applicazione è quella della controimmagine di un valore regolare con il suo riferimento. L'applicazione associata a una sottovarietà con framing contrae il complementare di un tubo.
- L'invariante di Hopf di $f \colon S^{2n-1} \to S^n$ è il numero di allacciamento di due fibre (@prop:cobd-hopf-linking).
- $\pi_3(S^2) = \mathbb{Z}$ con il numero di allacciamento $\operatorname{lk}(K, K^+)$, e l'applicazione di Hopf è un generatore. $\pi_{n+1}(S^n) = \mathbb{Z}/2$ per $n \geq 3$ con il numero di giri del riferimento (@thm:cobd-hopf-classes).
- Per $k \geq n + 2$ e $N \geq n + k + 1$ le classi di omotopia di applicazioni da $S^{n+k}$ allo spazio di Thom dei $k$-piani in $\mathbb{R}^N$ sono $\mathfrak{N}_n$ (@thm:cobd-thom).
- Enunciato: $\mathfrak{N}_*$ è un anello polinomiale su $\mathbb{F}_2$ con un generatore in ogni grado non della forma $2^j - 1$. $\Omega_* \otimes \mathbb{Q}$ è l'anello polinomiale sui $[\mathbb{C}P^{2k}]$ (@thm:cobd-ring).
- Se $M$ è bordo, $\chi(M)$ è pari (@prop:cobd-euler). Se $M$ è bordo con orientazione, $\sigma(M) = 0$, poiché le classi che si prolungano su $W$ formano un sottospazio isotropo di metà dimensione (@lem:cobd-half). La segnatura è additiva e moltiplicativa (@thm:cobd-signature).
- Enunciato: i numeri di Stiefel-Whitney determinano la classe in $\mathfrak{N}_n$, e insieme ai numeri di Pontryagin determinano la classe in $\Omega_n$ (@thm:cobd-numbers).
- La segnatura di una forma intera deriva da una riduzione esatta con pivot razionali (@alg:cobd-signature). L'ordine dei gruppi deriva dal contare i monomi (@alg:cobd-ranks).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathfrak{N}_n$ | il gruppo delle varietà chiuse di dimensione $n$ a meno di cobordismo | @sec:cobd-groups |
| $\Omega_n$ | il gruppo delle varietà chiuse orientate di dimensione $n$ a meno di cobordismo orientato | @sec:cobd-groups |
| $\mathfrak{N}_*$ | l'anello del cobordismo senza orientazione | @sec:cobd-groups |
| $\Omega_*$ | l'anello del cobordismo orientato | @sec:cobd-groups |
| $H(f)$ | l'invariante di Hopf di un'applicazione $f \colon S^{2n-1} \to S^n$ | @sec:cobd-framed |
| $\pi_n(X)$ | le classi di omotopia di applicazioni $S^n \to X$, qui per sfere $X$ | @sec:cobd-framed |
| $\delta(K, v)$ | il numero in $\mathbb{Z}/2$ di un link con framing $K$ con il riferimento $v$ | @sec:cobd-framed |
| $\mathrm{Th}(E)$ | lo spazio di Thom di un fibrato vettoriale $E$ | @sec:cobd-thom |
| $T_{k,N}$ | lo spazio di Thom dei $k$-piani in $\mathbb{R}^N$ | @sec:cobd-thom |
| $c_M$ | l'applicazione nello spazio di Thom che deriva da una sottovarietà $M$ | @sec:cobd-thom |
| $Q_M$ | la forma sulla coomologia di grado medio di una varietà chiusa orientata $M$ | @sec:cobd-numbers |
| $\sigma(M)$ | la segnatura di una varietà chiusa orientata $M$ | @sec:cobd-numbers |
