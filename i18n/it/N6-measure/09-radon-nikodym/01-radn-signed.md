---
title: Le misure con segno
source: content/N6-measure/09-radon-nikodym/01-radn-signed.md
source_hash: "fc504b39"
translator: agent
reviewed_by: ""
---

Sia $f(x) = \pi \cos \pi x + \frac12$ su $X = [0, 3]$, come nella @fig:radn-opening, e poniamo $\nu(A) = \int_A f \, dm$ per ogni insieme di Borel $A \subseteq X$. La funzione $f$ è continua, quindi è integrabile, e $\nu([0, x]) = F(x) = \sin \pi x + \frac{x}{2}$. Alcuni valori sono positivi e altri negativi:
$$ \nu([0, 3]) = \tfrac32 , \qquad \nu([0, x_0]) = \sin \pi x_0 + \tfrac{x_0}{2} \approx 1.263 , \qquad \nu([x_0, 2 - x_0]) = 1 - x_0 - 2 \sin \pi x_0 \approx -1.525 , $$
dove $x_0 = \frac1\pi \arccos(-\frac{1}{2\pi}) \approx 0.551$ è il primo zero di $f$. Se $A_1, A_2, \dots$ sono disgiunti con unione $A$, allora $\sum_k \int |f| \mathbf{1}_{A_k} \, dm = \int_A |f| \, dm < \infty$, quindi il @cor:mct-series-signed dà $\nu(A) = \sum_k \nu(A_k)$. Dunque $\nu$ è numerabilmente additiva, come una misura, ma assume entrambi i segni.

::: definition def:radn-signed (Misura con segno)
Sia $(X, \mathcal{A})$ uno spazio misurabile. Una **misura con segno** su $\mathcal{A}$ è un'applicazione $\nu : \mathcal{A} \to \mathbb{R}$ con $\nu(\emptyset) = 0$ tale che per ogni successione di insiemi disgiunti $A_1, A_2, \dots \in \mathcal{A}$ la serie $\sum_k \nu(A_k)$ converga e
$$ \nu\Big( \bigcup_{k=1}^{\infty} A_k \Big) = \sum_{k=1}^{\infty} \nu(A_k) . $$
:::

In questo capitolo una misura con segno assume solo valori reali, quindi è finita. Alcuni testi ammettono anche misure con segno che assumono uno dei valori $+\infty$ e $-\infty$, ma non entrambi. I teoremi di Hahn e di Jordan valgono anche per queste misure, con piccole modifiche nelle dimostrazioni [@folland1999, Sezione 3.1]. Un'unione non dipende dall'ordine degli insiemi, quindi questa serie converge in ogni ordine. Per il teorema di Riemann sui riordinamenti, quindi, converge assolutamente.

::: example ex:radn-signed-kinds (Due tipi di misure con segno)
1. Se $\mu_1$ e $\mu_2$ sono misure finite su $\mathcal{A}$, allora $\nu = \mu_1 - \mu_2$ è una misura con segno. Per esempio $\delta_0 - \delta_1$ su $\mathcal{B}(\mathbb{R})$ assegna $+1$ agli insiemi che contengono $0$ ma non $1$.
2. Se $\mu$ è una misura e $f$ è integrabile rispetto a $\mu$, allora $\nu(A) = \int_A f \, d\mu$ è una misura con segno, per il ragionamento precedente. Scriviamo $\nu = f \cdot \mu$, come per una densità $f \ge 0$ nella @prop:mct-density-measure.
:::

Le due nozioni coincidono. Il @thm:radn-jordan scrive ogni misura con segno come differenza di due misure finite. Dà anche $\nu = (\mathbf{1}_P - \mathbf{1}_N) \cdot |\nu|$ per una decomposizione di Hahn $(P, N)$, quindi $\nu$ ha una densità rispetto a $|\nu|$. Per una $\mu$ σ-finita, il @thm:radn-radon-nikodym mostra che $\nu = f \cdot \mu$ per una funzione integrabile $f$ esattamente quando $|\nu| \ll \mu$.

Una misura con segno conserva le regole che vengono dall'additività. Se $A \subseteq B$, allora $\nu(B \setminus A) = \nu(B) - \nu(A)$. La dimostrazione del @thm:salg-continuity usa solo l'additività e i valori finiti, quindi si applica a $\nu$: se $A_n$ cresce verso $A$ o decresce verso $A$, allora $\nu(A_n) \to \nu(A)$. Ma $\nu$ non è monotona. Nell'esempio, $[0, x_0] \subseteq [0, 2 - x_0]$, e $\nu([0, x_0]) > 0 > \nu([0, 2 - x_0]) \approx -0.263$.

::: definition def:radn-positive-set (Insiemi positivi, negativi e di misura nulla)
Sia $\nu$ una misura con segno su $\mathcal{A}$. Un insieme $P \in \mathcal{A}$ è un **insieme positivo** per $\nu$ se $\nu(E) \ge 0$ per ogni $E \in \mathcal{A}$ con $E \subseteq P$. Un insieme $N \in \mathcal{A}$ è un **insieme negativo** se $\nu(E) \le 0$ per ogni $E \in \mathcal{A}$ con $E \subseteq N$. Un insieme è di misura nulla per $\nu$ se è sia positivo sia negativo.
:::

La condizione riguarda tutti i sottoinsiemi misurabili. Un insieme con $\nu(A) > 0$ non è necessariamente positivo, e un insieme con $\nu(A) = 0$ non è necessariamente di misura nulla per $\nu$: $\delta_0 - \delta_1$ assegna $0$ a $\{0, 1\}$. Per $\nu = f \cdot \mu$ l'insieme $\{f \ge 0\}$ è positivo e $\{f \le 0\}$ è negativo, poiché $\int_E f \, d\mu$ ha il segno di $f$ su $E$. Nell'esempio l'insieme positivo $\{f \ge 0\}$ è $[0, x_0] \cup [2 - x_0, 2 + x_0]$.

Un sottoinsieme misurabile di un insieme positivo è positivo. Un'unione numerabile di insiemi positivi $P_1, P_2, \dots$ è positiva. Per $E \subseteq \bigcup_k P_k$, gli insiemi $E_k = E \cap P_k \setminus (P_1 \cup \dots \cup P_{k-1})$ sono disgiunti con unione $E$, e $E_k \subseteq P_k$, quindi $\nu(E) = \sum_k \nu(E_k) \ge 0$. Lo stesso vale per gli insiemi negativi.

::: check chk:radn-signed
1. Per $\nu = \delta_0 - \delta_1$ su $\mathcal{B}(\mathbb{R})$, trova un insieme positivo e un insieme negativo la cui unione sia $\mathbb{R}$.
2. Sia $\nu = f \cdot m$ con $f(x) = \pi \cos \pi x + \frac12$ su $[0, 3]$. Calcola $\nu([2, 3])$. L'intervallo $[2, 3]$ è un insieme positivo?
3. Dimostra che una misura con segno è finitamente additiva.
:::
