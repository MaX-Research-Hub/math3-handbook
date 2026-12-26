---
title: Il viceversa
source: content/A7-commutative-algebra/07-principal-ideal-theorem/05-kpit-converse.md
source_hash: "95f2f0dd"
translator: agent
reviewed_by: ""
---

Il teorema dell'altezza limita l'altezza di un primo in base al numero di generatori di un ideale sopra il quale il primo è minimale. Per una scelta opportuna dell'ideale il valore massimo è raggiunto.

::: theorem thm:kpit-converse (Viceversa del teorema dell'altezza)
Sia $A$ un anello noetheriano e $\mathfrak{p}$ un primo di altezza $n$.

1. Esistono $x_1, \dots, x_n \in \mathfrak{p}$ tali che $\mathfrak{p}$ sia minimale sopra $(x_1, \dots, x_n)$. Si possono scegliere in modo che, per ogni $i \le n$, ogni primo minimale sopra $(x_1, \dots, x_i)$ abbia altezza $i$.
2. Se $(A, \mathfrak{m})$ è locale di dimensione $d$, esistono $x_1, \dots, x_d \in \mathfrak{m}$ con $\operatorname{rad}(x_1, \dots, x_d) = \mathfrak{m}$.
:::

::: proof
1. Poniamo $I_i = (x_1, \dots, x_i)$, con $I_0 = (0)$. Scegliamo $x_1, \dots, x_n$ uno alla volta, in modo che ogni primo minimale sopra $I_i$ abbia altezza $i$. Per $i = 0$ si tratta dei primi minimali di $A$, di altezza $0$. Sia $1 \le i \le n$ e siano $\mathfrak{q}_1, \dots, \mathfrak{q}_s$ i primi minimali sopra $I_{i - 1}$. Sono finiti per il @thm:prsp-components. Ognuno ha altezza $i - 1 < n$, quindi $\mathfrak{p} \not\subseteq \mathfrak{q}_j$. Per la @prop:kpit-avoidance esiste $x_i \in \mathfrak{p}$ esterno a ogni $\mathfrak{q}_j$.

Sia $\mathfrak{q}$ minimale sopra $I_i$. Contiene $I_{i - 1}$, quindi contiene un $\mathfrak{q}_j$, per la @prop:prsp-minimal-exist. Contiene anche $x_i$, quindi $\mathfrak{q} \neq \mathfrak{q}_j$ e $\operatorname{ht}(\mathfrak{q}) \ge \operatorname{ht}(\mathfrak{q}_j) + 1 = i$. Per il @thm:kpit-height, $\operatorname{ht}(\mathfrak{q}) \le i$.

Alla fine $I_n \subseteq \mathfrak{p}$, quindi $\mathfrak{p}$ contiene un primo $\mathfrak{q}$ minimale sopra $I_n$, di altezza $n$. Se $\mathfrak{q} \neq \mathfrak{p}$, allora $\operatorname{ht}(\mathfrak{p}) \ge n + 1$. Quindi $\mathfrak{p} = \mathfrak{q}$ è minimale sopra $I_n$.
2. Per il @cor:kpit-local-finite, $d = \operatorname{ht}(\mathfrak{m})$ è finito. Applichiamo il punto 1 a $\mathfrak{m}$. Ogni primo è contenuto in $\mathfrak{m}$, quindi $\mathfrak{m}$ è l'unico primo che contiene $(x_1, \dots, x_d)$, e questo ideale ha radicale $\mathfrak{m}$.
:::

::: lean thm:kpit-converse
:::

La dimostrazione sceglie ogni $x_i$ con il lemma di scansamento dei primi, come mostra la @fig:kpit-converse. Il punto 1 non afferma che $\mathfrak{p}$ sia il radicale di $(x_1, \dots, x_n)$. Sopra questo ideale possono essere minimali anche altri primi, come avviene per la cubica gobba nella @sec:kpit-examples. Gli elementi del punto 2 formano un sistema di parametri, che il Capitolo 9 studia.

::: figure fig:kpit-converse {fig=a7-kpit-converse width=0.9}
La scelta dei generatori uno alla volta in $k[x, y, z]$ per $\mathfrak{p} = (x, y, z)$, di altezza $3$. Il primo elemento $x_1 = x$ individua un piano. Il secondo, $x_2 = y$, scansa il primo minimale $(x)$ e individua una retta. Il terzo, $x_3 = z$, scansa $(x, y)$ e lascia solo l'origine.
:::

Insieme al @thm:kpit-height, il teorema descrive l'altezza senza catene. In un anello noetheriano, l'altezza di un primo $\mathfrak{p}$ è il più piccolo $n$ tale che $\mathfrak{p}$ sia minimale sopra un ideale con $n$ generatori.

::: check chk:kpit-converse
1. In $k[x, y]$, il primo $(x, y)$ ha altezza $2$. Nella dimostrazione si possono scegliere $x_1 = x$ e $x_2 = x + y^2$?
2. Nella dimostrazione per $\mathfrak{p} = (x, y)$, dopo $x_1 = x$ perché non si può scegliere $x_2 = x^2$?
:::
