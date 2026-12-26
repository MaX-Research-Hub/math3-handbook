---
title: Il valore atteso condizionato
source: content/N6-measure/09-radon-nikodym/07-radn-conditional.md
source_hash: "30f89a91"
translator: agent
reviewed_by: ""
---

Dividi $[0, 1]$ nelle quattro celle $[0, 0.2)$, $[0.2, 0.5)$, $[0.5, 0.7)$ e $[0.7, 1]$, e sia $\mathcal{G}$ la σ-algebra delle unioni di celle. Una funzione è $\mathcal{G}$-misurabile esattamente quando è costante su ogni cella. Sostituisci $f(x) = 1 + \sin 2\pi x + x$ su ogni cella $C$ con la sua media $\frac{1}{m(C)} \int_C f \, dm$, come nella @fig:radn-conditional. La nuova funzione $g$ è $\mathcal{G}$-misurabile, e $\int_G g \, dm = \int_G f \, dm$ per ogni $G \in \mathcal{G}$. Conserva quello che $\mathcal{G}$ può vedere di $f$.

::: figure fig:radn-conditional {fig=n6-radn-conditional width=0.95}
La funzione $f(x) = 1 + \sin 2\pi x + x$ su $[0, 1]$, e le sue medie sulle quattro celle $[0, 0.2)$, $[0.2, 0.5)$, $[0.5, 0.7)$ e $[0.7, 1]$. Le medie sono circa $1.650$, $2.044$, $1.050$ e $1.156$. Su ogni cella l'area tra $f$ e la sua media è la stessa sopra e sotto.
:::

Per una σ-algebra $\mathcal{G}$ generale non ci sono celle, ma la proprietà delle medie ha ancora senso. Sia $(X, \mathcal{A}, \mu)$ uno spazio di misura, e sia $\mathcal{G} \subseteq \mathcal{A}$ una σ-algebra tale che $\mu$ sia σ-finita su $\mathcal{G}$: $X = \bigcup_n X_n$ con $X_n \in \mathcal{G}$ e $\mu(X_n) < \infty$.

::: definition def:radn-conditional (Valore atteso condizionato)
Sia $f$ integrabile rispetto a $\mu$. Un valore atteso condizionato di $f$ rispetto a $\mathcal{G}$ è una funzione $\mathcal{G}$-misurabile $g$, integrabile rispetto a $\mu$, tale che
$$ \int_G g \, d\mu = \int_G f \, d\mu \qquad (G \in \mathcal{G}) . $$ {#eq:radn-conditional}
Scriviamo $g = \mathbb{E}[f \mid \mathcal{G}]$.
:::

La funzione $\mathbb{E}[f \mid \mathcal{G}]$ è il **valore atteso condizionato rispetto a una σ-algebra**, qui $\mathcal{G}$. Se $\mathcal{G}$ è generata da una partizione numerabile in celle $Q_i$ con $0 < \mu(Q_i) < \infty$, allora
$$ \mathbb{E}[f \mid \mathcal{G}] = \sum_i \Big( \frac{1}{\mu(Q_i)} \int_{Q_i} f \, d\mu \Big) \mathbf{1}_{Q_i} . $$
Il teorema di Radon-Nikodym lo dà in generale.

::: theorem thm:radn-conditional-exists (Esistenza dei valori attesi condizionati)
Sia $\mu$ σ-finita sulla σ-algebra $\mathcal{G} \subseteq \mathcal{A}$, e sia $f$ integrabile rispetto a $\mu$. Allora $f$ ammette un valore atteso condizionato rispetto a $\mathcal{G}$, e due qualsiasi coincidono quasi ovunque rispetto a $\mu$.
:::

::: proof
Sia $\mu_{\mathcal{G}}$ la restrizione di $\mu$ a $\mathcal{G}$. Per $G \in \mathcal{G}$ poni $\nu(G) = \int_G f \, d\mu$. È una misura con segno su $\mathcal{G}$ (@ex:radn-signed-kinds), e $\nu \ll \mu_{\mathcal{G}}$. Per il @thm:radn-radon-nikodym su $(X, \mathcal{G}, \mu_{\mathcal{G}})$, esiste una funzione $g$ $\mathcal{G}$-misurabile, integrabile rispetto a $\mu_{\mathcal{G}}$, tale che $\nu(G) = \int_G g \, d\mu_{\mathcal{G}}$. Per una funzione $\mathcal{G}$-misurabile gli integrali rispetto a $\mu_{\mathcal{G}}$ e rispetto a $\mu$ coincidono. Per le funzioni semplici è evidente, e per le altre segue dal @thm:mct-monotone. Quindi $g$ soddisfa l'@eq:radn-conditional.

Se $g$ e $g'$ soddisfano entrambe la condizione, allora $G = \{g > g'\}$ appartiene a $\mathcal{G}$ e $\int_G (g - g') \, d\mu = 0$. Per la @prop:lint-zero-ae, $\mu(G) = 0$. Allo stesso modo $\mu\{g' > g\} = 0$.
:::

Lo stesso ragionamento con $G = \{g < 0\}$ mostra che $\mathbb{E}[f \mid \mathcal{G}] \ge 0$ quasi ovunque quando $f \ge 0$. La condizione su $\mathcal{G}$ è necessaria. Per $\mathcal{G} = \{\emptyset, \mathbb{R}\}$ e $\mu = m$, una funzione $g$ $\mathcal{G}$-misurabile è una costante, ed è integrabile solo se è $0$. Quindi l'@eq:radn-conditional non vale per ogni $f$ con $\int f \, dm \ne 0$.

::: proposition prop:radn-tower (Regola della torre)
Siano $\mathcal{H} \subseteq \mathcal{G} \subseteq \mathcal{A}$ σ-algebre con $\mu$ σ-finita su $\mathcal{H}$, e sia $f$ integrabile. Allora $\mathbb{E}\big[ \mathbb{E}[f \mid \mathcal{G}] \bigm| \mathcal{H} \big] = \mathbb{E}[f \mid \mathcal{H}]$ quasi ovunque. Se $f$ è $\mathcal{G}$-misurabile, allora $\mathbb{E}[f \mid \mathcal{G}] = f$ quasi ovunque.
:::

::: proof
Gli insiemi $X_n$ di $\mathcal{H}$ appartengono a $\mathcal{G}$, quindi $\mu$ è σ-finita anche su $\mathcal{G}$. Per $H \in \mathcal{H}$, si ha anche $H \in \mathcal{G}$, dunque $\int_H \mathbb{E}[f \mid \mathcal{G}] \, d\mu = \int_H f \, d\mu = \int_H \mathbb{E}[f \mid \mathcal{H}] \, d\mu$. Quindi $\mathbb{E}[f \mid \mathcal{H}]$ soddisfa l'@eq:radn-conditional per la funzione $\mathbb{E}[f \mid \mathcal{G}]$, e l'unicità nel @thm:radn-conditional-exists dà la prima affermazione. Se $f$ è $\mathcal{G}$-misurabile, allora $f$ stessa soddisfa l'@eq:radn-conditional.
:::

::: check chk:radn-conditional
1. Trova $\mathbb{E}[f \mid \mathcal{G}]$ per $f(x) = x^2$ su $[0, 1]$ con la misura di Lebesgue e $\mathcal{G}$ generata da $[0, \frac12)$ e $[\frac12, 1]$.
2. Quanto vale $\mathbb{E}[f \mid \mathcal{A}]$? Quanto vale $\mathbb{E}[f \mid \{\emptyset, X\}]$ quando $\mu$ è una probabilità?
3. Dimostra che $\int \mathbb{E}[f \mid \mathcal{G}] \, d\mu = \int f \, d\mu$.
:::
