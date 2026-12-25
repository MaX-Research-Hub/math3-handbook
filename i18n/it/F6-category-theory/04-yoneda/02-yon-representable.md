---
title: Prefasci e funtori rappresentabili
source: content/F6-category-theory/04-yoneda/02-yon-representable.md
source_hash: "e52eb655"
translator: agent
reviewed_by: ""
---

Il funtore $\operatorname{Hom}(-, X)$ è uno tra molti funtori $\mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$. Questa sezione introduce la nozione generale e isola i funtori isomorfi a un funtore Hom. Molte costruzioni note sono di questo secondo tipo.

## Prefasci

::: definition def:yon-presheaf (Prefascio)
Sia $\mathcal{C}$ una categoria. Un **prefascio** su $\mathcal{C}$ è un funtore $F \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$. Un morfismo di prefasci è una trasformazione naturale. Per una categoria piccola $\mathcal{C}$, i prefasci su $\mathcal{C}$ formano la categoria di funtori $[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ (@def:fnt-functor-category).
:::

::: lean def:yon-presheaf
:::

Quindi un prefascio assegna un insieme $F(X)$ a ogni oggetto $X$, e a ogni $f \colon Y \to X$ un'applicazione $F(f) \colon F(X) \to F(Y)$ in direzione inversa, con $F(1_X) = 1_{F(X)}$ e $F(g \circ f) = F(f) \circ F(g)$. Un elemento di $F(X)$ è un elemento di $F$ in $X$. Una trasformazione naturale $\alpha \colon F \Rightarrow G$ ha un'applicazione $\alpha_X \colon F(X) \to G(X)$ per ogni $X$, e il suo quadrato per $f \colon Y \to X$ si scrive $\alpha_Y \circ F(f) = G(f) \circ \alpha_X$. Scriviamo $\operatorname{Nat}(F, G)$ per la classe delle trasformazioni naturali da $F$ a $G$. È un insieme quando $\mathcal{C}$ è piccola.

::: example ex:yon-presheaves (Prefascio)
1. *Funtori hom.* Per ogni oggetto $X$ di una categoria localmente piccola, $\operatorname{Hom}(-, X)$ è un prefascio, con $\operatorname{Hom}(f, X) \colon h \mapsto h \circ f$ (@def:fnt-hom-functors).
2. *Sottoinsiemi e aperti.* Il funtore contravariante delle parti $\mathcal{P} \colon \mathsf{Set}^{\mathrm{op}} \to \mathsf{Set}$ manda $f$ in $T \mapsto f^{-1}(T)$ (@ex:fnt-contravariant). Allo stesso modo, $X \mapsto \mathcal{T}_X$, l'insieme degli aperti di uno spazio $X$, è un prefascio $\mathcal{T}$ su $\mathsf{Top}$, poiché la controimmagine di un aperto per un'applicazione continua è aperta. Lo spazio duale $V \mapsto V^{*}$, come insieme, è un prefascio su $\mathsf{Vect}_K$.
3. *Azioni a destra.* Un prefascio su $\mathsf{B}G$ è un insieme $X = F(\ast)$ con applicazioni $F(g)$ tali che $F(g h) = F(h) \circ F(g)$. Ponendo $x \cdot g = F(g)(x)$, questo diventa $x \cdot (g h) = (x \cdot g) \cdot h$ e $x \cdot 1 = x$, un'azione a destra di $G$ su $X$. Il prefascio $\operatorname{Hom}(-, \ast)$ è $G$ che agisce su sé stesso per moltiplicazione a destra, $h \cdot g = h g$.
4. *Grafi.* Un prefascio sulla coppia parallela dell'@ex:cat-finite, con $u, v \colon 0 \to 1$, è dato da due insiemi $F(0)$ e $F(1)$ e due applicazioni $F(u), F(v) \colon F(1) \to F(0)$. Chiama vertici gli elementi di $F(0)$ e archi quelli di $F(1)$. L'arco $e$ va dal vertice $F(u)(e)$ al vertice $F(v)(e)$. Quindi un prefascio è un grafo orientato, in cui sono ammessi cappi e più archi tra due vertici. Un morfismo di prefasci è un'applicazione tra vertici e un'applicazione tra archi che conservano gli estremi di ogni arco.
5. *Restrizione.* Sia $X$ uno spazio e siano i suoi aperti ordinati per inclusione. Il prefascio $U \mapsto C(U, \mathbb{R})$ manda $V \subseteq U$ nella restrizione delle funzioni $C(U, \mathbb{R}) \to C(V, \mathbb{R})$. Il nome prefascio deriva da questo caso, che il Capitolo 12 studia.
:::

## Funtori rappresentabili

::: definition def:yon-representable (Funtore rappresentabile)
Sia $\mathcal{C}$ una categoria localmente piccola. Un prefascio $F$ su $\mathcal{C}$ è **rappresentabile** quando esiste un oggetto $A$ e un isomorfismo naturale $\alpha \colon \operatorname{Hom}(-, A) \Rightarrow F$. La coppia $(A, \alpha)$ è una rappresentazione di $F$, e $A$ rappresenta $F$. Allo stesso modo, un funtore $G \colon \mathcal{C} \to \mathsf{Set}$ è rappresentabile quando è naturalmente isomorfo a $\operatorname{Hom}(A, -)$ per un qualche oggetto $A$.
:::

::: lean def:yon-representable
:::

I funtori Hom sono rappresentabili, con $\alpha$ l'identità. Il primo esempio interessante è quello delle parti.

::: proposition prop:yon-power-set (L'insieme delle parti è rappresentabile)
Il funtore contravariante delle parti $\mathcal{P} \colon \mathsf{Set}^{\mathrm{op}} \to \mathsf{Set}$ è rappresentato da $\{0, 1\}$. Le applicazioni $\alpha_X \colon \operatorname{Hom}(X, \{0, 1\}) \to \mathcal{P}(X)$, $\chi \mapsto \chi^{-1}(1)$, formano un isomorfismo naturale.
:::

::: proof
Ogni $\alpha_X$ è una biiezione. La sua inversa manda un sottoinsieme $S$ nella sua funzione indicatrice, che vale $1$ su $S$ e $0$ fuori da $S$. Per la naturalità, sia $f \colon Y \to X$ e $\chi \colon X \to \{0, 1\}$. Allora
$$ \alpha_Y(\chi \circ f) = (\chi \circ f)^{-1}(1) = f^{-1}(\chi^{-1}(1)) = \mathcal{P}(f)(\alpha_X(\chi)) . $$
Quindi il quadrato di $f$ commuta, e $\alpha$ è un isomorfismo naturale (@def:fnt-natural-iso).
:::

::: lean prop:yon-power-set
:::

La @fig:yon-representable disegna la biiezione per un insieme con tre elementi. La stessa dimostrazione funziona per gli spazi, con una modifica: l'insieme a due punti richiede una topologia per cui $\chi$ è continua esattamente quando $\chi^{-1}(1)$ è aperto. Lo spazio di Sierpiński $S = \{0, 1\}$, con aperti $\varnothing$, $\{1\}$ e $S$ (@ex:tsp-five), è questo spazio.

::: figure fig:yon-representable {fig=f6-yon-representable width=0.85}
La biiezione della @prop:yon-power-set per $X = \{1, 2, 3\}$. A sinistra: gli otto sottoinsiemi di $X$, ordinati per inclusione. A destra: le otto applicazioni $\chi \colon X \to \{0, 1\}$, ciascuna scritta come la parola $\chi(1)\chi(2)\chi(3)$, nel punto corrispondente al sottoinsieme $\chi^{-1}(1)$. Il programma verifica che $\chi \mapsto \chi^{-1}(1)$ è una biiezione e che è naturale: per tutte le applicazioni $f$ tra insiemi con al massimo tre elementi, $(\chi \circ f)^{-1}(1) = f^{-1}(\chi^{-1}(1))$.
:::

::: proposition prop:yon-sierpinski (Gli aperti sono applicazioni nello spazio di Sierpiński)
Il prefascio $\mathcal{T}$ degli aperti su $\mathsf{Top}$ è rappresentato dallo spazio di Sierpiński $S$. Le applicazioni $\operatorname{Hom}(X, S) \to \mathcal{T}_X$, $\chi \mapsto \chi^{-1}(1)$, formano un isomorfismo naturale.
:::

::: proof
Sia $\chi \colon X \to S$ un'applicazione qualsiasi. Le controimmagini degli aperti $\varnothing$ e $S$ sono $\varnothing$ e $X$, che sono aperti. Quindi $\chi$ è continua esattamente quando $\chi^{-1}(1)$ è aperto. Perciò $\chi \mapsto \chi^{-1}(1)$ è una biiezione dalle applicazioni continue $X \to S$ agli aperti di $X$, con la funzione indicatrice di $U$ come inversa. La naturalità è il calcolo nella dimostrazione della @prop:yon-power-set.
:::

::: lean prop:yon-sierpinski
:::

La @fig:yon-sierpinski mostra uno spazio con tre punti e uno dei suoi aperti come applicazione verso $S$.

::: figure fig:yon-sierpinski {fig=f6-yon-sierpinski width=0.8}
A sinistra: lo spazio $X = \{a, b, c\}$ con aperti $\varnothing$, $\{a\}$, $\{a, b\}$ e $X$, disegnato come scatole annidate. A destra: lo spazio di Sierpiński $S$, con il suo unico aperto $1$. L'aperto $U = \{a, b\}$ è l'applicazione $\chi_U$ con $\chi_U(a) = \chi_U(b) = 1$ e $\chi_U(c) = 0$, nel colore d'accento. Il programma elenca le $29$ topologie su un insieme con tre elementi e verifica per ciascuna che le applicazioni continue verso $S$ e gli aperti corrispondono tramite $\chi \mapsto \chi^{-1}(1)$.
:::

I funtori rappresentabili sono comuni tra i funtori covarianti quanto tra i prefasci. Nell'esempio seguente, i punti da 1 a 3 sono funtori covarianti, e il punto 4 è un prefascio.

::: example ex:yon-representable (Funtori rappresentabili)
1. *Gruppi.* Il funtore dimenticante $U \colon \mathsf{Grp} \to \mathsf{Set}$ è rappresentato da $\mathbb{Z}$. L'applicazione $\operatorname{Hom}(\mathbb{Z}, G) \to U(G)$, $\varphi \mapsto \varphi(1)$, è una biiezione, poiché un omomorfismo $\varphi$ è determinato da $\varphi(1)$, e ogni $g \in G$ dà $n \mapsto g^n$. È naturale, poiché $\psi(\varphi(1)) = (\psi \circ \varphi)(1)$ per ogni omomorfismo $\psi \colon G \to G'$.
2. *Anelli.* Il funtore dimenticante $\mathsf{CRing} \to \mathsf{Set}$ è rappresentato da $\mathbb{Z}[x]$, tramite $\varphi \mapsto \varphi(x)$. Per un anello commutativo $R$ esiste esattamente un omomorfismo $\mathbb{Z} \to R$, e la proprietà della @prop:pring-universal, lo estende in un unico modo a un omomorfismo con $x \mapsto r$, per ogni $r \in R$.
3. *Spazi.* Il funtore dimenticante $\mathsf{Top} \to \mathsf{Set}$ è rappresentato dallo spazio $\{\ast\}$ con un punto, tramite $f \mapsto f(\ast)$. Ogni applicazione da uno spazio con un punto è continua.
4. *Forme lineari.* Lo spazio duale, come prefascio di insiemi su $\mathsf{Vect}_K$, è $\operatorname{Hom}(-, K)$, poiché una forma lineare su $V$ è un'applicazione lineare $V \to K$. Quindi $K$ lo rappresenta, con $\alpha$ l'identità.
:::

L'esempio seguente richiede un quoziente di un anello di polinomi in due variabili. Sia $\mathbb{Z}[x, x^{-1}]$ l'anello $\mathbb{Z}[x, y]/(xy - 1)$, in cui la classe di $y$ è un inverso della classe di $x$.

::: proposition prop:yon-ring-units (Le unità sono rappresentabili)
Il funtore $\mathsf{CRing} \to \mathsf{Set}$ che manda un anello $R$ nel suo insieme $R^{\times}$ delle unità (@def:rng-unit), e un omomorfismo nella sua restrizione, è rappresentato da $\mathbb{Z}[x, x^{-1}]$. La biiezione manda $\varphi$ in $\varphi(x)$.
:::

::: proof
Un omomorfismo conserva $1$, quindi manda un'unità $a$ con inverso $b$ in un'unità $\varphi(a)$ con inverso $\varphi(b)$. Quindi il funtore è ben definito. Per la @prop:rquo-universal, un omomorfismo $\mathbb{Z}[x, y]/(xy - 1) \to R$ è la stessa cosa di un omomorfismo $\Phi \colon \mathbb{Z}[x, y] \to R$ il cui nucleo contiene $xy - 1$. Per la @prop:pring-universal, applicato prima a $\mathbb{Z}[x]$ e poi a $\mathbb{Z}[x][y]$, un tale $\Phi$ è la stessa cosa di una coppia $(a, b) = (\Phi(x), \Phi(y))$ in $R$ con $ab = 1$. Un'unità ha esattamente un inverso, quindi queste coppie corrispondono alle unità $a$ di $R$. La biiezione è naturale, poiché un omomorfismo $R \to R'$ agisce su $a$ nello stesso modo da entrambe le parti.
:::

::: lean prop:yon-ring-units
:::

In ogni esempio la rappresentazione è determinata da un singolo elemento. Per $\mathcal{P}$ è il sottoinsieme $\{1\}$ di $\{0, 1\}$, immagine dell'applicazione identità. Per $U$ sui gruppi è $1 \in \mathbb{Z}$, e per le unità è $x$. Il lemma di Yoneda della sezione seguente mostra che ciò accade sempre.

::: check chk:yon-representable
1. Dimostra che il prefascio $X \mapsto \mathcal{P}(X) \times \mathcal{P}(X)$ su $\mathsf{Set}$ è rappresentato da un insieme con quattro elementi.
2. Nel grafo di un prefascio sulla coppia parallela, quali sono i vertici e gli archi di $\operatorname{Hom}(-, 0)$ e di $\operatorname{Hom}(-, 1)$?
3. Quale sottoinsieme di $\{0, 1\}$ corrisponde all'applicazione identità di $\{0, 1\}$ nella @prop:yon-power-set? Quale aperto di $S$ corrisponde all'applicazione identità di $S$ nella @prop:yon-sierpinski?
:::
