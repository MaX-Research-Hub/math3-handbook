---
title: La condizione di integralità
source: content/D3-graph-theory/11-strongly-regular/03-srg-integrality.md
source_hash: "85ddb829"
translator: agent
reviewed_by: ""
---

Le molteplicità $f$ e $g$ contano autovettori, quindi sono numeri interi. L'@eq:srg-multiplicities contiene una radice quadrata, e questo dà un test severo per un insieme di parametri.

::: theorem thm:srg-integrality (La condizione di integralità) {lean="none: rests on the multiplicities of the eigenvalues"}
Sia $G$ un grafo fortemente regolare connesso con parametri $(n, k, a, c)$ e $k < n - 1$. Allora vale una di queste condizioni:

1. $f = g$, e i parametri sono $(4c + 1, 2c, c - 1, c)$;
2. $\Delta$ è un quadrato perfetto, e $r$ e $s$ sono interi.
:::

::: proof
Supponi $f \ne g$. Per l'@eq:srg-multiplicities, $g - f = (2k + (n - 1)(a - c))/\sqrt\Delta$ è un intero non nullo, quindi $\sqrt\Delta$ è razionale. La radice quadrata di un intero è razionale solo quando l'intero è un quadrato perfetto. Quindi $\sqrt\Delta$ è un intero, e $r$ e $s$ sono radici razionali dell'@eq:srg-quadratic. Una radice razionale di un polinomio monico a coefficienti interi è un intero, quindi $r$ e $s$ sono interi.

Supponi $f = g$. Allora $2k + (n - 1)(a - c) = 0$, quindi $a - c = -2k/(n - 1)$. Poiché $0 < 2k < 2(n - 1)$, l'intero $a - c$ sta strettamente tra $-2$ e $0$. Quindi $a - c = -1$ e $n - 1 = 2k$. Ora l'@eq:srg-relation diventa $k(k - a - 1) = kc$, quindi $k = a + c + 1 = 2c$. Così $a = c - 1$ e $n = 2k + 1 = 4c + 1$.
:::

::: definition def:srg-conference-graph (Grafo di conferenza)
Un grafo fortemente regolare con parametri $(4c + 1, 2c, c - 1, c)$ per un certo $c \ge 1$ è un **grafo di conferenza**.
:::

::: lean def:srg-conference-graph
:::

Il ciclo $C_5$ è il grafo di conferenza con $c = 1$, e i suoi autovalori $\frac12(-1 \pm \sqrt5)$ sono irrazionali. La @sec:srg-paley costruisce un grafo di conferenza per ogni primo $p$ con $p \equiv 1 \pmod 4$. Tutti gli altri grafi nella tabella della @sec:srg-eigenvalues hanno autovalori interi, come afferma il teorema.

La condizione esclude molti insiemi di parametri che soddisfano l'@eq:srg-relation. Prendi $(17, 4, 0, 1)$. La relazione è verificata, poiché $4 \cdot 3 = 12 \cdot 1$. Ma $\Delta = 1 + 12 = 13$ non è un quadrato, e $f = g$ richiederebbe $k = 8$. Quindi nessun grafo ha questi parametri. Un grafo con $(17, 4, 0, 1)$ sarebbe un grafo 4-regolare di calibro 5 e diametro 2 su 17 vertici, e la @sec:srg-moore spiega perché non esiste.

## Altre condizioni

Alcuni insiemi di parametri superano entrambi i test ma non corrispondono a nessun grafo. Altre due condizioni si trovano nei testi sull'argomento [@brouwer2012, Capitolo 9]. Le enunciamo senza dimostrazione.

::: theorem thm:srg-krein (Le condizioni di Krein e la stima assoluta) {lean="none: needs the Bose-Mesner algebra and its idempotents; the proof is long"}
Sia $G$ un grafo fortemente regolare con parametri $(n, k, a, c)$, con $0 < c < k < n - 1$, e con autovalori $r^f$ e $s^g$. Allora
$$ (r + 1)(k + r + 2rs) \le (k + r)(s + 1)^2 , \qquad (s + 1)(k + s + 2rs) \le (k + s)(r + 1)^2 , $$ {#eq:srg-krein}
e $n \le \frac12 f(f + 3)$ e $n \le \frac12 g(g + 3)$.
:::

L'insieme $(28, 9, 0, 4)$ soddisfa la relazione, poiché $9 \cdot 8 = 18 \cdot 4$. Qui $\Delta = 36$, quindi $r = 1$ e $s = -5$, con $f = 21$ e $g = 6$. Sono numeri interi. La seconda disuguaglianza di Krein dà $(-4)(-6) \le 4 \cdot 4$, cioè $24 \le 16$, che è falsa.

Tutti questi test insieme danno una procedura.

::: algorithm alg:srg-feasible (Un test per un insieme di parametri)
Input: quattro interi $(n, k, a, c)$.

1. se non vale $0 < c < k < n - 1$ e $0 \le a < k$, restituisci no
2. se $k(k - a - 1) \ne (n - k - 1)c$, restituisci no
3. sia $t = 2k + (n - 1)(a - c)$; se $t \ne 0$, restituisci no, a meno che $\Delta$ sia un quadrato perfetto e $r$, $s$, $f$ e $g$ siano interi
4. calcola $r$, $s$, $f$ e $g$; restituisci no se l'@eq:srg-krein non vale o se $n$ supera una delle due stime assolute
5. restituisci sì
:::

Un insieme che supera il test è un [insieme di parametri ammissibile]{.idx}. Il test suppone $c > 0$, perché il grafo sia connesso, e $c < k$, perché il suo complemento sia connesso (@exr:srg-disconnected). La funzione `Feasible` in `examples/D3/srg` lo realizza:

```go file=examples/D3/srg/srg.go region=feasible
if !(0 < c && c < k && k < n-1 && 0 <= a && a < k) {
    return false, "range"
}
if k*(k-a-1) != (n-k-1)*c {
    return false, "relation"
}
disc := (a-c)*(a-c) + 4*(k-c)
t := 2*k + (n-1)*(a-c) // (g - f) times the square root of disc
if t != 0 {            // not a conference graph: the eigenvalues must be integers
    d, square := isqrt(disc)
    if !square || (a-c+d)%2 != 0 {
        return false, "integrality"
    }
    r, s := (a-c+d)/2, (a-c-d)/2
    if (-k-(n-1)*s)%(r-s) != 0 || (k+(n-1)*r)%(r-s) != 0 {
        return false, "integrality"
    }
}
r, s, f, g := Eigen(p)
const eps = 1e-9
kf := float64(k)
if (r+1)*(kf+r+2*r*s) > (kf+r)*(s+1)*(s+1)+eps || (s+1)*(kf+s+2*r*s) > (kf+s)*(r+1)*(r+1)+eps {
    return false, "krein"
}
if float64(n) > f*(f+3)/2+eps || float64(n) > g*(g+3)/2+eps {
    return false, "absolute"
}
return true, ""
```

Gli interi $r$ e $s$ vengono dalla radice quadrata intera, quindi il passo 3 non usa la virgola mobile. Il passo di Krein usa la virgola mobile, con una piccola tolleranza, poiché un grafo di conferenza ha autovalori irrazionali. I test elencano 56 insiemi di parametri ammissibili con $n \le 50$. Un insieme ammissibile non deve necessariamente corrispondere a un grafo, e le note ne danno due esempi.

::: check chk:srg-integrality
1. Dimostra che $(21, 10, 4, 5)$ soddisfa l'@eq:srg-relation, e stabilisci se è un grafo di conferenza o ha autovalori interi.
2. Dimostra che $(15, 4, 1, 1)$ non supera l'@alg:srg-feasible, e trova il passo in cui fallisce.
:::
