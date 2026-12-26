---
title: Il gruppo alternato
source: content/A3-groups/06-symmetric-alternating/05-alt-alternating.md
source_hash: "88f3a681"
translator: agent
reviewed_by: ""
---

Il gruppo alternato $A_n$ ha indice 2 in $S_n$. Questa sezione ne trova dei generatori e le classi di coniugio. Sono gli strumenti per la dimostrazione di semplicità nella sezione successiva.

## I cicli di lunghezza tre generano

Un 3-ciclo è pari, per la @prop:alt-sign-hom. I prodotti di due trasposizioni sono 3-cicli o prodotti di 3-cicli. Se le due trasposizioni hanno un punto in comune,
$$ (a\ b)(a\ c) = (a\ c\ b) , $$
e se sono disgiunte,
$$ (a\ b)(c\ d) = (a\ b\ c)(b\ c\ d) . $$
Per verificare la seconda regola, segui i punti da destra a sinistra: $a \mapsto a \mapsto b$, $b \mapsto c \mapsto a$, $c \mapsto d \mapsto d$ e $d \mapsto b \mapsto c$.

::: proposition prop:alt-three-cycles-generate (I 3-cicli generano)
Per $n \geq 3$, i 3-cicli generano $A_n$.
:::

::: proof
I 3-cicli appartengono ad $A_n$. Viceversa, sia $\sigma \in A_n$. Per la @prop:alt-transpositions-generate e la @prop:alt-sign-hom, $\sigma$ è un prodotto di un numero pari di trasposizioni. Raggruppiamole a coppie da sinistra. Una coppia con fattori uguali è $e$, una coppia con un punto in comune è un 3-ciclo, e una coppia di trasposizioni disgiunte è un prodotto di due 3-cicli, per le due regole sopra. Quindi $\sigma$ è un prodotto di 3-cicli.
:::

L'@exr:alt-three-cycles-proof mostra che bastano meno 3-cicli: gli $n - 2$ cicli $(1\ 2\ k)$ per $k = 3, \dots, n$ generano $A_n$.

## Classi del gruppo alternato

Poiché $A_n$ è normale in $S_n$, un coniugato di una permutazione pari è pari. Quindi ogni classe di $S_n$ è contenuta in $A_n$ oppure non lo tocca. Ma due permutazioni pari coniugate in $S_n$ possono non essere coniugate in $A_n$, poiché tutte le permutazioni che le coniugano l'una nell'altra possono essere dispari. In $A_4$, i 3-cicli $(1\ 2\ 3)$ e $(1\ 3\ 2)$ ne sono un esempio, come mostriamo ora.

::: proposition prop:alt-class-split (Classi che si spezzano)
Sia $n \geq 2$ e $\sigma \in A_n$, e sia $K$ la classe di $\sigma$ in $S_n$.

1. Se il centralizzatore $C_{S_n}(\sigma)$ contiene una permutazione dispari, allora $K$ è una sola classe di $A_n$.
2. Se $C_{S_n}(\sigma) \subseteq A_n$, allora $K$ è l'unione di due classi di $A_n$, ciascuna con $|K|/2$ elementi.
:::

::: proof
Sia $C = C_{S_n}(\sigma)$. Il centralizzatore di $\sigma$ in $A_n$ è $C \cap A_n$, quindi per la @prop:act-class-size la classe di $\sigma$ in $A_n$ ha $[A_n : C \cap A_n]$ elementi.

1. Se $C$ contiene una permutazione dispari, il segno manda $C$ su tutto $\{1, -1\}$ con nucleo $C \cap A_n$, quindi $|C \cap A_n| = |C|/2$. Allora la classe di $\sigma$ in $A_n$ ha $(n!/2)/(|C|/2) = n!/|C| = |K|$ elementi. Questa classe sta in $K$, quindi coincide con $K$.
2. Se $C \subseteq A_n$, la classe di $\sigma$ in $A_n$ ha $(n!/2)/|C| = |K|/2$ elementi. Sia $t = (1\ 2)$. Ogni elemento di $S_n$ è $a$ oppure $at$ con $a \in A_n$, quindi ogni elemento di $K$ è $a\sigma a^{-1}$ oppure $a(t\sigma t^{-1})a^{-1}$. Quindi $K$ è l'unione delle classi di $\sigma$ e di $t\sigma t^{-1}$ in $A_n$. Entrambe hanno $|K|/2$ elementi, poiché il coniugio per $t$ è un automorfismo di $A_n$ che manda una classe sull'altra. Poiché la classe di $\sigma$ non è tutto $K$, le due classi sono diverse.
:::

Il centralizzatore è facile da determinare tramite il tipo di ciclo. Se $\sigma$ ha un ciclo di lunghezza pari, tale ciclo commuta con $\sigma$ ed è dispari. Se $\sigma$ ha due cicli della stessa lunghezza dispari $k$, punti fissi inclusi, allora il prodotto delle $k$ trasposizioni che li scambiano punto per punto commuta con $\sigma$, ed è dispari. In entrambi i casi la classe non si spezza. Se le lunghezze dei cicli sono dispari e distinte, la formula della @prop:alt-class-size dà $|C_{S_n}(\sigma)| = \prod k$, il prodotto delle lunghezze. Le potenze dei cicli di $\sigma$ danno già altrettanti elementi del centralizzatore, tutti pari. Quindi la classe si spezza esattamente quando le lunghezze dei cicli di $\sigma$ sono dispari e distinte.

::: example ex:alt-classes-a4 (Le classi di $A_4$)
Le classi pari di $S_4$ hanno tipi $1+1+1+1$, $2+2$ e $3+1$, con $1$, $3$ e $8$ elementi. Il tipo $2 + 2$ ha cicli di lunghezza pari, quindi la sua classe resta intera. Il tipo $3 + 1$ ha lunghezze dispari distinte, quindi la sua classe si spezza in due classi di 4 elementi:
$$ \{ (1\ 2\ 3), (1\ 4\ 2), (1\ 3\ 4), (2\ 4\ 3) \} \quad\text{e}\quad \{ (1\ 3\ 2), (1\ 2\ 4), (1\ 4\ 3), (2\ 3\ 4) \} . $$
Quindi $A_4$ ha equazione delle classi $12 = 1 + 3 + 4 + 4$. In particolare $(1\ 2\ 3)$ e $(1\ 3\ 2)$ non sono coniugati in $A_4$. L'unione delle prime due classi è il gruppo $V = \{ e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3) \}$, quindi $V$ è normale in $A_4$.
:::

::: example ex:alt-classes-a5 (Le classi di $A_5$)
Le classi pari di $S_5$ hanno i tipi $1+1+1+1+1$, $2+2+1$, $3+1+1$ e $5$ (@fig:alt-classes-s5). Il tipo $2 + 2 + 1$ ha cicli di lunghezza pari e il tipo $3 + 1 + 1$ ha due punti fissi, quindi queste classi restano intatte, con 15 e 20 elementi. Il tipo $5$ ha una sola lunghezza, dispari, quindi i 24 5-cicli si spezzano in due classi di 12. Per esempio, $(1\ 2\ 3\ 4\ 5)$ e $(1\ 3\ 5\ 2\ 4) = (1\ 2\ 3\ 4\ 5)^2$ appartengono a classi diverse di $A_5$ (@exr:alt-inverse-conjugate). Quindi $A_5$ ha l'equazione delle classi
$$ 60 = 1 + 15 + 20 + 12 + 12 . $$ {#eq:alt-a5-classes}
:::

::: check chk:alt-alternating
1. Scrivi $(1\ 2)(3\ 4)(1\ 5)(2\ 3)$ come prodotto di 3-cicli.
2. La classe di $(1\ 2\ 3)(4\ 5\ 6)$ in $S_6$ si spezza in $A_6$?
3. La classe di $(1\ 2\ 3\ 4\ 5\ 6\ 7)$ in $S_7$ si spezza in $A_7$? Quanto sono grandi le parti?
:::
