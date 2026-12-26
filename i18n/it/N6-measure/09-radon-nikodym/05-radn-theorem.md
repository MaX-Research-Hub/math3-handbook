---
title: Il teorema di Radon-Nikodym
source: content/N6-measure/09-radon-nikodym/05-radn-theorem.md
source_hash: "6c41403b"
translator: agent
reviewed_by: ""
---

Come si può trovare una densità $g$ di $\nu$ rispetto a $\mu$, quando esiste? Su un intervallo piccolo $I$ attorno a $x$, $\nu(I) = \int_I g \, d\mu \approx g(x) \mu(I)$. Quindi i rapporti $\nu(I) / \mu(I)$ su intervalli sempre più piccoli dovrebbero tendere a $g(x)$. La @fig:radn-ratios mostra questo sugli intervalli diadici $I = (k 2^{-n}, (k + 1) 2^{-n}]$.

::: figure fig:radn-ratios {fig=n6-radn-ratios width=0.95}
La misura $\nu = g \cdot m$ su $[0, 1]$, con $g(x) = 1 + 0.8 \sin 2\pi x$. Le funzioni a gradini sono i rapporti $\nu(I) / m(I)$ sugli intervalli diadici di lunghezza $2^{-n}$, per $n = 2$, $4$ e $6$. Al crescere di $n$ si avvicinano a $g$, disegnata con una curva sottile.
:::

::: algorithm alg:radn-dyadic (Rapporti diadici di due misure)
1. date le funzioni di ripartizione $F$ di $\nu$ e $M$ di $\mu$ su $[0, 1]$, un punto $x \in (0, 1]$ e un livello $n$
2. poni $k = \lceil 2^n x \rceil - 1$, $s = k 2^{-n}$ e $t = (k + 1) 2^{-n}$
3. restituisci $(F(t) - F(s)) / (M(t) - M(s))$, il rapporto $\nu(I) / \mu(I)$ su $I = (s, t]$
:::

```go file=examples/N6/radon/radon.go region=dyadic
// x lies in (k w, (k+1) w], with w = 2^-n
w := math.Ldexp(1, -n)
k := math.Ceil(x/w) - 1
s, t := k*w, (k+1)*w
return (F(t) - F(s)) / (M(t) - M(s))
```

Per $\mu = m$ e una densità continua i rapporti tendono a $g(x)$ in ogni punto, per il teorema del valor medio per gli integrali. Per $\mu = m$ e una densità integrabile tendono a $g(x)$ quasi ovunque. È il teorema di differenziazione di Lebesgue, dimostrato nel Capitolo 10. Qui dimostriamo che la densità esiste, per un'altra strada.

::: theorem thm:radn-radon-nikodym (Teorema di Radon-Nikodym)
Siano $\mu$ e $\nu$ misure σ-finite su $(X, \mathcal{A})$ con $\nu \ll \mu$. Allora esiste una funzione misurabile $g : X \to [0, \infty)$ tale che
$$ \nu(A) = \int_A g \, d\mu \qquad (A \in \mathcal{A}) , $$ {#eq:radn-rn}
e due funzioni con questa proprietà sono uguali $\mu$-quasi ovunque. Se $\nu$ è una misura con segno tale che $\nu \ll \mu$, allora l'@eq:radn-rn vale per una funzione $g$ integrabile rispetto a $\mu$ e unica $\mu$-quasi ovunque.
:::

::: proof
Siano dapprima $\mu$ e $\nu$ finite, e poniamo $\rho = \mu + \nu$. Per $f \in L^2(\rho)$, la disuguaglianza di Hölder (@thm:lsp-holder) dà
$$ \Big| \int f \, d\nu \Big| \le \int |f| \, d\rho \le \rho(X)^{1/2} \Big( \int f^2 \, d\rho \Big)^{1/2} . $$
Un insieme di misura $\rho$ nulla ha anche misura $\nu$ nulla, quindi $\Lambda f = \int f \, d\nu$ è un funzionale lineare limitato ben definito su $L^2(\rho)$. Per la @prop:lsp-l2-functional esiste $h \in L^2(\rho)$ con $\int f \, d\nu = \int f h \, d\rho$ per ogni $f \in L^2(\rho)$. Per $f = \mathbf{1}_A$ questo dice che $0 \le \nu(A) = \int_A h \, d\rho \le \rho(A)$. Con $A = \{h < 0\}$ e $A = \{h > 1\}$ vediamo che questi insiemi hanno misura $\rho$ nulla, quindi possiamo supporre $0 \le h \le 1$. Poiché $\rho = \mu + \nu$,
$$ \int f (1 - h) \, d\nu = \int f h \, d\mu . $$ {#eq:radn-von-neumann}
Questo vale per ogni $f \ge 0$ misurabile e limitata. Per il @thm:mct-monotone, applicato a $\min(f, j)$, vale per ogni $f \ge 0$ misurabile.

Sia $Z = \{h = 1\}$. Con $f = \mathbf{1}_Z$, l'@eq:radn-von-neumann dà $0 = \int_Z h \, d\mu = \mu(Z)$, quindi anche $\nu(Z) = 0$. Ora prendi $f = \mathbf{1}_{A \setminus Z} / (1 - h)$. Il primo membro dell'@eq:radn-von-neumann è $\nu(A \setminus Z) = \nu(A)$, mentre il secondo è $\int_A g \, d\mu$ con $g = h / (1 - h)$ fuori da $Z$ e $g = 0$ su $Z$.

Nel caso σ-finito, spezziamo $X$ in insiemi disgiunti $X_k$ di misura $\mu$ finita e di misura $\nu$ finita. Il caso finito dà $g_k$ su ogni $X_k$. Allora $g = \sum_k g_k \mathbf{1}_{X_k}$ soddisfa l'@eq:radn-rn, per l'additività numerabile di entrambi i membri. L'unicità e il caso di una $\nu$ con segno sono nell'@exr:radn-rn-proof.
:::

Questa dimostrazione è di von Neumann. La @fig:radn-von-neumann la segue per $\mu = m$ e $\nu = 2x \, dx$ su $[0, 1]$. Qui $\rho$ ha densità $1 + 2x$, la funzione che rappresenta $\Lambda$ è $h = \frac{2x}{1 + 2x}$ e $g = \frac{h}{1 - h} = 2x$.

::: figure fig:radn-von-neumann {fig=n6-radn-von-neumann width=0.95}
La dimostrazione di von Neumann per $\mu = m$ e $\nu = 2x \, dx$ su $[0, 1]$. A sinistra: le densità $1$ di $\mu$, $2x$ di $\nu$ e $1 + 2x$ di $\rho = \mu + \nu$. A destra: la funzione $h = \frac{2x}{1 + 2x}$ con $\int f \, d\nu = \int f h \, d\rho$, che resta compresa tra $0$ e $1$, e la densità $g = \frac{h}{1 - h} = 2x$.
:::

::: definition def:radn-derivative (Derivata di Radon-Nikodym)
La funzione $g$ del @thm:radn-radon-nikodym è la **derivata di Radon-Nikodym** di $\nu$ rispetto a $\mu$, e si scrive $\frac{d\nu}{d\mu}$. È definita a meno dell'uguaglianza $\mu$-quasi ovunque.
:::

::: pitfall pit:radn-counting (La misura $\mu$ deve essere σ-finita)
Sia $\kappa$ la misura di conteggio sugli insiemi di Borel di $[0, 1]$. Solo $\emptyset$ ha misura $\kappa$ nulla, quindi $m \ll \kappa$. Se $m = g \cdot \kappa$, allora $0 = m(\{x\}) = g(x)$ per ogni $x$, quindi $m = 0$, ed è falso. La misura di conteggio su $[0, 1]$ non è σ-finita.
:::

Le derivate obbediscono alle regole suggerite dalla notazione.

::: proposition prop:radn-chain-rule (Regola della catena)
Siano $\lambda$, $\nu$ e $\mu$ misure σ-finite con $\lambda \ll \nu \ll \mu$.

1. Per ogni $f \ge 0$ misurabile, $\int f \, d\nu = \int f \frac{d\nu}{d\mu} \, d\mu$.
2. $\lambda \ll \mu$ e $\frac{d\lambda}{d\mu} = \frac{d\lambda}{d\nu} \frac{d\nu}{d\mu}$ quasi ovunque rispetto a $\mu$.
:::

::: proof
La parte 1 è l'@eq:mct-density per $\nu = \frac{d\nu}{d\mu} \cdot \mu$. Per la parte 2, un insieme di misura $\mu$ nulla ha misura $\nu$ nulla, e quindi misura $\lambda$ nulla. Per la parte 1 con $f = \mathbf{1}_A \frac{d\lambda}{d\nu}$, si ha $\lambda(A) = \int_A \frac{d\lambda}{d\nu} \, d\nu = \int_A \frac{d\lambda}{d\nu} \frac{d\nu}{d\mu} \, d\mu$. L'unicità nel @thm:radn-radon-nikodym conclude la dimostrazione.
:::

::: check chk:radn-theorem
1. Calcola $\frac{d\nu}{dm}$ per $\nu(A) = \int_A e^{-x} \, dx$ su $[0, \infty)$ e calcola $\frac{dm}{d\nu}$.
2. Nella dimostrazione di von Neumann, perché il funzionale $\Lambda$ è ben definito su $L^2(\rho)$, i cui elementi sono classi di funzioni?
3. Siano $\mu$ e $\nu$ finite con $\nu \le \mu$. Dimostra che $0 \le \frac{d\nu}{d\mu} \le 1$ quasi ovunque.
:::
