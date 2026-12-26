---
title: La misura prodotto
source: content/N6-measure/07-fubini-tonelli/02-fub-product-measure.md
source_hash: "eb1c6748"
translator: agent
reviewed_by: ""
---

L'area dell'insieme $E$ nella @fig:fub-opening è l'integrale delle lunghezze delle sue sezioni verticali. Per un insieme generale $E \in \mathcal{A} \otimes \mathcal{B}$ vorremmo definire
$$ (\mu \otimes \nu)(E) = \int_X \nu(E_x) \, d\mu(x) . $$
Sorgono subito due domande. La funzione $x \mapsto \nu(E_x)$ è misurabile, così che l'integrale esista? Le sezioni orizzontali danno lo stesso numero? Per un rettangolo entrambe le risposte sono facili: $\nu((A \times B)_x) = \nu(B) \mathbf{1}_A(x)$ e $\mu((A \times B)^y) = \mu(A) \mathbf{1}_B(y)$, ed entrambi gli integrali valgono $\mu(A) \nu(B)$. Il teorema π-λ estende questo risultato dai rettangoli a tutto $\mathcal{A} \otimes \mathcal{B}$, purché le misure siano σ-finite.

::: theorem thm:fub-product-measure (Misura prodotto)
Siano $\mu$ e $\nu$ σ-finite e sia $E \in \mathcal{A} \otimes \mathcal{B}$. Allora $x \mapsto \nu(E_x)$ è $\mathcal{A}$-misurabile, $y \mapsto \mu(E^y)$ è $\mathcal{B}$-misurabile, e
$$ \int_X \nu(E_x) \, d\mu(x) = \int_Y \mu(E^y) \, d\nu(y) . $$ {#eq:fub-cavalieri}
Il valore comune $(\mu \otimes \nu)(E)$ è una misura su $\mathcal{A} \otimes \mathcal{B}$. È l'unica misura tale che $(\mu \otimes \nu)(A \times B) = \mu(A) \nu(B)$ per tutti i rettangoli misurabili.
:::

::: proof
Passo 1: misure finite. Sia $\mathcal{D}$ la famiglia degli insiemi $E \in \mathcal{A} \otimes \mathcal{B}$ per i quali entrambe le funzioni sono misurabili e vale l'@eq:fub-cavalieri. Contiene i rettangoli, che formano un π-sistema. È un sistema di Dynkin (@def:salg-dynkin):

- $X \times Y$ è un rettangolo;
- se $E \in \mathcal{D}$, allora $\nu\big(((X \times Y) \setminus E)_x\big) = \nu(Y) - \nu(E_x)$, differenza di funzioni misurabili a valori finiti. Entrambi gli integrali del complementare valgono $\mu(X) \nu(Y)$ meno gli integrali di $E$, quindi sono uguali;
- se $E_1, E_2, \dots$ sono disgiunti e in $\mathcal{D}$, con unione $E$, allora le sezioni $(E_n)_x$ sono disgiunte e $\nu(E_x) = \sum_n \nu((E_n)_x)$ è misurabile. Si integra termine a termine (@prop:mct-series). Lo stesso vale per le sezioni orizzontali.

Per il teorema π-λ (@thm:salg-pi-lambda), $\mathcal{D} = \mathcal{A} \otimes \mathcal{B}$.

Passo 2: misure σ-finite. Siano $X_n \uparrow X$ e $Y_n \uparrow Y$ con misure finite, e poni $\mu_n(A) = \mu(A \cap X_n)$ e $\nu_n(B) = \nu(B \cap Y_n)$. Il passo 1 vale per $\mu_n$ e $\nu_n$. Al crescere di $n$, $\nu_n(E_x)$ cresce verso $\nu(E_x)$ (@thm:salg-continuity), quindi $x \mapsto \nu(E_x)$ è misurabile (@thm:mfn-limits). Inoltre $\int g \, d\mu_n = \int g \mathbf{1}_{X_n} \, d\mu$ per $g \ge 0$, e il teorema della convergenza monotona (@thm:mct-monotone), usato su entrambi i membri, dà l'@eq:fub-cavalieri.

Passo 3: una misura. L'additività numerabile si verifica come nel terzo punto del passo 1, ora con $\mu$ e $\nu$ σ-finite. L'unicità segue dalla @prop:salg-sigma-finite-uniqueness, con il π-sistema dei rettangoli e i rettangoli $X_n \times Y_n$.
:::

::: definition def:fub-product-measure (Misura prodotto)
Per $\mu$ e $\nu$ σ-finite, la misura $\mu \otimes \nu$ del @thm:fub-product-measure è la **misura prodotto** di $\mu$ e $\nu$.
:::

## Esempi

::: example ex:fub-product-examples
1. Per le misure di conteggio su $\mathbb{N}$, il prodotto è la misura di conteggio su $\mathbb{N} \times \mathbb{N}$, poiché entrambe assegnano il valore $1$ a ogni punto $\{(m, n)\} = \{m\} \times \{n\}$.
2. Su $\mathbb{R}^2$ con gli insiemi di Borel, $m \otimes m = m_2$. Entrambe le misure assegnano a ogni rettangolo $(a, b] \times (c, d]$ la sua area. Questi rettangoli formano un π-sistema che genera $\mathcal{B}(\mathbb{R}^2)$, poiché ogni rettangolo aperto è un'unione numerabile di rettangoli di questo tipo (@prop:fub-borel-plane), quindi la @prop:salg-sigma-finite-uniqueness si applica con i quadrati $(-n, n]^2$. Dunque l'area della regione nella @fig:fub-opening è $\int m(E_x) \, dx$.
3. Sia $\mu$ una probabilità su $\mathbb{R}$ e $\nu = \delta_0$. Per ogni insieme di Borel $E$, $(\mu \otimes \delta_0)(E) = \int \delta_0(E_x) \, d\mu(x) = \mu(\{x : (x, 0) \in E\})$. Quindi il prodotto è la copia di $\mu$ sull'asse $x$.
:::

Sugli insiemi misurabili secondo Lebesgue, $m \otimes m$ non è completa. Sia $V$ un insieme di Vitali (@def:riem-vitali-set). L'insieme $E = \{0\} \times V$ appartiene a $\{0\} \times \mathbb{R}$, che ha misura $m \otimes m$ pari a $0$. Ma $E_0 = V$ non è misurabile, quindi per la @prop:fub-sections $E$ non appartiene a $\mathcal{L} \otimes \mathcal{L}$. Il completamento di $m \otimes m$ è la misura di Lebesgue $m_2$ sugli insiemi misurabili secondo Lebesgue di $\mathbb{R}^2$ (@exr:fub-lebesgue-completion).

::: check chk:fub-product-measure
1. Calcola $(\mu \otimes \nu)(\{(1, 2), (2, 1), (2, 2)\})$ con $\mu = \nu = \frac12(\delta_1 + \delta_2)$.
2. In quale punto del passo 1 della dimostrazione si usa che $\nu$ è finita?
3. Usa l'@eq:fub-cavalieri per calcolare $m_2$ del triangolo $\{0 \le y \le x \le 1\}$ in due modi.
:::
