---
title: La categoria delle categorie
source: content/F6-category-theory/02-functors/07-fnt-cat.md
source_hash: "4d018146"
translator: agent
reviewed_by: ""
---

I funtori si compongono, e ogni categoria ha un funtore identità. Quindi le categorie sono a loro volta gli oggetti di una categoria. Questa sezione considera anche i funtori di due variabili, come $\operatorname{Hom}$, che è contravariante in una posizione e covariante nell'altra.

## Cat

La **categoria delle categorie piccole** $\mathsf{Cat}$ ha come oggetti le categorie piccole e come morfismi i funtori tra esse. La composizione dei funtori è quella della @sec:fnt-functors, e l'identità di $\mathcal{C}$ è il funtore identità $1_{\mathcal{C}}$. La composizione è associativa, poiché $H(G(F(f)))$ non dipende da come si legge. Le categorie devono essere piccole affinché $\mathsf{Cat}$ sia localmente piccola: i funtori tra due categorie piccole formano un insieme.

$\mathsf{Cat}$ è grande, quindi non è uno dei suoi oggetti. Al suo interno, un isomorfismo è un funtore $F$ per il quale esiste un funtore $G$ tale che $G \circ F$ e $F \circ G$ siano funtori identità. Il funtore $\mathrm{Mat}_K \to \mathsf{Vect}_K$ della @prop:fnt-mat-vect non è un isomorfismo di categorie, nemmeno quando è ristretto agli spazi di dimensione finita. Il Capitolo 3 sostituisce le uguaglianze $G \circ F = 1$ e $F \circ G = 1$ con isomorfismi naturali.

Alcune costruzioni del Capitolo 1 sono funtori su $\mathsf{Cat}$. La categoria opposta dà un funtore $\mathsf{Cat} \to \mathsf{Cat}$, poiché un funtore $F \colon \mathcal{C} \to \mathcal{D}$ è anche un funtore $\mathcal{C}^{\mathrm{op}} \to \mathcal{D}^{\mathrm{op}}$. La regola $\mathcal{C} \mapsto \operatorname{ob} \mathcal{C}$ è un funtore dimenticante $\mathsf{Cat} \to \mathsf{Set}$. La regola $M \mapsto \mathsf{B}M$ è un funtore $\mathsf{Mon} \to \mathsf{Cat}$, ed è pienamente fedele per il punto 4 dell'@ex:fnt-functors.

## Funtori di due variabili

Un funtore di due variabili è un funtore $F \colon \mathcal{C} \times \mathcal{D} \to \mathcal{E}$ definito su una categoria prodotto, chiamato anche bifuntore. Manda una coppia di morfismi $(f, g)$ in $F(f, g)$. Fissata una variabile si ottiene un funtore nell'altra: $F(X, -) \colon \mathcal{D} \to \mathcal{E}$ manda $g$ in $F(1_X, g)$. L'esempio principale è $\operatorname{Hom}$.

::: example ex:fnt-hom-bifunctor (Il bifuntore Hom)
Sia $\mathcal{C}$ localmente piccola. La regola
$$ (X, Y) \mapsto \operatorname{Hom}(X, Y) , \qquad (f, g) \mapsto \bigl(h \mapsto g \circ h \circ f\bigr) $$
è un funtore $\operatorname{Hom} \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathsf{Set}$. Qui $f \colon X' \to X$ e $g \colon Y \to Y'$, quindi $g \circ h \circ f$ va da $X'$ a $Y'$. Fissato $X$ si ottiene il funtore Hom $\operatorname{Hom}(X, -)$ della @def:fnt-hom-functors, e fissato $Y$ si ottiene $\operatorname{Hom}(-, Y)$.
:::

La @fig:fnt-hom-bifunctor disegna $\operatorname{Hom}(f, g)$ come composizione prima e dopo.

::: figure fig:fnt-hom-bifunctor {fig=f6-fnt-hom-bifunctor width=0.75}
L'applicazione $\operatorname{Hom}(f, g)$ manda $h \colon X \to Y$ in $g \circ h \circ f \colon X' \to Y'$: $f$ è composto prima di $h$ e $g$ dopo. Il programma verifica le leggi del funtore per $\operatorname{Hom} \colon \mathsf{Set}^{\mathrm{op}} \times \mathsf{Set} \to \mathsf{Set}$ per tutte le applicazioni tra insiemi con al massimo due elementi.
:::

Un funtore di due variabili è determinato dalle sue due famiglie di funtori di una variabile. Il teorema seguente dice quali famiglie provengono da un funtore.

::: theorem thm:fnt-bifunctor (Funtori di due variabili)
Siano $\mathcal{C}$, $\mathcal{D}$ e $\mathcal{E}$ categorie. Supponiamo che per ogni oggetto $X$ di $\mathcal{C}$ esista un funtore $L_X \colon \mathcal{D} \to \mathcal{E}$, e per ogni oggetto $Y$ di $\mathcal{D}$ un funtore $M_Y \colon \mathcal{C} \to \mathcal{E}$, con $L_X(Y) = M_Y(X)$. Supponiamo che per tutti gli $f \colon X \to X'$ e $g \colon Y \to Y'$ valga
$$ L_{X'}(g) \circ M_Y(f) = M_{Y'}(f) \circ L_X(g) . $$
Allora esiste esattamente un funtore $F \colon \mathcal{C} \times \mathcal{D} \to \mathcal{E}$ tale che $F(X, -) = L_X$ e $F(-, Y) = M_Y$ per ogni $X$ e $Y$. È dato da $F(f, g) = L_{X'}(g) \circ M_Y(f)$.
:::

::: proof
In $\mathcal{C} \times \mathcal{D}$, $(f, g) = (f, 1_{Y'}) \circ (1_X, g) = (1_{X'}, g) \circ (f, 1_Y)$. Quindi un funtore $F$ con le restrizioni date deve avere $F(X, Y) = L_X(Y)$ e $F(f, g) = L_{X'}(g) \circ M_Y(f)$, e $F$ è unico. Definiamo $F$ in questo modo. Allora $F(1_X, g) = L_X(g) \circ M_Y(1_X) = L_X(g)$ e $F(f, 1_Y) = L_{X'}(1_Y) \circ M_Y(f) = M_Y(f)$, quindi $F$ ha le restrizioni date, e $F(1_X, 1_Y) = 1$. Per $(f_2, g_2) \circ (f_1, g_1)$, con $f_1 \colon X \to X'$, $f_2 \colon X' \to X''$, $g_1 \colon Y \to Y'$ e $g_2 \colon Y' \to Y''$,
$$ F(f_2, g_2) \circ F(f_1, g_1) = L_{X''}(g_2) \circ M_{Y'}(f_2) \circ L_{X'}(g_1) \circ M_Y(f_1) . $$
L'ipotesi per $f_2$ e $g_1$ sostituisce la coppia centrale con $L_{X''}(g_1) \circ M_Y(f_2)$. Quindi le leggi di $L_{X''}$ e $M_Y$ danno $L_{X''}(g_2 \circ g_1) \circ M_Y(f_2 \circ f_1) = F(f_2 \circ f_1, g_2 \circ g_1)$.
:::

::: lean thm:fnt-bifunctor
:::

Per $\operatorname{Hom}$, l'ipotesi è l'associatività: comporre con $g$ dopo e con $f$ prima si può fare in qualunque ordine. Il teorema ha un compagno per le trasformazioni naturali. Siano $F, G \colon \mathcal{C} \times \mathcal{D} \to \mathcal{E}$ funtori e $\alpha_{X, Y} \colon F(X, Y) \to G(X, Y)$ una famiglia di morfismi. Se $\alpha$ è naturale in $X$ per ogni $Y$ fissato, e naturale in $Y$ per ogni $X$ fissato, allora è naturale come trasformazione $F \Rightarrow G$. Il quadrato per $(f, g)$ si divide nel quadrato per $(f, 1)$ accanto al quadrato per $(1, g)$, per la fattorizzazione nella dimostrazione. Quindi «naturale in ogni variabile» e «naturale» significano la stessa cosa.

::: check chk:fnt-cat
1. Quanti funtori ci sono da $\mathsf{2}$ a $\mathsf{2}$? Quali di essi sono isomorfismi di $\mathsf{Cat}$?
2. Per $\mathcal{C} = \mathsf{Set}$, calcola $\operatorname{Hom}(f, g)(h)$ con $f \colon \{0\} \to \{0, 1\}$, $f(0) = 1$, $g = 1_{\mathbb{N}}$, e $h \colon \{0, 1\} \to \mathbb{N}$, $h(x) = x + 5$.
3. Il prodotto $(X, Y) \mapsto X \times Y$ è un funtore $\mathsf{Set} \times \mathsf{Set} \to \mathsf{Set}$? Che cosa fa a una coppia di applicazioni?
:::
