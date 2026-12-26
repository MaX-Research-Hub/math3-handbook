---
title: Il polinomio di quinto grado x⁵ − 4x + 2
source: content/A5-galois-theory/09-quintic/03-quin-example.md
source_hash: "34bb2185"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra che $f = x^5 - 4x + 2$ ha gruppo di Galois $S_5$ su $\mathbb{Q}$. In A3 abbiamo sviluppato la parte sui gruppi, prendendo per buoni due fatti di teoria dei campi (@sec:solv-galois). Ora li abbiamo dimostrati entrambi. Il ragionamento ha quattro passi: irriducibilità, le radici reali, il coniugio complesso e un lemma sui generatori di $S_p$.

## Irriducibilità e le radici reali

Il polinomio $f$ soddisfa il criterio di Eisenstein con $p = 2$: il primo 2 divide $-4$ e $2$, non divide il coefficiente direttore 1, e 4 non divide 2. Quindi $f$ è irriducibile su $\mathbb{Q}$ (@thm:irrt-eisenstein). In caratteristica 0 è separabile (@thm:sepn-char-zero), quindi ha cinque radici distinte in $\mathbb{C}$.

::: proposition prop:quin-real-roots (Tre radici reali)
Il polinomio $f = x^5 - 4x + 2$ ha esattamente tre radici reali, una in ciascuno degli intervalli $(-2, -1)$, $(0, 1)$ e $(1, 2)$.
:::

::: proof
I valori $f(-2) = -22$, $f(-1) = 5$, $f(0) = 2$, $f(1) = -1$ e $f(2) = 26$ cambiano segno in ciascuno dei tre intervalli. Per il teorema dei valori intermedi (@thm:intermediate-value), $f$ ha una radice in ciascuno di essi. Supponiamo che $f$ avesse quattro radici reali $a < b < c < d$. Per il teorema di Rolle (@thm:rolle), $f'$ si annullerebbe in $(a, b)$, in $(b, c)$ e in $(c, d)$, in tre punti distinti. Ma $f'(x) = 5x^4 - 4$ ha solo gli zeri reali $\pm(4/5)^{1/4}$. Quindi $f$ ha esattamente tre radici reali.
:::

::: lean prop:quin-real-roots
:::

Le altre due radici non sono reali. Poiché $f$ ha coefficienti reali, $f(\bar z) = \overline{f(z)}$, quindi formano una coppia coniugata $z, \bar z$. Numericamente le radici sono circa $-1.5185$, $0.5085$, $1.2436$ e $-0.1168 \pm 1.4384\,i$ (@fig:quin-x5-roots).

::: figure fig:quin-x5-roots {fig=a5-quin-x5-roots width=0.95}
Le radici di $x^5 - 4x + 2$. A sinistra: il grafico attraversa l'asse tre volte, e i punti critici $\pm(4/5)^{1/4} \approx \pm 0.9457$ sono segnalati. A destra: le cinque radici nel piano, numerate $\alpha_1, \dots, \alpha_5$. Il coniugio complesso fissa $\alpha_1, \alpha_2, \alpha_3$ e scambia $\alpha_4$ e $\alpha_5$, la trasposizione $(4\ 5)$.
:::

Contare le radici reali tramite la derivata funziona quando la derivata è semplice. Le successioni di Sturm le contano esattamente per qualsiasi polinomio a coefficienti razionali. Sia $p$ un polinomio su $\mathbb{Q}$ senza radici multiple. Poniamo $p_0 = p$ e $p_1 = p'$, e sia $p_{k+1}$ l'opposto del resto di $p_{k-1}$ nella divisione per $p_k$, finché il resto è 0. Per $a \in \mathbb{R}$ sia $V(a)$ il numero di cambi di segno in $p_0(a), p_1(a), \dots$, saltando gli zeri. Il teorema di Sturm [@sturm1835] dice che se $a < b$ e nessuno dei due è una radice, allora $p$ ha esattamente $V(a) - V(b)$ radici in $(a, b)$. Usando i segni dei coefficienti direttori si contano tutte le radici reali.

::: algorithm alg:quin-sturm (Contare le radici reali con una successione di Sturm)
Input: $p$ senza radici multiple, e $a < b$ che non sono radici di $p$.

1. $p_0 \gets p$ e $p_1 \gets p'$
2. finché il resto $r$ di $p_{k-1}$ nella divisione per $p_k$ non è 0, poni $p_{k+1} \gets -r$
3. restituisci $V(a) - V(b)$, la diminuzione del numero di cambi di segno
:::

```go file=examples/A5/quintic/quintic.go region=sturm
seq := []Poly{p.trim(), p.Derivative()}
for {
    r := rem(seq[len(seq)-2], seq[len(seq)-1])
    if len(r) == 0 {
        break // the last entry is a gcd of p and p'
    }
    for i := range r {
        r[i].Neg(r[i]) // the next entry is minus the remainder
    }
    seq = append(seq, r)
}
```

```go file=examples/A5/quintic/quintic.go region=count
seq := Sturm(p)
return variations(signsAt(seq, a)) - variations(signsAt(seq, b))
```

Per $f = x^5 - 4x + 2$ la successione è breve. Il resto di $f$ nella divisione per $5x^4 - 4$ è $-\tfrac{16}{5}x + 2$, quindi $p_2 = \tfrac{16}{5}x - 2$. La sua radice è $x = 5/8$, e $p_1(5/8) = -13259/4096$, quindi $p_3 = 13259/4096$. A $-\infty$ i segni sono $-, +, -, +$, con tre cambi. A $+\infty$ sono $+, +, +, +$, con nessuno. Quindi $f$ ha $3 - 0 = 3$ radici reali, come afferma la @prop:quin-real-roots.

## Coniugio complesso

Sia $L \subseteq \mathbb{C}$ il campo di spezzamento di $f$ su $\mathbb{Q}$, generato dalle cinque radici.

::: proposition prop:quin-conjugation (Coniugio complesso nel gruppo di Galois)
Sia $f \in \mathbb{Q}[x]$ separabile, con campo di spezzamento $L \subseteq \mathbb{C}$. Allora il coniugio complesso manda $L$ su sé stesso, e la sua restrizione $c$ a $L$ appartiene a $\operatorname{Gal}(L/\mathbb{Q})$. Come permutazione delle radici, $c$ fissa le radici reali e scambia ogni radice non reale con la sua coniugata. Se $f$ ha esattamente due radici non reali, allora $c$ è una trasposizione.
:::

::: proof
Il coniugio $z \mapsto \bar z$ è un automorfismo di $\mathbb{C}$ che fissa $\mathbb{Q}$. Poiché $f$ ha coefficienti razionali, $f(\bar\alpha) = \overline{f(\alpha)} = 0$ per ogni radice $\alpha$, quindi il coniugio permuta le radici. Il campo $L$ è generato dalle radici, quindi il coniugio manda $L$ in $L$. È l'inverso di sé stesso, quindi manda $L$ su $L$, e la sua restrizione è un automorfismo di $L$ su $\mathbb{Q}$. Una radice è fissata esattamente quando è reale. Con esattamente due radici non reali, $c$ le scambia e fissa le altre.
:::

::: lean prop:quin-conjugation
:::

## Un ciclo e una trasposizione

::: proposition prop:quin-cycle-transposition (Un $p$-ciclo e una trasposizione generano $S_p$)
Sia $p$ un primo. Un $p$-ciclo e una qualsiasi trasposizione generano $S_p$.
:::

::: proof
Sia $\sigma$ un $p$-ciclo e $\tau = (a\ b)$ una trasposizione. Le potenze di $\sigma$ agiscono transitivamente su $\{1, \dots, p\}$, quindi $\sigma^k(a) = b$ per un certo $k$ con $0 < k < p$. Poiché $p$ è primo, $\sigma^k$ ha ordine $p$, quindi è di nuovo un $p$-ciclo. Genera lo stesso gruppo ciclico di $\sigma$, quindi $\sigma$ e $\tau$ generano lo stesso gruppo di $\sigma^k$ e $\tau$. Numeriamo di nuovo i punti in modo che $\sigma^k = (1\ 2\ \dots\ p)$, con $a = 1$ e $b = 2$. Coniugando si ottiene $\sigma^{kj}(1\ 2)\sigma^{-kj} = (1 + j\ \ 2 + j)$ (@eq:alt-relabel). Quindi il gruppo contiene tutte le trasposizioni adiacenti $(1\ 2), (2\ 3), \dots, (p - 1\ \ p)$, e queste generano $S_p$ (@prop:alt-transpositions-generate).
:::

::: lean prop:quin-cycle-transposition
:::

È essenziale che $p$ sia primo. In $S_4$ il 4-ciclo $(1\ 2\ 3\ 4)$ e la trasposizione $(1\ 3)$ generano il gruppo diedro di ordine 8, le simmetrie di un quadrato con vertici $1, 2, 3, 4$ (@exr:quin-s4-not-generated). La @fig:quin-generate mostra la dimostrazione per $p = 5$.

::: figure fig:quin-generate {fig=a5-quin-generate width=0.95}
Generare $S_5$. A sinistra: il 5-ciclo $\sigma = (1\ 2\ 3\ 4\ 5)$ ruota il pentagono, e $\tau = (1\ 2)$ scambia due vicini. A destra: le coniugate $\sigma^j\tau\sigma^{-j}$ per $j = 0, 1, 2, 3$ sono le quattro trasposizioni adiacenti $(1\ 2)$, $(2\ 3)$, $(3\ 4)$ e $(4\ 5)$, che generano $S_5$.
:::

Un computer trova l'ordine del gruppo generato da date permutazioni con l'algoritmo di Schreier-Sims di A3. Il pacchetto lo mette a disposizione.

::: algorithm alg:quin-generate (L'ordine di un gruppo di permutazioni)
1. leggi i generatori dalla notazione a cicli
2. costruisci una catena di stabilizzatori con l'algoritmo di Schreier-Sims
3. restituisci il prodotto delle dimensioni delle orbite lungo la catena
:::

```go file=examples/A5/quintic/quintic.go region=generate
ps := make([]perm.Perm, len(gens))
for i, g := range gens {
    ps[i] = perm.MustParse(g, n)
}
return schreiersims.New(n, ps).Order() // the product of the orbit sizes
```

Il programma conferma che $(1\ 2\ 3\ 4\ 5)$ e ciascuna delle dieci trasposizioni di $S_5$ generano un gruppo di ordine 120, e che $(1\ 2\ 3\ 4)$ e $(1\ 3)$ generano un gruppo di ordine 8.

## Il gruppo è $S_5$

::: theorem thm:quin-example (Il gruppo di Galois di x⁵ − 4x + 2)
Il gruppo di Galois di $f = x^5 - 4x + 2$ su $\mathbb{Q}$ è $S_5$, che agisce sulle cinque radici con tutte le permutazioni. Quindi $f$ non è risolubile per radicali su $\mathbb{Q}$.
:::

::: proof
Sia $G = \operatorname{Gal}(L/\mathbb{Q})$, visto come gruppo di permutazioni delle cinque radici. Poiché $f$ è irriducibile di grado 5, 5 divide $\lvert G\rvert$ (@prop:ftgt-transitive). Per il teorema di Cauchy (@thm:act-cauchy), $G$ ha un elemento di ordine 5. In $S_5$ un elemento di ordine 5 è un 5-ciclo, poiché il minimo comune multiplo delle sue lunghezze di ciclo è 5. Per la @prop:quin-real-roots, $f$ ha esattamente due radici non reali, quindi per la @prop:quin-conjugation, $G$ contiene una trasposizione. Per la @prop:quin-cycle-transposition, $G = S_5$. Poiché $S_5$ non è risolubile (@thm:solv-sn), $f$ non è risolubile per radicali per il criterio di Galois (@thm:kumm-criterion).
:::

::: lean thm:quin-example
:::

Quindi $[L : \mathbb{Q}] = 120$. Il campo $\mathbb{Q}(\alpha_1)$ di una radice ha grado 5, e $L$ è molto più grande. Ogni elemento di $L$ è un polinomio nelle radici, e nessuna torre radicale su $\mathbb{Q}$ contiene $\alpha_1$. Un'estensione radicale contenente $\alpha_1$ sarebbe contenuta in un'estensione radicale di Galois (@prop:kumm-radical-galois-closure), che contiene ogni radice di $f$ e quindi $L$.

::: pitfall pit:quin-one-real-root (Una sola radice reale non basta)
Il ragionamento richiede esattamente due radici non reali. Il polinomio di quinto grado $x^5 - x - 1$ ha una radice reale e due coppie coniugate, quindi il coniugio è un prodotto di due trasposizioni. Il suo gruppo è comunque $S_5$, ma la dimostrazione richiede un altro strumento, la riduzione modulo un primo (@thm:cgal-dedekind, @exr:quin-x5-x-1).
:::

::: check chk:quin-example
1. Dimostra che $x^5 - 6x + 3$ è irriducibile su $\mathbb{Q}$.
2. Trova i segni di $x^5 - 6x + 3$ in $-2, -1, 0, 1, 2$. Quante radici reali ha?
3. Perché un elemento di ordine 5 in $S_5$ è un 5-ciclo?
:::
