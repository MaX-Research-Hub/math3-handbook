---
title: La scomposizione nei domini noetheriani
source: content/A4-rings/11-noetherian-rings/06-noeth-factorization.md
source_hash: "9baef84a"
translator: agent
reviewed_by: ""
---

## Le scomposizioni esistono

Il Capitolo 4 ha dimostrato che ogni dominio a ideali principali è un dominio a fattorizzazione unica in due passi. Il primo passo ha mostrato che esistono scomposizioni in elementi irriducibili, a partire dalla condizione della catena del @lem:ufd-ascending-principal. Solo quel passo usa la condizione della catena, quindi funziona in ogni dominio noetheriano.

::: proposition prop:noeth-factorization-exists (Esistenza delle scomposizioni)
Sia $R$ un dominio noetheriano. Ogni elemento di $R$ non nullo e non invertibile è un prodotto di elementi irriducibili.
:::

::: proof
Sia $\mathcal{S}$ l'insieme degli ideali principali $(a)$ tali che $a$ è non nullo, non invertibile e non è un prodotto di elementi irriducibili. Supponiamo che $\mathcal{S}$ non sia vuoto. Per il @thm:noeth-equivalent ha un elemento massimale $(a)$. Allora $a$ non è irriducibile, quindi $a = bc$ con $b$ e $c$ non invertibili. Entrambi sono non nulli, e $(a) \subseteq (b)$. L'inclusione è stretta: se $(a) = (b)$, allora $a$ e $b$ sono associati per la @prop:ufd-associates-ideal, e $c$ sarebbe un elemento invertibile. Allo stesso modo $(a) \subsetneq (c)$. Per la massimalità di $(a)$, gli ideali $(b)$ e $(c)$ non appartengono a $\mathcal{S}$. Quindi $b$ e $c$ sono prodotti di elementi irriducibili, e allo stesso modo $a = bc$. Ciò contraddice $(a) \in \mathcal{S}$.
:::

::: lean prop:noeth-factorization-exists
:::

La dimostrazione è quella del Capitolo 4 nel linguaggio degli elementi massimali. Usa solo ideali principali, quindi funziona in ogni dominio in cui le catene ascendenti di ideali principali si fermano.

## Noetheriano e dominio a fattorizzazione unica sono condizioni diverse

La proposizione dà l'esistenza, e nulla di più. L'anello $\mathbb{Z}[\sqrt{-5}] \cong \mathbb{Z}[x]/(x^2 + 5)$ è noetheriano per l'@ex:noeth-algebras. Quindi ogni elemento non nullo e non invertibile di esso è un prodotto di elementi irriducibili, senza l'argomento della norma del Capitolo 4. Ma $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ ha due scomposizioni diverse per la @prop:ufd-sqrt-minus-five, quindi $\mathbb{Z}[\sqrt{-5}]$ non è un dominio a fattorizzazione unica.

Nel verso opposto, sia $R = F[x_1, x_2, \dots]$ con infinite variabili su un campo $F$. Non è noetheriano, come nell'@ex:noeth-infinitely-many. Ma è un dominio a fattorizzazione unica. Ogni polinomio $f$ coinvolge solo un numero finito di variabili, quindi appartiene a un certo $F[x_1, \dots, x_n]$, che è un dominio a fattorizzazione unica per il @cor:pring-z-ufd. Se $f = gh$ in $R$ e $x_k$ con $k > n$ compare in $g$ o in $h$, consideriamo $g$ e $h$ come polinomi in $x_k$ a coefficienti nel dominio dei polinomi nelle altre variabili. I loro gradi in $x_k$ si sommano per la @prop:pring-degree, quindi $f$ coinvolgerebbe $x_k$. Quindi ogni scomposizione di $f$ in $R$ ha luogo in $F[x_1, \dots, x_n]$. Gli elementi invertibili di entrambi gli anelli sono le costanti non nulle. Quindi le scomposizioni di $f$ in $R$ sono le sue scomposizioni nel dominio a fattorizzazione unica $F[x_1, \dots, x_n]$, e sono uniche.

In un dominio a fattorizzazione unica le catene ascendenti di ideali principali si fermano: un passo stretto $(a) \subsetneq (b)$ riduce il numero di fattori irriducibili. Ma altri ideali possono formare catene che non si fermano, come $(x_1) \subsetneq (x_1, x_2) \subsetneq \cdots$ in $R$. La tabella confronta alcuni anelli.

| Anello | Noetheriano | Dominio a fattorizzazione unica | Dominio a ideali principali |
|---|---|---|---|
| $\mathbb{Z}$, $F[x]$, $\mathbb{Z}[i]$ | sì | sì | sì |
| $\mathbb{Z}[x]$, $F[x, y]$ | sì | sì | no |
| $\mathbb{Z}[\sqrt{-5}]$ | sì | no | no |
| $F[x_1, x_2, \dots]$ | no | sì | no |

## Ideali massimali senza il lemma di Zorn

La @prop:rquo-maximal-exists mette ogni ideale proprio dentro un ideale massimale, usando il lemma di Zorn. In un anello noetheriano la condizione della catena fa il lavoro.

::: proposition prop:noeth-maximal-ideal (Ideali massimali in un anello noetheriano)
Sia $R$ un anello noetheriano e $I \neq R$ un ideale. Allora $I$ è contenuto in un ideale massimale di $R$.
:::

::: proof
L'insieme degli ideali propri che contengono $I$ non è vuoto, poiché contiene $I$. Per il @thm:noeth-equivalent ha un elemento massimale $M$. Un ideale $J$ con $M \subsetneq J \subsetneq R$ sarebbe un elemento più grande dell'insieme. Quindi $M$ è un ideale massimale.
:::

::: lean prop:noeth-maximal-ideal
:::

La dimostrazione del @thm:noeth-equivalent ha fatto una successione di scelte, con l'assioma della scelta dipendente. Questo è più debole dell'assioma della scelta, di cui il lemma di Zorn ha bisogno.

::: check chk:noeth-factorization
1. L'anello $\mathbb{Z}[x]/(x^2)$ è noetheriano. La @prop:noeth-factorization-exists si applica a esso?
2. In $F[x_1, x_2, \dots]$, la catena $(x_1) \subsetneq (x_1, x_2) \subsetneq \cdots$ non si ferma mai. Perché questo non contraddice l'esistenza delle scomposizioni?
3. Trova un ideale massimale di $\mathbb{Z}[x]$ che contenga $(6, x)$.
:::
