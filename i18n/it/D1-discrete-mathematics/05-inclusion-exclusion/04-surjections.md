---
title: Suriezioni
source: content/D1-discrete-mathematics/05-inclusion-exclusion/04-surjections.md
source_hash: "365a9584"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha contato tutte le funzioni da un insieme di $n$ elementi a uno di $k$ elementi, e il Capitolo 2 ha contato quelle iniettive. Le funzioni [[surjective|suriettive]], ovvero cioè quelle che raggiungono tutto l'insieme di arrivo, sono rimaste in sospeso: nella tabella dei dodici modi la loro casella rimandava a questo capitolo. Il principio di inclusione-esclusione la riempie.

## I numeri di suriezione

Il numero di suriezioni da un insieme $X$ su un insieme $Y$ dipende solo da $\lvert X \rvert$ e $\lvert Y \rvert$: le biiezioni $X \to [n]$ e $Y \to [k]$ trasformano ogni suriezione $X \to Y$ in una suriezione $[n] \to [k]$, e viceversa. Perciò basta contare le suriezioni da $[n]$ su $[k]$.

::: definition def:surjection-count (Numero di suriezioni)
Per interi $n, k \ge 0$, il **numero di suriezioni** $\operatorname{Sur}(n, k)$ è il numero di funzioni suriettive da $[n]$ su $[k]$.
:::

::: lean def:surjection-count
:::

Una funzione da $[3]$ a $[2]$ è suriettiva a meno che non sia costante, quindi $\operatorname{Sur}(3, 2) = 2^3 - 2 = 6$. Se $n < k$, una funzione da $[n]$ assume al più $n$ valori, quindi $\operatorname{Sur}(n, k) = 0$. Una suriezione da $[n]$ su $[n]$ è una biiezione, quindi $\operatorname{Sur}(n, n) = n!$. Inoltre $\operatorname{Sur}(0, 0) = 1$, la funzione vuota, mentre $\operatorname{Sur}(n, 0) = 0$ per $n \ge 1$.

::: theorem thm:surjection-count (Conteggio delle suriezioni)
Per interi $n, k \ge 0$,
$$ \operatorname{Sur}(n, k) = \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n . $$ {#eq:ie-surjections}
:::

::: proof
Sia $U$ l'insieme di tutte le funzioni da $[n]$ a $[k]$; ce ne sono $k^n$ per il @thm:count-functions. Per $i \in [k]$ sia $A_i$ l'insieme delle funzioni che non assumono il valore $i$. Una funzione è suriettiva esattamente quando non appartiene a nessuno degli $A_i$. Per $J \subseteq [k]$, le funzioni in $A_J$ omettono ogni valore in $J$, quindi sono le funzioni da $[n]$ a $[k] \setminus J$, e $\lvert A_J \rvert = (k - \lvert J \rvert)^n$. Questo dipende solo da $\lvert J \rvert$, e il @cor:ie-symmetric dà l'@eq:ie-surjections.
:::

::: lean thm:surjection-count
:::

Per quattro palline in tre scatole senza alcuna scatola vuota, l'@eq:ie-surjections dà $3^4 - 3 \cdot 2^4 + 3 \cdot 1^4 - 0 = 81 - 48 + 3 = 36$. I primi valori di $\operatorname{Sur}(n, k)$ per $1 \le k \le n \le 5$ sono nella tabella seguente.

| | $k = 1$ | $k = 2$ | $k = 3$ | $k = 4$ | $k = 5$ |
| --- | --- | --- | --- | --- | --- |
| $n = 1$ | 1 | | | | |
| $n = 2$ | 1 | 2 | | | |
| $n = 3$ | 1 | 6 | 6 | | |
| $n = 4$ | 1 | 14 | 36 | 24 | |
| $n = 5$ | 1 | 30 | 150 | 240 | 120 |

I casi $n < k$ e $n = k$ del teorema danno due identità difficili da vedere dalle somme stesse.

::: corollary cor:ie-surjection-identities (Due identità)
Per interi $k \ge 1$ e $0 \le n < k$,
$$ \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n = 0 , \qquad \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^k = k! . $$
:::

::: lean cor:ie-surjection-identities
:::

Per $k = 3$, la seconda identità si legge $27 - 3 \cdot 8 + 3 \cdot 1 - 0 = 6$.

## Numeri di Stirling di seconda specie

Una suriezione $f$ da $[n]$ su $[k]$ suddivide $[n]$ nei $k$ blocchi $f^{-1}(1), \dots, f^{-1}(k)$, ciascuno non vuoto. Nei dodici modi del Capitolo 2 questa è la casella delle palline distinte e delle scatole distinte, con almeno una pallina in ogni scatola. Se dimentichiamo i nomi delle scatole, resta solo la suddivisione: una partizione di $[n]$ in $k$ blocchi non vuoti. Il numero di queste partizioni è il numero di Stirling di seconda specie $S(n, k)$, studiato nel Capitolo 8 (@def:stirling-second).

::: proposition prop:ie-stirling-formula (Una formula per $S(n, k)$)
Per interi $n, k \ge 0$, $\operatorname{Sur}(n, k) = k! \, S(n, k)$, e quindi
$$ S(n, k) = \frac{1}{k!} \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n . $$
:::

::: proof
Associa a ogni suriezione $f$ la partizione $\{ f^{-1}(1), \dots, f^{-1}(k) \}$ di $[n]$. Ogni partizione in $k$ blocchi non vuoti deriva da esattamente $k!$ suriezioni, una per ogni modo di assegnare ai $k$ blocchi i $k$ nomi $1, \dots, k$ (una biiezione dall'insieme dei blocchi a $[k]$, @thm:count-permutations). La regola di divisione, @prop:sel-division-rule, dà $\operatorname{Sur}(n, k) = k! \, S(n, k)$. Poi usa l'@eq:ie-surjections.
:::

::: lean prop:ie-stirling-formula
:::

La @fig:ie-surjections mostra il caso $n = 4$, $k = 3$: sei partizioni, ciascuna con i nomi dei blocchi scelti in $3! = 6$ modi, danno le 36 suriezioni.

::: figure fig:ie-surjections {fig=d1-surjection-boxes width=0.8}
Le sei partizioni delle palline $1, 2, 3, 4$ in tre blocchi non vuoti; in ciascuna, un blocco contiene due palline. Quindi $S(4, 3) = 6$, e dare ai blocchi i nomi $a$, $b$, $c$ in $3!$ modi dà $\operatorname{Sur}(4, 3) = 36$.
:::

::: example ex:ie-toys (Giocattoli per tre bambini)
Sei giocattoli distinti vengono distribuiti a tre bambini in modo che ogni bambino ne riceva almeno uno. Una distribuzione è una suriezione dai giocattoli ai bambini, quindi ci sono
$$ \operatorname{Sur}(6, 3) = 3^6 - 3 \cdot 2^6 + 3 \cdot 1^6 = 729 - 192 + 3 = 540 $$
distribuzioni. Se invece i giocattoli vengono messi in tre sacchetti identici, senza sacchetto vuoto e senza distinguere i sacchetti, ci sono $S(6, 3) = 540 / 6 = 90$ modi.
:::

::: example ex:ie-two-blocks (Due blocchi)
Per $k = 2$ la formula dà $S(n, 2) = \frac12 (2^n - 2) = 2^{n-1} - 1$ per $n \ge 1$. Un conteggio diretto conferma: una partizione di $[n]$ in due blocchi è determinata dal blocco $B$ che non contiene $n$, e $B$ può essere qualsiasi sottoinsieme non vuoto di $[n - 1]$, il che dà $2^{n-1} - 1$ scelte.
:::

La formula della @prop:ie-stirling-formula contiene segni e una divisione, quindi non è un buon modo per vedere che $S(n, k)$ è un intero non negativo. Il Capitolo 8 dà una ricorrenza per $S(n, k)$ con sole addizioni, e una tabella dei suoi valori.

::: check chk:ie-surjections
1. Calcola $\operatorname{Sur}(4, 2)$ dall'@eq:ie-surjections e verifica con un conteggio diretto.
2. Calcola $\operatorname{Sur}(5, 3)$ e $S(5, 3)$.
3. In quanti modi si possono dividere 5 persone in 3 squadre non vuote chiamate Rossa, Verde e Blu?
:::
