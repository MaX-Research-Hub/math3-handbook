---
title: Il gruppo unitario
source: content/G12-lie-groups/09-weyl-formulas/07-wint-unitary.md
source_hash: "b0368f2b"
translator: agent
reviewed_by: ""
---

Per $U(n)$ i caratteri sono polinomi simmetrici, e ogni spazio di peso si scinde ulteriormente finché restano solo rette.

## I caratteri

Per $\lambda = (\lambda_1, \dots, \lambda_n)$ poni $|\lambda| = \lambda_1 + \dots + \lambda_n$. Questa somma può essere negativa.

::: proposition prop:wint-schur (I caratteri di $U(n)$) {lean="none: the proof needs the Weyl character formula, which this library has not stated yet"}
Siano $\lambda_1 \ge \dots \ge \lambda_n$ interi.

1. Se $z_1, \dots, z_n \in U(1)$ sono distinti, allora
$$ \chi_\lambda(\operatorname{diag}(z_1, \dots, z_n)) = \frac{\det\big( z_j^{\lambda_k + n - k} \big)}{\det\big( z_j^{n - k} \big)} . $$ {#eq:wint-schur}
2. Per $c \in U(1)$ si ha $\chi_\lambda(cg) = c^{|\lambda|}\chi_\lambda(g)$. Per $k \in \mathbb{Z}$ la rappresentazione con peso massimo $(\lambda_1 + k, \dots, \lambda_n + k)$ è $V(\lambda) \otimes \det^k$.
3. Se $\lambda_n \ge 0$, allora $\chi_\lambda$ è un polinomio omogeneo simmetrico in $z_1, \dots, z_n$ di grado $|\lambda|$, e i suoi coefficienti sono interi $\ge 0$.
:::

::: proof
*Parte 1.* Il peso $\rho$ ha componenti $\frac{n + 1}2 - k$. Sia $\delta = (n - 1, \dots, 1, 0)$. Allora $\delta - \rho = \frac{n - 1}2(1, \dots, 1)$, e $W$ fissa questo vettore. Quindi $A_{\lambda + \delta}$ e $A_\delta$ sono rispettivamente $A_{\lambda + \rho}$ e $A_\rho$ moltiplicate per la stessa funzione priva di zeri, e il quoziente non cambia. Qui $W$ è il gruppo di tutte le permutazioni delle componenti, e una trasposizione è una riflessione. Quindi $\det(w)$ è il segno della permutazione, e la somma alternata $A_{\lambda + \delta}$ è la somma che definisce $\det(z_j^{\lambda_k + n - k})$.

*Parte 2.* Sostituisci $z_j$ con $cz_j$. Il numeratore acquisisce il fattore $c^{|\lambda| + |\delta|}$ e il denominatore il fattore $c^{|\delta|}$. Se si aggiunge $k$ a tutti i $\lambda_j$, il numeratore acquisisce il fattore $(z_1 \cdots z_n)^k$.

*Parte 3.* Sia $\mu$ un peso dominante di $V(\lambda)$. Allora $\mu \le \lambda$, quindi $|\mu| = |\lambda|$ e $\mu_1 + \dots + \mu_{n-1} \le \lambda_1 + \dots + \lambda_{n-1}$. Quindi $\mu_n \ge \lambda_n \ge 0$. Quindi tutte le componenti di $\mu$ sono $\ge 0$, e questo vale per tutta l'orbita di $\mu$. Il resto segue dall'@eq:wint-character-sum.
:::

Per $\lambda_n \ge 0$ questi polinomi sono detti polinomi di Schur. Per esempio, per $n = 3$
$$ \chi_{(2,1,0)} = z_1^2z_2 + z_1^2z_3 + z_2^2z_1 + z_2^2z_3 + z_3^2z_1 + z_3^2z_2 + 2z_1z_2z_3 . $$

## Da $U(n)$ a $U(n-1)$

Sia $n \ge 2$, e sia $U(n - 1)$ il sottogruppo delle matrici $\operatorname{diag}(h, 1)$ in $U(n)$.

::: theorem thm:wint-branching (Regola di diramazione) {lean="none: the proof needs the Weyl character formula, which this library has not stated yet"}
Come rappresentazione di $U(n - 1)$, la rappresentazione $V(\lambda)$ di $U(n)$ è la somma diretta delle $V(\mu)$ con
$$ \lambda_1 \ge \mu_1 \ge \lambda_2 \ge \mu_2 \ge \dots \ge \mu_{n-1} \ge \lambda_n , $$ {#eq:wint-interlace}
ognuna compare una volta.
:::

::: proof
Poni $z_n = 1$ nell'@eq:wint-schur, e siano $z_1, \dots, z_{n-1}$ distinti e diversi da $1$. Sia $l_k = \lambda_k + n - k$, quindi $l_1 > \dots > l_n$. L'ultima riga della matrice $(z_j^{l_k})$ è $(1, \dots, 1)$. Per $k = 1, \dots, n - 1$ sottrai la colonna $k + 1$ dalla colonna $k$. Questo non cambia il determinante, e ora l'ultima riga è $(0, \dots, 0, 1)$. Gli altri elementi nella colonna $k < n$ sono
$$ z_j^{l_k} - z_j^{l_{k+1}} = (z_j - 1)\sum_{p = l_{k+1}}^{l_k - 1} z_j^p . $$
Raccogli il fattore $z_j - 1$ da ogni riga e usa il fatto che il determinante è lineare in ogni colonna:
$$ \det\big( z_j^{l_k} \big)_{j, k \le n} = \prod_{j < n} (z_j - 1) \cdot \sum_{p_1, \dots, p_{n-1}} \det\big( z_j^{p_k} \big)_{j, k < n} , \qquad l_{k+1} \le p_k < l_k . $$
Scrivi $p_k = \mu_k + (n - 1) - k$. Allora la condizione su $p_k$ dà $\lambda_{k+1} \le \mu_k \le \lambda_k$, che è l'@eq:wint-interlace. Per $\lambda = 0$ l'unico termine è $\mu = 0$. Quindi il denominatore dell'@eq:wint-schur è lo stesso prodotto moltiplicato per $\det(z_j^{n - 1 - k})_{j, k < n}$. Il quoziente è
$$ \chi_\lambda(\operatorname{diag}(z_1, \dots, z_{n-1}, 1)) = \sum_\mu \chi_\mu(\operatorname{diag}(z_1, \dots, z_{n-1})) . $$ {#eq:wint-branch}
Tutti e due i membri sono continui, quindi la relazione vale sull'intero toro di $U(n - 1)$. Un carattere determina la rappresentazione (@cor:pewe-characters).
:::

Per ogni $z \in U(1)^n$, la seconda parte della @prop:wint-schur, con $c = z_n$, dà allora
$$ \chi_\lambda(z_1, \dots, z_n) = \sum_\mu z_n^{|\lambda| - |\mu|}\,\chi_\mu(z_1, \dots, z_{n-1}) . $$ {#eq:wint-branch-weight}

Restringiamo di nuovo a $U(n - 2)$ e così via fino a $U(1)$, dove tutte le rappresentazioni irriducibili sono rette.

::: definition def:wint-gelfand-tsetlin (Schema)
Uno **schema di Gelfand-Tsetlin** con prima riga $\lambda = (\lambda_1, \dots, \lambda_n)$ è un triangolo di interi con righe di lunghezza $n, n - 1, \dots, 1$ e con $\lambda$ come prima riga, in cui due righe consecutive qualsiasi soddisfano l'@eq:wint-interlace.
:::

::: lean def:wint-gelfand-tsetlin
:::

Quindi la dimensione di $V(\lambda)$ è il numero degli schemi con prima riga $\lambda$. Per l'@eq:wint-branch-weight, lo schema con righe $r_n = \lambda, r_{n-1}, \dots, r_1$ appartiene a un vettore di peso $\mu$ con
$$ \mu_k = |r_k| - |r_{k-1}| , \qquad |r_0| = 0 . $$ {#eq:wint-pattern-weight}
Quindi la moltiplicità di $\mu$ è il numero degli schemi con questo peso. Le $V(\mu)$ nel @thm:wint-branching sono a due a due diverse. Quindi la catena $U(1) \subset \dots \subset U(n)$ determina le rette, e $V(\lambda)$ ha una base ortogonale con un vettore per ogni schema, unico a meno di fattori.

::: example ex:wint-patterns (La rappresentazione di dimensione 8)
Per $\lambda = (2, 1, 0)$ la seconda riga $(p, q)$ soddisfa $2 \ge p \ge 1 \ge q \ge 0$. Questo dà $V(2, 1)$, $V(2, 0)$, $V(1, 1)$ e $V(1, 0)$, e $8 = 2 + 3 + 1 + 2$ (@fig:wint-pattern). Su $SU(3)$ il peso $(1, 1, 1)$ è $0$, quindi questa è la rappresentazione di dimensione $8$ dell'@ex:wint-characters.
:::

::: figure fig:wint-pattern {fig=g12-wint-pattern width=1.0}
Gli otto schemi con prima riga $(2, 1, 0)$, in quattro gruppi secondo la seconda riga. I gruppi sono le parti di $V(2, 1, 0)$ rispetto a $U(2)$, e hanno dimensioni $2$, $3$, $1$ e $2$. Sotto ogni schema è indicato il suo peso. Il peso $(1, 1, 1)$ compare due volte.
:::

## Le parti delle potenze tensoriali

Il gruppo $W$ permuta $\theta_1, \dots, \theta_n$, quindi
$$ (e^{\theta_1} + \dots + e^{\theta_n})\,A_{\lambda + \rho} = \sum_{w, j} \det(w)\,e^{w(\lambda + \rho) + w\theta_j} = \sum_{j=1}^n A_{\lambda + \theta_j + \rho} . $$ {#eq:wint-add-box}
Se $\lambda + \theta_j$ non è dominante, allora $\lambda_{j-1} = \lambda_j$. In questo caso una trasposizione fissa $\lambda + \theta_j + \rho$ e il termine è $0$. Quindi
$$ V(\lambda) \otimes \mathbb{C}^n \cong \bigoplus_j V(\lambda + \theta_j) , \qquad \text{per ogni } j \text{ with } \lambda + \theta_j \text{ dominant} . $$ {#eq:wint-pieri}
Si comincia con $\lambda = 0$ e si ripete questa operazione $k$ volte. La molteplicità di $V(\lambda)$ in $(\mathbb{C}^n)^{\otimes k}$ è il numero $f^\lambda$ dei modi da $0$ a $\lambda$ che aggiungono $1$ a una componente in ogni passo e passano solo per pesi dominanti. Per l'@eq:wint-squares
$$ M_k(n) = \sum_{|\lambda| = k, \, \lambda_n \ge 0} (f^\lambda)^2 . $$ {#eq:wint-paths}
Per $n = 3$ e $k = 4$ i numeri $f^\lambda$ sono $1$, $3$, $2$ e $3$ per $\lambda = (4, 0, 0)$, $(3, 1, 0)$, $(2, 2, 0)$ e $(2, 1, 1)$. Quindi $M_4(3) = 1 + 9 + 4 + 9 = 23$. Questo è ciò che contano le medie.

::: check chk:wint-unitary
1. Restringi la rappresentazione $V(1, 0, -1)$ di $U(3)$ a $U(2)$. Confronta con la @fig:wint-pattern.
2. Quanti schemi hanno prima riga $(1, 1, 0, 0)$? Quale rappresentazione di $U(4)$ è questa?
3. Calcola $M_3(2)$ dall'@eq:wint-paths.
:::
