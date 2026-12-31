---
title: Indici
source: content/T1-elementary-number-theory/02-primitive-roots/05-ord-indices.md
source_hash: "5feb567e"
translator: agent
reviewed_by: ""
---

Quando $g$ è una radice primitiva modulo $n$, ogni elemento invertibile è una potenza di $g$. L'esponente si comporta allora come un logaritmo e trasforma i prodotti in somme.

::: definition def:ord-index (Indice)
Sia $g$ una radice primitiva modulo $n$ e $a$ un elemento invertibile. L'**indice** di $a$ in base $g$ è l'unico $k$ con $0 \leq k < \varphi(n)$ tale che $g^k \equiv a \pmod n$. Lo scriviamo $\operatorname{ind}_g(a)$. Si chiama anche logaritmo discreto di $a$.
:::

::: proposition prop:ord-index-rules (Regole degli indici)
Sia $g$ una radice primitiva modulo $n$ e siano $a$, $b$ elementi invertibili. Allora $g^i \equiv g^j$ esattamente quando $i \equiv j \pmod{\varphi(n)}$, e
$$
\operatorname{ind}_g(ab) \equiv \operatorname{ind}_g(a) + \operatorname{ind}_g(b), \qquad \operatorname{ind}_g(a^m) \equiv m \operatorname{ind}_g(a) \pmod{\varphi(n)}.
$$
:::

::: proof
La prima affermazione segue dalla @prop:ord-divides con $d = \varphi(n)$. Poi $g^{\operatorname{ind}(a) + \operatorname{ind}(b)} = g^{\operatorname{ind}(a)} g^{\operatorname{ind}(b)} \equiv ab \equiv g^{\operatorname{ind}(ab)}$ dà la prima regola, e la seconda si ottiene nello stesso modo.
:::

Queste sono le regole dei logaritmi, con gli esponenti presi modulo $\varphi(n)$. Prima delle calcolatrici, una tavola dei logaritmi trasformava un prodotto in una somma, e una tavola degli indici fa lo stesso modulo $p$. La @fig:ord-index-table dà tutte e due le tavole per $p = 13$ e $g = 2$.

::: figure fig:ord-index-table {fig=t1-ord-index-table width=0.95}
Potenze e indici modulo 13. La tavola superiore dà $2^k \bmod 13$ per $k = 0, \dots, 11$. La tavola inferiore dà $\operatorname{ind}_2(a)$ per $a = 1, \dots, 12$. Ognuna è l'inversa dell'altra, come una tavola delle potenze e una tavola dei logaritmi.
:::

::: example ex:ord-solve-with-indices (Risolvere congruenze con gli indici)
Modulo 13, con $g = 2$, risolviamo tre congruenze. Gli indici si leggono dalla @fig:ord-index-table e tutti gli esponenti si prendono modulo 12.

1. $x^5 \equiv 7$. Poni $y = \operatorname{ind}_2(x)$. Allora $5y \equiv \operatorname{ind}_2(7) = 11$. L'inverso di 5 modulo 12 è 5, quindi $y \equiv 55 \equiv 7$ e $x \equiv 2^7 \equiv 11$. Verifica: $11 \equiv -2$ e $(-2)^5 = -32 \equiv 7$.
2. $x^3 \equiv 5$. Ora $3y \equiv 9 \pmod{12}$, quindi $y \equiv 3 \pmod 4$, cioè $y = 3, 7, 11$. Quindi $x \equiv 8, 11, 7$, tre soluzioni.
3. $6^x \equiv 5$. Ora $5x \equiv \operatorname{ind}_2(5) = 9$, poiché $\operatorname{ind}_2(6) = 5$. Quindi $x \equiv 45 \equiv 9 \pmod{12}$.
:::

## Residui di potenza

L'esempio mostra uno schema generale. Una congruenza $x^k \equiv a$ diventa la congruenza lineare $ky \equiv \operatorname{ind}_g(a)$ modulo $\varphi(n)$, e il @thm:zn-linear-congruence la decide.

::: definition def:ord-power-residue (Residuo di potenza)
Sia $n \geq 2$ e $k \geq 1$. Un elemento invertibile $a$ è un **residuo di potenza $k$-esima** modulo $n$ se $x^k \equiv a \pmod n$ ha una soluzione, e altrimenti è un non residuo di potenza $k$-esima.
:::

::: theorem thm:ord-power-residue (Criterio per i residui di potenza)
Sia $n$ un numero che ha una radice primitiva, $a$ un elemento invertibile modulo $n$, $k \geq 1$ e $d = \gcd(k, \varphi(n))$. Allora $a$ è un residuo di potenza $k$-esima se e solo se
$$
a^{\varphi(n)/d} \equiv 1 \pmod n,
$$
e in tal caso $x^k \equiv a$ ha esattamente $d$ soluzioni modulo $n$. Esistono esattamente $\varphi(n)/d$ classi di residui di potenza $k$-esima.
:::

::: proof
Sia $g$ una radice primitiva e $b = \operatorname{ind}_g(a)$. Ogni soluzione $x$ è invertibile, quindi $x = g^y$, e per la @prop:ord-index-rules $x^k \equiv a$ significa $ky \equiv b \pmod{\varphi(n)}$. Per il @thm:zn-linear-congruence questa ha una soluzione esattamente quando $d \mid b$, e allora ha $d$ soluzioni $y$ modulo $\varphi(n)$, quindi $d$ soluzioni $x$. Ora $a^{\varphi(n)/d} = g^{b\varphi(n)/d}$, ed è $\equiv 1$ esattamente quando $\varphi(n)$ divide $b\varphi(n)/d$, cioè quando $d \mid b$. Gli indici $b$ con $d \mid b$ sono $0, d, 2d, \dots$ e sono $\varphi(n)/d$.
:::

Per $k = 2$ e $p$ primo dispari si ha $d = 2$, e il teorema dice che $a$ è un quadrato modulo $p$ esattamente quando $a^{(p-1)/2} \equiv 1$. È il criterio di Eulero, il punto di partenza del Capitolo 3. Esattamente metà degli elementi invertibili sono quadrati.

## Calcolare gli indici: passi piccoli e passi grandi

Trovare $\operatorname{ind}_g(h)$ calcolando $g, g^2, g^3, \dots$ finché non incontri $h$ può richiedere $N - 1$ moltiplicazioni, dove $N$ è l'ordine di $g$. Il **metodo dei passi piccoli e passi grandi** richiede soltanto circa $2\sqrt{N}$. Scegli $m$ con $m^2 \geq N$ e scrivi l'esponente incognito come $x = im + j$ con $0 \leq i, j < m$. Allora $g^x \equiv h$ esattamente quando
$$
g^j \equiv h \cdot (g^{-m})^i \pmod n.
$$
Metti in una tavola gli $m$ passi piccoli $g^j$. Poi calcola i passi grandi $h, hg^{-m}, hg^{-2m}, \dots$ e fermati quando uno di essi compare nella tavola.

::: algorithm alg:ord-bsgs (Passi piccoli e passi grandi)
1. dati un elemento invertibile $g$ di ordine $N$ modulo $n$ e un elemento invertibile $h$
2. sia $m$ un intero con $m^2 \geq N$
3. per $j = 0$ a $m - 1$, salva in una tavola $g^j \bmod n$ insieme a $j$
4. sia $y = h$ e $s = g^{-m} \bmod n$
5. per $i = 0$ a $m - 1$
6. | se $y = g^j$ compare nella tavola, restituisci $im + j$
7. | sostituisci $y$ con $ys \bmod n$
8. restituisci «nessuna soluzione»: $h$ non è una potenza di $g$
:::

Se $h \equiv g^x$ con $0 \leq x < N \leq m^2$, allora $x = im + j$ con $i, j < m$, e al passo $i$ il valore $y = hg^{-im} \equiv g^j$ compare nella tavola. Così il metodo trova $x$ con al più $2m$ moltiplicazioni e $m$ ricerche nella tavola. La funzione Go `DLog` usa una tabella hash come tavola. I suoi test calcolano logaritmi modulo il primo 1000003 e li verificano con `PowMod`.

```go file=examples/T1/modarith/order.go region=bsgs
    m := uint64(math.Sqrt(float64(N))) + 1
    baby := make(map[uint64]uint64, m) // g^j -> the least such j
    x := uint64(1)
    for j := uint64(0); j < m; j++ {
        if _, seen := baby[x]; !seen {
            baby[x] = j
        }
        x = MulMod(x, g, n)
    }
    step, _ := Inverse(PowMod(g, m, n), n) // a giant step multiplies by g^(-m)
    y := h % n
    for i := uint64(0); i < m; i++ {
        if j, ok := baby[y]; ok {
            return i*m + j, true // h ≡ g^(im + j)
        }
        y = MulMod(y, step, n)
    }
    return 0, false
```

La @fig:ord-bsgs segue il metodo per $2^x \equiv 3 \pmod{101}$ con $m = 10$. Qui $2^{10} = 1024 \equiv 14$, e il suo inverso è 65, poiché $14 \cdot 65 = 910 = 9 \cdot 101 + 1$.

::: figure fig:ord-bsgs {fig=t1-ord-bsgs width=0.95}
Passi piccoli e passi grandi per $2^x \equiv 3 \pmod{101}$. I passi piccoli (blu) sono $2^j$ per $j = 0, \dots, 9$. I passi grandi (arancioni) partono da 3 e moltiplicano per $2^{-10} \equiv 65$. Il settimo passo grande, 7, è uguale al passo piccolo $2^9$, quindi $x = 6 \cdot 10 + 9 = 69$.
:::

## Lo scambio di chiavi di Diffie-Hellman

Due persone, Alice e Bob, vogliono mettersi d'accordo su una chiave segreta, ma ogni messaggio che inviano può essere letto da altri. Lo **scambio di chiavi di Diffie-Hellman** risolve il problema con le potenze modulo un primo.

1. Alice e Bob stabiliscono in pubblico un primo grande $p$ e una radice primitiva $g$.
2. Alice sceglie un segreto $a$ e invia $A = g^a \bmod p$. Bob sceglie un segreto $b$ e invia $B = g^b \bmod p$.
3. Alice calcola $B^a$ e Bob calcola $A^b$. Tutti e due ottengono $g^{ab}$, la chiave condivisa.

Chi ascolta vede $p$, $g$, $A$ e $B$. Il modo migliore noto per ricavare la chiave da questi dati è calcolare un indice, $a = \operatorname{ind}_g(A)$. Per un primo $p$ di circa 600 cifre, il metodo dei passi piccoli e passi grandi richiede circa $10^{300}$ passi, e i metodi più veloci esistenti per i numeri primi sono comunque troppo lenti. Calcolare $A$ da $a$, invece, richiede poche migliaia di moltiplicazioni con l'@alg:zn-power-mod. La @fig:ord-diffie-hellman mostra uno scambio con numeri piccoli.

::: figure fig:ord-diffie-hellman {fig=t1-ord-diffie-hellman width=0.95}
Uno scambio di Diffie-Hellman con $p = 23$ e $g = 5$. Alice tiene $a = 6$ e invia $A = 5^6 \bmod 23 = 8$. Bob tiene $b = 15$ e invia $B = 5^{15} \bmod 23 = 19$. Tutti e due calcolano la chiave $19^6 \equiv 8^{15} \equiv 2$. I numeri nel riquadro centrale sono pubblici.
:::

::: check chk:ord-indices
1. Con la @fig:ord-index-table trova $\operatorname{ind}_2(10)$ e $\operatorname{ind}_2(12)$ e verifica che la loro somma dia $\operatorname{ind}_2(10 \cdot 12 \bmod 13)$ modulo 12.
2. Quali tra 2, 5 e 8 sono cubi modulo 13?
3. Nello scambio della @fig:ord-diffie-hellman, Alice usa invece $a = 3$ e Bob invia comunque $B = 19$. Qual è la chiave?
:::
