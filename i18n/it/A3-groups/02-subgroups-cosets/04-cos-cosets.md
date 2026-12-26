---
title: Classi laterali
source: content/A3-groups/02-subgroups-cosets/04-cos-cosets.md
source_hash: "64c9c8aa"
translator: agent
reviewed_by: ""
---

Le classi di resto modulo 4 suddividono gli interi in quattro fasce: i multipli di 4, i numeri che lasciano resto 1, e così via. Ciascuna fascia è il sottogruppo $4\mathbb{Z}$ traslato di un numero. Lo stesso vale in ogni gruppo: traslando un sottogruppo $H$ per ogni elemento del gruppo, le copie di $H$ riempiono il gruppo senza sovrapposizioni. La @fig:cos-cosets-d4 mostra le copie di due sottogruppi di $D_4$ nel suo grafo di Cayley.

::: figure fig:cos-cosets-d4 {fig=a3-cos-cosets-d4 width=0.95}
Le classi laterali sinistre di $\langle s \rangle$ e di $\langle r^2 \rangle$ nel grafo di Cayley di $D_4$, un colore per ciascuna classe laterale. Le classi laterali di $\langle s \rangle$ sono le quattro coppie unite da una linea tratteggiata per $s$. Le classi laterali di $\langle r^2 \rangle$ sono coppie di vertici opposti.
:::

## Classi laterali sinistre e destre

::: definition def:cos-left-coset (Classe laterale)
Sia $H$ un sottogruppo di un gruppo $G$ e sia $g$ un elemento di $G$. La **classe laterale sinistra** di $H$ per $g$ è l'insieme $gH = \{gh : h \in H\}$, e la **classe laterale destra** è $Hg = \{hg : h \in H\}$. In un gruppo scritto con $+$, le classi laterali sono $a + H = \{a + h : h \in H\}$.
:::

In un gruppo abeliano $gH = Hg$, e parliamo semplicemente di classi laterali. La classe laterale $eH$ è $H$ stesso. Nel grafo di Cayley, $gH$ è l'insieme degli estremi dei cammini da $g$ che usano solo frecce etichettate con elementi di $H$. Quindi le classi laterali sinistre di $\langle s \rangle$ in $D_4$ sono le coppie $\{r^k, r^k s\}$ unite dalle linee per $s$.

::: example ex:cos-coset-examples (Classi laterali in gruppi noti)
1. Le classi laterali di $4\mathbb{Z}$ in $\mathbb{Z}$ sono $4\mathbb{Z}$, $1 + 4\mathbb{Z}$, $2 + 4\mathbb{Z}$ e $3 + 4\mathbb{Z}$, le classi di resto modulo 4 di F1.
2. In $D_n$, sia $R = \langle r \rangle$ il gruppo delle rotazioni. Le classi laterali sinistre sono $R$ e $sR = \{s, sr, \dots, sr^{n-1}\}$, che è l'insieme delle $n$ riflessioni. Quindi $D_n$ è l'unione delle rotazioni e delle riflessioni.
3. In $\mathbb{R}^2$ con l'addizione, sia $L$ una retta per l'origine. Le sue classi laterali $\mathbf{v} + L$ sono le rette parallele a $L$.
4. In $\mathbb{Z}/12$ le classi laterali di $\{0, 4, 8\}$ sono $\{0, 4, 8\}$, $\{1, 5, 9\}$, $\{2, 6, 10\}$ e $\{3, 7, 11\}$.
:::

## Le classi laterali formano una partizione

::: proposition prop:cos-cosets-partition (Le classi laterali formano una partizione)
Sia $H \le G$. La relazione $a \sim b$, definita da $a^{-1} b \in H$, è una relazione di equivalenza su $G$, e la classe di $a$ è la classe laterale sinistra $aH$. Dunque:

1. ogni elemento $a$ appartiene a esattamente una classe laterale sinistra, cioè $aH$;
2. due classi laterali sinistre sono uguali o disgiunte;
3. $aH = bH$ esattamente quando $a^{-1}b \in H$, esattamente quando $b \in aH$.
:::

::: proof
La relazione è riflessiva, poiché $a^{-1}a = e \in H$. È simmetrica: se $a^{-1}b \in H$, allora $b^{-1}a = (a^{-1}b)^{-1} \in H$. È transitiva: se $a^{-1}b$ e $b^{-1}c$ appartengono a $H$, lo appartiene anche il loro prodotto $a^{-1}c$. La classe di $a$ è l'insieme dei $b$ tali che $a^{-1}b = h$ per un certo $h \in H$, cioè dei $b$ tali che $b = ah$. Questo è $aH$.

Le classi di una relazione di equivalenza formano una partizione dell'insieme (@thm:equivalence-partition), quindi ogni elemento appartiene a esattamente una classe, e due classi sono uguali o disgiunte (@prop:class-equal-or-disjoint). Due classi sono uguali esattamente quando i loro elementi sono in relazione, il che è la terza affermazione.
:::

::: proposition prop:cos-coset-size (Tutte le classi laterali hanno la cardinalità del sottogruppo)
Per ogni $g$ in $G$, l'applicazione $h \mapsto gh$ è una biiezione da $H$ a $gH$. Quindi ogni classe laterale sinistra di un sottogruppo finito $H$ ha $|H|$ elementi.
:::

::: proof
L'applicazione è suriettiva su $gH$ per la definizione di $gH$. È iniettiva per cancellazione: $gh = gh'$ implica $h = h'$.
:::

Le stesse dimostrazioni valgono per le classi laterali destre, con la relazione $ab^{-1} \in H$. Per elencare le classi laterali sinistre di $H$, prendi un elemento $g_1$ e scrivi $g_1 H$, poi prendi un elemento $g_2$ non ancora elencato e scrivi $g_2 H$, e così via. Gli elementi $g_1, g_2, \dots$ sono i [rappresentanti delle classi laterali]{.idx}, uno per ciascuna classe laterale.

## Classi laterali sinistre e destre differiscono

In un gruppo abeliano le classi laterali sinistre e destre coincidono. In $S_3$ possono essere diverse. Sia $H = \langle (1\ 2) \rangle = \{e, (1\ 2)\}$. Moltiplicando da destra a sinistra:
$$ (1\ 3)H = \{(1\ 3), (1\ 2\ 3)\}, \qquad H(1\ 3) = \{(1\ 3), (1\ 3\ 2)\} , $$
$$ (2\ 3)H = \{(2\ 3), (1\ 3\ 2)\}, \qquad H(2\ 3) = \{(2\ 3), (1\ 2\ 3)\} . $$
Dunque $(1\ 3)H \neq H(1\ 3)$, e delle tre classi laterali sinistre solo $H$ è una classe laterale destra. La @fig:cos-left-right disegna entrambe le partizioni.

::: figure fig:cos-left-right {fig=a3-cos-left-right width=0.9}
Le classi laterali sinistre (sinistra) e destre (destra) di $H = \langle (1\ 2) \rangle$ in $S_3$. I sei elementi occupano le stesse posizioni in entrambi i pannelli, e ogni classe laterale è una linea del proprio colore. Solo $H$ compare in entrambe le partizioni.
:::

Le due partizioni hanno comunque lo stesso numero di parti, qui tre. L'applicazione inversa $x \mapsto x^{-1}$ manda $gH$ in $\{h^{-1}g^{-1}\} = Hg^{-1}$, quindi stabilisce una corrispondenza biunivoca tra le classi laterali sinistre e quelle destre. Il Capitolo 3 studia i sottogruppi per i quali le due partizioni coincidono.

::: definition def:cos-index (Indice)
L'**indice** di un sottogruppo $H$ in $G$, scritto $[G : H]$, è il numero delle classi laterali sinistre di $H$ in $G$. Può essere infinito.
:::

Per l'osservazione precedente, $[G : H]$ è anche il numero delle classi laterali destre. Per esempio $[\mathbb{Z} : 4\mathbb{Z}] = 4$, $[D_n : \langle r \rangle] = 2$, $[S_3 : \langle (1\ 2) \rangle] = 3$ e $[G : \{e\}] = |G|$. Una retta $L$ per l'origine ha indice infinito in $\mathbb{R}^2$, e così anche $\mathbb{Z}$ in $\mathbb{R}$.

::: check chk:cos-cosets
1. Elenca le classi laterali di $\{0, 6\}$ in $\mathbb{Z}/12$. Qual è l'indice?
2. In $D_4$, trova $r\langle s \rangle$ e $\langle s \rangle r$.
3. L'insieme $\{1, 3\}$ è una classe laterale di $\langle 3 \rangle$ in $\mathbb{Z}/6$?
:::
