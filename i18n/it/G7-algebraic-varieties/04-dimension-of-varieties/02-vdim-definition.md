---
title: La dimensione di una varietà
source: content/G7-algebraic-varieties/04-dimension-of-varieties/02-vdim-definition.md
source_hash: "dfdd91d1"
translator: agent
reviewed_by: ""
---

## Catene di insiemi irriducibili

In uno spazio vettoriale di dimensione $n$ una catena di sottospazi lunga il più possibile è un punto, una retta, un piano, e così via, con $n$ inclusioni strette. Per le varietà prendiamo gli insiemi chiusi irriducibili al posto dei sottospazi (@fig:vdim-chain).

::: definition def:vdim-dimension (Dimensione di una varietà)
Sia $X$ una varietà non vuota, affine, proiettiva o quasi-proiettiva. La **dimensione di una varietà** $X$ è il numero più grande $r$ per il quale esiste una catena
$$ Z_0 \subsetneq Z_1 \subsetneq \dots \subsetneq Z_r $$ {#eq:vdim-chain}
di sottoinsiemi chiusi irriducibili di $X$. Scriviamo $\dim X = r$ e poniamo $\dim \emptyset = -1$. Se tutte le componenti irriducibili di $X$ hanno la stessa dimensione $r$, allora $X$ ha **dimensione pura** $r$.
:::

::: lean def:vdim-dimension
:::

Una varietà di dimensione pura $1$ è una *curva*, e una di dimensione pura $2$ è una *superficie*. Per un sottoinsieme chiuso $Y$ di una varietà irriducibile $X$, il numero $\dim X - \dim Y$ è la *codimensione* di $Y$ in $X$.

::: figure fig:vdim-chain {fig=g7-vdim-chain width=0.75}
Una catena di lunghezza $3$ in $\mathbb{A}^3$: un punto su una curva, la curva su una superficie, la superficie nello spazio. Tutti e quattro gli insiemi sono irriducibili.
:::

Non sappiamo ancora che le lunghezze delle catene sono limitate, né che una catena non raffinabile è la più lunga. Prima, due fatti semplici.

- Un insieme chiuso irriducibile di $X$ sta in una componente di $X$. Quindi $\dim X$ è il massimo tra le dimensioni delle componenti.
- Una varietà irriducibile di dimensione $0$ è un punto, poiché i punti sono chiusi. Quindi $\dim X = 0$ significa che $X$ è finito e non vuoto.

Su $\mathbb{A}^1$ gli insiemi chiusi sono la retta e gli insiemi finiti. Quindi $\dim \mathbb{A}^1 = 1$. Per il piano potremmo usare la @prop:avar-plane-closed. Per più variabili serve l'algebra.

## Il grado di trascendenza

Se $X$ è affine, i sottoinsiemi chiusi irriducibili di $X$ corrispondono agli ideali primi di $k[X]$, e l'ordine è invertito (@thm:avar-dictionary). Quindi $\dim X$ è la [[krull-dimension|dimensione di Krull]] dell'anello $k[X]$.

::: theorem thm:vdim-trdeg (Dimensione e campo delle funzioni) {lean="none: Mathlib has the Krull dimension and the transcendence degree, but no function field of a quasi-projective variety that would connect them, and no catenary property of these chains"}
Sia $X$ una varietà quasi-proiettiva irriducibile.

1. La dimensione di $X$ è il grado di trascendenza del suo campo delle funzioni: $\dim X = \operatorname{trdeg}_k k(X)$.
2. Ogni catena @eq:vdim-chain di sottoinsiemi chiusi irriducibili di $X$ alla quale non si può aggiungere alcun insieme ha lunghezza $\dim X$.
3. Un sottoinsieme aperto non vuoto di $X$ ha la stessa dimensione di $X$. Le varietà irriducibili birazionali hanno la stessa dimensione.
:::

::: proof
*Varietà affini.* Sia $X$ affine. Allora $k[X]$ è un dominio finitamente generato su $k$ con campo delle frazioni $k(X)$. Tutte le sue catene massimali di ideali primi hanno lunghezza $\operatorname{trdeg}_k k(X)$ (A7, @thm:nlst-dimension). Questo dimostra 1 e 2.

*Da $X$ a un aperto affine.* Sia $U \subseteq X$ aperto. Se $Z \subseteq X$ è chiuso e irriducibile e incontra $U$, allora $Z \cap U$ è irriducibile e denso in $Z$. Quindi $Z$ è la chiusura di $Z \cap U$ in $X$. Viceversa, la chiusura $\overline{W}$ di un sottoinsieme chiuso irriducibile $W$ di $U$ è irriducibile, e $\overline{W} \cap U = W$. Perciò $Z \mapsto Z \cap U$ è una biiezione
$$ \{ Z \subseteq X \text{ irriducibile, chiuso}, \ Z \cap U \ne \emptyset \} \longrightarrow \{ W \subseteq U \text{ irriducibile, chiuso} \} , $$ {#eq:vdim-open-chains}
e conserva le inclusioni in tutte e due le direzioni.

*Il caso generale.* Considera una catena @eq:vdim-chain in $X$, e scegli un aperto affine $U$ che contenga un punto di $Z_0$ (@prop:mrat-affine-basis). Tutti gli $Z_i$ incontrano $U$, quindi gli $Z_i \cap U$ formano una catena della stessa lunghezza in $U$. Se alla prima catena non si può aggiungere nulla, allora alla seconda non si può aggiungere nulla. Per il caso affine la lunghezza è al più $\operatorname{trdeg}_k k(U)$, con uguaglianza se non si può aggiungere nulla. Ora $k(U) = k(X)$ (@prop:mrat-function-field). Questo dimostra 1 e 2. La parte 3 segue da 1, poiché gli aperti e le varietà birazionali hanno lo stesso campo delle funzioni (@cor:mrat-birational).
:::

Il grado di trascendenza è il numero massimo di funzioni algebricamente indipendenti. Quindi la dimensione è il numero di coordinate che possono variare liberamente.

::: example ex:vdim-first-dimensions (Prime dimensioni)
1. Vale $k(\mathbb{A}^n) = k(\mathbb{P}^n) = k(x_1, \dots, x_n)$, quindi $\mathbb{A}^n$ e $\mathbb{P}^n$ hanno dimensione $n$. Un sottospazio lineare $\mathbb{P}(W)$ con $\dim W = d + 1$ è isomorfo a $\mathbb{P}^d$ e ha dimensione $d$.
2. La cubica sghemba è isomorfa a $\mathbb{P}^1$ (@prop:mrat-veronese), quindi è una curva.
3. Il gruppo $\mathrm{GL}_n(k)$ è un sottoinsieme aperto non vuoto di $\mathbb{A}^{n^2}$, quindi la sua dimensione è $n^2$.
4. La varietà $V(xz, yz)$ ha componenti di dimensione $2$ e $1$. Quindi la sua dimensione è $2$, e non ha dimensione pura. Il suo aperto $z \ne 0$ ha dimensione $1$.
:::

La parte 4 è un avvertimento. Se $X$ è riducibile, un sottoinsieme aperto $U \subseteq X$ ha la stessa dimensione di $X$ solo se incontra una componente di dimensione massima. In ogni caso $\dim U \le \dim X$ per l'@eq:vdim-open-chains. Per la chiusura proiettiva non c'è questo problema. Le componenti di $\overline{X}$ sono le chiusure delle componenti di una varietà affine $X$ (@exr:pvar-closure-irreducible), quindi $\dim \overline{X} = \dim X$.

Se $X$ è irriducibile e $Y \subsetneq X$ è chiuso, allora $\dim Y < \dim X$ (@exr:vdim-proper-subset). Lo usiamo spesso: un sottoinsieme chiuso della stessa dimensione è tutto.

## Prodotti e coni

::: proposition prop:vdim-product (Dimensione di un prodotto) {lean="none: Mathlib has no product of quasi-projective varieties with its Zariski topology, so the dimension of a product has no statement there"}
Siano $X$ e $Y$ varietà quasi-proiettive non vuote. Allora $\dim(X \times Y) = \dim X + \dim Y$. Se $X$ e $Y$ sono irriducibili, allora $X \times Y$ è irriducibile.
:::

::: proof
Siano $X$ e $Y$ irriducibili, e siano $W, W' \subseteq X \times Y$ aperti non vuoti. Allora $W$ incontra $U \times V$ e $W'$ incontra $U' \times V'$ per opportuni aperti affini $U, U' \subseteq X$ e $V, V' \subseteq Y$. L'insieme $P = (U \cap U') \times (V \cap V')$ è non vuoto, ed è aperto nei due insiemi $U \times V$ e $U' \times V'$. Questi sono irriducibili per il @thm:avar-product. Quindi $W \cap P$ e $W' \cap P$ sono sottoinsiemi aperti non vuoti dell'insieme irriducibile $P$, e si incontrano. Perciò $X \times Y$ è irriducibile. La formula per la dimensione è nell'@exr:vdim-product.
:::

::: lemma lem:vdim-cone (Dimensione del cono) {lean="none: Mathlib does not compare the Krull dimension of the Zariski topology on P^n with that of the affine cone in k^(n + 1)"}
Sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva, e sia $C(X) \subseteq \mathbb{A}^{n + 1}$ il suo cono affine, l'unione di $\{ 0 \}$ e delle rette che passano per i punti di $X$. Allora $\dim C(X) = \dim X + 1$.
:::

::: proof
Per $X = \emptyset$ il cono è $\{ 0 \}$, e tutti e due i membri valgono $0$. Sia $X \ne \emptyset$. Le componenti di $C(X)$ sono i coni sulle componenti di $X$, poiché una varietà proiettiva è irriducibile esattamente quando il suo cono è irriducibile (@exr:pvar-irreducible-cone). Quindi possiamo supporre che $X$ sia irriducibile. Scegli le coordinate in modo che $X$ abbia un punto con $x_0 \ne 0$, e sia $X_0$ l'insieme di questi punti, come sottoinsieme di $\mathbb{A}^n$. L'applicazione
$$ X_0 \times (\mathbb{A}^1 \setminus \{ 0 \}) \to C(X) , \qquad (a, \lambda) \mapsto (\lambda, \lambda a_1, \dots, \lambda a_n) $$
è un isomorfismo sul sottoinsieme aperto non vuoto $x_0 \ne 0$ di $C(X)$. Quindi $\dim C(X) = \dim X_0 + 1 = \dim X + 1$ per il @thm:vdim-trdeg e la @prop:vdim-product.
:::

::: check chk:vdim-definition
1. Scrivi una catena di insiemi chiusi irriducibili di lunghezza $2$ nel cono $V(xz - y^2) \subseteq \mathbb{A}^3$. È raffinabile?
2. Quali sono le dimensioni di $V(xy, xz) \subseteq \mathbb{A}^3$ e del suo aperto $x \ne 0$?
3. Siano $f_1, \dots, f_m \in k[x_1, \dots, x_n]$. Dimostra che la chiusura dell'immagine di $(f_1, \dots, f_m) : \mathbb{A}^n \to \mathbb{A}^m$ ha dimensione $\operatorname{trdeg}_k k(f_1, \dots, f_m)$.
:::
