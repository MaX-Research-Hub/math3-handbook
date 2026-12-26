---
title: Ideali
source: content/A4-rings/01-rings-ideals/06-rng-ideals.md
source_hash: "1d007279"
translator: agent
reviewed_by: ""
---

Il nucleo della riduzione $\mathbb{Z} \to \mathbb{Z}/n$ è $n\mathbb{Z}$. È chiuso rispetto alle somme e anche rispetto alla moltiplicazione per ogni intero, non solo per i suoi elementi: se $n$ divide $a$, allora $n$ divide $ra$ per ogni $r$. Questa proprietà dei nuclei è l'oggetto di questa sezione.

## La definizione

::: definition def:rng-ideal (Ideale)
Sia $R$ un anello. Un **ideale** di $R$ è un sottogruppo $I$ di $(R, +)$ tale che $ra \in I$ e $ar \in I$ per ogni $r \in R$ e $a \in I$.
:::

::: lean def:rng-ideal
:::

Un sottogruppo con $ra \in I$ per ogni $r$ e $a$ è un **ideale sinistro**, e un sottogruppo con $ar \in I$ per ogni $r$ e $a$ è un **ideale destro**. Un ideale è entrambe le cose, e a volte viene chiamato **ideale bilatero** per chiarezza. In un anello commutativo le tre nozioni coincidono. Ogni anello $R$ ha gli ideali $\{0\}$ e $R$. Scriviamo $0$ per l'ideale $\{0\}$.

::: proposition prop:rng-ideal-test (Criterio per gli ideali)
Sia $R$ un anello. Un sottoinsieme non vuoto $I$ di $R$ è un ideale esattamente quando $a - b \in I$ per ogni $a, b \in I$, e $ra, ar \in I$ per ogni $r \in R$ e $a \in I$. Un ideale $I$ è tutto $R$ esattamente quando contiene $1$, ed esattamente quando contiene un elemento invertibile.
:::

::: proof
La prima condizione rende $I$ un sottogruppo di $(R, +)$ per la @prop:cos-subgroup-test, e la seconda è il resto della @def:rng-ideal. Se $I$ contiene un elemento invertibile $u$, allora $1 = u^{-1}u \in I$, e quindi $r = r1 \in I$ per ogni $r$, dunque $I = R$. Viceversa, $R$ contiene l'elemento invertibile $1$.
:::

::: lean prop:rng-ideal-test
:::

Quindi l'unico ideale che è un sottoanello è $R$ stesso. Gli ideali non sono anelli piccoli dentro $R$. Sono gli insiemi che un omomorfismo può mandare a $0$.

::: theorem thm:rng-kernel-ideal (I nuclei sono ideali)
Il nucleo di un omomorfismo di anelli $\varphi : R \to S$ è un ideale di $R$.
:::

::: proof
Il nucleo è un sottogruppo di $(R, +)$, poiché $\varphi$ è un omomorfismo di gruppi additivi. Se $a \in \ker \varphi$ e $r \in R$, allora $\varphi(ra) = \varphi(r)\varphi(a) = \varphi(r)0 = 0$ per la @prop:rng-basic-rules, e nello stesso modo $\varphi(ar) = 0$. Quindi $ra$ e $ar$ appartengono al nucleo.
:::

::: lean thm:rng-kernel-ideal
:::

Il Capitolo 2 dimostra il viceversa: ogni ideale $I$ è il nucleo di un omomorfismo su un anello quoziente $R/I$. Quindi gli ideali di un anello svolgono il ruolo dei sottogruppi normali di un gruppo.

## Ideali generati da elementi

In un anello commutativo gli ideali più semplici sono i multipli di un elemento.

::: definition def:rng-generated-ideal (Ideale generato)
Sia $R$ un anello commutativo e siano $a_1, \dots, a_n \in R$. L'**ideale generato da** $a_1, \dots, a_n$ è l'insieme
$$ (a_1, \dots, a_n) = \{ r_1 a_1 + r_2 a_2 + \dots + r_n a_n : r_1, \dots, r_n \in R \} . $$
Un ideale della forma $(a) = \{ra : r \in R\}$, generato da un solo elemento, è un **ideale principale**.
:::

::: lean def:rng-generated-ideal
:::

L'insieme $(a_1, \dots, a_n)$ è un ideale per il criterio: una differenza di due somme di questo tipo è ancora una somma di questo tipo, e così anche $r$ volte una somma di questo tipo. Contiene ogni $a_i$. Ogni ideale che contiene $a_1, \dots, a_n$ contiene tutte le somme $r_1 a_1 + \dots + r_n a_n$. Quindi $(a_1, \dots, a_n)$ è il più piccolo ideale che contiene $a_1, \dots, a_n$.

::: example ex:rng-generated-ideals (Ideali generati)
1. In $\mathbb{Z}$, $(n) = n\mathbb{Z}$, e $(4, 6) = 2\mathbb{Z}$: esso contiene $2 = -1 \cdot 4 + 1 \cdot 6$, e ogni $4r + 6s$ è pari. In generale $(a, b) = (\gcd(a, b))$, per il teorema di Bézout.
2. In $R[x]$, l'ideale $(x)$ è l'insieme dei polinomi con termine noto $0$. In $\mathbb{R}[x]$, l'ideale $(x - 2)$ è il nucleo della valutazione in $2$, come nell'@ex:rng-kernels.
3. In $\mathbb{Z}[x]$, l'ideale $(2, x)$ è l'insieme dei polinomi il cui termine noto è pari. Il Capitolo 2 mostra che non è principale.
4. In un campo $F$, $(a) = F$ per ogni $a \neq 0$, poiché $a$ è un elemento invertibile.
:::

## Somme, prodotti e intersezioni

Nuovi ideali nascono da ideali esistenti in tre modi. Il prodotto $IJ$ è un insieme di somme di prodotti.

::: proposition prop:rng-ideal-operations (Operazioni tra ideali)
Siano $I$ e $J$ ideali di un anello $R$. Allora i seguenti insiemi sono ideali di $R$:

1. la somma $I + J = \{a + b : a \in I, b \in J\}$;
2. l'intersezione $I \cap J$;
3. il prodotto $IJ$, l'insieme delle somme finite $a_1 b_1 + \dots + a_k b_k$ con ogni $a_i \in I$ e ogni $b_i \in J$.

Inoltre, $IJ \subseteq I \cap J \subseteq I \subseteq I + J$. La somma $I + J$ è il più piccolo ideale che contiene $I$ e $J$.
:::

::: proof
1. $I + J$ contiene $0 = 0 + 0$. La differenza $(a + b) - (a' + b') = (a - a') + (b - b')$ appartiene a $I + J$, e $r(a + b) = ra + rb$ e $(a + b)r = ar + br$ appartengono a $I + J$. Ogni ideale che contiene $I$ e $J$ contiene tutte le somme $a + b$.
2. Ogni condizione del criterio per gli ideali vale in $I$ e in $J$, quindi vale in $I \cap J$.
3. $IJ$ contiene $0$, ed è chiuso rispetto alle differenze, poiché l'opposto di una somma di prodotti è una somma di prodotti $(-a_i)b_i$. Per $r \in R$, $r(a_1 b_1 + \dots) = (ra_1)b_1 + \dots$ con $ra_i \in I$, e $(a_1 b_1 + \dots)r = a_1(b_1 r) + \dots$ con $b_i r \in J$.

Ogni prodotto $ab$ con $a \in I$ e $b \in J$ appartiene a $I$, poiché $I$ è un ideale, e appartiene a $J$, poiché $J$ è un ideale. Quindi $IJ \subseteq I \cap J$. Le altre inclusioni sono ovvie, poiché $a = a + 0$.
:::

::: lean prop:rng-ideal-operations
:::

In $\mathbb{Z}$, tutti e tre sono ideali principali. La @fig:rng-ideal-z mostra il caso $I = 4\mathbb{Z}$ e $J = 6\mathbb{Z}$. La somma è $4\mathbb{Z} + 6\mathbb{Z} = (4, 6) = 2\mathbb{Z}$. L'intersezione è l'insieme dei multipli comuni di $4$ e $6$, quindi $4\mathbb{Z} \cap 6\mathbb{Z} = 12\mathbb{Z}$. Il prodotto è $4\mathbb{Z} \cdot 6\mathbb{Z} = 24\mathbb{Z}$, che è più piccolo dell'intersezione. In generale, $m\mathbb{Z} + n\mathbb{Z} = \gcd(m, n)\mathbb{Z}$, $m\mathbb{Z} \cap n\mathbb{Z} = \operatorname{lcm}(m, n)\mathbb{Z}$ e $(m\mathbb{Z})(n\mathbb{Z}) = mn\mathbb{Z}$.

::: figure fig:rng-ideal-z {fig=a4-rng-ideal-z width=1.0}
Ideali di $\mathbb{Z}$ sulla retta dei numeri da $-12$ a $24$. Le due linee superiori contrassegnano gli ideali $4\mathbb{Z}$ e $6\mathbb{Z}$. La terza linea contrassegna la loro somma $4\mathbb{Z} + 6\mathbb{Z} = 2\mathbb{Z}$, i numeri pari. La linea inferiore contrassegna la loro intersezione $4\mathbb{Z} \cap 6\mathbb{Z} = 12\mathbb{Z}$, i punti contrassegnati su entrambe le linee superiori.
:::

## Gli ideali degli interi

A3 ha dimostrato che i sottogruppi di $\mathbb{Z}$ sono gli insiemi $n\mathbb{Z}$ (@thm:cos-subgroups-of-z). Ciascuno di essi è un ideale, poiché un multiplo di un multiplo di $n$ è un multiplo di $n$. Quindi gli ideali di $\mathbb{Z}$ sono i sottogruppi.

::: theorem thm:rng-ideals-of-z (Gli ideali di Z)
Ogni ideale di $\mathbb{Z}$ è $n\mathbb{Z} = (n)$ per un unico intero $n \geq 0$. Quindi ogni ideale di $\mathbb{Z}$ è principale.
:::

::: proof
Un ideale $I$ è un sottogruppo di $\mathbb{Z}$, quindi $I = n\mathbb{Z}$ per un certo $n \geq 0$ per il @thm:cos-subgroups-of-z. Per $I \neq 0$ l'intero $n$ è l'elemento positivo minimo di $I$, e per $I = 0$ è $0$. Quindi $n$ è unico.
:::

::: lean thm:rng-ideals-of-z
:::

La dimostrazione del @thm:cos-subgroups-of-z usa la divisione con resto: l'elemento positivo minimo $n$ di $I$ divide ogni $a$ in $I$, poiché il resto $a - qn$ appartiene a $I$ ed è minore di $n$. Il Capitolo 4 ripete questo argomento in altri anelli con una divisione, come $F[x]$ e $\mathbb{Z}[i]$.

## Gli ideali di Z/n

Gli ideali di $\mathbb{Z}/n$ sono altrettanto semplici. Per ogni divisore positivo $d$ di $n$, i multipli di $d$ formano l'ideale $(d)$, con $n/d$ elementi $0, d, 2d, \dots, n - d$. Per un elemento $a$ con $\gcd(a, n) = d$, l'ideale $(a)$ coincide con $(d)$. Infatti, $d = sa + tn$ dà $d = sa$ in $\mathbb{Z}/n$, quindi $d \in (a)$, e $d$ divide $a$, quindi $a \in (d)$. L'@exr:rng-ideals-zn mostra che non esistono altri ideali.

::: algorithm alg:rng-ideals (Gli ideali di Z/n)
1. per ogni $d = 1, 2, \dots, n$
2. | se $d$ divide $n$, registra l'ideale $(d) = \{0, d, 2d, \dots, n - d\}$
3. restituisci gli ideali registrati
:::

```go file=examples/A4/zn/zn.go region=ideals
for d := 1; d <= r.N; d++ {
    if r.N%d != 0 {
        continue
    }
    id := Ideal{D: d}
    for x := 0; x < r.N; x += d {
        id.Elems = append(id.Elems, x)
    }
    out = append(out, id)
}
```

I test del pacchetto verificano, per ogni $n \leq 100$, che $\mathbb{Z}/n$ ha un ideale nell'elenco per ogni divisore di $n$. Essi calcolano anche ogni ideale principale $(a)$ come l'insieme dei prodotti $ab$, e verificano che esso abbia $n/\gcd(a, n)$ elementi. Per $n = 24$ ci sono otto ideali, uno per ogni divisore $1, 2, 3, 4, 6, 8, 12, 24$. La @fig:rng-ideal-lattice li disegna. L'ideale $(d)$ è contenuto in $(e)$ esattamente quando $e$ divide $d$, quindi l'ordine degli ideali è l'ordine dei divisori capovolto.

::: figure fig:rng-ideal-lattice {fig=a4-rng-ideal-lattice width=0.9}
A sinistra: gli otto ideali di $\mathbb{Z}/24$, con un segmento ascendente da ogni ideale a ogni ideale più grande senza un terzo ideale in mezzo. Il numero piccolo accanto a $(d)$ è il suo numero di elementi, $24/d$. A destra: gli otto divisori di $24$, con un segmento ascendente da ogni divisore a ogni suo multiplo senza un terzo divisore in mezzo. Le due immagini hanno la stessa forma, con $(d)$ al posto di $24/d$.
:::

## Ideali sinistri e destri di matrici

In un anello non commutativo, un ideale deve essere chiuso rispetto alla moltiplicazione su entrambi i lati, e pochi sottoinsiemi lo sono. In $M_2(\mathbb{R})$, sia $L$ l'insieme delle matrici la cui seconda colonna è $0$. Per ogni matrice $A$ e ogni $B \in L$, le colonne di $AB$ sono $A$ moltiplicato per le colonne di $B$, quindi la seconda colonna di $AB$ è $0$. Quindi $L$ è un ideale sinistro. Non è un ideale destro: $E_{11} \in L$, ma $E_{11}E_{12} = E_{12}$ non appartiene a $L$.

 Allo stesso modo, le matrici la cui seconda riga è $0$ formano un ideale destro che non è un ideale sinistro. La @sec:rng-simple mostra che $M_2(\mathbb{R})$ non ha ideali bilateri diversi da $0$ e $M_2(\mathbb{R})$.

::: check chk:rng-ideals
1. $\{0, 3, 6, 9\}$ è un ideale di $\mathbb{Z}/12$? E $\{0, 4, 8, 1\}$?
2. Calcola $6\mathbb{Z} + 15\mathbb{Z}$, $6\mathbb{Z} \cap 15\mathbb{Z}$ e $(6\mathbb{Z})(15\mathbb{Z})$.
3. L'insieme dei polinomi in $\mathbb{Z}[x]$ con coefficiente direttore pari è un ideale?
4. Elenca gli ideali di $\mathbb{Z}/18$ con i loro numeri di elementi.
:::
