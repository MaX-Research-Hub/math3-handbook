---
title: Riepilogo
source: content/F6-category-theory/04-yoneda/summary.md
source_hash: "273bbe9b"
translator: agent
reviewed_by: ""
---

- Il teorema di Cayley afferma che un gruppo è determinato dalle sue moltiplicazioni a sinistra, che sono le biiezioni che commutano con le moltiplicazioni a destra (@thm:yon-cayley). Un elemento di un insieme parzialmente ordinato è determinato dal suo insieme discendente (@prop:yon-down-sets). Il lemma di Yoneda è lo stesso enunciato per ogni categoria.
- Un prefascio su $\mathcal{C}$ è un funtore $\mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ (@def:yon-presheaf), ed è rappresentabile quando è naturalmente isomorfo a un funtore Hom $\operatorname{Hom}(-, X)$ (@def:yon-representable). I sottoinsiemi sono rappresentati da $\{0, 1\}$ (@prop:yon-power-set), gli insiemi aperti dallo spazio di Sierpiński (@prop:yon-sierpinski) e le unità di anelli commutativi da $\mathbb{Z}[x, x^{-1}]$ (@prop:yon-ring-units).
- Il lemma di Yoneda: le trasformazioni naturali $\operatorname{Hom}(-, X) \Rightarrow F$ corrispondono agli elementi di $F(X)$, mediante $\alpha \mapsto \alpha_X(1_X)$, con inversa $x \mapsto (f \mapsto F(f)(x))$, e la biiezione è naturale in $X$ e in $F$ (@thm:yon-lemma). La forma covariante vale per i funtori $\mathcal{C} \to \mathsf{Set}$ (@cor:yon-covariant).
- L'immersione di Yoneda $\mathsf{y} \colon \mathcal{C} \to [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ è pienamente fedele (@thm:yon-embedding). Quindi $X \cong Y$ esattamente quando $\operatorname{Hom}(-, X) \cong \operatorname{Hom}(-, Y)$ (@cor:yon-iso), e ogni categoria piccola è equivalente a una sottocategoria piena di una categoria di prefasci.
- Un elemento universale di $F$ è una coppia $(A, a)$ con $a \in F(A)$ tale che ogni elemento di $F$ sia $F(f)(a)$ per un unico $f$ (@def:yon-universal-element). Gli elementi universali sono le rappresentazioni (@prop:yon-universal). I gruppi liberi, gli anelli di polinomi, i campi delle frazioni, gli anelli quoziente, i prodotti tensoriali, i prodotti e gli spazi quoziente sono elementi universali (@ex:yon-universal), e due elementi universali di un funtore sono isomorfi per un unico isomorfismo (@thm:yon-unique).
- La categoria degli elementi $\operatorname{el}(F)$ ha come oggetti le coppie $(X, x)$ con $x \in F(X)$ (@def:yon-elements). I suoi oggetti terminali sono gli elementi universali di $F$, quindi $F$ è rappresentabile esattamente quando $\operatorname{el}(F)$ ha un oggetto terminale (@thm:yon-elements). Per un'azione di un gruppo è il gruppoide d'azione.
- Su una categoria finita, il pacchetto `yoneda` verifica i prefasci, elenca le trasformazioni naturali mediante una ricerca, costruisce la categoria degli elementi, e i suoi test verificano il @thm:yon-lemma e il @thm:yon-elements su grafi casuali.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{Nat}(F, G)$ | l'insieme delle trasformazioni naturali da un funtore $F$ a un funtore $G$ | @sec:yon-representable |
| $\mathsf{y}$ | l'immersione di Yoneda di una categoria $\mathcal{C}$ nei prefasci su $\mathcal{C}$ | @sec:yon-embedding |
| $\mathord{\downarrow} x$ | l'insieme discendente di un elemento $x$ di un insieme parzialmente ordinato, l'insieme dei $y$ con $y \le x$ | @sec:yon-cayley |
| $\operatorname{el}(F)$ | la categoria degli elementi di un prefascio $F$ | @sec:yon-elements |
