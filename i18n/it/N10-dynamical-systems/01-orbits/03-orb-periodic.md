---
title: Punti fissi e periodici
source: content/N10-dynamical-systems/01-orbits/03-orb-periodic.md
source_hash: "2f489c9d"
translator: agent
reviewed_by: ""
---

Le orbite più semplici sono quelle che tornano al punto di partenza. Un punto fisso resta fermo, e un punto periodico ritorna dopo un numero finito di passi. Questa sezione conta i punti periodici dell'applicazione di raddoppio e dell'applicazione a tenda, dai loro grafici, a mano e con un programma.

## Punti periodici

::: definition def:orb-periodic-point (Punto periodico)
Sia $f \colon X \to X$ e $n \ge 1$. Un punto $x$ è un **punto periodico** di periodo $n$ se $f^n(x) = x$. Il più piccolo di tali $n$ è il **periodo minimo** di $x$. Un punto fisso è un punto periodico di periodo $1$. Un punto $x$ è un **punto definitivamente periodico** se $f^m(x)$ è periodico per qualche $m \ge 0$.
:::

Scrivi $\operatorname{Fix}(f)$ per l'insieme dei punti fissi e $\operatorname{Per}_n(f) = \operatorname{Fix}(f^n)$ per l'insieme dei punti periodici di periodo $n$. Un punto di periodo $n$ ha anche i periodi $2n, 3n, \ldots$, quindi «periodo» da solo non determina un numero, mentre «periodo minimo» sì. L'orbita di un punto periodico di periodo minimo $n$ è un insieme di $n$ punti, che chiamiamo un *$n$-ciclo*, o un'orbita periodica dell'applicazione. Ogni punto del ciclo è periodico con lo stesso periodo minimo.

::: lemma lem:orb-prime-period
Sia $x$ di periodo minimo $k$. Allora $f^n(x) = x$ se e solo se $k$ divide $n$, e i punti $x, f(x), \ldots, f^{k - 1}(x)$ sono distinti.
:::

::: proof
Se $n = qk$, allora $f^n(x) = (f^k)^q(x) = x$ per l'@eq:orb-iterates. Viceversa, sia $f^n(x) = x$ e scrivi $n = qk + r$ con $0 \le r < k$. Allora $x = f^n(x) = f^r(f^{qk}(x)) = f^r(x)$, quindi $r = 0$ per la scelta di $k$. Se $f^i(x) = f^j(x)$ con $0 \le i < j < k$, applica $f^{k - j}$: allora $f^{k - (j - i)}(x) = x$ con $0 < k - (j - i) < k$, e questo è impossibile.
:::

Quindi il numero di punti di periodo minimo $n$ si ricava dai numeri $|\operatorname{Per}_d(f)|$ per i divisori $d$ di $n$. Se $P_n$ è il numero di punti di periodo minimo $n$, il lemma dà
$$ |\operatorname{Per}_n(f)| = \sum_{d \mid n} P_d , $$ {#eq:orb-divisor-sum}
e i numeri $P_n$ si ricavano uno alla volta: $P_n$ è $|\operatorname{Per}_n(f)|$ meno i $P_d$ con $d \mid n$, $d < n$. La formula di inversione di Möbius della teoria dei numeri scrive la soluzione come una sola somma, $P_n = \sum_{d \mid n} \mu(n/d) |\operatorname{Per}_d(f)|$.

## L'applicazione di raddoppio

Il grafico di $D^n$ mostra i suoi punti periodici a colpo d'occhio. Per l'@eq:orb-iterates, $D^n(x) = 2^n x \bmod 1$. Su ogni intervallo $[j/2^n, (j + 1)/2^n)$ con $0 \le j < 2^n$ il suo grafico è un segmento di pendenza $2^n$ che sale da $0$ a $1$. Ogni segmento incontra la diagonale $y = x$ al più una volta, e tutti tranne l'ultimo la incontrano una volta (@fig:orb-doubling).

::: proposition prop:orb-doubling-periodic (Punti periodici dell'applicazione di raddoppio)
L'applicazione di raddoppio $D$ su $[0, 1)$ ha esattamente $2^n - 1$ punti periodici di periodo $n$, i punti
$$ \frac{k}{2^n - 1} , \qquad k = 0, 1, \ldots, 2^n - 2 . $$
I punti periodici di $D$ sono i numeri razionali in $[0, 1)$ con denominatore dispari, e sono densi in $[0, 1)$. I punti definitivamente periodici sono i numeri razionali.
:::

::: proof
$D^n(x) = x$ significa $2^n x - x = k$ per un intero $k$, quindi $x = k/(2^n - 1)$, e $0 \le x < 1$ dà $0 \le k \le 2^n - 2$. Ognuno di questi $k$ dà un punto periodico, e valori diversi di $k$ danno punti diversi.

Ogni $k/(2^n - 1)$ ha denominatore dispari. Viceversa, sia $x = p/q$ con $q$ dispari. Allora $2$ è invertibile modulo $q$, e per il teorema di Eulero $2^n \equiv 1 \pmod q$ per $n = \varphi(q)$. Quindi $q$ divide $2^n - 1$, e $x$ ha la forma $k/(2^n - 1)$. I punti $k/(2^n - 1)$ per un $n$ fissato sono a distanza $1/(2^n - 1)$ l'uno dall'altro, quindi i punti periodici sono densi.

L'orbita di un punto razionale resta nell'insieme finito delle frazioni con il suo denominatore, quindi è definitivamente periodica. Se $x$ è definitivamente periodico, $D^m(x) = 2^m x - j$ è razionale per qualche $m$ e $j$, quindi $x$ è razionale.
:::

Per l'@eq:orb-divisor-sum l'applicazione di raddoppio ha $P_1 = 1$, $P_2 = 3 - 1 = 2$, $P_3 = 7 - 1 = 6$, $P_4 = 15 - 1 - 2 = 12$, $P_5 = 30$ e $P_6 = 63 - 1 - 2 - 6 = 54$ punti di periodo minimo $n$. Dividi per $n$ e trovi i numeri di cicli: $1, 1, 2, 3, 6, 9$. I due $3$-cicli sono $\{ \frac17, \frac27, \frac47 \}$ e $\{ \frac37, \frac67, \frac57 \}$. In base due i punti periodici di periodo $n$ sono i numeri in cui si ripete un blocco di $n$ cifre, come $\frac17 = 0.\overline{001}$, e l'@eq:orb-doubling-binary fa scorrere il blocco. Il Capitolo 8 parte da questa immagine e va più a fondo.

::: figure fig:orb-doubling {fig=n10-orb-doubling panels=3 width=1.0}
I grafici dell'applicazione di raddoppio $D$, di $D^2$ e di $D^3$ su $[0, 1)$, con la diagonale (tratteggiata). Il grafico di $D^n$ ha $2^n$ rami di pendenza $2^n$ e interseca la diagonale nei $2^n - 1$ punti $k / (2^n - 1)$: una volta, $3$ volte e $7$ volte.
:::

## Contare con i tratti lineari

L'applicazione a tenda è continua, e il suo grafico è formato da due segmenti. Il grafico di $T^n$ è formato da $2^n$ segmenti, ciascuno dei quali sale da $0$ a $1$ o scende da $1$ a $0$ su un intervallo di lunghezza $2^{-n}$. Ciascun segmento incontra la diagonale una e una sola volta, quindi $T$ ha $2^n$ punti periodici di periodo $n$. È uno in più rispetto a $D$, poiché per $T$ anche l'ultimo segmento incontra la diagonale. Per $n = 1$ sono $0$ e $\frac23$, e per $n = 2$ sono $0, \frac25, \frac23, \frac45$.

Lo stesso conteggio vale per ogni applicazione $f$ di un intervallo continua e lineare a tratti. Un *tratto* di $f$ è un intervallo massimale su cui $f$ è lineare. Su un tratto la funzione $f(x) - x$ è lineare, quindi ha un solo zero, oppure nessuno, oppure si annulla su tutto il tratto. Gli zeri si trovano dai segni di $f(x) - x$ agli estremi dei tratti, con l'aritmetica esatta dei numeri razionali. Le iterate $f^n$ sono a loro volta lineari a tratti. Gli angoli di $f^n$ sono tra gli angoli di $f^{n-1}$ e i punti che $f^{n-1}$ manda in un angolo di $f$.

::: algorithm alg:orb-periodic-count (Punti periodici di un'applicazione lineare a tratti)
1. In ingresso: un'applicazione continua lineare a tratti $f$ di un intervallo, data dagli angoli $(X_i, Y_i)$, $0 \le i \le m$, del suo grafico con coordinate razionali, e un numero $N$.
2. Per $n = 1, \ldots, N$ esegui i passi da 3 a 6.
3. $\quad$ Se $n > 1$, componi: $g \leftarrow f \circ g$, con angoli negli angoli di $g$ e nei punti dove $g$ attraversa un valore $X_i$; altrimenti $g \leftarrow f$.
4. $\quad$ Siano $(u_i, v_i)$ gli angoli del grafico di $g$; poni $d_i \leftarrow v_i - u_i$.
5. $\quad$ Per ogni angolo: se $d_i = 0$ e $d_{i+1} = 0$, fermati con un errore, perché un intero tratto è fisso; se $d_i = 0$, conta $u_i$; se $d_i d_{i+1} < 0$, conta lo zero $u_i + d_i (u_{i+1} - u_i)/(d_i - d_{i+1})$.
6. $\quad$ Registra il conteggio $c_n = |\operatorname{Per}_n(f)|$.
7. In uscita: $c_1, \ldots, c_N$, e i numeri $P_n$ di punti di periodo minimo $n$ dall'@eq:orb-divisor-sum.
:::

Il metodo `FixedPoints` del tipo `PL` nel pacchetto `iterate` esegue il passo 5 con i razionali del pacchetto Go `math/big`.

```go file=examples/N10/iterate/iterate.go region=fixed
n := len(m.X)
d := make([]*big.Rat, n)
for i := range m.X {
    d[i] = new(big.Rat).Sub(m.Y[i], m.X[i])
}
var out []*big.Rat
for i := 0; i < n; i++ {
    if d[i].Sign() == 0 {
        if i+1 < n && d[i+1].Sign() == 0 {
            return nil, ErrInfinite
        }
        out = append(out, m.X[i])
    }
    if i+1 < n && d[i].Sign()*d[i+1].Sign() < 0 {
        // x = X[i] + d_i (X[i+1] - X[i]) / (d_i - d_{i+1})
        t := new(big.Rat).Sub(m.X[i+1], m.X[i])
        t.Mul(t, d[i])
        t.Quo(t, new(big.Rat).Sub(d[i], d[i+1]))
        out = append(out, t.Add(t, m.X[i]))
    }
}
return out, nil
```

Per l'applicazione a tenda i test confermano che $T^n$ ha $2^n$ tratti e $2^n$ punti periodici di periodo $n$ per $n \le 10$, con $2, 2, 6, 12, 30, 54$ punti di periodo minimo da $1$ a $6$. Questi sono i numeri dell'applicazione di raddoppio, tranne per $n = 1$, dove compare il punto fisso aggiuntivo $\frac23$ di $T$. I test contano anche i punti della tenda più bassa $x \mapsto \frac32 \min(x, 1 - x)$, che ha pendenze $\pm\frac32$ e altezza $\frac34$. La sua seconda iterata ha $4$ tratti e $4$ punti fissi, $0, \frac{6}{13}, \frac35, \frac{9}{13}$. Questi sono i punti fissi $0$ e $\frac35$ e il $2$-ciclo $\{ \frac{6}{13}, \frac{9}{13} \}$.

::: check chk:orb-periodic
1. Elenca i sei punti di periodo minimo $3$ di $D$ e raggruppali in cicli.
2. Quanti cicli di periodo minimo $7$ ha $D$?
3. Dimostra che $\frac25$ e $\frac45$ formano un $2$-ciclo dell'applicazione a tenda.
:::
