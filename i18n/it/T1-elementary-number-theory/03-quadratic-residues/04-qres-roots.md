---
title: Calcolo delle radici quadrate modulo p
source: content/T1-elementary-number-theory/03-quadratic-residues/04-qres-roots.md
source_hash: "e160a210"
translator: agent
reviewed_by: ""
---

Il criterio di Eulero ci dice che $x^2 \equiv a \pmod p$ ha una soluzione, ma non quale sia. Provare $x = 1, 2, \dots$ richiede fino a $p/2$ passi, impraticabile per un primo di 100 cifre. Questa sezione trova la radice con circa $(\log_2 p)^2$ moltiplicazioni.

## Primi 3 modulo 4

Per metà dei primi basta una sola potenza.

::: proposition prop:qres-root-3-mod-4 (Radici modulo p = 3 mod 4)
Sia $p \equiv 3 \pmod 4$ un primo e $a$ un residuo quadratico modulo $p$. Allora $x = a^{(p+1)/4}$ soddisfa $x^2 \equiv a \pmod p$.
:::

::: proof
L'esponente $(p + 1)/4$ è un intero. Per il criterio di Eulero, $x^2 = a^{(p+1)/2} = a \cdot a^{(p-1)/2} \equiv a \cdot 1$.
:::

Modulo 23, $2$ è un residuo, poiché $23 \equiv 7 \pmod 8$. Allora $x = 2^6 = 64 \equiv 18$, e $18^2 = 324 = 14 \cdot 23 + 2$. L'altra radice è $-18 \equiv 5$.

Per $p \equiv 1 \pmod 4$ l'esponente $(p + 1)/4$ non è un intero e non si conosce una singola potenza di $a$ che funzioni per tutti questi $p$. L'ostacolo è il fattore 2 in $p - 1$. Scrivi
$$
p - 1 = 2^s q \quad \text{con } q \text{ dispari}.
$$
Allora $p \equiv 3 \pmod 4$ corrisponde al caso $s = 1$. Più $s$ è grande, più lavoro è necessario.

## L'algoritmo di Tonelli-Shanks

L'idea è partire da un'approssimazione $x$ il cui quadrato è $a$ volte un errore $t$, e ridurre l'errore. Prendi $x = a^{(q+1)/2}$ e $t = a^q$. Allora $x^2 = a^{q+1} = a t$. L'errore $t$ è legato alle potenze di 2: $t^{2^{s-1}} = a^{(p-1)/2} \equiv 1$, quindi l'ordine di $t$ è una potenza di 2. Se $t \equiv 1$, allora $x$ è una radice. Altrimenti moltiplichiamo $x$ per un elemento invertibile $b$ e $t$ per $b^2$. Così si mantiene $x^2 \equiv a t$, e con una buona scelta di $b$ l'ordine di $t$ cala. Gli elementi invertibili $b$ provengono da un non residuo quadratico $z$. Questo metodo è l'**algoritmo di Tonelli-Shanks**.

::: algorithm alg:qres-sqrt (Tonelli-Shanks)
1. dati un primo dispari $p$, un residuo $a$, un non residuo $z$, e $p - 1 = 2^s q$ con $q$ dispari
2. poni $m = s$, $c = z^q$, $t = a^q$ e $x = a^{(q+1)/2}$, tutti modulo $p$
3. finché $t \not\equiv 1$
4. | trova il più piccolo $i \geq 1$ con $t^{2^i} \equiv 1$, elevando più volte $t$ al quadrato
5. | poni $b = c^{2^{m-i-1}}$
6. | sostituisci $x$ con $x b$, $c$ con $b^2$, $t$ con $t b^2$ e $m$ con $i$
7. restituisci $x$
:::

::: theorem thm:qres-tonelli-shanks (L'algoritmo di Tonelli-Shanks è corretto)
Sia $p$ un primo dispari con $p - 1 = 2^s q$, $q$ dispari, sia $a$ un residuo e $z$ un non residuo modulo $p$. Allora l'@alg:qres-sqrt si ferma dopo al più $s - 1$ giri del ciclo e restituisce $x$ con $x^2 \equiv a \pmod p$. Usa al più $s^2 + 6 \log_2 p$ moltiplicazioni modulo $p$.
:::

::: proof
Mostriamo che all'inizio di ogni giro valgono tre fatti: (a) $x^2 \equiv a t$; (b) $c$ ha ordine $2^m$; (c) l'ordine di $t$ divide $2^{m-1}$.

All'inizio, il fatto (a) è stato dimostrato sopra. Per (b), $c^{2^{s-1}} = z^{(p-1)/2} \equiv -1$ per il criterio di Eulero, e $c^{2^s} = z^{p-1} \equiv 1$, quindi $c$ ha ordine esattamente $2^s$. Per (c), $t^{2^{s-1}} = a^{(p-1)/2} \equiv 1$.

Ora considera un giro con $t \not\equiv 1$. Per (c), $t$ ha ordine $2^i$ con $1 \leq i \leq m - 1$, quindi il passo 4 trova questo $i$, e $m - i - 1 \geq 0$. Per (b) e la @prop:ord-order-of-power, $b$ ha ordine $2^{i+1}$, quindi il nuovo $c = b^2$ ha ordine $2^i$, che è (b) per il nuovo $m = i$. Inoltre (a) vale di nuovo, poiché $(x b)^2 = x^2 b^2 \equiv a \cdot t b^2$. Per (c), gli elementi invertibili $t^{2^{i-1}}$ e $(b^2)^{2^{i-1}}$ hanno tutti e due ordine 2, quindi tutti e due sono $\equiv -1$, poiché $-1$ è l'unica radice di $x^2 \equiv 1$ diversa da 1. Quindi $(t b^2)^{2^{i-1}} \equiv (-1)(-1) = 1$, e l'ordine del nuovo $t$ divide $2^{i-1}$.

Il valore di $m$ cala di almeno 1 a ogni giro, partendo da $s$ all'inizio. Un giro richiede $m \geq 2$, quindi ci sono al più $s - 1$ giri, e quando il ciclo si ferma, $t \equiv 1$ e da (a) si ha $x^2 \equiv a$. Un giro costa $i$ elevamenti al quadrato nel passo 4, $m - i - 1$ nel passo 5 e tre prodotti, in tutto $m + 2$. I valori di $m$ nei giri sono numeri distinti da $s$ a 2, quindi i giri costano al più $\sum_{m=2}^{s} (m + 2) = (s - 1)(s + 6)/2 \leq s^2$. Le tre potenze del passo 2 costano ognuna al più $2 \log_2 p$ prodotti, con elevamento al quadrato ripetuto.
:::

::: example ex:qres-tonelli-41 (Una radice quadrata di 5 modulo 41)
Qui $p - 1 = 40 = 2^3 \cdot 5$, quindi $s = 3$ e $q = 5$. Il più piccolo non residuo è $z = 3$, poiché $3^{20} = (3^4)^5 \equiv (-1)^5$. Si parte con $c = 3^5 = 243 \equiv 38$, $t = 5^5 \equiv 9$ e $x = 5^3 = 125 \equiv 2$. Infatti $x^2 = 4 \equiv 5 \cdot 9 = 45$. I giri sono nella @fig:qres-tonelli. Nel giro 1, $t = 9$ ha ordine 4, quindi $i = 2$, $b = c = 38$, e $x = 2 \cdot 38 \equiv 35$, $c = 38^2 \equiv 9$, $t = 9 \cdot 9 \equiv 40$. Nel giro 2, $t \equiv -1$ ha ordine 2, quindi $i = 1$, $b = c = 9$, $x = 35 \cdot 9 = 315 \equiv 28$ e $t = 40 \cdot 81 \equiv 1$. Quindi $x = 28$, e infatti $28^2 = 784 = 19 \cdot 41 + 5$.
:::

::: figure fig:qres-tonelli {fig=t1-qres-tonelli width=0.95}
I giri dell'algoritmo di Tonelli-Shanks per $x^2 \equiv 5 \pmod{41}$. Ogni giro moltiplica $x$ per $b$ e $t$ per $b^2$, e l'ordine dell'errore $t$ cala da 4 a 2 a 1.
:::

Il pacchetto `qres` implementa l'algoritmo, con la scorciatoia della @prop:qres-root-3-mod-4 per $p \equiv 3 \pmod 4$ e il non residuo più piccolo come $z$. I test verificano la radice per ogni residuo modulo ogni primo inferiore a 2000.

```go file=examples/T1/qres/qres.go region=sqrt
    if p%4 == 3 {
        return modarith.PowMod(a, (p+1)/4, p), true
    }
    q, m := p-1, 0
    for q%2 == 0 {
        q /= 2
        m++ // p - 1 = 2^m q with q odd
    }
    c := modarith.PowMod(LeastNonresidue(p), q, p) // order 2^m
    t := modarith.PowMod(a, q, p)                  // the error
    x := modarith.PowMod(a, (q+1)/2, p)            // x^2 ≡ a t
    for t != 1 {
        i, u := 0, t
        for u != 1 {
            u = modarith.MulMod(u, u, p)
            i++ // t has order 2^i, and i < m
        }
        b := c
        for j := 0; j < m-i-1; j++ {
            b = modarith.MulMod(b, b, p) // b has order 2^(i+1)
        }
        x = modarith.MulMod(x, b, p)
        c = modarith.MulMod(b, b, p) // order 2^i
        t = modarith.MulMod(t, c, p) // order below 2^i
        m = i
    }
    return x, true
```

## Il non residuo

L'algoritmo richiede un non residuo $z$. Metà degli elementi invertibili sono non residui, quindi un $z$ casuale lo è con probabilità $1/2$, e il criterio di Eulero lo verifica. In media due tentativi bastano. Ma a dicembre 2026 non esiste una dimostrazione pubblicata su una rivista di un metodo che trovi un non residuo in tempo polinomiale in $\log p$ per ogni primo e che non usi casualità. Un articolo non ancora pubblicato di OpenAI, datato 4 ottobre 2026, afferma l'esistenza di un simile metodo per la fattorizzazione dei polinomi modulo $p$ [@openai2026s]. Fornirebbe anche un non residuo: prendi una radice quadrata di $-1$, poi una radice quadrata di quella radice, e così via, finché non esiste più. Questo capitolo non usa l'articolo non ancora pubblicato. La ricerca $z = 2, 3, \dots$ si ferma sotto $\sqrt p + 1$ per la @prop:qres-least-nonresidue, il che è troppo lento per $p$ grandi. Se vale l'ipotesi di Riemann generalizzata, il non residuo più piccolo è inferiore a $2 (\ln p)^2$ [@bach1990], e la ricerca è veloce. Per $p \equiv 3$ o $5 \pmod 8$, $z = 2$ funziona, per il @thm:qres-supplements.

Michele Cipolla diede un altro metodo nel 1903. Scegli $t$ tale che $t^2 - a$ sia un non residuo, e calcola con coppie $u + v\omega$, dove $\omega^2 = t^2 - a$, come con i numeri complessi. Allora $(t + \omega)^{(p+1)/2} \equiv x$ è una radice di $a$. Il suo costo non cresce con $s$, ma richiede comunque un non residuo.

::: check chk:qres-roots
1. Trova una radice quadrata di 3 modulo 23 con la @prop:qres-root-3-mod-4.
2. Per $p = 17$, trova $s$ e $q$. Quanti giri può richiedere l'algoritmo di Tonelli-Shanks?
3. Perché l'algoritmo fallisce se $z$ è un residuo? Osserva l'ordine di $c$.
:::
