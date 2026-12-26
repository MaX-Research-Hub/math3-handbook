---
title: Gli interi gaussiani
source: content/A4-rings/04-factorization-domains/06-ufd-gaussian.md
source_hash: "c76b764b"
translator: agent
reviewed_by: ""
---

L'anello $\mathbb{Z}[i]$ degli interi gaussiani è euclideo (@prop:ufd-gaussian-euclidean), quindi è un dominio a ideali principali (@thm:ufd-euclidean-pid) e un dominio a fattorizzazione unica (@thm:ufd-pid-ufd). I suoi elementi irriducibili sono primi, e sono i primi gaussiani di T1. Questa sezione li trova tutti. La risposta dipende dai primi di $\mathbb{Z}$ modulo 4, e porta al teorema di Fermat sulle somme di due quadrati.

## Il primo sotto un primo gaussiano

Sia $\pi$ un primo gaussiano. L'insieme $(\pi) \cap \mathbb{Z}$ è un ideale primo di $\mathbb{Z}$: è la controimmagine dell'ideale primo $(\pi)$ tramite l'inclusione di $\mathbb{Z}$ in $\mathbb{Z}[i]$ (@prop:rquo-image-preimage). Contiene $N(\pi) = \pi \bar\pi \neq 0$, quindi è $p\mathbb{Z}$ per un primo $p$. Allora $\pi \mid p$, quindi $N(\pi) \mid N(p) = p^2$, e $N(\pi)$ è $p$ oppure $p^2$. Quindi ogni primo gaussiano divide esattamente un primo $p$ di $\mathbb{Z}$, e per trovare i primi gaussiani scomponiamo ogni $p$ in $\mathbb{Z}[i]$.

::: proposition prop:ufd-gaussian-mod-p (Gli interi gaussiani modulo p)
Per un primo $p$ di $\mathbb{Z}$,
$$ \mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1) . $$
:::

::: proof
È l'argomento dell'@ex:rquo-two-steps con $p$ al posto di $3$. Sia $J = (p, x^2 + 1)$ in $\mathbb{Z}[x]$. Poiché $\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$ (@ex:rquo-integer-adjoin), il terzo teorema di isomorfismo dà $\mathbb{Z}[x]/J \cong \mathbb{Z}[i]/(p)$. La riduzione dei coefficienti modulo $p$ dà $\mathbb{Z}[x]/J \cong \mathbb{F}_p[x]/(x^2 + 1)$ nello stesso modo.
:::

::: lean prop:ufd-gaussian-mod-p
:::

Dunque $p$ è un primo gaussiano esattamente quando $\mathbb{F}_p[x]/(x^2 + 1)$ è un dominio (@prop:ufd-prime-ideal). Un polinomio di grado 2 su un campo è irriducibile esattamente quando non ha radici. Se $x^2 + 1$ non ha radici in $\mathbb{F}_p$, il quoziente è un campo (@prop:rquo-irreducible-maximal). Se ha una radice $c$, allora $(x - c)(x + c) = 0$ nel quoziente con entrambi i fattori non nulli. Quindi $p$ resta primo in $\mathbb{Z}[i]$ esattamente quando $-1$ non è un quadrato modulo $p$.

::: lemma lem:ufd-minus-one-square (Quando meno uno è un quadrato)
Sia $p$ un primo dispari. Allora $-1$ è un quadrato modulo $p$ se e solo se $p \equiv 1 \pmod 4$.
:::

::: proof
Se $a^2 \equiv -1$, allora $a^4 \equiv 1$ e $a^2 \not\equiv 1$, quindi $a$ ha ordine 4 nel gruppo $\mathbb{F}_p^\times$ di ordine $p - 1$. Per il teorema di Lagrange $4 \mid p - 1$.

Viceversa, sia $p = 4m + 1$. Accoppiamo ogni $k$ in $1, \dots, 2m$ con $p - k \equiv -k$. Il teorema di Wilson (@exr:pc-wilson) dà
$$ -1 \equiv (p - 1)! = \prod_{k=1}^{2m} k (p - k) \equiv \prod_{k=1}^{2m} (-k^2) = (-1)^{2m} \bigl( (2m)! \bigr)^2 . $$
Dunque $a = (2m)!$ soddisfa $a^2 \equiv -1 \pmod p$.
:::

::: lean lem:ufd-minus-one-square
:::

Per $p = 13$, $m = 3$ e $6! = 720 \equiv 5 \pmod{13}$, e infatti $5^2 = 25 \equiv -1$.

## Il teorema

::: theorem thm:ufd-gaussian-primes (I primi gaussiani)
Sia $p$ un primo di $\mathbb{Z}$.

1. Se $p = 2$, allora $2 = -i(1 + i)^2$, e $1 + i$ è un primo gaussiano.
2. Se $p \equiv 3 \pmod 4$, allora $p$ è un primo gaussiano.
3. Se $p \equiv 1 \pmod 4$, allora $p = \pi \bar\pi$ per un primo gaussiano $\pi$ con $N(\pi) = p$, e $\pi$ e $\bar\pi$ non sono associati.

Ogni primo gaussiano è associato a esattamente uno dei primi in questo elenco.
:::

::: proof
Un elemento di norma prima è irriducibile: se $\pi = \alpha \beta$, allora $N(\alpha) N(\beta)$ è primo, quindi $N(\alpha) = 1$ oppure $N(\beta) = 1$, e un fattore è un elemento invertibile (@prop:idom-units-norm). Questo dimostra il punto 1, poiché $N(1 + i) = 2$ e $(1 + i)^2 = 2i$.

Il punto 2 segue dal @lem:ufd-minus-one-square e dall'osservazione che lo precede.

Per il punto 3, scegliamo $c$ con $p \mid c^2 + 1 = (c + i)(c - i)$, per il lemma. Il primo $p$ non divide nessuno dei due fattori, poiché $(c \pm i)/p$ ha parte immaginaria $\pm 1/p$. Quindi $p$ non è primo, e nel PID $\mathbb{Z}[i]$ non è nemmeno irriducibile. Scriviamo $p = \alpha \beta$ con fattori non invertibili. Allora $N(\alpha) N(\beta) = p^2$ con entrambe le norme maggiori di 1, quindi $N(\alpha) = p$. Sia $\pi = \alpha$. Allora $\pi$ è irriducibile, $\pi \bar\pi = N(\pi) = p$, e quindi $\beta = \bar\pi$. Se $\bar\pi = u \pi$ con $\pi = a + bi$, una verifica sui quattro elementi invertibili dà $a = 0$, $b = 0$ oppure $a = \pm b$. Allora $p = a^2 + b^2$ è un quadrato o pari, il che è falso.

Infine, sia $\pi$ un qualsiasi primo gaussiano, e sia $p$ il primo sotto di esso. Allora $\pi$ divide la scomposizione di $p$ nell'elenco, quindi è associato a uno dei suoi fattori, poiché questi sono primi. Due primi nell'elenco con lo stesso $p$ e $N(\pi) = p$ sono $\pi$ e $\bar\pi$, che non sono associati.
:::

::: lean thm:ufd-gaussian-primes
:::

Nel linguaggio della teoria algebrica dei numeri, $2$ *si ramifica* in $\mathbb{Z}[i]$, un primo $p \equiv 3 \pmod 4$ è *inerte*, e un primo $p \equiv 1 \pmod 4$ *si spezza*. La @fig:ufd-split-inert mostra i tre tipi per $p < 50$, e la @fig:ufd-gaussian-primes mostra tutti i primi gaussiani di norma al più 400.

::: figure fig:ufd-split-inert {fig=a4-ufd-split-inert width=0.95}
I primi $p < 50$ in tre righe. Riga superiore: $p = 2$, che si ramifica come $-i(1 + i)^2$. Riga centrale: i primi $p \equiv 1 \pmod 4$, ciascuno sopra i suoi due fattori $a + bi$ e $a - bi$ con $a > b > 0$. Riga inferiore: i primi $p \equiv 3 \pmod 4$, che restano primi.
:::

::: figure fig:ufd-gaussian-primes {fig=a4-ufd-gaussian-primes width=0.8}
I 316 primi gaussiani di norma al più 400, disegnati nei punti $(a, b)$ per $a + bi$. I punti sugli assi sono gli associati dei primi $3, 7, 11, 19$ di $\mathbb{Z}$. La figura è simmetrica rispetto alla rotazione di un quarto di giro (moltiplicazione per $i$) e rispetto alla riflessione sull'asse reale (coniugazione). La circonferenza ha raggio $20$.
:::

## Somme di due quadrati

::: theorem thm:ufd-two-squares (Teorema di Fermat sulle somme di due quadrati)
Un primo dispari $p$ è una somma di due quadrati $a^2 + b^2$ se e solo se $p \equiv 1 \pmod 4$. Allora la coppia $\{a^2, b^2\}$ è unica.
:::

::: proof
Un quadrato è $0$ o $1$ modulo 4, quindi $a^2 + b^2 \not\equiv 3 \pmod 4$. Se $p \equiv 1 \pmod 4$, scriviamo $p = \pi \bar\pi$ come nel @thm:ufd-gaussian-primes, e $\pi = a + bi$. Allora $p = N(\pi) = a^2 + b^2$.

Se inoltre $p = c^2 + d^2$, allora $p = (c + di)(c - di)$ è una seconda scomposizione in elementi di norma $p$, che sono primi. Per la fattorizzazione unica, $c + di$ è associato a $\pi$ o a $\bar\pi$. Gli otto elementi $\pm a \pm bi$ e $\pm b \pm ai$ danno tutti $\{c^2, d^2\} = \{a^2, b^2\}$.
:::

::: lean thm:ufd-two-squares
:::

La dimostrazione fornisce un algoritmo. Trova $c$ con $c^2 \equiv -1 \pmod p$. Allora $\gcd(p, c + i)$ è un fattore di $p$ di norma $p$, poiché un fattore $\pi$ di $p$ divide $c + i$ oppure $c - i$, e nel secondo caso $\bar\pi$ divide $c + i$. Per $p = 13$ e $c = 5$, l'algoritmo di Euclide dà $13 = 3(5 + i) + (-2 - 3i)$ e $5 + i = (-1 + i)(-2 - 3i)$, quindi $\gcd(13, 5 + i) = 2 + 3i$ a meno di un elemento invertibile, e $13 = 2^2 + 3^2$. La @fig:ufd-two-squares mostra il risultato per ogni primo inferiore a 100.

```go file=examples/A4/gaussint/primes.go region=split
x := SqrtMinusOne(p)                     // p divides x^2 + 1 = (x + i)(x - i)
pi := GCD(Int{p, 0}, Int{x, 1}).Normal() // a proper factor of p, of norm p
```

Nel codice, `x` gioca il ruolo di $c$, e `SqrtMinusOne` lo trova come una potenza $g^{(p-1)/4}$ di un numero $g$ che non è un quadrato modulo $p$.

::: figure fig:ufd-two-squares {fig=a4-ufd-two-squares width=0.95}
I primi $p < 100$ con $p = 2$ oppure $p \equiv 1 \pmod 4$. Ciascuno è disegnato come un quadrato di area $p$ sull'ipotenusa di un triangolo rettangolo di cateti $a$ e $b$, dove $p = a^2 + b^2$, come nel teorema di Pitagora.
:::

## Scomporre un intero gaussiano

Per scomporre $z \neq 0$, scomponiamo la sua norma in $\mathbb{Z}$. Ogni primo gaussiano $\pi \mid z$ divide $N(z)$, quindi sta sopra un primo $p \mid N(z)$. Per ogni $p$ di questo tipo il teorema elenca i primi gaussiani sopra $p$, e dividiamo $z$ per ciascuno di essi quante volte possiamo. Ciò che resta è un elemento invertibile.

::: algorithm alg:ufd-gaussian-factor (Scomposizione in Z[i])
1. Scomponi $N(z)$ in $\mathbb{Z}$
2. Per ogni primo $p$ che divide $N(z)$
3. | elenca i primi gaussiani sopra $p$ tramite il @thm:ufd-gaussian-primes
4. | per ogni $\pi$ nell'elenco, dividi $z$ per $\pi$ fintanto che $\pi \mid z$, e registra l'esponente
5. Restituisci l'elemento invertibile $z$ e i primi registrati con i loro esponenti
:::

```go file=examples/A4/gaussint/primes.go region=above
switch {
case p == 2:
    return []Int{{1, 1}} // 2 = -i (1 + i)^2: 2 ramifies
case p%4 == 3:
    return []Int{{p, 0}} // p stays prime, and N(p) = p^2
}
pi := SplitPrime(p) // p = 1 mod 4 splits: p = pi times its conjugate
return []Int{pi, pi.Conj().Normal()}
```

Per esempio, $N(11 + 3i) = 130 = 2 \cdot 5 \cdot 13$, e
$$ 11 + 3i = -i \, (1 + i)(2 + i)(3 + 2i) . $$
Il fattore sopra $5$ è $2 + i$, non $2 - i$, e il fattore sopra $13$ è $3 + 2i$, non $2 + 3i$: la divisione ci dice qual è quello giusto. I test del pacchetto verificano che il prodotto dei fattori restituisca $z$ per ogni $z = a + bi$ con $|a|, |b| \leq 60$, e che ogni fattore sia primo secondo la definizione per norme piccole.

::: check chk:ufd-gaussian
1. Scomponi $5$, $7$ e $13$ in $\mathbb{Z}[i]$.
2. $4 + i$ è un primo gaussiano? E $6$?
3. Scomponi $3 + 4i$ in $\mathbb{Z}[i]$.
4. Scrivi $29$ come somma di due quadrati, e trova i due primi gaussiani sopra di esso.
:::
