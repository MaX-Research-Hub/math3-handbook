---
title: Prodotti che si comportano come moltiplicazioni
source: content/F6-category-theory/10-monoidal-closed/01-mcc-opening.md
source_hash: "5c65d234"
translator: agent
reviewed_by: ""
---

Questa sezione raccoglie prodotti di oggetti che sono associativi e hanno un'unità a meno di isomorfismo naturale, a partire dal prodotto tensoriale di spazi vettoriali.

## Il prodotto tensoriale di spazi vettoriali

Sia $K$ un campo. A2 costruisce il prodotto tensoriale $V \otimes W$ di due spazi vettoriali su $K$ e dimostra nel @thm:tp-isomorphisms che esistono isomorfismi lineari unici
$$ \alpha \colon (U \otimes V) \otimes W \to U \otimes (V \otimes W) , \qquad \lambda \colon K \otimes V \to V , \qquad \sigma \colon V \otimes W \to W \otimes V $$
con $\alpha((u \otimes v) \otimes w) = u \otimes (v \otimes w)$, $\lambda(c \otimes v) = c v$ e $\sigma(v \otimes w) = w \otimes v$. A2 afferma che ciascuno di questi è un isomorfismo naturale. Il prodotto tensoriale è un funtore $\otimes \colon \mathsf{Vect}_K \times \mathsf{Vect}_K \to \mathsf{Vect}_K$, che manda una coppia di applicazioni lineari $f \colon V \to V'$ e $g \colon W \to W'$ nell'applicazione $f \otimes g$ con $(f \otimes g)(v \otimes w) = f(v) \otimes g(w)$ (@prop:tp-map-product). Quindi $(U \otimes V) \otimes W$ e $U \otimes (V \otimes W)$ sono due funtori $\mathsf{Vect}_K^3 \to \mathsf{Vect}_K$, e $\alpha$ è una famiglia di applicazioni fra essi, una per ogni terna di spazi.

La famiglia $\alpha$ è una trasformazione naturale (@def:fnt-natural). Per applicazioni lineari $f \colon U \to U'$, $g \colon V \to V'$ e $h \colon W \to W'$, il quadrato
$$ \alpha_{U', V', W'} \circ ((f \otimes g) \otimes h) = (f \otimes (g \otimes h)) \circ \alpha_{U, V, W} $$
commuta, poiché entrambi i membri mandano $(u \otimes v) \otimes w$ in $f(u) \otimes (g(v) \otimes h(w))$, e questi vettori generano $(U \otimes V) \otimes W$. Ciascun $\alpha_{U, V, W}$ è un isomorfismo, quindi $\alpha$ è un [[natural-isomorphism|isomorfismo naturale]] (@def:fnt-natural-iso). Lo stesso calcolo su $c \otimes v$ e $v \otimes w$ mostra che $\lambda$ e $\sigma$ sono naturali.

In coordinate, con le basi nell'ordine del prodotto di Kronecker (@def:tp-kronecker), la matrice di $\alpha_{U, V, W}$ è la matrice identità (@sec:mcc-monoidal). Lo scambio $\sigma$ ha una matrice di permutazione, che non è la matrice identità quando entrambi gli spazi hanno dimensione almeno $2$.

## Altri tre prodotti

Lo stesso schema compare in altre categorie.

1. *Insiemi.* In $\mathsf{Set}$, l'applicazione $((a, b), c) \mapsto (a, (b, c))$ è una biiezione $(A \times B) \times C \to A \times (B \times C)$. Per un insieme con un punto $1 = \{\ast\}$, l'applicazione $(\ast, a) \mapsto a$ è una biiezione $1 \times A \to A$. Queste biiezioni sono naturali, per il calcolo fatto sopra con gli elementi al posto dei tensori puri. Le stesse applicazioni sono omeomorfismi in $\mathsf{Top}$, rispetto alle topologie prodotto.
2. *Somme dirette.* In $\mathsf{Vect}_K$ la somma diretta $V \oplus W$ è anch'essa associativa a meno dell'isomorfismo naturale $((u, v), w) \mapsto (u, (v, w))$, e lo spazio nullo è l'unità. È il prodotto di $\mathsf{Vect}_K$ (@ex:lim-products), mentre il prodotto tensoriale non lo è, poiché $\dim (V \otimes W) = \dim V \cdot \dim W$.
3. *Endofuntori.* Sia $\mathcal{C}$ una categoria. I funtori $\mathcal{C} \to \mathcal{C}$ formano la categoria di funtori $[\mathcal{C}, \mathcal{C}]$ (@def:fnt-functor-category). La composizione è un prodotto sui suoi oggetti, con il funtore identità $1_{\mathcal{C}}$ come unità. Qui $(H \circ G) \circ F = H \circ (G \circ F)$ e $1_{\mathcal{C}} \circ F = F$ valgono come uguaglianze, e non servono isomorfismi. La composizione agisce anche sui morfismi di $[\mathcal{C}, \mathcal{C}]$, tramite la composizione orizzontale della @def:fnt-horizontal.

A differenza degli altri tre casi, gli endofuntori non hanno in generale un isomorfismo naturale $G \circ F \cong F \circ G$. Per i funtori $F(X) = X \times X$ e $G(X) = X + X$ su $\mathsf{Set}$, un insieme con due punti dà $|G(F(X))| = 8$ e $|F(G(X))| = 16$. Quindi una categoria monoidale non richiede uno scambio: la @sec:mcc-braided lo aggiunge come struttura in più.

## Perché isomorfismi e non uguaglianze

In $\mathsf{Set}$ potremmo identificare $(A \times B) \times C$ con $A \times (B \times C)$, come fanno molti testi. Ma i due insiemi sono diversi, e un calcolo che li identifica usa la biiezione $\alpha$ a ogni passo. Una categoria monoidale registra $\alpha$ come dato, richiede che sia naturale e richiede che i due modi di riassociare quattro fattori coincidano. Il teorema di coerenza della @sec:mcc-coherence giustifica allora l'identificazione.

::: check chk:mcc-opening
1. Dimostra che $\lambda \colon K \otimes V \to V$ è naturale in $V$.
2. Scrivi la matrice dello scambio $\sigma \colon K^2 \otimes K^2 \to K^2 \otimes K^2$ nella base $e_1 \otimes e_1, e_1 \otimes e_2, e_2 \otimes e_1, e_2 \otimes e_2$.
3. Trova due funtori $F, G \colon \mathsf{Set} \to \mathsf{Set}$, diversi da quelli sopra, con $G \circ F \not\cong F \circ G$.
:::
