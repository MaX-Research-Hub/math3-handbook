---
title: La funzione di partizione di Kostant
source: content/A9-lie-algebras/12-weyl-character-formula/08-wchf-kostant.md
source_hash: "18326e81"
translator: agent
reviewed_by: ""
---

La formula di Freudenthal richiede le molteplicità di tutti i pesi superiori. La formula di Kostant dà direttamente una molteplicità, come somma alternata di valori della funzione di partizione $p$ della @def:hwm-partition-function.

## La formula

::: proposition prop:wchf-kostant (Formula di Kostant per la molteplicità) {lean="none: needs the Weyl character formula and the partition function; Mathlib does not have the formula"}
Siano $\lambda \in \Lambda^+$ e $\mu \in \Lambda$. Allora
$$ m_\lambda(\mu) = \sum_{w \in W} \varepsilon(w)\, p\bigl(w(\lambda + \rho) - (\mu + \rho)\bigr) . $$ {#eq:wchf-kostant}
:::

::: proof
Lavoriamo nell'anello $\mathcal{E}$ della @sec:wchf-character-formula. Per il @thm:wchf-character-formula e il @lem:wchf-verma-character possiamo dividere per $D$, e l'@eq:wchf-partition dà
$$ \operatorname{ch} L(\lambda) = D^{-1}A_{\lambda + \rho} = \sum_{w \in W}\sum_{\gamma \in Q^+} \varepsilon(w)p(\gamma)\, e^{w(\lambda + \rho) - \rho - \gamma} . $$
L'esponente è $\mu$ esattamente quando $\gamma = w(\lambda + \rho) - (\mu + \rho)$. Se questo non appartiene a $Q^+$, allora $p$ vale $0$. Quindi il coefficiente di $e^\mu$ è il secondo membro dell'@eq:wchf-kostant.
:::

Il termine per $w = 1$ è $p(\lambda - \mu)$, la molteplicità di $\mu$ in $M(\lambda)$. Gli altri termini la correggono. In termini di moduli, appartengono agli altri moduli di Verma nell'@eq:wchf-verma-sum.

## Il caso $A_2$

Per l'@eq:hwm-partition-a2, $p(a\alpha_1 + b\alpha_2) = \min(a, b) + 1$ per interi $a, b \geq 0$. Quindi $p(\alpha_1 + \alpha_2) = 2$ e $p(2\alpha_1 + 2\alpha_2) = 3$ (@fig:wchf-kostant).

::: figure fig:wchf-kostant {fig=a9-wchf-kostant width=0.95}
Le somme di radici positive di $A_2$ che $p$ conta. A sinistra, i due modi di scrivere $\alpha_1 + \alpha_2$. A destra, i tre modi di scrivere $2\alpha_1 + 2\alpha_2$. Ogni cammino va da $0$ alla somma. L'ordine delle frecce non conta, quindi ogni famiglia è disegnata in un solo ordine.
:::

::: example ex:wchf-kostant-adjoint (Due pesi del modulo aggiunto)
Siano $\mathfrak{g} = \mathfrak{sl}_3$ e $\lambda = (1, 1)$, quindi $\lambda + \rho = 2\rho$ con $\rho = \alpha_1 + \alpha_2$. I sei punti $w(2\rho)$ sono le radici raddoppiate.

Per $\mu = 0$ serve $p(w(2\rho) - \rho)$. Per $w = 1$ si ha $p(\rho) = 2$. I punti successivi sono $2\alpha_1 - \rho = \alpha_1 - \alpha_2$ e $2\alpha_2 - \rho$, che non appartengono a $Q^+$. Quindi un solo termine è diverso da $0$ e $m_\lambda(0) = 2$.

Per $\mu = -\rho$ serve $p(w(2\rho))$. Per $w = 1$ si ha $p(2\alpha_1 + 2\alpha_2) = 3$. Le due riflessioni $s_1$, $s_2$ danno $2\alpha_2$ e $2\alpha_1$, con $p = 1$ e segno $-$. Gli altri tre punti sono negativi. Quindi $m_\lambda(-\rho) = 3 - 1 - 1 = 1$, come deve essere per la simmetria rispetto a $W$.
:::

L'esempio mostra come usare bene la formula. La risposta dipende solo dall'orbita di $\mu$, e per un $\mu$ dominante pochi addendi sono diversi da $0$.

## Una ricorsione per la funzione di partizione

Prendiamo $\lambda = 0$ nell'@eq:wchf-kostant, con $\mu = -\gamma$. Il modulo $L(0)$ ha solo il peso $0$. Quindi per $\gamma \in Q^+$ con $\gamma \neq 0$
$$ p(\gamma) = -\sum_{w \neq 1} \varepsilon(w)\, p\bigl(\gamma - (\rho - w\rho)\bigr) . $$ {#eq:wchf-partition-recursion}
Per $A_2$ i cinque vettori $\rho - w\rho$ con $w \neq 1$ sono $\alpha_1$, $\alpha_2$, $2\alpha_1 + \alpha_2$, $\alpha_1 + 2\alpha_2$ e $2\alpha_1 + 2\alpha_2$. I segni dei cinque termini nell'@eq:wchf-partition-recursion sono $+, +, -, -, +$. Per $\gamma = \alpha_1 + \alpha_2$ questo dà $p(\gamma) = p(\alpha_2) + p(\alpha_1) = 2$.

Il numero di termini nella formula di Kostant è $\lvert W\rvert$. Per $E_8$ è $696729600$, quindi la formula di Freudenthal è lì lo strumento migliore. La forza della formula di Kostant è che è esplicita. L'@exr:wchf-kostant-source la usa per trovare tutte le molteplicità per $\mathfrak{sl}_3$.

::: check chk:wchf-kostant
1. Scrivi la formula di Kostant per $\mathfrak{sl}_2$ e verifica che $m_\lambda(\mu)$ sia $1$ oppure $0$.
2. Calcola $m_\lambda(0)$ per $\mathfrak{sl}_3$ e $\lambda = k\rho$ con $k$ intero $\geq 0$.
:::
