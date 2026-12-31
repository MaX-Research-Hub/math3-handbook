---
title: Involuzioni
source: content/D11-olympiad-combinatorics/07-bijections/03-bij-involutions.md
source_hash: "fa62a4b5"
translator: agent
reviewed_by: ""
---

Una biiezione dimostra che due conteggi sono uguali. Una somma alternata come $1 - 4 + 6$ è una differenza di conteggi, e una biiezione tra i termini positivi e quelli negativi ne cancella la maggior parte. Ciò che resta è il valore della somma. Il Capitolo 1 di D1 ha usato questa idea una volta: aggiungere o togliere l'elemento 1 accoppia i sottoinsiemi pari e dispari di $[n]$, quindi $\sum_k (-1)^k \binom{n}{k} = 0$ (@prop:cnt-even-odd). Questa sezione rende l'idea un metodo generale.

## Involuzioni che invertono il segno

Sia $X$ un insieme finito e assegna a ogni $x \in X$ un segno $\varepsilon(x)$, cioè $+1$ oppure $-1$. Un'involuzione di $X$ è un'applicazione $\varphi \colon X \to X$ tale che $\varphi(\varphi(x)) = x$ per ogni $x$. Un punto fisso di $\varphi$ è un $x$ tale che $\varphi(x) = x$.

::: lemma lem:bij-involution (Involuzioni che invertono il segno)
Sia $\varphi$ un'involuzione di un insieme finito segnato $X$ tale che $\varepsilon(\varphi(x)) = -\varepsilon(x)$ ogni volta che $\varphi(x) \ne x$. Allora
$$ \sum_{x \in X} \varepsilon(x) = \sum_{x \in X, \ \varphi(x) = x} \varepsilon(x) . $$ {#eq:bij-involution}
:::

::: proof
Sia $x$ un elemento con $\varphi(x) \ne x$ e sia $y = \varphi(x)$. Allora $\varphi(y) = x \ne y$, quindi nemmeno $y$ è un punto fisso e $\varphi$ manda l'insieme $\{x, y\}$ in se stesso. Così gli elementi che non sono punti fissi si raggruppano in coppie disgiunte $\{x, \varphi(x)\}$ di due elementi distinti. I due elementi di una coppia hanno segni opposti, quindi ogni coppia aggiunge 0 alla somma. Restano solo i punti fissi.
:::

In pratica l'involuzione cambia una piccola caratteristica di un oggetto, e il segno registra la parità di una cardinalità. Il lavoro consiste nel scegliere la caratteristica in modo che il cambio sia sempre possibile, tranne che su un piccolo insieme di oggetti che possiamo contare.

::: example ex:bij-partial-alternating (Somme alternate parziali)
Dimostriamo di nuovo l'identità del Capitolo 3 di D1 (@prop:bin-partial-alternating): per $n \ge 1$ e $m \ge 0$,
$$ \sum_{k=0}^{m} (-1)^k \binom{n}{k} = (-1)^m \binom{n - 1}{m} . $$
Sia $X$ l'insieme dei sottoinsiemi $S$ di $[n]$ con al più $m$ elementi, con il segno $(-1)^{\lvert S \rvert}$. Allora il primo membro è $\sum_{S \in X} \varepsilon(S)$. Sia $\varphi$ l'applicazione che toglie l'elemento 1 se c'è e lo aggiunge se non c'è, come in D1, quando il risultato è ancora in $X$. Gli unici insiemi per cui così si esce da $X$ sono gli insiemi con $m$ elementi che non contengono 1, poiché aggiungere 1 darebbe $m + 1$ elementi. Su questi insiemi sia $\varphi(S) = S$. L'applicazione cambia la cardinalità di uno, quindi inverte il segno. Ci sono $\binom{n-1}{m}$ punti fissi, ciascuno con segno $(-1)^m$, e l'@eq:bij-involution dà l'identità. La @fig:bij-involution mostra il caso $n = 4$ e $m = 2$.
:::

::: figure fig:bij-involution {fig=d11-bij-involution}
I sottoinsiemi di $\{1, 2, 3, 4\}$ con al più due elementi, in righe per cardinalità, con i segni $+$, $-$, $+$. Ogni linea unisce un insieme all'insieme che si ottiene aggiungendo o togliendo 1. I tre insiemi ombreggiati non hanno partner, poiché aggiungere 1 darebbe tre elementi. Quindi $1 - 4 + 6 = 3 = \binom{3}{2}$.
:::

## Inclusione ed esclusione

Il principio di inclusione-esclusione del Capitolo 5 di D1 (@thm:inclusion-exclusion) è una somma alternata, e un'involuzione lo dimostra in poche righe. Ricordiamo la notazione: $A_1, \dots, A_n$ sono sottoinsiemi di un insieme finito $U$, e $A_J$ è l'insieme degli elementi di $U$ che appartengono ad $A_j$ per ogni $j \in J$, con $A_\varnothing = U$.

::: proof (Una seconda dimostrazione del @thm:inclusion-exclusion)
Sia $X$ l'insieme delle coppie $(u, J)$ con $J \subseteq [n]$ e $u \in A_J$, con il segno $(-1)^{\lvert J \rvert}$. Per un $J$ fisso ci sono $\lvert A_J \rvert$ coppie, quindi $\sum_{X} \varepsilon = \sum_J (-1)^{\lvert J \rvert} \lvert A_J \rvert$, il secondo membro dell'@eq:ie-general.

Ora definiamo $\varphi$. Se $u$ appartiene ad alcuni degli insiemi $A_i$, sia $i$ il più piccolo di questi indici e sia $\varphi(u, J) = (u, J \triangle \{i\})$, la coppia in cui $i$ è stato aggiunto a $J$ o tolto da $J$. Poiché $u \in A_i$, l'elemento $u$ appartiene ancora ad $A_{J \triangle \{i\}}$, e il più piccolo indice $i$ è lo stesso per la nuova coppia, quindi $\varphi$ è un'involuzione. Cambia $\lvert J \rvert$ di uno, quindi inverte il segno. Se $u$ non appartiene a nessun $A_i$, sia $\varphi(u, J) = (u, J)$; allora $J = \varnothing$, poiché $u \in A_J$. Così i punti fissi sono le coppie $(u, \varnothing)$ con $u$ in nessuno degli $A_i$, ciascuna con segno $+1$. Per il @lem:bij-involution, la somma con i segni è il numero di questi elementi.
:::

Per le dismutazioni, sia $U$ l'insieme delle permutazioni di $[n]$ e sia $A_i$ l'insieme delle permutazioni che fissano $i$. Una permutazione che fissa tutti gli elementi di un insieme $J$ di $k$ elementi è una permutazione degli altri $n - k$ elementi, quindi $\lvert A_J \rvert = (n - k)!$. La dimostrazione diventa un enunciato sulle coppie $(\sigma, J)$, dove $J$ è un insieme di punti fissi di $\sigma$: l'involuzione aggiunge a $J$ o toglie da $J$ il più piccolo punto fisso di $\sigma$. I punti fissi dell'involuzione sono le dismutazioni, e
$$ D_n = \sum_{k=0}^{n} (-1)^k \binom{n}{k} (n - k)! = n! \sum_{k=0}^{n} \frac{(-1)^k}{k!} , $$
la formula del @thm:derangement-count.

## Una ricorrenza con una biiezione

Anche le dismutazioni soddisfano una ricorrenza con due termini precedenti, e questa ha una dimostrazione biiettiva diretta. Ricorda che $D_0 = 1$ e $D_1 = 0$.

::: proposition prop:bij-derangement-recurrence (Una ricorrenza per le dismutazioni)
Per $n \ge 2$,
$$ D_n = (n - 1) \bigl( D_{n-1} + D_{n-2} \bigr) . $$
:::

::: proof
Sia $\sigma$ una dismutazione di $[n]$ e sia $j = \sigma(n)$. Allora $j \ne n$, quindi ci sono $n - 1$ scelte per $j$. Mostriamo che per ogni $j$ ci sono $D_{n-1} + D_{n-2}$ dismutazioni con $\sigma(n) = j$, divise in due tipi secondo il valore $\sigma(j)$.

Primo tipo: $\sigma(j) = n$. Allora $(j \, n)$ è un ciclo di $\sigma$, e $\sigma$ ristretta agli altri $n - 2$ elementi è una loro dismutazione. Viceversa, una dismutazione di $[n] \setminus \{j, n\}$ insieme al ciclo $(j \, n)$ è una dismutazione di questo tipo. Quindi ce ne sono $D_{n-2}$.

Secondo tipo: $\sigma(j) \ne n$. Togli $n$ dal suo ciclo: sia $\tau(i) = \sigma(i)$ per $i \ne \sigma^{-1}(n)$, e $\tau(\sigma^{-1}(n)) = j$. Il ciclo di $n$ ha lunghezza almeno 3, quindi $\tau$ è una dismutazione di $[n - 1]$. Viceversa, da una dismutazione $\tau$ di $[n - 1]$ si risale a $\sigma$ inserendo $n$ nel ciclo di $j$, subito prima di $j$: $\sigma(\tau^{-1}(j)) = n$, $\sigma(n) = j$, e $\sigma(i) = \tau(i)$ per gli altri $i$. Allora $\sigma(j) = \tau(j) \ne n$, quindi $\sigma$ è del secondo tipo, e le due applicazioni sono inverse l'una dell'altra. Quindi ci sono $D_{n-1}$ dismutazioni di questo tipo.
:::

::: lean prop:bij-derangement-recurrence
:::

Ad esempio, $D_2 = 1 \cdot (0 + 1) = 1$, $D_3 = 2 \cdot (1 + 0) = 2$ e $D_4 = 3 \cdot (2 + 1) = 9$. La ricorrenza di D1 segue da questa. Sottrai $n D_{n-1}$ da entrambi i membri:
$$ D_n - n D_{n-1} = -\bigl( D_{n-1} - (n - 1) D_{n-2} \bigr) . $$
Quindi la differenza $D_n - n D_{n-1}$ cambia segno a ogni passo e mantiene lo stesso valore assoluto. Parte da $D_1 - D_0 = -1$, quindi $D_n = n D_{n-1} + (-1)^n$, cioè la @prop:ie-derangement-step. La biiezione tiene conto anche del segno di una permutazione, e l'@exr:bij-even-derangements la usa per confrontare le dismutazioni pari e quelle dispari.

::: check chk:bij-involutions
1. Verifica l'identità dell'@ex:bij-partial-alternating per $n = 5$ e $m = 2$, e scrivi gli insiemi che non hanno partner.
2. Nell'involuzione per le dismutazioni con $n = 3$, qual è il partner della coppia (l'identità, $\{2, 3\}$)? Quali coppie sono fisse?
3. Classifica le 9 dismutazioni di $[4]$ secondo i due tipi nella dimostrazione della @prop:bij-derangement-recurrence.
:::
