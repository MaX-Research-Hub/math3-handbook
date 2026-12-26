---
title: Teorema di Cauchy
source: content/A3-groups/04-group-actions/07-act-cauchy.md
source_hash: "547f965a"
translator: agent
reviewed_by: ""
---

Il teorema di Lagrange dice che l'ordine di un elemento divide $|G|$. Il viceversa non vale: $A_4$ ha ordine 12 e nessun elemento di ordine 6, poiché i suoi elementi hanno ordini 1, 2 e 3. Ma vale per i primi. Se un primo $p$ divide $|G|$, allora $G$ ha un elemento di ordine $p$. La dimostrazione che segue fa agire $\mathbb{Z}/p$ su un insieme costruito a partire da $G$ e conta i punti fissi modulo $p$.

## La dimostrazione che ruota le $p$-tuple

Sia $X$ l'insieme delle $p$-tuple $(a_1, \dots, a_p)$ di elementi di $G$ tali che $a_1 a_2 \cdots a_p = e$. Puoi scegliere liberamente $a_1, \dots, a_{p-1}$, e allora $a_p = (a_1 \cdots a_{p-1})^{-1}$ è determinato, quindi $|X| = |G|^{p - 1}$.

Ruotare una tupla la mantiene in $X$. Se $a_1 a_2 \cdots a_p = e$, allora
$$ a_2 \cdots a_p a_1 = a_1^{-1} (a_1 a_2 \cdots a_p) a_1 = a_1^{-1} e a_1 = e . $$
Quindi $\mathbb{Z}/p$ agisce su $X$, con $1$ che trasforma $(a_1, a_2, \dots, a_p)$ in $(a_2, \dots, a_p, a_1)$ (@fig:act-cauchy-tuples).

::: figure fig:act-cauchy-tuples {fig=a3-act-cauchy-tuples width=0.85}
Una tupla di prodotto $e$, sulle facce di un pentagono, e la sua rotazione, che ha anch'essa prodotto $e$. Il gruppo $\mathbb{Z}/5$ agisce su tali tuple. Una tupla è fissata dalla rotazione esattamente quando tutte le sue componenti sono uguali.
:::

::: theorem thm:act-cauchy (Teorema di Cauchy)
Sia $G$ un gruppo finito e $p$ un primo che divide $|G|$. Allora $G$ ha un elemento di ordine $p$.
:::

::: proof
Facciamo agire $\mathbb{Z}/p$ su $X$ per rotazione, come sopra. È un $p$-gruppo, quindi per la @prop:act-fixed-points-mod-p,
$$ |X^{\mathbb{Z}/p}| \equiv |X| = |G|^{p - 1} \equiv 0 \pmod p , $$
poiché $p$ divide $|G|$ e $p - 1 \geq 1$. Una tupla è fissata dalla rotazione esattamente quando $a_1 = a_2 = \dots = a_p$, quindi i punti fissi sono le tuple $(a, \dots, a)$ con $a^p = e$. La tupla $(e, \dots, e)$ è una di queste. Poiché il loro numero è un multiplo di $p$, ce ne sono almeno $p - 1 \geq 1$ altre, e ciascuna fornisce un elemento $a \neq e$ con $a^p = e$. Il suo ordine divide $p$ e non è 1, quindi è $p$.
:::

::: example ex:act-cauchy-s3 (Il conteggio in S3)
Sia $G = S_3$, di ordine 6.

1. Per $p = 3$: $|X| = 6^2 = 36$. Le tuple fisse sono $(a, a, a)$ con $a^3 = e$: l'identità e i due 3-cicli, quindi sono 3. Inoltre $36 \equiv 3 \equiv 0 \pmod 3$. Le altre 33 tuple si suddividono in 11 orbite di 3 elementi.
2. Per $p = 2$: $|X| = 6$, le coppie $(a, a^{-1})$. Le coppie fisse sono $(a, a)$ con $a^2 = e$: l'identità e le tre trasposizioni, quindi sono 4. Le altre 2 coppie, $(r, r^2)$ e $(r^2, r)$, formano un'orbita.
3. Per $p = 5$, che non divide 6: $|X| = 6^4 = 1296 \equiv 1 \pmod 5$, e l'unica tupla fissa è $(e, \dots, e)$, come verifica il programma per la @fig:act-cauchy-tuples.
:::

Il conteggio rivela di più. Il numero di elementi di ordine $p$ è il numero di tuple fisse meno 1, quindi è congruo a $-1$ modulo $p$. In $S_3$ ci sono $2 \equiv -1 \pmod 3$ elementi di ordine 3 e $3 \equiv -1 \pmod 2$ elementi di ordine 2. L'@exr:act-cauchy-count chiede la dimostrazione.

## Conseguenze

::: corollary cor:act-p-group-orders (Riconoscere i p-gruppi dagli ordini degli elementi)
Un gruppo finito $G$ è un $p$-gruppo esattamente quando l'ordine di ogni elemento è una potenza di $p$.
:::

::: proof
Se $|G| = p^k$, allora l'ordine di ogni elemento divide $p^k$ per il @cor:cos-order-divides, quindi è una potenza di $p$. Viceversa, se un primo $q \neq p$ dividesse $|G|$, allora per il @thm:act-cauchy esisterebbe un elemento di ordine $q$, che non è una potenza di $p$.
:::

Il teorema di Cauchy dà sottogruppi ciclici di ordine $p$. Il Capitolo 5 va molto oltre. Quando $p^k$ è la più grande potenza di $p$ che divide $|G|$, i teoremi di Sylow danno sottogruppi di ordine $p^k$. Contano poi questi sottogruppi con lo stesso strumento, i punti fissi di un $p$-gruppo modulo $p$.

[Augustin-Louis Cauchy]{.idx} dimostrò il teorema nel 1845. La dimostrazione qui presentata, con le tuple e la rotazione, è di [James McKay]{.idx} [@mckay1959].

::: check chk:act-cauchy
1. Un gruppo di ordine 35 ha un elemento di ordine 7? Di ordine 35?
2. Nella dimostrazione per $p = 2$, quali sono le orbite di 2 elementi, a parole?
3. Quanti elementi di ordine 2 può avere un gruppo di ordine 10, secondo il conteggio modulo 2?
:::
