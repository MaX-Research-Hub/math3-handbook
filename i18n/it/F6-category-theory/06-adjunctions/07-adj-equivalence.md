---
title: Equivalenze aggiunte
source: content/F6-category-theory/06-adjunctions/07-adj-equivalence.md
source_hash: "50cc7e14"
translator: agent
reviewed_by: ""
---

Un'equivalenza di categorie (@def:eqv-equivalence) ha due isomorfismi naturali $\eta \colon 1 \Rightarrow G \circ F$ e $\varepsilon \colon F \circ G \Rightarrow 1$, senza alcuna condizione che le leghi. Hanno la forma dell'unità e della counità di un'aggiunzione. Questa sezione mostra che possiamo sempre cambiare $\varepsilon$ in modo che valgano le identità triangolari, e che ogni aggiunzione contiene un'equivalenza.

::: definition def:adj-adjoint-equivalence (Equivalenza aggiunta)
Un'**equivalenza aggiunta** tra $\mathcal{C}$ e $\mathcal{D}$ è un'aggiunzione $F \dashv G$, con $F \colon \mathcal{C} \to \mathcal{D}$, la cui unità $\eta$ e la cui counità $\varepsilon$ sono isomorfismi naturali.
:::

::: lean def:adj-adjoint-equivalence
:::

Un'equivalenza aggiunta è un'equivalenza di categorie, con le identità triangolari come condizione aggiuntiva. Invertendo le identità triangolari si ottiene $F(\eta_X)^{-1} \circ \varepsilon_{F(X)}^{-1} = 1$ e $\eta_{G(Y)}^{-1} \circ G(\varepsilon_Y)^{-1} = 1$. Queste sono le identità triangolari per l'unità $\varepsilon^{-1} \colon 1 \Rightarrow F \circ G$ e la counità $\eta^{-1} \colon G \circ F \Rightarrow 1$, quindi in un'equivalenza aggiunta vale anche $G \dashv F$.

::: theorem thm:adj-adjoint-equivalence (Ogni equivalenza è un'equivalenza aggiunta)
Siano $F \colon \mathcal{C} \to \mathcal{D}$ e $G \colon \mathcal{D} \to \mathcal{C}$ un'equivalenza di categorie, con gli isomorfismi naturali $\eta \colon 1 \Rightarrow G \circ F$ e $\varepsilon \colon F \circ G \Rightarrow 1$. Esiste allora esattamente una trasformazione naturale $\varepsilon' \colon F \circ G \Rightarrow 1$ tale che $\eta$ e $\varepsilon'$ siano l'unità e la counità di un'aggiunzione $F \dashv G$. Questa $\varepsilon'$ è un isomorfismo naturale, quindi $F \dashv G$ è un'equivalenza aggiunta, e anche $G \dashv F$.
:::

::: proof
Il funtore $G$ fa parte di un'equivalenza, con l'equivalenza inversa $F$ e gli isomorfismi naturali $\varepsilon^{-1}$ e $\eta^{-1}$. Quindi $G$ è pienamente fedele per il @thm:eqv-criterion.

Sia $X$ un oggetto di $\mathcal{C}$. Mostriamo che $(F(X), \eta_X)$ è una freccia universale da $X$ a $G$. Sia $f \colon X \to G(Y)$. Un morfismo $h \colon F(X) \to Y$ soddisfa $G(h) \circ \eta_X = f$ esattamente quando $G(h) = f \circ \eta_X^{-1}$. Poiché $G$ è pienamente fedele, esattamente un $h$ ha questa proprietà.

Per il @thm:adj-universal-arrows, le frecce universali $\eta_X$ danno un aggiunto sinistro di $G$ con unità $\eta$, e il suo funtore è l'unico che rende $\eta$ naturale. Il funtore $F$ dato rende $\eta$ naturale, quindi l'aggiunto sinistro è $F$. Sia $\varepsilon'$ la counità di questa aggiunzione. Per il @thm:adj-unit-counit la counità è determinata dalla biiezione $\varphi(h) = G(h) \circ \eta_X$, quindi è unica. Poiché $G$ è pienamente fedele, $\varepsilon'$ è un isomorfismo naturale per il @thm:adj-reflective. Per l'osservazione precedente al teorema, $G \dashv F$.
:::

::: lean thm:adj-adjoint-equivalence
:::

In particolare, un'equivalenza inversa di $F$ è sia un aggiunto sinistro sia un aggiunto destro di $F$. Per il @thm:adj-unique è unica a meno di isomorfismo naturale. Ecco tre esempi.

1. *Matrici.* Nel @thm:eqv-mat-vect, $G(V) = \dim V$, e $\varepsilon_V \colon K^n \to V$ manda la base standard nella base scelta di $V$. Qui $G \circ M = 1$, e con $\eta = 1$ le identità triangolari valgono. La base scelta di $K^n$ è quella standard, quindi $\varepsilon_{K^n} = 1$, che è la prima identità. Per la seconda, $G(\varepsilon_V)$ è la matrice di $\varepsilon_V$ nella base standard e nella base scelta, che è la matrice identità. Quindi questa equivalenza è già un'equivalenza aggiunta.
2. *Preordini.* Nell'@ex:eqv-preorder, le categorie sono preordini, ogni diagramma commuta, e le identità triangolari valgono per ogni scelta. Quindi ogni equivalenza di preordini è un'equivalenza aggiunta, come per le connessioni di Galois nella @sec:adj-galois.
3. *Insiemi finiti.* Sia $\mathsf{FinOrd}$ la sottocategoria piena di $\mathsf{FinSet}$ formata dagli insiemi $\{1, \dots, n\}$. L'inclusione $I$ è un'equivalenza. Per ogni insieme finito $X$ con $n$ elementi, scegli una biiezione $\beta_X \colon X \to \{1, \dots, n\}$, con $\beta_X = 1$ per $X$ in $\mathsf{FinOrd}$. Allora $R(X) = \{1, \dots, n\}$, con $R(f) = \beta_Y \circ f \circ \beta_X^{-1}$, è un'equivalenza inversa, e $\beta$ è l'unità di un'equivalenza aggiunta $R \dashv I$ con l'identità come counità.

## Ogni aggiunzione contiene un'equivalenza

Un'aggiunzione la cui unità e la cui counità non sono isomorfismi contiene comunque un'equivalenza. Gli oggetti per i quali l'unità o la counità sono isomorfismi formano due categorie equivalenti.

::: proposition prop:adj-fixed (Gli oggetti fissi di un'aggiunzione)
Sia $F \dashv G$ un'aggiunzione con $F \colon \mathcal{C} \to \mathcal{D}$, unità $\eta$ e counità $\varepsilon$. Sia $\mathcal{C}_1$ la sottocategoria piena di $\mathcal{C}$ formata dagli oggetti $X$ per i quali $\eta_X$ è un isomorfismo, e sia $\mathcal{D}_1$ la sottocategoria piena di $\mathcal{D}$ formata dagli oggetti $Y$ per i quali $\varepsilon_Y$ è un isomorfismo. Allora $F$ manda $\mathcal{C}_1$ in $\mathcal{D}_1$, $G$ manda $\mathcal{D}_1$ in $\mathcal{C}_1$, e le restrizioni di $F$ e $G$ formano un'equivalenza aggiunta $\mathcal{C}_1 \simeq \mathcal{D}_1$.
:::

::: proof
Sia $X$ in $\mathcal{C}_1$. La prima identità triangolare dice $\varepsilon_{F(X)} \circ F(\eta_X) = 1_{F(X)}$. Poiché $F(\eta_X)$ è un isomorfismo, $\varepsilon_{F(X)} = F(\eta_X)^{-1}$ è anche un isomorfismo, quindi $F(X)$ è in $\mathcal{D}_1$. Allo stesso modo la seconda identità triangolare dà $\eta_{G(Y)} = G(\varepsilon_Y)^{-1}$ per $Y$ in $\mathcal{D}_1$, quindi $G(Y)$ è in $\mathcal{C}_1$. Le restrizioni di $\eta$ e $\varepsilon$ sono isomorfismi naturali tra i funtori ristretti, e soddisfano le identità triangolari, poiché queste valgono in $\mathcal{C}$ e $\mathcal{D}$. Quindi formano un'equivalenza aggiunta.
:::

::: lean prop:adj-fixed
:::

Per una connessione di Galois, la @prop:adj-galois-closure dice di più: ogni elemento $f(x)$ è in $\mathcal{D}_1$ e ogni $g(y)$ è in $\mathcal{C}_1$. Per le immagini di un'applicazione, $\mathcal{C}_1$ è l'insieme delle unioni di fibre e $\mathcal{D}_1$ è l'insieme dei sottoinsiemi dell'immagine, come nella @fig:adj-galois. Per gli insiemi degli zeri e gli ideali che si annullano su un insieme, con i polinomi su un campo algebricamente chiuso, $\mathcal{C}_1$ è formata dagli insiemi degli zeri di famiglie di polinomi. Il Nullstellensatz di Hilbert dice che $\mathcal{D}_1$ è formata dagli ideali radicali. Per una sottocategoria riflessiva, $\varepsilon$ è un isomorfismo ovunque, e $\mathcal{C}_1$ è la sottocategoria piena degli oggetti isomorfi agli oggetti di $\mathcal{A}$. Per l'abelianizzazione, $\mathcal{C}_1$ contiene i gruppi abeliani.

## Estensione e restrizione degli scalari {#sec:adj-link-a6 link=A6}

Questa sezione collega il capitolo a A6, e il resto del libro non ne dipende. Sia $\varphi \colon R \to S$ un omomorfismo di anelli commutativi. Un $S$-modulo $N$ è un $R$-modulo tramite $r n = \varphi(r) n$, la sua [[restriction-of-scalars|restrizione degli scalari]] $\varphi^\ast N$, e un'applicazione $S$-lineare è $R$-lineare. Quindi $\varphi^\ast$ è un funtore dagli $S$-moduli agli $R$-moduli. Il suo aggiunto sinistro è l'[[extension-of-scalars|estensione degli scalari]] $M \mapsto S \otimes_R M$ della @def:tnsm-extension-of-scalars.

Per un $R$-modulo $M$ e un $S$-modulo $N$, la biiezione è
$$ \operatorname{Hom}_S(S \otimes_R M, N) \to \operatorname{Hom}_R(M, \varphi^\ast N) , \qquad h \mapsto (m \mapsto h(1 \otimes m)) . $$
La sua inversa manda un $g$ $R$-lineare nell'applicazione $s \otimes m \mapsto s g(m)$. Questa applicazione esiste per il @thm:tnsm-universal, poiché $(s, m) \mapsto s g(m)$ è $R$-bilineare, ed è $S$-lineare. Le due applicazioni sono inverse, poiché i tensori puri $s \otimes m = s (1 \otimes m)$ generano $S \otimes_R M$ (@sec:tnsm-construction). L'unità è $m \mapsto 1 \otimes m$, e la counità $S \otimes_R N \to N$ è $s \otimes n \mapsto s n$. Per $R = S$ e $\varphi = 1$, la counità è l'isomorfismo $R \otimes_R N \cong N$ della @prop:tnsm-unit.

Per $\varphi \colon \mathbb{Z} \to \mathbb{Q}$, l'unità $M \to \mathbb{Q} \otimes_{\mathbb{Z}} M$ elimina la parte di torsione di $M$. Uno spazio vettoriale su $\mathbb{Q}$ non ha torsione, quindi è la riflessione nei gruppi privi di torsione della @sec:adj-reflective, seguita da un secondo passo che rende invertibile la moltiplicazione per ogni $n \ne 0$. La counità $\mathbb{Q} \otimes_{\mathbb{Z}} N \to N$ è un isomorfismo per ogni spazio vettoriale $N$ su $\mathbb{Q}$, quindi la restrizione degli scalari lungo $\mathbb{Z} \to \mathbb{Q}$ è pienamente fedele per il @thm:adj-reflective. Gli spazi vettoriali su $\mathbb{Q}$ formano una sottocategoria riflessiva di $\mathsf{Ab}$. Il cambio di base è un aggiunto sinistro, quindi conserva i colimiti per il @thm:adj-preserves-limits, come somme dirette e conuclei. Questo dà una seconda dimostrazione che il cambio di base conserva i conuclei (@thm:tnsm-right-exact).

::: check chk:adj-equivalence
1. Sia $F \dashv G$ l'aggiunzione $f_\ast \dashv f^\ast$ per $f \colon \{1, 2, 3\} \to \{a, b, c\}$ come nella @fig:adj-galois. Elenca gli oggetti di $\mathcal{C}_1$ e $\mathcal{D}_1$ della @prop:adj-fixed.
2. Per l'aggiunzione $D \dashv U$ tra insiemi e spazi, cosa sono $\mathcal{C}_1$ e $\mathcal{D}_1$?
3. Sia $X$ un insieme con $2$ elementi che non è in $\mathsf{FinOrd}$. Nell'esempio 3 qui sopra, quante scelte di $\beta_X$ ci sono, e ciascuna dà un'equivalenza aggiunta?
:::
