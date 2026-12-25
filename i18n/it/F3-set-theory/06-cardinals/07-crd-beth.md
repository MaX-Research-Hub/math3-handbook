---
title: I numeri beth e le cardinalità dell'analisi
source: content/F3-set-theory/06-cardinals/07-crd-beth.md
source_hash: "f16dc0db"
translator: agent
reviewed_by: ""
---

Gli aleph elencano i cardinali infiniti in ordine, uno dopo l'altro. L'insieme delle parti dà un altro elenco, che sale per passi $\kappa \mapsto 2^\kappa$. Questa sezione definisce quell'elenco, i numeri beth, e colloca gli insiemi dell'analisi sui suoi primi gradini.

## I numeri beth

::: definition def:crd-beth (Numero beth)
Per ricorsione sull'ordinale $\alpha$, sia

1. $\beth_0 = \aleph_0$;
2. $\beth_{\alpha + 1} = 2^{\beth_\alpha}$;
3. $\beth_\lambda = \sup \{\beth_\alpha : \alpha < \lambda\}$ per un ordinale limite $\lambda$.

Il cardinale $\beth_\alpha$ è il **numero beth** di indice $\alpha$.
:::

::: lean def:crd-beth
:::

Quindi $\beth_1 = 2^{\aleph_0} = \mathfrak{c}$, e $\beth_2 = 2^{\mathfrak{c}}$. La lettera $\beth$ è la seconda lettera dell'alfabeto ebraico, dopo $\aleph$. Per il teorema di Cantor, $\beth_\alpha < \beth_{\alpha + 1}$, e la funzione $\alpha \mapsto \beth_\alpha$ è una funzione normale, come per gli aleph.

Per induzione su $\alpha$, $\aleph_\alpha \le \beth_\alpha$. Il caso $\alpha = 0$ è un'uguaglianza. Se $\aleph_\alpha \le \beth_\alpha$, allora $\aleph_{\alpha + 1}$ è il più piccolo cardinale maggiore di $\aleph_\alpha$, e $\beth_{\alpha + 1} > \beth_\alpha \ge \aleph_\alpha$. Quindi $\aleph_{\alpha + 1} \le \beth_{\alpha + 1}$. Nei limiti si prendono gli estremi superiori da entrambe le parti.

L'*ipotesi del continuo generalizzata* afferma che $\aleph_\alpha = \beth_\alpha$ per ogni $\alpha$, cioè che $2^{\aleph_\alpha} = \aleph_{\alpha + 1}$. ZFC non dimostra né questo enunciato né la sua negazione. Il Capitolo 8 dice che cosa ZFC dimostra sulle potenze $2^\kappa$.

## Le cardinalità dell'analisi

Gli insiemi dell'analisi si trovano sui primi tre gradini della scala dei beth, come mostra la @fig:crd-beth-ladder. Abbiamo $|\mathbb{N}| = |\mathbb{Q}| = \beth_0$, e $|\mathbb{R}| = |\mathbb{R}^n| = \beth_1$, per la @prop:crd-continuum. Gli insiemi del gradino successivo sono l'insieme di tutte le funzioni e l'insieme di tutti i sottoinsiemi.

::: figure fig:crd-beth-ladder {fig=f3-crd-beth-ladder width=1}
I numeri beth $\beth_0$, $\beth_1$ e $\beth_2$, ciascuno con gli insiemi dell'analisi di quella grandezza. Ogni gradino è l'insieme delle parti del gradino inferiore.
:::

::: proposition prop:crd-continuous-functions (Le funzioni continue)
L'insieme $C(\mathbb{R})$ delle funzioni continue da $\mathbb{R}$ a $\mathbb{R}$ ha grandezza $\mathfrak{c}$. L'insieme $\mathbb{R}^{\mathbb{R}}$ di tutte le funzioni da $\mathbb{R}$ a $\mathbb{R}$ ha grandezza $2^{\mathfrak{c}}$.
:::

::: proof
Due funzioni continue che coincidono su $\mathbb{Q}$ coincidono ovunque. Ogni reale $x$ è il limite di una successione di razionali $q_n$, e $f(x) = \lim f(q_n) = \lim g(q_n) = g(x)$. Quindi l'applicazione $f \mapsto f \restriction \mathbb{Q}$ è un'iniezione da $C(\mathbb{R})$ in ${}^{\mathbb{Q}}\mathbb{R}$, e

$$
|C(\mathbb{R})| \le \mathfrak{c}^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0 \cdot \aleph_0} = \mathfrak{c}.
$$

Le funzioni costanti danno $\mathfrak{c}$ funzioni continue, quindi $|C(\mathbb{R})| = \mathfrak{c}$. Per tutte le funzioni, $|\mathbb{R}^{\mathbb{R}}| = \mathfrak{c}^{\mathfrak{c}}$, e

$$
2^{\mathfrak{c}} \le \mathfrak{c}^{\mathfrak{c}} \le (2^{\mathfrak{c}})^{\mathfrak{c}} = 2^{\mathfrak{c} \cdot \mathfrak{c}} = 2^{\mathfrak{c}},
$$

per la @prop:crd-power-laws e il @thm:crd-hessenberg.
:::

::: lean prop:crd-continuous-functions
:::

Quindi $C(\mathbb{R})$ si trova sul gradino $\beth_1$ e $\mathbb{R}^{\mathbb{R}}$ sul gradino $\beth_2$. La maggior parte delle funzioni da $\mathbb{R}$ a $\mathbb{R}$ non è continua, nel senso della cardinalità: quelle continue formano un insieme di cardinale $\mathfrak{c}$, minore di $2^{\mathfrak{c}}$.

::: example ex:crd-open-sets (Gli insiemi aperti di $\mathbb{R}$)
Ogni insieme aperto $U$ di $\mathbb{R}$ è l'unione degli intervalli aperti $(p, q)$ con estremi razionali che sono contenuti in $U$. Quindi $U$ è determinato dall'insieme $\{(p, q) \in \mathbb{Q}^2 : (p, q) \subseteq U\}$. Questo dà un'iniezione dagli insiemi aperti in $\mathcal{P}(\mathbb{Q}^2)$, un insieme di grandezza $2^{\aleph_0} = \mathfrak{c}$. Gli insiemi aperti $(x, \infty)$ per $x \in \mathbb{R}$ sono tutti diversi, quindi ci sono esattamente $\mathfrak{c}$ insiemi aperti. I loro complementari mostrano che ci sono $\mathfrak{c}$ insiemi chiusi.
:::

Ci sono $2^{\mathfrak{c}}$ sottoinsiemi di $\mathbb{R}$, quindi la maggior parte dei sottoinsiemi di $\mathbb{R}$ non è né aperta né chiusa. Lo stesso conteggio mostra che ci sono solo $\mathfrak{c}$ sottoinsiemi numerabili di $\mathbb{R}$: ciascuno è l'immagine di una successione, e ci sono $\mathfrak{c}^{\aleph_0} = \mathfrak{c}$ successioni.

::: check chk:crd-beth
1. Quale numero beth è la grandezza di $\mathcal{P}(\mathcal{P}(\mathbb{N}))$?
2. $|C([0, 1])|$ è minore, uguale o maggiore di $\mathfrak{c}$?
3. Sotto l'ipotesi del continuo generalizzata, che cosa è $\beth_3$ come aleph?
:::
