---
title: Calcolo modulo n
source: content/T1-elementary-number-theory/01-integers-mod-n/07-zn-computing.md
source_hash: "fe915707"
translator: agent
reviewed_by: ""
---

I test di primalità e RSA nel Capitolo 11 operano con numeri di centinaia di cifre. Tre operazioni sostengono tutto quel lavoro: potenze, inversi e teorema cinese dei resti. Questa sezione dà un algoritmo per ognuna, ne conta i passi e mostra il codice Go del pacchetto `modarith`. Ogni prodotto di due residui modulo $n < 2^{64}$ viene calcolato in 128 bit da `MulMod`, così non c'è overflow.

## Potenze

Calcolare $a^e \bmod n$ si chiama **elevamento a potenza modulare**. F1 lo faceva con le cifre binarie di $e$ lette da destra (@alg:modpow). Qui le leggiamo da sinistra, che è la forma usata dalla maggior parte dei programmi. Scrivi $e = (d_{L-1} \dots d_1 d_0)_2$ con $d_{L-1} = 1$. Leggendo le cifre da sinistra ottieni i numeri $1, (d_{L-1} d_{L-2})_2, \dots$, e ognuno è il doppio del precedente più la nuova cifra. Quindi ogni nuova cifra costa un elevamento al quadrato, e un'altra moltiplicazione per $a$ quando la cifra è 1.

::: algorithm alg:zn-power-mod (Elevamento al quadrato ripetuto da sinistra)
1. dati $a$, $n \geq 2$ e $e = (d_{L-1} \dots d_0)_2 \geq 1$ con $d_{L-1} = 1$
2. poni $r = a \bmod n$
3. per $i = L - 2$ fino a 0, all'indietro
4. | sostituisci $r$ con $r^2 \bmod n$
5. | se $d_i = 1$, sostituisci $r$ con $ra \bmod n$
6. restituisci $r$, che è $a^e \bmod n$
:::

```go file=examples/T1/modarith/modarith.go region=powmod
    r := a // the power of a whose exponent is the first digit of e
    for i := bits.Len64(e) - 2; i >= 0; i-- {
        r = MulMod(r, r, n) // the exponent doubles
        if e>>uint(i)&1 == 1 {
            r = MulMod(r, a, n) // the exponent grows by 1
        }
    }
    return r
```

La @fig:zn-square-multiply segue l'algoritmo per $3^{45} \bmod 101$. In binario $45 = (101101)_2$, e l'esponente di $r$ attraversa $1, 2, 5, 11, 22, 45$.

::: figure fig:zn-square-multiply {fig=t1-zn-square-multiply width=0.95}
Elevamento al quadrato ripetuto per $3^{45} \bmod 101$. Ogni cifra binaria di $45 = (101101)_2$ dopo la prima costa un elevamento al quadrato (S), e una cifra 1 costa anche una moltiplicazione per 3 (M). Gli esponenti $1, 2, 5, 11, 22, 45$ danno le potenze $3, 9, 41, 94, 49, 32$ modulo 101: cinque elevamenti al quadrato e tre moltiplicazioni.
:::

::: proposition prop:zn-power-cost (Il costo dell'elevamento al quadrato ripetuto)
Sia $e \geq 1$ con $L$ cifre binarie, di cui $s$ uguali a 1. Allora l'@alg:zn-power-mod calcola $a^e \bmod n$ con $L - 1$ elevamenti al quadrato e $s - 1$ moltiplicazioni, quindi con al più $2 \log_2 e$ prodotti modulo $n$.
:::

::: proof
Sia $e_i = (d_{L-1} \dots d_i)_2$ il numero formato dalle prime $L - i$ cifre di $e$, quindi $e_{L-1} = 1$ e $e_{i} = 2 e_{i+1} + d_i$. Prima del passo relativo a $i$, $r = a^{e_{i+1}}$. Il passo porta $r = a^{2 e_{i+1}}$ e poi $a^{2 e_{i+1} + d_i} = a^{e_i}$. Così alla fine $r = a^{e_0} = a^e$. Ci sono $L - 1$ passi, ognuno con un elevamento al quadrato, e una moltiplicazione per ognuna delle $s - 1$ cifre 1 dopo la prima. Infine $L - 1 \leq \log_2 e$, poiché $2^{L-1} \leq e$, e $s \leq L$.
:::

Un intero con 600 cifre decimali ha circa 2000 cifre binarie, quindi una potenza con un esponente simile costa al più circa 4000 prodotti. L'elevamento al quadrato ripetuto non è sempre il metodo più breve. Calcola $x^{15}$ con sei prodotti, ma cinque bastano: $x^2$, $x^3 = x^2 x$, $x^6$, $x^{12}$ e $x^{15} = x^{12} x^3$. Trovare la catena di esponenti più breve è un problema difficile, ma il guadagno è piccolo, e i programmi usano l'elevamento al quadrato ripetuto.

## Inversi

Per la @prop:inverse-mod-n, l'algoritmo di Euclide esteso (@alg:extended-euclid) trova l'inverso di $a$ modulo $n$. Ci serve solo il coefficiente di $a$, quindi l'algoritmo tiene un coefficiente in meno.

::: algorithm alg:zn-inverse (Inverso modulo n)
1. dati $n \geq 2$ e $a$
2. poni $(r_0, s_0) = (n, 0)$ e $(r_1, s_1) = (a \bmod n, 1)$
3. finché $r_1 \neq 0$
4. | poni $q = \lfloor r_0 / r_1 \rfloor$
5. | sostituisci $(r_0, s_0, r_1, s_1)$ con $(r_1, s_1, r_0 - q r_1, s_0 - q s_1)$
6. se $r_0 > 1$, restituisci «nessun inverso», poiché $\gcd(a, n) = r_0$
7. restituisci $s_0 \bmod n$
:::

```go file=examples/T1/modarith/modarith.go region=inverse
    // At each step r0 ≡ s0·a and r1 ≡ s1·a (mod n).
    r0, r1 := int64(n), int64(a%n)
    s0, s1 := int64(0), int64(1)
    for r1 != 0 {
        q := r0 / r1
        r0, r1 = r1, r0-q*r1
        s0, s1 = s1, s0-q*s1
    }
    if r0 != 1 {
        return 0, false // r0 = gcd(a, n) > 1
    }
    if s0 < 0 {
        s0 += int64(n)
    }
    return uint64(s0), true
```

Le coppie mantengono $r_0 \equiv s_0 a$ e $r_1 \equiv s_1 a \pmod n$, quindi alla fine $1 \equiv s_0 a$. Per $a = 7$ e $n = 20$ i resti sono $20, 7, 6, 1, 0$ e i coefficienti $0, 1, -2, 3, -20$, quindi $7^{-1} \equiv 3$. Per la @prop:div-euclid-halving il ciclo esegue al più circa $2 \log_2 n$ iterazioni.

## Sistemi di congruenze

Per moduli coprimi $m_0, \dots, m_{k-1}$, il metodo di Garner costruisce la soluzione di $x \equiv a_i \pmod{m_i}$ una congruenza alla volta. Supponi che $x$ risolva le prime $i$ congruenze, modulo $M = m_0 \cdots m_{i-1}$. Ogni soluzione di queste è $x + vM$, e la congruenza successiva richiede $vM \equiv a_i - x \pmod{m_i}$. Quindi $v \equiv (a_i - x) M^{-1} \pmod{m_i}$, un inverso e un prodotto modulo il numero piccolo $m_i$.

::: algorithm alg:zn-crt (Metodo di Garner)
1. dati $m_0, \dots, m_{k-1} \geq 2$ coprimi e residui $a_0, \dots, a_{k-1}$
2. poni $x = a_0 \bmod m_0$ e $M = m_0$
3. per $i = 1$ fino a $k - 1$
4. | poni $v = (a_i - x) \cdot M^{-1} \bmod m_i$, usando l'@alg:zn-inverse
5. | sostituisci $x$ con $x + vM$, e $M$ con $M m_i$
6. restituisci $x$, la soluzione con $0 \leq x < M$
:::

```go file=examples/T1/modarith/modarith.go region=garner
    x, M := a[0]%m[0], m[0] // x solves the first i congruences, modulo M
    for i := 1; i < len(m); i++ {
        u, ok := Inverse(M%m[i], m[i])
        if !ok {
            return 0, false
        }
        d := (a[i]%m[i] + m[i] - x%m[i]) % m[i] // a[i] - x modulo m[i]
        v := MulMod(d, u, m[i])                 // the next mixed-radix digit
        x += v * M                              // now x ≡ a[i] (mod m[i]) too
        M *= m[i]
    }
    return x, true
```

Per il problema di Sunzi (@ex:pc-sunzi), $x \equiv 2$, $3$ e $2$ modulo 3, 5 e 7. Parti con $x = 2$, $M = 3$. Poi $v \equiv (3 - 2) \cdot 3^{-1} \equiv 2 \pmod 5$, quindi $x = 8$ e $M = 15$. Poi $v \equiv (2 - 8) \cdot 15^{-1} \equiv 1 \pmod 7$, quindi $x = 8 + 15 = 23$. I numeri $v$ sono le cifre di $x$ nella base mista $1, m_0, m_0 m_1, \dots$: qui $23 = 2 + 2 \cdot 3 + 1 \cdot 15$. Ogni inverso è calcolato modulo un $m_i$ piccolo, il che rende il metodo veloce quando i moduli entrano in una parola del processore.

::: check chk:zn-computing
1. Quante elevamenti al quadrato e moltiplicazioni esegue l'@alg:zn-power-mod per $e = 1000$?
2. Esegui l'@alg:zn-inverse per $a = 11$ e $n = 26$.
3. Risolvi $x \equiv 1 \pmod 4$, $x \equiv 2 \pmod 5$, $x \equiv 3 \pmod 9$ con il metodo di Garner.
:::
