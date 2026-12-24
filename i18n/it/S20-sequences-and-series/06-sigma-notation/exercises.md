---
title: Esercizi
source: content/S20-sequences-and-series/06-sigma-notation/exercises.md
source_hash: "07d1eeab"
translator: agent
reviewed_by: ""
---

::: exercise exr:sig-expand {level=1}
Scrivi i termini e calcola: (a) $\sum_{k=1}^{5} k^3$, (b) $\sum_{k=2}^{6} (3k - 1)$, (c) $\sum_{j=0}^{4} 2^j$, (d) $\sum_{k=1}^{4} (-1)^k k$.
:::

::: exercise exr:sig-write {level=1}
Scrivi ogni somma con il simbolo $\sum$: (a) $3 + 6 + 9 + \dots + 90$, (b) $1 + \frac12 + \frac13 + \dots + \frac{1}{50}$, (c) $1 \cdot 2 + 2 \cdot 3 + 3 \cdot 4 + \dots + 19 \cdot 20$, (d) $1 - \frac12 + \frac13 - \frac14 + \dots - \frac{1}{100}$.
:::

::: exercise exr:sig-count {level=1}
Quanti termini ha ciascuna somma? (a) $\sum_{k=1}^{40} a_k$, (b) $\sum_{k=0}^{40} a_k$, (c) $\sum_{k=7}^{25} a_k$, (d) $\sum_{k=m}^{2m} a_k$ per un numero intero $m \ge 1$.
:::

::: exercise exr:sig-const {level=1}
Calcola (a) $\sum_{k=1}^{12} 5$, (b) $\sum_{k=3}^{10} 4$, (c) $\sum_{k=1}^{n} n$, (d) $\sum_{k=1}^{n} (n - k)$.
:::

::: exercise exr:sig-linear {level=1}
Usa le regole della @sec:sig-rules e la tabella della @sec:sig-known. Calcola (a) $\sum_{k=1}^{20} (4k - 3)$, (b) $\sum_{k=1}^{30} (7 - 2k)$, (c) $\sum_{k=11}^{30} k$.
:::

::: exercise exr:sig-shift {level=1}
Riscrivi ogni somma con l'indice che parte da 0, poi calcolala: (a) $\sum_{k=1}^{10} (k - 1)^2$, (b) $\sum_{k=3}^{12} 2^{k-3}$.
:::

::: exercise exr:sig-tele-basic {level=1}
Calcola (a) $\sum_{k=1}^{50} \left((k + 1)^2 - k^2\right)$, (b) $\sum_{k=1}^{30} \left(2^{k+1} - 2^k\right)$, (c) $\sum_{k=1}^{9} \left(\frac1k - \frac{1}{k + 1}\right)$.
:::

::: exercise exr:sig-true-false {level=2}
Vero o falso? Dai una spiegazione, oppure un controesempio con $n = 2$.

(a) $\sum_{k=1}^{n} 3a_k = 3\sum_{k=1}^{n} a_k$. (b) $\sum_{k=1}^{n} (a_k + 1) = \sum_{k=1}^{n} a_k + 1$. (c) $\sum_{k=1}^{n} a_k^2 = \left(\sum_{k=1}^{n} a_k\right)^2$. (d) $\sum_{k=1}^{n} a_k = \sum_{k=0}^{n-1} a_{k+1}$. (e) $\sum_{k=1}^{n} a_{k+1} = \sum_{k=1}^{n} a_k + a_{n+1}$.
:::

::: exercise exr:sig-from-data {level=2}
Sai che $\sum_{k=1}^{20} a_k = 50$, $\sum_{k=1}^{20} b_k = 30$ e $\sum_{k=1}^{20} a_k^2 = 400$. Calcola (a) $\sum_{k=1}^{20} (2a_k - 3b_k + 1)$, (b) $\sum_{k=1}^{20} (a_k + 2)^2$.
:::

::: exercise exr:sig-up-to-2n {level=2}
Dimostra con le regole che $\sum_{k=1}^{n} 2k = n(n + 1)$. Poi calcola $\sum_{k=n+1}^{2n} k$, la somma della seconda metà dei numeri da 1 a $2n$. Verifica la tua formula con $n = 3$.
:::

::: exercise exr:sig-alternating {level=2}
(a) Dimostra che $\sum_{k=1}^{2n} (-1)^k k = n$. Raggruppa i termini a coppie. (b) Calcola $\sum_{k=1}^{100} (-1)^{k+1} k^2 = 1 - 4 + 9 - 16 + \dots - 10\,000$. Usa $(2j - 1)^2 - (2j)^2 = 1 - 4j$.
:::

::: exercise exr:sig-tele-odd {level=2}
Dimostra che $\frac{1}{(2k - 1)(2k + 1)} = \frac12\left(\frac{1}{2k - 1} - \frac{1}{2k + 1}\right)$. Usa questa uguaglianza per dimostrare che $\sum_{k=1}^{n} \frac{1}{(2k - 1)(2k + 1)} = \frac{n}{2n + 1}$.
:::

::: exercise exr:sig-roots {level=2}
Dimostra che $\frac{1}{\sqrt{k} + \sqrt{k + 1}} = \sqrt{k + 1} - \sqrt{k}$. Poi calcola $\sum_{k=1}^{99} \frac{1}{\sqrt{k} + \sqrt{k + 1}}$.
:::

::: exercise exr:sig-factorial {level=2}
Ricorda che $k! = 1 \cdot 2 \cdot \ldots \cdot k$. Dimostra che $(k + 1)! - k! = k \cdot k!$, e dimostra che $\sum_{k=1}^{n} k \cdot k! = (n + 1)! - 1$. Verifica con $n = 3$.
:::

::: exercise exr:sig-terms-from-sums {level=2}
Le somme di una successione sono $\sum_{k=1}^{n} a_k = n^2(n + 1)$ per ogni $n \ge 1$. Trova $a_1$, $a_2$ e una formula per $a_k$. Usa la @prop:sig-guess per verificare la tua formula.
:::

::: exercise exr:sig-tele-three {level=3}
Dimostra che $\frac{1}{k(k + 1)(k + 2)} = \frac12\left(\frac{1}{k(k + 1)} - \frac{1}{(k + 1)(k + 2)}\right)$, e trova $\sum_{k=1}^{n} \frac{1}{k(k + 1)(k + 2)}$.
:::

::: exercise exr:sig-factorial-fraction {level=3}
Trova $\sum_{k=1}^{n} \frac{k}{(k + 1)!}$. Prima calcola la somma per $n = 1, 2, 3$, poi indovina una formula e dimostrala.
:::

::: exercise exr:sig-k-two-k {level=3}
Sia $S = \sum_{k=1}^{n} k \cdot 2^k$. Scrivi $2S$ come una somma, sposta l'indice, e calcola $2S - S$. Dimostra che $S = (n - 1)2^{n+1} + 2$.
:::

## Parliamone

1. $\sum_{k=1}^{10} k^2$ è più leggibile di $1 + 4 + 9 + \dots + 100$? Quando useresti i puntini e quando il simbolo?
2. Eulero scriveva $\Delta$ per una differenza e $\Sigma$ per una somma (vedi le note). Perché le lettere greche per S e D sono una buona scelta? Trova altri simboli in matematica che derivano dalla prima lettera di una parola.
3. Una somma telescopica si ripiega come un cannocchiale. Sai trovare un'altra immagine, presa da una scala a pioli, una scalinata o una passeggiata?
