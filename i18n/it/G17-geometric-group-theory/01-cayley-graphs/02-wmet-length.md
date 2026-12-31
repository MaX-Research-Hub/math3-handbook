---
title: Lunghezza di parola
source: content/G17-geometric-group-theory/01-cayley-graphs/02-wmet-length.md
source_hash: "c851c416"
translator: agent
reviewed_by: ""
---

Una distanza su un gruppo deve rispettare il gruppo: se moltiplichi due elementi a sinistra per lo stesso elemento, la loro distanza deve restare la stessa. Un insieme di generatori dà una distanza così, e la scelta dell'insieme conta poco.

## Lunghezza e distanza

Sia $S$ un insieme di generatori di $G$. Una parola in $S$ è una successione finita $w = x_1 x_2 \cdots x_k$ le cui lettere sono elementi $s \in S$ o i loro inversi formali $s^{-1}$ (@def:pres-word). La sua lunghezza è $\ell(w) = k$. Nomina il prodotto delle sue lettere in $G$, e la parola vuota rappresenta $1$.

L'insieme $S$ può contenere $1$, sia $s$ che $s^{-1}$, ed elementi di ordine $2$. Aggiungere $1$ o un inverso $s^{-1}$ a $S$ non cambia nessuna lunghezza, nessuna distanza e nessuna palla.

::: definition def:wmet-word-length (Lunghezza di parola)
Sia $S$ un insieme di generatori di $G$. La **lunghezza di parola** $|g|_S$ di $g \in G$ è la lunghezza minima di una parola in $S$ che rappresenta $g$. Scrivi $|g|$ se $S$ è chiaro.
:::

::: definition def:wmet-word-metric (Metrica delle parole)
La **metrica delle parole** di $S$ è la funzione $d_S(g, h) = |g^{-1} h|_S$ su $G \times G$. Scrivi $d$ se $S$ è chiaro. La palla di raggio $n$ centrata in $1$ è $B(n) = \{ g \in G : |g| \le n \}$, e $b(n)$ è il numero dei suoi elementi.
:::

::: proposition prop:wmet-word-metric (Regole per la lunghezza)
Per ogni $g, h, k \in G$ valgono queste proprietà.

1. $|g| = 0$ esattamente quando $g = 1$, $|g^{-1}| = |g|$ e $|gh| \le |g| + |h|$.
2. $d$ è una metrica su $G$, e $d(kg, kh) = d(g, h)$.
3. Se $S$ è finito con $m$ elementi, allora $b(n) \le (2m + 1)^n$. Quindi ogni palla è finita.
:::

::: proof
Solo la parola vuota ha lunghezza $0$. Se $x_1 \cdots x_k$ rappresenta $g$, allora $x_k^{-1} \cdots x_1^{-1}$ rappresenta $g^{-1}$, quindi $|g^{-1}| \le |g|$, e l'uguaglianza segue per simmetria. Una parola per $g$ seguita da una parola per $h$ è una parola per $gh$. Questo dimostra la parte 1. Quindi $d$ è una metrica, con la disuguaglianza triangolare che viene da $g^{-1}k = (g^{-1}h)(h^{-1}k)$. Inoltre $(kg)^{-1}(kh) = g^{-1}h$. Per la parte 3, ogni elemento di $B(n)$ è un prodotto di $n$ fattori dell'insieme formato dagli $s$, dagli $s^{-1}$ e da $1$, che ha al più $2m + 1$ elementi.
:::

La parte 2 dice che $G$ agisce su $(G, d)$ per isometrie, mediante moltiplicazione a sinistra. La moltiplicazione a destra per $k$ sposta ogni elemento della stessa quantità, $d(g, gk) = |k|$, ma non sempre conserva le distanze. In $F_2$ si ha $d(1, a) = 1$, e dopo la moltiplicazione a destra per $b$ la distanza è $d(b, ab) = |b^{-1} a b| = 3$.

## Cambiare i generatori

::: proposition prop:wmet-change-generators (Due insiemi finiti di generatori)
Siano $S$ e $T$ due insiemi finiti di generatori di $G$. Esiste allora una costante $C \ge 1$ tale che
$$ \frac1C \, d_S(g, h) \le d_T(g, h) \le C \, d_S(g, h) \quad \text{per ogni } g, h \in G . $$ {#eq:wmet-change-generators}
Possiamo prendere come $C$ il più grande tra $1$, i numeri $|s|_T$ con $s \in S$ e i numeri $|t|_S$ con $t \in T$.
:::

::: proof
Sia $|g|_S = k$ e sia $x_1 \cdots x_k$ una parola in $S$ per $g$. Ogni lettera ha $|x_i|_T \le C$, quindi $|g|_T \le |x_1|_T + \dots + |x_k|_T \le Ck$. Quindi $|g|_T \le C |g|_S$, e per simmetria $|g|_S \le C |g|_T$. Applica tutte e due a $g^{-1}h$.
:::

::: example ex:wmet-change-z (Gli interi di nuovo)
Sia $S = \{1\}$ e $T = \{2, 3\}$ in $\mathbb{Z}$. Allora $|1|_T = 2$, $|2|_S = 2$ e $|3|_S = 3$, quindi $C = 3$. Le due metà della dimostrazione danno le stime migliori $|n|_T \le 2|n|_S$ e $|n|_S \le 3 |n|_T$ della @sec:wmet-opening.
:::

::: pitfall
Il rapporto tra le due metriche è limitato, ma la differenza non lo è: nell'esempio $|n|_S - |n|_T$ è circa $\frac23 n$. Inoltre, $S$ e $T$ devono essere finiti. Con $T = G$ ogni elemento diverso da $1$ ha lunghezza $1$.
:::

Per l'@eq:wmet-change-generators, le palle soddisfano $b_T(n) \le b_S(Cn)$ e $b_S(n) \le b_T(Cn)$.

::: check chk:wmet-length
1. In $\mathbb{Z}$ con $S = \{0, 1, -1\}$, quanto vale $b(3)$?
2. Sia $G$ finito e $S = G$. Descrivi la metrica delle parole.
3. Le trasposizioni $(1\ 2)$ e $(2\ 3)$ generano $S_3$. Trova la lunghezza di $(1\ 3)$.
:::
