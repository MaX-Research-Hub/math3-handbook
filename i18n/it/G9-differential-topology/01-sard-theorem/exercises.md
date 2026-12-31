---
title: Esercizi
source: content/G9-differential-topology/01-sard-theorem/exercises.md
source_hash: "cb5c3e27"
translator: agent
reviewed_by: ""
---

::: exercise exr:msrd-cubic {level=1}
Trova i punti critici e i valori critici di $f(x, y) = x^3 - 3x + y^2$. Per quali $c$ l'insieme $f \leq c$ è una varietà con bordo per la @prop:msrd-sublevel?
:::

::: exercise exr:msrd-constant {level=1}
Sia $f \colon M \to N$ costante, $M \neq \varnothing$. Trova i punti critici e i valori critici, anche nel caso $\dim N = 0$. La funzione $f$ ha la classe richiesta dal @thm:msrd-morse-sard?
:::

::: exercise exr:msrd-saddle {level=1}
Trova i valori regolari di $f(x, y) = x^2 - y^2$ e descrivi ogni insieme di livello. Il livello del valore critico è una varietà?
:::

::: exercise exr:msrd-determinant {level=1}
Sia $\det \colon \mathbb{R}^{2 \times 2} \to \mathbb{R}$. Trova i punti critici e i valori critici. Per quali $c$ l'insieme $\det^{-1}(c)$ è una sottovarietà per il teorema del valore sugli insiemi di livello, e di quale dimensione?
:::

::: exercise exr:msrd-line {level=2}
Sia $f \colon \mathbb{R} \to \mathbb{R}$ derivabile in ogni punto. La derivata non è per forza continua. Dimostra che i valori $f(x)$ con $f'(x) = 0$ formano un insieme di misura nulla.
:::

::: exercise exr:msrd-square-curve {level=2}
1. Sia $\gamma \colon [0, 1] \to \mathbb{R}^2$ di classe $C^1$. Dimostra con un conteggio di quadrati che la sua immagine ha misura nulla.
2. Manda $\sum_j 2b_j 3^{-j} \in K$ nel punto $\bigl( \sum_j b_{2j-1}2^{-j}, \sum_j b_{2j}2^{-j} \bigr)$. Prolunga questa applicazione a un'applicazione continua di $[0, 1]$ su $[0, 1]^2$.
:::

::: exercise exr:msrd-middle-parts {level=2}
Sia $0 < r < \frac12$. Parti da $[0, 1]$ e conserva di ogni intervallo di lunghezza $\ell$ la prima e l'ultima parte di lunghezza $r\ell$. Sia $K_r$ l'insieme di Cantor che resta, quindi $K_{1/3} = K$. Dimostra che $K_r + K_r = [0, 2]$ se $r \geq \frac13$, e che $K_r + K_r$ ha misura nulla se $r < \frac13$.
:::

::: exercise exr:msrd-onto {level=2}
Sia $\dim M < \dim N$ e $N \neq \varnothing$. Dimostra che nessuna applicazione $M \to N$ di classe $C^1$ è suriettiva. Mostra con un esempio che questo è falso se $M$ non ha una base numerabile.
:::

::: exercise exr:msrd-polynomial {level=2}
Dimostra che un polinomio reale in una variabile di grado $d \geq 1$ ha al più $d - 1$ valori critici. Per quali $d$ ogni polinomio di grado $d$ ne ha uno? Trova un polinomio di grado $4$ con tre valori critici.
:::

::: exercise exr:msrd-shifts {level=2}
Siano $f_j \colon M_j \to \mathbb{R}^n$, $j = 1, 2, \dots$, applicazioni lisce da varietà lisce. Dimostra che esiste un $a \in \mathbb{R}^n$ tale che $a + q$ sia un valore regolare di tutte le $f_j$ per ogni $q \in \mathbb{Q}^n$. Che cosa dice questo per una funzione e i suoi livelli $a + j$ con $j \in \mathbb{Z}$?
:::

::: exercise exr:msrd-sum-of-m {level=3}
Sia $m \geq 2$. Per $0 \leq i \leq m - 1$ sia $K_i$ l'insieme delle somme $\sum_{n \geq 1} \varepsilon_n 2^{i - mn}$ con $\varepsilon_n \in \{0, 1\}$.

1. Dimostra che $K_0 + K_1 + \dots + K_{m-1} = [0, 1]$.
2. Sia $C$ l'insieme della @sec:msrd-sharp. Costruisci una funzione crescente $g_i \colon \mathbb{R} \to \mathbb{R}$ di classe $C^{m-1}$ con $g_i(C) = K_i$ le cui derivate di ordine $1, \dots, m - 1$ sono nulle su $C$.
3. Trova una funzione di classe $C^{m-1}$ su $\mathbb{R}^m$ i cui valori critici contengano $[0, 1]$.
:::

::: exercise exr:msrd-planes {level=3}
Sia $S \subseteq \mathbb{R}^3$ una superficie liscia regolare. Un piano è dato da un'equazione $x \cdot a = c$ con $(a, c) \in S^2 \times \mathbb{R}$.

1. Fissa $a$. Dimostra che per quasi ogni $c$ il piano incontra $S$ in una curva liscia oppure non la incontra affatto.
2. Dimostra che le coppie $(a, c)$ il cui piano è tangente a $S$ in qualche punto hanno misura nulla in $S^2 \times \mathbb{R}$.
:::

::: exercise exr:msrd-one-more {level=3}
1. Sia $F \colon M \to \mathbb{R}^N$ un'immersione iniettiva. Dimostra che $M$ ammette un embedding in $\mathbb{R}^{N+1}$ con immagine chiusa, le cui prime $N$ coordinate sono $F$.
2. Dimostra che $\mathbb{R}^2 \setminus \{0\}$ ammette un embedding in $\mathbb{R}^2$, ma nessuno con immagine chiusa.
:::

::: exercise exr:msrd-dense-embeddings {level=3}
Sia $M$ una $n$-varietà liscia compatta, $N \geq 2n + 1$, $f \colon M \to \mathbb{R}^N$ liscia e $\varepsilon > 0$. Dimostra che esiste un embedding liscio $F \colon M \to \mathbb{R}^N$ con $|F(p) - f(p)| < \varepsilon$ per ogni $p$.
:::

::: exercise exr:msrd-connected {level=3}
Sia $U \subseteq \mathbb{R}^m$ aperto, $f \colon U \to \mathbb{R}$ una funzione e $A \subseteq U$ un insieme connesso di punti critici di $f$.

1. Sia $f$ di classe $C^m$ con $m \geq 1$. Dimostra che $f$ è costante su $A$.
2. Sia $f$ solo di classe $C^1$ e sia $A$ l'immagine di una curva continua di lunghezza finita. Dimostra che $f$ è costante su $A$.
:::

::: exercise exr:msrd-hoelder {level=4 source=norton1986}
Sia $k \geq 1$ e $0 < \beta \leq 1$. Una funzione è di classe $C^{k,\beta}$ se è di classe $C^k$ e ogni punto ha un intorno su cui $|D(x) - D(y)| \leq c|x - y|^\beta$ per ogni derivata parziale $D$ di ordine $k$, con una costante $c$. Sia $f \colon U \to \mathbb{R}$ di classe $C^{k,\beta}$ su un aperto $U \subseteq \mathbb{R}^m$ e sia $A$ un insieme di punti critici di $f$. Supponi che per ogni $\varepsilon > 0$ esistano una quantità numerabile di insiemi $D_j$ che coprono $A$ con $\sum_j (\operatorname{diam} D_j)^{k+\beta} < \varepsilon$. Dimostra che $f(A)$ ha misura nulla.
:::

::: exercise exr:msrd-random {level=2 compute=true}
Sia $f(x, y)$ la somma dei termini $a_{kl} \cos(kx + ly) + b_{kl} \sin(kx + ly)$ sugli interi $k, l$ con $0 < |k| + |l| \leq 3$, uno solo tra $(k, l)$ e $(-k, -l)$. I $24$ coefficienti sono variabili casuali normali indipendenti. Usa l'@alg:msrd-critical-values per $100$ di queste funzioni sul toro.

1. Quanti punti critici hanno le funzioni?
2. Qual è la minima differenza tra due valori critici di una funzione?
3. Perché il numero di punti critici è pari anche quando sono tutti non degeneri?
:::

::: exercise exr:msrd-lean {level=2 lean=true}
Mathlib contiene il caso $m = n$ del @thm:msrd-morse-sard come `addHaar_image_eq_zero_of_det_fderivWithin_eq_zero`. Usa questo risultato per dimostrare che una funzione di una variabile manda gli zeri della sua derivata in un insieme di misura nulla.

```lean
open MeasureTheory in
example {f : ℝ → ℝ} {s : Set ℝ} (h : ∀ x ∈ s, HasDerivWithinAt f 0 s x) :
    volume (f '' s) = 0 := by
  sorry
```
:::

## Approfondimenti

1. Spiega a un amico che conosce il calcolo perché le quote alle quali un sentiero è in piano non riempiono alcun intervallo. Usa un disegno con passi brevi.
2. L'insieme dei punti critici può essere grande, mentre l'insieme dei valori critici è sempre piccolo. Quali esempi di questo capitolo mostrano meglio la differenza?
3. La funzione di Whitney sale lungo un arco di punti critici (@fig:msrd-whitney-arc). Una persona che cammina lungo l'arco sul grafico se ne accorgerebbe? Che cosa dice la lunghezza dell'arco?

Progetto: scrivi un programma che disegni i cammini della @fig:msrd-whitney-arc fino al passo $6$, colorati secondo il valore della funzione. Misura i quozienti $|f(x) - f(y)|/|x - y|$ per coppie di punti in quadrati diversi e confrontali con la limitazione della @sec:msrd-sharp.
