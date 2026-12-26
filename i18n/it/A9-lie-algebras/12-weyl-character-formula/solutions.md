---
title: Soluzioni
source: content/A9-lie-algebras/12-weyl-character-formula/solutions.md
source_hash: "dedd2536"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:wchf-opening
1. $\dim L(4, 0) = \tfrac12 \cdot 5 \cdot 1 \cdot 6 = 15$ e $\dim L(1, 4) = \tfrac12 \cdot 2 \cdot 5 \cdot 7 = 35$.
2. Ogni radice ha molteplicità $1$, quindi $0$ ha molteplicità $8 - 6 = 2$.
3. $(x - x^{-1})(x^3 + x + x^{-1} + x^{-3}) = x^4 - x^{-4}$, poiché tutti gli altri termini si cancellano.
:::

::: answer chk:wchf-characters
1. $(x^2 + 1 + x^{-2})^2 = x^4 + 2x^2 + 3 + 2x^{-2} + x^{-4}$. Sottraiamo $\operatorname{ch} V(4) = x^4 + x^2 + 1 + x^{-2} + x^{-4}$. Il resto $x^2 + 2 + x^{-2}$ è $\operatorname{ch} V(2) + \operatorname{ch} V(0)$. Quindi $V(2) \otimes V(2) \cong V(4) \oplus V(2) \oplus V(0)$.
2. Un carattere resta fisso sotto l'azione di $W$, e $s_1\omega_1 = \omega_1 - \alpha_1 \neq \omega_1$.
3. Sì. I due moduli hanno lo stesso carattere, quindi sono isomorfi per la @prop:wchf-character-determines.
:::

::: answer chk:wchf-denominator
1. Le radici positive sono le somme $\alpha_i + \dots + \alpha_j$ con $1 \leq i \leq j \leq 3$. La radice $\alpha_1$ compare in tre di esse, $\alpha_2$ in quattro e $\alpha_3$ in tre. Quindi $\rho = \tfrac12(3\alpha_1 + 4\alpha_2 + 3\alpha_3)$.
2. $A_{\omega_1} = 0$, perché $\langle\omega_1, \alpha_2\rangle = 0$. La riflessione $s_2$ fissa $\omega_1$, quindi i termini si cancellano a coppie.
3. Entrambi i membri diventano $0$. A sinistra ogni fattore è $1 - 1$. A destra ci sono tanti elementi $w$ con $\varepsilon(w) = 1$ quanti con $\varepsilon(w) = -1$.
:::

::: answer chk:wchf-infinitesimal
1. Solo per $\lambda = -1$, la soluzione di $\lambda = -\lambda - 2$.
2. Per il teorema di Harish-Chandra sono i pesi $w\rho - \rho$. Lo stabilizzatore di $\rho$ in $W$ è $\{1\}$, quindi ce ne sono sei. Sono i sei pesi dell'@ex:hwm-six.
:::

::: answer chk:wchf-freudenthal
1. Il modulo aggiunto è $L(\theta)$. Quindi $(\theta, \theta + 2\rho) = 1$ per la forma che deriva dalla forma di Killing.
2. Prendiamo $(\alpha, \alpha) = 2$ e sia $\mu$ il peso con $\mu(h) = m - 2j$, con $1 \leq j \leq m$. La norma del peso con autovalore $a$ è $\tfrac12a^2$. Quindi il fattore è $\tfrac12\bigl((m + 1)^2 - (m - 2j + 1)^2\bigr) = 2j(m + 1 - j)$. Se tutte le molteplicità superiori sono $1$, allora il secondo membro è $2\sum_{k=1}^{j} (m - 2j + 2k) = 2j(m + 1 - j)$. Quindi la molteplicità in $\mu$ è $1$.
3. $\alpha_1$, $\alpha_2$ e $\alpha_1 + \alpha_2$. Le radici raddoppiate non sono pesi.
:::

::: answer chk:wchf-character-formula
1. L'omomorfismo $\mathbb{Z}[\Lambda] \to \mathbb{Z}$ con $e^\mu \mapsto 1$ manda $D$ in $0$. Un elemento invertibile non può andare in $0$.
2. Dice che $\operatorname{ch} L(0) = 1$, poiché numeratore e denominatore sono uguali.
3. Questi sono i $\mu$ in $-Q^+$ con $\lvert\mu + \rho\rvert = \lvert\rho\rvert$. I vettori $\mu + \rho$ stanno in $Q$ e hanno la lunghezza di $\rho = \alpha_1 + \alpha_2$, quindi sono le sei radici. Così $S$ è formato da $0$, $-\alpha_1$, $-\alpha_2$, $-2\alpha_1 - \alpha_2$, $-\alpha_1 - 2\alpha_2$ e $-2\alpha_1 - 2\alpha_2$.
:::

::: answer chk:wchf-dimension
1. $A = 4$ e $B = 1$ nell'@eq:wchf-g2-dimension danno $\tfrac1{120} \cdot 4 \cdot 1 \cdot 5 \cdot 6 \cdot 7 \cdot 11 = 77$.
2. Il teorema dà $\dim V(m) = m + 1$. Con $(\alpha, \alpha) = 2$, l'@eq:wchf-principal è $\sum_{i=0}^{m} e^{t(m - 2i)/2} = (e^{t(m + 1)/2} - e^{-t(m + 1)/2})/(e^{t/2} - e^{-t/2})$.
3. $\dim L(k\rho) = (k + 1)^N$ con $N = \lvert\Phi^+\rvert$, poiché ogni fattore è $(k + 1)(\rho, \alpha)/(\rho, \alpha)$.
:::

::: answer chk:wchf-kostant
1. Siano $m$ e $a$ i valori di $\lambda$ e $\mu$ su $h$. Se $m - a$ è dispari, entrambi i termini sono $0$. Altrimenti $m_\lambda(\mu) = p(\tfrac{m - a}2\alpha) - p(\tfrac{-m - a - 2}2\alpha)$, e $p(k\alpha) = 1$ per $k \geq 0$ e $0$ per $k < 0$. Per $a > m$ si ha $0 - 0$. Per $-m \leq a \leq m$ si ha $1 - 0$. Per $a \leq -m - 2$ si ha $1 - 1$.
2. Per $w = 1$ il termine è $p(k\rho) = k + 1$. Per $w \neq 1$ la radice $w\rho$ è una tra $\alpha_1$, $\alpha_2$ o una radice negativa. Allora $(k + 1)w\rho - \rho$ ha un coefficiente negativo. Quindi $m_\lambda(0) = k + 1$.
:::

::: answer chk:wchf-tensor
1. Qui $\mu + \rho = (3, 1)$. I tre pesi danno $(4, 1)$, $(2, 2)$ e $(3, 0)$. L'ultimo giace su uno specchio. Quindi $L(2, 0) \otimes L(1, 0) \cong L(3, 0) \oplus L(1, 1)$, e $18 = 10 + 8$.
2. Una volta. Tutti i pesi del prodotto tensoriale sono $\leq \lambda + \mu$, e $\lambda + \mu$ ha molteplicità $1$.
:::

::: answer chk:wchf-link-a8
1. I pesi sono quelli dei prodotti $e_ie_j$ con $i \leq j$. Quindi il valore è $t_1^2 + t_2^2 + t_3^2 + t_1t_2 + t_1t_3 + t_2t_3 = 3 - 1 - 1 + 1 = 2$.
2. Con $x = e^{iu}$, l'@eq:wchf-sl2-character dà $\sin((m + 1)u)/\sin u$ quando $u$ non è un multiplo di $\pi$.
:::

## Esercizi

::: solution exr:wchf-dims-sl3
1. $1$ in $(0, 0)$. $3$ in $(1, 0)$ e $(0, 1)$. $6$, $8$, $6$ in $(2, 0)$, $(1, 1)$, $(0, 2)$. $10$, $15$, $15$, $10$ in $(3, 0)$, $(2, 1)$, $(1, 2)$, $(0, 3)$.
2. Se $a + 1$ e $b + 1$ sono entrambi dispari, allora la loro somma $a + b + 2$ è pari. Quindi uno dei tre fattori è pari.
:::

::: solution exr:wchf-product-sl2
1. $(x^2 + 1 + x^{-2})(x + x^{-1}) = x^3 + 2x + 2x^{-1} + x^{-3}$.
2. Questa è $(x^3 + x + x^{-1} + x^{-3}) + (x + x^{-1})$. Quindi $V(2) \otimes V(1) \cong V(3) \oplus V(1)$ per la @prop:wchf-character-determines.
:::

::: solution exr:wchf-rho-g2
Le radici positive sono $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$, $2\alpha_1 + \alpha_2$, $3\alpha_1 + \alpha_2$ e $3\alpha_1 + 2\alpha_2$. I coefficienti di $\alpha_1$ sommano a $1 + 0 + 1 + 2 + 3 + 3 = 10$, e quelli di $\alpha_2$ a $0 + 1 + 1 + 1 + 1 + 2 = 6$. Quindi $\rho = 5\alpha_1 + 3\alpha_2$. Allora $\langle\rho, \alpha_1\rangle = 5 \cdot 2 + 3 \cdot (-3) = 1$ e $\langle\rho, \alpha_2\rangle = 5 \cdot (-1) + 3 \cdot 2 = 1$.
:::

::: solution exr:wchf-tensor-other-side
Abbiamo $(1, 1) + \rho = (2, 2)$. I pesi $(1, 0)$, $(-1, 1)$ e $(0, -1)$ danno $(3, 2)$, $(1, 3)$ e $(2, 1)$. Tutti e tre sono strettamente dominanti. Sottraendo $\rho$ si ottengono $(2, 1)$, $(0, 2)$ e $(1, 0)$. Quindi $L(1, 1) \otimes L(1, 0) \cong L(2, 1) \oplus L(0, 2) \oplus L(1, 0)$. Nell'esempio c'erano otto termini, tre sugli specchi e uno con segno $-$. È più comodo prendere i pesi del modulo più piccolo.
:::

::: solution exr:wchf-rho-pairs
1. Per il @lem:wgrp-simple-permutes, $s_i$ permuta l'insieme $P$ delle radici positive diverse da $\alpha_i$. Per $\beta \in P$ si ha $\langle s_i\beta, \alpha_i\rangle = \langle\beta, s_i\alpha_i\rangle = -\langle\beta, \alpha_i\rangle$, perché $s_i$ conserva la forma. Quindi la somma su $P$ è uguale al proprio opposto, ed è $0$.
2. L'unica radice positiva rimanente è $\alpha_i$, con $\langle\alpha_i, \alpha_i\rangle = 2$. Quindi $\langle2\rho, \alpha_i\rangle = 2$. L'applicazione $v \mapsto (\langle v, \alpha_i\rangle)_i$ è iniettiva su $E$, perché gli $\alpha_i$ generano $E$. Sia $\rho$ sia $\omega_1 + \dots + \omega_\ell$ hanno immagine $(1, \dots, 1)$, quindi sono uguali.
:::

::: solution exr:wchf-casimir-lowest
1. L'elemento $w_0$ manda $\Phi^+$ in $-\Phi^+$ (@prop:wgrp-longest). Quindi $w_0\lambda - \alpha = w_0(\lambda - w_0\alpha)$ per $\alpha \in \Phi^+$, e $-w_0\alpha$ è una radice positiva. Il vettore $\lambda - w_0\alpha$ non è $\leq \lambda$, quindi non è un peso, e nemmeno lo è $w_0\lambda - \alpha$. Quindi $y_\alpha u = 0$. Nell'@eq:wchf-casimir abbiamo $x_\alpha y_\alpha + y_\alpha x_\alpha = 2x_\alpha y_\alpha - t_\alpha$, e questo agisce su $u$ come $-(w_0\lambda, \alpha)$. Quindi il valore è $(w_0\lambda, w_0\lambda) - (w_0\lambda, 2\rho)$. Poiché $w_0\rho = -\rho$ e $w_0$ conserva la forma, si ha $(\lambda, \lambda) + (w_0\lambda, 2w_0\rho) = (\lambda, \lambda + 2\rho)$.
2. Per $i \neq j$ le matrici $E_{ij}$ ed $E_{ji}$ sono duali rispetto alla forma $\operatorname{tr}(xy)$. La somma $\sum_{i \neq j} E_{ij}E_{ji}e_1$ contiene i termini con $i = 1$ e $j = 2, 3$, quindi vale $2e_1$. La parte che viene da $H$ dà $(\varepsilon_1, \varepsilon_1)$. L'elemento $t = E_{11} - \tfrac13I$ di $H$ soddisfa $\operatorname{tr}(th) = \varepsilon_1(h)$ per $h \in H$, quindi questa è $\operatorname{tr}(t^2) = \tfrac49 + \tfrac19 + \tfrac19 = \tfrac23$. Il valore è $\tfrac83$. L'@eq:wchf-casimir-sl3 dà $\tfrac23 + 2 = \tfrac83$ in $(1, 0)$.
:::

::: solution exr:wchf-zero-weight
Prendiamo $(\alpha, \alpha) = 2$. Qui $\lambda = \rho = \alpha_1 + \alpha_2$. Il fattore in $\mu = 0$ è $\lvert2\rho\rvert^2 - \lvert\rho\rvert^2 = 8 - 2 = 6$. I pesi dominanti non nulli $\leq \rho$ sono solo $\rho$, quindi tutti i pesi non nulli stanno nell'orbita di $\rho$. Sono le sei radici, con molteplicità $1$, e $k\alpha$ con $k \geq 2$ non è un peso. Il secondo membro è $2 \cdot 3 \cdot (\alpha, \alpha) = 12$. Dunque $6m(0) = 12$ e $m(0) = 2$.
:::

::: solution exr:wchf-a2-denominator
Il prodotto è $(a - a^{-1})(b - b^{-1})(ab - a^{-1}b^{-1})$. I primi due fattori danno $ab - ab^{-1} - a^{-1}b + a^{-1}b^{-1}$. Moltiplichiamo per $ab$ e per $-a^{-1}b^{-1}$:
$$ (a^2b^2 - a^2 - b^2 + 1) + (-1 + b^{-2} + a^{-2} - a^{-2}b^{-2}) . $$
I termini $1$ e $-1$ si cancellano. Con $a^2 = e^{\alpha_1}$, $b^2 = e^{\alpha_2}$ e $\rho = \alpha_1 + \alpha_2$ si ottiene
$$ e^\rho - e^{\alpha_1} - e^{\alpha_2} + e^{-\alpha_1} + e^{-\alpha_2} - e^{-\rho} . $$
Ora $s_1\rho = \rho - \alpha_1 = \alpha_2$ e $s_2\rho = \alpha_1$, entrambi con segno $-$. Allora $s_1s_2\rho = s_1\alpha_1 = -\alpha_1$ e $s_2s_1\rho = -\alpha_2$, con segno $+$. L'ultimo elemento $s_1s_2s_1$ manda $\rho$ in $s_1(-\alpha_2) = -\alpha_1 - \alpha_2 = -\rho$, con segno $-$. Quindi la somma è $A_\rho$.
:::

::: solution exr:wchf-g2-dims
Con $(\alpha_1, \alpha_1) = 2$ e $(\alpha_2, \alpha_2) = 6$ si ha $d_1 = 1$ e $d_2 = 3$. Per $A = a + 1$ e $B = b + 1$, l'@eq:wchf-pairing dà le colonne.

| $\lambda$ | $A$ | $3B$ | $A + 3B$ | $2A + 3B$ | $3A + 3B$ | $3A + 6B$ | prodotto |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $0$ | $1$ | $3$ | $4$ | $5$ | $6$ | $9$ | $3240$ |
| $(1, 0)$ | $2$ | $3$ | $5$ | $7$ | $9$ | $12$ | $22680$ |
| $(0, 1)$ | $1$ | $6$ | $7$ | $8$ | $9$ | $15$ | $45360$ |
| $(2, 0)$ | $3$ | $3$ | $6$ | $9$ | $12$ | $15$ | $87480$ |
| $(1, 1)$ | $2$ | $6$ | $8$ | $10$ | $12$ | $18$ | $207360$ |

Dividiamo per $3240$ e otteniamo $7$, $14$, $27$ e $64$.
:::

::: solution exr:wchf-linked
1. $s_i(\tau + \rho) = \tau + \rho - \langle\tau + \rho, \alpha_i\rangle\alpha_i$.
2. Poiché $\langle\rho, \alpha_i\rangle = 1$, $k = \langle\tau, \alpha_i\rangle + 1$ è un intero. Se $k = 0$, allora $\tau' = \tau$. Sia $k \geq 1$. Allora $\langle\tau, \alpha_i\rangle = k - 1 \geq 0$ e per il @lem:hwm-simple-step $M(\tau)$ ha un vettore di peso massimo di peso $\tau - k\alpha_i = \tau'$. Un elemento $z \in Z(\mathfrak{g})$ agisce su questo vettore come $\chi_{\tau'}(z)$ e su tutto $M(\tau)$ come $\chi_\tau(z)$. Quindi i numeri sono uguali. Se $k < 0$, allora $\langle\tau' + \rho, \alpha_i\rangle = -k \geq 1$ e $s_i(\tau' + \rho) - \rho = \tau$. Quindi il caso precedente si applica con $\tau$ e $\tau'$ scambiati.
3. Gli elementi $s_i$ generano $W$. Applichiamo il punto 2 più volte per ottenere l'enunciato per $\tau \in \Lambda$ e ogni $w$. Fissiamo ora $z \in Z(\mathfrak{g})$. Per il teorema PBW $z$ è una combinazione di prodotti $y^ah^bx^c$, con un monomio $h^b$ nella base $h_{\alpha_1}, \dots, h_{\alpha_\ell}$ di $H$. Su $v_\tau$ i prodotti con $c \neq 0$ danno $0$. Quelli con $c = 0$ e $a \neq 0$ danno vettori di pesi inferiori. Quelli con $a = c = 0$ danno $\prod_i \tau(h_{\alpha_i})^{b_i}v_\tau$. Quindi $\chi_\tau(z)$ è un polinomio nei numeri $\tau(h_{\alpha_i})$. Per $w$ fissato la funzione $\tau \mapsto \chi_\tau(z) - \chi_{w(\tau + \rho) - \rho}(z)$ è anch'essa un polinomio. È $0$ quando tutti i $\tau(h_{\alpha_i})$ sono interi. Un polinomio che è $0$ su $\mathbb{Z}^\ell$ è $0$, per induzione sul numero di variabili. Quindi l'enunciato vale per ogni $\tau \in H^*$.
:::

::: solution exr:wchf-strings
1. Nella base dell'@eq:sltw-action abbiamo $fv_i = (i + 1)v_{i+1}$ per $i < m$, $fv_m = 0$ ed $ev_{i+1} = (m - i)v_i$. Quindi $efv_i = (i + 1)(m - i)v_i$, anche per $i = m$. Gli autovalori di $h$ su $v_0, \dots, v_i$ sono $m, m - 2, \dots, m - 2i$. Hanno media $m - i$, quindi la loro somma è $(i + 1)(m - i)$.
2. La somma $X = \bigoplus_k V_{\mu + k\alpha}$ è fissa rispetto a $e$, $h$, $f$, e $h$ ha autovalore $n + 2k$ su $V_{\mu + k\alpha}$, dove $n = \langle\mu, \alpha\rangle$. Questi autovalori sono diversi per $k$ diversi. Quindi in una decomposizione di $X$ in somma diretta di addendi irriducibili, ogni spazio di peso di $X$ è la somma degli spazi di peso degli addendi. Sia $Y \cong V(m)$ un addendo. Dimostriamo che $Y$ dà lo stesso valore su entrambi i membri di
$$ \operatorname{tr}_{V_\mu}(ef) = \sum_{k \geq 0} \langle\mu + k\alpha, \alpha\rangle\, m(\mu + k\alpha) . $$
Se $n$ è un autovalore di $h$ su $Y$, questo è il punto 1. Altrimenti $Y$ dà $0$ al primo membro. Tutti gli autovalori su $Y$ hanno la parità di $n$, quindi $m < \lvert n\rvert$. Se $n > m$, nessun autovalore su $Y$ è $\geq n$, e $Y$ dà $0$ al secondo membro. Se $n < -m$, tutti gli autovalori su $Y$ sono $> n$. La loro somma è $m + (m - 2) + \dots + (-m) = 0$, quindi $Y$ dà di nuovo $0$.
3. Scegliamo $x_\alpha = e$. Allora $y_\alpha = \tfrac12(\alpha, \alpha)f$, perché $[e, f] = h_\alpha = 2t_\alpha/(\alpha, \alpha)$ e $[x_\alpha, y_\alpha] = t_\alpha$. Moltiplichiamo l'equazione del punto 2 per $\tfrac12(\alpha, \alpha)$. Otteniamo
$$ \operatorname{tr}_{V_\mu}(x_\alpha y_\alpha) = \sum_{k \geq 0} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) . $$
Inoltre $x_\alpha y_\alpha + y_\alpha x_\alpha = 2x_\alpha y_\alpha - t_\alpha$. Quindi per l'@eq:wchf-casimir la traccia dell'elemento di Casimir su $V_\mu$ è
$$ (\mu, \mu)m(\mu) + \sum_{\alpha \in \Phi^+} \Bigl(2\sum_{k \geq 0} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) - (\mu, \alpha)m(\mu)\Bigr) . $$
I termini con $k = 0$ e gli ultimi termini danno insieme $\sum_\alpha (\mu, \alpha)m(\mu) = (\mu, 2\rho)m(\mu)$. Per la @prop:wchf-casimir-value la traccia è $(\lambda, \lambda + 2\rho)m(\mu)$. Sottraiamo $(\mu, \mu + 2\rho)m(\mu)$ e usiamo $(\nu, \nu + 2\rho) = \lvert\nu + \rho\rvert^2 - \lvert\rho\rvert^2$ per $\nu = \lambda$ e $\nu = \mu$. Questa è la formula.
:::

::: solution exr:wchf-laplacian
1. Per $f = e^\mu$ e $g = e^\nu$ questa è $(\mu + \nu, \mu + \nu) = (\mu, \mu) + 2(\mu, \nu) + (\nu, \nu)$. Entrambi i membri sono bilineari in $f$ e $g$.
2. Il coefficiente di $e^\mu$ in $e^{-\alpha}G_\alpha$ è $g_\alpha(\mu + \alpha)$. Le applicazioni $x_\alpha : V_\mu \to V_{\mu + \alpha}$ e $y_\alpha$ nel verso opposto danno $\operatorname{tr}_{V_\mu}(y_\alpha x_\alpha) = g_\alpha(\mu + \alpha)$. La parentesi $[x_\alpha, y_\alpha] = t_\alpha$ è $(\mu, \alpha)$ su $V_\mu$. Quindi $g_\alpha(\mu) - g_\alpha(\mu + \alpha) = (\mu, \alpha)m_\lambda(\mu)$, che è la prima equazione. La traccia dell'elemento di Casimir su $V_\mu$ è $(\lambda, \lambda + 2\rho)m_\lambda(\mu)$, e per l'@eq:wchf-casimir essa è $(\mu, \mu)m_\lambda(\mu) + \sum_\alpha (g_\alpha(\mu) + g_\alpha(\mu + \alpha))$. Questa è la seconda equazione.
3. Sia $D_\alpha$ il prodotto dei fattori $e^{\beta/2} - e^{-\beta/2}$ sulle radici positive $\beta \neq \alpha$. Per $g$ fissato l'applicazione $f \mapsto B(f, g)$ soddisfa la regola del prodotto. Inoltre $B(e^{\pm\alpha/2}, \chi) = \pm\tfrac12e^{\pm\alpha/2}\nabla_\alpha(\chi)$. Quindi
$$ 2B(D, \chi) = \sum_{\alpha \in \Phi^+} D_\alpha\,(e^{\alpha/2} + e^{-\alpha/2})\nabla_\alpha(\chi) . $$
Dall'altra parte $D = D_\alpha e^{\alpha/2}(1 - e^{-\alpha})$, quindi per il punto 2
$$ D(1 + e^{-\alpha})G_\alpha = D_\alpha e^{\alpha/2}(1 + e^{-\alpha})\nabla_\alpha(\chi) = D_\alpha(e^{\alpha/2} + e^{-\alpha/2})\nabla_\alpha(\chi) . $$
Quindi $D\sum_\alpha (1 + e^{-\alpha})G_\alpha = 2B(D, \chi)$, e il punto 2 dà $2B(D, \chi) = (\lambda, \lambda + 2\rho)D\chi - D\mathcal{L}(\chi)$. Per l'identità del denominatore tutti i termini di $D$ sono $\pm e^{w\rho}$, quindi $\mathcal{L}(D) = \lvert\rho\rvert^2D$. Per il punto 1
$$ \mathcal{L}(D\chi) = \lvert\rho\rvert^2D\chi + 2B(D, \chi) + D\mathcal{L}(\chi) = \bigl(\lvert\rho\rvert^2 + (\lambda, \lambda + 2\rho)\bigr)D\chi = \lvert\lambda + \rho\rvert^2D\chi . $$
4. Per il punto 3 ogni $\nu$ con coefficiente non nullo in $D\chi$ soddisfa $\lvert\nu\rvert = \lvert\lambda + \rho\rvert$. I pesi di $D$ sono $\leq \rho$ e quelli di $\chi$ sono $\leq \lambda$, quindi $\nu \leq \lambda + \rho$. Il coefficiente in $\lambda + \rho$ è $1$. Il prodotto $D\chi$ è alternante, quindi per il @lem:wchf-alternating è una combinazione degli $A_\nu$ con $\nu$ strettamente dominante di questo tipo. Per un $\nu$ di questo tipo scriviamo $\lambda + \rho - \nu = \sum k_i\alpha_i$ con $k_i \geq 0$. Allora $0 = \lvert\lambda + \rho\rvert^2 - \lvert\nu\rvert^2 = \sum k_i(\lambda + \rho + \nu, \alpha_i)$. Tutti i numeri $(\lambda + \rho + \nu, \alpha_i)$ sono positivi, quindi tutti i $k_i$ sono $0$. Quindi $\nu = \lambda + \rho$ e $D\chi = A_{\lambda + \rho}$. Poiché $D = A_\rho$, questa è la formula dei caratteri.
:::

::: solution exr:wchf-q-dimension
1. Le coradici $\alpha^\vee = 2\alpha/(\alpha, \alpha)$ formano un sistema di radici in $E$ con le stesse riflessioni, quindi con lo stesso gruppo $W$. Se $\gamma$ è un vettore regolare con $\Phi^+ = \{\alpha : (\gamma, \alpha) > 0\}$, allora le $\alpha^\vee$ con $\alpha \in \Phi^+$ costituiscono un insieme di radici positive di $\Phi^\vee$. Sia $\rho^\vee$ la metà della loro somma. Un $\alpha_i^\vee$ non è somma di due coradici positive: i multipli positivi di queste coradici sono radici positive $\beta$, $\beta'$, e allora $\alpha_i$ sarebbe una combinazione di $\beta$ e $\beta'$ con coefficienti positivi. Quindi entrambe sarebbero multiple di $\alpha_i$, una contraddizione. Dunque le $\alpha_i^\vee$ sono radici semplici di $\Phi^\vee$. Sono $\ell$, quindi costituiscono la base. Per la @prop:wchf-rho applicata a $\Phi^\vee$ e per l'@eq:rsys-dual-pairing si ottiene
$$ (\alpha_i, \rho^\vee) = 2(\rho^\vee, \alpha_i^\vee)/(\alpha_i^\vee, \alpha_i^\vee) = 1 . $$
Quindi un peso $\mu$ di profondità $j$ soddisfa $(\lambda - \mu, \rho^\vee) = j$.

L'identità del denominatore per $\Phi^\vee$ è $\sum_w \varepsilon(w)e^{w\rho^\vee} = \prod_{\alpha \in \Phi^+} (e^{\alpha^\vee/2} - e^{-\alpha^\vee/2})$. Per $\nu \in \Lambda$ sostituiamo $e^\sigma$ con $q^{-(\sigma, \nu)}$. Questo rispetta i prodotti. Poiché $(\alpha^\vee, \nu) = \langle\nu, \alpha\rangle$, si ottiene
$$ \sum_{w \in W} \varepsilon(w)q^{-(w\nu, \rho^\vee)} = \prod_{\alpha \in \Phi^+} \bigl(q^{-\langle\nu, \alpha\rangle/2} - q^{\langle\nu, \alpha\rangle/2}\bigr) = q^{-(\nu, \rho^\vee)}\prod_{\alpha \in \Phi^+} \bigl(1 - q^{\langle\nu, \alpha\rangle}\bigr) , $$
dove a sinistra abbiamo sostituito $w$ con $w^{-1}$ e a destra abbiamo usato $\sum_{\alpha} \tfrac12\langle\nu, \alpha\rangle = (\nu, \rho^\vee)$. Il primo membro è il valore di $A_\nu$ mediante $e^\mu \mapsto q^{-(\mu, \rho^\vee)}$. Applichiamo questa applicazione a $A_\rho \cdot \operatorname{ch} L(\lambda) = A_{\lambda + \rho}$. Per $q > 0$, $q \neq 1$ il valore di $A_\rho$ non è $0$, perché tutti gli $\langle\rho, \alpha\rangle$ sono positivi. Quindi
$$ \sum_\mu m_\lambda(\mu)q^{-(\mu, \rho^\vee)} = q^{-(\lambda, \rho^\vee)}\prod_{\alpha \in \Phi^+} \frac{1 - q^{\langle\lambda + \rho, \alpha\rangle}}{1 - q^{\langle\rho, \alpha\rangle}} . $$
Moltiplichiamo per $q^{(\lambda, \rho^\vee)}$.
2. Per $q \to 1$ il primo membro tende a $\sum d_j = \dim L(\lambda)$. Il quoziente $(1 - q^r)/(1 - q)$ tende a $r$ per ogni reale $r$. Quindi il secondo membro tende a $\prod \langle\lambda + \rho, \alpha\rangle/\langle\rho, \alpha\rangle$.
3. I numeri $\langle\lambda + \rho, \alpha\rangle$ sono $3, 3, 6$ e i $\langle\rho, \alpha\rangle$ sono $1, 1, 2$. Quindi la somma è
$$ (1 + q + q^2)^2(1 + q^2 + q^4) = 1 + 2q + 4q^2 + 4q^3 + 5q^4 + 4q^5 + 4q^6 + 2q^7 + q^8 . $$
I numeri $d_0, \dots, d_8$ sono $1, 2, 4, 4, 5, 4, 4, 2, 1$, con somma $27$.
:::

::: solution exr:wchf-kostant-recursion
1. Confrontiamo i coefficienti di $e^{\mu + \rho}$ in $A_\rho \cdot \operatorname{ch} L(\lambda) = A_{\lambda + \rho}$. A sinistra è $\sum_w \varepsilon(w)m_\lambda(\mu + \rho - w\rho)$. A destra i punti $u(\lambda + \rho)$ sono distinti, perché $\lambda + \rho$ è strettamente dominante. Quindi il coefficiente è $\varepsilon(u)$ oppure $0$.
2. Per il @lem:wchf-verma-character con $\lambda = 0$ e per l'@eq:wchf-partition, $D \cdot \sum_\gamma p(\gamma)e^{-\gamma} = e^\rho$ in $\mathcal{E}$. Qui $D = \sum_w \varepsilon(w)e^{w\rho}$. Il coefficiente di $e^{\rho - \gamma}$ a sinistra è la somma di $\varepsilon(w)p(\gamma')$ sulle coppie con $w\rho - \gamma' = \rho - \gamma$, cioè $\gamma' = \gamma - (\rho - w\rho)$.
3. Sia $K(\mu) = \sum_u \varepsilon(u)p(u(\lambda + \rho) - (\mu + \rho))$. Allora
$$ \sum_{w \in W} \varepsilon(w)K(\mu + \rho - w\rho) = \sum_{u \in W} \varepsilon(u)\sum_{w \in W} \varepsilon(w)\,p\bigl(u(\lambda + \rho) - (\mu + \rho) - (\rho - w\rho)\bigr) . $$
Se $u(\lambda + \rho) - (\mu + \rho)$ appartiene a $Q$, allora per il punto 2 la somma interna vale $1$ quando $u(\lambda + \rho) = \mu + \rho$ e $0$ altrimenti. Se non appartiene a $Q$, allora tutti i termini della somma interna sono $0$, poiché $\rho - w\rho \in Q$. Quindi $K$ ha la proprietà del punto 1.

Sia $\delta = m_\lambda - K$. Allora $\sum_w \varepsilon(w)\delta(\mu + \rho - w\rho) = 0$, quindi
$$ \delta(\mu) = -\sum_{w \neq 1} \varepsilon(w)\,\delta(\mu + (\rho - w\rho)) . $$
Ogni $\rho - w\rho$ con $w \neq 1$ è un elemento non nullo di $Q^+$, perché $\rho$ è strettamente dominante. Se $\mu \leq \lambda$ è falso, allora $\delta(\mu) = 0$. Per $m_\lambda$ ciò segue dal @thm:hwm-structure. Per $K$ segue da $u(\lambda + \rho) \leq \lambda + \rho$. Per $\mu = \lambda - \sum k_i\alpha_i$ si procede per induzione su $\sum k_i \geq 0$. Tutti i termini a destra hanno una somma minore oppure non sono $\leq \lambda$, quindi sono uguali a $0$. Così $\delta = 0$.
:::

::: solution exr:wchf-kostant-source
1. Per l'@eq:wchf-kostant con $\nu = \lambda + \rho$ dobbiamo dimostrare che per $w \neq 1$ il vettore $w\nu - \nu + \gamma$ non appartiene a $Q^+$. Il vettore $w\nu$ non è dominante, perché ogni orbita ha un solo vettore dominante e $\nu$ ha stabilizzatore $\{1\}$. Quindi esiste un $i$ tale che $\langle w\nu, \alpha_i\rangle < 0$. Poniamo $\beta = -w^{-1}\alpha_i$. Allora $n = \langle\nu, \beta\rangle = -\langle w\nu, \alpha_i\rangle > 0$, e $\beta$ è una radice positiva perché $\nu$ è dominante. La coradice di $\beta$ è una somma di coradici semplici con coefficienti interi $\geq 0$ non tutti nulli. Quindi $n \geq \min_j \langle\nu, \alpha_j\rangle \geq k_i + 1$. Ora
$$ \nu - w\nu = (\nu - s_iw\nu) + (s_iw\nu - w\nu) = (\nu - s_iw\nu) + n\alpha_i . $$
La prima parentesi sta in $Q^+$, poiché $\nu$ è dominante. Quindi il coefficiente di $\alpha_i$ in $\gamma - (\nu - w\nu)$ è al più $k_i - n < 0$. Resta solo $w = 1$, con il termine $p(\gamma)$.
2. Poniamo $A = a + 1$ e $B = b + 1$. I vettori $\nu - w\nu$ sono $0$, $A\alpha_1$ e $B\alpha_2$ per $w = 1, s_1, s_2$. Per gli altri tre valori di $w$ sono $(A + B)\alpha_1 + B\alpha_2$, $A\alpha_1 + (A + B)\alpha_2$ e $(A + B)(\alpha_1 + \alpha_2)$. Poiché $\mu$ è dominante,
$$ a - 2k + l \geq 0, \qquad b - 2l + k \geq 0 . $$
Due volte la prima più la seconda dà $3k \leq 2a + b$, quindi $k < A + B$. Allo stesso modo $l < A + B$. Quindi gli ultimi tre valori di $w$ danno $0$, e
$$ m_\lambda(\mu) = p(k\alpha_1 + l\alpha_2) - p((k - A)\alpha_1 + l\alpha_2) - p(k\alpha_1 + (l - B)\alpha_2) . $$
Per l'@eq:hwm-partition-a2 il primo termine è $\min(k, l) + 1$. Se $k \leq a$ e $l \leq b$, gli altri termini sono $0$. Allora $\min(k, l) \leq a$ e $\min(k, l) \leq b$, e la tesi vale. Sia $k > a$. La prima disuguaglianza dà $l \geq k + (k - a) > k$. La seconda dà $b \geq l + (l - k) > l$. Quindi il terzo termine è $0$, e $m_\lambda(\mu) = (k + 1) - (k - A + 1) = A = a + 1$. Poiché $a < k < l < b$, questo è $\min(k, l, a, b) + 1$. Il caso $l > b$ è analogo con le due radici scambiate.
3. I pesi $(2, 2)$, $(0, 3)$, $(3, 0)$, $(1, 1)$ e $(0, 0)$ hanno $(k, l) = (0, 0)$, $(1, 0)$, $(0, 1)$, $(1, 1)$ e $(2, 2)$. Quindi le molteplicità sono $1, 1, 1, 2, 3$, come nell'@ex:wchf-freudenthal-22.
:::

::: solution exr:wchf-adjoint-zero
1. L'elemento di Casimir della forma di Killing agisce su $\mathfrak{g} = L(\theta)$ come uno scalare $s$. La sua traccia in questa rappresentazione è $\sum_i \operatorname{tr}(\operatorname{ad} x_i \operatorname{ad} y_i) = \sum_i \kappa(x_i, y_i) = \dim \mathfrak{g}$ per basi duali, quindi $s = 1$. Nell'@eq:wchf-freudenthal con $\mu = 0$ il fattore è $\lvert\theta + \rho\rvert^2 - \lvert\rho\rvert^2 = 1$. I pesi non nulli sono le radici, con molteplicità $1$. Per una radice $\alpha$ il vettore $k\alpha$ con $k \geq 2$ non è una radice. Quindi $m(0) = 2\sum_{\alpha \in \Phi^+} (\alpha, \alpha) = \sum_{\alpha \in \Phi} (\alpha, \alpha)$. Qui $m(0) = \dim H$.

Per l'altra dimostrazione siano $u_1, \dots, u_\ell$ una base ortonormale di $E$. Per l'@eq:rtsp-form-as-sum, $1 = (u_j, u_j) = \sum_{\alpha \in \Phi} (\alpha, u_j)^2$. La somma su $j$ è $\ell = \sum_{\alpha \in \Phi} (\alpha, \alpha)$.
2. L'orbita di una radice corta contiene un vettore dominante, ed è una radice corta. Supponiamo che $\beta \neq \beta'$ siano due radici corte dominanti. Una radice dominante $\beta = \sum k_i\alpha_i$ è positiva, e tutti i $k_i$ sono positivi. Infatti sia $k_i = 0$. Allora $(\beta, \alpha_i) = \sum_j k_j(\alpha_j, \alpha_i) \leq 0$. Quindi questa è $0$, e $\alpha_i$ è ortogonale a tutti gli $\alpha_j$ con $k_j > 0$. Allora la base si spezza in due parti ortogonali, contro l'irriducibilità (@prop:rsys-irreducible-base). Quindi $(\beta, \beta') = \sum k_i(\alpha_i, \beta') > 0$, poiché $\beta' \neq 0$ è dominante. Due radici diverse della stessa lunghezza con prodotto positivo soddisfano $\langle\beta, \beta'\rangle = 1$. Quindi $\beta - \beta' = s_{\beta'}\beta$ è una radice. Se è negativa scambiamo i nomi, così da averla positiva. Allora $(\beta', \beta - \beta') \geq 0$, perché $\beta'$ è dominante. Ma $(\beta', \beta) - (\beta', \beta') = -\tfrac12(\beta', \beta') < 0$, una contraddizione.
3. Ogni peso $\mu$ di $L(\theta_s)$ soddisfa $(\mu, \mu) \leq (\theta_s, \theta_s)$ per l'@eq:hwm-norm. Il modulo è generato dai vettori che si ottengono da un vettore di peso massimo con gli $f_i$ delle radici semplici (@lem:hwm-generators). Quindi ogni peso si raggiunge da $\theta_s$ passando per altri pesi, sottraendo una radice semplice alla volta. Dimostriamo che ogni passaggio porta da una radice corta o $0$ a una radice corta o $0$.

   - Sia $\nu$ una radice corta e sia $\nu - \alpha_i$ un peso. Se $\nu = \alpha_i$, il risultato è $0$. Sia $\nu \neq \alpha_i$. Da $\lvert\nu - \alpha_i\rvert^2 \leq \lvert\nu\rvert^2$ si ricava $2(\nu, \alpha_i) \geq (\alpha_i, \alpha_i)$, quindi $\langle\nu, \alpha_i\rangle \geq 1$. Poiché $\nu$ non è più lunga di $\alpha_i$ e non è un suo multiplo, si ha $\langle\nu, \alpha_i\rangle < 2$ per la disuguaglianza di Cauchy e Schwarz. Dunque $\nu - \alpha_i = s_i\nu$ è una radice corta.
   - Sia $\nu = 0$ e sia $-\alpha_i$ un peso. Allora $(\alpha_i, \alpha_i) \leq (\theta_s, \theta_s)$, quindi $-\alpha_i$ è una radice corta.

   Per la parte 2 tutte le radici corte stanno nell'orbita di $\theta_s$. Quindi tutte sono pesi, con molteplicità $1$. Ora prendiamo $\mu = 0$ nella formula di Freudenthal. I pesi $k\alpha$ con $k \geq 1$ e $\alpha \in \Phi^+$ sono le radici corte positive, con $k = 1$. Dunque
$$ (\theta_s, \theta_s + 2\rho)\,m(0) = 2 \cdot \tfrac12N_s\,(\theta_s, \theta_s) . $$
Dividiamo per $(\theta_s, \theta_s)$ e usiamo $2(\rho, \theta_s)/(\theta_s, \theta_s) = \langle\rho, \theta_s\rangle$.
4. La dimensione è $N_s + m(0)$.

- $B_n$: le radici corte sono le $\pm\varepsilon_i$, quindi $N_s = 2n$ e $\theta_s = \varepsilon_1$. Qui $\rho = (n - \tfrac12, \dots, \tfrac12)$, quindi $\langle\rho, \varepsilon_1\rangle = 2n - 1$ e $m(0) = 1$. La dimensione è $2n + 1$.
   - $C_n$ con $n \geq 2$: le radici corte sono le $\pm\varepsilon_i \pm \varepsilon_j$ con $i < j$, quindi $N_s = 2n(n - 1)$ e $\theta_s = \varepsilon_1 + \varepsilon_2$. Qui $\rho = (n, n - 1, \dots, 1)$, quindi $\langle\rho, \theta_s\rangle = 2n - 1$ e $m(0) = n - 1$. La dimensione è $(n - 1)(2n + 1)$.
   - $F_4$: le radici corte sono le $8$ radici $\pm\varepsilon_i$ e le $16$ radici con coordinate $\pm\tfrac12$, quindi $N_s = 24$. Quella dominante è $\varepsilon_1$, perché $(\varepsilon_1, \rho)$ è il prodotto più grande fra una radice corta e $\rho$. Allora $\langle\rho, \varepsilon_1\rangle = 11$ e $m(0) = 2$. La dimensione è $26$.
   - $G_2$: $N_s = 6$ e $\theta_s = 2\alpha_1 + \alpha_2$. Con $(\alpha_1, \alpha_1) = 2$ si ha $(\rho, \theta_s) = 2 + 3 = 5$, quindi $\langle\rho, \theta_s\rangle = 5$ e $m(0) = 1$. La dimensione è $7$.
:::

::: solution exr:wchf-compute
1. Le funzioni `Freudenthal` e `Dimension` di `examples/A9/characters` forniscono le seguenti tabelle. L'orbita di $(a, b)$ ha $6$ elementi se $a, b > 0$, ne ha $3$ se esattamente uno dei due è $0$, e ne ha $1$ per $(0, 0)$.

| $L(2, 2)$ | $(2, 2)$ | $(3, 0)$ | $(0, 3)$ | $(1, 1)$ | $(0, 0)$ |
   | --- | --- | --- | --- | --- | --- |
   | orbita | $6$ | $3$ | $3$ | $6$ | $1$ |
   | molteplicità | $1$ | $1$ | $1$ | $2$ | $3$ |

La somma è $6 + 3 + 3 + 12 + 3 = 27$.

| $L(3, 3)$ | $(3, 3)$ | $(4, 1)$ | $(1, 4)$ | $(2, 2)$ | $(3, 0)$ | $(0, 3)$ | $(1, 1)$ | $(0, 0)$ |
   | --- | --- | --- | --- | --- | --- | --- | --- | --- |
   | orbita | $6$ | $6$ | $6$ | $6$ | $3$ | $3$ | $6$ | $1$ |
   | molteplicità | $1$ | $1$ | $1$ | $2$ | $2$ | $2$ | $3$ | $4$ |

La somma è $18 + 12 + 12 + 18 + 4 = 64$.
2. $\dim L(\omega_8) = 248$ e $\dim L(\omega_1) = 3875$.
:::

::: solution exr:wchf-lean
```lean
import Mathlib

example :
    ((2 + 1) / 1 * ((2 + 1) / 1) * ((2 + 2 + 2) / 2) : ℚ) = 27 ∧
      ((3 + 1) / 1 * ((3 + 1) / 1) * ((3 + 3 + 2) / 2) : ℚ) = 64 := by
  constructor <;> norm_num
```

I fattori sono $\langle\lambda + \rho, \alpha\rangle/\langle\rho, \alpha\rangle$ per $\alpha_1$, $\alpha_2$ e $\alpha_1 + \alpha_2$. La tattica `norm_num` calcola entrambi i numeri razionali.
:::
