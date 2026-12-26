---
title: Riduzione modulo p
source: content/A5-galois-theory/10-computing-galois-groups/04-cgal-reduction.md
source_hash: "413390da"
translator: agent
reviewed_by: ""
---

Le risolventi bastano per i gradi 3 e 4, ma dal grado 5 in poi diventano rapidamente grandi. Una fonte di informazione più economica è la scomposizione di $f$ modulo primi. Su $\mathbb{F}_p$ il gruppo di Galois è ciclico, generato dall'applicazione di Frobenius $a \mapsto a^p$ (@thm:ffld-galois-cyclic). Dedekind notò che questa applicazione lascia una traccia nel gruppo su $\mathbb{Q}$.

Prendiamo $f = x^3 - 2$. Modulo 31 ha le tre radici 4, 7 e 20, poiché per esempio $4^3 = 64 \equiv 2$. Modulo 5 è $(x - 3)(x^2 + 3x + 4)$, e modulo 7 è irriducibile, poiché i cubi modulo 7 sono $0$ e $\pm 1$. In ogni caso l'applicazione di Frobenius permuta le radici di $\bar f$ in un campo di spezzamento su $\mathbb{F}_p$. Per la @prop:ffld-conjugates, le radici di un fattore irriducibile di grado $d$ formano un ciclo di lunghezza $d$. Quindi i tre casi danno l'identità, una trasposizione e un 3-ciclo (@fig:cgal-frobenius). Tutti e tre i tipi di ciclo si realizzano in $S_3$, il gruppo di $x^3 - 2$.

::: figure fig:cgal-frobenius {fig=a5-cgal-frobenius width=0.95}
Il polinomio di terzo grado $x^3 - 2$ modulo 31, 5 e 7, con l'azione di $a \mapsto a^p$ sulle tre radici di $\bar f$. Tre fattori lineari danno l'identità. Un fattore lineare moltiplicato per un polinomio irriducibile di secondo grado dà una trasposizione. Un polinomio irriducibile di terzo grado dà un 3-ciclo.
:::

## Teorema di Dedekind

Il tipo di ciclo di una permutazione è l'elenco delle lunghezze dei suoi cicli (@def:alt-cycle-type). Scriviamo i gradi dei fattori di $\bar f$ in ordine crescente. Questo elenco è lo *schema* di $f$ modulo $p$. Il calcolo qui sopra dice che è il tipo di ciclo della permutazione di Frobenius delle radici di $\bar f$, elencato in ordine crescente. Il **teorema di Dedekind sulla riduzione modulo p** afferma che questo tipo di ciclo si realizza nel gruppo di $f$.

::: theorem thm:cgal-dedekind (Teorema di Dedekind sulla riduzione modulo p) {lean="none: Dedekind's theorem on reduction modulo p is not in Mathlib, and its proof needs algebraic number theory beyond this volume"}
Sia $f \in \mathbb{Z}[x]$ monico e separabile di grado $n$, con gruppo $G \leq S_n$ su $\mathbb{Q}$, e sia $p$ un primo che non divide $\Delta(f)$. Allora $G$ contiene una permutazione il cui tipo di ciclo è lo schema di $f$ modulo $p$.
:::

::: proof
Siano $\alpha_1, \dots, \alpha_n$ le radici di $f$ nel suo campo di spezzamento $L$, numerate come nella @sec:cgal-discriminant. Siano $\beta_1, \dots, \beta_n$ le radici di $\bar f$ in un campo di spezzamento $F$ su $\mathbb{F}_p$. Il discriminante di $\bar f$ è $\Delta(f) \bmod p \neq 0$, poiché $\Delta$ è un polinomio nei coefficienti a coefficienti interi. Quindi i $\beta_i$ sono distinti, e $\beta_i^p = \beta_{\pi(i)}$ per una permutazione $\pi$ il cui tipo di ciclo è lo schema, come sopra.

*Due polinomi.* Siano $u_1, \dots, u_n$ variabili nuove, e poniamo
$$ \Theta = \prod_{\tau \in S_n} \Big(x - \sum_i u_i\alpha_{\tau(i)}\Big), \qquad \Psi = \prod_{\tau \in G} \Big(x - \sum_i u_i\alpha_{\tau(i)}\Big) . $$
I coefficienti di $\Theta$, come polinomio in $x$ e nelle $u_i$, sono polinomi simmetrici nelle $\alpha_i$ a coefficienti interi. Per il @thm:splf-symmetric-fundamental sull'anello $\mathbb{Z}$, sono allora polinomi a coefficienti interi nei polinomi simmetrici elementari delle $\alpha_i$. Questi sono i coefficienti di $f$ a meno di segno, quindi $\Theta \in \mathbb{Z}[u][x]$. Un elemento $\rho \in G$ applicato ai coefficienti di $\Psi$ manda il fattore di $\tau$ nel fattore di $\rho\tau$, quindi fissa $\Psi$. Quindi $\Psi \in \mathbb{Q}[u][x]$ per il @thm:ftgt-galois-equiv. Ora $\Psi$ è un fattore monico del polinomio monico $\Theta$, e $\mathbb{Z}[u]$ è un dominio a fattorizzazione unica (@cor:pring-z-ufd). Per il lemma di Gauss (@thm:pring-gauss-lemma) i contenuti si moltiplicano, e un fattore monico in $\mathbb{Q}(u)[x]$ di un polinomio monico di $\mathbb{Z}[u][x]$ appartiene a $\mathbb{Z}[u][x]$. Quindi $\Psi \in \mathbb{Z}[u][x]$.

*Riduzione.* Riduciamo i coefficienti modulo $p$. Gli stessi polinomi a coefficienti interi nei coefficienti di $\bar f$ danno
$$ \bar\Theta = \prod_{\tau \in S_n} \Big(x - \sum_i u_i\beta_{\tau(i)}\Big) , $$
un prodotto di $n!$ fattori lineari distinti in $F[u][x]$, poiché i $\beta_i$ sono distinti. Il polinomio monico $\bar\Psi$ divide $\bar\Theta$, quindi per la fattorizzazione unica in $F(u)[x]$ esiste un insieme $T \subseteq S_n$ con $\lvert T\rvert = \lvert G\rvert$ e
$$ \bar\Psi = \prod_{\tau \in T} \Big(x - \sum_i u_i\beta_{\tau(i)}\Big) . $$

*$T$ è una classe laterale di $G$.* Per $\sigma \in G$, sostituiamo ogni $u_i$ con $u_{\sigma(i)}$. Il fattore di $\tau$ in $\Psi$ diventa $x - \sum_j u_j\alpha_{\tau\sigma^{-1}(j)}$, il fattore di $\tau\sigma^{-1}$. Quindi $\Psi$ non cambia, e nemmeno $\bar\Psi$. In $\bar\Psi$ la stessa sostituzione manda il fattore di $\tau$ nel fattore di $\tau\sigma^{-1}$, quindi $T\sigma^{-1} = T$. Allora $T$ contiene $\tau_0 G$ per ogni $\tau_0 \in T$, e i due insiemi hanno la stessa cardinalità, quindi $T = \tau_0 G$.

*Frobenius.* L'elevamento dei coefficienti in $F$ alla potenza $p$ è un automorfismo di anello di $F[u][x]$ che fissa $\mathbb{F}_p[u][x]$. Fissa quindi $\bar\Psi$ e manda il fattore di $\tau$ in $x - \sum_i u_i\beta_{\tau(i)}^p$, il fattore di $\pi\tau$. Quindi $\pi T = T$, e $\pi\tau_0 = \tau_0\sigma$ per un certo $\sigma \in G$. Allora $\sigma = \tau_0^{-1}\pi\tau_0$ è coniugato a $\pi$, quindi ha lo stesso tipo di cicli (@thm:alt-conjugacy).
:::

La permutazione $\sigma$ dipende dalla scelta di $\tau_0$, ma la sua classe di coniugio in $G$ no. È la *classe di Frobenius* di $p$. Il teorema è un criterio a senso unico. Uno schema dimostra che $G$ contiene un dato tipo di ciclo, e nessun numero di primi dimostra che $G$ non lo contiene. Il teorema di Chebotarev nella @sec:cgal-chebotarev ne ricava un criterio statistico.

Per il polinomio ciclotomico $\Phi_n$ e un primo $q \nmid n$, il @thm:cycl-mod-q ha trovato lo schema $e, e, \dots, e$, dove $e$ è l'ordine di $q$ modulo $n$. Questo è il tipo di ciclo dell'automorfismo $\zeta \mapsto \zeta^q$ sulle radici di $\Phi_n$, che modulo $q$ diventa l'applicazione di Frobenius.

Una prima conseguenza mantiene una promessa di A4. Il polinomio $x^4 + 1$ è irriducibile su $\mathbb{Q}$, e la @prop:irrt-x4-plus-1 mostra a mano che è riducibile modulo ogni primo.

::: proposition prop:cgal-x4-plus-1 (Perché x⁴ + 1 è riducibile modulo ogni primo) {lean="none: the statement rests on Dedekind's theorem on reduction modulo p, which is not in Mathlib"}
Il gruppo di Galois di $x^4 + 1$ su $\mathbb{Q}$ è $V_4$, che non ha un 4-ciclo. Quindi $x^4 + 1$ è riducibile modulo ogni primo dispari $p$. Modulo 2 è $(x + 1)^4$.
:::

::: proof
Per l'@ex:cgal-quartic-groups il gruppo è $V_4$, e $\Delta = 256 = 2^8$. Per un primo dispari $p$, un $\bar f$ irriducibile darebbe lo schema $4$, e per il @thm:cgal-dedekind un 4-ciclo in $V_4$. Ma in $V_4$ non ce ne sono. Modulo 2, $(x + 1)^4 = x^4 + 1$ per l'applicazione di Frobenius.
:::

Lo stesso ragionamento funziona per ogni $f$ irriducibile di grado $n$ il cui gruppo non ha un $n$-ciclo. Un polinomio simile è irriducibile su $\mathbb{Q}$ e riducibile modulo ogni primo che non divide $\Delta(f)$. Tra i polinomi di quarto grado dell'@ex:cgal-quartic-groups, ciò vale per i gruppi $V_4$ e $A_4$.

## Calcolo dello schema

Lo schema si ricava con massimi comuni divisori. Per il @thm:ffld-factor-xq, $x^{p^d} - x$ è il prodotto dei polinomi irriducibili monici su $\mathbb{F}_p$ il cui grado divide $d$. Quindi $\gcd(\bar f, x^{p^d} - x)$ raccoglie i fattori di $\bar f$ il cui grado divide $d$. Se prima si sono tolti i fattori di grado minore di $d$, restano i fattori di grado esattamente $d$.

::: algorithm alg:cgal-patterns (Lo schema di f modulo p)
1. in input $f \in \mathbb{Z}[x]$ monico e un primo $p \nmid \Delta(f)$
2. $g \gets \bar f$, $h \gets x$, e $d \gets 1$
3. finché $2d \leq \deg g$:
4. $\quad h \gets h^p \bmod g$, così che $h = x^{p^d} \bmod g$
5. $\quad c \gets \gcd(g, h - x)$, e registra $\deg c / d$ copie di $d$
6. $\quad g \gets g/c$, $h \gets h \bmod g$, e $d \gets d + 1$
7. se $\deg g > 0$, registra $\deg g$
:::

L'ultimo passo è corretto perché un $g$ senza fattori di grado al più $\deg g / 2$ è irriducibile. La funzione `FactorDegrees` esegue il ciclo, e `Pattern` scrive il risultato come `1+2`.

```go file=examples/A5/galoisgroup/galoisgroup.go region=patterns
g := f.Reduce(p)
x := fpoly.X(p)
h := x // h = x^(p^d) mod g
var out []int
for d := 1; 2*d <= g.Deg(); d++ {
    h = fpoly.PowMod(h, p, g)
    c := fpoly.GCD(g, h.Sub(x)) // the product of the factors of degree d
    for k := 0; k < c.Deg()/d; k++ {
        out = append(out, d)
    }
    if c.Deg() > 0 {
        g, _ = g.DivMod(c)
        h = h.Mod(g)
    }
}
if g.Deg() > 0 {
    out = append(out, g.Deg()) // no factor of degree <= deg g / 2 is left
}
```

::: example ex:cgal-quintic-s5 (Un polinomio di quinto grado con gruppo S5)
Sia $f = x^5 - 4x + 2$. È irriducibile per il criterio di Eisenstein con $p = 2$, e $\Delta(f) = -212144 = -2^4 \cdot 13259$, con 13259 primo. Modulo 3, $f$ è $x^5 - x - 1$, che è irriducibile, quindi $G$ contiene un 5-ciclo. Modulo 7,
$$ f \equiv (x^2 - 3x - 1)(x^3 + 3x^2 + 3x - 2) , $$
entrambi irriducibili, quindi $G$ contiene un prodotto $\sigma$ di una trasposizione e di un 3-ciclo a essa disgiunto. Allora $\sigma^3$ è una trasposizione $(a\ b)$.

Un 5-ciclo e una trasposizione generano $S_5$. Una qualche potenza del 5-ciclo è un 5-ciclo che manda $a$ in $b$. Numeriamo di nuovo le radici in modo che questo ciclo sia $(1\ 2\ 3\ 4\ 5)$ e la trasposizione sia $(1\ 2)$. Coniugando $(1\ 2)$ per le potenze di $(1\ 2\ 3\ 4\ 5)$ si ottengono $(2\ 3)$, $(3\ 4)$ e $(4\ 5)$, e le trasposizioni adiacenti generano $S_5$ (@prop:alt-transpositions-generate). Quindi $G = S_5$.
:::

I primi primi che mostrano ciascun tipo di ciclo di $S_5$ per questo $f$ sono:

| schema | $1^5$ | $1^3\,2$ | $1\,2^2$ | $1^2\,3$ | $2\,3$ | $1\,4$ | $5$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| primo $p$ | 769 | 257 | 5 | 13 | 7 | 11 | 3 |

Qui $1^3\,2$ significa tre fattori lineari e uno di secondo grado. L'identità e le trasposizioni sono rare, e compaiono tardi. La @sec:cgal-chebotarev misura quanto sono rare.

::: check chk:cgal-reduction
1. Scomponi $x^3 - 2$ modulo 11 e modulo 13, e indica le permutazioni di Frobenius.
2. Il polinomio di quarto grado $x^4 - 10x^2 + 1$ ha $\Delta = 2^{14} \cdot 3^2$ e gruppo $V_4$. Dimostra che è riducibile modulo ogni primo $p \geq 5$.
3. Il polinomio di quarto grado $x^4 + 5x + 5$ ha $\Delta = 5^3 \cdot 11^2$ e gruppo $C_4$. Quali schemi può avere modulo un primo $p \neq 5, 11$, e quali schemi di grado 4 non si realizzano mai?
:::
