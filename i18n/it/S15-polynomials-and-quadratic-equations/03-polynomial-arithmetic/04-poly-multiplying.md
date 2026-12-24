---
title: Moltiplicazione
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/04-poly-multiplying.md
source_hash: "f2667267"
translator: agent
reviewed_by: ""
---

Il volume della scatola dell'introduzione è $x(30 - 2x)(20 - 2x)$. Abbiamo detto che è uguale a $4x^3 - 100x^2 + 600x$. Per dimostrarlo, dobbiamo moltiplicare polinomi. In questa sezione impariamo un metodo che funziona con due polinomi qualsiasi e dimostriamo il fatto principale sul grado di un prodotto.

## Un monomio per un polinomio

Per la proprietà distributiva, un monomio per una somma è la somma dei prodotti con ogni termine:
$$ 3x^2\left(2x^2 - 5x + 1\right) = 6x^4 - 15x^3 + 3x^2. $$
Ogni prodotto di due monomi segue la @prop:poly-mono-product: moltiplica i coefficienti e somma gli esponenti. Ogni segno accompagna il suo termine: $3x^2 \cdot (-5x) = -15x^3$.

::: example ex:poly-monomial-times
(a) $-2x\left(x^2 - 4x + 3\right) = -2x^3 + 8x^2 - 6x$.

(b) $\frac{1}{2}x^3\left(4x - 6\right) = 2x^4 - 3x^3$.

(c) $x(30 - 2x) = 30x - 2x^2 = -2x^2 + 30x$.
:::

## Due binomi e il modello dell'area

Un polinomio con due termini è un *binomio*. Per moltiplicare due binomi, moltiplichiamo ogni termine del primo per ogni termine del secondo e sommiamo i quattro prodotti. La @fig:poly-area mostra perché. Un rettangolo con lati $2x + 3$ e $x + 4$ si divide in quattro parti. L'area totale è la somma delle quattro aree.

::: figure fig:poly-area {fig=s15-poly-area width=0.8}
Il modello dell'area per $(2x + 3)(x + 4)$. Il lato $2x + 3$ si divide in $2x$ e 3, e il lato $x + 4$ si divide in $x$ e 4. Le quattro parti hanno aree $2x^2$, $8x$, $3x$ e 12. Le due parti con termini in $x$ sono ombreggiate, perché sono termini simili: $8x + 3x = 11x$.
:::

$$ (2x + 3)(x + 4) = 2x \cdot x + 2x \cdot 4 + 3 \cdot x + 3 \cdot 4 = 2x^2 + 8x + 3x + 12 = 2x^2 + 11x + 12. $$
La figura richiede lunghezze positive. L'algebra no: la proprietà distributiva vale per tutti i numeri. Ecco la dimostrazione della regola, in due colonne, per numeri $a$, $b$, $c$ e $d$ qualsiasi.

| Passo | Motivo |
| --- | --- |
| $(a + b)(c + d) = a(c + d) + b(c + d)$ | proprietà distributiva, con $c + d$ come un solo numero |
| $a(c + d) = ac + ad$ | proprietà distributiva |
| $b(c + d) = bc + bd$ | proprietà distributiva |
| $(a + b)(c + d) = ac + ad + bc + bd$ | sostituisci le due righe precedenti nella prima |

Quindi dal prodotto di due binomi nascono quattro prodotti, prima di ridure i termini simili. Con un segno meno in un binomio, trattiamo il meno come parte del termine.

::: example ex:poly-binomials
(a) $(3x - 2)(2x + 5) = 6x^2 + 15x - 4x - 10 = 6x^2 + 11x - 10$.

(b) $(30 - 2x)(20 - 2x) = 600 - 60x - 40x + 4x^2 = 4x^2 - 100x + 600$.

(c) $(x^2 + 1)(x - 2) = x^3 - 2x^2 + x - 2$. Qui non ci sono termini simili, quindi restano tutti e quattro i prodotti.
:::

## Il metodo della griglia

Per polinomi più lunghi scriviamo i prodotti in una griglia. Metti i termini di un polinomio in alto e i termini dell'altro lungo il lato. Ogni casella contiene il prodotto del termine in cima alla sua colonna per il termine all'inizio della sua riga. La @fig:poly-grid mostra il prodotto $\left(x^2 + 2x - 1\right)(x - 3)$.

::: figure fig:poly-grid {fig=s15-poly-grid width=0.75}
La griglia per $\left(x^2 + 2x - 1\right)(x - 3)$. Tre termini in alto e due lungo il lato danno $3 \cdot 2 = 6$ caselle. I termini simili stanno sulla stessa diagonale, che scende verso sinistra; le due caselle ombreggiate contengono i termini in $x^2$, cioè $-3x^2$ e $2x^2$.
:::

Sommiamo le sei caselle. I termini simili stanno su diagonali che scendono verso sinistra, perché un passo a destra e un passo in basso diminuiscono entrambi il grado di 1.
$$ \left(x^2 + 2x - 1\right)(x - 3) = x^3 + (-3x^2 + 2x^2) + (-6x - x) + 3 = x^3 - x^2 - 7x + 3. $$

Ora possiamo dimostrare l'uguaglianza dell'introduzione. Prima di tutto $(30 - 2x)(20 - 2x) = 4x^2 - 100x + 600$, per l'@ex:poly-binomials. Poi
$$ V = x\left(4x^2 - 100x + 600\right) = 4x^3 - 100x^2 + 600x. $$

::: example ex:poly-grid
Calcola $\left(x^2 + 3x - 1\right)\left(2x^2 - x + 4\right)$. La griglia ha $3 \cdot 3 = 9$ caselle.

| $\times$ | $2x^2$ | $-x$ | $4$ |
| --- | --- | --- | --- |
| $x^2$ | $2x^4$ | $-x^3$ | $4x^2$ |
| $3x$ | $6x^3$ | $-3x^2$ | $12x$ |
| $-1$ | $-2x^2$ | $x$ | $-4$ |

Raccogliamo per potenze: $x^4$: $2$; $x^3$: $-1 + 6 = 5$; $x^2$: $4 - 3 - 2 = -1$; $x$: $12 + 1 = 13$; termine noto: $-4$. Quindi il prodotto è $2x^4 + 5x^3 - x^2 + 13x - 4$.
:::

::: pitfall pit:poly-missing-term
Il prodotto di un polinomio con $k$ termini per uno con $l$ termini dà $kl$ prodotti prima di ridure i termini simili. Se ne scrivi di meno, ne manca qualcuno. L'errore più comune è $(x + 3)(x - 2) = x^2 - 6$: i due prodotti centrali $-2x$ e $3x$ si perdono. Il prodotto corretto è $x^2 + x - 6$. Conta le caselle della griglia, o i prodotti che hai scritto, prima di ridurre.
:::

## Il grado di un prodotto

In ogni prodotto finora, il grado del prodotto è la somma dei gradi: $2 + 1 = 3$ per $\left(x^2 + 2x - 1\right)(x - 3)$ e $2 + 2 = 4$ per l'@ex:poly-grid. Il termine di grado massimo del prodotto è il prodotto dei termini di grado massimo: $x^2 \cdot x = x^3$ e $x^2 \cdot 2x^2 = 2x^4$. È sempre così.

::: proposition prop:poly-degree-product (Il grado di un prodotto)
Siano $p$ e $q$ polinomi non nulli, di gradi $m$ e $n$ e coefficienti direttori $a$ e $b$. Allora $pq$ non è nullo, il suo grado è $m + n$ e il suo coefficiente direttore è $ab$.
:::

::: proof
Scrivi $p = ax^m + (\text{termini di grado inferiore a } m)$ e $q = bx^n + (\text{termini di grado inferiore a } n)$, con $a \ne 0$ e $b \ne 0$. Nella griglia di $pq$, ogni casella contiene il prodotto di un termine di $p$ per un termine di $q$. Per la @prop:poly-mono-product il suo esponente è la somma dei due esponenti.

La casella dei due termini direttori contiene $ax^m \cdot bx^n = abx^{m+n}$. Ogni altra casella ha un termine di $p$ con esponente minore di $m$ oppure un termine di $q$ con esponente minore di $n$, oppure entrambi. Il suo esponente è al massimo $m + n - 1$. Quindi l'unica casella con la potenza $x^{m+n}$ è quella dei termini direttori, e nessuna casella ha una potenza superiore.

Dopo aver raccolto i termini simili, il coefficiente di $x^{m+n}$ in $pq$ è $ab$ e nessuna potenza superiore compare in $pq$. Poiché $a \ne 0$ e $b \ne 0$, anche $ab \ne 0$. Quindi $pq$ non è 0, il suo grado è $m + n$ e il suo coefficiente direttore è $ab$.
:::

La dimostrazione usa il fatto che un prodotto di due numeri diversi da 0 è diverso da 0. Per questo il grado di un prodotto non può abbassarsi, mentre quello di una somma può farlo (@prop:poly-degree-sum).

::: corollary cor:poly-product-nonzero (Nessun divisore dello zero)
Se $p$ e $q$ sono polinomi e $pq = 0$, allora $p = 0$ oppure $q = 0$.
:::

::: proof
Se $p \ne 0$ e $q \ne 0$, allora $pq \ne 0$ per la @prop:poly-degree-product. Quindi se $pq = 0$, uno tra $p$ e $q$ deve essere 0.
:::

::: example ex:poly-degree-product
(a) $\left(x^2 + 1\right)^3$ ha grado $2 + 2 + 2 = 6$ e coefficiente direttore $1$. Il prodotto completo è $x^6 + 3x^4 + 3x^2 + 1$.

(b) Il volume $x(30 - 2x)(20 - 2x)$ ha grado $1 + 1 + 1 = 3$ e coefficiente direttore $1 \cdot (-2) \cdot (-2) = 4$, come in $4x^3 - 100x^2 + 600x$.

(c) Il termine noto di un prodotto è il prodotto dei termini noti, perché la casella dei due termini noti è l'unica senza $x$. Per $(x + 2)(x + 3)(x + 4)$ è $2 \cdot 3 \cdot 4 = 24$. Il prodotto completo è $x^3 + 9x^2 + 26x + 24$.
:::

I prodotti di polinomi hanno le regole dei prodotti tra numeri: $pq = qp$, $(pq)r = p(qr)$ e $p(q + r) = pq + pr$. Per esempio, la griglia di $qp$ è la griglia di $pq$ con le righe e le colonne scambiate, quindi ha le stesse caselle. Quindi in $(x + 2)(x + 3)(x + 4)$ possiamo prima moltiplicare due fattori qualsiasi.

::: example ex:poly-three-factors
Per calcolare $(x + 2)(x + 3)(x + 4)$, prima $(x + 2)(x + 3) = x^2 + 5x + 6$. Poi
$$ \left(x^2 + 5x + 6\right)(x + 4) = x^3 + 4x^2 + 5x^2 + 20x + 6x + 24 = x^3 + 9x^2 + 26x + 24. $$
Una verifica con $x = 1$: il membro di sinistra è $3 \cdot 4 \cdot 5 = 60$, e il membro di destra è $1 + 9 + 26 + 24 = 60$.
:::

::: pitfall pit:poly-power
La potenza di una somma non è la somma delle potenze. $(x + 3)^2$ è $(x + 3)(x + 3) = x^2 + 6x + 9$, non $x^2 + 9$. Una verifica con $x = 1$ lo mostra: $(1 + 3)^2 = 16$, ma $1 + 9 = 10$. Il Capitolo 4 dà le formule per questi quadrati.
:::

::: check chk:poly-multiplying
1. Calcola $-4x\left(x^2 - 3x + 2\right)$ e $(2x - 5)(x + 3)$.
2. Calcola $\left(x^2 - x + 2\right)(x + 1)$ con una griglia.
3. Senza calcolare il prodotto completo, indica il grado, il coefficiente direttore e il termine noto di $(2x^3 - 1)(3x^2 + x + 5)$.
4. È vero che $(x - 1)(x + 1) = x^2 - 1$? Verifica sviluppando.
:::
