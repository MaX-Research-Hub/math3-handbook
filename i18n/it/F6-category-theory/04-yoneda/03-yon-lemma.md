---
title: Il lemma di Yoneda
source: content/F6-category-theory/04-yoneda/03-yon-lemma.md
source_hash: "b37793e4"
translator: agent
reviewed_by: ""
---

Una trasformazione naturale da un funtore Hom sembra un oggetto grande: un'applicazione in ogni oggetto della categoria, con un quadrato per ogni morfismo. Questa sezione mostra che si tratta invece di un singolo elemento. Il risultato è il **lemma di Yoneda**. La dimostrazione segue l'elemento $1_X$ attraverso un quadrato, come nella dimostrazione del @thm:yon-cayley.

## Il lemma

Sia $F$ un prefascio su $\mathcal{C}$ e sia $X$ un oggetto. Una trasformazione naturale $\alpha \colon \operatorname{Hom}(-, X) \Rightarrow F$ ha una componente $\alpha_X \colon \operatorname{Hom}(X, X) \to F(X)$, e $\operatorname{Hom}(X, X)$ contiene un elemento speciale, $1_X$.

::: theorem thm:yon-lemma (Il lemma di Yoneda)
Sia $\mathcal{C}$ una categoria localmente piccola, sia $F$ un prefascio su $\mathcal{C}$ e sia $X$ un oggetto di $\mathcal{C}$.

1. L'applicazione
$$ \theta \colon \operatorname{Nat}(\operatorname{Hom}(-, X), F) \to F(X) , \qquad \alpha \mapsto \alpha_X(1_X) , $$
è una biiezione. La sua inversa manda $x \in F(X)$ nella trasformazione $\alpha^x$ con componenti $\alpha^x_Y(f) = F(f)(x)$, per $f \colon Y \to X$.
2. Sia $\mathcal{C}$ piccola. Allora $\theta$ è naturale in $X$ e in $F$. Per $h \colon X' \to X$ e per un morfismo di prefasci $\beta \colon F \Rightarrow G$,
$$ \theta(\alpha \circ \operatorname{Hom}(-, h)) = F(h)(\theta(\alpha)) , \qquad \theta(\beta \circ \alpha) = \beta_X(\theta(\alpha)) . $$
:::

::: lean thm:yon-lemma
:::

Qui $\operatorname{Hom}(-, h) \colon \operatorname{Hom}(-, X') \Rightarrow \operatorname{Hom}(-, X)$ è la trasformazione $g \mapsto h \circ g$. È naturale, poiché $h \circ (g \circ f) = (h \circ g) \circ f$.

::: proof
La dimostrazione ha cinque passi.

1. *$\alpha^x$ è naturale.* Sia $x \in F(X)$ e $g \colon Y' \to Y$. Per $f \colon Y \to X$,
$$ F(g)(\alpha^x_Y(f)) = F(g)(F(f)(x)) = F(f \circ g)(x) = \alpha^x_{Y'}(f \circ g) , $$
poiché $F$ inverte le composizioni. Il membro di destra è $\alpha^x_{Y'}$ applicato a $\operatorname{Hom}(g, X)(f)$, quindi il quadrato di $g$ commuta.
2. *$\theta(\alpha^x) = x$.* Per definizione, $\theta(\alpha^x) = \alpha^x_X(1_X) = F(1_X)(x) = x$.
3. *Ogni $\alpha$ è $\alpha^x$ con $x = \theta(\alpha)$.* Sia $\alpha$ naturale e sia $f \colon Y \to X$. Il quadrato di $\alpha$ per $f$ dice $\alpha_Y(h \circ f) = F(f)(\alpha_X(h))$ per ogni $h \in \operatorname{Hom}(X, X)$. Prendiamo $h = 1_X$:
$$ \alpha_Y(f) = F(f)(\alpha_X(1_X)) = F(f)(\theta(\alpha)) = \alpha^{\theta(\alpha)}_Y(f) . $$
4. *$\theta$ è una biiezione.* I passi 2 e 3 dicono che $x \mapsto \alpha^x$ è sia inversa destra sia inversa sinistra di $\theta$.
5. *Naturalità.* Per $h \colon X' \to X$, la trasformazione $\alpha \circ \operatorname{Hom}(-, h)$ manda $1_{X'}$ in $\alpha_{X'}(h)$. Per il passo 3 questo vale $F(h)(\theta(\alpha))$. Per $\beta \colon F \Rightarrow G$, la trasformazione $\beta \circ \alpha$ manda $1_X$ in $\beta_X(\alpha_X(1_X)) = \beta_X(\theta(\alpha))$.
:::

Il passo 3 è l'intera idea, e la @fig:yon-lemma la illustra. Il quadrato di $\alpha$ per $f$ porta l'elemento $1_X$ a $f$ da un lato e a $\theta(\alpha)$ dall'altro. Poiché il quadrato commuta, $\alpha_Y(f)$ è determinato da $\theta(\alpha)$. Le moltiplicazioni a destra nella dimostrazione del @thm:yon-cayley svolgono il ruolo delle applicazioni $\operatorname{Hom}(f, X)$.

::: figure fig:yon-lemma {fig=f6-yon-lemma width=0.85}
Il quadrato della dimostrazione. A sinistra: il quadrato di naturalità di $\alpha \colon \operatorname{Hom}(-, X) \Rightarrow F$ per $f \colon Y \to X$. A destra: lo stesso quadrato sugli elementi. L'identità $1_X$ va a $x = \alpha_X(1_X)$ lungo il lato superiore e a $f$ lungo il lato sinistro, quindi $\alpha_Y(f) = F(f)(x)$. Il programma prende $200$ grafi casuali come prefasci sulla coppia parallela, elenca ogni trasformazione naturale da $\operatorname{Hom}(-, 0)$ e da $\operatorname{Hom}(-, 1)$ e verifica questa equazione per ciascuna di esse.
:::

Le due equazioni del punto 2 dicono che due quadrati commutano, uno per un morfismo $h$ e uno per un morfismo di prefasci $\beta$. La @fig:yon-naturality li disegna. A parole: $\theta$ non dipende da come si chiamano gli oggetti e i prefasci.

::: figure fig:yon-naturality {fig=f6-yon-naturality width=0.9}
La naturalità di $\theta$. A sinistra: in $X$, per $h \colon X' \to X$. A destra: in $F$, per $\beta \colon F \Rightarrow G$. Le applicazioni verticali a sinistra di ogni quadrato si compongono con $\operatorname{Hom}(-, h)$ e con $\beta$. Il programma verifica entrambi i quadrati per grafi casuali come prefasci sulla coppia parallela, per $h = u$ e $h = v$, e per $10$ morfismi $\beta$ tra grafi casuali, trovati mediante una ricerca.
:::

## Esempi

Il lemma assume una forma diversa in ogni categoria.

::: example ex:yon-lemma (Il lemma di Yoneda in quattro categorie)
1. *Gruppi.* Sia $\mathcal{C} = \mathsf{B}G$ e sia $F$ un'azione a destra di $G$ su un insieme $Y$, come nell'@ex:yon-presheaves. Il prefascio $\operatorname{Hom}(-, \ast)$ è $G$ con la moltiplicazione a destra, e una trasformazione naturale è un'applicazione $\sigma \colon G \to Y$ con $\sigma(h g) = \sigma(h) \cdot g$. Il lemma dice che $\sigma$ è determinata da $\sigma(1)$, con $\sigma(g) = \sigma(1) \cdot g$, e che ogni $y \in Y$ ne determina una. Per $Y = G$ questo è il @thm:yon-cayley.
2. *Insiemi parzialmente ordinati.* Sia $P$ un insieme parzialmente ordinato e $D$ un insieme discendente. Sia $F(y)$ un insieme con un elemento quando $y \in D$ e vuoto altrimenti. Poiché $D$ è un insieme discendente, questo è un prefascio. Una trasformazione naturale $\operatorname{Hom}(-, x) \Rightarrow F$ è un'applicazione da un insieme con un elemento a $F(y)$ per ogni $y \le x$. Esiste una quando $\mathord{\downarrow} x \subseteq D$ e non esiste altrimenti. Il lemma dice che ne esiste esattamente una quando $x \in D$.
3. *Grafi.* Sulla coppia parallela, $\operatorname{Hom}(-, 0)$ è il grafo con un vertice e nessun arco, e $\operatorname{Hom}(-, 1)$ è il grafo con un arco tra due vertici distinti. Un morfismo dal primo grafo a un grafo $F$ sceglie un vertice di $F$. Un morfismo dal secondo sceglie un arco, insieme ai suoi estremi. Il lemma dice lo stesso: $F(0)$ è l'insieme dei vertici e $F(1)$ è l'insieme degli archi.
4. *Insiemi.* Sia $\mathcal{C} = \mathsf{Set}$ e $F = \mathcal{P}$. Le trasformazioni naturali $\operatorname{Hom}(-, X) \Rightarrow \mathcal{P}$ corrispondono ai sottoinsiemi $S \subseteq X$. Quella che corrisponde a $S$ manda $f \colon Y \to X$ in $f^{-1}(S)$.
:::

Il caso $F = \operatorname{Hom}(-, Y)$ è abbastanza importante da meritare un enunciato separato. È alla base della sezione seguente.

::: corollary cor:yon-hom (Trasformazioni tra funtori Hom)
Sia $\mathcal{C}$ una categoria localmente piccola. Ogni trasformazione naturale $\alpha \colon \operatorname{Hom}(-, X) \Rightarrow \operatorname{Hom}(-, Y)$ è $\operatorname{Hom}(-, h)$, la composizione con $h$, per esattamente un morfismo $h \colon X \to Y$, vale a dire $h = \alpha_X(1_X)$.
:::

::: proof
Per il @thm:yon-lemma, $\alpha = \alpha^h$ per esattamente un $h \in \operatorname{Hom}(X, Y)$, vale a dire $h = \alpha_X(1_X)$. Per $f \colon Z \to X$, $\alpha^h_Z(f) = \operatorname{Hom}(f, Y)(h) = h \circ f$. Quindi $\alpha^h = \operatorname{Hom}(-, h)$.
:::

::: lean cor:yon-hom
:::

## La forma covariante

Ogni enunciato su $\mathcal{C}$ ha un enunciato duale su $\mathcal{C}^{\mathrm{op}}$ (@thm:cat-duality). Un funtore $G \colon \mathcal{C} \to \mathsf{Set}$ è un prefascio su $\mathcal{C}^{\mathrm{op}}$, e $\operatorname{Hom}_{\mathcal{C}^{\mathrm{op}}}(-, A) = \operatorname{Hom}_{\mathcal{C}}(A, -)$. Quindi il lemma ha una seconda forma.

::: corollary cor:yon-covariant (Il lemma di Yoneda covariante)
Sia $\mathcal{C}$ una categoria localmente piccola, sia $G \colon \mathcal{C} \to \mathsf{Set}$ un funtore e sia $A$ un oggetto. L'applicazione $\alpha \mapsto \alpha_A(1_A)$ è una biiezione da $\operatorname{Nat}(\operatorname{Hom}(A, -), G)$ a $G(A)$. La sua inversa manda $a \in G(A)$ nella trasformazione con componenti $f \mapsto G(f)(a)$, per $f \colon A \to Y$.
:::

::: proof
Applichiamo il @thm:yon-lemma al prefascio $G$ su $\mathcal{C}^{\mathrm{op}}$ e all'oggetto $A$. Un morfismo $f \colon A \to Y$ di $\mathcal{C}$ è un morfismo $Y \to A$ di $\mathcal{C}^{\mathrm{op}}$, e $G$ lo manda in $G(f)$.
:::

::: lean cor:yon-covariant
:::

La forma covariante risponde a una domanda sulle operazioni. Sia $U \colon \mathsf{Grp} \to \mathsf{Set}$ il funtore dimenticante. Una trasformazione naturale $\tau \colon U \Rightarrow U$ è un'applicazione $\tau_G \colon G \to G$ per ogni gruppo, con $\psi(\tau_G(g)) = \tau_{G'}(\psi(g))$ per ogni omomorfismo $\psi$. Le applicazioni $g \mapsto g^n$ sono operazioni di questo tipo. Ce ne sono altre? Per l'@ex:yon-representable, $U \cong \operatorname{Hom}(\mathbb{Z}, -)$. Quindi le operazioni corrispondono agli elementi di $U(\mathbb{Z}) = \mathbb{Z}$ per il @cor:yon-covariant, e l'operazione associata a $n$ è $g \mapsto g^n$. Ogni operazione in una variabile su tutti i gruppi che commuta con tutti gli omomorfismi è una potenza.

::: check chk:yon-lemma
1. Per il prefascio $\mathcal{P}$ su $\mathsf{Set}$ e $X = \{1, 2, 3\}$, scrivi la trasformazione $\alpha^S$ per $S = \{1, 2\}$ nell'applicazione $f \colon \{a, b\} \to X$, $f(a) = 1$, $f(b) = 3$.
2. Sia $F$ il grafo con un vertice e due cappi. Quanti sono i morfismi di grafi da $\operatorname{Hom}(-, 1)$ a $F$?
3. Per il @cor:yon-covariant, quante sono le trasformazioni naturali dal funtore dimenticante $\mathsf{CRing} \to \mathsf{Set}$ a sé stesso? Descrivile.
:::
