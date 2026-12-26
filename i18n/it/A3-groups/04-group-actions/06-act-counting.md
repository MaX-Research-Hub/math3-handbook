---
title: Contare con le orbite
source: content/A3-groups/04-group-actions/06-act-counting.md
source_hash: "718fbd98"
translator: agent
reviewed_by: ""
---

Colora alcune caselle di una griglia 2 per 2. Ci sono $2^4 = 16$ modi. Se puoi ruotare la griglia, quanti motivi diversi ci sono? La @fig:act-square-colourings classifica i 16 motivi nelle orbite del gruppo di rotazione $\mathbb{Z}/4$, e ce ne sono 6. Le orbite hanno dimensioni diverse: 1, 4, 4, 2, 4 e 1, quindi non puoi dividere 16 per 4. Questa sezione conta le orbite senza elencarle.

::: figure fig:act-square-colourings {fig=a3-act-square-colourings width=0.95}
I 16 modi di colorare le caselle di una griglia 2 per 2, raggruppati nelle 6 orbite del gruppo delle rotazioni. Due motivi stanno nella stessa orbita quando una rotazione trasforma uno nell'altro. Le orbite hanno dimensioni 1, 4, 4, 2, 4 e 1.
:::

## Lemma di Burnside

Conta le coppie $(g, x)$ con $g \cdot x = x$ in due modi. Per gli elementi del gruppo, ogni $g$ fornisce $|X^g|$ coppie. Per i punti, ogni $x$ fornisce $|G_x|$ coppie, e $|G_x| = |G| / |G \cdot x|$ per il @thm:act-orbit-stabilizer. Quindi ogni orbita $O$ fornisce $\sum_{x \in O} |G|/|O| = |G|$ coppie, lo stesso numero per ogni orbita. Questo è il **lemma di Burnside**.

::: theorem thm:act-burnside (Lemma di Burnside)
Sia $G$ un gruppo finito che agisce su un insieme finito $X$. Il numero di orbite è la media del numero di punti fissi,
$$ |X / G| = \frac{1}{|G|} \sum_{g \in G} |X^g| . $$ {#eq:act-burnside}
:::

::: proof
Sia $F = \{ (g, x) \in G \times X : g \cdot x = x \}$. Per $g$ fisso ci sono $|X^g|$ coppie, quindi $|F| = \sum_g |X^g|$. Per $x$ fisso ci sono $|G_x|$ coppie, quindi
$$ |F| = \sum_{x \in X} |G_x| = \sum_{x \in X} \frac{|G|}{|G \cdot x|} . $$
Spezza l'ultima somma per orbite. Un'orbita $O$ ha $|O|$ punti, ciascuno con $|G \cdot x| = |O|$, quindi contribuisce con $|G|$. Quindi $|F| = |G| \cdot |X / G|$. Dividiamo per $|G|$.
:::

Qui $X/G$ indica l'insieme delle orbite. Il lemma sostituisce un conteggio difficile, le orbite, con conteggi facili, i punti fissi di ogni elemento. Inoltre gli elementi nella stessa classe di coniugio hanno lo stesso numero di punti fissi, poiché $X^{hgh^{-1}} = h \cdot X^g$, quindi conti una volta per ogni classe.

::: example ex:act-burnside-grid (La griglia)
Per la griglia della @fig:act-square-colourings, l'identità fissa tutti i 16 motivi. Un quarto di giro sposta ogni casella nella successiva in un ciclo di lunghezza 4, quindi un motivo fisso ha tutte e quattro le caselle uguali: 2 motivi. Il mezzo giro scambia le caselle a coppie, quindi un motivo fisso ha un colore per ogni coppia: 4 motivi. Dunque
$$ \frac{16 + 2 + 4 + 2}{4} = 6 . $$
:::

Il motivo dell'esempio vale in generale. Quando $g$ permuta le caselle, una colorazione è fissata da $g$ esattamente quando è costante su ogni ciclo di $g$. Con $k$ colori quindi, $|X^g| = k^{c(g)}$, dove $c(g)$ è il numero di cicli di $g$ sulle caselle, incluse le caselle fisse.

## Collane

Una collana di $n$ grani in $k$ colori è un'orbita di $\mathbb{Z}/n$, che ruota l'anello, sulle $k^n$ successioni di grani. La rotazione di $i$ passi spezza le $n$ posizioni in $\gcd(i, n)$ cicli, ciascuno di lunghezza $n / \gcd(i, n)$. Quindi il lemma di Burnside dà
$$ N(n, k) = \frac{1}{n} \sum_{i = 0}^{n - 1} k^{\gcd(i, n)} $$ {#eq:act-necklaces}
collane.

::: example ex:act-necklaces (Sei grani)
Per $n = 6$ e $k = 2$ le rotazioni di $0, 1, 2, 3, 4, 5$ passi fissano $2^6, 2^1, 2^2, 2^3, 2^2, 2^1$ successioni, quindi
$$ N(6, 2) = \frac{64 + 2 + 4 + 8 + 4 + 2}{6} = \frac{84}{6} = 14 . $$
La @fig:act-necklaces mostra le 14 collane. Le loro dimensioni di orbita $1, 1, 2, 3, 3$ e nove volte 6 danno in totale 64.
:::

::: figure fig:act-necklaces {fig=a3-act-necklaces width=0.95}
Le 14 collane di sei grani in due colori. Sotto ogni anello c'è la dimensione della sua orbita: il numero di successioni che danno quell'anello quando lo ruoti.
:::

Quando $n = p$ è primo, $\gcd(i, p) = 1$ per $0 < i < p$, e l'@eq:act-necklaces diventa $N(p, k) = (k^p + (p - 1)k) / p$. Questo è un numero intero, quindi $p$ divide $k^p - k$. Questo è il piccolo teorema di Fermat (@thm:fermat-little), e la dimostrazione con i grani data in F1, mostrata nella @fig:necklaces e svolta nell'@exr:pc-necklace-proof, è questo stesso conteggio di orbite.

## Il cubo

::: example ex:act-cube-colourings (Colorare le facce di un cubo)
Le 24 rotazioni di un cubo (@ex:act-solids) permutano le sue 6 facce. Ordinale secondo gli assi, come nella @fig:act-cube-axes, e conta i cicli sulle facce.

1. L'identità: 6 cicli.
2. I 6 quarti di giro attorno agli assi delle facce: le due facce sull'asse restano fisse, le altre quattro formano un ciclo di lunghezza 4; 3 cicli.
3. I 3 mezzi giri attorno agli assi delle facce: 2 facce fisse e due cicli di lunghezza 2; 4 cicli.
4. Le 8 rotazioni di un terzo di giro attorno agli assi dei vertici: due cicli di lunghezza 3; 2 cicli.
5. I 6 mezzi giri attorno agli assi degli spigoli: tre cicli di lunghezza 2; 3 cicli.

Con $k$ colori, il lemma di Burnside dà
$$ \frac{k^6 + 6k^3 + 3k^4 + 8k^2 + 6k^3}{24} = \frac{k^6 + 3k^4 + 12k^3 + 8k^2}{24} . $$
Per $k = 2$ si ottiene $(64 + 48 + 96 + 32)/24 = 240/24 = 10$, e per $k = 3$ si ottiene $(729 + 243 + 324 + 72)/24 = 1368/24 = 57$.
:::

::: pitfall pit:act-burnside-group (Usa il gruppo giusto)
Il conteggio dipende dal gruppo. Se puoi anche riflettere il cubo, il gruppo ha 48 elementi, e alcune coppie di colorazioni che sono immagini simmetriche si uniscono in un'orbita. Con 2 colori ottieni comunque 10, poiché ogni colorazione delle facce con 2 colori ha un'immagine simmetrica raggiungibile con una rotazione; con più colori i conteggi sono diversi. Per le collane, un anello che puoi anche girare è un braccialetto, e il gruppo è $D_n$, non $\mathbb{Z}/n$.
:::

## Calcolare il conteggio

::: algorithm alg:act-burnside (Contare le orbite con i punti fissi)
Ingressi: l'elenco degli elementi di un gruppo di permutazioni finito $G$ su $\{0, \dots, n - 1\}$. Output: il numero di orbite.

1. Per ogni $g$, conta i punti $i$ con $g(i) = i$.
2. Somma i conteggi e dividi la somma per $|G|$.
:::

```go file=examples/A3/orbit/orbit.go region=burnside
sum := 0
for _, g := range elems {
    sum += Fixed(g)
}
return sum / len(elems) // the sum is a multiple of |G|
```

La funzione prende tutti gli elementi del gruppo, quindi è pratica solo per gruppi piccoli. Per contare le colorazioni, il programma prima trasforma ogni permutazione $g$ delle caselle nella permutazione delle $k^n$ colorazioni che essa induce (la funzione `Induced`), e poi chiama `CountOrbits`. I test verificano la griglia, le collane per $n \leq 7$ confrontando con un conteggio esaustivo delle orbite, e i due conteggi per il cubo.

[George Pólya]{.idx} trasformò il conteggio in un metodo nel 1937 [@polya1937]. Pólya registra il numero di cicli di ogni lunghezza per ogni $g$ in un polinomio, l'indice ciclico del gruppo. Con una sostituzione si contano le colorazioni secondo quante volte compare ogni colore. L'@exr:act-polya mostra i primi passi.

::: check chk:act-counting
1. Quante collane di 4 grani in 2 colori ci sono? Confronta con la griglia.
2. Quanti modi ci sono per colorare le caselle di una griglia 2 per 2 con 3 colori, a meno di rotazione?
3. Le rotazioni di un tetraedro regolare permutano le sue 4 facce. Quanti modi ci sono per colorare le facce con 2 colori, a meno di rotazione?
:::
