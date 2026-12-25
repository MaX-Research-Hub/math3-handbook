---
title: Interpretazioni
source: content/F2-logic/09-definability-theories/06-dfn-interpretations.md
source_hash: "19bab040"
translator: agent
reviewed_by: ""
---

F1 ha costruito gli interi a partire da coppie di numeri naturali e i razionali a partire da coppie di interi. Ogni passo usava solo le operazioni del sistema più piccolo per definire quello più grande. Questa sezione legge una costruzione così come un insieme di formule e mostra che le formule riportano al sistema più piccolo gli enunciati sul sistema più grande.

## La definizione

Per una struttura $\mathfrak{A}$ e $d \geq 1$ scriviamo $\bar{x}$ per un'ennupla $(x_1, \dots, x_d)$ di variabili e $\bar{a}$ per un'ennupla di elementi di $A$. Per rendere breve la definizione, supponiamo che il linguaggio $\mathcal{L}'$ della struttura da costruire abbia solo simboli di relazione. Un simbolo di funzione $f$ di arità $k$ si tratta tramite il suo grafo, la relazione $f(y_1, \dots, y_k) = y$ di arità $k + 1$.

::: definition def:dfn-interpretation (Interpretazione)
Sia $\mathfrak{A}$ una $\mathcal{L}$-struttura e $\mathfrak{B}$ una $\mathcal{L}'$-struttura. Un'**interpretazione** di $\mathfrak{B}$ in $\mathfrak{A}$ consiste in un numero $d \geq 1$ e in formule di $\mathcal{L}$ senza parametri:

1. una formula $\delta(\bar{x})$, che definisce un insieme $D \subseteq A^d$, il *dominio*;
2. una formula $\varepsilon(\bar{x}, \bar{y})$, che definisce una relazione di equivalenza $E$ su $D$;
3. per ogni simbolo di relazione $R$ di $\mathcal{L}'$ di arità $k$, una formula $\varphi_R(\bar{x}_1, \dots, \bar{x}_k)$, la cui verità su $D$ dipende solo dalle classi di $E$;

insieme a una biiezione $h$ da $D / E$ su $B$ tale che $\mathfrak{A} \models \varphi_R[\bar{a}_1, \dots, \bar{a}_k]$ se e solo se $\mathfrak{B} \models R[h[\bar{a}_1], \dots, h[\bar{a}_k]]$ per ogni $\bar{a}_i \in D$. Qui $[\bar{a}]$ è la classe di $\bar{a}$. Allora $\mathfrak{B}$ è *interpretabile* in $\mathfrak{A}$.
:::

Le formule costruiscono una copia di $\mathfrak{B}$ dentro $\mathfrak{A}$: l'universo è il quoziente $D / E$ e le relazioni sono quelle definite dalle $\varphi_R$. L'applicazione $h$ dice che questa copia è isomorfa a $\mathfrak{B}$.

::: example ex:dfn-z-in-n (Gli interi nei naturali)
Sia $\mathfrak{A} = (\mathbb{N}, +, \cdot)$ e $\mathfrak{B} = (\mathbb{Z}, +, \cdot, <)$. Prendiamo $d = 2$, così una coppia $(a, b)$ rappresenta $a - b$, come nella @def:int-pair. Sia $\delta(x_1, x_2)$ la formula $x_1 = x_1$, così che $D = \mathbb{N}^2$, e sia
$$
\varepsilon(x_1, x_2, y_1, y_2) = (x_1 + y_2 = x_2 + y_1) .
$$
Il grafo dell'addizione è definito da $x_1 + y_1 + z_2 = x_2 + y_2 + z_1$, che dice $(x_1 - x_2) + (y_1 - y_2) = z_1 - z_2$. Il grafo della moltiplicazione è definito da
$$
x_1 y_1 + x_2 y_2 + z_2 = x_1 y_2 + x_2 y_1 + z_1 ,
$$
dato che $(x_1 - x_2)(y_1 - y_2) = (x_1 y_1 + x_2 y_2) - (x_1 y_2 + x_2 y_1)$. L'ordine è definito da $\exists w \, (\neg (w = w + w) \wedge x_1 + y_2 + w = x_2 + y_1)$, che dice $x_1 - x_2 < y_1 - y_2$. L'applicazione $h[(a, b)] = a - b$ è una biiezione da $D / E$ su $\mathbb{Z}$, e il resto è verificato in F1. La @fig:dfn-interpretation mostra le classi.
:::

::: figure fig:dfn-interpretation {fig=f2-dfn-interpretation width=0.9}
Gli interi interpretati in $(\mathbb{N}, +, \cdot)$. Il dominio è l'insieme delle coppie $(a, b)$ di numeri naturali, e la formula $\varepsilon$, qui $x_1 + y_2 = x_2 + y_1$, raggruppa le coppie lungo le diagonali. Ogni diagonale è una classe, e l'applicazione $h$ la manda nel numero $a - b$ scritto alla sua estremità.
:::

::: example ex:dfn-q-in-z (I razionali negli interi)
Sia $\mathfrak{A} = (\mathbb{Z}, +, \cdot)$ e $\mathfrak{B} = (\mathbb{Q}, +, \cdot)$. Prendiamo $d = 2$, il dominio $\neg (x_2 = 0)$, dove $0$ è definito da $x + x = x$, e l'equivalenza $x_1 y_2 = x_2 y_1$, come nella @def:rat-pair. Il grafo dell'addizione è definito da $(x_1 y_2 + x_2 y_1) z_2 = x_2 y_2 z_1$ e il grafo della moltiplicazione da $x_1 y_1 z_2 = x_2 y_2 z_1$. Ogni formula toglie i denominatori di un'equazione tra frazioni.
:::

::: example ex:dfn-c-in-r (I numeri complessi nei reali)
Sia $\mathfrak{A} = (\mathbb{R}, +, \cdot)$ e $\mathfrak{B} = (\mathbb{C}, +, \cdot)$. Prendiamo $d = 2$, il dominio $\mathbb{R}^2$ e l'equivalenza $x_1 = y_1 \wedge x_2 = y_2$, così che ogni classe ha un solo elemento. Il grafo dell'addizione è definito da $z_1 = x_1 + y_1 \wedge z_2 = x_2 + y_2$ e il grafo della moltiplicazione da
$$
z_1 + x_2 y_2 = x_1 y_1 \wedge z_2 = x_1 y_2 + x_2 y_1 ,
$$
dato che $(x_1 + i x_2)(y_1 + i y_2) = (x_1 y_1 - x_2 y_2) + i (x_1 y_2 + x_2 y_1)$. L'applicazione $h(a, b) = a + i b$ è un isomorfismo della copia su $\mathbb{C}$.
:::

## Tradurre gli enunciati

Un'interpretazione trasforma ogni formula su $\mathfrak{B}$ in una formula su $\mathfrak{A}$. Sia $\psi(y_1, \dots, y_k)$ una formula di $\mathcal{L}'$, che ha solo simboli di relazione. La sua *traduzione* $\psi^*(\bar{x}_1, \dots, \bar{x}_k)$ sostituisce ogni variabile $y_i$ con un'ennupla $\bar{x}_i$ di $d$ variabili ed è definita per ricorsione:

- $(y_i = y_j)^*$ è $\varepsilon(\bar{x}_i, \bar{x}_j)$, e $R(y_{i_1}, \dots, y_{i_r})^*$ è $\varphi_R(\bar{x}_{i_1}, \dots, \bar{x}_{i_r})$;
- $\bot^* = \bot$, e la traduzione commuta con i connettivi;
- $(\exists y \, \psi)^*$ è $\exists \bar{x} \, (\delta(\bar{x}) \wedge \psi^*)$, e $(\forall y \, \psi)^*$ è $\forall \bar{x} \, (\delta(\bar{x}) \to \psi^*)$, dove $\exists \bar{x}$ sta per $\exists x_1 \cdots \exists x_d$.

::: proposition prop:dfn-interpretation-transfer (Le interpretazioni conservano gli enunciati)
Sia data un'interpretazione di $\mathfrak{B}$ in $\mathfrak{A}$. Per ogni formula $\psi(y_1, \dots, y_k)$ di $\mathcal{L}'$ e per ogni $\bar{a}_1, \dots, \bar{a}_k \in D$,
$$
\mathfrak{B} \models \psi[h[\bar{a}_1], \dots, h[\bar{a}_k]] \quad \text{se e solo se} \quad \mathfrak{A} \models \psi^*[\bar{a}_1, \dots, \bar{a}_k] .
$$
In particolare, $\mathfrak{B} \models \sigma$ se e solo se $\mathfrak{A} \models \sigma^*$, per ogni enunciato $\sigma$ di $\mathcal{L}'$.
:::

::: proof
Per induzione su $\psi$. Se $y_i = y_j$, le classi $[\bar{a}_i]$ e $[\bar{a}_j]$ sono uguali esattamente quando vale $\varepsilon$, e $h$ è iniettiva. Per $R$ si tratta della condizione su $\varphi_R$ nella @def:dfn-interpretation. I connettivi sono immediati. Per $\exists y \, \psi$: il membro di sinistra vale quando qualche $b \in B$ soddisfa $\psi$. Poiché $h$ è suriettiva, $b = h[\bar{a}]$ per un certo $\bar{a} \in D$, e per induzione questo è il membro di destra. Il caso di $\forall$ è analogo.
:::

La traduzione $\sigma \mapsto \sigma^*$ è calcolata da un programma a partire dalle formule dell'interpretazione, che sono in numero finito. Quindi un programma che decide $\operatorname{Th}(\mathfrak{A})$ ne dà uno che decide $\operatorname{Th}(\mathfrak{B})$: traduci $\sigma$, poi decidi $\sigma^*$. Letto al contrario: se $\operatorname{Th}(\mathfrak{B})$ non è decidibile, allora nemmeno $\operatorname{Th}(\mathfrak{A})$ lo è. F5 rende precisa questa idea, e noi la usiamo in questa forma.

A. Tarski dimostrò che $\operatorname{Th}(\mathbb{R}, +, \cdot, 0, 1)$ è decidibile [@tarski1951]. Per l'@ex:dfn-c-in-r, anche $\operatorname{Th}(\mathbb{C}, +, \cdot)$ lo è. Nel senso opposto, il Capitolo 11 dimostra che $\operatorname{Th}(\mathbb{N}, +, \cdot)$ non è decidibile. I numeri naturali sono interpretabili in $(\mathbb{Z}, +, \cdot)$ con $d = 1$: per il teorema di Lagrange i numeri naturali sono le somme di quattro quadrati di interi, quindi il dominio $\exists u \, \exists v \, \exists w \, \exists t \, (x = u u + v v + w w + t t)$ è $\mathbb{N}$. Quindi nemmeno $\operatorname{Th}(\mathbb{Z}, +, \cdot)$ è decidibile.

::: check chk:dfn-interpretations
1. Nell'@ex:dfn-z-in-n, quali coppie rappresentano l'intero $-2$?
2. Perché l'interpretazione di $\mathbb{C}$ in $\mathbb{R}$ non ha bisogno di alcuna equivalenza diversa dall'uguaglianza?
3. Scrivi la traduzione dell'enunciato $\forall y \, \exists z \, (y < z)$ su $(\mathbb{Z}, <)$ tramite le formule dell'@ex:dfn-z-in-n.
:::
