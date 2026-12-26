---
title: Integrabilità uniforme
source: content/N6-measure/06-convergence-theorems/06-mct-uniform-integrability.md
source_hash: "7279a041"
translator: agent
reviewed_by: ""
---

La convergenza dominata richiede una funzione integrabile sopra l'intera successione. Spesso è chiedere troppo. Su $(0, 1]$, sia
$$ u_n = (n + 1) \, \mathbf{1}_{(1/(n + 1), 1/n]} \qquad (n \ge 1). $$
Allora $u_n \to 0$ in ogni punto e $\int u_n = (n + 1) \big(\frac1n - \frac{1}{n + 1}\big) = \frac1n \to 0$. Quindi gli integrali convergono davvero all'integrale del limite. Ma l'inviluppo più piccolo è $k + 1$ su $(\frac{1}{k + 1}, \frac1k]$, quindi è almeno $\frac1x$, con integrale $\sum_k \frac1k = \infty$. La convergenza dominata non copre questo caso. La condizione di questa sezione sì.

## La definizione

La massa di $|f|$ sopra un livello $M$ è $\int_{\{|f| > M\}} |f| \, d\mu$. Per una sola funzione integrabile $f$ questa massa tende a $0$ per $M \to \infty$, per il @thm:mct-dominated con inviluppo $|f|$. L'integrabilità uniforme richiede che questo avvenga con la stessa rapidità per tutti gli elementi di una famiglia.

::: definition def:mct-uniformly-integrable
Una famiglia $\mathcal{F}$ di funzioni integrabili su $X$ è **uniformemente integrabile** se
$$ \tau(M) = \sup_{f \in \mathcal{F}} \int_{\{|f| > M\}} |f| \, d\mu \to 0 \quad \text{per } M \to \infty. $$ {#eq:mct-tail}
Chiamiamo $\tau$ la funzione di coda di $\mathcal{F}$.
:::

La @fig:mct-tails disegna le funzioni di coda della successione $(u_n)$ e dei picchi $t_n = n \mathbf{1}_{(0, 1/n)}$ della @sec:mct-escape.

::: figure fig:mct-tails {fig=n6-mct-tails width=0.9}
La funzione di coda $\tau(M)$ dell'@eq:mct-tail per due successioni su $(0, 1]$. Per i picchi $t_n$, la massa sopra $M$ di ogni $t_n$ con $n > M$ è tutta la sua massa $1$, quindi $\tau(M) = 1$. Per la successione $u_n$, solo gli $u_n$ con $n + 1 > M$ hanno massa sopra $M$, e le loro masse $\frac1n$ sono piccole, quindi $\tau(M) = \frac{1}{\lfloor M \rfloor}$ per $M \ge 1$.
:::

Quindi $(u_n)$ è uniformemente integrabile e i picchi no. Tre fatti danno altri esempi.

- Una famiglia con inviluppo integrabile $g$ è uniformemente integrabile, poiché $\int_{\{|f| > M\}} |f| \le \int_{\{g > M\}} g \to 0$.
- Se $\mu(X) < \infty$ e $\sup_f \int |f|^2 = C < \infty$, allora la famiglia è uniformemente integrabile. Su $\{|f| > M\}$ si ha $|f| \le \frac{|f|^2}{M}$, quindi $\tau(M) \le \frac{C}{M}$.
- Se $\mu(X) < \infty$, una famiglia uniformemente integrabile ha integrali limitati. Scegli $M$ tale che $\tau(M) \le 1$. Allora $\int |f| \le M \mu(X) + 1$ per ogni $f$ della famiglia.

I picchi mostrano che una maggiorazione degli integrali $\int |f|$ non garantisce l'integrabilità uniforme.

## Il teorema di Vitali

::: theorem thm:mct-vitali (Teorema della convergenza di Vitali)
Sia $\mu(X) < \infty$, sia $(f_n)$ una successione uniformemente integrabile di funzioni misurabili e sia $f$ misurabile con $f_n \to f$ quasi ovunque. Allora $f$ è integrabile e
$$ \int |f_n - f| \, d\mu \to 0, \qquad \text{quindi} \qquad \int f_n \, d\mu \to \int f \, d\mu . $$
:::

::: proof
Per il terzo fatto sopra, $\int |f_n| \le C$ per ogni $n$. Il lemma di Fatou (@thm:mct-fatou) applicato a $|f_n|$ dà $\int |f| \le \liminf_n \int |f_n| \le C$. Quindi $f$ è integrabile.

Per $M > 0$, sia $\varphi_M(y) = \max(-M, \min(y, M))$ la funzione che tronca un numero ai livelli $\pm M$. Allora $|y - \varphi_M(y)| \le |y| \mathbf{1}_{\{|y| > M\}}$, e la disuguaglianza triangolare dà
$$ |f_n - f| \le |f_n| \mathbf{1}_{\{|f_n| > M\}} + |\varphi_M(f_n) - \varphi_M(f)| + |f| \mathbf{1}_{\{|f| > M\}} . $$
Sia $\varepsilon > 0$. Scegli $M$ così grande che $\tau(M) < \varepsilon$ e $\int_{\{|f| > M\}} |f| < \varepsilon$. La seconda scelta è possibile perché $f$ è integrabile. Il termine centrale tende a $0$ quasi ovunque, perché $\varphi_M$ è continua, ed è al più $2M$. Poiché $\mu(X) < \infty$, il @cor:mct-bounded dà $\int |\varphi_M(f_n) - \varphi_M(f)| \to 0$. Quindi
$$ \limsup_n \int |f_n - f| \le \varepsilon + 0 + \varepsilon . $$
Poiché $\varepsilon$ è arbitrario, $\int |f_n - f| \to 0$. Infine, $|\int f_n - \int f| \le \int |f_n - f|$.
:::

Il teorema richiede $\mu(X) < \infty$. Su $[0, \infty)$ gli altopiani $w_n = \frac1n \mathbf{1}_{[0, n]}$ hanno $\tau(M) = 0$ per $M \ge 1$, ma $\int w_n = 1$ e $w_n \to 0$. Vale anche il viceversa: se $\mu(X) < \infty$, $f_n \to f$ quasi ovunque e tutte sono integrabili, allora $\int |f_n - f| \to 0$ implica che $(f_n)$ è uniformemente integrabile (@exr:mct-vitali-converse). Quindi su uno spazio di misura finita, l'integrabilità uniforme è proprio la condizione giusta.

::: check chk:mct-uniform-integrability
1. Trova la funzione di coda della famiglia $\{\mathbf{1}_A : A \in \mathcal{A}\}$ su uno spazio di misura finita.
2. La famiglia $\{n \mathbf{1}_{(0, 1/n^2)} : n \ge 1\}$ su $(0, 1]$ è uniformemente integrabile? Usa il secondo fatto sopra.
3. Perché la dimostrazione del @thm:mct-vitali non funziona per gli altopiani $w_n$?
:::
