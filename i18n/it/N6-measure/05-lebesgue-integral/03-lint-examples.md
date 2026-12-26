---
title: Somme e masse puntuali
source: content/N6-measure/05-lebesgue-integral/03-lint-examples.md
source_hash: "c1cca566"
translator: agent
reviewed_by: ""
---

La definizione di integrale funziona su ogni spazio di misura, non solo sulla retta. Sull'insieme $\mathbb{N} = \{1, 2, 3, \dots\}$ con la misura di conteggio, ogni punto ha misura $1$. Una funzione $a : \mathbb{N} \to [0, \infty]$ è una successione, e l'area sotto il suo grafico è una fila di colonne di larghezza $1$, come nella @fig:lint-counting. Quindi l'integrale di $a$ dovrebbe essere la somma della serie $\sum a_n$.

::: figure fig:lint-counting {fig=n6-lint-counting width=0.8}
La successione $a_n = 1/n^2$ come funzione su $\mathbb{N}$ con la misura di conteggio. Ogni punto $n$ porta la massa $1$, disegnata come una colonna di larghezza $1$ e altezza $a_n$ per $n \le 12$. L'area totale di tutte le colonne è $\sum a_n = \pi^2/6 \approx 1.645$.
:::

## Una formula per tre casi

Ricorda la misura $\mu = \sum_k w_k \delta_{x_k}$ dell'@ex:salg-measure-examples, con punti $x_k \in X$ e pesi $w_k \ge 0$: assegna a un insieme $E$ il peso totale $\sum_{k : x_k \in E} w_k$ dei punti in $E$.

::: proposition prop:lint-counting (Integrali rispetto a masse puntuali)
Sia $X$ dotato della σ-algebra $\mathcal{P}(X)$, siano $x_1, x_2, \dots \in X$, siano $w_1, w_2, \dots \ge 0$, e sia $\mu = \sum_k w_k \delta_{x_k}$. Allora per ogni $f : X \to [0, \infty]$
$$ \int f \, d\mu = \sum_k w_k \, f(x_k) . $$
In particolare:

1. per la misura di conteggio su $\mathbb{N}$, $\int a \, d\mu = \sum_{n=1}^\infty a_n$;
2. per la misura di Dirac $\delta_x$, $\int f \, d\delta_x = f(x)$.
:::

::: proof
Per una funzione semplice $\varphi = \sum_i a_i \mathbf{1}_{A_i}$ in forma standard, gli insiemi $A_i$ sono disgiunti e ricoprono $X$, quindi
$$ \int \varphi \, d\mu = \sum_i a_i \sum_{k : x_k \in A_i} w_k = \sum_k w_k \, \varphi(x_k) . $$
Ora sia $\varphi_n$ la scala a gradini di $f$ (@thm:mfn-simple-approx). Per il @thm:lint-simple-increasing, $\int f \, d\mu = \lim_n \sum_k w_k \, \varphi_n(x_k)$. I termini $b_{n,k} = w_k \varphi_n(x_k)$ sono maggiori o uguali a $0$, crescono con $n$ e tendono a $w_k f(x_k)$. In questo caso il limite e la somma si possono scambiare, poiché entrambi sono estremi superiori:
$$ \lim_n \sum_k b_{n,k} = \sup_n \sup_K \sum_{k \le K} b_{n,k} = \sup_K \sup_n \sum_{k \le K} b_{n,k} = \sup_K \sum_{k \le K} w_k f(x_k) . $$
L'ultimo passaggio usa il fatto che una somma finita di successioni convergenti converge alla somma dei limiti. L'ultimo membro è $\sum_k w_k f(x_k)$. La misura di conteggio su $\mathbb{N}$ è il caso $x_k = k$ e $w_k = 1$, e $\delta_x$ è il caso di un singolo punto con peso $1$.
:::

Ogni σ-algebra qui è $\mathcal{P}(X)$, quindi ogni funzione è misurabile. Per una serie a termini non negativi, il @thm:lint-additive è la regola $\sum (a_n + b_n) = \sum a_n + \sum b_n$, e il @thm:lint-simple-increasing contiene il fatto che le somme parziali di $\sum a_n$ raggiungono la sua somma: prendi $\varphi_N = a \mathbf{1}_{\{1, \dots, N\}}$ quando tutti gli $a_n$ sono finiti.

## Esempi

Sia $\mu = \sum_{k \ge 1} 2^{-k} \delta_k$ su $\mathbb{N}$. Questa è una probabilità, poiché $\sum 2^{-k} = 1$. È la legge del numero di lanci di una moneta equilibrata fino alla prima testa. Per la @prop:lint-counting,
$$ \int x \, d\mu(x) = \sum_{k=1}^\infty k \, 2^{-k} = 2 , \qquad \int x^2 \, d\mu(x) = \sum_{k=1}^\infty k^2 \, 2^{-k} = 6 . $$
Il primo è il tempo medio di attesa per una testa. La funzione $x \mapsto 2^x$ ha integrale $\sum_k 2^k 2^{-k} = \infty$.

Una massa puntuale e la misura di Lebesgue possono essere sommate. Per $\mu = m + 3\delta_0$ sugli insiemi di Borel di $\mathbb{R}$, ogni funzione semplice ha $\int \varphi \, d\mu = \int \varphi \, dm + 3 \varphi(0)$, per la @def:lint-simple-integral. Il lemma principale estende la formula a ogni $f \ge 0$ misurabile:
$$ \int f \, d(m + 3 \delta_0) = \int f \, dm + 3 f(0) . $$
Per $f = \mathbf{1}_{[0, 1]}$ questo dà $1 + 3 = 4$. Somme, integrali su intervalli e valori in punti sono tre casi di un unico integrale. È questo che permette alla probabilità di trattare leggi discrete, leggi con densità e misture delle due con una sola formula.

::: check chk:lint-examples
1. Calcola $\int f \, d\mu$ per $f(n) = 1/(n(n + 1))$ e la misura di conteggio $\mu$ su $\mathbb{N}$.
2. Calcola $\int (x^2 + 1) \, d(\delta_1 + \delta_2)$.
3. Sia $\mu$ la misura di conteggio su $\mathbb{R}$, con la σ-algebra $\mathcal{P}(\mathbb{R})$. Dimostra che $\int f \, d\mu = \infty$ quando $f > 0$ in un insieme non numerabile di punti.
:::
