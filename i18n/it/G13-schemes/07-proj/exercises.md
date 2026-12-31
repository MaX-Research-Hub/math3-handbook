---
title: Esercizi
source: content/G13-schemes/07-proj/exercises.md
source_hash: "c6e61b47"
translator: agent
reviewed_by: ""
---

::: exercise exr:prj-clear {level=1}
Trova il vettore intero primitivo del punto $(3/4 : 5/6 : 1)$. Modulo quali primi una coordinata del punto diventa $0$? Dai le riduzioni modulo quei primi.
:::

::: exercise exr:prj-point {level=1}
Sia $k$ un campo e sia $x$ di grado $1$. Descrivi gli schemi $\operatorname{Proj} k[x]$ e $\operatorname{Proj} k[x]/(x^2)$.
:::

::: exercise exr:prj-conic-pieces {level=1}
Sia $C = \operatorname{Proj} A[x, y, z]/(xz - y^2)$ su un anello $A$. Calcola gli anelli dei pezzi $D_+(x)$, $D_+(y)$ e $D_+(z)$. Quali due di essi ricoprono $C$, e come vengono incollati questi due?
:::

::: exercise exr:prj-irrelevant {level=1}
Dimostra che $(x, y)$ è l'unico ideale primo omogeneo di $k[x, y]$ che non è un punto di $\operatorname{Proj} k[x, y]$. Quali ideali primi omogenei di $A[x, y]$ restano esclusi per un anello $A$?
:::

::: exercise exr:prj-intersection {level=2}
Siano $f$ e $g$ elementi omogenei di grado positivo di un anello graduato.

1. Dimostra che $D_+(f) \cap D_+(g) = D_+(fg)$.
2. Siano $f$ e $g$ dello stesso grado. Dimostra che $D_+(f + g) \subseteq D_+(f) \cup D_+(g)$ e fai un esempio in cui i due membri sono diversi.
:::

::: exercise exr:prj-empty {level=2}
Dimostra che $\operatorname{Proj} S_\bullet$ è vuoto esattamente quando ogni elemento di $S_+$ è nilpotente. Fai un esempio in cui $\operatorname{Proj} S_\bullet$ è vuoto e nessuna potenza dell'ideale $S_+$ è $0$.
:::

::: exercise exr:prj-p112 {level=2}
Sia $k$ algebricamente chiuso. Dimostra che $\mathbb{P}_k(1, 1, 2)$ ha esattamente un punto chiuso $q$ in cui lo spazio vettoriale $\mathfrak{m}_q/\mathfrak{m}_q^2$ ha dimensione maggiore di $2$. La caratteristica conta?
:::

::: exercise exr:prj-saturate {level=2}
Trova la saturazione di $I = (x^2y, xy^2)$ in $k[x, y]$. Da quale grado in poi $I$ e $I^{\mathrm{sat}}$ coincidono? Quale sottoschema di $\mathbb{P}^1_k$ definiscono?
:::

::: exercise exr:prj-product {level=2}
Siano $X$ e $Y$ proiettivi su $S$. Dimostra che $X \times_S Y$ è proiettivo su $S$. Poi sia $S = \operatorname{Spec} k$, $X = V_+(x_0x_1) \subset \mathbb{P}^1_k$ e $Y = \mathbb{P}^1_k$, e trova le equazioni dell'immagine di $X \times Y$ in $\mathbb{P}^3_k$.
:::

::: exercise exr:prj-segre-product {level=3}
Siano $S_\bullet$ e $T_\bullet$ algebre graduate su $A$ con $S_0 = T_0 = A$, generate su $A$ da elementi di grado $1$, in numero finito o infinito. Sia $R_\bullet = \bigoplus_n S_n \otimes_A T_n$. Dimostra che $\operatorname{Proj} R_\bullet \cong \operatorname{Proj} S_\bullet \times_{\operatorname{Spec} A} \operatorname{Proj} T_\bullet$.
:::

::: exercise exr:prj-graph {level=3}
Siano $X$ e $Y$ proiettivi su un campo $k$. Dimostra che ogni $k$-morfismo $u : X \to Y$ è proiettivo. Che cosa usi di $Y$?
:::

::: exercise exr:prj-p23 {level=3}
Dimostra che $\mathbb{P}_A(2, 3) \cong \mathbb{P}^1_A$ per ogni anello $A$. L'anello $A[x, y]$ con i gradi $2$ e $3$ non è generato in grado $1$. Quale multiplo del grado aiuta?
:::

::: exercise exr:prj-finite {level=3}
Sia $B$ una $A$-algebra finita. Dimostra che $\operatorname{Spec} B$ è proiettivo su $A$. Poi dimostra di nuovo il risultato senza la @prop:prj-quasi-proper: trova un ideale omogeneo $I$ tale che $\operatorname{Proj} A[x_0, \dots, x_r]/I$ sia $\operatorname{Spec} B$, e mostra che non ci sono punti con $x_0 = 0$.
:::

::: exercise exr:prj-principal {level=3}
Sia $f$ un elemento di un anello $A$ che non è un divisore dello zero. Dimostra che lo scoppiamento di $\operatorname{Spec} A$ rispetto a $(f)$ è un isomorfismo. Qual è lo scoppiamento di $\operatorname{Spec} k[x, y]/(xy)$ rispetto a $(x)$?
:::

::: exercise exr:prj-hilbert {level=3}
Sia $k$ un campo e $S_\bullet = k[x, y]$. Per un sottoschema chiuso $Z$ di $\mathbb{P}^1_k$ definito da $I$, sia $P_Z$ il polinomio di Hilbert di $S_\bullet/I$ (@thm:hsam-hilbert).

1. Dimostra che $P_Z$ dipende solo da $Z$.
2. Sia $d \ge 1$. Dimostra che $F \mapsto \operatorname{Proj} S_\bullet/(F)$ è una biiezione dalle forme non nulle di grado $d$, a meno di un fattore in $k^\times$, ai sottoschemi chiusi $Z$ con $P_Z = d$.
:::

::: exercise exr:prj-chow {level=4 source=grothendieck1961a}
Sia $S$ uno schema noetheriano e sia $X$ uno schema integro, separato e di tipo finito su $S$. Dimostra che esistono uno schema integro $X'$ quasi-proiettivo su $S$, un $S$-morfismo proprio e suriettivo $\pi : X' \to X$ e un aperto non vuoto $U \subseteq X$ con $\pi^{-1}(U) \cong U$. Dimostra che $X'$ è proiettivo su $S$ se $X$ è proprio su $S$.
:::

::: exercise exr:prj-compute {level=2 compute=true}
Sia $C \subset \mathbb{P}^3$ su $\mathbb{F}_p$ la cubica sghemba con ideale $I = (x_0x_2 - x_1^2, \ x_1x_3 - x_2^2, \ x_0x_3 - x_1x_2)$. Proietta $C$ dai punti $(1 : 0 : 0 : 0)$, $(0 : 1 : 0 : 0)$ e $(1 : 0 : 0 : 1)$ su $\mathbb{P}^2$, con le coordinate $(x_1 : x_2 : x_3)$, $(x_0 : x_2 : x_3)$ e $(x_1 : x_2 : x_0 - x_3)$. Per $p = 7$ e $p = 101$ trova le forme di grado al più $3$ su $\mathbb{P}^2$ che si annullano sull'immagine, con algebra lineare su $\mathbb{F}_p$. Una forma si annulla sull'immagine se il suo pullback lungo $(s : t) \mapsto (s^3 : s^2t : st^2 : t^3)$ è $0$ come polinomio in $s$ e $t$. Gli zeri nei punti su $\mathbb{F}_p$ non bastano. Confronta gli zeri in $\mathbb{P}^2(\mathbb{F}_p)$ con le immagini dei punti di $C(\mathbb{F}_p)$.
:::

::: exercise exr:prj-lean {level=2 lean=true}
Dimostra in Lean che un'immersione chiusa seguita da un morfismo proprio è propria. Deduci che un sottoschema chiuso di $\operatorname{Proj} S_\bullet$ è proprio su $\operatorname{Spec} S_0$ se $S_\bullet$ è un'algebra finitamente generata su $S_0$.
:::

::: lean exr:prj-lean
:::

## Approfondimenti

1. Un amico dice che $\operatorname{Proj}$ è $\operatorname{Spec}$ con gli ideali omogenei. Che cosa c'è di giusto, e che cosa si perde con l'ideale irrilevante?
2. Gli ideali $(x)$ e $(x^2, xy)$ sono diversi ma danno lo stesso punto. È un difetto del linguaggio, oppure è utile?
3. Che cosa preferiresti usare per dimostrare che un morfismo è proprio: un embedding in $\mathbb{P}^n_S$ o il criterio valutativo? Trova un caso per ciascuno.

Progetto: scegli una superficie $uy = x^m$ e trova ideali di $k[x, y]$ il cui scoppiamento abbia questa superficie come pezzo. Poi fai lo scoppiamento del suo punto singolare, e continua finché tutti i pezzi sono piani.
