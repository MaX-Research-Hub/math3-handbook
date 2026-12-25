---
title: Segmenti iniziali e isomorfismi
source: content/F3-set-theory/03-well-orders-ordinals/02-wo-segments.md
source_hash: "93303614"
translator: agent
reviewed_by: ""
---

Due buoni ordinamenti possono avere la stessa forma ed elementi diversi. L'ordine di $\mathbb{N}$ e l'ordine dei numeri pari $0, 2, 4, \dots$ sono di questo tipo: l'applicazione $n \mapsto 2n$ manda uno sull'altro conservando l'ordine. Questa sezione rende preciso il significato di «stessa forma» e dimostra tre fatti su cui si fonda il resto del capitolo. Un buon ordinamento non ammette un'applicazione che conserva l'ordine da sé in sé che «scenda». Non ha la stessa forma di una sua parte che si ferma prima. Due buoni ordinamenti della stessa forma si corrispondono in un solo modo.

## Isomorfismi d'ordine

::: definition def:wo-isomorphism (Isomorfismo d'ordine)
Siano $(A, <_A)$ e $(B, <_B)$ ordini lineari stretti. Un'applicazione $f : A \to B$ è *crescente* se $x <_A y$ implica $f(x) <_B f(y)$. Un **isomorfismo d'ordine** è una biiezione crescente $f : A \to B$. Se ne esiste uno, $A$ e $B$ sono *isomorfi*, e scriviamo $A \cong B$.
:::

::: lean def:wo-isomorphism
:::

Un'applicazione crescente tra ordini lineari è iniettiva: se $x \ne y$, allora $x < y$ oppure $y < x$, quindi $f(x) \ne f(y)$. Riflette inoltre l'ordine: se $f(x) < f(y)$, allora $x < y$, perché $x = y$ e $y < x$ darebbero $f(x) = f(y)$ e $f(y) < f(x)$. Quindi l'inversa di un isomorfismo d'ordine è un isomorfismo d'ordine. L'identità ne è uno, e la composizione di due lo è, quindi $\cong$ si comporta come una relazione di equivalenza sugli ordini lineari.

::: example ex:wo-isomorphisms (Isomorfi e non isomorfi)
1. Gli ordini $\mathbb{N}$ e $\{1 - 2^{-n} : n \in \mathbb{N}\}$, un sottoinsieme di $\mathbb{Q}$, sono isomorfi tramite $n \mapsto 1 - 2^{-n}$. È il modo in cui disegniamo $\mathbb{N}$ nelle figure.
2. Due ordini lineari finiti sono isomorfi esattamente quando hanno lo stesso numero di elementi. Si elencano in ordine crescente; l'applicazione manda l'elemento $k$-esimo dell'uno nell'elemento $k$-esimo dell'altro.
3. Gli ordini $\mathbb{N}$ e $\mathbb{N} \cup \{\infty\}$ dell'@ex:wo-first-examples sono equinumerosi, ma non sono isomorfi. Il secondo ha un elemento massimo e il primo no, e un isomorfismo manda un elemento massimo in un elemento massimo.
:::

L'Esempio 3 mostra che un isomorfismo d'ordine richiede più di una biiezione. Gli insiemi equinumerosi (@def:equinumerous) possono avere buoni ordinamenti di forme diverse. La @sec:wo-countable mostra che un insieme numerabile ne ha moltissimi.

## Segmenti iniziali

::: definition def:wo-initial-segment (Segmento iniziale)
Sia $(W, <)$ un ordine lineare. Un sottoinsieme $I \subseteq W$ è un **segmento iniziale** di $W$ se è chiuso verso il basso: se $y \in I$ e $x < y$, allora $x \in I$. Per $a \in W$, il *segmento sotto* $a$ è
$$ W_a = \{x \in W : x < a\} . $$
Un segmento iniziale $I$ è *proprio* se $I \ne W$.
:::

::: lean def:wo-initial-segment
:::

L'insieme $W_a$ è un segmento iniziale, ed è proprio, poiché $a \notin W_a$. In un buon ordinamento questi sono gli unici segmenti propri.

::: proposition prop:wo-segments-are-wa (Segmenti di un buon ordinamento)
Sia $W$ ben ordinato. Ogni segmento iniziale proprio $I$ di $W$ è $W_a$, dove $a$ è l'elemento minimo di $W \setminus I$.
:::

::: proof
L'insieme $W \setminus I$ è non vuoto, quindi ha un elemento minimo $a$. Se $x < a$, allora $x \notin W \setminus I$ per la scelta di $a$, quindi $x \in I$. Se $x \in I$ e $x \not< a$, allora $a \le x$, e $a \in I$ perché $I$ è chiuso verso il basso. Questo è falso. Quindi $I = W_a$.
:::

::: lean prop:wo-segments-are-wa
:::

Nella @fig:wo-segments il segmento $W_a$ è infinito, benché $a$ sia soltanto il secondo punto dopo la copia di $\mathbb{N}$. Per $\mathbb{N}$ stesso, $\mathbb{N}_n = \{0, 1, \dots, n - 1\}$. In $\mathbb{Q}$ l'insieme $I = \{x \in \mathbb{Q} : x < \sqrt{2}\}$ è un segmento iniziale proprio che non è della forma $\mathbb{Q}_a$, poiché $\mathbb{Q} \setminus I$ non ha elemento minimo.

::: figure fig:wo-segments {fig=f3-wo-segments width=0.8}
Un buon ordinamento con una copia di $\mathbb{N}$ e altri tre punti. Il segmento $W_a$ sotto il punto $a$ è tutto ciò che sta alla sinistra di $a$: la copia intera di $\mathbb{N}$ e il primo dei tre punti.
:::

I segmenti sotto i punti sono annidati nell'ordine dei punti: se $a < b$, allora $W_a \subseteq W_b$, e $(W_b)_a = W_a$. Un segmento di un segmento è un segmento.

## Le applicazioni crescenti salgono

::: lemma lem:wo-increasing (Le applicazioni crescenti salgono)
Sia $W$ ben ordinato e sia $f : W \to W$ crescente. Allora $f(x) \ge x$ per ogni $x \in W$.
:::

::: proof
Supponiamo che l'insieme $S = \{x \in W : f(x) < x\}$ sia non vuoto, e sia $x$ il suo elemento minimo. Poniamo $y = f(x)$. Allora $y < x$, e poiché $f$ è crescente, $f(y) < f(x) = y$. Quindi $y \in S$ e $y < x$, contro la scelta di $x$.
:::

::: lean lem:wo-increasing
:::

La dimostrazione è breve, e usa il buon ordinamento in un solo punto: l'elemento minimo di $S$. Per $\mathbb{Z}$ il lemma non vale, poiché $x \mapsto x - 1$ è crescente. Per $\mathbb{Q}$ non vale con $x \mapsto x / 2$ sui razionali positivi. L'@exr:wo-increasing ti chiede di scrivere la dimostrazione come discesa: se $f(x) < x$, allora $x > f(x) > f(f(x)) > \dots$ scende all'infinito.

::: proposition prop:wo-no-segment-iso (Nessun buon ordinamento è isomorfo a un suo segmento)
Un insieme ben ordinato $W$ non è isomorfo a $W_a$ per alcun $a \in W$. Più in generale, non è isomorfo ad alcun sottoinsieme di $W_a$.
:::

::: proof
Sia $f : W \to W$ un isomorfismo su un sottoinsieme di $W_a$. Allora $f$ è crescente da $W$ a $W$, quindi $f(a) \ge a$ per il @lem:wo-increasing. Ma $f(a) \in W_a$, quindi $f(a) < a$.
:::

::: lean prop:wo-no-segment-iso
:::

Questo è il punto in cui i buoni ordinamenti si comportano diversamente dalla cardinalità. L'insieme $\mathbb{N}$ è equinumeroso al suo sottoinsieme proprio dei numeri pari, ma non a $\mathbb{N}_n$ per nessun $n$. Un insieme infinito può essere equinumeroso a una sua parte. Un buon ordinamento non può mai essere isomorfo a un segmento di sé stesso, finito o no. Lo stesso lemma dà l'unicità degli isomorfismi.

::: proposition prop:wo-iso-unique (Gli isomorfismi sono unici)
Se $A$ e $B$ sono ben ordinati e $A \cong B$, allora esiste un solo isomorfismo $f : A \to B$. In particolare, l'unico isomorfismo di $A$ su sé stesso è l'identità.
:::

::: proof
Siano $f, g : A \to B$ isomorfismi. L'applicazione $g^{-1} \circ f : A \to A$ è crescente, quindi $g^{-1}(f(x)) \ge x$ per ogni $x$ per il @lem:wo-increasing. Applichiamo $g$, che è crescente: $f(x) \ge g(x)$. Allo stesso modo $f^{-1} \circ g$ dà $g(x) \ge f(x)$. Quindi $f = g$.
:::

::: lean prop:wo-iso-unique
:::

La proposizione non vale per altri ordini lineari. L'applicazione $x \mapsto x + 1$ è un isomorfismo di $\mathbb{Z}$ su sé stesso e non è l'identità, e allo stesso modo $x \mapsto 2x$ su $\mathbb{Q}$. Un buon ordinamento non ha simmetrie: ogni elemento è determinato dalla sua posizione nell'ordine. È questo che permette alla sezione successiva di costruire un isomorfismo accoppiando un punto alla volta, senza dover fare alcuna scelta.

::: proposition prop:wo-segments-distinct (Segmenti di punti diversi sono distinti)
Sia $W$ ben ordinato e siano $a, b \in W$. Se $W_a \cong W_b$, allora $a = b$.
:::

::: proof
Se $a < b$, allora $W_a$ è un segmento di $W_b$, precisamente $(W_b)_a$. Per la @prop:wo-no-segment-iso, $W_b$ non gli è isomorfo. Il caso $b < a$ è analogo. Quindi $a = b$.
:::

::: lean prop:wo-segments-distinct
:::

::: check chk:wo-segments
1. Elenca i segmenti iniziali del buon ordinamento $0 < 1 < 2$. Quanti sono e quali di essi sono della forma $W_a$?
2. L'applicazione $n \mapsto n + 1$ è un isomorfismo di $\mathbb{N}$ su un segmento iniziale proprio di $\mathbb{N}$? Questo si accorda con la @prop:wo-no-segment-iso?
3. In $\mathbb{N} \cup \{\infty\}$, qual è il segmento sotto $\infty$? È isomorfo all'ordine intero?
:::
