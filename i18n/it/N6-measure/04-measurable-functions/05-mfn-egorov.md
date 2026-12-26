---
title: Il teorema di Egorov
source: content/N6-measure/04-measurable-functions/05-mfn-egorov.md
source_hash: "e0e190c5"
translator: agent
reviewed_by: ""
---

La convergenza puntuale è debole, mentre la [[uniform-convergence|convergenza uniforme]] (@def:uniform-convergence) è forte. Il teorema di Egorov dice che su un insieme di misura finita il divario tra loro è piccolo: una successione che converge puntualmente converge uniformemente se si elimina un insieme di misura piccola.

## Un caso svolto

Sia $f_n(x) = x^n$ su $[0, 1]$. Per ogni $x < 1$ si ha $f_n(x) \to 0$, e $f_n(1) = 1$. La convergenza su $[0, 1)$ non è uniforme: per ogni $n$ il punto $x = 2^{-1/n}$ soddisfa $f_n(x) = \frac12$. I punti problematici si addensano verso $1$.

Eliminiamo un intervallo breve vicino a $1$. Su $[0, 1 - \delta]$,
$$ \sup_{0 \le x \le 1 - \delta} |f_n(x)| = (1 - \delta)^n \to 0 , $$
quindi lì la convergenza è uniforme. L'insieme $(1 - \delta, 1]$ che abbiamo eliminato ha lunghezza $\delta$, piccola quanto si vuole. La @fig:mfn-egorov lo mostra.

::: figure fig:mfn-egorov {fig=n6-mfn-egorov width=0.8}
Le funzioni $x^n$ su $[0, 1]$ per $n = 1, 2, 4, 8, 16, 32$. I punti indicano i valori $0.9^n$ in $x = 0.9$. Fuori dall'intervallo in ombra $(0.9, 1]$ ogni funzione è al più $0.9^n$, quindi per $n \ge 22$ resta sotto la linea tratteggiata a quota $0.1$.
:::

Non basta eliminare un insieme di misura nulla. Fuori da un insieme di misura nulla $Z$ restano punti di $(1 - \delta, 1)$ per ogni $\delta > 0$. Quindi $\sup_{x \notin Z, x < 1} x^n = 1$ per ogni $n$, e lì la convergenza non è uniforme.

## Il teorema

::: definition def:mfn-almost-uniform (Convergenza quasi uniforme)
Sia $(X, \mathcal{A}, \mu)$ uno spazio di misura. Le funzioni $f_n$ convergono a $f$ quasi uniformemente se per ogni $\varepsilon > 0$ esiste un insieme $E \in \mathcal{A}$ con $\mu(E) < \varepsilon$ tale che $f_n \to f$ uniformemente su $X \setminus E$. Questa è la **convergenza quasi uniforme**.
:::

La convergenza quasi uniforme implica la convergenza quasi ovunque. Prendi gli insiemi $E_k$ con $\mu(E_k) < 1/k$ fuori dai quali $f_n \to f$ uniformemente. Allora $f_n \to f$ in ogni punto fuori da $Z = \bigcap_k E_k$, e $\mu(Z) = 0$. Il teorema di Egorov dà il viceversa su uno spazio di misura finita.

::: theorem thm:mfn-egorov (Egorov)
Sia $(X, \mathcal{A}, \mu)$ uno spazio di misura con $\mu(X) < \infty$. Siano $f_n$ e $f$ funzioni reali misurabili su $X$ con $f_n \to f$ quasi ovunque. Allora $f_n \to f$ quasi uniformemente.
:::

::: proof
Per interi $k, N \ge 1$ sia
$$ E_{k, N} = \bigcup_{n \ge N} \big\{ |f_n - f| \ge 1/k \big\} , $$
l'insieme dei punti dove qualche $f_n$ con $n \ge N$ è ancora a distanza $1/k$ da $f$. Questi insiemi sono misurabili e, per $k$ fissato, decrescono al crescere di $N$. Un punto che appartiene a tutti questi insiemi soddisfa $|f_n(x) - f(x)| \ge 1/k$ per infiniti $n$, quindi $f_n(x) \not\to f(x)$. Dunque $\bigcap_N E_{k, N}$ è contenuto in un insieme di misura nulla. Poiché $\mu(X) < \infty$, il @thm:salg-continuity dà $\mu(E_{k, N}) \to 0$ per $N \to \infty$.

Fissato $\varepsilon > 0$, per ogni $k$ scegli $N_k$ tale che $\mu(E_{k, N_k}) < \varepsilon 2^{-k}$, e sia $E = \bigcup_k E_{k, N_k}$. Allora $\mu(E) < \sum_k \varepsilon 2^{-k} = \varepsilon$. Un punto $x \notin E$ è fuori da ogni $E_{k, N_k}$, quindi $|f_n(x) - f(x)| < 1/k$ per ogni $n \ge N_k$. La stima non dipende da $x$, dunque $f_n \to f$ uniformemente su $X \setminus E$.
:::

Per $x^n$ gli insiemi della dimostrazione sono espliciti: $x^n \ge 1/k$ per qualche $n \ge N$ esattamente quando $x^N \ge 1/k$, quindi $E_{k, N} = [k^{-1/N}, 1]$.

## Calcolare gli insiemi problematici

La misura $\mu(E_{k, N})$ è la quantità che serve alla dimostrazione. Il pacchetto `examples/N6/simple` la stima su una griglia di $M$ celle, ciascuna di misura $1/M$.

::: algorithm alg:mfn-egorov (L'insieme dove una successione è ancora lontana dal suo limite)
1. dati $f_k$ e $f$ nei punti medi $x_1, \dots, x_M$ di $M$ celle di $[0, 1]$, una tolleranza $\varepsilon$ e indici $N \le K$
2. conta i punti $x_i$ con $|f_k(x_i) - f(x_i)| \ge \varepsilon$ per qualche $k$ con $N \le k \le K$
3. restituisci il rapporto tra il conteggio e $M$
:::

```go file=examples/N6/simple/simple.go region=slow
bad := 0
for _, x := range Midpoints(m) {
    for k := n; k <= kmax; k++ {
        if math.Abs(fk(k, x)-f(x)) >= eps {
            bad++
            break
        }
    }
}
return float64(bad) / float64(m)
```

Per $f_k(x) = x^k$, $\varepsilon = 0.1$ e $M = 100\,000$ restituisce $0.9$, $0.206$ e $0.023$ per $N = 1$, $10$ e $100$. Questi valori coincidono con $1 - 0.1^{1/N}$ fino a tre cifre decimali.

## Misura infinita

Il teorema richiede $\mu(X) < \infty$. Su $\mathbb{R}$ con la misura di Lebesgue, sia $f_n = \mathbf{1}_{[n, n + 1]}$, il gradino mobile della @fig:mfn-sliding-bump. Per ogni $x$, $f_n(x) = 0$ appena $n > x$, quindi $f_n \to 0$ ovunque. Sia $E$ un qualunque insieme misurabile con $m(E) < 1$. Allora $[n, n + 1] \not\subseteq E$ per ogni $n$, quindi qualche $x \notin E$ soddisfa $f_n(x) = 1$. La convergenza non è uniforme fuori da $E$. Nella dimostrazione, ogni insieme $E_{1, N} = [N, \infty)$ ha misura infinita.

::: figure fig:mfn-sliding-bump {fig=n6-mfn-sliding-bump width=0.85}
I gradini $f_n = \mathbf{1}_{[n, n + 1]}$ per $n = 0, 1, 2, 3, 4$, ciascuno in un colore proprio. Ogni gradino ha altezza $1$, ma per un $x$ fissato si ha $f_n(x) = 0$ appena $n > x$.
:::

::: check chk:mfn-egorov
1. Per $f_n(x) = x^n$ su $[0, 1]$, trova $N$ tale che $x^n < 0.01$ per ogni $n \ge N$ e $x \le 0.95$.
2. Sia $f_n = n \mathbf{1}_{(0, 1/n)}$ su $[0, 1]$. Dimostra che $f_n \to 0$ ovunque, e trova insiemi $E$ di misura piccola fuori dai quali la convergenza è uniforme.
:::
