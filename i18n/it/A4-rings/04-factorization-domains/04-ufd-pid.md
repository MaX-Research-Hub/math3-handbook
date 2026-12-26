---
title: Domini a ideali principali
source: content/A4-rings/04-factorization-domains/04-ufd-pid.md
source_hash: "53591517"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha mostrato che ogni ideale di $\mathbb{Z}$ è principale (@thm:rng-ideals-of-z). La dimostrazione prendeva un elemento non nullo di valore assoluto minimo e divideva per esso. La stessa dimostrazione funziona in ogni dominio euclideo.

::: definition def:ufd-pid (Dominio a ideali principali)
Un **dominio a ideali principali**, o PID, è un dominio in cui ogni ideale è principale: ogni ideale $I$ è $(d)$ per un certo $d$ in $R$.
:::

::: lean def:ufd-pid
:::

::: theorem thm:ufd-euclidean-pid (Un dominio euclideo è un PID)
Ogni dominio euclideo è un dominio a ideali principali.
:::

::: proof
Sia $I$ un ideale del dominio euclideo $R$. Se $I = \{0\}$, allora $I = (0)$. Altrimenti, scegliamo $d \neq 0$ in $I$ con il valore minimo di $\delta$. Allora $(d) \subseteq I$. Per $a$ in $I$, dividiamo: $a = qd + r$ con $r = 0$ oppure $\delta(r) < \delta(d)$. Ora $r = a - qd$ appartiene a $I$, quindi $\delta(r) < \delta(d)$ contraddirebbe la scelta di $d$. Quindi $r = 0$ e $a \in (d)$. Quindi $I = (d)$.
:::

::: lean thm:ufd-euclidean-pid
:::

Quindi $\mathbb{Z}$, $F[x]$ e $\mathbb{Z}[i]$ sono domini a ideali principali. Ogni ideale è generato da uno qualsiasi dei suoi elementi non nulli di grandezza minima: il più piccolo intero positivo, un polinomio di grado minimo, un intero gaussiano di norma minima.

::: example ex:ufd-not-pid (Tre domini che non sono PID)
1. In $\mathbb{Z}[x]$ l'ideale $(2, x)$ non è principale (@exr:rquo-2x-not-principal).
2. In $F[x, y]$ su un campo $F$ l'ideale $(x, y)$ non è principale. Un generatore dividerebbe $x$ e $y$, quindi sarebbe una costante non nulla, e allora l'ideale conterrebbe $1$. Ma ogni elemento di $(x, y)$ ha termine noto $0$.
3. In $\mathbb{Z}[\sqrt{-5}]$ l'ideale $P = (2, 1 + \sqrt{-5})$ non è principale. Se $P = (d)$, allora $d$ divide $2$ e $1 + \sqrt{-5}$, quindi $N(d)$ divide 4 e 6, e $N(d)$ vale 1 oppure 2. Nessun elemento ha norma 2, quindi $d = \pm 1$ e $P$ è l'intero anello. Ma l'applicazione $a + b\sqrt{-5} \mapsto \overline{a + b}$ è un omomorfismo di anelli su $\mathbb{F}_2$ che manda $2$ e $1 + \sqrt{-5}$ in $\bar 0$ e $1$ in $\bar 1$. Quindi $1 \notin P$.
:::

L'applicazione nel punto 3 è un omomorfismo perché $\sqrt{-5}$ va in $\bar 1$ e $(\sqrt{-5})^2 = -5$ va in $\bar 1 = \bar 1^2$. La @sec:ufd-failure riprende l'ideale $P$.

## Massimo comune divisore e Bézout in un PID

In un PID il massimo comune divisore deriva da un ideale, senza alcun algoritmo.

::: proposition prop:ufd-pid-bezout (Massimo comune divisore in un PID)
Sia $R$ un PID e siano $a$ e $b$ elementi di $R$. Sia $d$ un generatore dell'ideale $(a, b) = \{sa + tb : s, t \in R\}$. Allora $d$ è un massimo comune divisore di $a$ e $b$, e $d = sa + tb$ per certi $s$ e $t$ in $R$.
:::

::: proof
Poiché $d \in (a, b)$, si ha $d = sa + tb$ per certi $s$ e $t$. Poiché $a \in (d)$ e $b \in (d)$, $d$ divide $a$ e $b$. Se $c$ divide $a$ e $b$, allora $c$ divide $sa + tb = d$.
:::

::: lean prop:ufd-pid-bezout
:::

Quindi «$\gcd(a, b) = 1$» significa $(a, b) = R$: una qualche combinazione $sa + tb$ è uguale a $1$. In questo caso $a$ e $b$ si dicono [[coprime|coprimi]], come in F1.

## Elementi irriducibili in un PID

In un PID gli elementi irriducibili si comportano come i primi in $\mathbb{Z}$.

::: proposition prop:ufd-pid-irreducible-maximal (Elementi irriducibili in un PID)
Sia $R$ un PID e sia $p$ un elemento irriducibile di $R$. Allora $(p)$ è un ideale massimale. Quindi $(p)$ è un ideale primo, $p$ è un elemento primo e $R/(p)$ è un campo.
:::

::: proof
Poiché $p$ non è un elemento invertibile, $(p) \neq R$. Sia $J$ un ideale con $(p) \subseteq J \subseteq R$. Allora $J = (d)$ per un certo $d$, e $p \in (d)$, quindi $p = dc$. Poiché $p$ è irriducibile, $d$ oppure $c$ è un elemento invertibile. Se $d$ è un elemento invertibile, allora $J = R$. Se $c$ è un elemento invertibile, allora $d = c^{-1}p$ e $J = (p)$. Quindi $(p)$ è massimale. Per la @prop:rquo-maximal-is-prime è primo, quindi $p$ è primo per la @prop:ufd-prime-ideal, e $R/(p)$ è un campo per il @thm:rquo-prime-maximal.
:::

::: lean prop:ufd-pid-irreducible-maximal
:::

Quindi in un dominio a ideali principali per gli elementi «irriducibile» e «primo» significano la stessa cosa, e gli ideali $(p)$ con $p$ irriducibile sono massimali. L'@exr:ufd-pid-prime-maximal dimostra che ogni ideale primo non nullo di un dominio a ideali principali è di questa forma. Per i polinomi si ottiene il risultato seguente.

::: corollary cor:ufd-polynomial-field (Gli ideali di F[x])
Sia $F$ un campo. Allora $F[x]$ è un PID. I suoi ideali primi non nulli sono gli ideali $(f)$ con $f$ irriducibile, sono tutti massimali, e ciascuno ha esattamente un generatore monico.
:::

::: proof
$F[x]$ è euclideo, quindi è un PID per il @thm:ufd-euclidean-pid. Un ideale non nullo $(f)$ è primo esattamente quando $f$ è un elemento primo (@prop:ufd-prime-ideal), il che accade esattamente quando $f$ è irriducibile, per la @prop:ufd-prime-irreducible e la @prop:ufd-pid-irreducible-maximal. Allora $(f)$ è massimale. I generatori di $(f)$ sono gli associati $cf$ con $c \neq 0$, ed esattamente uno è monico.
:::

::: lean cor:ufd-polynomial-field
:::

Ciò è coerente con la @prop:rquo-irreducible-maximal, che ha stabilito che $F[x]/(f)$ è un campo esattamente quando $f$ è irriducibile.

## Un PID senza funzione euclidea

Non tutti i PID sono euclidei. L'esempio standard è l'anello
$$ \mathbb{Z}\Bigl[\tfrac{1 + \sqrt{-19}}{2}\Bigr] = \Bigl\{ a + b \, \tfrac{1 + \sqrt{-19}}{2} : a, b \in \mathbb{Z} \Bigr\} . $$
Motzkin dimostrò nel 1949 che non ammette alcuna funzione euclidea [@motzkin1949]. Una dimostrazione che ogni suo ideale è principale richiede un criterio più debole della divisione con resto. Campoli dà una breve dimostrazione di entrambi i fatti [@campoli1988], e l'@exr:ufd-motzkin segue il ragionamento di Motzkin. Enunciamo il risultato ma non lo usiamo.

::: check chk:ufd-pid
1. Trova un generatore dell'ideale $(4, 6)$ di $\mathbb{Z}$ e dell'ideale $(x^2 - 1, x^2 - 3x + 2)$ di $\mathbb{Q}[x]$.
2. Trova un generatore dell'ideale $(5, 3 + i)$ di $\mathbb{Z}[i]$.
3. $\mathbb{Z}[i]/(3)$ è un campo? E $\mathbb{Z}[i]/(5)$?
4. Dimostra che ogni campo è un PID. Quali elementi di un campo sono irriducibili?
:::
