---
title: Il simbolo di Jacobi
source: content/T1-elementary-number-theory/04-reciprocity/06-rcp-jacobi.md
source_hash: "e9a30906"
translator: agent
reviewed_by: ""
---

Il metodo della @sec:rcp-statement scompone il numero superiore a ogni passo. Per numeri con centinaia di cifre questo non è possibile. L'estensione di Jacobi del simbolo elimina la scomposizione: la legge vale anche per numeri dispari non primi, sopra e sotto, quindi possiamo invertire senza scomporre.

::: definition def:rcp-jacobi
Sia $n$ un intero positivo dispari con fattorizzazione in primi $n = p_1 p_2 \cdots p_r$, dove i fattori ripetuti compaiono tante volte quante dividono $n$. Per un intero $a$, il **simbolo di Jacobi** è
$$
\left(\frac{a}{n}\right) = \left(\frac{a}{p_1}\right) \left(\frac{a}{p_2}\right) \cdots \left(\frac{a}{p_r}\right),
$$
un prodotto di simboli di Legendre, con $\left(\frac{a}{1}\right) = 1$.
:::

Per un primo $n$ coincide con il simbolo di Legendre. Per esempio, $\left(\frac{2}{15}\right) = \left(\frac{2}{3}\right)\left(\frac{2}{5}\right) = (-1)(-1) = 1$.

::: pitfall pit:rcp-jacobi-not-square (Un simbolo di Jacobi uguale a 1 non implica un quadrato)
Se $\left(\frac{a}{n}\right) = -1$, allora $a$ è un non residuo modulo qualche $p_i$, quindi non è un quadrato modulo $n$. Ma $\left(\frac{a}{n}\right) = 1$ non implica che $a$ sia un quadrato. I quadrati degli elementi invertibili modulo 15 sono 1 e 4, quindi 2 non è un quadrato modulo 15, benché $\left(\frac{2}{15}\right) = 1$. Due segni meno si compensano.
:::

## Le regole

Due fatti sui numeri dispari $u$ e $v$ estendono le regole dai primi a tutti i numeri dispari:
$$
\frac{uv - 1}{2} \equiv \frac{u - 1}{2} + \frac{v - 1}{2}, \qquad \frac{u^2 v^2 - 1}{8} \equiv \frac{u^2 - 1}{8} + \frac{v^2 - 1}{8} \pmod 2.
$$
Per il primo, $(uv - 1) - (u - 1) - (v - 1) = (u - 1)(v - 1)$ è divisibile per 4. Per il secondo, $(u^2 - 1)(v^2 - 1)$ è divisibile per $8 \cdot 8$. Per induzione, $\frac{n - 1}{2} \equiv \sum_i \frac{p_i - 1}{2}$ e $\frac{n^2 - 1}{8} \equiv \sum_i \frac{p_i^2 - 1}{8}$ modulo 2.

::: proposition prop:rcp-jacobi-rules (Regole per il simbolo di Jacobi)
Siano $m$ e $n$ interi positivi dispari, e $a$, $b$ interi.

1. $\left(\frac{a}{n}\right)$ dipende solo da $a$ modulo $n$. È 0 quando $\gcd(a, n) > 1$, e $\pm 1$ altrimenti.
2. $\left(\frac{ab}{n}\right) = \left(\frac{a}{n}\right)\left(\frac{b}{n}\right)$ e $\left(\frac{a}{mn}\right) = \left(\frac{a}{m}\right)\left(\frac{a}{n}\right)$.
3. $\left(\frac{-1}{n}\right) = (-1)^{(n-1)/2}$ e $\left(\frac{2}{n}\right) = (-1)^{(n^2-1)/8}$.
:::

::: proof
Le parti 1 e 2 seguono dalle stesse regole per ogni simbolo di Legendre e dalla definizione. Per la parte 3, $\left(\frac{-1}{n}\right) = \prod_i (-1)^{(p_i-1)/2} = (-1)^{\sum_i (p_i - 1)/2} = (-1)^{(n-1)/2}$, per il @thm:qres-supplements e il primo fatto. Il secondo fatto dà la formula per 2 nello stesso modo.
:::

::: theorem thm:rcp-jacobi-reciprocity (Reciprocità per il simbolo di Jacobi)
Siano $m$ e $n$ interi positivi dispari con $\gcd(m, n) = 1$. Allora
$$
\left(\frac{m}{n}\right) \left(\frac{n}{m}\right) = (-1)^{\frac{m-1}{2} \cdot \frac{n-1}{2}}.
$$
:::

::: proof
Scrivi $m = p_1 \cdots p_r$ e $n = q_1 \cdots q_s$ con $p_i$ e $q_j$ primi, sempre $p_i \neq q_j$. Per la parte 2 della @prop:rcp-jacobi-rules e il @thm:rcp-reciprocity,
$$
\left(\frac{m}{n}\right) \left(\frac{n}{m}\right) = \prod_{i,j} \left(\frac{p_i}{q_j}\right)\left(\frac{q_j}{p_i}\right) = (-1)^{E}, \qquad E = \sum_{i,j} \frac{p_i - 1}{2} \cdot \frac{q_j - 1}{2} = \Bigl(\sum_i \frac{p_i - 1}{2}\Bigr) \Bigl(\sum_j \frac{q_j - 1}{2}\Bigr).
$$
Per il primo fatto, $E \equiv \frac{m-1}{2} \cdot \frac{n-1}{2} \pmod 2$.
:::

## L'algoritmo

Con queste regole, un simbolo di Jacobi si calcola come un massimo comune divisore: riduci, estrai i fattori 2 e inverti.

::: algorithm alg:rcp-jacobi (Il simbolo di Jacobi con la reciprocità)
1. dati un $n > 0$ dispari e un intero $a$
2. poni $a = a \bmod n$ e $t = 1$
3. finché $a \neq 0$
4. | finché $a$ è pari, sostituisci $a$ con $a/2$ e cambia il segno di $t$ se $n \equiv 3$ o $5 \pmod 8$
5. | scambia $a$ e $n$; cambia il segno di $t$ se tutti e due sono $\equiv 3 \pmod 4$
6. | sostituisci $a$ con $a \bmod n$
7. restituisci $t$ se $n = 1$, e 0 altrimenti
:::

Il passo 4 usa $\left(\frac{2}{n}\right)$, il passo 5 usa il @thm:rcp-jacobi-reciprocity e il passo 6 usa la parte 1 della @prop:rcp-jacobi-rules. Quando il ciclo termina, $n$ è il $\gcd(a, n)$ dei numeri dati, quindi la risposta è 0 esattamente quando questo non è 1. Il numero inferiore almeno si dimezza ogni due passaggi. Sia $n$ il numero inferiore all'inizio di un passaggio e $a'$ la parte dispari del numero superiore. Dopo questo passaggio l'inferiore è $a'$ e il superiore è $n \bmod a'$. Dopo il passaggio successivo l'inferiore è al più $n \bmod a'$, che è minore di $a'$ e al più $n - a'$, quindi minore di $n/2$. Così l'algoritmo richiede circa $2 \log_2 n$ passaggi, come l'algoritmo di Euclide. Il pacchetto `qres` lo implementa.

```go file=examples/T1/qres/jacobi.go region=jacobi
    a %= n
    t := 1
    for a != 0 {
        for a%2 == 0 {
            a /= 2
            if r := n % 8; r == 3 || r == 5 {
                t = -t // (2/n) = -1
            }
        }
        a, n = n, a // reciprocity
        if a%4 == 3 && n%4 == 3 {
            t = -t
        }
        a %= n
    }
    if n == 1 {
        return t
    }
    return 0 // gcd(a, n) > 1
```

::: example ex:rcp-jacobi-1001
Calcola $\left(\frac{1001}{9907}\right)$, dove 9907 è un primo e $1001 = 7 \cdot 11 \cdot 13$. Questa scomposizione non serve mai. Poiché $1001 \equiv 1 \pmod 4$, invertiamo: $\left(\frac{9907}{1001}\right) = \left(\frac{898}{1001}\right)$. Poi $898 = 2 \cdot 449$ e $1001 \equiv 1 \pmod 8$, quindi questo è $\left(\frac{449}{1001}\right)$. Le inversioni successive scambiano $449$ e $1001$, poi $103$ e $449$, poi $37$ e $103$, poi $29$ e $37$. In ogni coppia almeno un numero è $\equiv 1 \pmod 4$, quindi nessun cambio di segno:
$$
\left(\frac{449}{1001}\right) = \left(\frac{103}{449}\right) = \left(\frac{37}{103}\right) = \left(\frac{29}{37}\right) = \left(\frac{8}{29}\right) = \left(\frac{2}{29}\right)^3 = -1,
$$
poiché $29 \equiv 5 \pmod 8$. Quindi 1001 non è un quadrato modulo 9907. La @fig:rcp-jacobi-steps confronta i passaggi con l'algoritmo di Euclide per la stessa coppia.
:::

::: figure fig:rcp-jacobi-steps {fig=t1-rcp-jacobi-steps width=0.9}
Le coppie dell'@alg:rcp-jacobi per $\left(\frac{1001}{9907}\right)$, con il segno $t$ dopo ogni passo. Accanto, l'algoritmo di Euclide per $\gcd(9907, 1001)$. Tutti e due richiedono pochi passaggi dello stesso tipo.
:::

Il simbolo di Jacobi è lo strumento del Capitolo 11: per un primo $n$, il criterio di Eulero dà $a^{(n-1)/2} \equiv \left(\frac{a}{n}\right) \pmod n$, e per la maggior parte dei $n$ composti questo fallisce per molti $a$. Questo è il test di Solovay-Strassen.

::: check chk:rcp-jacobi
1. Calcola $\left(\frac{21}{55}\right)$ con le regole, e con la definizione da $55 = 5 \cdot 11$.
2. Calcola $\left(\frac{2}{21}\right)$. 2 è un quadrato modulo 21?
3. Perché il numero inferiore di un simbolo di Jacobi deve essere dispari e positivo?
:::
