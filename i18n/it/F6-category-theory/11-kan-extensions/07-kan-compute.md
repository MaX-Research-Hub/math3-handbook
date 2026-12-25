---
title: Estensioni di Kan al computer
source: content/F6-category-theory/11-kan-extensions/07-kan-compute.md
source_hash: "7680a87c"
translator: agent
reviewed_by: ""
---

Nelle categorie finite la formula puntuale è un algoritmo. Il pacchetto `kan` memorizza una categoria finita nelle tabelle del pacchetto `fincat` del Capitolo 1 e un funtore verso gli insiemi finiti come un `finlim.Diagram` del Capitolo 5. Calcola Lan e Ran mediante i colimiti e i limiti del pacchetto `finlim`.

## Categorie comma

Sia $K \colon \mathcal{C} \to \mathcal{D}$ un funtore tra categorie finite e sia $d$ un oggetto di $\mathcal{D}$. La categoria comma $(K \downarrow d)$ ha come oggetti le coppie $(c, a)$ con $c$ oggetto di $\mathcal{C}$ e $a \colon K(c) \to d$. Un morfismo $(c_i, a_i) \to (c_j, a_j)$ è un morfismo $h \colon c_i \to c_j$ di $\mathcal{C}$ che supera un test nella tabella di composizione di $\mathcal{D}$.

::: algorithm alg:kan-comma (Categoria comma di un funtore finito)
1. per ogni oggetto $c$ di $\mathcal{C}$ e ogni $a \colon K(c) \to d$
2. | aggiungi l'oggetto $(c, a)$
3. per ogni coppia di oggetti $(c_i, a_i)$, $(c_j, a_j)$ e ogni $h \colon c_i \to c_j$
4. | se $a_j \circ K(h) = a_i$, aggiungi il morfismo $h$ da $(c_i, a_i)$ a $(c_j, a_j)$
5. componi i morfismi come in $\mathcal{C}$ e restituisci la categoria
:::

::: lean alg:kan-comma
:::

Per $(d \downarrow K)$, gli oggetti usano $a \colon d \to K(c)$ e il test della riga 4 è $K(h) \circ a_i = a_j$.

Gli oggetti richiedono $O(|\mathcal{C}_0| \, |\mathcal{D}_1|)$ passi e i morfismi $O(n^2 \, |\mathcal{C}_1|)$, dove $n$ è il numero di oggetti della categoria comma.

## L'estensione di Kan sinistra e destra

La funzione `Lan` applica l'@eq:kan-pointwise a ogni oggetto $d$. Calcola il colimite di $F \circ P_d$ con la funzione `Colimit` della @sec:lim-general, che unisce classi di coppie come fa l'@alg:lim-coeq. Un morfismo $g \colon d \to e$ agisce sulle classi come nella dimostrazione del @thm:kan-pointwise.

::: algorithm alg:kan-lan (Estensione di Kan sinistra mediante la formula puntuale)
1. per ogni oggetto $d$ di $\mathcal{D}$
2. | costruisci $(K \downarrow d)$ con l'@alg:kan-comma
3. | sia $L(d)$ il colimite di $F \circ P_d$, le coppie $[(c, a), x]$ con $x \in F(c)$ modulo la relazione della @prop:lim-set
4. per ogni morfismo $g \colon d \to e$ di $\mathcal{D}$
5. | poni $L(g)[(c, a), x] = [(c, g \circ a), x]$
6. sia $\eta_c(x) = [(c, 1_{K(c)}), x]$ e restituisci $(L, \eta)$
:::

::: lean alg:kan-lan
:::

```go file=examples/F6/kan/kan.go region=lan
for d := 0; d < D.Objects; d++ {
    commas[d] = Over(K, d)
    class[d], offset[d], L.Size[d] = restrict(commas[d], F).Colimit()
}
for g := 0; g < D.Morphisms(); g++ { // g: d → e sends [(c, a), x] to [(c, g ∘ a), x]
    d, e := D.Src[g], D.Tgt[g]
    L.Map[g] = make([]int, L.Size[d])
    for i := range commas[d].C {
        c, a := commas[d].C[i], commas[d].A[i]
        j := commas[e].Index(c, D.Comp[g][a])
        for x := 0; x < F.Size[c]; x++ {
            L.Map[g][class[d][offset[d][i]+x]] = class[e][offset[e][j]+x]
        }
    }
}
```

La riga 5 è ben definita: un morfismo $h$ da $(c, a)$ a $(c', a')$ in $(K \downarrow d)$ è anche un morfismo da $(c, g \circ a)$ a $(c', g \circ a')$ in $(K \downarrow e)$. La funzione `Ran` è duale. Elenca le famiglie compatte mediante l'@alg:lim-finset.

::: algorithm alg:kan-ran (Estensione di Kan destra mediante la formula puntuale)
1. per ogni oggetto $d$ di $\mathcal{D}$
2. | costruisci $(d \downarrow K)$ e sia $R(d)$ l'insieme delle famiglie $(x_{(c, a)})$ nel limite di $F \circ P_d$
3. per ogni morfismo $g \colon d \to e$ di $\mathcal{D}$ e ogni famiglia $t \in R(d)$
4. | sia $R(g)(t)$ la famiglia con componente $t_{(c, a \circ g)}$ in ogni oggetto $(c, a)$ di $(e \downarrow K)$
5. sia $\varepsilon_c(t) = t_{(c, 1_{K(c)})}$ e restituisci $(R, \varepsilon)$
:::

::: lean alg:kan-ran
:::

La funzione `Nats` elenca le trasformazioni naturali tra due funtori verso insiemi finiti mediante una ricerca su tutte le famiglie di applicazioni. Con essa, `IsLan` verifica che $\beta \mapsto \beta K \circ \eta$ sia una biiezione, come nell'@eq:kan-left, per un dato funtore $S$. La funzione `IsRan` verifica l'applicazione duale $\beta \mapsto \varepsilon \circ \beta K$. La ricerca cresce come $|S(d)|^{|L(d)|}$, quindi i test usano insiemi di al massimo $3$ elementi.

## $G$-insiemi indotti

Per un sottogruppo $H$ di un gruppo $G$ di permutazioni, la funzione `Induced` costruisce $G \times_H X$ dell'@eq:kan-induced. Numera la coppia $(g, x)$ come $g |X| + x$ e unisce le classi con una struttura union-find, come nell'@alg:lim-coeq.

::: algorithm alg:kan-induced (G-insieme indotto) {lean="none: the output is the induced G-set of the theorem on induced G-sets, which has no Lean form yet"}
1. crea una classe per ogni coppia $(g, x)$ in $G \times X$
2. per ogni $g \in G$, $h \in H$ e $x \in X$
3. | unisci le classi di $(g h, x)$ e $(g, h \cdot x)$
4. fai in modo che $g'$ mandi la classe di $(g, x)$ nella classe di $(g' g, x)$ e restituisci le classi
:::

La funzione `Coinduced` sceglie un elemento $g$ da ogni classe laterale destra $H g$ ed elenca le applicazioni $\varphi$ dai loro valori su questi elementi, quindi trova $|X|^{[G : H]}$ applicazioni.

## I test

I test in `kan_test.go` verificano i risultati di questo capitolo su casi piccoli.

1. Per l'insieme parzialmente ordinato con $0 < 2$ e $1 < 2$ e la sua inclusione nella catena $0 < 1 < 2$, le categorie $(K \downarrow d)$ hanno $1$, $2$ e $3$ oggetti e $1$, $2$ e $5$ morfismi, come nella @fig:kan-comma.
2. Lungo un funtore identità, entrambe le estensioni restituiscono $F$, con $\eta$ e $\varepsilon$ biiezioni.
3. Per $H = \{e, (1\,2)\}$ in $S_3$, il $G$-insieme indotto ha $6$ elementi sia per lo scambio sia per l'azione banale, e quello coindotto ne ha $2^3 = 8$. Lan e Ran lungo $\mathsf{B}H \to \mathsf{B}G$ danno le stesse grandezze.
4. Lungo il funtore verso $\mathsf{1}$, Lan e Ran danno il colimite e il limite della @prop:kan-limits.
5. Lungo l'inclusione della categoria discreta $\{0, 1\}$ in $\mathsf{2}$, Lan e Ran coincidono con l'@eq:kan-pointwise calcolata a mano.
6. Per funtori casuali su insiemi parzialmente ordinati piccoli, `IsLan` e `IsRan` valgono per ogni $S$ piccolo.

Un ulteriore test verifica un coequalizzatore. Sia $\mathcal{C}$ la coppia parallela $u, v \colon 0 \to 1$ e $\mathcal{D}$ si ottenga aggiungendo un vertice del cocono $2$ con un morfismo $1 \to 2$ che rende uguali i due composti da $0$. Allora $(K \downarrow 2)$ è $\mathcal{C}$, e il test confronta Lan in $2$ con l'@alg:lim-coeq su $50$ coppie casuali di applicazioni.

::: check chk:kan-compute
1. Sia $K$ il funtore identità della catena $0 < 1 < 2$. Quanti oggetti e morfismi ha $(K \downarrow 2)$?
2. Sia $F(0) = \{0, 1\}$ e $F(1) = \{0, 1, 2\}$, con $F(u) = (0, 1)$ e $F(v) = (1, 2)$ come liste di valori. Quanti elementi ha Lan nel vertice $2$?
3. Perché la riga 4 dell'@alg:kan-ran usa $a \circ g$ e non $g \circ a$?
:::
