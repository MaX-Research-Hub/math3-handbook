---
title: L'integrale e il criterio di Riemann
source: content/N1-calculus/10-riemann-integral/03-ri-definition.md
source_hash: "8e722dda"
translator: agent
reviewed_by: ""
---

Per il @lem:ri-lower-upper ogni somma superiore è un maggiorante dell'insieme di tutte le somme inferiori. Questo insieme non è vuoto, quindi per completezza ammette un estremo superiore, e questo estremo superiore è minore o uguale a ogni somma superiore. Allo stesso modo l'insieme di tutte le somme superiori ha un estremo inferiore.

::: definition def:ri-lower-upper-integral (Integrale inferiore e integrale superiore)
Sia $f$ limitata su $[a, b]$. L'**integrale inferiore** e l'**integrale superiore** di $f$ su $[a, b]$ sono
$$ \begin{gathered} L(f) = \sup \{ L(f, P) : P \text{ partizione di } [a, b] \} , \\ U(f) = \inf \{ U(f, P) : P \text{ partizione di } [a, b] \} . \end{gathered} $$
:::

::: proposition prop:ri-lower-le-upper (L'integrale inferiore non supera l'integrale superiore)
Per ogni funzione limitata $f$ su $[a, b]$ e per ogni partizione $P$,
$$ L(f, P) \le L(f) \le U(f) \le U(f, P) . $$
:::

::: proof
Le disuguaglianze esterne valgono per le definizioni di estremo superiore ed estremo inferiore. Fissata una partizione $Q$, per il @lem:ri-lower-upper $U(f, Q)$ è un maggiorante di tutte le somme inferiori, quindi $L(f) \le U(f, Q)$, poiché $L(f)$ è il minimo maggiorante. Ciò vale per ogni $Q$, quindi $L(f)$ è un minorante di tutte le somme superiori, e $L(f) \le U(f)$, poiché $U(f)$ è il massimo minorante.
:::

::: lean prop:ri-lower-le-upper
:::

L'area che cerchiamo sta tra tutte le somme inferiori e tutte le somme superiori, quindi appartiene a $[L(f), U(f)]$. Se questo intervallo è un singolo punto, quel punto è l'unico candidato.

::: definition def:riemann-integrable (Integrabilità di Riemann)
Una funzione limitata $f$ su $[a, b]$ è **integrabile secondo Riemann** su $[a, b]$ quando $L(f) = U(f)$. Diciamo anche che $f$ è integrabile.
:::

::: definition def:riemann-integral (Integrale di Riemann)
Se $f$ è integrabile su $[a, b]$, il valore comune $L(f) = U(f)$ è l'**integrale di Riemann** di $f$ su $[a, b]$, o l'integrale di $f$ da $a$ a $b$. Lo scriviamo
$$ \int_a^b f \qquad\text{oppure}\qquad \int_a^b f(x) \, dx . $$
:::

Nella seconda forma, $x$ è una variabile muta, come l'indice di una somma: $\int_a^b f(x)\,dx$, $\int_a^b f(t)\,dt$ e $\int_a^b f(u)\,du$ sono lo stesso numero. Il simbolo $dx$ indica la variabile, e il segno $\int$ è una S lunga, per «somma». Leibniz scelse entrambi nel 1675, per ricordare una somma di termini $f(x) \cdot \Delta x$.

Solo le funzioni limitate hanno somme inferiori e superiori, quindi solo le funzioni limitate sono integrabili secondo Riemann. La @sec:ri-not-integrable torna su questo punto.

::: example ex:ri-constant (Una funzione costante)
Sia $f(x) = c$ su $[a, b]$. Per ogni partizione, $m_k = M_k = c$, quindi $L(f, P) = U(f, P) = c \sum \Delta x_k = c(b - a)$. Quindi $L(f) = U(f) = c(b - a)$, e
$$ \int_a^b c \, dx = c(b - a) . $$
Questa è l'area di un rettangolo, come chiede il fatto 1 della @sec:ri-area.
:::

::: example ex:ri-x-squared (L'integrale di $x^2$ su $[0, 1]$)
Sia $P_n$ la partizione di $[0, 1]$ in $n$ pezzi uguali. Per l'@ex:ri-squares, $L(f, P_n) = L_n$ e $U(f, P_n) = U_n$, con $U_n - L_n = \tfrac1n$. Per la @prop:ri-lower-le-upper,
$$ L_n \le L(f) \le U(f) \le U_n , $$
quindi $0 \le U(f) - L(f) \le \tfrac1n$ per ogni $n$. Per il @cor:reals-one-over-n, $U(f) = L(f)$, e $x^2$ è integrabile su $[0, 1]$. L'integrale appartiene a $[L_n, U_n]$ per ogni $n$, e lo stesso vale per $\tfrac13$, quindi l'integrale è $\tfrac13$ per il ragionamento della @sec:ri-area:
$$ \int_0^1 x^2 \, dx = \frac13 . $$
:::

L'esempio non ha mai calcolato $L(f)$ o $U(f)$ come estremo superiore o estremo inferiore su tutte le partizioni. Ha usato una successione di partizioni per cui lo scarto $U - L$ tende a 0. Il teorema seguente mostra che questo è sempre sufficiente.

::: theorem thm:riemann-criterion (Criterio di Riemann)
Una funzione limitata $f$ su $[a, b]$ è integrabile se e solo se per ogni $\varepsilon > 0$ esiste una partizione $P$ di $[a, b]$ tale che
$$ U(f, P) - L(f, P) < \varepsilon . $$
:::

::: proof
Supponiamo che $f$ sia integrabile, con integrale $I = L(f) = U(f)$, e sia $\varepsilon > 0$. Poiché $I - \varepsilon/2$ è minore dell'estremo superiore $L(f)$, non è un maggiorante delle somme inferiori (@prop:reals-sup-approx), quindi esiste una partizione $P_1$ con $L(f, P_1) > I - \varepsilon/2$. Allo stesso modo esiste una partizione $P_2$ con $U(f, P_2) < I + \varepsilon/2$. Sia $P = P_1 \cup P_2$. Per il @lem:ri-refinement,
$$ I - \frac{\varepsilon}{2} < L(f, P_1) \le L(f, P) \le U(f, P) \le U(f, P_2) < I + \frac{\varepsilon}{2} , $$
quindi $U(f, P) - L(f, P) < \varepsilon$.

Viceversa, supponiamo che per ogni $\varepsilon > 0$ esista una tale partizione $P$. Per la @prop:ri-lower-le-upper,
$$ 0 \le U(f) - L(f) \le U(f, P) - L(f, P) < \varepsilon . $$
Quindi il numero $U(f) - L(f) \ge 0$ è minore di ogni numero positivo, cioè è 0, e $f$ è integrabile.
:::

Il criterio sostituisce due numeri difficili da calcolare, $L(f)$ e $U(f)$, con una sola partizione. Per dimostrare che $f$ è integrabile, cerchiamo una partizione con uno scarto piccolo. La @fig:ri-riemann-criterion mostra gli scarti per $x^2$: le strisce chiare hanno area totale $U - L$, e diventano più sottili al crescere di $n$.

::: figure fig:ri-riemann-criterion {fig=n1-riemann-criterion width=1}
La funzione $x^2$ su $[0, 1]$ con $n = 4$, 8 e 16 pezzi uguali. I rettangoli scuri formano la somma inferiore, e le strisce chiare tra i rettangoli inferiori e quelli superiori formano lo scarto $U - L$. Le strisce si impilano in una colonna di larghezza $\tfrac1n$ e altezza 1, quindi lo scarto è $\tfrac1n$.
:::

La dimostrazione del criterio dà di più: se $U(f, P) - L(f, P) < \varepsilon$, allora sia $L(f, P)$ sia $U(f, P)$ sono entro $\varepsilon$ dall'integrale, poiché tutti e tre i numeri appartengono a $[L(f, P), U(f, P)]$. Con una successione di partizioni questo diventa un metodo di calcolo.

::: corollary cor:ri-sequence-of-partitions (Integrali come limiti di somme)
Sia $f$ limitata su $[a, b]$ e sia $(P_n)$ una successione di partizioni con $U(f, P_n) - L(f, P_n) \to 0$. Allora $f$ è integrabile, e
$$ \int_a^b f = \lim_{n \to \infty} L(f, P_n) = \lim_{n \to \infty} U(f, P_n) . $$
:::

::: proof
Per $\varepsilon > 0$ qualche $P_n$ ha uno scarto minore di $\varepsilon$, quindi $f$ è integrabile per il @thm:riemann-criterion. Sia $I$ l'integrale. Allora $L(f, P_n) \le I \le U(f, P_n)$, quindi $0 \le I - L(f, P_n) \le U(f, P_n) - L(f, P_n) \to 0$, e $L(f, P_n) \to I$ per il @thm:squeeze. Le somme superiori seguono allo stesso modo.
:::

Il programma Go seguente calcola le due somme di una funzione crescente per $n$ pezzi uguali, con l'aritmetica esatta dei razionali di `math/big`. Per una funzione crescente l'estremo inferiore su un pezzo è il valore all'estremo sinistro e l'estremo superiore è il valore all'estremo destro, quindi non occorre cercare alcun estremo superiore.

```go file=examples/N1/riemann/riemann.go region=sums
h := new(big.Rat).Sub(b, a)
h.Quo(h, big.NewRat(int64(n), 1)) // the width of each piece
lower, upper = new(big.Rat), new(big.Rat)
for k := 1; k <= n; k++ {
    lower.Add(lower, f(point(a, b, n, k-1))) // m_k = f(x_{k-1})
    upper.Add(upper, f(point(a, b, n, k)))   // M_k = f(x_k)
}
lower.Mul(lower, h)
upper.Mul(upper, h)
return lower, upper
```

Per $x^2$ su $[0, 1]$ dà le frazioni esatte dell'@ex:ri-squares. Con $n = 10$, $L = \tfrac{57}{200} = 0.285$ e $U = \tfrac{77}{200} = 0.385$. Con $n = 1000$, $L = 0.3328335$ e $U = 0.3338335$. Lo scarto è $\tfrac1n$ per ogni $n$, e i test lo verificano per $n \le 60$. Lo scarto si riduce lentamente: tre cifre decimali esatte in più costano mille volte più pezzi. Il Capitolo 13 trova metodi più veloci.

::: check chk:ri-definition
1. Perché una funzione non limitata su $[a, b]$ non è integrabile secondo Riemann secondo la @def:riemann-integrable?
2. Supponi che sia $U(f, P) - L(f, P) < 0.01$ e $L(f, P) = 2.37$. Che cosa puoi dire di $\int_a^b f$?
3. Usa il @cor:ri-sequence-of-partitions con pezzi uguali per trovare $\int_0^1 x \, dx$. Usa $1 + 2 + \dots + m = m(m + 1)/2$.
:::
