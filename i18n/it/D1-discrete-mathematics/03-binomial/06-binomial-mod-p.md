---
title: Coefficienti binomiali modulo un primo
source: content/D1-discrete-mathematics/03-binomial/06-binomial-mod-p.md
source_hash: "f33e279d"
translator: agent
reviewed_by: ""
---

Colora di scuro le voci dispari del triangolo di Tartaglia e di chiaro le voci pari. Il risultato, nella @fig:sierpinski-pascal, è un motivo di triangoli dentro triangoli. Le righe da 0 a 3 formano un triangolino, le righe da 0 a 7 ne contengono tre copie attorno a un vuoto centrale, le righe da 0 a 15 ne contengono tre copie di quelle, e così via. Questa sezione spiega il motivo ed enuncia la regola di E. Lucas che dà ogni voce modulo un primo qualsiasi.

::: figure fig:sierpinski-pascal {fig=d1-sierpinski-pascal width=0.8}
Le righe da 0 a 63 del triangolo di Tartaglia modulo 2. Una voce dispari è una cella scura e una voce pari è lasciata vuota. Le righe da $2^j$ a $2^{j+1} - 1$ contengono due copie delle righe da 0 a $2^j - 1$, una su ciascun lato, con le voci pari in mezzo. La riga 63 è tutta dispari, e la riga 64 sarebbe dispari solo ai due estremi.
:::

## La riga di un primo

Usiamo le congruenze modulo un primo $p$ di F1, Capitolo 9. Due polinomi a coefficienti interi sono congrui modulo $p$, che si scrive $f(x) \equiv g(x) \pmod{p}$, se i loro coefficienti di $x^k$ sono congrui modulo $p$ per ogni $k$. Somme e prodotti conservano questa relazione, poiché ogni coefficiente di $f g$ è una somma di prodotti di coefficienti di $f$ e di $g$.

::: proposition prop:bin-prime-row (La riga di un primo)
Sia $p$ un primo. Allora $p$ divide $\binom{p}{k}$ per $0 < k < p$, e quindi
$$ (1 + x)^p \equiv 1 + x^p \pmod{p} . $$
Più in generale, $(1 + x)^{p^j} \equiv 1 + x^{p^j} \pmod{p}$ per ogni $j \ge 0$.
:::

::: proof
Sia $0 < k < p$. Per l'@eq:bin-factorial-formula, $\binom{p}{k}\,k!\,(p-k)! = p!$, e $p$ divide $p!$. Tutti i fattori di $k!$ e di $(p-k)!$ sono minori di $p$, quindi per il lemma di Euclide $p$ non ne divide nessuno, e allora $p$ non divide $k!\,(p-k)!$. Di nuovo per il lemma di Euclide, $p$ divide $\binom{p}{k}$. Ora la @prop:bin-expansion dà $(1 + x)^p \equiv 1 + x^p$, poiché tutti i coefficienti intermedi sono $0$ modulo $p$.

Per il caso generale si procede per induzione su $j$; il caso $j = 0$ è $1 + x \equiv 1 + x$. Se $(1 + x)^{p^j} \equiv 1 + x^{p^j}$, allora elevando entrambi i membri alla potenza $p$ la congruenza si conserva, e il caso $j = 1$ dimostrato sopra, con $x^{p^j}$ al posto di $x$, dà
$$ (1 + x)^{p^{j+1}} = \bigl((1 + x)^{p^j}\bigr)^p \equiv \bigl(1 + x^{p^j}\bigr)^p \equiv 1 + x^{p^{j+1}} \pmod{p} . $$
:::

::: lean prop:bin-prime-row
:::

La riga 7 è $1, 7, 21, 35, 35, 21, 7, 1$, e tutte le sue voci interne sono multipli di 7. Una riga $n$ di indice non primo può comportarsi in un altro modo: la riga 4 ha la voce 6, che 4 non divide.

## Il triangolo modulo 2

::: proposition prop:pascal-mod-2 (Il triangolo di Tartaglia modulo 2)
Sia $j \ge 0$.

1. Le voci $\binom{2^j}{k}$ con $0 < k < 2^j$ sono pari.
2. Tutte le voci $\binom{2^j - 1}{k}$ con $0 \le k \le 2^j - 1$ sono dispari.
3. Per $0 \le r < 2^j$ e per ogni $k$, $\binom{2^j + r}{k} \equiv \binom{r}{k} + \binom{r}{k - 2^j} \pmod{2}$.
:::

::: proof
La parte 1 è la @prop:bin-prime-row con $p = 2$: il polinomio $(1 + x)^{2^j}$ è congruo a $1 + x^{2^j}$, quindi i suoi coefficienti intermedi sono pari.

Per la parte 2, la regola di Tartaglia dà $\binom{2^j}{k} = \binom{2^j - 1}{k - 1} + \binom{2^j - 1}{k}$. Per $0 < k < 2^j$ il primo membro è pari per la parte 1, quindi le due voci $\binom{2^j - 1}{k-1}$ e $\binom{2^j - 1}{k}$ sono entrambe dispari o entrambe pari. Così tutte le voci della riga $2^j - 1$ hanno la stessa parità della prima, che è 1.

Per la parte 3, scrivi $(1 + x)^{2^j + r} = (1 + x)^{2^j}(1 + x)^r$. Per la parte 1 questa è congrua modulo 2 a
$$ (1 + x^{2^j})(1 + x)^r = \sum_k \binom{r}{k} x^k + \sum_k \binom{r}{k} x^{k + 2^j} . $$
Il coefficiente di $x^k$ a destra è $\binom{r}{k} + \binom{r}{k - 2^j}$, e a sinistra è $\binom{2^j + r}{k}$.
:::

::: lean prop:pascal-mod-2
:::

La parte 3 è il motivo della @fig:sierpinski-pascal. Poiché $r < 2^j$, il termine $\binom{r}{k}$ è 0 per $k > r$, e il termine $\binom{r}{k - 2^j}$ è 0 per $k < 2^j$. Così la riga $2^j + r$ è la riga $r$ al suo estremo sinistro, una copia della riga $r$ al suo estremo destro, e voci pari in mezzo. Le righe da $2^j$ a $2^{j+1} - 1$ ripetono quindi due volte, affiancate, le prime $2^j$ righe, attorno a un triangolo di voci pari.

::: corollary cor:bin-odd-entries (Voci dispari di una riga)
Sia $s(n)$ il numero di cifre 1 nella forma binaria di $n$. La riga $n$ del triangolo di Tartaglia ha esattamente $2^{s(n)}$ voci dispari.
:::

::: proof
Per induzione forte su $n$. La riga 0 ha una voce, 1, e $s(0) = 0$. Per $n \ge 1$, sia $2^j$ la più grande potenza di 2 con $2^j \le n$, e scrivi $n = 2^j + r$ con $0 \le r < 2^j$. La forma binaria di $n$ è una cifra 1 seguita dalla forma binaria di $r$, quindi $s(n) = s(r) + 1$. Per la parte 3 della @prop:pascal-mod-2 e l'osservazione dopo di essa, le voci dispari della riga $n$ sono quelle della riga $r$ e le loro copie, traslate di $2^j$, e i due insiemi non si sovrappongono. Così la riga $n$ ha il doppio delle voci dispari della riga $r$, cioè $2 \cdot 2^{s(r)} = 2^{s(n)}$.
:::

::: lean cor:bin-odd-entries
:::

Ad esempio, $10 = 1010$ in binario, quindi la riga 10 ha $2^2 = 4$ voci dispari: $\binom{10}{0} = 1$, $\binom{10}{2} = 45$, $\binom{10}{8} = 45$ e $\binom{10}{10} = 1$.

## Il teorema di Lucas

La stessa idea funziona per ogni primo, e dà ogni voce modulo $p$ dalle cifre di $n$ e $k$ in base $p$.

::: theorem thm:lucas (Teorema di Lucas)
Sia $p$ un primo, e scrivi $n$ e $k$ in base $p$:
$$ n = n_0 + n_1 p + \dots + n_r p^r , \qquad k = k_0 + k_1 p + \dots + k_r p^r , $$
con tutte le cifre $n_i, k_i$ in $\{0, 1, \dots, p - 1\}$. Allora
$$ \binom{n}{k} \equiv \binom{n_0}{k_0} \binom{n_1}{k_1} \cdots \binom{n_r}{k_r} \pmod{p} . $$
:::

::: lean thm:lucas
:::

Dimostriamo il teorema nell'@exr:bin-lucas, a partire dalla @prop:bin-prime-row, come abbiamo dimostrato la parte 3 della @prop:pascal-mod-2. Un fattore $\binom{n_i}{k_i}$ è 0 quando $k_i > n_i$. Quindi $p$ divide $\binom{n}{k}$ esattamente quando una cifra di $k$ è maggiore della cifra di $n$ nella stessa posizione. Per $p = 2$ le cifre sono 0 e 1, e ogni fattore è 1 a meno che $k_i = 1$ e $n_i = 0$. Così $\binom{n}{k}$ è dispari esattamente quando le cifre 1 di $k$ si trovano in posizioni in cui $n$ ha una cifra 1, e questi $k$ sono $2^{s(n)}$; questa è di nuovo il @cor:bin-odd-entries.

::: example ex:bin-lucas (Due voci modulo 3 e 5)
In base 3, $10 = 101_3$ e $4 = 011_3$. La cifra centrale di 4 è 1 e quella di 10 è 0, quindi 3 divide $\binom{10}{4}$; infatti $\binom{10}{4} = 210 = 3 \cdot 70$. In base 5, $47 = 142_5$ e $12 = 022_5$, quindi
$$ \binom{47}{12} \equiv \binom{1}{0}\binom{4}{2}\binom{2}{2} = 6 \equiv 1 \pmod{5} , $$
senza bisogno di calcolare $\binom{47}{12} = 52\,251\,400\,851$.
:::

Un programma applica il teorema cifra per cifra. Ha bisogno dei coefficienti piccoli $\binom{a}{b}$ modulo $p$ per $a, b < p$, che prende dalle prime $p$ righe del triangolo modulo $p$:

```go file=examples/D1/binomial/binomial.go region=lucas
small := PascalMod(p-1, p) // C(a, b) mod p for digits a, b < p
r := 1
for n > 0 || k > 0 {
    a, b := n%p, k%p
    if b > a {
        return 0 // a digit of k exceeds the digit of n
    }
    r = r * small[a][b] % p
    n, k = n/p, k/p
}
return r
```

Il ciclo viene eseguito una volta per ogni cifra di $n$ in base $p$, quindi richiede circa $\log_p n$ passi, mentre il triangolo richiede circa $n^2/2$ addizioni per arrivare alla riga $n$. I test confrontano i due per $p = 2, 3, 5, 7$ e per tutte le righe fino a 80, e verificano il @cor:bin-odd-entries per tutte le righe fino a 255. Il pacchetto disegna anche il triangolo modulo $p$ come testo, il programma dell'@exr:bin-pascal-image.

::: check chk:bin-mod-p
1. $\binom{100}{37}$ è dispari o pari? ($100 = 1100100$ e $37 = 100101$ in binario.)
2. Quante voci dispari ha la riga 31? La riga 32?
3. Usa il teorema di Lucas per calcolare $\binom{14}{5}$ modulo 3.
:::
