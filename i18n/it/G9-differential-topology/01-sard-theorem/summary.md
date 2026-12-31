---
title: Riepilogo
source: content/G9-differential-topology/01-sard-theorem/summary.md
source_hash: "bf4ea346"
translator: agent
reviewed_by: ""
---

- Se $kn \geq m$ e $f$ varia di $o(|x - y|^k)$ su un insieme $A \subseteq \mathbb{R}^m$, uniformemente su pezzi limitati, allora $f(A) \subseteq \mathbb{R}^n$ ha misura nulla (@lem:msrd-cubes).
- Ogni insieme $A$ è un insieme numerabile e una quantità numerabile di pezzi in palle di classe $C^1$. Lungo di essi le funzioni di classe $C^k$ che si annullano su $A$ sono $o(|x - y|^k)$ (@lem:msrd-flat).
- I valori critici di un'applicazione di classe $C^k$ hanno misura nulla se $k \geq \max(m - n + 1, 1)$ (@thm:msrd-morse-sard).
- Una derivata in meno non basta: una funzione di classe $C^1$ sul piano può avere come valori critici l'intervallo $[0, 2]$ (@thm:msrd-whitney-example).
- I valori regolari comuni di una quantità numerabile di applicazioni lisce sono densi. Per un'applicazione propria formano un insieme aperto (@cor:msrd-dense).
- Se $c$ è regolare per $f$ e per $\partial f$, allora $f^{-1}(c)$ è una varietà con bordo $f^{-1}(c) \cap \partial X$ (@thm:msrd-preimage-boundary). Lo stesso vale per $f \leq c$ per un valore regolare $c$ di una funzione (@prop:msrd-sublevel).
- Ogni varietà $n$-dimensionale è una sottovarietà chiusa di $\mathbb{R}^{2n+1}$ (@thm:msrd-whitney).
- Una griglia dà un insieme che contiene tutti i valori critici, e la sua lunghezza tende a $0$ (@sec:msrd-computing).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $K$ | l'insieme di Cantor dei terzi medi | @sec:msrd-opening |
| $C$, $\ell_n$, $s_n$ | l'insieme di Cantor con buchi lenti, le sue lunghezze e pendenze | @sec:msrd-sharp |
| $g$ | la funzione di classe $C^1$ con $g(C) = K$ e $g' = 0$ su $C$ | @sec:msrd-sharp |
| $\partial f$ | la restrizione di $f$ a $\partial X$ | @sec:msrd-boundary |
| $M_c$ | l'insieme di livello sub $f \leq c$ | @sec:msrd-boundary |
| $\pi_a$ | la proiezione di $\mathbb{R}^N$ lungo $a$ | @sec:msrd-whitney |
