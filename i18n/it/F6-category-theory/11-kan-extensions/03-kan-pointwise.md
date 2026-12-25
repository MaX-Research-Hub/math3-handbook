---
title: La formula puntuale
source: content/F6-category-theory/11-kan-extensions/03-kan-pointwise.md
source_hash: "e19cd460"
translator: agent
reviewed_by: ""
---

Questa sezione calcola le estensioni di Kan come colimiti su categorie comma, e ritrova i $G$-insiemi della @sec:kan-induced.

## Categorie comma su un oggetto

Sia $K \colon \mathcal{C} \to \mathcal{D}$ un funtore e sia $d$ un oggetto di $\mathcal{D}$. La categoria comma $(K \downarrow d)$ ha come oggetti le coppie $(c, a)$ formate da un oggetto $c$ di $\mathcal{C}$ e un morfismo $a \colon K(c) \to d$. Un morfismo $(c, a) \to (c', a')$ è un morfismo $h \colon c \to c'$ di $\mathcal{C}$ tale che $a' \circ K(h) = a$. La categoria comma $(d \downarrow K)$ è la categoria $(X \downarrow G)$ della @def:aft-comma con $X = d$ e $G = K$: i suoi oggetti sono le coppie $(c, a)$ con $a \colon d \to K(c)$.

La proiezione $P_d \colon (K \downarrow d) \to \mathcal{C}$ manda $(c, a)$ in $c$. Un morfismo $g \colon d \to d'$ dà il funtore $(c, a) \mapsto (c, g \circ a)$ da $(K \downarrow d)$ a $(K \downarrow d')$, che commuta con le proiezioni. L'idea della formula è che $(\operatorname{Lan}_K F)(d)$ deve ricevere un morfismo da $F(c)$ per ogni modo $a$ di raggiungere $d$ dall'immagine di $K$, e nient'altro.

## La formula

::: definition def:kan-pointwise (Estensione di Kan puntuale)
Sia $(L, \eta)$ un'estensione di Kan sinistra di $F \colon \mathcal{C} \to \mathcal{E}$ lungo $K$. Per ogni oggetto $d$ di $\mathcal{D}$, i morfismi
$$ \lambda_{(c, a)} = L(a) \circ \eta_c \colon F(c) \to L(d) , \qquad (c, a) \in (K \downarrow d) , $$
formano un cocono su $F \circ P_d$. L'estensione è un'**estensione di Kan puntuale** quando questo cocono è un colimite per ogni $d$. Dualmente, un'estensione di Kan destra $(R, \varepsilon)$ è puntuale quando i morfismi $\varepsilon_c \circ R(a) \colon R(d) \to F(c)$, per $(c, a)$ in $(d \downarrow K)$, formano un limite per ogni $d$.
:::

::: lean def:kan-pointwise
:::

I morfismi formano un cocono: per $h \colon (c, a) \to (c', a')$, la naturalità di $\eta$ dà $L(a') \circ \eta_{c'} \circ F(h) = L(a') \circ L(K(h)) \circ \eta_c = L(a) \circ \eta_c$. Quindi un'estensione di Kan puntuale soddisfa
$$ (\operatorname{Lan}_K F)(d) = \operatorname{colim}_{(c, a) \in (K \downarrow d)} F(c) , \qquad (\operatorname{Ran}_K F)(d) = \lim_{(c, a) \in (d \downarrow K)} F(c) . $$ {#eq:kan-pointwise}

::: theorem thm:kan-pointwise (La formula puntuale)
Siano $K \colon \mathcal{C} \to \mathcal{D}$ e $F \colon \mathcal{C} \to \mathcal{E}$ funtori, con $\mathcal{C}$ piccola e $\mathcal{D}$ localmente piccola. Per ogni oggetto $d$ di $\mathcal{D}$, sia $(L(d), \lambda^d)$ un colimite di $F \circ P_d$. Esiste esattamente un funtore $L$ con questi valori tale che $L(g) \circ \lambda^d_{(c, a)} = \lambda^{d'}_{(c, g \circ a)}$ per ogni $g \colon d \to d'$. Ponendo $\eta_c = \lambda^{K(c)}_{(c, 1_{K(c)})}$, la coppia $(L, \eta)$ è un'estensione di Kan sinistra puntuale di $F$ lungo $K$. Dualmente, i limiti sulle categorie $(d \downarrow K)$ danno un'estensione di Kan destra puntuale.
:::

::: proof
Per $g \colon d \to d'$, i morfismi $\lambda^{d'}_{(c, g \circ a)}$ formano un cocono su $F \circ P_d$, quindi esiste esattamente un $L(g)$ con la proprietà indicata. L'unicità delle fattorizzazioni attraverso un colimite dà $L(g' \circ g) = L(g') \circ L(g)$ e $L(1_d) = 1_{L(d)}$. Per $f \colon c \to c'$ in $\mathcal{C}$, il morfismo $f$ va da $(c, K(f))$ a $(c', 1_{K(c')})$ in $(K \downarrow K(c'))$. Quindi $L(K(f)) \circ \eta_c = \lambda^{K(c')}_{(c, K(f))} = \eta_{c'} \circ F(f)$, e $\eta$ è naturale. Inoltre $L(a) \circ \eta_c = \lambda^d_{(c, a)}$, quindi il cocono della @def:kan-pointwise è il colimite $\lambda^d$.

Sia $S \colon \mathcal{D} \to \mathcal{E}$ un funtore e sia $\alpha \colon F \Rightarrow S \circ K$. Per $h \colon (c, a) \to (c', a')$ si ha $S(a') \circ \alpha_{c'} \circ F(h) = S(a') \circ S(K(h)) \circ \alpha_c = S(a) \circ \alpha_c$. Quindi i morfismi $S(a) \circ \alpha_c$ formano un cocono su $F \circ P_d$, e si fattorizzano come $\beta_d \circ \lambda^d_{(c, a)}$ per un unico $\beta_d \colon L(d) \to S(d)$. Per $g \colon d \to d'$, i morfismi $S(g) \circ \beta_d$ e $\beta_{d'} \circ L(g)$ coincidono su ogni $\lambda^d_{(c, a)}$, poiché entrambi danno $S(g \circ a) \circ \alpha_c$. Quindi sono uguali, e $\beta$ è naturale. In $(c, 1_{K(c)})$ si ottiene $\beta_{K(c)} \circ \eta_c = \alpha_c$, che è l'@eq:kan-left.

Sia $\beta'$ un'altra trasformazione con $\beta' K \circ \eta = \alpha$. Allora $\beta'_d \circ \lambda^d_{(c, a)} = \beta'_d \circ L(a) \circ \eta_c = S(a) \circ \beta'_{K(c)} \circ \eta_c = S(a) \circ \alpha_c$. Quindi $\beta' = \beta$ per l'unicità della fattorizzazione. La dimostrazione per le estensioni di Kan destre è dualmente la stessa.
:::

::: lean thm:kan-pointwise
:::

Le categorie $(K \downarrow d)$ sono piccole, poiché $\mathcal{C}$ è piccola e $\mathcal{D}$ è localmente piccola. Quindi quando $\mathcal{E}$ è cocompleta (@def:lim-complete), ogni funtore $F$ ha un'estensione di Kan sinistra puntuale lungo $K$. Due estensioni di Kan sinistre di $F$ sono isomorfe mediante un isomorfismo che rispetta le unità, quindi in questo caso ogni estensione di Kan sinistra di $F$ lungo $K$ è puntuale. In $\mathsf{Set}$, la @prop:lim-set calcola il colimite: $(\operatorname{Lan}_K F)(d)$ è l'insieme delle coppie $((c, a), x)$ con $x \in F(c)$, modulo la relazione di equivalenza generata da $((c, a), x) \sim ((c', a'), F(h)(x))$ per $h \colon (c, a) \to (c', a')$.

Quando $K$ è pienamente fedele (@def:fnt-full-faithful), l'oggetto $(c, 1_{K(c)})$ è terminale in $(K \downarrow K(c))$, poiché ogni $a \colon K(c') \to K(c)$ è $K(h)$ per un unico $h \colon c' \to c$. Un colimite su una categoria con oggetto terminale $t$ è il valore in $t$, con la coproiezione $1$. Quindi l'unità $\eta_c$ di un'estensione di Kan sinistra puntuale lungo un funtore $K$ pienamente fedele è un isomorfismo, e $\operatorname{Lan}_K F$ è un'estensione di $F$ a meno di isomorfismo.

## Esempi

La @fig:kan-comma calcola le categorie comma per un funtore fra due insiemi parzialmente ordinati. In un insieme parzialmente ordinato esiste al massimo un morfismo $K(c) \to d$, quindi $(K \downarrow d)$ è il sottoinsieme parzialmente ordinato degli elementi $c$ con $K(c) \le d$.

::: figure fig:kan-comma {fig=f6-kan-comma width=0.95}
Le categorie comma $(K \downarrow d)$ per un funtore $K$ dall'insieme parzialmente ordinato $x \le z \ge y$ alla catena $0 < 1 < 2$. A sinistra: il funtore $K$ con $K(x) = 0$, $K(y) = 1$ e $K(z) = 2$. A destra: le categorie comma $(K \downarrow 0)$, $(K \downarrow 1)$ e $(K \downarrow 2)$, con i loro oggetti in nero. Hanno $1$, $2$ e $3$ oggetti e $1$, $2$ e $5$ morfismi. La categoria $(K \downarrow 1)$ è discreta, e $(K \downarrow 2)$ ha l'oggetto terminale $z$, quindi $(\operatorname{Lan}_K F)(1) = F(x) \sqcup F(y)$ e $(\operatorname{Lan}_K F)(2) = F(z)$ per ogni $F$. Il programma prende l'$F$ con $F(x) = \{0\}$ e $F(y) = F(z) = \{0, 1\}$, dove $F(x \le z)$ manda $0$ in $0$ e $F(y \le z)$ è l'identità. Calcola $\operatorname{Lan}_K F$ e $\operatorname{Ran}_K F$ e trova le cardinalità $1$, $3$, $2$ e $1$, $2$, $2$.
:::

Altri tre esempi confrontano la formula con risultati precedenti.

1. *Colimiti.* Lungo $! \colon \mathcal{C} \to \mathsf{1}$, la proiezione $(! \downarrow \ast) \to \mathcal{C}$ è un isomorfismo, quindi l'@eq:kan-pointwise dà $\operatorname{colim} F$, come nella @prop:kan-limits.
2. *L'identità.* Lungo $1_{\mathcal{C}}$, la formula dà di nuovo $F$ (@exr:kan-comma-identity).
3. *$G$-insiemi indotti.* Lungo $i \colon \mathsf{B}H \to \mathsf{B}G$, gli oggetti di $(i \downarrow \ast)$ sono gli elementi $g \in G$, e un morfismo $g' \to g$ è un $h \in H$ con $g h = g'$. Quindi il colimite in $\mathsf{Set}$ è $G \times X$ modulo $(g h, x) \sim (g, h \cdot x)$, che è l'@eq:kan-induced, e $g'$ agisce tramite $[g, x] \mapsto [g' g, x]$. Dualmente, $(\ast \downarrow i)$ ha un morfismo $g \to h g$ per ogni $h \in H$, e il suo limite è l'insieme delle famiglie $(x_g)$ con $x_{h g} = h \cdot x_g$, che è $\operatorname{Hom}_H(G, X)$.

::: check chk:kan-pointwise
1. Per il funtore $K$ della @fig:kan-comma, elenca gli oggetti e i morfismi di $(0 \downarrow K)$. Calcola $(\operatorname{Ran}_K F)(0)$ per $|F(x)| = |F(y)| = |F(z)| = 2$, con entrambi i morfismi $F(x) \to F(z)$ e $F(y) \to F(z)$ uguali all'identità.
2. Supponiamo che non esista alcun morfismo $K(c) \to d$ per nessun $c$. Trova $(\operatorname{Lan}_K F)(d)$.
3. Sia $G = \mathbb{Z}/2$ e $H = \{0\}$. Usa la formula per trovare $|(\operatorname{Lan}_i X)(\ast)|$ e $|(\operatorname{Ran}_i X)(\ast)|$ per $|X| = 3$.
:::
