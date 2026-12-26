---
title: Il lemma delle classi di Burnside
source: content/A8-representations-of-finite-groups/07-burnside-paqb/04-bpq-class-lemma.md
source_hash: "89acba75"
translator: agent
reviewed_by: ""
---

Il valore $\chi(g)$ è una somma di $\chi(1)$ radici dell'unità, quindi $|\chi(g)| \le \chi(1)$. Questa sezione mostra che una dimensione di classe coprima costringe il valore a uno dei due estremi: $\chi(g) = 0$ oppure $|\chi(g)| = \chi(1)$. La dimostrazione usa un fatto sulle medie di radici dell'unità. Dimostriamo questo fatto con somme su radici primitive, così non serve la teoria di Galois.

## Somme su radici primitive

Fissiamo $n \ge 1$ e sia $\zeta = e^{2\pi i/n}$. Le radici $n$-esime dell'unità sono $\zeta^j$ per $1 \le j \le n$. La radice $\zeta^j$ è [[primitive-root-of-unity|primitiva]] quando $j$ è coprimo con $n$. Allora le sue potenze danno tutte le radici $n$-esime dell'unità. Sia $s$ il numero di questi $j$, cioè $s$ è il valore della [[euler-phi|funzione di Eulero]] in $n$.

::: proposition prop:bpq-primitive-sums (Somme su radici primitive) {lean="none: the proof needs that a sum of roots of unity fixed by the Galois group of Q(zeta) is rational, which is long and left to a later pass"}
Per ogni intero $k$, la somma $r_n(k) = \sum_j \zeta^{jk}$ sugli $j$ con $1 \le j \le n$ coprimi con $n$ è un intero.
:::

::: proof
Procediamo per induzione su $n$. Per ogni $k$, la somma di $\zeta^{jk}$ su tutti i $j$ da $1$ a $n$ è $n$ quando $n \mid k$, e vale $0$ altrimenti, poiché è una somma geometrica di ragione $\zeta^k$. Sia $e = \gcd(j, n)$ e $d = n/e$. Allora $\zeta^j = \exp(2\pi i(j/e)/d)$ con $j/e$ coprimo con $d$, quindi $\zeta^j$ è una radice primitiva $d$-esima dell'unità. Questo $d$ è l'ordine di $\zeta^j$, quindi è unico. Così le radici $n$-esime dell'unità si suddividono nelle radici primitive $d$-esime dell'unità per i divisori $d$ di $n$, e
$$ \sum_{d \mid n} r_d(k) = \sum_{j=1}^n \zeta^{jk} \in \{0, n\} . $$
Ogni $r_d(k)$ con $d < n$ è un intero per induzione. Quindi $r_n(k)$ è un intero.
:::

Per $n = 4$ le radici primitive sono $\pm i$, e $r_4(k) = i^k + (-i)^k$ assume i valori $2, 0, -2, 0$. Per un primo $n = p$, la somma è $r_p(k) = -1$ quando $p \nmid k$, e $r_p(k) = p - 1$ altrimenti.

::: lemma lem:bpq-galois-average (I valori invariati sono razionali) {lean="none: the proof needs the action of a Galois group on the values of characters, which is long and left to a later pass"}
Sia $c(x)$ un polinomio a coefficienti razionali. Se $c(\zeta^j) = c(\zeta)$ per ogni $j$ coprimo con $n$, allora $c(\zeta)$ è razionale.
:::

::: proof
Scriviamo $c(x) = \sum_k c_kx^k$. Sommiamo gli $s$ numeri uguali $c(\zeta^j)$:
$$ s\,c(\zeta) = \sum_j \sum_k c_k\zeta^{jk} = \sum_k c_k\,r_n(k) . $$
Il secondo membro è razionale per la @prop:bpq-primitive-sums. Dividiamo per $s$.
:::

## Medie di radici dell'unità

Siano $\varepsilon_1, \dots, \varepsilon_d$ radici $n$-esime dell'unità, e sia $\alpha = (\varepsilon_1 + \dots + \varepsilon_d)/d$ la loro media. La disuguaglianza triangolare dà $|\alpha| \le 1$. Per $j$ coprimo con $n$ chiamiamo
$$ \alpha_j = \frac{\varepsilon_1^j + \dots + \varepsilon_d^j}{d} $$
una **compagna** di $\alpha$. Così $\alpha_1 = \alpha$, e ogni compagna è a sua volta una media di $d$ radici dell'unità.

::: lemma lem:bpq-average (Medie di radici dell'unità) {lean="none: the proof needs the action of a Galois group on the values of characters, which is long and left to a later pass"}
Sia $\alpha$ la media di $d$ radici $n$-esime dell'unità. Se tutte le compagne $\alpha_j$ di $\alpha$ sono interi algebrici, allora $\alpha = 0$ oppure $|\alpha| = 1$.
:::

::: proof
Scriviamo $\varepsilon_i = \zeta^{k_i}$ e $a(x) = (x^{k_1} + \dots + x^{k_d})/d$, così che $\alpha_j = a(\zeta^j)$. Siano $j_1, \dots, j_s$ gli interi $j$ da $1$ a $n$ coprimi con $n$, e sia
$$ P(x) = \prod_{t=1}^s (x - \alpha_{j_t}) . $$
A meno del segno, il coefficiente di $x^{s-m}$ è la funzione simmetrica elementare $e_m(\alpha_{j_1}, \dots, \alpha_{j_s}) = c_m(\zeta)$, con
$$ c_m(x) = e_m\bigl(a(x^{j_1}), \dots, a(x^{j_s})\bigr) . $$
Questo $c_m(x)$ è un polinomio a coefficienti razionali. Sia $i$ coprimo con $n$. Allora $c_m(\zeta^i) = e_m(a(\zeta^{ij_1}), \dots, a(\zeta^{ij_s}))$. La moltiplicazione per $i$ permuta i resti modulo $n$ coprimi con $n$, e $a(\zeta^{ij})$ dipende da $ij$ solo modulo $n$. Quindi i numeri $a(\zeta^{ij_t})$ sono i numeri $\alpha_{j_t}$ in un altro ordine. Poiché $e_m$ è simmetrica, $c_m(\zeta^i) = c_m(\zeta)$, e $c_m(\zeta)$ è razionale per il @lem:bpq-galois-average.

Inoltre $c_m(\zeta)$ è una somma di prodotti degli interi algebrici $\alpha_j$, quindi è un intero algebrico per il @thm:bpq-ring. Dunque è un intero per la @prop:bpq-rational, e $P(x)$ ha coefficienti interi. Scriviamo $P(x) = x^rQ(x)$ con $Q(0) \ne 0$. Allora $Q(0)$ è un intero non nullo, e
$$ |Q(0)| = \prod_{\alpha_j \ne 0} |\alpha_j| \le 1 . $$
Quindi $|Q(0)| = 1$, e ogni compagna non nulla ha valore assoluto $1$. Questo vale per $\alpha = \alpha_1$.
:::

Per $n = 5$ la media $\alpha = (1 + \zeta)/2$ ha $|\alpha| \approx 0.809$, che non è né $0$ né $1$. Quindi per il @lem:bpq-average almeno una compagna non è un intero algebrico. La @fig:bpq-average mostra le quattro compagne. Il loro prodotto $1/16$ è il termine noto di $P$, e non è un intero. La Sezione 7.8 mostra che nemmeno $\alpha$ è un intero algebrico.

::: figure fig:bpq-average {fig=a8-bpq-average width=0.85}
A sinistra: le radici quinte dell'unità sulla circonferenza goniometrica, e la media $\alpha = (1 + \zeta)/2$ con le sue quattro compagne $(1 + \zeta^j)/2$. I loro valori assoluti sono $0.809$ per $j = 1, 4$ e $0.309$ per $j = 2, 3$. A destra: questi valori come barre, con il prodotto $1/16$. Il polinomio $P(x) = x^4 - \frac{3}{2}x^3 + x^2 - \frac{1}{4}x + \frac{1}{16}$ non ha coefficienti interi.
:::

## Il lemma delle classi

::: theorem thm:bpq-class-lemma (Lemma delle classi di Burnside) {lean="none: the proof needs the action of a Galois group on the values of characters, which is long and left to a later pass"}
Sia $\chi \in \operatorname{Irr}(G)$, e sia $C$ una classe di $G$ con $\gcd(|C|, \chi(1)) = 1$. Allora per $g \in C$ vale $\chi(g) = 0$ oppure $|\chi(g)| = \chi(1)$.
:::

::: proof
Sia $\rho$ una rappresentazione di carattere $\chi$, sia $d = \chi(1)$, e scegliamo due interi $a, b$ con $a|C| + bd = 1$. Sia $n$ l'ordine di $g$. Per la @prop:chor-basic, punto 2, gli autovalori $\varepsilon_1, \dots, \varepsilon_d$ di $\rho(g)$ sono radici $n$-esime dell'unità, e $\alpha = \chi(g)/d$ è la loro media. Per $j$ coprimo con $n$, la matrice $\rho(g^j)$ ha autovalori $\varepsilon_i^j$, quindi la compagna $\alpha_j$ è $\chi(g^j)/d$.

Poiché $j$ è coprimo con $n$, $g$ è una potenza di $g^j$, e $\langle g^j \rangle = \langle g \rangle$. Quindi $g$ e $g^j$ commutano con gli stessi elementi e hanno lo stesso centralizzatore. Per la @prop:act-class-size, la classe $C_j$ di $g^j$ ha dimensione $|C|$. Quindi
$$ \alpha_j = \bigl(a|C| + bd\bigr)\frac{\chi(g^j)}{d} = a\,\omega_\chi(C_j) + b\,\chi(g^j) . $$
Questo è un intero algebrico per la @prop:bpq-central-integral, la @prop:bpq-character-values e il @thm:bpq-ring. Per il @lem:bpq-average, $\alpha = 0$ oppure $|\alpha| = 1$.
:::

Il secondo caso significa che $\rho(g)$ è uno scalare, per il punto 4 della @prop:chor-basic. In $A_5$, cinque caselle della tabella hanno un grado maggiore di $1$ e una dimensione di classe maggiore di $1$ che sono coprimi. La @fig:bpq-a5-check le mostra. Ognuna vale $0$. In $S_4$, la classe di $(1\ 2)(3\ 4)$ ha $3$ elementi, e $\chi_2$ di grado $2$ assume lì il valore $2$. Qui $\rho(g) = I$, perché $(1\ 2)(3\ 4)$ appartiene al nucleo $V_4$ di $\chi_2$.

::: figure fig:bpq-a5-check {fig=a8-bpq-a5-check width=0.95}
La tabella di $A_5$ con le dimensioni di classe $1, 15, 20, 12, 12$ sopra le colonne. Una casella è segnata quando il grado e la dimensione di classe sono coprimi ed entrambi sono maggiori di $1$. Le cinque caselle segnate sono il grado $3$ con la classe di dimensione $20$, due volte, il grado $4$ con la classe di dimensione $15$ e il grado $5$ con le due classi di dimensione $12$. Ogni casella segnata vale $0$.
:::

## Verifica con il calcolatore

Il pacchetto `examples/A8/algint` verifica entrambi i risultati sulle tabelle del Capitolo 4. Memorizza un valore come polinomio in $\zeta_m$, come nel Capitolo 3. Un valore $c(\zeta_m)$ è un intero algebrico quando il polinomio $\prod_j (x - c(\zeta_m^j))$ sugli $j$ coprimi con $m$ ha coefficienti interi, poiché $c(\zeta_m)$ è una delle sue radici.

::: algorithm alg:bpq-central-character (Caratteri centrali)
Ingressi: le classi di $G$ e una tabella $T$ con valori in $\mathbb{Q}(\zeta_m)$. Output: la tabella dei valori $\omega_\chi(C)$, oppure il primo valore che non funziona.

1. Per ogni riga $\chi$ e classe $C$ con $g \in C$, forma $w = |C|\chi(g)/\chi(1)$.
2. Se $w$ è razionale, verifica che sia un intero.
3. Altrimenti, forma il polinomio $\prod_j (x - c(\zeta_m^j))$ per $w = c(\zeta_m)$, e verifica che i suoi coefficienti siano interi.
:::

```go file=examples/A8/algint/algint.go region=central
omega := make([][]characters.Cyc, len(T))
for n, chi := range T {
    d, _ := chi[0].Rational()
    for k, v := range chi {
        r := new(big.Rat).Quo(big.NewRat(int64(cl.Size[k]), 1), d)
        w := v.Scale(r)
        ok, err := Integral(w)
        if err != nil {
            return nil, err
        }
        if !ok {
            return nil, fmt.Errorf("the value of row %d at class %d is not an algebraic integer", n, k)
        }
        omega[n] = append(omega[n], w)
    }
}
return omega, nil
```

Il controllo riesce per $S_4$, $A_5$, $S_5$ e $\mathrm{GL}_2(\mathbb{F}_3)$. Per $S_5$ ogni valore è un intero. Per $\mathrm{GL}_2(\mathbb{F}_3)$, i caratteri centrali dei due caratteri fedeli di grado $2$ assumono i valori $\pm 3i\sqrt 2$ sulle classi di elementi di ordine $8$, e questi sono radici di $x^2 + 18$.

::: algorithm alg:bpq-class-lemma (Caselle coprime)
Ingressi: le classi di $G$ e una tabella $T$. Output: le caselle $(\chi, C)$ con $\gcd(|C|, \chi(1)) = 1$, ciascuna segnata come $0$ oppure no, oppure la prima casella che non soddisfa il @thm:bpq-class-lemma.

1. Per ogni riga $\chi$ e classe $C$ con $\gcd(|C|, \chi(1)) = 1$, prendi $v = \chi(g)$ per $g \in C$.
2. Se $v = 0$, registra la casella come $0$. Se $v\bar v = \chi(1)^2$, registrala come piena. Altrimenti l'algoritmo fallisce.
:::

```go file=examples/A8/algint/algint.go region=class-lemma
var cells []Cell
for n, chi := range T {
    d, _ := chi[0].Rational()
    deg := d.Num().Int64()
    for k, v := range chi {
        if gcd(cl.Size[k], int(deg)) != 1 {
            continue
        }
        zero := characters.Equal(v, characters.Int(v.M, 0))
        full := characters.Equal(v.Mul(v.Conj()), characters.Int(v.M, deg*deg))
        if !zero && !full {
            return nil, fmt.Errorf("row %d, class %d: the value is not 0 and not of modulus %d", n, k, deg)
        }
        cells = append(cells, Cell{n, k, zero})
    }
}
return cells, nil
```

La classe di $1$ e i caratteri lineari danno caselle piene in ogni tabella. Senza di esse, $S_5$ ha quattro caselle, tutte $0$: il grado $4$ sugli $8$ elementi di tipo $2^2\,1$, e il grado $5$ sui $24$ elementi di ordine $5$. In $\mathrm{GL}_2(\mathbb{F}_3)$ i due caratteri di grado $3$ si annullano sulle due classi di dimensione $8$, degli elementi di ordini $3$ e $6$.

::: check chk:bpq-class-lemma
1. Calcola le compagne di $\alpha = (1 + i)/2$ per $n = 4$, e stabilisci se $\alpha$ è un intero algebrico.
2. In $S_4$, quali caselle hanno un grado maggiore di $1$ e una dimensione di classe maggiore di $1$ che sono coprimi? Quali valori contengono?
3. Sia $\chi(1) = 5$ e $|C| = 12$. Può valere $\chi(g) = 1$ per $g \in C$?
:::
