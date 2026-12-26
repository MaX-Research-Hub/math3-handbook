---
title: Calcolo con i resti
source: content/A4-rings/07-chinese-remainder-rings/05-rcrt-computing.md
source_hash: "8f384f14"
translator: agent
reviewed_by: ""
---

Un computer somma e moltiplica numeri di una sola parola di macchina in un solo passo. Gli interi più grandi richiedono molti passi. Il teorema fornisce un altro modo per calcolare con questi numeri. Scegliamo dei primi $p_1, \dots, p_k$, ciascuno di una sola parola, e poniamo $M = p_1 \cdots p_k$. Per il @cor:rcrt-f1,
$$ \mathbb{Z}/M \cong \mathbb{Z}/p_1 \times \dots \times \mathbb{Z}/p_k . $$
Una somma o un prodotto in $\mathbb{Z}/M$ diventa $k$ somme o prodotti di singole parole, uno per ogni primo. Non dipendono l'uno dall'altro, quindi possono essere eseguiti in parallelo. Alla fine, l'@alg:rcrt-integers ricostruisce il risultato modulo $M$.

## Un prodotto tramite quattro primi

Il metodo fornisce il risultato modulo $M$. Se sappiamo che il risultato vero $c$ soddisfa $0 \leq c < M$, allora il resto modulo $M$ è proprio $c$. Per un prodotto $ab$ di due interi non negativi ciò vale quando $M > ab$.

::: example ex:rcrt-four-primes (Un prodotto tramite quattro primi)
Prendiamo $a = 1234$ e $b = 5678$, e i primi $97$, $101$, $103$ e $107$. Il loro prodotto è $M = 107972737$, che è maggiore di $ab$. I resti sono
$$ \begin{aligned} a \bmod 97 &= 70, & b \bmod 97 &= 52, & 70 \cdot 52 &\equiv 51 \pmod{97}, \\ a \bmod 101 &= 22, & b \bmod 101 &= 22, & 22 \cdot 22 &\equiv 80 \pmod{101}, \\ a \bmod 103 &= 101, & b \bmod 103 &= 13, & 101 \cdot 13 &\equiv 77 \pmod{103}, \\ a \bmod 107 &= 57, & b \bmod 107 &= 7, & 57 \cdot 7 &\equiv 78 \pmod{107}. \end{aligned} $$
L'@alg:rcrt-integers ricostruisce il numero con i resti $51$, $80$, $77$, $78$, e fornisce $7006652$. Questo è $1234 \cdot 5678$.
:::

La @fig:rcrt-multimodular mostra le tre fasi dell'esempio.

::: figure fig:rcrt-multimodular {fig=a4-rcrt-multimodular width=0.9}
Il prodotto $1234 \cdot 5678$ tramite i quattro primi $97$, $101$, $103$ e $107$. I numeri sono ridotti modulo ogni primo, e ogni casella moltiplica due resti modulo il proprio primo. I quattro risultati ricostruiscono il prodotto $7006652$.
:::

Il pacchetto `crt` moltiplica in questo modo. Ogni primo è inferiore a $2^{31}$, quindi due resti e il loro prodotto entrano in un intero a 64 bit:

```go file=examples/A4/crt/crt.go region=multimodular
rs := make([]*big.Int, len(ps))
ms := make([]*big.Int, len(ps))
t := new(big.Int)
for i, p := range ps {
    ms[i] = big.NewInt(p)
    x := t.Mod(a, ms[i]).Int64()
    y := t.Mod(b, ms[i]).Int64()
    rs[i] = big.NewInt(x * y % p) // the product in Z/p
}
c, err := Solve(rs, ms)
if err != nil {
    panic(err) // the primes are distinct, so they are coprime
}
return c
```

Se i primi sono troppo pochi, in modo che $M \leq ab$, il metodo funziona comunque e restituisce $ab \bmod M$. I test del pacchetto confrontano il risultato con il prodotto di `math/big` per numeri casuali di $1000$ cifre. Il prodotto di due numeri di questo tipo ha al più $2000$ cifre. Un primo vicino a $2^{31}$ ha circa $9{,}3$ cifre, quindi servono circa $215$ primi.

## Polinomi e numeri negativi

I prodotti di polinomi a coefficienti interi funzionano allo stesso modo. Riduciamo i coefficienti modulo ogni primo, moltiplichiamo in $\mathbb{F}_p[x]$ e ricostruiamo ogni coefficiente del prodotto. I coefficienti possono essere negativi. Quindi prendiamo il resto modulo $M$ nell'intervallo simmetrico da $-M/2$ a $M/2$. Questo fornisce il coefficiente vero quando il suo valore assoluto è minore di $M/2$.

::: example ex:rcrt-poly-product (Un prodotto di polinomi)
Moltiplica $f = 2x - 3$ e $g = x + 5$ tramite i primi $5$ e $7$, con $M = 35$. Modulo $5$, $f = 2x + 2$ e $g = x$, quindi $fg = 2x^2 + 2x$. Modulo $7$, $f = 2x + 4$ e $g = x + 5$, quindi $fg = 2x^2 + 14x + 20 = 2x^2 + 6$. Ricostruisci ogni coefficiente modulo $35$:

- $x^2$: $2$ modulo $5$ e $2$ modulo $7$, quindi $2$.
- $x$: $2$ modulo $5$ e $0$ modulo $7$, quindi $7$.
- $1$: $0$ modulo $5$ e $6$ modulo $7$, quindi $20$, che è $-15$ nell'intervallo da $-17{,}5$ a $17{,}5$.

Quindi $fg = 2x^2 + 7x - 15$. Qui i due primi sono bastati, ma non lo sapevamo in anticipo. I coefficienti di $f$ e $g$ hanno valore assoluto al più $5$, e ogni coefficiente di $fg$ è una somma di al più due prodotti. Quindi il suo valore assoluto è al più $50$, e $M > 100$ è sicuro. Un terzo primo $11$ dà $M = 385$.
:::

## Il costo

Siano $a$ e $b$ di $n$ parole ciascuno, e sia $k$ circa $2n$, in modo che $M > ab$. Il metodo ha tre fasi.

- Riduzione: ogni resto di un numero di $n$ parole modulo un primo di una parola costa circa $n$ operazioni a parola. Quindi i $2k$ resti costano circa $2kn$, che è un multiplo di $n^2$.
- Moltiplicazione: $k$ prodotti di singole parole, quindi circa $k$ passi.
- Ricostruzione: l'@alg:rcrt-integers forma i numeri $e_i$ di circa $k$ parole. Fatto direttamente, costa un multiplo di $k^2$ operazioni a parola.

Quindi l'intero prodotto costa un multiplo di $n^2$, come il prodotto dei volumi scolastici. Il metodo guadagna in altri due modi. In primo luogo, i $k$ prodotti si possono eseguire in parallelo. In secondo luogo, un calcolo lungo può essere eseguito interamente sui resti ed essere ricostruito una sola volta alla fine. Il determinante di una matrice di interi, o un prodotto di molti polinomi, richiede una riduzione e una ricostruzione, con tutto il lavoro intermedio eseguito su singole parole.

Il metodo di Garner ricostruisce il numero con una forma diversa dello stesso teorema [@garner1959; @knuth1997, Sezione 4.3.2]. Il metodo scrive il risultato come
$$ x = v_1 + v_2 p_1 + v_3 p_1 p_2 + \dots + v_k p_1 \cdots p_{k-1}, \qquad 0 \leq v_i < p_i , $$
e trova le cifre $v_1, v_2, \dots$ una alla volta, usando solo singole parole fino all'ultima somma. L'@exr:rcrt-garner lo sviluppa.

::: check chk:rcrt-computing
1. Moltiplica $123$ per $45$ tramite i primi $7$, $11$ e $13$. $M = 1001$ è abbastanza grande?
2. Un prodotto di due numeri di $100$ cifre deve essere ricostruito da primi vicini a $10^4$. Quanti primi sono necessari?
3. Trova l'intero tra $-17$ e $17$ che è $3$ modulo $5$ e $4$ modulo $7$.
:::
