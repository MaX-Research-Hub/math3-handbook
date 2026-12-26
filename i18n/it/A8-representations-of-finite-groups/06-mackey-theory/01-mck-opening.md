---
title: Classi laterali doppie
source: content/A8-representations-of-finite-groups/06-mackey-theory/01-mck-opening.md
source_hash: "06e57239"
translator: agent
reviewed_by: ""
---

Una classe laterale sinistra $gK$ è un'orbita dell'azione di $K$ su $G$ a destra. Se un secondo sottogruppo $H$ agisce a sinistra nello stesso tempo, le orbite diventano più grandi, e sono le classi laterali doppie di questa sezione. Indicizzano i termini di ogni formula in questo capitolo.

In tutto il capitolo, $G$ è un gruppo finito, $H$ e $K$ sono sottogruppi, e le rappresentazioni sono su $\mathbb{C}$ e di dimensione finita.

## Definizione e dimensioni

::: definition def:mck-double-coset (Classe laterale doppia)
Siano $H$ e $K$ sottogruppi di $G$, e sia $g \in G$. La **classe laterale doppia** di $g$ è l'insieme
$$ HgK = \{hgk : h \in H, \ k \in K\}. $$
L'insieme di tutte le classi laterali doppie si scrive $H \backslash G / K$.
:::

::: lean def:mck-double-coset
:::

Il gruppo $H \times K$ agisce su $G$ tramite $(h, k) \cdot g = hgk^{-1}$, e l'orbita di $g$ è $HgK$. Quindi due classi laterali doppie sono uguali o disgiunte, e $G$ è la loro unione disgiunta. Un insieme $S \subseteq G$ che interseca ogni classe laterale doppia esattamente una volta è un insieme di rappresentanti, e $G = \bigsqcup_{s \in S} HsK$. Se $H = 1$, le classi laterali doppie sono le classi laterali sinistre $gK$. Se $K = 1$, sono le classi laterali destre $Hg$.

Una classe laterale doppia è un'unione di classi laterali sinistre di $K$: $HgK = \bigcup_{h \in H} hgK$. Queste classi laterali sinistre formano l'orbita di $gK$ sotto l'azione di $H$ su $G/K$ a sinistra. Quindi le classi laterali doppie $H \backslash G/K$ corrispondono alle orbite di $H$ su $G/K$, e allo stesso modo le orbite di $K$ su $H \backslash G$ a destra.

::: proposition prop:mck-double-coset-size (La dimensione di una classe laterale doppia) {lean="none: Mathlib has no formula for the size of a double coset, and the proof is left to a later pass"}
Per $g \in G$,
$$ |HgK| = \frac{|H|\,|K|}{|H \cap gKg^{-1}|}. $$
:::

::: proof
Facciamo agire $H$ a sinistra sulle classi laterali sinistre di $K$ tramite $h \cdot xK = hxK$. La classe laterale doppia $HgK$ è l'unione delle classi nell'orbita di $gK$. Un elemento $h \in H$ fissa $gK$ esattamente quando $g^{-1}hg \in K$, cioè quando $h \in gKg^{-1}$. Quindi lo stabilizzatore di $gK$ è $H \cap gKg^{-1}$, e per il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer) l'orbita ha $|H|/|H \cap gKg^{-1}|$ classi. Ogni classe ha $|K|$ elementi, e classi distinte sono disgiunte.
:::

Quindi le classi laterali doppie di $H$ e $K$ possono avere dimensioni diverse, a differenza delle classi laterali di un singolo sottogruppo. Ogni dimensione è compresa tra $\max(|H|, |K|)$ e $|H|\,|K|$. La dimensione $|H|\,|K|$ si verifica quando $H$ interseca $gKg^{-1}$ solo in $1$.

## Due esempi

In $S_3$ con $H = K = \{1, (1\ 2)\}$, la classe laterale doppia di $1$ è $H$, di dimensione $2$. Per $g = (1\ 3)$, il coniugato $gHg^{-1} = \{1, (2\ 3)\}$ interseca $H$ solo in $1$. Quindi $|H(1\ 3)H| = 2 \cdot 2/1 = 4$, e $2 + 4 = 6$ esaurisce $S_3$. Questa è la partizione della @fig:mck-opening.

In $S_4$, sia $H = K = Y = \langle (1\ 2), (3\ 4) \rangle$, il sottogruppo di Young $S_2 \times S_2$ di ordine $4$. Prendiamo $1$, $(2\ 3)$ e $(1\ 3)(2\ 4)$. L'elemento $(1\ 3)(2\ 4)$ scambia $\{1, 2\}$ con $\{3, 4\}$, quindi normalizza $Y$, e $Y(1\ 3)(2\ 4)Y$ ha $4 \cdot 4/4 = 4$ elementi. Il coniugato $(2\ 3)Y(2\ 3) = \langle (1\ 3), (2\ 4) \rangle$ interseca $Y$ solo in $1$, quindi $Y(2\ 3)Y$ ha $16$ elementi. Poiché $4 + 16 + 4 = 24$, queste sono tutte le classi laterali doppie (@fig:mck-double-cosets).

::: figure fig:mck-double-cosets {fig=a8-mck-double-cosets width=0.95}
I $24$ elementi di $S_4$ in una griglia $6 \times 6$ di caselle, in cui le righe sono le classi laterali sinistre $gY$ e le colonne le classi laterali destre $Yg$ di $Y = \langle (1\ 2), (3\ 4) \rangle$. Una casella contiene gli elementi comuni alle due classi. La classe laterale doppia $Y$ è una casella con $4$ elementi, e così pure $Y(1\ 3)(2\ 4)Y$. La classe laterale doppia $Y(2\ 3)Y$ è un blocco di $16$ caselle con un elemento ciascuna.
:::

Le classi laterali sinistre di $Y$ corrispondono alle $6$ coppie $\{i, j\} \subseteq \{1, 2, 3, 4\}$, tramite $gY \mapsto \{g(1), g(2)\}$. Le tre orbite di $Y$ su queste coppie sono $\{\{1, 2\}\}$, $\{\{3, 4\}\}$ e le quattro coppie con un punto in ciascuna metà. Quindi il conteggio $3$ segue anche dalle orbite.

## Calcolo delle classi laterali doppie

Il pacchetto `examples/A8/mackey` elenca le classi laterali doppie con la tabella di moltiplicazione di `examples/A8/fingroup` del Capitolo 1.

::: algorithm alg:mck-double-cosets (Classi laterali doppie)
Ingressi: un gruppo $G$ con la sua tabella di moltiplicazione, e sottogruppi $H$ e $K$ come elenchi di elementi. Output: le classi laterali doppie $HgK$.

1. All'inizio nessun elemento di $G$ è contrassegnato come visto.
2. Per ogni $g \in G$ non ancora visto, forma i prodotti $hgk$ per $h \in H$ e $k \in K$. Contrassegnali come visti, e registra i nuovi come una classe laterale doppia.
3. Restituisci l'elenco delle classi laterali doppie registrate.
:::

```go file=examples/A8/mackey/mackey.go region=double-cosets
seen := make([]bool, len(G.Elems))
var out [][]int
for g := range G.Elems {
    if seen[g] {
        continue
    }
    var dc []int
    for _, h := range H {
        for _, k := range K {
            x := G.Table[G.Table[h][g]][k]
            if !seen[x] {
                seen[x] = true
                dc = append(dc, x)
            }
        }
    }
    out = append(out, dc)
}
return out
```

Il costo è $|H|\,|K|$ passi per ogni classe laterale doppia, quindi $|H|\,|K|\,|H \backslash G/K|$ in totale. I test trovano le dimensioni $2, 4$ in $S_3$ e $4, 16, 4$ in $S_4$, e verificano la @prop:mck-double-coset-size per ogni classe laterale doppia.

::: check chk:mck-opening
1. Trova le classi laterali doppie di $C_3 = \langle (1\ 2\ 3) \rangle$ in $S_3$, con $H = K = C_3$. Perché sono classi laterali?
2. Sia $H = S_3$ lo stabilizzatore del punto $4$ in $S_4$, e $K = Y$. Quanti elementi ha ogni classe laterale doppia $HgY$?
3. Dimostra che $|H \backslash G / K| = 1$ esattamente quando $G = HK$.
:::
