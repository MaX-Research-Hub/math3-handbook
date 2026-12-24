---
title: Riepilogo
source: content/S21-counting-and-probability/04-pascals-triangle/summary.md
source_hash: "4e9b2cda"
translator: agent
reviewed_by: ""
---

1. All'inizio del capitolo abbiamo costruito righe di numeri facendo somme: ogni riga inizia e finisce con 1, e ogni altro numero è la somma dei due numeri che gli stanno sopra. Queste righe contengono i coefficienti binomiali (@cor:pas-sums).
2. Il triangolo di Tartaglia ha $\binom{n}{k}$ nella posizione $k$ della riga $n$. Le righe e le posizioni partono da 0. Le righe sono simmetriche, e la somma della riga $n$ è $2^n$.
3. Regola di Tartaglia: $\binom{n}{k} = \binom{n - 1}{k - 1} + \binom{n - 1}{k}$ per $1 \le k \le n - 1$ (@thm:pas-rule). Per dimostrarla con un conteggio, fissa un oggetto e separa le scelte che lo contengono da quelle che non lo contengono.
4. Un cammino su reticolo va a destra (R) o in alto (U) a ogni passo. I cammini da $(0, 0)$ a $(a, b)$ corrispondono alle stringhe di $a$ lettere R e $b$ lettere U, quindi ce ne sono $\binom{a + b}{a}$ (@thm:pas-paths).
5. Il numero di cammini verso un punto è la somma dei numeri di cammini verso il punto alla sua sinistra e verso il punto che gli sta sotto. Quindi la griglia dei numeri di cammini è il triangolo di Tartaglia ruotato.
6. Identità della mazza da hockey: $\binom{k}{k} + \binom{k + 1}{k} + \dots + \binom{n}{k} = \binom{n + 1}{k + 1}$ (@thm:pas-hockey). Per $k = 1$ dà $1 + 2 + \dots + n = \binom{n + 1}{2}$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\binom{n}{k}$ | il numero nella posizione $k$ della riga $n$ del triangolo di Tartaglia | @sec:pas-rows |
| $(a, b)$ | il punto della griglia con $x = a$ e $y = b$ | @sec:pas-paths |
