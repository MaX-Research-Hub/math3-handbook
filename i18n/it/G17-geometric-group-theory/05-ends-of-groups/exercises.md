---
title: Esercizi
source: content/G17-geometric-group-theory/05-ends-of-groups/exercises.md
source_hash: "61da0402"
translator: agent
reviewed_by: ""
---

::: exercise exr:gend-comb {level=1}
Il *pettine* ha i vertici $(m, j)$ con interi $m, j \geq 0$. I lati uniscono $(m, 0)$ a $(m + 1, 0)$ e $(m, j)$ a $(m, j + 1)$. Trova tutte le estremità del pettine. Quali di esse sono punti isolati dello spazio delle estremità?
:::

::: exercise exr:gend-prism {level=1}
Dimostra con insiemi finiti di vertici, e senza un teorema di questo capitolo, che $\mathbb{Z} \times \mathbb{Z}/5$ ha due estremità.
:::

::: exercise exr:gend-free-parts {level=1}
Sia $X$ il grafo di Cayley di $F_r$ rispetto a una base con $r \geq 2$ elementi. Quante componenti ha $X$ dopo aver rimosso tutti i vertici di lunghezza al più $n$? Per $F_2$ dimostra che il numero è $4 \cdot 3^n$. Quanto vale se rimuoviamo solo i vertici di lunghezza strettamente minore di $n$, per $n \geq 1$?
:::

::: exercise exr:gend-ladder {level=1}
Sia $A$ un taglio della scala, il grafo di $\mathbb{Z} \times \mathbb{Z}/2$ nell'@ex:gend-narrow. Dimostra che $A$ non è stretto se un piolo appartiene a $\partial A$. Trova tutti i tagli stretti.
:::

::: exercise exr:gend-finite-normal {level=2}
Sia $N$ un sottogruppo normale finito del gruppo finitamente generato $G$. Dimostra che $\operatorname{Ends}(G)$ e $\operatorname{Ends}(G/N)$ sono omeomorfi, e che ogni elemento di $N$ fissa ogni estremità di $G$.
:::

::: exercise exr:gend-no-group {level=2}
Trova un grafo localmente finito con due estremità su cui nessun gruppo agisce con un numero finito di orbite di vertici.
:::

::: exercise exr:gend-torsion {level=2}
Dimostra che un gruppo infinito finitamente generato in cui ogni elemento ha ordine finito non ha due estremità. Ora supponi che $G$ abbia due estremità. Dimostra che gli elementi di ordine finito formano un sottogruppo esattamente quando $G$ fissa tutte e due le estremità.
:::

::: exercise exr:gend-hyperbolic-plane {level=2}
Dimostra che $\mathbb{H}^2$ ha un'estremità.
:::

::: exercise exr:gend-bs {level=3}
Dimostra che $BS(1, 2)$ ha un'estremità. Usa le coppie $(k, d)$ della @sec:wmet-gallery e gli insiemi finiti $Q_n$ delle coppie con $|k| \leq n$, $|d| \leq n$ e $2^nd \in \mathbb{Z}$.
:::

::: exercise exr:gend-free-product {level=3}
Siano $G_1$ e $G_2$ gruppi finitamente generati non banali e non tutti e due di ordine $2$. Dimostra che $G_1 * G_2$ ha infinite estremità.
:::

::: exercise exr:gend-normal {level=3}
Sia $G$ un gruppo finitamente generato con un sottogruppo normale $N$ finitamente generato, infinito e di indice infinito. Dimostra che $G$ ha un'estremità.
:::

::: exercise exr:gend-dunwoody {level=4 source=dunwoody1982}
Sia $X$ un grafo connesso i cui vertici possono avere infiniti lati. Supponi che esista un insieme $A$ di vertici tale che $\partial A$ sia finito e sia $A$ sia $A^*$ contengano un raggio. Dimostra che esiste un insieme $A$ così che è annidato con $gA$ per ogni automorfismo $g$ di $X$. Deduci che le coppie $\{ gA, gA^* \}$ sono i lati di un albero su cui gli automorfismi di $X$ agiscono.
:::

::: exercise exr:gend-extra-generator {level=2 compute=true}
Prendi $\mathbb{Z}/2 * \mathbb{Z}/3$ con i generatori $c$, $u$ e $cu$. Calcola i tagli stretti attraverso ogni lato in $1$ nella palla $B(9)$. Poi trova $k$ e tutti i tagli stretti del grafo infinito con una dimostrazione.
:::

::: exercise exr:gend-lean-corners {level=2 lean=true}
Dimostra la disuguaglianza del @lem:gend-corners in Lean per due insiemi di vertici di un grafo finito.
:::

## Approfondimenti

1. Spiega senza formule perché un gruppo non può avere esattamente tre estremità, mentre un grafo sì.
2. In una carta stradale ci sono punti in cui poche strade attraversano una linea. Quali proprietà dei tagli stretti ha una linea così, e quali possono non valere in una carta finita?
