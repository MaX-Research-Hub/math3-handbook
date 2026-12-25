---
title: Riepilogo
source: content/F6-category-theory/01-categories/summary.md
source_hash: "fa446ab7"
translator: agent
reviewed_by: ""
---

- Le proprietà universali del gruppo libero, dell'anello dei polinomi, del prodotto di spazi e dell'estremo superiore hanno tutte la stessa forma: date delle frecce, esiste una sola altra freccia che fa commutare il diagramma (@sec:cat-opening).
- Una categoria ha oggetti, insiemi Hom $\mathcal{C}(X, Y)$ di morfismi, una composizione associativa e identità $1_X$ (@def:cat-category). Un'equazione tra composti si rappresenta con un diagramma commutativo (@def:cat-commutative-diagram). L'identità di un oggetto è unica (@prop:cat-identity-unique).
- Insiemi, gruppi, gruppi abeliani, anelli, spazi vettoriali, moduli, spazi, insiemi parzialmente ordinati e monoidi, con le loro applicazioni, formano le categorie $\mathsf{Set}$, $\mathsf{Grp}$, $\mathsf{Ab}$, $\mathsf{Ring}$, $\mathsf{Vect}_K$, $\mathsf{Mod}_R$, $\mathsf{Top}$, $\mathsf{Pos}$ e $\mathsf{Mon}$. Un morfismo porta la propria sorgente e la propria destinazione.
- Un monoide è una categoria $\mathsf{B}M$ con un solo oggetto, e un preordine è una categoria con al massimo un morfismo tra due oggetti (@prop:cat-thin). I divisori di $12$ danno $6$ oggetti e $18$ morfismi. Le matrici su $K$ formano $\mathrm{Mat}_K$, con i numeri $n$ come oggetti. Le categorie $\mathsf{1}$, $\mathsf{2}$, $\mathsf{3}$ e la coppia parallela hanno rispettivamente $1$, $3$, $6$ e $4$ morfismi.
- Un isomorfismo è un morfismo con un inverso, e l'inverso è unico (@def:cat-isomorphism, @prop:cat-inverse-unique). In $\mathsf{Top}$ e $\mathsf{Pos}$ un morfismo biiettivo non è necessariamente un isomorfismo. In un ordine parziale gli unici isomorfismi sono le identità (@prop:cat-poset-iso). Un gruppoide è una categoria in cui ogni morfismo è un isomorfismo.
- Un monomorfismo si cancella a sinistra e un epimorfismo a destra (@def:cat-mono-epi). Nelle categorie di insiemi con struttura i monomorfismi sono i morfismi iniettivi (@thm:cat-mono-concrete). Gli epimorfismi di $\mathsf{Set}$ e $\mathsf{Grp}$ sono quelli suriettivi (@thm:cat-epi-grp), ma $\mathbb{Z} \to \mathbb{Q}$ è mono ed epi in $\mathsf{Ring}$ e non è un isomorfismo (@thm:cat-epi-ring), e un'applicazione con immagine densa è epi in $\mathsf{Haus}$.
- Un monomorfismo scisso ha una retrazione e un epimorfismo scisso ha una sezione (@def:cat-split). In $\mathsf{Set}$ ogni suriezione si scinde esattamente quando vale l'assioma della scelta (@prop:cat-split-choice). Un monomorfismo che è anche epimorfismo scisso è un isomorfismo (@thm:cat-split-iso).
- La categoria opposta $\mathcal{C}^{\mathrm{op}}$ inverte ogni freccia. Un enunciato valido in tutte le categorie ha un duale valido in tutte le categorie (@thm:cat-duality), e così i risultati su mono ed epi, retrazione e sezione si dimostrano insieme.
- La categoria prodotto $\mathcal{C} \times \mathcal{D}$, la categoria slice $\mathcal{C}/X$ degli oggetti su $X$, e le sottocategorie come $\mathsf{Ab}$ in $\mathsf{Grp}$ e $\mathsf{Haus}$ in $\mathsf{Top}$ producono nuove categorie a partire da quelle vecchie. Che un morfismo sia mono, epi o iso dipende dalla categoria.
- Gli oggetti di $\mathsf{Set}$ formano una classe propria (@prop:cat-no-set-of-sets). Una categoria piccola ha un insieme di oggetti, e ogni categoria del libro è localmente piccola (@def:cat-small). Gli universi, a partire dai cardinali inaccessibili, e i livelli di universo di Lean rendono precise le grandezze.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{ob} \mathcal{C}$ | la classe degli oggetti di una categoria $\mathcal{C}$ | @sec:cat-definition |
| $\mathcal{C}(X, Y)$ | l'insieme Hom di una categoria $\mathcal{C}$, l'insieme dei suoi morfismi da $X$ a $Y$ | @sec:cat-definition |
| $\operatorname{Hom}(X, Y)$ | l'insieme Hom di due oggetti di una categoria, l'insieme dei morfismi da $X$ a $Y$ | @sec:cat-definition |
| $g \circ f$ | il composto di due morfismi di una categoria, prima quello a destra e poi quello a sinistra | @sec:cat-definition |
| $1_X$ | il morfismo identità di un oggetto $X$ | @sec:cat-definition |
| $\mathsf{Set}$ | la categoria degli insiemi e delle funzioni | @sec:cat-definition |
| $\mathsf{Grp}$ | la categoria dei gruppi e degli omomorfismi di gruppi | @sec:cat-definition |
| $\mathsf{Ab}$ | la categoria dei gruppi abeliani e degli omomorfismi di gruppi | @sec:cat-definition |
| $\mathsf{Ring}$ | la categoria degli anelli e degli omomorfismi di anelli | @sec:cat-definition |
| $\mathsf{CRing}$ | la categoria degli anelli commutativi e degli omomorfismi di anelli | @sec:cat-definition |
| $\mathsf{Vect}_K$ | la categoria degli spazi vettoriali su un campo $K$ e delle applicazioni lineari | @sec:cat-definition |
| $\mathsf{Mod}_R$ | la categoria dei moduli su un anello $R$ e degli omomorfismi di moduli | @sec:cat-definition |
| $\mathsf{Top}$ | la categoria degli spazi topologici e delle applicazioni continue | @sec:cat-definition |
| $\mathsf{Pos}$ | la categoria degli insiemi parzialmente ordinati e delle applicazioni monotone | @sec:cat-definition |
| $\mathsf{Mon}$ | la categoria dei monoidi e degli omomorfismi di monoidi | @sec:cat-definition |
| $\mathsf{B}M$ | la categoria con un solo oggetto di un monoide $M$ | @sec:cat-small |
| $\mathrm{Mat}_K$ | la categoria delle matrici su un campo $K$ | @sec:cat-small |
| $\mathsf{1}$ | la categoria con un solo oggetto e un solo morfismo | @sec:cat-small |
| $\mathsf{2}$ | la categoria con due oggetti 0 e 1 e un morfismo da 0 a 1 oltre alle identità | @sec:cat-small |
| $\mathsf{3}$ | la categoria dell'ordine $0 < 1 < 2$, con sei morfismi | @sec:cat-small |
| $X \cong Y$ | due oggetti di una categoria sono isomorfi | @sec:cat-isomorphisms |
| $\mathsf{Haus}$ | la categoria degli spazi di Hausdorff e delle applicazioni continue | @sec:cat-mono-epi |
| $\mathcal{C}^{\mathrm{op}}$ | la categoria opposta di una categoria $\mathcal{C}$ | @sec:cat-constructions |
| $\mathcal{C}/X$ | la categoria slice di una categoria $\mathcal{C}$ su un oggetto $X$ | @sec:cat-constructions |
| $\mathsf{FinSet}$ | la categoria degli insiemi finiti e delle funzioni | @sec:cat-constructions |
