---
title: Applicazioni verso lo spazio proiettivo
source: content/G13-schemes/03-schemes-and-gluing/05-schm-projective-points.md
source_hash: "e155f0b8"
translator: agent
reviewed_by: ""
---

## Vettori unimodulari

Un punto di $\mathbb{P}^n$ su un campo è un vettore non nullo a meno di un fattore. Su un anello, «non nullo» è troppo debole. Il vettore $(2, 0)$ su $\mathbb{Z}$ è non nullo, ma su $\mathbb{F}_2$ diventa $0$ e lì non indica alcun punto. La condizione giusta richiede un vettore non nullo in ogni primo.

Un vettore $a = (a_0, \dots, a_n) \in B^{n+1}$ su un anello $B$ è *unimodulare* se l'ideale $(a_0, \dots, a_n)$ è $B$. Equivalentemente, per ogni primo $\mathfrak{p}$ di $B$ qualche $a_i$ non sta in $\mathfrak{p}$. Quindi $a$ è unimodulare esattamente quando $\operatorname{Spec} B = D(a_0) \cup \dots \cup D(a_n)$.

::: lemma lem:schm-vector-map (Il morfismo di un vettore unimodulare) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
Sia $B$ un anello.

1. Per un vettore unimodulare $a \in B^{n+1}$ esiste esattamente un morfismo $[a] : \operatorname{Spec} B \to \mathbb{P}^n_{\mathbb{Z}}$ che manda $D(a_i)$ in $U_i$ con l'omomorfismo $x_j/x_i \mapsto a_j/a_i$, per ogni $i$. La controimmagine di $U_i$ è $D(a_i)$.
2. $[a] = [b]$ esattamente quando $b = va$ per un'unità $v \in B^\times$.
3. Un morfismo $h : \operatorname{Spec} B \to \mathbb{P}^n_{\mathbb{Z}}$ la cui immagine sta in qualche $U_i$ è della forma $[a]$ con $a_i = 1$.
:::

::: proof
1. La formula dà un morfismo $h_i : D(a_i) \to U_i$, poiché l'anello di $U_i$ è un anello di polinomi negli $x_j/x_i$ con $j \ne i$. Su $D(a_i) \cap D(a_j) = D(a_ia_j)$ la funzione $x_j/x_i$ va nell'unità $a_j/a_i$. Quindi $h_i$ manda questo insieme in $U_{ij}$, e lì $h_i$ e $h_j$ sono dati dallo stesso omomorfismo $x_l/x_m \mapsto a_l/a_m$. Per la @prop:lrs-glue-morphisms gli $h_i$ si incollano in un unico morfismo. Un punto di $D(a_j)$ va in $U_{ji} = D(x_i/x_j)$ esattamente quando $a_i/a_j$ non è $0$ in quel punto. Quindi la controimmagine di $U_i$ è $D(a_i)$.
2. Se $b = va$, allora $D(b_i) = D(a_i)$ e $b_j/b_i = a_j/a_i$, quindi $[b] = [a]$. Viceversa, sia $[a] = [b]$. Le controimmagini di $U_i$ sono uguali, quindi $D(a_i) = D(b_i)$, e $v_i = b_i/a_i$ è un'unità su questo insieme. Su $D(a_i) \cap D(a_j)$ si ha $a_j/a_i = b_j/b_i$, quindi $v_i = v_j$. Gli insiemi $D(a_i)$ ricoprono $\operatorname{Spec} B$, quindi le $v_i$ si incollano in un'unità $v \in B^\times$. Per ogni $j$ l'equazione $b_j = va_j$ vale su ogni $D(a_i)$, poiché lì $b_j = (a_j/a_i)b_i = a_jv_i$. Quindi vale in $B$.
3. Il morfismo verso $U_i$ è un omomorfismo di anelli. Sia $a_j$ l'immagine di $x_j/x_i$, con $a_i = 1$.
:::

## Punti a valori in un anello locale

::: theorem thm:schm-local-points (Punti dello spazio proiettivo su un anello locale) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
Sia $R$ un anello locale. L'applicazione $a \mapsto [a]$ induce una biiezione
$$ \{ \text{vettori unimodulari in }  R^{n+1} \} / R^\times \ \longrightarrow \ \mathbb{P}^n_{\mathbb{Z}}(R) , $$ {#eq:schm-local-points}
e un vettore è unimodulare esattamente quando almeno una delle sue componenti è un'unità. Se $B = R_1 \times \dots \times R_m$ è un prodotto finito di anelli locali, allora l'applicazione dai vettori unimodulari in $B^{n+1}$ a meno di unità a $\mathbb{P}^n_{\mathbb{Z}}(B)$ è anch'essa una biiezione, e
$$ \mathbb{P}^n_{\mathbb{Z}}(B) = \mathbb{P}^n_{\mathbb{Z}}(R_1) \times \dots \times \mathbb{P}^n_{\mathbb{Z}}(R_m) . $$ {#eq:schm-product-points}
:::

::: proof
L'applicazione è ben definita e iniettiva per la parte 2 del @lem:schm-vector-map. Per la suriettività sia $h : \operatorname{Spec} R \to \mathbb{P}^n_{\mathbb{Z}}$ un morfismo. Il punto chiuso di $\operatorname{Spec} R$ va in qualche $U_i$. Per l'@eq:schm-local-in-affine tutto $\operatorname{Spec} R$ va in $U_i$, e $h = [a]$ per la parte 3 del lemma. Se nessun $a_i$ è un'unità, allora tutti gli $a_i$ stanno nell'ideale massimale, e $a$ non è unimodulare. Se $a_i$ è un'unità, allora $a$ è unimodulare.

Per il prodotto, $\operatorname{Spec} B$ è unione disgiunta degli aperti $\operatorname{Spec} R_i$ (@exr:aff-product, parte 1). Quindi un morfismo su $\operatorname{Spec} B$ è una famiglia di morfismi sugli $\operatorname{Spec} R_i$, e questa è l'@eq:schm-product-points. Un vettore su $B$ è una famiglia di vettori sugli $R_i$. È unimodulare esattamente quando lo sono tutti, ed è un multiplo di un'unità di un altro vettore esattamente quando questo vale per ogni $i$.
:::

Su un anello generale $B$ l'applicazione è ancora iniettiva, ma può non essere suriettiva. Un morfismo $h : \operatorname{Spec} B \to \mathbb{P}^n_{\mathbb{Z}}$ dà un ricoprimento con gli aperti $V_i = h^{-1}(U_i)$ e un vettore $a^{(i)}$ su ciascuno. Su $V_i \cap V_j$ due di questi vettori differiscono per un'unità $v_{ij}$. Per ottenere un unico vettore su tutto $\operatorname{Spec} B$ servono unità $v_i$ su $V_i$ con $v_{ij} = v_j/v_i$, e queste potrebbero non esistere. Nell'@exr:schm-class-group trovi un morfismo di questo tipo per $B = \mathbb{Z}[\sqrt{-5}]$. Il motivo è un ideale che non è principale. Il Capitolo 9 descrive tutti i morfismi verso $\mathbb{P}^n$ con fibrati in rette.

::: example ex:schm-integer-points (Punti interi e punti razionali)
Un morfismo $h : \operatorname{Spec}\mathbb{Z} \to \mathbb{P}^n_{\mathbb{Z}}$ determina un punto di $\mathbb{P}^n_{\mathbb{Z}}(\mathbb{Q})$ componendo con $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$. Mostriamo che
$$ \mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}) \to \mathbb{P}^n_{\mathbb{Z}}(\mathbb{Q}) $$
è una biiezione. Un punto a destra è un vettore razionale non nullo a meno di un fattore moltiplicativo. Lo moltiplichiamo per un denominatore comune e dividiamo per il massimo comun divisore. Si ottiene così un vettore $a$ a coordinate intere con massimo comun divisore $1$, unico a meno di segno. È unimodulare su $\mathbb{Z}$, quindi $[a]$ è una controimmagine.

Siano $h$ e $h'$ due morfismi con lo stesso punto razionale, e sia $p$ un numero primo. Sull'anello locale $\mathbb{Z}_{(p)}$ essi sono $[b]$ e $[b']$ con $b' = vb$ e $v \in \mathbb{Q}^\times$. Entrambi i vettori hanno una componente che è un'unità di $\mathbb{Z}_{(p)}$, quindi $v$ e $v^{-1}$ stanno in $\mathbb{Z}_{(p)}$. Quindi $h$ e $h'$ coincidono su $\operatorname{Spec}\mathbb{Z}_{(p)}$. In particolare mandano $(p)$ nello stesso punto, in un pezzo $U_i$. Su un aperto principale $D(f)$ intorno a $(p)$ entrambi sono omomorfismi dall'anello di $U_i$ in $\mathbb{Z}_f \subseteq \mathbb{Q}$. Coincidono in $\mathbb{Q}$, quindi sono uguali. Per la @prop:lrs-glue-morphisms $h = h'$.
:::

Quindi ogni punto razionale di $\mathbb{P}^n$ è un cammino su tutto $\operatorname{Spec}\mathbb{Z}$, come nella @fig:schm-opening. Questo non vale per la retta affine: $3/5$ sta in $\mathbb{A}^1_{\mathbb{Z}}(\mathbb{Q})$ ma non in $\mathbb{A}^1_{\mathbb{Z}}(\mathbb{Z})$. Il Capitolo 6 chiama questa proprietà di $\mathbb{P}^n$ *essere proprio*.

## Conteggi su anelli finiti

::: proposition prop:schm-counts (Punti su un anello finito) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
Per un numero primo $p$ e $e \ge 1$,
$$ |\mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}/p^e)| = p^{(e-1)n} (1 + p + \dots + p^n) . $$ {#eq:schm-count}
Per $m \ge 1$ il numero $|\mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}/m)|$ è il prodotto di questi numeri sulle potenze di primi che dividono $m$.
:::

::: proof
L'anello $\mathbb{Z}/p^e$ è locale con ideale massimale $(p)$, che ha $p^{e-1}$ elementi. Un vettore non è unimodulare esattamente quando tutte le sue componenti stanno in $(p)$. Quindi ci sono $p^{e(n+1)} - p^{(e-1)(n+1)} = p^{(e-1)(n+1)}(p^{n+1} - 1)$ vettori unimodulari. Un'unità $v$ con $va = a$ è $1$, poiché qualche componente di $a$ è un'unità. Quindi ogni classe ha tanti elementi quante sono le unità, cioè $p^{e-1}(p - 1)$. Il quoziente è l'@eq:schm-count. L'ultima affermazione segue dal teorema cinese dei resti (@thm:rcrt-crt) e dall'@eq:schm-product-points. Per $m = 1$ il prodotto è vuoto, e lo schema vuoto ha un unico morfismo verso $\mathbb{P}^n_{\mathbb{Z}}$.
:::

::: example ex:schm-counts (Sei, dodici, ventiquattro e novantuno punti)
1. $\mathbb{P}^1$ ha $2 \cdot 3 = 6$ punti su $\mathbb{Z}/4$. Sono $(1 : 0)$, $(1 : 1)$, $(1 : 2)$, $(1 : 3)$, $(0 : 1)$ e $(2 : 1)$. Due di essi si riducono a ciascuno dei tre punti su $\mathbb{F}_2$.
2. Su $\mathbb{Z}/6$ ce ne sono $3 \cdot 4 = 12$ (@fig:schm-unimodular). Il vettore $(2 : 3)$ è uno di essi, e nessuna delle sue componenti è un'unità. Quindi su un anello che non è locale un punto può non stare in un solo pezzo $U_i$.
3. Su $\mathbb{Z}/12$ ce ne sono $6 \cdot 4 = 24$.
4. $\mathbb{P}^2$ ha $7 \cdot 13 = 91$ punti su $\mathbb{Z}/6$.
:::

::: figure fig:schm-unimodular {fig=g13-schm-unimodular width=0.95}
I 12 punti di $\mathbb{P}^1$ su $\mathbb{Z}/6$ come griglia dei 3 punti su $\mathbb{F}_2$ e dei 4 punti su $\mathbb{F}_3$. Ogni cella mostra un vettore unimodulare. Le celle evidenziate sono i punti per i quali nessuna componente di un vettore è un'unità.
:::

::: check chk:schm-projective-points
1. Elenca i punti di $\mathbb{P}^1$ su $\mathbb{Z}/6$ che si riducono a $(0 : 1)$ su $\mathbb{F}_2$.
2. Quali dei vettori $(6, 10, 15)$, $(2, 4)$ e $(0, -1)$ su $\mathbb{Z}$ sono unimodulari?
3. Sia $K$ un campo e $a \in K^2$ un vettore non nullo. Quale punto dello schema $\mathbb{P}^1_{\mathbb{Z}}$ è l'immagine di $[a]$ per $K = \mathbb{Q}$ e $a = (5, 3)$? È un punto chiuso?
4. Quanti punti ha $\mathbb{P}^2$ su $\mathbb{Z}/4$, e quanti di essi si riducono a un dato punto su $\mathbb{F}_2$?
:::
