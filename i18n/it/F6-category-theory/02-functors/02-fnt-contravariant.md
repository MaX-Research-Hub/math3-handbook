---
title: Funtori contravarianti
source: content/F6-category-theory/02-functors/02-fnt-contravariant.md
source_hash: "b5b0d15c"
translator: agent
reviewed_by: ""
---

Alcune costruzioni invertono le frecce. Un'applicazione lineare $T \colon V \to W$ dà l'applicazione duale $T' \colon W^{*} \to V^{*}$, che va dal duale del codominio al duale del dominio. Un'applicazione di insiemi $f \colon X \to Y$ riporta un sottoinsieme di $Y$ a un sottoinsieme di $X$. Una regola di questo tipo è un funtore definito sulla categoria opposta.

## La definizione

::: definition def:fnt-contravariant (Funtore contravariante)
Un **funtore contravariante** da $\mathcal{C}$ a $\mathcal{D}$ è un funtore $F \colon \mathcal{C}^{\mathrm{op}} \to \mathcal{D}$.
:::

::: lean def:fnt-contravariant
:::

Scritta in modo esplicito, un funtore contravariante assegna a ogni oggetto $X$ un oggetto $F(X)$, e a ogni $f \colon X \to Y$ di $\mathcal{C}$ un morfismo $F(f) \colon F(Y) \to F(X)$, tale che
$$ F(1_X) = 1_{F(X)} , \qquad F(g \circ f) = F(f) \circ F(g) . $$
L'ordine della composizione è invertito, poiché $g \circ f$ in $\mathcal{C}$ è $f \circ g$ in $\mathcal{C}^{\mathrm{op}}$. Un funtore nel senso della @def:fnt-functor si dice covariante quando vogliamo sottolineare la differenza.

## Esempi

::: example ex:fnt-contravariant (Funtori contravarianti)
1. *Spazio duale.* Manda uno spazio vettoriale $V$ su $K$ al suo spazio duale $V^{*}$, e un'applicazione lineare $T \colon V \to W$ alla sua applicazione duale $T' \colon W^{*} \to V^{*}$, $T'(\varphi) = \varphi \circ T$ (@def:dual-map). Allora $(S \circ T)'(\varphi) = \varphi \circ S \circ T = T'(S'(\varphi))$, quindi $(S \circ T)' = T' \circ S'$, e $1_V' = 1_{V^{*}}$. Questo è un funtore $\mathsf{Vect}_K^{\mathrm{op}} \to \mathsf{Vect}_K$.
2. *Immagine inversa.* Manda un insieme $X$ a $\mathcal{P}(X)$, e un'applicazione $f \colon X \to Y$ all'applicazione $\mathcal{P}(Y) \to \mathcal{P}(X)$, $T \mapsto f^{-1}(T)$. Poiché $(g \circ f)^{-1}(T) = f^{-1}(g^{-1}(T))$, questo è un funtore $\mathsf{Set}^{\mathrm{op}} \to \mathsf{Set}$, il funtore contravariante delle parti.
3. *Insiemi aperti.* Manda uno spazio $X$ all'insieme dei suoi aperti, ordinato per inclusione. Un'applicazione continua $f \colon X \to Y$ dà $U \mapsto f^{-1}(U)$ dagli aperti di $Y$ agli aperti di $X$, e questa applicazione è monotona. Questo è un funtore $\mathsf{Top}^{\mathrm{op}} \to \mathsf{Pos}$.
4. *Funzioni su uno spazio.* Manda uno spazio $X$ all'anello $C(X, \mathbb{R})$ delle applicazioni continue $X \to \mathbb{R}$, con la somma e il prodotto puntuale. Un'applicazione continua $f \colon X \to Y$ dà l'applicazione $C(Y, \mathbb{R}) \to C(X, \mathbb{R})$, $\varphi \mapsto \varphi \circ f$. È un omomorfismo di anelli, poiché $(\varphi \psi) \circ f = (\varphi \circ f)(\psi \circ f)$. Questo è un funtore $\mathsf{Top}^{\mathrm{op}} \to \mathsf{CRing}$.
:::

In basi, l'applicazione duale ha la matrice trasposta. Quindi il punto 1 dice che $(BA)^{\mathsf T} = A^{\mathsf T} B^{\mathsf T}$, che A1 ha dimostrato calcolando le voci. La @fig:fnt-dual disegna l'inversione. La @fig:fnt-power-set confronta i due funtori delle parti su un'applicazione: l'immagine diretta va in avanti e la controimmagine torna indietro.

::: figure fig:fnt-dual {fig=f6-fnt-dual width=0.85}
Lo spazio duale come funtore che inverte le frecce. In alto: le applicazioni lineari $A \colon U \to V$ e $B \colon V \to W$. In basso: le loro duali $A' \colon V^{*} \to U^{*}$ e $B' \colon W^{*} \to V^{*}$, e $(BA)' = A' B'$. Il programma verifica la proprietà definitoria $(A' \varphi)(u) = \varphi(Au)$ e la legge $(BA)^{\mathsf T} = A^{\mathsf T} B^{\mathsf T}$ per una matrice $3 \times 2$ e una $2 \times 3$ su $\mathbb{Q}$.
:::

::: figure fig:fnt-power-set {fig=f6-fnt-power-set width=0.9}
I due funtori delle parti sull'applicazione $f \colon \{1, 2, 3\} \to \{a, b\}$ con $f(1) = f(2) = a$ e $f(3) = b$. L'immagine diretta manda $\{1, 2\}$ in $\{a\}$, e la controimmagine manda $\{b\}$ in $\{3\}$. Il programma verifica entrambe le leggi dei funtori per tutte le applicazioni tra insiemi con al massimo tre elementi.
:::

L'immagine diretta e la controimmagine differiscono in ciò che conservano. La controimmagine conserva le unioni, le intersezioni e i complementi, mentre l'immagine diretta conserva solo le unioni. Quindi $T \mapsto f^{-1}(T)$ è un omomorfismo di algebre di Boole, mentre $S \mapsto f(S)$ non lo è.

## Funtori Hom

Ogni oggetto di una categoria localmente piccola dà due funtori verso $\mathsf{Set}$, uno di ciascun tipo.

::: definition def:fnt-hom-functors (Funtori Hom)
Sia $\mathcal{C}$ localmente piccola e sia $X$ un oggetto di $\mathcal{C}$.

1. Il **funtore Hom** $\operatorname{Hom}(X, -) \colon \mathcal{C} \to \mathsf{Set}$ manda $Y$ in $\operatorname{Hom}(X, Y)$, e $g \colon Y \to Y'$ nell'applicazione $h \mapsto g \circ h$.
2. Il funtore Hom $\operatorname{Hom}(-, X) \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ manda $Y$ in $\operatorname{Hom}(Y, X)$, e $f \colon Y' \to Y$ nell'applicazione $h \mapsto h \circ f$, da $\operatorname{Hom}(Y, X)$ a $\operatorname{Hom}(Y', X)$.
:::

::: lean def:fnt-hom-functors
:::

Le leggi sono l'associatività e le leggi dell'identità di $\mathcal{C}$: $(g' \circ g) \circ h = g' \circ (g \circ h)$ e $1 \circ h = h$. Il trattino indica il posto della variabile.

Dai funtori Hom si riottengono funtori familiari. In $\mathsf{Set}$, $\operatorname{Hom}(\{\ast\}, Y)$ è in biiezione con $Y$, e $\operatorname{Hom}(Y, \{0, 1\})$ è in biiezione con $\mathcal{P}(Y)$, tramite la funzione indicatrice di un sottoinsieme. Tramite la seconda biiezione, $h \mapsto h \circ f$ è la controimmagine. In $\mathsf{Vect}_K$, $\operatorname{Hom}(V, K)$ è lo spazio duale e $h \mapsto h \circ T$ è l'applicazione duale. In $\mathsf{Grp}$, $\operatorname{Hom}(\mathbb{Z}, G)$ è in biiezione con $G$, poiché un omomorfismo da $\mathbb{Z}$ è determinato dall'immagine di $1$. Quindi lo spazio duale, la controimmagine e l'insieme sottostante sono funtori Hom travestiti. Il Capitolo 4 studia i funtori isomorfi a un funtore Hom.

::: check chk:fnt-contravariant
1. Sia $T \colon \mathbb{R}^2 \to \mathbb{R}^2$ la rotazione di un angolo retto. Qual è la matrice di $T'$ nella base duale?
2. Sia $f \colon \mathbb{Z} \to \mathbb{Z}$, $n \mapsto 2n$. Calcola $f^{-1}$ dell'insieme dei multipli di $3$, e l'immagine diretta dello stesso insieme.
3. In $\mathsf{Set}$, descrivi $\operatorname{Hom}(\{0, 1\}, Y)$ e l'applicazione $h \mapsto g \circ h$ per $g \colon Y \to Y'$.
:::
