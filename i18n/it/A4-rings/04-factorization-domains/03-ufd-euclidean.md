---
title: Domini euclidei
source: content/A4-rings/04-factorization-domains/03-ufd-euclidean.md
source_hash: "4c9abe0e"
translator: agent
reviewed_by: ""
---

In F1 abbiamo dimostrato la fattorizzazione unica in $\mathbb{Z}$ a partire dalla divisione con resto: la divisione dà l'algoritmo di Euclide, l'algoritmo dà l'identità di Bézout e Bézout dà il lemma di Euclide. In A2 abbiamo percorso la stessa catena in $F[x]$, con il grado al posto del valore assoluto. Questa sezione introduce la proprietà che entrambe le dimostrazioni utilizzano.

## La definizione

::: definition def:ufd-euclidean (Dominio euclideo)
Un **dominio euclideo** è un dominio $R$ dotato di una funzione $\delta : R \setminus \{0\} \to \{0, 1, 2, \dots\}$, una **funzione euclidea**, con la seguente proprietà. Per ogni $a$ e $b$ in $R$ con $b \neq 0$, esistono $q$ e $r$ in $R$ tali che
$$ a = qb + r , \qquad r = 0 \text{ oppure } \delta(r) < \delta(b) . $$
:::

::: lean def:ufd-euclidean
:::

L'elemento $q$ è un quoziente e $r$ è un resto. Possono non essere unici, e le dimostrazioni che seguono non richiedono mai l'unicità.

::: example ex:ufd-euclidean (Tre domini euclidei)
1. $\mathbb{Z}$ con $\delta(n) = \lvert n \rvert$, per il @thm:division-algorithm.
2. $F[x]$ su un campo $F$ con $\delta(f) = \deg f$, per la divisione con resto (@prop:minp-division).
3. Ogni campo $F$ con $\delta(a) = 0$: si divide esattamente, con $q = ab^{-1}$ e $r = 0$.
:::

Il nuovo esempio è l'anello degli interi gaussiani, con la norma $N(a + bi) = a^2 + b^2$ come $\delta$. La norma è $\lvert z \rvert^2$, il quadrato della distanza da $0$ a $z$ nel piano.

::: proposition prop:ufd-gaussian-euclidean (Gli interi gaussiani sono euclidei)
Per $a$ e $b$ in $\mathbb{Z}[i]$ con $b \neq 0$, esistono $q$ e $r$ in $\mathbb{Z}[i]$ tali che $a = qb + r$ e $N(r) \leq \tfrac12 N(b)$. Quindi $\mathbb{Z}[i]$ è un dominio euclideo con la norma come funzione euclidea.
:::

::: proof
Calcoliamo il quoziente $a/b = x + yi$ in $\mathbb{C}$. Le sue parti $x$ e $y$ sono numeri razionali. Scegliamo gli interi $m$ e $n$ con $\lvert x - m \rvert \leq \tfrac12$ e $\lvert y - n \rvert \leq \tfrac12$, e poniamo $q = m + ni$. Allora $r = a - qb$ appartiene a $\mathbb{Z}[i]$, e
$$ N(r) = \lvert b \rvert^2 \, \Bigl\lvert \frac ab - q \Bigr\rvert^2 \leq N(b) \Bigl( \frac14 + \frac14 \Bigr) = \frac12 N(b) . $$
:::

::: lean prop:ufd-gaussian-euclidean
:::

A parole: $q$ è il punto del reticolo più vicino ad $a/b$, e il resto è $b$ volte l'errore. L'errore è contenuto in un quadrato di lato 1 attorno a $q$, quindi la sua lunghezza è al più $\sqrt 2 / 2$ (@fig:ufd-division-gaussian).

::: figure fig:ufd-division-gaussian {fig=a4-ufd-division-gaussian width=0.9}
Divisione di $a = 11 + 3i$ per $b = 1 + 8i$. A sinistra: il quoziente $a/b \approx 0{,}54 - 1{,}31i$ nel piano, e il punto del reticolo più vicino $q = 1 - i$. Ogni punto del quadrato tratteggiato ha distanza al più $\sqrt 2/2$ da $q$. A destra: il resto $r = a - qb = 2 - 4i$ dentro il disco di raggio $\lvert b \rvert / \sqrt 2$, con $N(r) = 20 \leq 65/2$.
:::

## Divisione in codice

Il pacchetto Go `examples/A4/gaussint` memorizza un intero gaussiano come coppia di coordinate `int64`. Per calcolare $a/b$ esattamente, moltiplica per il coniugato: $a/b = a\bar b / N(b)$, e $a\bar b$ è un intero gaussiano $x + yi$. L'arrotondamento di $x/N(b)$ e $y/N(b)$ usa solo aritmetica intera.

::: algorithm alg:ufd-gaussian-divmod (Divisione con resto in Z[i])
1. Poni $n = N(b)$ e $x + yi = a \bar b$
2. Sia $m$ l'intero più vicino a $x/n$, e $k$ l'intero più vicino a $y/n$
3. Poni $q = m + ki$ e $r = a - qb$
4. Restituisci $q$ e $r$
:::

```go file=examples/A4/gaussint/gaussint.go region=divmod
n := b.Norm()
x := a.Mul(b.Conj())                        // a/b = x/n
q = Int{nearest(x.Re, n), nearest(x.Im, n)} // round each coordinate
r = a.Sub(q.Mul(b))                         // N(r) <= N(b)/2
```

La funzione ausiliaria `nearest(x, n)` restituisce $\lfloor (2x + n)/(2n) \rfloor$, l'intero più vicino a $x/n$. I test del pacchetto verificano che $a = qb + r$ e $2N(r) \leq N(b)$ per ventimila coppie casuali.

## L'algoritmo di Euclide

L'algoritmo di Euclide di F1 funziona in ogni dominio euclideo. Si divide $a$ per $b$, poi $b$ per il resto, e così via. I valori di $\delta$ sui resti formano una successione strettamente decrescente di numeri naturali, quindi prima o poi un resto è $0$.

::: proposition prop:ufd-euclid-gcd (L'algoritmo di Euclide in un dominio euclideo)
Sia $R$ un dominio euclideo, e siano $a$ e $b$ elementi di $R$, non entrambi nulli. Allora l'ultimo resto non nullo $d$ dell'algoritmo di Euclide è un massimo comune divisore di $a$ e $b$, ed esistono $s$ e $t$ in $R$ tali che $sa + tb = d$.
:::

::: proof
La dimostrazione del @thm:euclid-algorithm si applica alla lettera. Se $a = qb + r$, i divisori comuni di $a$ e $b$ sono i divisori comuni di $b$ e $r$. Quindi tutte le coppie dell'algoritmo hanno gli stessi divisori comuni, e l'ultima coppia è $(d, 0)$, i cui divisori comuni sono i divisori di $d$. Quindi $d$ è un divisore comune, e ogni divisore comune divide $d$. Per $s$ e $t$, ogni resto è $a$ volte un elemento più $b$ volte un elemento, per induzione lungo l'algoritmo, come nel @thm:bezout.
:::

::: lean prop:ufd-euclid-gcd
:::

::: example ex:ufd-euclid-gaussian (Un massimo comune divisore in Z[i])
Troviamo $\gcd(11 + 3i, 1 + 8i)$. Le norme sono 130 e 65.
$$ \begin{aligned} 11 + 3i &= (1 - i)(1 + 8i) + (2 - 4i), & N(2 - 4i) &= 20, \\ 1 + 8i &= (-1 + i)(2 - 4i) + (-1 + 2i), & N(-1 + 2i) &= 5, \\ 2 - 4i &= (-2)(-1 + 2i) + 0 . \end{aligned} $$
L'ultimo resto non nullo è $-1 + 2i$, e il suo associato nel primo quadrante è $-i(-1 + 2i) = 2 + i$. Sostituendo all'indietro si ottiene
$$ (1 - i)(11 + 3i) + (1 + 2i)(1 + 8i) = -1 + 2i . $$
Quindi $\gcd(11 + 3i, 1 + 8i) = 2 + i$, e moltiplicando per $-i$ si ottiene l'identità di Bézout per $2 + i$. La @fig:ufd-euclid-gaussian mostra i passi.
:::

::: figure fig:ufd-euclid-gaussian {fig=a4-ufd-euclid-gaussian width=0.9}
L'algoritmo di Euclide per $11 + 3i$ e $1 + 8i$ nel piano. I punti sono i resti $11 + 3i$, $1 + 8i$, $2 - 4i$ e $-1 + 2i$, ciascuno collegato al successivo. Le circonferenze che passano per questi punti hanno raggi $\sqrt{130}$, $\sqrt{65}$, $\sqrt{20}$ e $\sqrt 5$, quindi le norme diminuiscono a ogni passo.
:::

::: algorithm alg:ufd-gaussian-gcd (L'algoritmo di Euclide esteso in Z[i])
1. Poni $(r_0, s_0, t_0) = (a, 1, 0)$ e $(r_1, s_1, t_1) = (b, 0, 1)$
2. Finché $r_1 \neq 0$
3. | dividi $r_0$ per $r_1$ con l'@alg:ufd-gaussian-divmod, per ottenere $q$ e $r$
4. | sostituisci $(r_0, r_1)$ con $(r_1, r)$, $(s_0, s_1)$ con $(s_1, s_0 - qs_1)$ e $(t_0, t_1)$ con $(t_1, t_0 - qt_1)$
5. Moltiplica $r_0$, $s_0$ e $t_0$ per l'elemento invertibile che porta $r_0$ nel primo quadrante
6. Restituisci $d = r_0$, $s = s_0$ e $t = t_0$
:::

```go file=examples/A4/gaussint/gaussint.go region=extgcd
r0, s0, t0 := a, One, Int{}
r1, s1, t1 := b, Int{}, One
for !r1.IsZero() {
    q, r := DivMod(r0, r1) // N(r) < N(r1), so the loop ends
    r0, r1 = r1, r
    s0, s1 = s1, s0.Sub(q.Mul(s1))
    t0, t1 = t1, t0.Sub(q.Mul(t1))
}
```

A ogni passo $r_0 = s_0 a + t_0 b$ e $r_1 = s_1 a + t_1 b$, quindi alla fine $sa + tb = d$. Per la @prop:ufd-gaussian-euclidean la norma del resto è al più la metà della norma del divisore. Quindi il ciclo viene eseguito al più circa $\log_2 N(b) + 1$ volte, come l'algoritmo di Euclide di F1 viene eseguito al più circa $2\log_2 b$ volte (@prop:div-euclid-halving).

::: check chk:ufd-euclidean
1. Dividi $7 + 5i$ per $2 + 3i$ con resto, e verifica che il resto abbia norma al più $13/2$.
2. Trova $\gcd(5, 3 + i)$ in $\mathbb{Z}[i]$.
3. Il resto di una divisione in $\mathbb{Z}[i]$ è unico? Prova con $a = 1$ e $b = 2$.
4. Dimostra che in un dominio euclideo gli elementi $b \neq 0$ con il valore minimo di $\delta$ sono elementi invertibili.
:::
