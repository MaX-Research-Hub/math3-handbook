---
title: I numeri naturali e l'induzione
source: content/F1-proofs/07-induction/01-natural-numbers.md
source_hash: "fc6377e0"
translator: agent
reviewed_by: ""
---

Somma i primi numeri dispari e guarda i risultati:
$$ 1 = 1, \quad 1 + 3 = 4, \quad 1 + 3 + 5 = 9, \quad 1 + 3 + 5 + 7 = 16, \quad 1 + 3 + 5 + 7 + 9 = 25 . $$
I risultati sono i quadrati $1, 4, 9, 16, 25$. Sembra che la somma dei primi $n$ numeri dispari sia $n^2$ per ogni $n$. Cinque casi non dimostrano questo, e nemmeno mille lo farebbero: gli schemi possono interrompersi. I numeri $n^2 + n + 41$ per $n = 0, 1, 2, \dots$ sono $41, 43, 47, 53, 61, 71, \dots$, e ognuno di essi è primo fino a $n = 39$. Ma per $n = 40$ il valore è $1600 + 40 + 41 = 1681 = 41^2$, che non è primo, come ha mostrato l'@ex:pf-euler-fails. Questa sezione fornisce un metodo che copre tutti i numeri naturali in una volta sola, dopo aver fissato che cosa sono.

## I numeri naturali

Conosci i numeri naturali perché li usi per contare: si parte da 0 e si aggiunge 1 più volte. I fatti che seguono sono quelli che usano le dimostrazioni di questo libro. Il Capitolo 11 parte da essi e costruisce l'aritmetica di $\mathbb{N}$.

::: definition def:natural-numbers (I numeri naturali)
I **numeri naturali** sono i numeri $0, 1, 2, 3, \dots$, e $\mathbb{N}$ è il loro insieme. Per ogni $n \in \mathbb{N}$, il numero $n + 1$ è il **successore** di $n$. Usiamo queste proprietà.

1. $0 \in \mathbb{N}$, e se $n \in \mathbb{N}$, allora $n + 1 \in \mathbb{N}$.
2. $0$ non è il successore di un numero naturale: $n + 1 \neq 0$ per ogni $n \in \mathbb{N}$.
3. Numeri diversi hanno successori diversi: se $n + 1 = m + 1$, allora $n = m$.
4. Se un insieme $S \subseteq \mathbb{N}$ contiene 0 e contiene $n + 1$ ogni volta che contiene $n$, allora $S = \mathbb{N}$.
:::

In questo libro, e in ogni volume della serie, i numeri naturali partono da 0. Molti libri li fanno partire da 1. Lean e la sua libreria Mathlib li fanno partire da 0, come facciamo noi. Quando un enunciato richiede i numeri positivi, scriviamo $n \geq 1$.

La proprietà 4 dice che $\mathbb{N}$ non ha elementi in più. Parti da 0 e prendi successori: ottieni 0, poi 1, poi 2, e così via, e ogni numero naturale compare a un certo passo. Un insieme che contiene 0 ed è chiuso rispetto al passo «aggiungi 1» deve contenere ogni numero che compare, cioè tutto $\mathbb{N}$. Ecco un insieme in cui la proprietà 4 non vale. Sia $T$ l'insieme dei numeri $0, 1, 2, \dots$ insieme alle metà $\tfrac12, \tfrac32, \tfrac52, \dots$, con il successore $x + 1$ come prima. Allora $T$ ha le proprietà da 1 a 3, con $T$ al posto di $\mathbb{N}$. Ma il suo sottoinsieme $\{0, 1, 2, \dots\}$ contiene 0 ed è chiuso rispetto all'aggiungere 1, e non è tutto $T$. Le metà sono elementi in più che nessuna catena di passi da 0 raggiunge, e la proprietà 4 è la regola che le esclude.

Usiamo anche l'aritmetica e l'ordine di $\mathbb{N}$ che conosci dalla scuola: addizione e moltiplicazione con le loro regole, e $m \leq n$ quando $n = m + k$ per un certo $k \in \mathbb{N}$.

## Il principio di induzione

La proprietà 4 parla di insiemi. Nella maggior parte dei casi vogliamo dimostrare un enunciato $P(n)$ per ogni $n$, come «$1 + 3 + \dots + (2n - 1) = n^2$». Il passo dagli insiemi agli enunciati è breve: prendi l'insieme dei numeri per cui l'enunciato vale.

::: theorem thm:induction (Il principio di induzione)
Sia $P(n)$ un enunciato su un numero naturale $n$. Supponiamo che

1. $P(0)$ sia vero, e
2. per ogni $k \in \mathbb{N}$, se $P(k)$ è vero, allora $P(k + 1)$ è vero.

Allora $P(n)$ è vero per ogni $n \in \mathbb{N}$.
:::

::: proof
Sia $S = \{n \in \mathbb{N} \mid P(n) \text{ è vero}\}$. Per la prima ipotesi, $0 \in S$. Sia $k \in S$. Allora $P(k)$ è vero, quindi $P(k + 1)$ è vero per la seconda ipotesi, e $k + 1 \in S$. Quindi $S$ contiene 0 e contiene $k + 1$ ogni volta che contiene $k$. Per la proprietà 4 della @def:natural-numbers, $S = \mathbb{N}$. Quindi $P(n)$ è vero per ogni $n \in \mathbb{N}$.
:::

::: lean thm:induction
:::

Una dimostrazione che usa il @thm:induction è una **dimostrazione per induzione**. Ha due parti. Il **caso base** è la dimostrazione di $P(0)$. Il **passo induttivo** è la dimostrazione dell'implicazione $P(k) \Rightarrow P(k + 1)$ per un $k$ arbitrario. Nel passo induttivo supponiamo $P(k)$ e deduciamo $P(k + 1)$. L'ipotesi $P(k)$ è l'**ipotesi induttiva**. Non è l'affermazione che $P(k)$ sia vero per ogni $k$. È l'ipotesi di un'implicazione, che dimostriamo nel modo diretto del Capitolo 3: si suppone l'ipotesi e si deduce la tesi. Queste sono le due parti della @fig:dominoes: la spinta è il caso base, e la distanza tra le tessere è il passo induttivo.

::: example ex:ind-first-proof (Le potenze di 2 crescono)
Dimostriamo che $2^n \geq n + 1$ per ogni $n \in \mathbb{N}$. Sia $P(n)$ l'enunciato $2^n \geq n + 1$.

Caso base. $2^0 = 1 \geq 0 + 1$, quindi $P(0)$ è vero.

Passo induttivo. Sia $k \in \mathbb{N}$  e supponiamo $P(k)$, cioè $2^k \geq k + 1$. Allora
$$ 2^{k+1} = 2 \cdot 2^k \geq 2(k + 1) = 2k + 2 \geq k + 2 , $$
dove la prima disuguaglianza usa l'ipotesi induttiva e l'ultima usa $k \geq 0$. Quindi $2^{k+1} \geq (k + 1) + 1$, che è $P(k + 1)$.

Per il @thm:induction, $2^n \geq n + 1$ per ogni $n \in \mathbb{N}$.
:::

## Partire da un altro numero

Alcuni enunciati sono falsi per i primi numeri e veri da un certo punto in poi. La disuguaglianza $2^n > 2n$ non vale per $n = 1$ e $n = 2$, e vale per $n = 0$ e per ogni $n \geq 3$. L'induzione può partire da qualsiasi numero naturale.

::: corollary cor:ind-start-at-m (Induzione da un numero di partenza)
Sia $m \in \mathbb{N}$, e sia $P(n)$ un enunciato su un numero naturale $n$. Supponiamo che $P(m)$ sia vero, e che per ogni $k \geq m$, se $P(k)$ è vero, allora $P(k + 1)$ è vero. Allora $P(n)$ è vero per ogni $n \geq m$.
:::

::: proof
Sia $Q(j)$ l'enunciato $P(m + j)$, per $j \in \mathbb{N}$. Allora $Q(0)$ è $P(m)$, che è vero. Se $Q(j)$ è vero, allora $P(m + j)$ è vero con $m + j \geq m$, quindi $P(m + j + 1)$ è vero per ipotesi, e questo è $Q(j + 1)$. Per il @thm:induction, $Q(j)$ è vero per ogni $j \in \mathbb{N}$. Ogni $n \geq m$ ha la forma $n = m + j$ con $j \in \mathbb{N}$, quindi $P(n)$ è vero.
:::

::: example ex:ind-start-at-three (Una disuguaglianza da 3 in poi)
Dimostriamo $2^n > 2n$ per ogni $n \geq 3$. Caso base: $2^3 = 8 > 6$. Passo induttivo: sia $k \geq 3$ con $2^k > 2k$. Allora $2^{k+1} = 2 \cdot 2^k > 4k = 2k + 2k \geq 2k + 2$, poiché $2k \geq 6 \geq 2$. Quindi $2^{k+1} > 2(k + 1)$. Per il @cor:ind-start-at-m la disuguaglianza vale per ogni $n \geq 3$.
:::

::: pitfall pit:ind-no-base-case
Un passo induttivo senza caso base non dimostra nulla. Sia $P(n)$ l'enunciato falso $n = n + 1$. Il passo induttivo funziona: se $k = k + 1$, aggiungendo 1 a entrambi i membri si ottiene $k + 1 = k + 2$, che è $P(k + 1)$. Ma $P(0)$ dice $0 = 1$, che è falso, quindi nessuna tessera cade mai. Controlla il caso base ogni volta, anche quando sembra troppo facile per meritarlo.
:::

::: check chk:ind-principle
1. Nella dimostrazione del @thm:induction, qual è l'insieme $S$, e quale proprietà di $\mathbb{N}$ mostra che $S = \mathbb{N}$?
2. Dimostra per induzione che $3^n \geq 2n + 1$ per ogni $n \in \mathbb{N}$.
3. Uno studente dimostra $P(5)$ e dimostra $P(k) \Rightarrow P(k + 1)$ per ogni $k \geq 5$. Per quali $n$ questo dimostra $P(n)$?
:::
