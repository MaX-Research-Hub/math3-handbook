---
title: Funzioni semplici
source: content/N6-measure/04-measurable-functions/03-mfn-simple.md
source_hash: "9747b512"
translator: agent
reviewed_by: ""
---

Le scale a gradini della @fig:mfn-opening assumono solo un numero finito di valori. Funzioni così sono i mattoni dell'integrale: il Capitolo 5 assegna a ciascuna un'area e poi passa al limite.

## Le funzioni semplici e la loro forma standard

::: definition def:mfn-simple (Funzione semplice)
Una **funzione semplice** su uno spazio misurabile $(X, \mathcal{A})$ è una funzione misurabile $\varphi : X \to \mathbb{R}$ che assume solo un numero finito di valori. Se $a_1, \dots, a_k$ sono i suoi valori distinti e $A_i = \{\varphi = a_i\}$, allora
$$ \varphi = \sum_{i=1}^k a_i \mathbf{1}_{A_i} , $$
dove gli insiemi $A_i$ sono misurabili, disgiunti e ricoprono $X$. Questa somma è la **forma standard di una funzione semplice**.
:::

La stessa funzione ha molte altre forme. Prendi $\varphi = \mathbf{1}_{[0, 2]} + 2 \cdot \mathbf{1}_{[1, 3]}$ su $\mathbb{R}$. Vale $1$ su $[0, 1)$, poi $3$ su $[1, 2]$, poi $2$ su $(2, 3]$ e $0$ altrove. Quindi la sua forma standard è
$$ \varphi = 0 \cdot \mathbf{1}_{(-\infty, 0) \cup (3, \infty)} + 1 \cdot \mathbf{1}_{[0, 1)} + 2 \cdot \mathbf{1}_{(2, 3]} + 3 \cdot \mathbf{1}_{[1, 2]} . $$
In generale, una somma $\sum_{j=1}^m c_j \mathbf{1}_{E_j}$ con $E_j$ misurabili è semplice. È misurabile per il @thm:mfn-operations e i suoi valori sono tra le $2^m$ somme $\sum_{j \in J} c_j$ con $J \subseteq \{1, \dots, m\}$. Viceversa ogni funzione semplice ha la sua forma standard. Somme, prodotti, massimi e minimi di funzioni semplici sono semplici.

Una funzione semplice non è necessariamente una funzione a gradini. L'indicatrice $\mathbf{1}_{\mathbb{Q}}$ dei razionali è semplice, con forma standard $1 \cdot \mathbf{1}_{\mathbb{Q}} + 0 \cdot \mathbf{1}_{\mathbb{R} \setminus \mathbb{Q}}$, ma nessuna funzione a gradini su un intervallo coincide con questa funzione.

## L'approssimazione a gradini

Per $y \in [0, \infty]$ e $n \ge 1$ sia $s_n(y)$ il più grande multiplo di $2^{-n}$ minore o uguale a $y$, troncato a $n$:
$$ s_n(y) = \min\big(n, \ 2^{-n} \lfloor 2^n y \rfloor\big), \qquad s_n(\infty) = n . $$
Per $y = 0.7$ si ottiene $s_1 = 0.5$, $s_2 = 0.5$ e $s_3 = 0.625$. Per $y = 2.5$ si ottiene $s_1 = 1$, $s_2 = 2$ e $s_3 = 2.5$, e il troncamento a $n$ agisce per $n = 1, 2$.

::: theorem thm:mfn-simple-approx (Approssimazione con funzioni semplici)
Sia $f : X \to [0, \infty]$ misurabile e sia $\varphi_n = s_n \circ f$. Allora ogni $\varphi_n$ è semplice e
$$ 0 \le \varphi_1 \le \varphi_2 \le \dots \le f , \qquad \varphi_n(x) \to f(x) \text{ per ogni } x . $$
Su ogni insieme dove $f \le M$ per un $M$ reale, la convergenza è uniforme.
:::

::: proof
La funzione $s_n$ assume i valori $k 2^{-n}$ per $0 \le k \le n 2^n$. È crescente, quindi è misurabile secondo Borel per la @prop:mfn-continuous-borel, e $\varphi_n$ è semplice per la @prop:mfn-composition. Esplicitamente,
$$ \varphi_n = \sum_{k=0}^{n 2^n - 1} \frac{k}{2^n} \mathbf{1}_{\{k 2^{-n} \le f < (k + 1) 2^{-n}\}} + n \mathbf{1}_{\{f \ge n\}} . $$

La successione cresce. Per un reale $a$ si ha $2 \lfloor a \rfloor \le \lfloor 2a \rfloor$, poiché $2 \lfloor a \rfloor$ è un intero minore o uguale a $2a$. Con $a = 2^n y$ questo dà $2^{-n} \lfloor 2^n y \rfloor \le 2^{-n-1} \lfloor 2^{n+1} y \rfloor$. Inoltre $n \le n + 1$, quindi $s_n(y) \le s_{n+1}(y)$. Per costruzione, $s_n(y) \le y$.

In un punto con $f(x) < n$ il troncamento non agisce e $0 \le f(x) - \varphi_n(x) < 2^{-n}$. Se $f(x) < \infty$, questo vale per ogni $n > f(x)$, quindi $\varphi_n(x) \to f(x)$. Se $f(x) = \infty$, allora $\varphi_n(x) = n \to \infty$. Su un insieme dove $f \le M$, per ogni $n > M$ l'errore è inferiore a $2^{-n}$ in tutti i punti insieme.
:::

La @fig:mfn-staircase mostra la dimostrazione all'opera per un $n$ fissato. L'immagine è tagliata in fasce e $\varphi_n$ è costante sulla controimmagine di ogni fascia.

::: figure fig:mfn-staircase {fig=n6-mfn-staircase width=0.95}
La funzione $f(x) = 1 + \sin(3x)/2 + x/4$ su $[0, 3]$ con le fasce $[k/4, (k+1)/4)$ di altezza $2^{-2}$. Sotto l'asse è disegnato l'insieme dove $\varphi_2 = k/4$ per $k = 3, 4, \dots, 8$. L'insieme $\{\varphi_2 = 5/4\}$ ha tre pezzi.
:::

Per un reale $f$ misurabile, applica il teorema a $f^+$ e $f^-$. Le differenze $\varphi_n^+ - \varphi_n^-$ sono semplici, convergono a $f$ in ogni punto e soddisfano $|\varphi_n^+ - \varphi_n^-| \le |f|$. Quindi ogni funzione misurabile è limite puntuale di funzioni semplici e ogni funzione limitata è limite uniforme.

## Calcolare la scala a gradini

La funzione `Stair` del pacchetto `examples/N6/simple` calcola $s_n(y)$. Il pacchetto campiona una funzione nei punti medi di $M$ celle uguali di $[0, 1]$ e verifica in quei punti le due affermazioni del @thm:mfn-simple-approx.

::: algorithm alg:mfn-staircase (Le scale a gradini di una funzione su una griglia)
1. data $f \ge 0$ nei punti $x_1, \dots, x_M$ e un passo massimo $N$
2. per $n = 1, \dots, N$
3. | in ogni punto poni $\varphi_n(x_i) = \min(n, 2^{-n} \lfloor 2^n f(x_i) \rfloor)$
4. | verifica $\varphi_{n-1}(x_i) \le \varphi_n(x_i) \le f(x_i)$, con $\varphi_0 = 0$
5. | dove $f(x_i) < n$, verifica $f(x_i) - \varphi_n(x_i) \le 2^{-n}$
:::

Il passo 3 è

```go file=examples/N6/simple/simple.go region=stair
if y >= float64(n) {
    return float64(n)
}
step := math.Ldexp(1, -n) // 2^-n
return step * math.Floor(y/step)
```

I test eseguono le verifiche per $\sqrt{x}$, $1/x$, $1 + \sin(20 x)$ e $\lfloor 3x \rfloor$ con $M = 1000$ e $N = 12$. Per $f(x) = 1/x$ trovano anche la misura dell'insieme dove $f - \varphi_n > 2^{-n}$. Questo è l'insieme dove $1/x > n + 2^{-n}$, di misura $1/(n + 2^{-n})$. Tende a $0$, ma la convergenza non è uniforme, poiché $f$ non è limitata.

::: check chk:mfn-simple
1. Scrivi $\varphi = 3 \cdot \mathbf{1}_{[0, 2]} - \mathbf{1}_{[1, 4]}$ in forma standard.
2. Per $f(x) = x$ su $[0, 3]$, disegna $\varphi_1$ e $\varphi_2$.
3. Perché nel teorema serve $\varphi_n \le f$ e non solo $\varphi_n \to f$?
:::
