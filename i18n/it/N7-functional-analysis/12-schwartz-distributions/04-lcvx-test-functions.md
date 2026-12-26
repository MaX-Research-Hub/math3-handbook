---
title: Funzioni test
source: content/N7-functional-analysis/12-schwartz-distributions/04-lcvx-test-functions.md
source_hash: "77862952"
translator: agent
reviewed_by: ""
---

Una distribuzione agisce su funzioni lisce che si annullano all'esterno di un insieme compatto. Questa sezione le costruisce e mostra che approssimano le funzioni integrabili e quelle continue.

## La funzione a campana

Una funzione analitica che si annulla su un intervallo si annulla dappertutto, quindi una funzione liscia non nulla con supporto compatto non è analitica. La funzione $e^{-1/t}$ ne dà una.

::: proposition prop:lcvx-bump (La funzione a campana)
Sia $h(t) = e^{-1/t}$ per $t > 0$ e $h(t) = 0$ per $t \le 0$.

1. La funzione $h$ ha derivate di ogni ordine su $\mathbb{R}$. Per $t > 0$, $h^{(k)}(t) = P_k(1/t) \, e^{-1/t}$ con un polinomio $P_k$ di grado $2 k$, e $h^{(k)}(t) = 0$ per $t \le 0$.
2. La funzione $\psi(x) = h(1 - |x|^2)$ su $\mathbb{R}^n$ ha derivate di ogni ordine. È positiva per $|x| < 1$, è $0$ per $|x| \ge 1$, e $\psi(0) = 1/e$.
:::

::: proof
Parte 1. Sia $P_0 = 1$ e $P_{k+1}(s) = s^2 \big( P_k(s) - P_k'(s) \big)$. Con $s = 1/t$ e $ds/dt = -s^2$, la derivata di $P_k(s) e^{-s}$ è $-s^2 (P_k'(s) - P_k(s)) e^{-s} = P_{k+1}(s) e^{-s}$. Quindi la formula vale per $t > 0$ per induzione. In $t = 0$, supponi che $h^{(k)}(0) = 0$. Il rapporto incrementale da destra è $h^{(k)}(t)/t = s P_k(s) e^{-s} \to 0$ per $s \to \infty$, e quello da sinistra è $0$. Quindi $h^{(k+1)}(0) = 0$.

La parte 2 segue dalla regola della catena e dal fatto che $h(t) > 0$ esattamente per $t > 0$.
:::

::: lean prop:lcvx-bump
:::

Su $\mathbb{R}$, $\psi(x) = e^{-1/(1 - x^2)}$ per $|x| < 1$. Intorno a $0$, $\psi(x) = e^{-1} e^{-x^2 - x^4 - \cdots}$, quindi $\psi'(0) = 0$ e $\psi''(0) = -2/e$. La @fig:lcvx-bump mostra $\psi$ e le sue prime due derivate.

::: figure fig:lcvx-bump {fig=n7-lcvx-bump width=0.95}
La funzione a campana $\psi$ su $\mathbb{R}$, la sua derivata prima e la sua derivata seconda, su $[-1.2, 1.2]$. Tutte e tre si annullano fuori da $[-1, 1]$.
:::

La funzione $\psi((x - a)/r)$ è positiva esattamente sulla palla $B(a, r)$.

## Lo spazio delle funzioni test

Il supporto $\operatorname{supp} f$ di una funzione continua $f$ su $\Omega$ è la chiusura in $\Omega$ dell'insieme dove $f \ne 0$, come in G1.

::: definition def:lcvx-test-function (Funzioni test)
Una **funzione liscia con supporto compatto** su $\Omega$ è una funzione $\varphi \in C^\infty(\Omega)$ il cui supporto è un sottoinsieme compatto di $\Omega$. Queste funzioni formano lo spazio $C_c^\infty(\Omega)$. Per un insieme compatto $K \subseteq \Omega$, $\mathcal{D}_K$ è il sottospazio delle $\varphi$ con $\operatorname{supp} \varphi \subseteq K$, con le norme
$$ p_m(\varphi) = \max_{|\alpha| \le m} \sup_{x \in \Omega} |\partial^\alpha \varphi(x)| \qquad (m = 0, 1, 2, \ldots) . $$ {#eq:lcvx-pm}
Lo **spazio delle funzioni test** $\mathcal{D}(\Omega)$ è $C_c^\infty(\Omega)$ con questa convergenza: $\varphi_j \to \varphi$ in $\mathcal{D}(\Omega)$ se esiste un insieme compatto $K \subseteq \Omega$ con $\operatorname{supp} \varphi_j \subseteq K$ per ogni $j$, e $\partial^\alpha \varphi_j \to \partial^\alpha \varphi$ uniformemente per ogni multi-indice $\alpha$.
:::

::: lean def:lcvx-test-function
:::

Quindi $\varphi_j \to \varphi$ in $\mathcal{D}(\Omega)$ esattamente quando tutte le $\varphi_j$ e $\varphi$ appartengono a un $\mathcal{D}_K$ e convergono nella sua topologia. Ogni $\mathcal{D}_K$ è uno spazio di Fréchet, con la dimostrazione dell'@exr:lcvx-smooth-complete con le derivate parziali.

Per esempio, $\frac1j \psi \to 0$ in $\mathcal{D}(\mathbb{R})$. Le funzioni $\theta_j(x) = \psi(x - j)$ tendono a $0$ in ogni punto $x$, ma non convergono in $\mathcal{D}(\mathbb{R})$, poiché i supporti $[j - 1, j + 1]$ non sono contenuti in uno stesso insieme compatto.

## Nessuna norma dà la convergenza

Il secondo esempio mostra perché $\mathcal{D}(\Omega)$ non ha una norma. Sia $\lVert \cdot \rVert$ una qualsiasi norma su $C_c^\infty(\Omega)$. Scegli punti $x_k \in \Omega$ che escono da ogni sottoinsieme compatto di $\Omega$, e raggi $r_k > 0$ con $\overline{B}(x_k, r_k) \subseteq \Omega$. Sia $\psi_k(x) = \psi((x - x_k)/r_k)$, e sia
$$ \theta_k = \frac{1}{k \, \lVert \psi_k \rVert} \, \psi_k . $$
Allora $\lVert \theta_k \rVert = 1/k \to 0$. Ma $\theta_k(x_k) > 0$, quindi i supporti delle $\theta_k$ non sono contenuti in uno stesso sottoinsieme compatto di $\Omega$, e $\theta_k$ non converge a $0$ in $\mathcal{D}(\Omega)$. Quindi la convergenza in $\mathcal{D}(\Omega)$ non è la convergenza di nessuna norma.

Schwartz diede a $\mathcal{D}(\Omega)$ una topologia localmente convessa le cui successioni convergenti sono quelle della @def:lcvx-test-function, e questa topologia non è indotta da nessuna metrica [@rudin1991]. Questo capitolo usa solo le successioni.

## Mollificatori

Sia $\rho = \psi / \int \psi$ su $\mathbb{R}^n$, e $\rho_\varepsilon(x) = \varepsilon^{-n} \rho(x/\varepsilon)$. Allora $\rho_\varepsilon \ge 0$, $\rho_\varepsilon = 0$ per $|x| \ge \varepsilon$, e $\int \rho_\varepsilon = 1$. Questo è il mollificatore (@def:lsp-mollifier), che qui si scrive $\rho_\varepsilon$ perché $\varphi$ è una funzione test. Per un insieme $A$, sia $A_\varepsilon$ l'insieme dei punti a distanza al più $\varepsilon$ da $A$.

::: theorem thm:lcvx-mollifier-density (Mollificatori e densità)
1. Sia $g$ integrabile su ogni sottoinsieme compatto di $\mathbb{R}^n$. Allora $g * \rho_\varepsilon \in C^\infty(\mathbb{R}^n)$ e $\partial^\alpha (g * \rho_\varepsilon) = g * \partial^\alpha \rho_\varepsilon$. Se $g = 0$ quasi ovunque all'esterno di un insieme $A$, allora $g * \rho_\varepsilon = 0$ all'esterno di $A_\varepsilon$.
2. Sia $\varphi$ continua con supporto compatto in $\mathbb{R}^n$. Allora $\varphi * \rho_\varepsilon \to \varphi$ uniformemente per $\varepsilon \to 0$. Se $\varphi \in C_c^\infty(\mathbb{R}^n)$, allora $\partial^\alpha (\varphi * \rho_\varepsilon) \to \partial^\alpha \varphi$ uniformemente per ogni $\alpha$, quindi $\varphi * \rho_\varepsilon \to \varphi$ in $\mathcal{D}(\mathbb{R}^n)$.
3. Sia $1 \le p < \infty$. Allora $C_c^\infty(\Omega)$ è denso in $L^p(\Omega)$. Ogni funzione continua con supporto compatto in $\Omega$ è limite uniforme di funzioni in $C_c^\infty(\Omega)$ con supporti contenuti in un sottoinsieme compatto di $\Omega$.
:::

::: proof
Parte 1. Deriva $\int g(y) \, \rho_\varepsilon(x - y) \, dy$ sotto il segno di integrale (@thm:mct-parameter-derivative), come dopo la @prop:lsp-mollify. Vicino a $x_0$ la funzione dominante è $|g(y)| \sup |\partial_j \rho_\varepsilon|$ su $|y - x_0| \le \varepsilon + 1$. Se $x \notin A_\varepsilon$, allora $\rho_\varepsilon(x - y) = 0$ per $y \in A$.

Parte 2. Poiché $\int \rho_\varepsilon = 1$,
$$ |\varphi * \rho_\varepsilon(x) - \varphi(x)| \le \int |\varphi(x - y) - \varphi(x)| \, \rho_\varepsilon(y) \, dy \le \sup_{|y| \le \varepsilon, \ z \in \mathbb{R}^n} |\varphi(z - y) - \varphi(z)| , $$
che tende a $0$ perché $\varphi$ è uniformemente continua. Per $\varphi$ liscia, derivando $\int \varphi(x - y) \, \rho_\varepsilon(y) \, dy$ ottieni $\partial^\alpha (\varphi * \rho_\varepsilon) = (\partial^\alpha \varphi) * \rho_\varepsilon \to \partial^\alpha \varphi$ uniformemente. Per $\varepsilon \le 1$ tutti i supporti sono contenuti in $(\operatorname{supp} \varphi)_1$.

Parte 3. N6 ha dimostrato la densità per $\Omega = \mathbb{R}^n$ con il @thm:lsp-dense. Per un $\Omega$ generale, sia $K_j$ l'insieme degli $x \in \Omega$ con $|x| \le j$ e distanza almeno $1/j$ da $\mathbb{R}^n \setminus \Omega$; per $\Omega = \mathbb{R}^n$, $K_j$ è la palla $|x| \le j$. I $K_j$ sono compatti, crescono e la loro unione è $\Omega$. Sia $f \in L^p(\Omega)$ e $\eta > 0$. Per la convergenza dominata, $g = f \mathbf{1}_{K_j}$ soddisfa $\lVert f - g \rVert_p < \eta$ per qualche $j$. Per la parte 1 e la @prop:lsp-mollify, per $\varepsilon < 1/(2 j)$ abbastanza piccolo la funzione $g * \rho_\varepsilon$ è liscia con supporto in $(K_j)_\varepsilon \subseteq \Omega$, e $\lVert g * \rho_\varepsilon - g \rVert_p < \eta$. Per $\varphi$ continua con supporto compatto $K \subseteq \Omega$, prendi $\varepsilon$ minore della metà della distanza da $K$ a $\mathbb{R}^n \setminus \Omega$ (qualsiasi $\varepsilon$ se $\Omega = \mathbb{R}^n$) e usa la parte 2.
:::

::: lean thm:lcvx-mollifier-density
:::

La @fig:lcvx-mollifier mostra la parte 1 per una funzione a gradini con tre salti. Ogni funzione mollificata differisce dalla funzione a gradini solo a distanza minore di $\varepsilon$ dai salti.

::: figure fig:lcvx-mollifier {fig=n7-lcvx-mollifier width=0.95}
La funzione a gradini che vale $1$ su $[-1, 0)$, $2$ su $[0, 1)$ e $0$ altrove, e le sue versioni mollificate $g * \rho_\varepsilon$ per $\varepsilon = 0.5$, $0.2$ e $0.05$.
:::

Su un computer, una funzione è un elenco di valori campionati su una griglia, e il mollificatore diventa un elenco di pesi con somma $1$.

::: algorithm alg:lcvx-mollify (Mollificare una funzione campionata)
1. in ingresso i campioni $g_i$ di una funzione nei punti $a + i h$ per $0 \le i < N$, e un'ampiezza $\varepsilon \ge h$
2. poni $M = \lfloor \varepsilon / h \rfloor$ e $w_m = \psi(m h / \varepsilon)$ per $|m| \le M$
3. dividi ogni $w_m$ per $\sum_m w_m$, in modo che i pesi abbiano somma $1$
4. per ogni $i$, poni $s_i = \sum_{|m| \le M} w_m \, g_{i - m}$, dove $g_{i - m} = 0$ all'esterno della griglia
5. restituisci i campioni $s_i$
:::

```go file=examples/N7/distrib/distrib.go region=mollify
m := int(eps / h)
w := make([]float64, 2*m+1)
sum := 0.0
for k := -m; k <= m; k++ {
    w[k+m] = Bump(float64(k) * h / eps)
    sum += w[k+m]
}
s := make([]float64, len(g))
for i := range g {
    for k := -m; k <= m; k++ {
        if j := i - k; j >= 0 && j < len(g) {
            s[i] += w[k+m] / sum * g[j]
        }
    }
}
return s
```

Il passo 3 è la forma discreta di $\int \rho_\varepsilon = 1$.

::: check chk:lcvx-test-functions
1. Calcola $P_1$ e $P_2$ nella @prop:lcvx-bump.
2. La successione $\varphi_j(x) = \psi(x) \sin(j x)/j$ converge in $\mathcal{D}(\mathbb{R})$? E $\varphi_j(x) = \psi(x) \sin(j x)/j^5$?
3. Trova una funzione test su $\mathbb{R}$ che sia positiva esattamente su $(0, 1) \cup (2, 3)$.
:::
