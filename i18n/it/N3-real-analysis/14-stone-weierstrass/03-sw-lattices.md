---
title: Reticoli di funzioni
source: content/N3-real-analysis/14-stone-weierstrass/03-sw-lattices.md
source_hash: "b9fe9fb9"
translator: agent
reviewed_by: ""
---

Un'algebra di funzioni è chiusa rispetto a somme e prodotti. La sua chiusura è inoltre chiusa rispetto al massimo e al minimo di due funzioni. Il motivo è che $|t|$ è limite uniforme di polinomi, e N1 ha costruito polinomi di questo tipo senza il teorema di Weierstrass.

## Il valore assoluto di una funzione

N1 ha definito i polinomi $p_n$ tramite l'@eq:fs-sqrt-iteration: $p_0 = 0$ e $p_{n+1}(t) = p_n(t) + \frac12\big(t - p_n(t)^2\big)$. Su $[0, 1]$ crescono con $n$ e tendono a $\sqrt t$. Per il teorema di Dini (@prop:fs-dini) la convergenza è uniforme. L'@exr:fs-sqrt-bound dà la stima
$$ 0 \le \sqrt t - p_n(t) \le \frac{2}{n + 1} \qquad (0 \le t \le 1) . $$ {#eq:sw-sqrt-bound}
Ogni $p_n$ non ha termine costante. Vale per $p_0 = 0$, e se $p_n(0) = 0$ allora $p_{n+1}(0) = 0 + \frac12 (0 - 0) = 0$. La @fig:sw-square-root mostra gli errori.

::: figure fig:sw-square-root {fig=n3-sw-square-root width=0.85}
Gli errori $\sqrt t - p_n(t)$ su $[0, 1]$ per $n = 1$, $2$, $4$, $8$ e $16$, in funzione di $\sqrt t$ per distanziare i punti vicino a $t = 0$. Gli errori massimi sono $0.5$, $0.2590$, $0.1336$, $0.0681$ e $0.0344$. Per $n \ge 2$ si hanno in punti che si avvicinano a $0$ al crescere di $n$. Le linee tratteggiate sono le maggiorazioni $2/(n + 1)$ dell'@eq:sw-sqrt-bound.
:::

::: proposition prop:sw-square-root (La chiusura di un'algebra contiene i valori assoluti)
Sia $A$ una sottoalgebra di $C(K)$. Se $f \in \overline A$, allora $|f| \in \overline A$.
:::

::: proof
Supponiamo prima che $f \in A$ con $M = \lVert f \rVert_\infty > 0$. Scriviamo $p_n(t) = \sum_{k=1}^{m} a_k t^k$, senza termine costante. Allora
$$ g_n = M p_n\Big( \frac{f^2}{M^2} \Big) = \sum_{k=1}^{m} \frac{a_k}{M^{2k - 1}} f^{2k} $$
appartiene ad $A$. In ogni $x \in K$ il numero $t = f(x)^2 / M^2$ appartiene a $[0, 1]$, e $|f(x)| = M \sqrt t$. Per l'@eq:sw-sqrt-bound,
$$ 0 \le |f(x)| - g_n(x) = M \big( \sqrt t - p_n(t) \big) \le \frac{2M}{n + 1} . $$
Quindi $g_n \to |f|$ uniformemente, e $|f| \in \overline A$. Per $f = 0$ l'affermazione vale perché $0 \in A$.

Ora sia $f \in \overline A$. Per la @prop:sw-closure-algebra, $\overline A$ è un'algebra, e la prima parte applicata a $\overline A$ dà $|f| \in \overline{\overline A} = \overline A$.
:::

::: lean prop:sw-square-root
:::

La dimostrazione dà un algoritmo.

::: algorithm alg:sw-square-root (L'iterazione per la radice quadrata)
Entrata: il numero di passi $n$ e i punti $t_1, \dots, t_m$ in $[0, 1]$. Uscita: i valori $p_n(t_i)$ e l'errore massimo $\max_i \big(\sqrt{t_i} - p_n(t_i)\big)$.

1. poni $p(t_i) = 0$ per ogni $i$.
2. ripeti $n$ volte: sostituisci ogni $p(t_i)$ con $p(t_i) + \frac12\big(t_i - p(t_i)^2\big)$.
3. restituisci i valori e il massimo degli errori $\sqrt{t_i} - p(t_i)$.
:::

```go file=examples/N3/approx/approx.go region=sqrt
for k := 0; k < n; k++ {
    for i, t := range ts {
        p[i] += (t - p[i]*p[i]) / 2 // p(k+1) = p(k) + (t - p(k)^2)/2
    }
}
worst := 0.0
for i, t := range ts {
    worst = math.Max(worst, math.Sqrt(t)-p[i]) // the error is >= 0
}
```

Sulla griglia $t_i = i/100000$ gli errori massimi per $n = 1$, $2$, $4$, $8$, $16$, $32$ e $64$ sono $0.5$, $0.25903$, $0.13357$, $0.06808$, $0.03441$, $0.01730$ e $0.00868$. Ogni volta che $n$ raddoppia l'errore si dimezza, quindi l'errore è vicino a $0.55/n$, circa un quarto della limitazione $2/(n + 1)$. La convergenza è lenta, ma alla dimostrazione basta che sia uniforme.

## Massimo e minimo

Per numeri reali $a$ e $b$,
$$ \max(a, b) = \frac{a + b + |a - b|}{2} , \qquad \min(a, b) = \frac{a + b - |a - b|}{2} . $$ {#eq:sw-max-min}
Applichiamo queste identità in ogni punto a due funzioni $f$ e $g$. Le funzioni $\max(f, g)$ e $\min(f, g)$ sono combinazioni lineari di $f$, $g$ e $|f - g|$, come mostra la @fig:sw-lattice-max.

::: figure fig:sw-lattice-max {fig=n3-sw-lattice-max width=0.85}
Due funzioni $f$ e $g$ su $[0, 1]$ (linee sottili) e il loro massimo $\max(f, g) = \frac12 (f + g + |f - g|)$ (linea spessa). Il massimo segue $f$ dove $f \ge g$ e $g$ altrove. Ha punti angolosi dove i grafici si incontrano, quindi non è un polinomio nemmeno quando $f$ e $g$ lo sono.
:::

::: definition def:sw-lattice (Reticolo di funzioni)
Un insieme $L \subseteq C(K)$ è un **reticolo di funzioni** quando $\max(f, g) \in L$ e $\min(f, g) \in L$ per ogni $f, g \in L$.
:::

::: lean def:sw-lattice
:::

Per induzione, un reticolo contiene il massimo e il minimo di ogni famiglia finita dei suoi elementi. Per la @prop:sw-square-root e l'@eq:sw-max-min, la chiusura di una sottoalgebra di $C(K)$ è un reticolo. I polinomi su $[0, 1]$ non formano un reticolo, ma la loro chiusura sì.

## La forma reticolare del teorema

::: theorem thm:sw-lattice (Forma reticolare del teorema di Stone-Weierstrass)
Sia $K$ uno spazio metrico compatto con almeno due punti, e sia $L \subseteq C(K)$ un reticolo di funzioni. Supponiamo che per ogni $x \ne y$ in $K$ e ogni $a, b \in \mathbb{R}$ esista un $h \in L$ con $h(x) = a$ e $h(y) = b$. Allora $L$ è denso in $C(K)$.
:::

::: proof
Sia $f \in C(K)$ e $\varepsilon > 0$. Costruiamo $g \in L$ con $\lVert f - g \rVert_\infty < \varepsilon$ in due passi. Il primo passo produce funzioni che stanno sopra $f - \varepsilon$, e il secondo le spinge sotto $f + \varepsilon$.

Fissiamo $x \in K$. Per ogni $y \in K$ scegliamo $h_y \in L$ con $h_y(x) = f(x)$ e $h_y(y) = f(y)$. Per $y = x$ usiamo un altro punto qualsiasi $z$ di $K$, e chiediamo che $h_x(x) = f(x)$ e $h_x(z) = f(z)$. L'insieme
$$ U_y = \{ t \in K : h_y(t) > f(t) - \varepsilon \} $$
è aperto, poiché $h_y - f$ è continua, e contiene $y$. Gli insiemi $U_y$ coprono lo spazio compatto $K$, quindi un numero finito di essi, $U_{y_1}, \dots, U_{y_m}$, lo copre (@fig:sw-proof-cover). Poniamo $g_x = \max(h_{y_1}, \dots, h_{y_m})$. Allora $g_x \in L$, $g_x(x) = f(x)$ e $g_x(t) > f(t) - \varepsilon$ per ogni $t \in K$, poiché $t$ appartiene a qualche $U_{y_j}$.

L'insieme
$$ V_x = \{ t \in K : g_x(t) < f(t) + \varepsilon \} $$
è aperto e contiene $x$. Un numero finito di questi insiemi, $V_{x_1}, \dots, V_{x_k}$, copre $K$. Poniamo $g = \min(g_{x_1}, \dots, g_{x_k})$. Allora $g \in L$. Ogni $g_{x_i}$ supera $f - \varepsilon$, quindi $g > f - \varepsilon$. Ogni $t$ appartiene a qualche $V_{x_i}$, quindi $g(t) \le g_{x_i}(t) < f(t) + \varepsilon$. Dunque $|f(t) - g(t)| < \varepsilon$ per ogni $t$. La funzione continua $|f - g|$ raggiunge il suo massimo su $K$ (@thm:mcont-extreme-value), quindi $\lVert f - g \rVert_\infty < \varepsilon$.
:::

::: lean thm:sw-lattice
:::

::: figure fig:sw-proof-cover {fig=n3-sw-proof-cover width=0.85}
Il primo passo della dimostrazione del @thm:sw-lattice su $K = [0, 1]$, per un punto fissato $x$. Ogni $h_{y_j}$ coincide con $f$ in $x$ e in $y_j$. Le barre sotto l'asse, negli stessi colori delle curve, indicano gli insiemi aperti $U_{y_j}$ dove $h_{y_j} > f - \varepsilon$; la fascia tra $f - \varepsilon$ e $f + \varepsilon$ è colorata. I tre insiemi coprono $[0, 1]$, e il massimo delle tre funzioni sta sopra $f - \varepsilon$.
:::

::: check chk:sw-lattices
1. Calcola $p_3$ e l'errore $\sqrt t - p_3(t)$ in $t = \frac14$.
2. Scrivi $\max(f, g, h)$ usando due volte il massimo di due funzioni. Dimostra che $\min(f, g) = -\max(-f, -g)$.
3. L'insieme delle funzioni crescenti in $C[0, 1]$ è un reticolo? Soddisfa la condizione del @thm:sw-lattice?
:::
