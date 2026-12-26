---
title: La chiusura algebrica di un campo finito
source: content/A5-galois-theory/12-infinite-galois/01-igal-closure-fp.md
source_hash: "aaf5638b"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha costruito un campo $\mathbb{F}_{p^n}$ per ogni $n$ e ne ha determinato i sottocampi. Questa sezione li raccoglie tutti in un unico campo, unione di una torre. I suoi automorfismi formano il primo gruppo di Galois infinito del capitolo.

## Una torre di campi finiti

Per il @thm:ffld-subfields, $\mathbb{F}_{p^m}$ è contenuto in $\mathbb{F}_{p^n}$ esattamente quando $m$ divide $n$. I numeri $1!, 2!, 3!, \dots$ dividono ciascuno il successivo, e ogni $d$ divide $n!$ appena $n \geq d$. Così una catena di campi di ordine $p^{n!}$ raggiunge ogni grado.

Sia $K_1 = \mathbb{F}_p$ e, per $n \geq 2$, sia $K_n$ un campo di spezzamento di $x^{p^{n!}} - x$ su $K_{n-1}$. Ogni elemento di $K_{n-1}$ soddisfa $a^{p^{(n-1)!}} = a$. Applicando questa uguaglianza $n$ volte si ottiene $a^{p^{n!}} = a$, quindi $K_{n-1}$ è formato dalle radici. Allora $K_n$ è generato su $\mathbb{F}_p$ dalle radici e, per il @thm:ffld-existence, $K_n$ ha esattamente $p^{n!}$ elementi.

I campi $K_1 \subseteq K_2 \subseteq \cdots$ formano una catena. La loro unione $\Omega$ è un campo: due elementi stanno in un comune $K_n$, e la loro somma, il loro prodotto e il loro quoziente si calcolano lì.

::: proposition prop:igal-closure-fp (La chiusura algebrica di un campo finito) {lean="none: the statement is about the union of a chosen tower of finite fields, which is left to a later pass"}
Sia $\Omega = \bigcup_n K_n$ come sopra.

1. Per ogni $d \geq 1$, $\Omega$ ha esattamente un sottocampo con $p^d$ elementi, l'insieme $\{a \in \Omega : a^{p^d} = a\}$. Chiamiamolo $\mathbb{F}_{p^d}$.
2. Ogni elemento di $\Omega$ sta in qualche $\mathbb{F}_{p^d}$, e $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^d}$ esattamente quando $m \mid d$.
3. Ogni polinomio di grado almeno 1 a coefficienti in $\Omega$ ha una radice in $\Omega$.
:::

::: proof
1. Prendiamo $n \geq d$, così che $d \mid n!$. Per il @thm:ffld-subfields, $K_n$ ha un sottocampo con $p^d$ elementi, cioè le radici di $x^{p^d} - x$ in $K_n$. Ogni elemento $a$ di un sottocampo con $p^d$ elementi soddisfa $a^{p^d} = a$, per il teorema di Lagrange nel suo gruppo moltiplicativo. Quel polinomio ha al più $p^d$ radici in $\Omega$, quindi ogni sottocampo di $\Omega$ con $p^d$ elementi è questo insieme di radici.

2. Un elemento di $\Omega$ sta in qualche $K_n = \mathbb{F}_{p^{n!}}$. Se $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^d}$, allora $m \mid d$ per il @thm:ffld-subfields. Se $m \mid d$, ogni radice di $x^{p^m} - x$ è una radice di $x^{p^d} - x$.

3. I coefficienti di $f$ stanno in qualche $K_n$. Sia $g$ un fattore irriducibile di $f$ su $K_n$, di grado $e$, e sia $\alpha$ una radice di $g$ in un'estensione di $K_n$. Allora $K_n(\alpha)$ ha $p^N$ elementi con $N = n!\,e$. Quindi è un campo di spezzamento di $x^{p^N} - x$ su $K_n$, per il ragionamento di sopra. Il sottocampo $\mathbb{F}_{p^N}$ di $\Omega$ contiene $K_n$, poiché $n! \mid N$, ed è anch'esso un campo di spezzamento di questo polinomio. Per il @thm:splf-uniqueness esiste un isomorfismo $K_n(\alpha) \to \mathbb{F}_{p^N}$ che fissa $K_n$. L'isomorfismo manda $\alpha$ in una radice di $g$, e quindi di $f$, in $\Omega$.
:::

Il punto 3 dice che $\Omega$ è algebricamente chiuso, e ogni elemento di $\Omega$ è algebrico su $\mathbb{F}_p$. Un campo di questo tipo è una [[algebraic-closure|chiusura algebrica]] di $\mathbb{F}_p$, e due qualsiasi sono isomorfi su $\mathbb{F}_p$ (@thm:aclo-uniqueness). Qui ne abbiamo costruita una a mano, e d'ora in poi scriviamo $\overline{\mathbb{F}}_p$ per $\Omega$. La @fig:igal-opening disegna un pezzo finito del suo reticolo di sottocampi.

Un conteggio permette di verificare il punto 2. Sia $N_d$ il numero dei polinomi irriducibili monici di grado $d$ su $\mathbb{F}_p$. Per il @thm:ffld-factor-xq, $x^{p^n} - x$ è il prodotto di quelli con $d \mid n$. Confrontando i gradi si ottiene
$$ \sum_{d \mid n} d\, N_d = p^n . $$
Per $p = 2$ i numeri $N_1, \dots, N_6$ sono $2, 1, 2, 3, 6, 9$. Per $n = 6$ la somma è $1 \cdot 2 + 2 \cdot 1 + 3 \cdot 2 + 6 \cdot 9 = 64 = 2^6$. Ogni polinomio irriducibile di grado $d$ ha le sue $d$ radici in $\mathbb{F}_{p^d}$ e in nessun campo più piccolo. La funzione `CountIrreducible` calcola $N_d$ con l'inversione di Möbius, e il test lo confronta con un conteggio diretto.

```go file=examples/A5/profinite/profinite.go region=count
// Mobius returns the Mobius function of n >= 1.
func Mobius(n int) int {
    mu := 1
    for l := 2; l*l <= n; l++ {
        if n%l == 0 {
            n /= l
            if n%l == 0 {
                return 0
            }
            mu = -mu
        }
    }
    if n > 1 {
        mu = -mu
    }
    return mu
}

func ipow(b, e int) int {
    r := 1
    for ; e > 0; e-- {
        r *= b
    }
    return r
}

// CountIrreducible returns the number of monic irreducible polynomials of
// degree n over F_p, (1/n) sum over d | n of mu(d) p^(n/d).
func CountIrreducible(p, n int) int {
    s := 0
    for d := 1; d <= n; d++ {
        if n%d == 0 {
            s += Mobius(d) * ipow(p, n/d)
        }
    }
    return s / n
}

// BruteIrreducible counts the monic irreducible polynomials of degree n over
// F_p by striking out every product of two monic polynomials of lower degree.
// A monic polynomial of degree d is coded as the integer p^d + sum c_i p^i.
func BruteIrreducible(p, n int) int {
    reducible := map[int]bool{}
    for d := 1; 2*d <= n; d++ {
        for f := ipow(p, d); f < 2*ipow(p, d) && f < ipow(p, d+1); f++ {
            for g := ipow(p, n-d); g < ipow(p, n-d+1); g++ {
                if g/ipow(p, n-d) != 1 {
                    continue
                }
                reducible[code(mul(poly(f, p), poly(g, p), p), p)] = true
            }
        }
    }
    return ipow(p, n) - len(reducible)
}

// poly decodes an integer into its coefficients, the constant term first.
func poly(c, p int) []int {
    var f []int
    for ; c > 0; c /= p {
        f = append(f, c%p)
    }
    return f
}

func code(f []int, p int) int {
    c := 0
    for i := len(f) - 1; i >= 0; i-- {
        c = c*p + f[i]
    }
    return c
}
```

## Automorfismi come famiglie compatibili

Sia $G = \operatorname{Aut}(\overline{\mathbb{F}}_p/\mathbb{F}_p)$. L'applicazione di Frobenius $\operatorname{Fr}(a) = a^p$ è un automorfismo di $\overline{\mathbb{F}}_p$. È iniettiva e, per il @thm:ffld-galois-cyclic, manda ogni $\mathbb{F}_{p^n}$ su sé stesso, quindi è suriettiva. Ogni $\sigma \in G$ manda le radici di $x^{p^n} - x$ in radici, quindi manda $\mathbb{F}_{p^n}$ su sé stesso. Per il @thm:ffld-galois-cyclic, la restrizione di $\sigma$ a $\mathbb{F}_{p^n}$ è $\operatorname{Fr}^{a}$ per esattamente un $a \in \mathbb{Z}/n$. Chiamiamolo $a_n(\sigma)$.

::: definition def:igal-zhat (Interi profiniti)
Una famiglia compatibile è una successione $(a_n)_{n \geq 1}$ con $a_n \in \mathbb{Z}/n$ e $a_n \equiv a_m \pmod m$ ogni volta che $m \mid n$. Gli **interi profiniti** $\widehat{\mathbb{Z}}$ sono le famiglie compatibili, sommate e moltiplicate livello per livello.
:::

::: lean def:igal-zhat
:::

L'intero $k$ dà la famiglia $(k \bmod n)_n$, e interi diversi danno famiglie diverse, quindi $\mathbb{Z} \subseteq \widehat{\mathbb{Z}}$. La @sec:igal-limits mostra che $\widehat{\mathbb{Z}}$ ha molti più elementi.

::: theorem thm:igal-galois-fp (Il gruppo di Galois della chiusura algebrica di un campo finito) {lean="none: Mathlib has no isomorphism from the Galois group of the algebraic closure of a finite field to the profinite integers"}
L'applicazione $\sigma \mapsto (a_n(\sigma))_{n \geq 1}$ è un isomorfismo di gruppi
$$ \operatorname{Aut}(\overline{\mathbb{F}}_p/\mathbb{F}_p) \to \widehat{\mathbb{Z}} , $$
dove a destra l'operazione è l'addizione. L'isomorfismo manda $\operatorname{Fr}^k$ nella famiglia dell'intero $k$.
:::

::: proof
Compatibilità: sia $m \mid n$, quindi $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^n}$. Su $\mathbb{F}_{p^m}$ l'applicazione $\operatorname{Fr}^m$ è l'identità, quindi $\operatorname{Fr}^{a_n}$ si restringe a $\operatorname{Fr}^{a_n \bmod m}$. Così $a_m = a_n \bmod m$.

Omomorfismo: su $\mathbb{F}_{p^n}$, $\sigma\tau$ è $\operatorname{Fr}^{a_n(\sigma)}\operatorname{Fr}^{a_n(\tau)} = \operatorname{Fr}^{a_n(\sigma) + a_n(\tau)}$. Iniettività: se tutti gli $a_n(\sigma)$ sono 0, allora $\sigma$ fissa ogni $\mathbb{F}_{p^n}$, e questi coprono $\overline{\mathbb{F}}_p$.

Suriettività: sia $(a_n)$ compatibile. Per $x \in \mathbb{F}_{p^n}$ poniamo $\sigma(x) = \operatorname{Fr}^{a_n}(x)$. Se inoltre $x \in \mathbb{F}_{p^{n'}}$, allora entrambi i valori coincidono con $\operatorname{Fr}^{a_{nn'}}(x)$, poiché $a_{nn'} \equiv a_n \pmod n$ e $\operatorname{Fr}^n$ fissa $\mathbb{F}_{p^n}$. Quindi $\sigma$ è ben definita. Due elementi qualsiasi stanno in un comune $\mathbb{F}_{p^n}$, dove $\sigma$ è un automorfismo di campo. Quindi $\sigma$ è un omomorfismo, e la famiglia $(-a_n)$ dà la sua inversa.

Infine $\operatorname{Fr}^k$ è $\operatorname{Fr}^{k \bmod n}$ su $\mathbb{F}_{p^n}$.
:::

Così $\operatorname{Aut}(\overline{\mathbb{F}}_p/\mathbb{F}_p) \cong \widehat{\mathbb{Z}}$, con il Frobenius come famiglia $(1, 1, 1, \dots)$. Nel Capitolo 5 ogni automorfismo di $\mathbb{F}_{p^n}$ era una potenza del Frobenius. Sulla torre intera questo non vale più.

```go file=examples/A5/profinite/profinite.go region=compat
// A Family gives one residue a(n) in 0..n-1 for each level n >= 1.
type Family func(n int) int

// Compatible reports whether a(n) = a(m) mod m for all m | n <= N, the
// condition for the levels 1..N of a family to come from the inverse limit.
func Compatible(a Family, N int) bool {
    for n := 1; n <= N; n++ {
        for m := 1; m <= n; m++ {
            if n%m == 0 && Mod(a(n), m) != a(m) {
                return false
            }
        }
    }
    return true
}

// Power returns the family of the integer k, the residues k mod n. It is the
// family of the k-th power of the Frobenius in the Galois group of the
// algebraic closure of F_p.
func Power(k int) Family {
    return func(n int) int { return Mod(k, n) }
}

// TwoPart splits n = 2^e m with m odd, and returns 2^e and m.
func TwoPart(n int) (int, int) {
    t := 1
    for n%2 == 0 {
        n /= 2
        t *= 2
    }
    return t, n
}

// CRT returns the x in 0..m1*m2-1 with x = r1 mod m1 and x = r2 mod m2,
// for coprime m1 and m2.
func CRT(r1, m1, r2, m2 int) int {
    for x := Mod(r1, m1); x < m1*m2; x += m1 {
        if Mod(x, m2) == Mod(r2, m2) {
            return x
        }
    }
    panic("profinite: moduli not coprime")
}

// Odd is the family e with e(n) = 0 modulo the 2-part of n and e(n) = 1
// modulo the odd part. It is compatible, and it is not the family of any
// integer k: k would be divisible by every power of 2 and also 1 mod 3.
func Odd(n int) int {
    t, m := TwoPart(n)
    return CRT(0, t, 1, m)
}
```

::: example ex:igal-not-power (Un automorfismo che non è una potenza del Frobenius)
Scriviamo $n = 2^j m$ con $m$ dispari. Per il teorema cinese dei resti (@cor:rcrt-f1) esiste un unico $e_n \in \mathbb{Z}/n$ con
$$ e_n \equiv 0 \pmod{2^j}, \qquad e_n \equiv 1 \pmod m . $$
Per $n = 1, \dots, 12$ i valori sono $0, 0, 1, 0, 1, 4, 1, 0, 1, 6, 1, 4$. Per esempio $e_{12} = 4$, poiché $4 \equiv 0 \pmod 4$ e $4 \equiv 1 \pmod 3$.

La famiglia è compatibile. Se $m' \mid n$, allora la potenza di 2 contenuta in $m'$ divide $2^j$ e la sua parte dispari divide $m$, quindi $e_n$ si riduce a $e_{m'}$. Per esempio $e_{12} = 4$ si riduce a $e_6 = 4$, $e_4 = 0$ ed $e_3 = 1$.

Non è la famiglia di un intero $k$. Un intero $k$ con questa famiglia sarebbe divisibile per $2^j$ per ogni $j$, quindi $k = 0$, e inoltre $k \equiv 1 \pmod 3$. Sia $\sigma_e$ l'automorfismo con famiglia $e$ (@thm:igal-galois-fp). $\sigma_e$ è l'identità su ogni $\mathbb{F}_{p^{2^j}}$, ed è $\operatorname{Fr}$ su ogni $\mathbb{F}_{p^m}$ con $m$ dispari.
:::

Su un numero finito di livelli $\sigma_e$ coincide con una potenza del Frobenius. La potenza $k$ deve soddisfare $k \equiv e_n \pmod n$ a ogni livello $n$ scelto, e il teorema cinese dei resti la trova. Ai livelli 4 e 3 il più piccolo $k$ possibile è 4. Ai livelli 4, 3 e 5 è 16, e a 16, 9, 5 e 7 è 4096. A tutti i livelli da 1 a 15 insieme è 135136, unico modulo il loro minimo comune multiplo 360360. Ogni nuova potenza di 2 costringe $k$ a crescere, quindi nessun singolo $k$ serve per tutti i livelli (@fig:igal-match).

::: figure fig:igal-match {fig=a5-igal-match width=0.95}
Gli interi $k$ da 0 a 80 che coincidono con la famiglia $e$ dell'@ex:igal-not-power a un livello: $k \equiv 0 \pmod 4$, $k \equiv 1 \pmod 3$ e $k \equiv 1 \pmod 5$. Le potenze $\operatorname{Fr}^k$ che coincidono con $\sigma_e$ su $\mathbb{F}_{p^4}$, $\mathbb{F}_{p^3}$ e $\mathbb{F}_{p^5}$ insieme sono quelle con $k = 16$ e $k = 16 + 60 = 76$, e così via.
:::

```go file=examples/A5/profinite/profinite.go region=match
// Match returns the least k >= 0 with k = a(n) mod n for each n in levels,
// and the lcm L of the levels: the integers that agree with a on the levels
// are the k + jL. A power of the Frobenius agrees with a on any finite set
// of levels, and this is why the powers are dense.
func Match(a Family, levels []int) (int, int) {
    k, L := 0, 1
    for _, n := range levels {
        g := Gcd(L, n)
        l := L / g * n
        x := k
        for Mod(x, n) != a(n) {
            x += L
            if x >= l {
                panic("profinite: levels not compatible")
            }
        }
        k, L = x, l
    }
    return k, L
}
```

::: check chk:igal-closure-fp
1. Quali tra $\mathbb{F}_{p^4}$, $\mathbb{F}_{p^6}$ e $\mathbb{F}_{p^{9}}$ sono contenuti in $\mathbb{F}_{p^{12}}$? Quale sottocampo di $\overline{\mathbb{F}}_p$ è il più piccolo che contiene sia $\mathbb{F}_{p^4}$ sia $\mathbb{F}_{p^6}$?
2. Trova $e_{20}$ ed $e_{24}$ per la famiglia $e$ dell'@ex:igal-not-power, e verifica che entrambi si riducano a $e_4$.
3. Qual è la famiglia di $\operatorname{Fr}^{-1}$? Scrivi i suoi termini per $n = 1, \dots, 6$.
:::
