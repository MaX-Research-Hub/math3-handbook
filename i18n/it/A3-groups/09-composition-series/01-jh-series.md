---
title: Spezzare un gruppo in pezzi
source: content/A3-groups/09-composition-series/01-jh-series.md
source_hash: "95ef9109"
translator: agent
reviewed_by: ""
---

Un intero positivo si spezza in primi, e un primo non si spezza ulteriormente. Un gruppo finito si spezza in pezzi in modo analogo. Prendiamo $G = \mathbb{Z}/12$. Il sottogruppo $\langle 2 \rangle = \{0, 2, 4, 6, 8, 10\}$ ha indice 2, e al suo interno $\langle 4 \rangle = \{0, 4, 8\}$ ha di nuovo indice 2. Questo dà una catena
$$ \mathbb{Z}/12 \supseteq \langle 2 \rangle \supseteq \langle 4 \rangle \supseteq \{0\} $$
con i quozienti $(\mathbb{Z}/12)/\langle 2 \rangle \cong \mathbb{Z}/2$, poi $\langle 2 \rangle / \langle 4 \rangle \cong \mathbb{Z}/2$, poi $\langle 4 \rangle / \{0\} \cong \mathbb{Z}/3$. Ogni sottogruppo di un gruppo abeliano è normale, quindi ogni quoziente è un gruppo. La catena $\mathbb{Z}/12 \supseteq \langle 2 \rangle \supseteq \langle 6 \rangle \supseteq \{0\}$ dà i quozienti $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/2$, e la catena $\mathbb{Z}/12 \supseteq \langle 3 \rangle \supseteq \langle 6 \rangle \supseteq \{0\}$ dà $\mathbb{Z}/3$, $\mathbb{Z}/2$, $\mathbb{Z}/2$. L'ordine dei pezzi cambia, e i pezzi restano gli stessi. Questo capitolo dimostra che ciò accade sempre.

## Serie subnormale

::: definition def:jh-subnormal-series (Serie subnormale)
Una **serie subnormale** di un gruppo $G$ è una catena di sottogruppi
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\} $$
in cui ogni $G_{i+1}$ è un sottogruppo normale di $G_i$. Il numero $n$ è la lunghezza della serie.
:::

::: definition def:jh-factors (Fattori di una serie)
I fattori della serie subnormale della @def:jh-subnormal-series sono i gruppi quoziente $G_0/G_1, G_1/G_2, \dots, G_{n-1}/G_n$.
:::

L'ultimo fattore è $G_{n-1}/\{e\} \cong G_{n-1}$. La definizione ammette $G_i = G_{i+1}$, e allora il fattore $G_i/G_{i+1}$ è banale. Per un gruppo finito, il teorema di Lagrange (@thm:cos-lagrange) dà $|G_i| = |G_i/G_{i+1}| \cdot |G_{i+1}|$ per ogni $i$, e quindi
$$ |G| = |G_0/G_1| \cdot |G_1/G_2| \cdots |G_{n-1}/G_n| . $$
L'ordine del gruppo è il prodotto degli ordini dei fattori, come un intero è il prodotto dei suoi fattori primi.

Ogni $G_{i+1}$ deve essere normale nel termine che lo precede, non in tutto $G$. In $D_4$ la catena
$$ D_4 \supseteq \{e, r^2, s, r^2 s\} \supseteq \{e, s\} \supseteq \{e\} $$
è una serie subnormale: ogni passo ha indice 2, e un sottogruppo di indice 2 è normale (@prop:hom-index-two). Ma $\{e, s\}$ non è normale in $D_4$, poiché $r s r^{-1} = r^2 s$. Questo è il motivo della parola subnormale.

## Serie di composizione

Alcune serie possono essere allungate. In $\mathbb{Z}/12 \supseteq \langle 4 \rangle \supseteq \{0\}$ il primo fattore è $\mathbb{Z}/4$, e il sottogruppo $\langle 2 \rangle$ si inserisce tra $\mathbb{Z}/12$ e $\langle 4 \rangle$. Nessun sottogruppo si inserisce in un passo il cui fattore è un gruppo semplice (@def:alt-simple-group):

::: lemma lem:jh-maximal-simple (Fattori semplici)
Sia $N$ un sottogruppo normale di $G$ con $N \neq G$. Il quoziente $G/N$ è semplice esattamente quando nessun sottogruppo normale $M$ di $G$ soddisfa $N \subsetneq M \subsetneq G$.
:::

::: proof
Per il teorema di corrispondenza (@thm:hom-correspondence), $M \mapsto M/N$ è una biiezione dai sottogruppi normali $M$ di $G$ che contengono $N$ ai sottogruppi normali di $G/N$. I sottogruppi $N$ e $G$ vanno in $\{N\}$ e $G/N$, e $G/N \neq \{N\}$ poiché $N \neq G$. Quindi $G/N$ non ha sottogruppi normali se non questi due esattamente quando $G$ non ha sottogruppi normali strettamente fra $N$ e $G$.
:::

Un sottogruppo normale $N \neq G$ con questa proprietà è un sottogruppo normale massimale di $G$. In $\mathbb{Z}/12$ i sottogruppi normali massimali sono $\langle 2 \rangle$ e $\langle 3 \rangle$, di indice primo.

::: definition def:jh-composition-series (Serie di composizione)
Una **serie di composizione** di un gruppo $G$ è una serie subnormale i cui fattori sono tutti gruppi semplici. I suoi fattori sono i **fattori di composizione** della serie.
:::

Un gruppo semplice non è banale, quindi i termini di una serie di composizione decrescono strettamente. Per il @lem:jh-maximal-simple ogni $G_{i+1}$ è un sottogruppo normale massimale di $G_i$, e nessun sottogruppo può essere inserito fra due termini. Le tre catene di $\mathbb{Z}/12$ all'inizio di questa sezione sono serie di composizione, con fattori di ordine primo. La catena $\mathbb{Z}/12 \supseteq \langle 4 \rangle \supseteq \{0\}$ non lo è. Un gruppo semplice $G$ ha la serie di composizione $G \supseteq \{e\}$ di lunghezza 1, e il gruppo banale ha la serie di composizione $\{e\}$ di lunghezza 0.

In un gruppo ciclico i sottogruppi sono i $\langle g^{n/d} \rangle$, uno per ogni divisore $d$ dell'ordine $n$ (@thm:cos-cyclic-subgroups), e sono tutti normali. Quindi una serie di composizione di $\mathbb{Z}/n$ è un percorso lungo il reticolo dei suoi sottogruppi che scende di un indice primo a ogni passo, come nella @fig:jh-z12-paths.

::: figure fig:jh-z12-paths {fig=a3-jh-z12-paths width=0.95}
Il reticolo dei sottogruppi di $\mathbb{Z}/12$, disegnato come nella @fig:cos-lattice-z12, tre volte. Ogni pannello colora un percorso da $\mathbb{Z}/12$ a $\{0\}$ che scende di un indice primo a ogni passo, con i suoi fattori. Questi tre percorsi sono le tre serie di composizione di $\mathbb{Z}/12$.
:::

::: proposition prop:jh-existence (Esistenza della serie di composizione)
Ogni gruppo finito ha una serie di composizione.
:::

::: proof
Procediamo per induzione su $|G|$. Se $|G| = 1$, allora $G = \{e\}$ è una serie di composizione di lunghezza 0. Sia $|G| > 1$. I sottogruppi normali $N$ di $G$ con $N \neq G$ formano un insieme finito, e l'insieme non è vuoto, poiché contiene $\{e\}$. Scegliamo un $N$ di questo tipo di ordine massimo. Un sottogruppo normale $M$ con $N \subsetneq M \subsetneq G$ avrebbe ordine maggiore di $N$, quindi non ne esiste nessuno, e $G/N$ è semplice per il @lem:jh-maximal-simple. Poiché $|N| < |G|$, l'ipotesi induttiva dà una serie di composizione $N = N_0 \supseteq \dots \supseteq N_k = \{e\}$. Allora $G \supseteq N_0 \supseteq \dots \supseteq N_k$ è una serie di composizione di $G$.
:::

Il gruppo $\mathbb{Z}$ è infinito, e non ha serie di composizione (@prop:jh-z-no-series).

## Trovare una serie di composizione al calcolatore

La dimostrazione della @prop:jh-existence è un algoritmo. Per un gruppo dato dalla sua tabella, il programma trova i sottogruppi con l'@alg:cos-all-subgroups, conserva quelli normali e scende di un passo alla volta.

::: algorithm alg:jh-maximal-normal (Sottogruppi normali massimali)
Ingressi: la tabella di un gruppo finito $G$, l'elenco dei suoi sottogruppi e un sottogruppo $K$. Output: i sottogruppi normali massimali di $K$.

1. Conserva i sottogruppi $N$ di $G$ con $N \subseteq K$, $N \neq K$ e $x y x^{-1} \in N$ per ogni $x \in K$ e $y \in N$.
2. Restituisci i sottogruppi conservati che non sono contenuti in nessun altro sottogruppo conservato più grande.
:::

Per una serie di composizione di $G$, poni $K = G$ e sostituisci $K$ con uno dei suoi sottogruppi normali massimali finché $K = \{e\}$. Nel pacchetto `series`, un sottogruppo è un elenco ordinato di elementi, e la funzione di supporto `contains` verifica l'inclusione.

```go file=examples/A3/series/series.go region=maximal
var normal [][]int
for _, n := range subs {
    if len(n) < len(k) && NormalIn(t, k, n) {
        normal = append(normal, n)
    }
}
var maximal [][]int
for _, n := range normal {
    top := true
    for _, m := range normal {
        if len(m) > len(n) && contains(m, n) {
            top = false
            break
        }
    }
    if top {
        maximal = append(maximal, n)
    }
}
```

I test in `examples/A3/series/` eseguono il programma su $\mathbb{Z}/12$, $\mathbb{Z}/60$, $\mathbb{Z}/24$, $S_4$, $D_6$, $Q_8$ e $A_5$. Elencano anche tutte le serie di composizione: 3 per $\mathbb{Z}/12$, 12 per $\mathbb{Z}/60$, 3 per $S_4$, 4 per $D_6$ e 1 per $A_5$. In ogni gruppo tutte le serie hanno gli stessi ordini dei fattori. La sezione successiva dimostra che ciò vale in ogni gruppo finito.

::: check chk:jh-series
1. Scrivi una serie di composizione di $\mathbb{Z}/30$ e i suoi fattori.
2. La catena $D_4 \supseteq \langle r \rangle \supseteq \{e\}$ è una serie di composizione? Se non lo è, inserisci un sottogruppo in più.
3. Trova tutte le serie di composizione di $S_3$.
:::
