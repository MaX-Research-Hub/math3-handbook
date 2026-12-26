---
title: Esistenza e proprietà
source: content/N3-real-analysis/12-bounded-variation/05-bv-existence.md
source_hash: "a3447ad3"
translator: agent
reviewed_by: ""
---

Un integratore a gradini richiede che $f$ sia continua nei suoi salti, e un integratore regolare funziona con ogni $f$ integrabile secondo Riemann. Per un integratore generale chiediamo meno a $\alpha$ e più a $f$: $\alpha$ a variazione limitata e $f$ continua. Questa coppia è il contesto del resto del capitolo.

## Esistenza

::: theorem thm:bv-rs-exists (Esistenza dell'integrale)
Sia $f$ continua su $[a, b]$ e sia $\alpha \in BV[a, b]$. Allora $\int_a^b f \, d\alpha$ esiste.
:::

::: proof
Supponiamo dapprima che $\alpha$ sia crescente. Sia $\omega(\delta)$ l'estremo superiore di $|f(u) - f(v)|$ al variare di $|u - v| \le \delta$, che tende a $0$ con $\delta$ per il @thm:mcont-heine-cantor. Su un intervallo di lunghezza al più $\delta$ si ha $M_i - m_i \le \omega(\delta)$, quindi
$$ U(f, \alpha, P) - L(f, \alpha, P) = \sum_i (M_i - m_i) \Delta \alpha_i \le \omega(\operatorname{mesh}(P)) \big( \alpha(b) - \alpha(a) \big) . $$
Questa quantità tende a $0$ con la maglia, e la @prop:bv-darboux-criterion dà l'esistenza dell'integrale. Per $\alpha \in BV[a, b]$, il @thm:bv-jordan scrive $\alpha = \alpha(a) + p - n$ con $p$ e $n$ crescenti. Gli integrali rispetto a $p$ e a $n$ esistono, un integratore costante dà $0$, e le somme sono lineari nell'integratore. Quindi $\int f \, d\alpha = \int f \, dp - \int f \, dn$ esiste.
:::

La dimostrazione dà di più nel caso di $\alpha$ crescente: le somme si avvicinano all'integrale entro $\omega(\operatorname{mesh}(P)) (\alpha(b) - \alpha(a))$, qualunque siano i punti scelti.

## Stime e l'integrale come funzionale

::: proposition prop:bv-rs-bound (Stime per l'integrale)
Siano $f$ e $g$ continue su $[a, b]$ e sia $\alpha \in BV[a, b]$.

1. $\big| \int_a^b f \, d\alpha \big| \le \lVert f \rVert_\infty \, V_a^b(\alpha)$.
2. Se $\alpha$ è crescente e $f \le g$, allora $\int_a^b f \, d\alpha \le \int_a^b g \, d\alpha$.
3. Se $\alpha$ è crescente, esiste $\xi \in [a, b]$ tale che $\int_a^b f \, d\alpha = f(\xi) \big( \alpha(b) - \alpha(a) \big)$.
:::

::: proof
1. Ogni somma soddisfa $|S(f, \alpha, P, t)| \le \sum |f(t_i)| \, |\Delta \alpha_i| \le \lVert f \rVert_\infty V(\alpha, P) \le \lVert f \rVert_\infty V_a^b(\alpha)$, e lo stesso vale per il limite.
2. Le somme di $g - f \ge 0$ rispetto a un $\alpha$ crescente sono non negative, e lo è anche il loro limite.
3. Sia $m$ il minimo e $M$ il massimo di $f$. Per il punto 2, $\int f \, d\alpha$ sta tra $m (\alpha(b) - \alpha(a))$ e $M (\alpha(b) - \alpha(a))$. Se $\alpha(b) = \alpha(a)$, va bene qualsiasi $\xi$. Altrimenti il rapporto $\int f \, d\alpha / (\alpha(b) - \alpha(a))$ appartiene a $[m, M]$ e il teorema dei valori intermedi dà $\xi$.
:::

Il punto 1 dice che per $\alpha \in BV[a, b]$ fissato l'applicazione
$$ \Lambda_\alpha(f) = \int_a^b f \, d\alpha $$ {#eq:bv-functional}
è un'applicazione lineare limitata da $C[a, b]$ con la norma del sup a $\mathbb{R}$, con $\lVert \Lambda_\alpha \rVert \le V_a^b(\alpha)$ nel senso della @def:nsp-operator-norm. Un'applicazione lineare limitata è continua, quindi $f_n \to f$ uniformemente implica $\int f_n \, d\alpha \to \int f \, d\alpha$. La @sec:bv-riesz mostra che ogni funzionale lineare limitato su $C[a, b]$ ha questa forma.

::: proposition prop:bv-rs-additive (Additività rispetto agli intervalli)
Sia $f$ continua, sia $\alpha \in BV[a, b]$ e sia $a < c < b$. Allora
$$ \int_a^b f \, d\alpha = \int_a^c f \, d\alpha + \int_c^b f \, d\alpha . $$
:::

::: proof
Per la @prop:bv-additive, $\alpha$ ha variazione limitata su $[a, c]$ e su $[c, b]$, quindi i tre integrali esistono per il @thm:bv-rs-exists. Prendiamo partizioni $P$ di $[a, b]$ che contengano $c$, con punti scelti qualsiasi e con maglia che tende a $0$. Ogni $S(f, \alpha, P, t)$ è la somma di una somma di Riemann-Stieltjes su $[a, c]$ e una su $[c, b]$, con la stessa stima della maglia. Si passa poi al limite.
:::

## Integrazione per parti

::: theorem thm:bv-parts (Integrazione per parti)
Siano $f, \alpha \colon [a, b] \to \mathbb{R}$. Se $\int_a^b f \, d\alpha$ esiste, allora $\int_a^b \alpha \, df$ esiste, e
$$ \int_a^b f \, d\alpha + \int_a^b \alpha \, df = f(b) \alpha(b) - f(a) \alpha(a) . $$ {#eq:bv-parts}
:::

::: proof
Sia $P = \{x_0, \dots, x_m\}$ con punti scelti $t_i$, e poniamo $t_0 = a$ e $t_{m+1} = b$. Raggruppiamo i termini di $S(\alpha, f, P, t) = \sum_{i = 1}^{m} \alpha(t_i) \big( f(x_i) - f(x_{i-1}) \big)$ secondo i valori $f(x_i)$, con una sommazione per parti:
$$ f(b) \alpha(b) - f(a) \alpha(a) - S(\alpha, f, P, t) = \sum_{i = 0}^{m} f(x_i) \big( \alpha(t_{i+1}) - \alpha(t_i) \big) . $$
Per verificare questa identità, osserviamo che $f(x_0) = f(a)$ e $f(x_m) = f(b)$ e confrontiamo i coefficienti di ogni $f(x_i)$ nei due membri. I punti $a = t_0 \le t_1 \le \dots \le t_{m+1} = b$ formano una partizione $Q$ di $[a, b]$, una volta eliminati i punti ripetuti, che danno termini nulli. Il punto $x_i$ appartiene a $[t_i, t_{i+1}]$, quindi si può prendere come punto scelto, e il secondo membro è $S(f, \alpha, Q, x)$. Poiché $t_{i+1} - t_i \le x_{i+1} - x_{i-1}$ per $1 \le i \le m - 1$, mentre $t_1 - t_0 \le x_1 - x_0$ e $t_{m+1} - t_m \le x_m - x_{m-1}$, la maglia di $Q$ è al più il doppio della maglia di $P$. Quando la maglia di $P$ tende a $0$, vi tende anche quella di $Q$, e il secondo membro tende a $\int f \, d\alpha$. Quindi le somme $S(\alpha, f, P, t)$ tendono a $f(b) \alpha(b) - f(a) \alpha(a) - \int f \, d\alpha$.
:::

Per $f$ e $\alpha$ crescenti con $f(a) = \alpha(a) = 0$, la formula è un enunciato sulle aree (@fig:bv-parts). La curva $t \mapsto (\alpha(t), f(t))$ divide il rettangolo $[0, \alpha(b)] \times [0, f(b)]$ in due parti. La parte sotto la curva ha area $\int f \, d\alpha$, e la parte alla sua sinistra ha area $\int \alpha \, df$.

::: figure fig:bv-parts {fig=n3-bv-parts width=0.6}
La curva $t \mapsto (\alpha(t), f(t))$ per $t \in [0, 2]$, con $\alpha(t) = 2t - t^2/2$ e $f(t) = t^2/2 + t/4$. La regione sotto la curva ha area $\int_0^2 f \, d\alpha = 1$, e la regione alla sua sinistra ha area $\int_0^2 \alpha \, df = 4$. Insieme riempiono il rettangolo di area $\alpha(2) f(2) = 2 \cdot 2.5 = 5$.
:::

Con il @thm:bv-rs-exists il teorema dà un secondo caso di esistenza: se $f$ ha variazione limitata e $\alpha$ è continua, allora $\int f \, d\alpha$ esiste. Per $f$ e $\alpha$ regolari, la @prop:bv-smooth-integrator trasforma l'@eq:bv-parts nell'integrazione per parti di N1 (@thm:integration-by-parts).

## Cambio di variabile

::: proposition prop:bv-change-variables (Cambio di variabile)
Sia $\varphi \colon [c, d] \to [a, b]$ continua, strettamente crescente e suriettiva. Se $\int_a^b f \, d\alpha$ esiste, allora
$$ \int_c^d (f \circ \varphi) \, d(\alpha \circ \varphi) = \int_a^b f \, d\alpha . $$
:::

::: proof
Una partizione $s_0 < \dots < s_m$ di $[c, d]$ con punti scelti $\tau_i$ si trasforma nella partizione $x_i = \varphi(s_i)$ di $[a, b]$ con punti scelti $t_i = \varphi(\tau_i)$, e le due somme di Riemann-Stieltjes sono uguali termine per termine. Poiché $\varphi$ è uniformemente continua, la maglia dell'immagine tende a $0$ quando quella di $s$ tende a $0$. Quindi le somme su $[c, d]$ tendono a $\int_a^b f \, d\alpha$.
:::

L'integrale non dipende dal parametro usato. Contano solo l'ordine dei punti e i valori di $\alpha$, e un cambio di variabile crescente non cambia nulla.

::: check chk:bv-existence
1. Usa l'@eq:bv-parts per calcolare $\int_0^3 \lfloor x \rfloor \, dx$ a partire dall'@eq:bv-floor-sum.
2. Sia $\alpha$ crescente su $[0, 1]$ con $\alpha(1) - \alpha(0) = 2$. Dimostra che $\big| \int_0^1 \sin(e^x) \, d\alpha \big| \le 2$.
3. Dimostra che $\int_{-1}^{1} x \, d|x| = 1$ usando la @prop:bv-rs-additive e la @prop:bv-smooth-integrator, e verifica il risultato con l'@eq:bv-parts.
:::
