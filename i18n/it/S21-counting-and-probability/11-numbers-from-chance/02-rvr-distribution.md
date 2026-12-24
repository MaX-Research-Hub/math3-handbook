---
title: "La tabella di una variabile aleatoria"
source: content/S21-counting-and-probability/11-numbers-from-chance/02-rvr-distribution.md
source_hash: "ebb58239"
translator: agent
reviewed_by: ""
---

Per molte domande non abbiamo bisogno di sapere quale esito si è verificato. Ci basta sapere quanto è probabile ciascun valore della variabile aleatoria. Queste probabilità si dispongono in una breve tabella.

## La distribuzione

::: definition def:rvr-distribution (Distribuzione di probabilità) {lean="none: the school form of the law of a random variable with finitely many values, PMF.map in Mathlib"}
Sia $X$ una variabile aleatoria con i valori distinti $x_1, x_2, \dots, x_k$. La **distribuzione di probabilità** di $X$ è l'elenco dei valori insieme alle loro probabilità $P(X = x_1), P(X = x_2), \dots, P(X = x_k)$.
:::

Spesso scriviamo la distribuzione come una tabella con due righe, oppure la rappresentiamo con un istogramma, con una barra di altezza $P(X = x)$ sopra ciascun valore $x$. Per le quattro monete dell'@ex:rvr-coins, il numero $X$ di teste assume il valore $k$ in $\binom{4}{k}$ dei 16 esiti:

| $x$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $P(X = x)$ | $\frac{1}{16}$ | $\frac{4}{16}$ | $\frac{6}{16}$ | $\frac{4}{16}$ | $\frac{1}{16}$ |

I numeratori 1, 4, 6, 4 e 1 sono la riga 4 del triangolo di Tartaglia.

::: example ex:rvr-dice-table (La somma di due dadi)
La somma $S$ di due dadi assume i valori da 2 a 12. Il valore $s$ viene dagli esiti $(r, s - r)$ con i due numeri da 1 a 6. Per $s \le 7$ ce ne sono $s - 1$, e per $s \ge 7$ ce ne sono $13 - s$. Quindi
$$ P(S = s) = \frac{6 - |s - 7|}{36} \quad \text{per } s = 2, 3, \dots, 12. $$
La @fig:rvr-dice mostra le barre. Crescono da $\frac{1}{36}$ a $\frac{6}{36}$ per $s = 7$ e poi decrescono.
:::

::: figure fig:rvr-dice {fig=s21-rvr-dice width=0.8}
La distribuzione della somma di due dadi. Le barre hanno altezze $\frac{1}{36}, \frac{2}{36}, \dots, \frac{6}{36}, \dots, \frac{1}{36}$ e l'istogramma è simmetrico rispetto alla somma 7.
:::

::: theorem thm:rvr-sum-one (Le probabilità hanno somma 1)
Sia $X$ una variabile aleatoria con i valori distinti $x_1, \dots, x_k$. Allora ogni $P(X = x_i)$ è almeno 0 e
$$ P(X = x_1) + P(X = x_2) + \dots + P(X = x_k) = 1. $$
:::

::: proof
Ogni esito $\omega$ dà esattamente un valore $X(\omega)$, quindi appartiene a uno solo degli eventi $\{X = x_1\}, \dots, \{X = x_k\}$. Questi eventi sono quindi incompatibili a due a due e la loro unione è $\Omega$. Per la regola della somma (@thm:eql-model-rules), la somma delle loro probabilità è $P(\Omega) = 1$. Ogni probabilità è almeno 0 per lo stesso teorema.
:::

Il teorema dà un controllo per ogni tabella: la somma delle probabilità deve essere 1. Permette inoltre di ricavare una probabilità mancante dalle altre.

::: example ex:rvr-aces (Assi in due carte)
Si estraggono due carte da un mazzo di 52 mescolato. Sia $A$ il numero di assi. Le coppie di carte equiprobabili sono $\binom{52}{2} = 1326$. Una coppia senza assi si ottiene scegliendo 2 carte tra le 48 che non sono assi, quindi ce ne sono $\binom{48}{2} = 1128$. Una coppia con due assi si ottiene scegliendo 2 assi tra 4, in $\binom{4}{2} = 6$ modi. Le coppie con un solo asso sono $4 \cdot 48 = 192$. Quindi

| $a$ | 0 | 1 | 2 |
| --- | --- | --- | --- |
| $P(A = a)$ | $\frac{1128}{1326}$ | $\frac{192}{1326}$ | $\frac{6}{1326}$ |

Il controllo: $1128 + 192 + 6 = 1326$.
:::

## Probabilità dalla distribuzione

La probabilità di un evento come $X \ge 3$ oppure «$X$ è pari» è la somma delle probabilità dei valori che stanno nell'evento. Per le quattro monete, $P(X \ge 3) = \frac{4}{16} + \frac{1}{16} = \frac{5}{16}$ e $P(X \text{ è pari}) = \frac{1 + 6 + 1}{16} = \frac{1}{2}$. Per la somma di due dadi, $P(S \le 4) = \frac{1 + 2 + 3}{36} = \frac{1}{6}$.

::: example ex:rvr-max (Il numero maggiore)
Per due dadi, sia $M$ il maggiore dei due numeri, con $M(r, r) = r$. L'evento $M \le m$ dice che i due numeri sono al massimo $m$, quindi ha $m^2$ esiti. L'evento $M = m$ è l'evento $M \le m$ senza l'evento $M \le m - 1$. Quindi
$$ P(M = m) = \frac{m^2 - (m - 1)^2}{36} = \frac{2m - 1}{36} \quad \text{per } m = 1, \dots, 6. $$
Le probabilità sono $\frac{1}{36}, \frac{3}{36}, \frac{5}{36}, \frac{7}{36}, \frac{9}{36}$ e $\frac{11}{36}$, e i numeratori hanno somma $36$.
:::

::: pitfall pit:rvr-same (Stessa tabella, variabili aleatorie diverse)
Per le quattro monete, il numero $X$ di teste e il numero $Y = 4 - X$ di croci hanno la stessa tabella: tutti e due assumono ciascun valore $k$ con probabilità $\binom{4}{k}/16$. Ma $X$ e $Y$ sono variabili aleatorie diverse. Nell'esito TTTT si ha $X = 4$ e $Y = 0$. Una distribuzione dice quanto è probabile ciascun valore. Non dice quale esito dà quale valore, né come due variabili aleatorie sono collegate tra loro.
:::

::: check chk:rvr-distribution
1. Si lancia un dado due volte e sia $N$ il numero di sei. Costruisci la tabella della distribuzione di $N$ e verifica che le probabilità abbiano somma 1.
2. Una variabile aleatoria $X$ assume i valori 1, 2, 3 e 4 con probabilità 0.1, 0.3, 0.4 e $p$. Trova $p$ e $P(X \ge 2)$.
3. Usa la tabella dell'@ex:rvr-dice-table per trovare $P(S \text{ è un numero primo})$.
4. Per due dadi, sia $L$ il minore dei due numeri. Trova $P(L \ge m)$ e poi $P(L = m)$, per $m = 1, \dots, 6$.
:::
