---
title: End e coend
source: content/F6-category-theory/11-kan-extensions/06-kan-coends.md
source_hash: "6796d95b"
translator: agent
reviewed_by: ""
---

Questa sezione definisce i coend e gli end, cioè i colimiti e i limiti di un funtore di due variabili lungo la sua diagonale. Con essi la formula puntuale, le trasformazioni naturali e i prodotti tensoriali di moduli si scrivono con un'unica notazione.

## Cocunei e coend

Sia $H \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{E}$ un funtore. Per $f \colon c \to c'$, poni $H(f, c) \colon H(c', c) \to H(c, c)$ e $H(c', f) \colon H(c', c) \to H(c', c')$ per i valori di $H$ su $(f, 1_c)$ e su $(1_{c'}, f)$.

::: definition def:kan-coend (Coend ed end)
Un *cocuneo* di $H$ è un oggetto $e$ con una famiglia di morfismi $w_c \colon H(c, c) \to e$ tale che
$$ w_c \circ H(f, c) = w_{c'} \circ H(c', f) \quad \text{per ogni } f \colon c \to c' . $$ {#eq:kan-cowedge}
Un **coend** di $H$ è un cocuneo universale $(\int^{c} H(c, c), w)$: per ogni cocuneo $(e, v)$ esiste un unico $u \colon \int^{c} H(c, c) \to e$ con $u \circ w_c = v_c$ per ogni $c$. Dualmente, un *cuneo* è una famiglia $w_c \colon e \to H(c, c)$ con $H(c, f) \circ w_c = H(f, c') \circ w_{c'}$, e un *end* $\int_{c} H(c, c)$ è un cuneo universale.
:::

::: lean def:kan-coend
:::

Se $\mathcal{C}$ è piccola e $\mathcal{E} = \mathsf{Set}$, il coend è l'insieme
$$ \int^{c} H(c, c) = \Big( \coprod_c H(c, c) \Big) \Big/ \big( H(f, c)(x) \sim H(c', f)(x) \text{ per } f \colon c \to c' \text{ e } x \in H(c', c) \big) , $$
modulo la relazione di equivalenza generata dalla regola. È il coequalizzatore di due applicazioni $\coprod_{f} H(c', c) \to \coprod_c H(c, c)$, come nella @def:lim-equalizer. L'end è l'insieme delle famiglie $(x_c) \in \prod_c H(c, c)$ con $H(c, f)(x_c) = H(f, c')(x_{c'})$ per ogni $f \colon c \to c'$. La @fig:kan-coend disegna la condizione dell'@eq:kan-cowedge e calcola un coend e un end.

::: figure fig:kan-coend {fig=f6-kan-coend width=0.95}
La condizione di cocuneo, e il coend del funtore Hom di $\mathsf{B}S_3$. A sinistra: un cocuneo di $H \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{E}$ è una famiglia $w_c \colon H(c, c) \to e$ tale che $w_c \circ H(f, c) = w_{c'} \circ H(c', f)$ per ogni $f \colon c \to c'$. Il coend è il cocuneo universale. A destra: per $\mathcal{C} = \mathsf{B}S_3$ e $H$ il funtore Hom, $H(\ast, \ast) = S_3$, e $f$ agisce tramite $x \mapsto x f$ e tramite $x \mapsto f x$. Il coend è $S_3$ modulo $x f \sim f x$, l'insieme delle classi di coniugio: $3$ classi, con $1$, $2$ e $3$ elementi. Il programma calcola le classi e l'end, l'insieme degli elementi $a$ con $f a = a f$ per ogni $f$. L'end ha $1$ elemento, poiché il centro di $S_3$ è $\{1\}$.
:::

Seguono tre esempi.

1. *Classi di coniugio.* Per un gruppo $G$ e il funtore Hom di $\mathsf{B}G$, la regola $x f \sim f x$ è $y \sim f y f^{-1}$ con $y = x f$. Quindi il coend è l'insieme delle classi di coniugio di $G$ (@def:act-conjugacy-class), e l'end è il centro (@def:hom-center).
2. *Prodotti bilanciati.* Sia $A$ un $H$-insieme a destra e $X$ un $H$-insieme a sinistra, e $H$ agisca su $A \times X$ attraverso $A$ nella prima variabile e attraverso $X$ nella seconda. Il coend su $\mathsf{B}H$ è l'insieme $A \times_H X$ delle coppie modulo $(a h, x) \sim (a, h \cdot x)$. Per $A = G$, è il $G$-insieme indotto dell'@eq:kan-induced.
3. *Trasformazioni naturali.* La proposizione successiva scrive $\operatorname{Nat}(F, G)$ come un end. Per il funtore identità di $\mathsf{B}G$, dà di nuovo il centro.

::: proposition prop:kan-end-nat (Trasformazioni naturali come end)
Sia $\mathcal{C}$ piccola, sia $\mathcal{D}$ localmente piccola, e siano $F, G \colon \mathcal{C} \to \mathcal{D}$ funtori. Allora
$$ \operatorname{Nat}(F, G) = \int_{c} \mathcal{D}(F(c), G(c)) , $$ {#eq:kan-end-nat}
l'end del funtore $(c', c) \mapsto \mathcal{D}(F(c'), G(c))$ su $\mathcal{C}^{\mathrm{op}} \times \mathcal{C}$.
:::

::: proof
Un elemento dell'end è una famiglia $\alpha_c \in \mathcal{D}(F(c), G(c))$. Per $f \colon c \to c'$, l'applicazione $H(c, f)$ manda $\alpha_c$ in $G(f) \circ \alpha_c$, e $H(f, c')$ manda $\alpha_{c'}$ in $\alpha_{c'} \circ F(f)$. Quindi la condizione sulla famiglia è $G(f) \circ \alpha_c = \alpha_{c'} \circ F(f)$, che è la naturalità di $\alpha$.
:::

::: lean prop:kan-end-nat
:::

## La formula puntuale come coend

::: proposition prop:kan-coend-formula (La formula puntuale come coend) {lean="none: Mathlib has the coend as a colimit but no computation of it for sets and no link to the pointwise left Kan extension, and comparing the two colimits is long"}
Siano $K \colon \mathcal{C} \to \mathcal{D}$ e $F \colon \mathcal{C} \to \mathsf{Set}$ funtori, con $\mathcal{C}$ piccola e $\mathcal{D}$ localmente piccola. Allora
$$ (\operatorname{Lan}_K F)(d) \cong \int^{c} \mathcal{D}(K(c), d) \times F(c) . $$ {#eq:kan-coend-formula}
:::

::: proof
Poniamo $H(c', c) = \mathcal{D}(K(c'), d) \times F(c)$. Per $f \colon c \to c'$, l'applicazione $H(f, c)$ manda $(a, x)$ in $(a \circ K(f), x)$, e $H(c', f)$ manda $(a, x)$ in $(a, F(f)(x))$. Quindi il coend è l'insieme delle coppie $(a, x)$ modulo $(a \circ K(f), x) \sim (a, F(f)(x))$. Questa è la relazione che la @sec:kan-pointwise dà per il colimite di $F \circ P_d$, con $f \colon (c, a \circ K(f)) \to (c', a)$, quindi l'@eq:kan-pointwise dà l'enunciato.
:::

Per una $\mathcal{E}$ cocompleta e $F \colon \mathcal{C} \to \mathcal{E}$, il prodotto $\mathcal{D}(K(c), d) \times F(c)$ diventa il coprodotto di copie di $F(c)$, una per ogni morfismo $K(c) \to d$, e la formula vale nella stessa forma.

## Il prodotto tensoriale di moduli come coend {#sec:kan-link-a6 link=A6}

Questa sezione collega il capitolo ad A6, e il resto del libro non dipende da essa. Un anello $R$ è una categoria con un solo oggetto, il cui insieme Hom $R$ è un gruppo abeliano e la cui composizione è la moltiplicazione. Un $R$-modulo destro $M$ è un funtore su $R^{\mathrm{op}}$ che è additivo sui morfismi, e un modulo sinistro $N$ è un funtore di questo tipo su $R$. Sostituisci il prodotto di insiemi con il prodotto tensoriale di gruppi abeliani, e forma il funtore $(\ast, \ast) \mapsto M \otimes_{\mathbb{Z}} N$. Un cocuneo verso un gruppo abeliano $e$ è allora un omomorfismo $w \colon M \otimes_{\mathbb{Z}} N \to e$ tale che $w(m r \otimes n) = w(m \otimes r n)$ per ogni $r$. Si tratta delle applicazioni bilanciate $M \times N \to e$ della @def:tnsm-balanced-map. Quindi il coend di questo funtore è l'applicazione bilanciata universale, che è il [[tensor-product-modules|prodotto tensoriale di moduli]] $M \otimes_R N$ della @def:tnsm-tensor-product, per il @thm:tnsm-universal. La costruzione nella @sec:tnsm-construction è la formula del coequalizzatore per questo coend.

::: check chk:kan-coends
1. Calcola il coend e l'end del funtore Hom di $\mathsf{B}(\mathbb{Z}/3)$.
2. Calcola il coend e l'end del funtore Hom dell'insieme parzialmente ordinato $\mathsf{2}$.
3. Sia $A$ un $H$-insieme a destra. Dimostra che $A \times_H H \cong A$, con $H$ che agisce su sé stesso a sinistra.
:::
