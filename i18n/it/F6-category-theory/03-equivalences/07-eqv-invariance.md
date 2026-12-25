---
title: Che cosa conserva un'equivalenza
source: content/F6-category-theory/03-equivalences/07-eqv-invariance.md
source_hash: "0e8f5c00"
translator: agent
reviewed_by: ""
---

Un'equivalenza è la nozione giusta di «stessa categoria». Una proprietà che una categoria possiede e una sua equivalente non possiede è una proprietà del modo in cui gli oggetti sono presentati, non della struttura. Questa sezione mostra quali proprietà passano attraverso un'equivalenza e quali no.

## Proprietà che passano attraverso

Il Capitolo 1 ha definito i monomorfismi e gli epimorfismi tramite i morfismi della categoria (@def:cat-mono-epi). Un oggetto $I$ è *iniziale* quando ha esattamente un morfismo verso ogni oggetto, ed è *terminale* quando ogni oggetto ha esattamente un morfismo verso di esso. In $\mathsf{Set}$ l'insieme vuoto è iniziale e ogni insieme con un elemento è terminale. Il Capitolo 5 studia questi oggetti come limiti.

::: proposition prop:eqv-preserves (Le equivalenze conservano le proprietà categoriche)
Sia $F \colon \mathcal{C} \to \mathcal{D}$ parte di un'equivalenza e sia $f \colon X \to Y$ un morfismo di $\mathcal{C}$.

1. $f$ è un isomorfismo esattamente quando lo è $F(f)$.
2. $f$ è un monomorfismo esattamente quando lo è $F(f)$, e lo stesso vale per gli epimorfismi.
3. $X$ è iniziale in $\mathcal{C}$ esattamente quando $F(X)$ è iniziale in $\mathcal{D}$, e lo stesso vale per gli oggetti terminali.
:::

::: proof
Per il @thm:eqv-criterion, $F$ è pienamente fedele e ogni oggetto di $\mathcal{D}$ è isomorfo a qualche $F(W)$.

1. Ogni funtore conserva gli isomorfismi (@prop:fnt-preserves-iso) e $F$ li riflette per il @lem:eqv-reflect.
2. Sia $F(f)$ un monomorfismo e sia $f \circ g = f \circ h$. Allora $F(f) \circ F(g) = F(f) \circ F(h)$, quindi $F(g) = F(h)$, e $g = h$ poiché $F$ è fedele. Viceversa, sia $f$ un monomorfismo e siano $u, v \colon Z \to F(X)$ tali che $F(f) \circ u = F(f) \circ v$. Prendiamo un isomorfismo $\varphi \colon F(W) \to Z$. Poiché $F$ è pieno, $u \circ \varphi = F(g)$ e $v \circ \varphi = F(h)$ per alcuni $g, h \colon W \to X$. Allora $F(f \circ g) = F(f \circ h)$, quindi $f \circ g = f \circ h$ e $g = h$. Quindi $u \circ \varphi = v \circ \varphi$, e $u = v$ poiché $\varphi$ è un isomorfismo. Per gli epimorfismi si conclude con il principio di dualità (@thm:cat-duality), poiché $F$ è anche un'equivalenza $\mathcal{C}^{\mathrm{op}} \to \mathcal{D}^{\mathrm{op}}$ (@exr:eqv-opposite-equivalence).
3. Per ogni $W$, l'applicazione $\mathcal{C}(X, W) \to \mathcal{D}(F(X), F(W))$ è una biiezione. Per ogni oggetto $Z$ di $\mathcal{D}$ e isomorfismo $\varphi \colon F(W) \to Z$, la composizione con $\varphi$ è una biiezione $\mathcal{D}(F(X), F(W)) \to \mathcal{D}(F(X), Z)$. Quindi tutti questi insiemi Hom hanno un elemento quando tutti gli insiemi $\mathcal{C}(X, W)$ ne hanno uno, e vale anche il viceversa. Per gli oggetti terminali si conclude per dualità.
:::

::: lean prop:eqv-preserves
:::

La dimostrazione del punto 2 ha usato ciascuna metà del criterio: la fedeltà per un verso, la pienezza insieme agli isomorfismi $\varphi$ e alla fedeltà per l'altro.

La stessa dimostrazione funziona per ogni proprietà definita tramite morfismi e composizione che non menzioni l'uguaglianza degli oggetti. Il principio di invarianza che segue rende preciso questo fatto. Prodotti, limiti e aggiunti nei capitoli successivi sono di questo tipo, e un'equivalenza li conserva tutti.

## Proprietà che non passano attraverso

Il numero degli oggetti non è conservato. $\mathrm{Mat}_K$ ha un insieme numerabile di oggetti, mentre $\mathsf{FinVect}_K$ ne ha una classe propria. L'insieme preordine degli interi $-2, \dots, 2$ con $x \le y$ quando $|x| \le |y|$ ha $5$ oggetti, ed è equivalente alla catena $0 < 1 < 2$ con $3$. Quindi essere scheletrica non è conservato, e nemmeno essere piccola.

L'uguaglianza degli oggetti non è conservata. In $\mathrm{Mat}_K$ due oggetti isomorfi sono uguali. In $\mathsf{FinVect}_K$ il piano $K^2$ e lo spazio dei polinomi di grado minore di $2$ sono isomorfi e diversi. Quindi l'enunciato «gli oggetti isomorfi sono uguali» vale nella prima categoria e non vale nella seconda. Ciò che passa attraverso è un enunciato sugli oggetti a meno di isomorfismo.

Questo dà una regola operativa, spesso chiamata principio di invarianza. Un enunciato su una categoria che non cambia quando si sostituisce un oggetto con uno isomorfo vale in una categoria esattamente quando vale in ogni categoria equivalente. Le buone definizioni in teoria delle categorie sono enunciati di questo tipo.

::: check chk:eqv-invariance
1. L'insieme vuoto è iniziale in $\mathsf{FinSet}$? Che cosa gli corrisponde nello scheletro di $\mathsf{FinSet}$, e in $\mathsf{FinBool}$ tramite il @thm:eqv-boolean?
2. La categoria $\mathsf{FinSet}$ ha una classe propria di oggetti. È equivalente a una categoria piccola?
3. Indica una proprietà di una categoria che è conservata da un isomorfismo di categorie ma non da un'equivalenza.
:::

## La corrispondenza di Galois {#sec:eqv-link-a5 link=A5}

Questa sezione collega il capitolo ad A5, e il resto del libro non dipende da essa. Un insieme parzialmente ordinato è una categoria, e un isomorfismo di insiemi parzialmente ordinati $P^{\mathrm{op}} \cong Q$ è una biiezione $f$ tale che $x \le y$ esattamente quando $f(y) \le f(x)$. Quindi una tale biiezione è un'equivalenza duale tra insiemi parzialmente ordinati.

La teoria di Galois dà una tale biiezione. Sia $L/K$ un'estensione finita e $G = \operatorname{Aut}(L/K)$ il suo gruppo degli [[extension-automorphism|automorfismi]] (@def:splf-automorphism). Un [[intermediate-field|campo intermedio]] $E$ dà il sottogruppo $\operatorname{Aut}(L/E)$ degli elementi che fissano $E$, e un sottogruppo $H$ dà il suo campo fisso $L^H$. Entrambe le applicazioni invertono le inclusioni. Il teorema fondamentale della teoria di Galois dice che per un'estensione di Galois sono biiezioni inverse. Quindi per un'estensione di Galois il [[intermediate-field-lattice|reticolo dei campi intermedi]] è dualmente equivalente all'insieme parzialmente ordinato dei sottogruppi di $G$. La @fig:eqv-galois mostra il caso $L = \mathbb{Q}(\sqrt{2}, \sqrt{3})$ su $\mathbb{Q}$.

::: figure fig:eqv-galois {fig=f6-eqv-galois width=0.85}
La corrispondenza di Galois per $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ e $G = V_4 = \{1, \sigma, \tau, \sigma\tau\}$, dove $\sigma$ cambia il segno di $\sqrt 2$ e $\tau$ cambia il segno di $\sqrt 3$. A sinistra: i cinque campi intermedi, con le inclusioni verso l'alto. A destra: i cinque sottogruppi, disegnati capovolti, con le inclusioni verso il basso, così che ogni sottogruppo occupi il posto del campo che fissa. Qui $\langle \sigma \rangle = \{1, \sigma\}$. Il programma calcola il campo fisso di ogni sottogruppo sulla base $1, \sqrt 2, \sqrt 3, \sqrt 6$, e verifica che l'applicazione inverte l'ordine e che il grado $[L : L^H]$ è l'ordine di $H$.
:::

Per $\mathbb{Q}(\sqrt 2, \sqrt 3)$ gli automorfismi sono i quattro cambi di segno di A5 (@ex:splf-v4). Sulla base $1, \sqrt 2, \sqrt 3, \sqrt 6$ il sottogruppo $\{1, \sigma\}$ fissa le coordinate di $1$ e $\sqrt 3$, quindi il suo campo fisso è $\mathbb{Q}(\sqrt 3)$. Allo stesso modo $\{1, \tau\}$ fissa $\mathbb{Q}(\sqrt 2)$ e $\{1, \sigma\tau\}$ fissa $\mathbb{Q}(\sqrt 6)$. Il gruppo intero fissa $\mathbb{Q}$ e il gruppo banale fissa $L$. Più grande è il gruppo, più piccolo è il campo.

## Algebre di Booleano finite {#sec:eqv-link-f2 link=F2}

Questa sezione collega il capitolo a F2, e il resto del libro non ne dipende. F2 ha studiato le [[boolean-algebra|algebre di Boole]] tramite i loro assiomi. Lì, ogni algebra di Boole finita $B$ è isomorfa all'insieme delle parti dei suoi atomi (@thm:bool-finite-representation). Il @thm:eqv-boolean aggiunge i morfismi a questo enunciato: gli omomorfismi tra insiemi delle parti sono esattamente le controimmagini, quindi le algebre di Boole finite formano una categoria dualmente equivalente a $\mathsf{FinSet}$.

Per un'algebra di Boole infinita gli atomi non bastano, e la [[stone-representation|rappresentazione di Stone]] usa invece gli ultrafiltri (@thm:bool-stone). Gli insiemi finiti diventano gli spazi compatti di Hausdorff con una base di insiemi aperti e chiusi, e la controimmagine di un'applicazione continua è di nuovo un omomorfismo. Questa è la dualità di Stone della @sec:eqv-duality, e per un'algebra finita gli ultrafiltri corrispondono agli atomi.
