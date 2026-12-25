---
title: Limiti da prodotti ed equalizzatori
source: content/F6-category-theory/05-limits/05-lim-construction.md
source_hash: "8ee6f1f8"
translator: agent
reviewed_by: ""
---

Esistono tanti diagrammi quante sono le categorie piccole, ma due forme bastano per costruire tutti i limiti. Un prodotto raccoglie tutti gli oggetti di un diagramma, e un equalizzatore impone tutti i suoi morfismi. Questa sezione dimostra questo fatto e lo usa per stabilire quali tra le categorie abituali hanno tutti i limiti.

## Categorie complete

::: definition def:lim-complete (Categoria completa e cocompleta)
Una categoria $\mathcal{C}$ è una **categoria completa** quando ogni diagramma $D \colon J \to \mathcal{C}$ con $J$ piccola ammette un limite. È una **categoria cocompleta** quando ogni diagramma di questo tipo ammette un colimite. Ammette limiti finiti quando ogni diagramma finito ammette un limite.
:::

::: lean def:lim-complete
:::

La forma deve essere piccola, e le categorie complete che interessano sono grandi. Il Capitolo 7 mostra che una categoria piccola con tutti i limiti piccoli è un preordine.

## La costruzione

Sia $D \colon J \to \mathcal{C}$ un diagramma. In $\mathsf{Set}$, una famiglia compatibile è un elemento del prodotto $\prod_i D(i)$ che soddisfa un'equazione $D(u)(x_i) = x_j$ per ogni morfismo $u \colon i \to j$. Possiamo raggruppare le equazioni in una sola equazione tra due elementi di un secondo prodotto, con un fattore $D(j)$ per ogni morfismo $u \colon i \to j$. Allora l'insieme delle famiglie compatibili è un equalizzatore. La stessa costruzione funziona in ogni categoria con prodotti ed equalizzatori.

::: theorem thm:lim-products-equalizers (Limiti da prodotti ed equalizzatori)
Sia $\mathcal{C}$ una categoria con tutti i prodotti di famiglie indicizzate da insiemi e con tutti gli equalizzatori. Allora $\mathcal{C}$ è completa. Più precisamente, sia $D \colon J \to \mathcal{C}$ un diagramma con $J$ piccola e siano
$$ s, t \colon \prod_{i} D(i) \to \prod_{u \colon i \to j} D(j) $$
i morfismi tali che $\pi_u \circ s = \pi_j$ e $\pi_u \circ t = D(u) \circ \pi_i$ per ogni morfismo $u \colon i \to j$ di $J$. Qui $\pi$ indica le proiezioni dei due prodotti. Se $e \colon L \to \prod_i D(i)$ è un equalizzatore di $s$ e $t$, allora $L$ con i morfismi $p_i = \pi_i \circ e$ è un limite di $D$. Se $\mathcal{C}$ ha prodotti finiti ed equalizzatori, allora ha limiti finiti.
:::

::: proof
I morfismi $s$ e $t$ esistono per la proprietà del secondo prodotto, una componente alla volta. Il primo prodotto è indicizzato dall'insieme degli oggetti di $J$ e il secondo dall'insieme dei suoi morfismi. Si tratta di insiemi, poiché $J$ è piccola.

I morfismi $p_i$ formano un cono. Per $u \colon i \to j$,
$$ D(u) \circ p_i = D(u) \circ \pi_i \circ e = \pi_u \circ t \circ e = \pi_u \circ s \circ e = \pi_j \circ e = p_j . $$

Sia $(T, q)$ un cono su $D$. Per la proprietà del primo prodotto esiste un unico $h \colon T \to \prod_i D(i)$ con $\pi_i \circ h = q_i$ per ogni $i$. Per ogni $u \colon i \to j$,
$$ \pi_u \circ s \circ h = q_j = D(u) \circ q_i = \pi_u \circ t \circ h . $$
Due morfismi in un prodotto con le stesse componenti sono uguali, quindi $s \circ h = t \circ h$. Esiste allora un unico $m \colon T \to L$ con $e \circ m = h$, e allora $p_i \circ m = \pi_i \circ h = q_i$.

Per l'unicità, sia $m' \colon T \to L$ tale che $p_i \circ m' = q_i$ per ogni $i$. Allora $e \circ m'$ ha componenti $q_i$, quindi $e \circ m' = h$. Poiché $e$ è un monomorfismo, $m' = m$. Per un diagramma finito entrambi i prodotti sono finiti, il che dimostra l'ultima affermazione.
:::

::: lean thm:lim-products-equalizers
:::

La @fig:lim-construction disegna i due morfismi paralleli.

::: figure fig:lim-construction {fig=f6-lim-construction width=0.8}
Un limite come equalizzatore di due morfismi tra prodotti. Per un diagramma $D \colon J \to \mathcal{C}$, il limite $L$ è l'equalizzatore $e$ di $s, t \colon \prod_i D(i) \to \prod_{u \colon i \to j} D(j)$. La componente di $s$ in $u \colon i \to j$ è la proiezione su $D(j)$, e la componente di $t$ in $u$ è $D(u)$ dopo la proiezione su $D(i)$. Il programma prende $300$ diagrammi casuali di insiemi finiti, rispettivamente sulla coppia parallela e sul cospan. Calcola il limite come insieme delle famiglie compatibili e come questo equalizzatore, e verifica che i due insiemi siano uguali.
:::

L'enunciato duale costruisce i colimiti. Una categoria con tutti i coprodotti e tutti i coequalizzatori è cocompleta, con $\operatorname{colim} D$ coequalizzatore di due morfismi $\coprod_{u \colon i \to j} D(i) \to \coprod_i D(i)$. Sulla somma di $u \colon i \to j$, il primo è l'inclusione di $D(i)$ e il secondo è $\iota_j \circ D(u)$. In $\mathsf{Set}$ questo è il quoziente della @prop:lim-set.

La funzione `ByEqualizer` del pacchetto `finlim` segue la dimostrazione. Esplora il prodotto degli insiemi $D(i)$, calcola le due tuple $s(x)$ e $t(x)$ e conserva $x$ quando sono uguali.

```go file=examples/F6/finlim/finlim.go region=byequalizer
for _, x := range Tuples(d.Size) { // the product over the objects
    s := make([]int, C.Morphisms())
    t := make([]int, C.Morphisms())
    for f := range C.Src { // one entry for each morphism f: i → j
        s[f] = x[C.Tgt[f]]
        t[f] = d.Map[f][x[C.Src[f]]]
    }
    if equal(s, t) {
        out = append(out, x)
    }
}
```

Il test `TestByEqualizer` prende $200$ diagrammi casuali, rispettivamente sulla coppia parallela, sul cospan e sulla torre $X_2 \to X_1 \to X_0$. Verifica che `ByEqualizer` e `Limit` restituiscano le stesse famiglie. Le identità di $J$ danno fattori anche nel secondo prodotto, ma le loro equazioni $x_i = x_i$ valgono sempre.

## Quali categorie sono complete

::: theorem thm:lim-top (Limiti e colimiti di spazi)
La categoria $\mathsf{Top}$ è completa e cocompleta. Sia $D \colon J \to \mathsf{Top}$ un diagramma con $J$ piccola e siano $(L, p)$ e $(S, s)$ il limite e il colimite in $\mathsf{Set}$ degli insiemi sottostanti (@prop:lim-set). Dai a $L$ la topologia iniziale dei morfismi $p_i$ e a $S$ la topologia finale dei morfismi $s_i$. Allora $(L, p)$ è un limite e $(S, s)$ è un colimite di $D$ in $\mathsf{Top}$.
:::

::: proof
Con la [[initial-topology|topologia iniziale]], ogni $p_i$ è continuo, quindi $(L, p)$ è un cono in $\mathsf{Top}$. Sia $(T, t)$ un cono di morfismi continui. Il suo cono sottostante di insiemi si fattorizza attraverso $L$ per un unico morfismo $m$ con $p_i \circ m = t_i$. Ogni $p_i \circ m$ è continuo, quindi $m$ è continuo per la proprietà della topologia iniziale (@thm:tmap-initial-universal). Quindi $m$ è l'unico morfismo di $\mathsf{Top}$ che fattorizza il cono.

Il caso dei colimiti è analogo, con la [[final-topology|topologia finale]]. Un morfismo uscente da $S$ è continuo esattamente quando ogni sua composizione con $s_i$ è continua (@thm:tmap-final-universal).
:::

::: lean thm:lim-top
:::

Per un prodotto, la topologia iniziale delle proiezioni è la topologia prodotto. Per un equalizzatore è la topologia sottospazio, e per un coequalizzatore la topologia finale di un morfismo è la topologia quoziente. Quindi il @thm:lim-top contiene le tre proprietà universali di G1 usate nelle sezioni precedenti.

Le categorie algebriche seguono dal @thm:lim-products-equalizers e dal suo duale.

1. *Insiemi.* $\mathsf{Set}$ è completa e cocompleta, per la @prop:lim-set.
2. *Gruppi.* $\mathsf{Grp}$ ha prodotti di famiglie (i prodotti diretti, con le operazioni componente per componente) ed equalizzatori (@ex:lim-equalizers), quindi è completa. Il prodotto libero dell'@ex:lim-coproducts funziona anche per una famiglia $(G_i)$, con gli elementi di $\coprod_i G_i$ come generatori. Con i coequalizzatori dell'@ex:lim-coequalizers, $\mathsf{Grp}$ è cocompleta.
3. *Gruppi abeliani e moduli.* $\mathsf{Ab}$ e $\mathsf{Mod}_R$ hanno prodotti e nuclei, quindi sono complete. I loro coprodotti sono le somme dirette, le famiglie con un numero finito di termini non nulli, e i loro coequalizzatori sono i quozienti $B / \operatorname{im}(f - g)$. Quindi sono cocompleta.
4. *Anelli.* $\mathsf{Ring}$ e $\mathsf{CRing}$ hanno prodotti ed equalizzatori, quindi sono complete. Sono anche cocompleta. In $\mathsf{CRing}$ il coprodotto di $A$ e $B$ è il prodotto tensoriale $A \otimes_{\mathbb{Z}} B$ (@exr:lim-cring-coproduct). Non costruiamo i coprodotti di anelli non commutativi.

## Insiemi parzialmente ordinati

Nella categoria di un insieme parzialmente ordinato c'è al massimo un morfismo tra due oggetti, quindi ogni diagramma commuta. Allora limiti e colimiti sono estremi. Ricorda che un insieme parzialmente ordinato è un reticolo completo quando ogni sottoinsieme ha un estremo superiore e un estremo inferiore.

::: proposition prop:lim-complete-lattice (Gli insiemi parzialmente ordinati completi sono reticoli completi)
Sia $P$ un insieme parzialmente ordinato, visto come categoria. Sono equivalenti:

1. $P$ è completo.
2. Ogni sottoinsieme di $P$ ha un estremo inferiore.
3. $P$ è un reticolo completo.
4. $P$ è cocompleta.
:::

::: proof
Un cono su un diagramma $D \colon J \to P$ con vertice $t$ esiste esattamente quando $t$ è un minorante dell'insieme dei valori $\{D(i)\}$, ed è allora unico. Un morfismo di coni da $t$ a $t'$ esiste esattamente quando $t \le t'$. Quindi un limite di $D$ è un estremo inferiore dell'insieme dei valori. Ogni sottoinsieme $A \subseteq P$ è l'insieme dei valori del diagramma discreto su $A$. Quindi 1 e 2 sono equivalenti.

Supponiamo 2. Sia $A \subseteq P$ e sia $U$ l'insieme dei suoi maggioranti. Sia $b$ l'estremo inferiore di $U$. Ogni $a \in A$ è un minorante di $U$, quindi $a \le b$, e $b$ è un maggiorante di $A$. Ogni maggiorante $c$ di $A$ sta in $U$, quindi $b \le c$. Quindi $b$ è l'estremo superiore di $A$, e 3 vale. La condizione 3 implica 2 per definizione. Il ragionamento duale mostra che 3 e 4 sono equivalenti, poiché i colimiti sono estremi superiori.
:::

::: lean prop:lim-complete-lattice
:::

I sottoinsiemi di un insieme, ordinati per inclusione, formano un reticolo completo, con intersezioni e unioni come estremi. Gli aperti di uno spazio formano un reticolo completo, ma l'estremo inferiore è l'interno dell'intersezione, non l'intersezione. L'insieme parzialmente ordinato $\mathbb{R}$ non è completo, poiché $\mathbb{R}$ stesso non ha un estremo inferiore. La retta estesa $[-\infty, \infty]$ è completa, per la proprietà dell'[[least-upper-bound|estremo superiore]] di $\mathbb{R}$.

## Campi

Non tutte le categorie algebriche hanno limiti. Considera la categoria dei campi, con gli omomorfismi di anelli come morfismi. Un omomorfismo di anelli $f \colon K \to K'$ tra campi è iniettivo, poiché il suo nucleo è un ideale di $K$ che non contiene $1$, quindi è $\{0\}$. Quindi $f$ manda il [[prime-field|campo primo]] di $K$ sul campo primo di $K'$, e $K$ e $K'$ hanno la stessa caratteristica.

::: proposition prop:lim-fields (I campi hanno pochi limiti)
La categoria dei campi non ha prodotto di $\mathbb{F}_2$ e $\mathbb{F}_3$, non ha coprodotto di $\mathbb{F}_2$ e $\mathbb{F}_3$, non ha oggetto iniziale e non ha oggetto terminale.
:::

::: proof
Un prodotto $P$ di $\mathbb{F}_2$ e $\mathbb{F}_3$ ha morfismi $P \to \mathbb{F}_2$ e $P \to \mathbb{F}_3$. Quindi la caratteristica di $P$ è $2$ ed è $3$, il che è impossibile. Un coprodotto richiede morfismi da $\mathbb{F}_2$ e $\mathbb{F}_3$ verso di esso, e questo è impossibile per lo stesso motivo. Un oggetto iniziale ha un morfismo in $\mathbb{F}_2$ e uno in $\mathbb{F}_3$, e un oggetto terminale ne ha uno da ciascuno dei due, di nuovo impossibile.
:::

::: lean prop:lim-fields
:::

La categoria dei campi di una stessa caratteristica $p$ ha un oggetto iniziale, il campo primo $\mathbb{F}_p$ (oppure $\mathbb{Q}$ per $p = 0$). Ha comunque pochi prodotti: l'@exr:lim-fields-square mostra che $\mathbb{F}_4$ e $\mathbb{F}_4$ non hanno prodotto. Il problema è che un campo non ha quozienti propri, e il prodotto di due campi non è un campo. La categoria $\mathsf{CRing}$, che contiene i campi come sottocategoria piena, ha tutti i limiti, e il prodotto $\mathbb{F}_2 \times \mathbb{F}_3$ lì è l'anello $\mathbb{Z}/6$, che non è un campo.

::: check chk:lim-construction
1. Applica il @thm:lim-products-equalizers alla coppia parallela $f, g \colon X \to Y$ in $\mathsf{Set}$. Quali sono i due prodotti, e qual è l'equalizzatore di $s$ e $t$?
2. Trova l'estremo inferiore e l'estremo superiore dell'insieme $\{(0, 1), (2, 3)\}$ nel reticolo degli aperti di $\mathbb{R}$.
3. Dimostra che esiste un omomorfismo di campi $\mathbb{Q} \to K$ esattamente quando $K$ ha caratteristica $0$.
:::
