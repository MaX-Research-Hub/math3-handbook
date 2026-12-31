---
title: Quando -1 e 2 sono quadrati?
source: content/T1-elementary-number-theory/03-quadratic-residues/03-qres-minus-one-two.md
source_hash: "0a2c13ff"
translator: agent
reviewed_by: ""
---

Per la @prop:qres-multiplicative, il simbolo di un numero $a$ è un prodotto di simboli di $-1$ e dei primi. In questa sezione calcoliamo i primi due, $\left(\frac{-1}{p}\right)$ e $\left(\frac{2}{p}\right)$, per tutti i $p$ in una volta.

## Il residuo $-1$

Il criterio di Eulero dà $\left(\frac{-1}{p}\right) \equiv (-1)^{(p-1)/2}$, e tutti e due i membri sono $\pm 1$, quindi sono uguali. L'esponente $(p - 1)/2$ è pari esattamente quando $p \equiv 1 \pmod 4$. Quindi $-1$ è un quadrato modulo 5, 13, 17, 29, e non modulo 3, 7, 11, 19.

Il teorema di Wilson dà perfino una radice quadrata di $-1$. Accoppia ogni $k$ con $p - k \equiv -k$ in $(p - 1)! \equiv -1$ (@thm:zn-wilson):
$$
-1 \equiv (p - 1)! = \prod_{k=1}^{(p-1)/2} k (p - k) \equiv (-1)^{(p-1)/2} \Bigl( \bigl(\tfrac{p-1}{2}\bigr)! \Bigr)^2 \pmod p.
$$
Per $p \equiv 1 \pmod 4$ il segno è $+1$, quindi $x = \bigl(\frac{p-1}{2}\bigr)!$ soddisfa $x^2 \equiv -1$. Per $p = 13$, $6! = 720 \equiv 5$, e $5^2 = 25 \equiv -1$. Per $p$ grande questa radice costa $p/2$ moltiplicazioni, e la @sec:qres-roots ne trova una più in fretta.

Il residuo $-1$ dà il primo nuovo risultato sui primi.

::: proposition prop:qres-primes-4k1 (Primi della forma 4k + 1)
Esistono infiniti primi $p \equiv 1 \pmod 4$.
:::

::: proof
Sia $p_1, \dots, p_r$ un qualsiasi elenco finito di primi $\equiv 1 \pmod 4$, e sia $N = (2 p_1 \cdots p_r)^2 + 1$. Allora $N > 1$ è dispari, quindi ha un fattore primo dispari $q$. Poiché $(2 p_1 \cdots p_r)^2 \equiv -1 \pmod q$, $-1$ è un residuo modulo $q$, e quindi $q \equiv 1 \pmod 4$. Se $q$ fosse uno dei $p_i$, dividerebbe $N - (2 p_1 \cdots p_r)^2 = 1$. Quindi $q$ è un nuovo primo $\equiv 1 \pmod 4$, e nessun elenco finito li contiene tutti.
:::

Per i primi $\equiv 3 \pmod 4$ funziona un ragionamento più semplice, con il numero $4 p_1 \cdots p_r - 1$: è $\equiv 3 \pmod 4$, quindi uno dei suoi fattori primi è $\equiv 3 \pmod 4$. Per $1 \pmod 4$ questo non funziona, poiché un prodotto di primi $\equiv 3 \pmod 4$ può essere $\equiv 1$, e noi abbiamo bisogno del residuo $-1$.

## Il lemma di Gauss

Per il residuo 2, il criterio di Eulero richiede $2^{(p-1)/2} \bmod p$, e non si vede nessuna formula. Gauss trovò un altro modo di calcolare un simbolo, contando. Si chiama **lemma di Gauss**.

::: theorem thm:qres-gauss-lemma (Lemma di Gauss)
Sia $p$ un primo dispari, $p \nmid a$, e $h = (p - 1)/2$. Riduci i multipli $a, 2a, \dots, ha$ modulo $p$ a $0, \dots, p - 1$, e sia $\mu$ il numero di quelli maggiori di $p/2$. Allora
$$
\left(\frac{a}{p}\right) = (-1)^{\mu}.
$$
:::

::: proof
Sia $r_k$ il resto di $ka$, per $k = 1, \dots, h$. Poni $s_k = r_k$ se $r_k < p/2$ e $s_k = p - r_k$ altrimenti. Allora $1 \leq s_k \leq h$ e $ka \equiv \pm s_k$, con il segno $-$ esattamente $\mu$ volte. Gli $s_k$ sono distinti: se $s_j = s_k$, allora $ja \equiv \pm ka$, quindi $j \equiv \pm k$, e $j = k$, poiché $2 \leq j + k \leq p - 1$. Quindi $s_1, \dots, s_h$ sono i numeri $1, \dots, h$ in qualche ordine. Moltiplica le $h$ congruenze $ka \equiv \pm s_k$:
$$
a^h \cdot h! \equiv (-1)^{\mu} \cdot h! \pmod p.
$$
Semplifica l'elemento invertibile $h!$ per ottenere $a^h \equiv (-1)^{\mu}$, e applica il criterio di Eulero.
:::

La dimostrazione segue la stessa idea del teorema di Fermat, dove i multipli $a, 2a, \dots, (p - 1)a$ sono gli elementi invertibili in un ordine diverso. Qui si usa solo la metà dei multipli, e si conservano i segni. La @fig:qres-gauss-lemma mostra $p = 13$ e $a = 5$: tre dei sei resti sono maggiori di $13/2$, quindi $\left(\frac{5}{13}\right) = -1$.

::: figure fig:qres-gauss-lemma {fig=t1-qres-gauss-lemma width=0.95}
Il lemma di Gauss per $p = 13$ e $a = 5$. I resti di $1 \cdot 5, \dots, 6 \cdot 5$ modulo 13 sono 5, 10, 2, 7, 12, 4. Tre di essi (arancione) sono maggiori di $p/2$, quindi $\mu = 3$ e $\left(\frac{5}{13}\right) = -1$.
:::

## Il residuo 2

Per $a = 2$ i multipli $2, 4, \dots, 2h = p - 1$ sono tutti minori di $p$, quindi non serve nessuna riduzione, e $\mu$ è il numero dei pari compresi tra $p/2$ e $p$.

::: theorem thm:qres-supplements (Leggi supplementari)
Sia $p$ un primo dispari. Allora
$$
\left(\frac{-1}{p}\right) = (-1)^{(p-1)/2}, \qquad \left(\frac{2}{p}\right) = (-1)^{(p^2-1)/8}.
$$
Quindi $-1$ è un residuo esattamente quando $p \equiv 1 \pmod 4$, e $2$ è un residuo esattamente quando $p \equiv \pm 1 \pmod 8$.
:::

::: proof
La prima formula è stata dimostrata sopra. Per la seconda, $2k > p/2$ esattamente quando $k > p/4$, quindi $\mu = h - \lfloor p/4 \rfloor$. Scrivi $p = 8m + r$ con $r \in \{1, 3, 5, 7\}$:

1. $r = 1$: $\mu = 4m - 2m = 2m$, pari;
2. $r = 3$: $\mu = (4m + 1) - 2m$, dispari;
3. $r = 5$: $\mu = (4m + 2) - (2m + 1)$, dispari;
4. $r = 7$: $\mu = (4m + 3) - (2m + 1)$, pari.

Quindi $\left(\frac{2}{p}\right) = 1$ esattamente quando $p \equiv \pm 1 \pmod 8$. L'esponente $(p^2 - 1)/8$ ha la stessa parità: è $8m^2 \pm 2m$ per $p = 8m \pm 1$, ed è pari, e $8m^2 \pm 6m + 1$ per $p = 8m \pm 3$, ed è dispari.
:::

Moltiplicando le due leggi ottieni $\left(\frac{-2}{p}\right) = 1$ esattamente quando $p \equiv 1$ o $3 \pmod 8$. La @fig:qres-two raccoglie i tre simboli. Per esempio, 2 è un quadrato modulo 7, 17, 23 e 31: $3^2 \equiv 2 \pmod 7$ e $6^2 = 36 \equiv 2 \pmod{17}$.

::: figure fig:qres-two {fig=t1-qres-two width=0.95}
I simboli di $-1$, $2$ e $-2$ modulo $p$ dipendono solo da $p \bmod 8$. Sotto ogni classe sono riportati i primi minori di 60 che vi appartengono.
:::

Lo stesso metodo della @prop:qres-primes-4k1 vale anche per altre progressioni. Sia $P$ il prodotto di un elenco finito di primi in una data classe.

- Primi $p \equiv 3 \pmod 8$: sia $N = P^2 + 2$ con $P$ dispari. Allora $N \equiv 3 \pmod 8$. Ogni primo $q \mid N$ ha $\left(\frac{-2}{q}\right) = 1$, quindi $q \equiv 1$ o $3 \pmod 8$. Non possono essere tutti $\equiv 1$, altrimenti $N \equiv 1$. Quindi qualche $q \equiv 3 \pmod 8$ divide $N$, e $q$ non è nell'elenco.
- Primi $p \equiv 5 \pmod 8$: sia $N = P^2 + 4 \equiv 5 \pmod 8$. Ogni primo $q \mid N$ ha $\left(\frac{-1}{q}\right) = \left(\frac{-4}{q}\right) = 1$, quindi $q \equiv 1$ o $5 \pmod 8$, e come prima qualche $q \equiv 5 \pmod 8$.
- Primi $p \equiv 1 \pmod 8$: sia $N = (2P)^4 + 1$. Per un primo $q \mid N$, $x = 2P$ soddisfa $x^4 \equiv -1$ e $x^8 \equiv 1$, quindi $\operatorname{ord}_q(x) = 8$, e $8 \mid q - 1$ per la @prop:ord-divides.

L'@exr:qres-8k7 tratta l'ultima classe, $7 \pmod 8$. Dirichlet dimostrò che ogni progressione $a, a + n, a + 2n, \dots$ con $\gcd(a, n) = 1$ contiene infiniti primi, ma la sua dimostrazione richiede l'analisi. Il Capitolo 10 dice di più.

::: check chk:qres-minus-one-two
1. Per quali dei primi 37, 43, 73, 79 il numero $-1$ è un quadrato? Per quali lo è 2?
2. Usa il lemma di Gauss per calcolare $\left(\frac{3}{11}\right)$: riduci $3, 6, 9, 12, 15$ modulo 11 e conta.
3. Trova una radice quadrata di $-1$ modulo 17 a partire da $8!$.
:::
