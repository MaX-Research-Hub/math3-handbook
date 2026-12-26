---
title: Esempi e duali
source: content/A9-lie-algebras/11-highest-weight-modules/07-hwm-examples.md
source_hash: "634bf068"
translator: agent
reviewed_by: ""
---

Scriviamo $L(a, b)$ per $L(a\omega_1 + b\omega_2)$ quando $\mathfrak{g}$ ha rango due.

## Moduli di $\mathfrak{sl}_n$

Per $\mathfrak{sl}_3$ abbiamo $\omega_1 = \varepsilon_1$ e $\omega_2 = \varepsilon_1 + \varepsilon_2 = -\varepsilon_3$. Le figure della @sec:hwm-opening danno $L(1, 0) \cong \mathbb{C}^3$ e $L(0, 1) \cong (\mathbb{C}^3)^*$. Il modulo aggiunto è $L(1, 1)$, perché $\alpha_1 + \alpha_2 = \omega_1 + \omega_2$. Il quadrato simmetrico dell'@ex:hwm-sym2 è $L(2, 0)$.

Per $n$ più grande i pesi fondamentali appartengono alle potenze esteriori (@def:wedge-exterior-power). L'algebra $\mathfrak{sl}_n$ agisce su $\Lambda^k\mathbb{C}^n$ tramite $x(v_1 \wedge \dots \wedge v_k) = \sum_i v_1 \wedge \dots \wedge xv_i \wedge \dots \wedge v_k$.

::: proposition prop:hwm-sl-n-fundamental (Moduli fondamentali di $\mathfrak{sl}_n$) {lean="none: needs exterior powers as modules of sl n and the theorem of the highest weight; Mathlib has neither"}
Sia $n \geq 2$ e $1 \leq k \leq n - 1$. Allora $L(\omega_k) \cong \Lambda^k\mathbb{C}^n$ come moduli di $\mathfrak{sl}_n$. La sua dimensione è $\binom{n}{k}$, tutte le molteplicità sono $1$, e $W = S_n$ permuta transitivamente i pesi.
:::

::: proof
Per il @thm:wedge-basis i vettori $e_S$, al variare dei sottoinsiemi $S$ di $\{1, \dots, n\}$ con $k$ elementi, formano una base. Il peso di $e_S$ è $\varepsilon_S = \sum_{i \in S} \varepsilon_i$. L'unica relazione tra gli $\varepsilon_i$ su $H$ è che la loro somma è $0$. Se $\varepsilon_S = \varepsilon_T$ su $H$, allora $\varepsilon_S - \varepsilon_T$ è un multiplo di $\varepsilon_1 + \dots + \varepsilon_n$ con somma dei coefficienti $k - k = 0$, quindi $S = T$. Perciò ogni spazio di peso ha dimensione $1$.

Se $i \in S$ e $j \notin S$, allora $E_{ji}e_S = \pm e_T$, dove $T$ è $S$ con $j$ al posto di $i$. Passi di questo tipo conducono da $S$ a ogni sottoinsieme con $k$ elementi. Sia $N \neq 0$ un sottomodulo. È una somma di spazi di peso, quindi contiene qualche $e_S$, e poi tutti. Così $\Lambda^k\mathbb{C}^n$ è irriducibile. Per $S = \{1, \dots, k\}$ e $i < j$ si ha $E_{ij}e_S = 0$. Quindi $e_S$ è un vettore di peso massimo, di peso $\varepsilon_1 + \dots + \varepsilon_k = \omega_k$. Il gruppo $S_n$ permuta gli $\varepsilon_i$ ed è transitivo sui sottoinsiemi con $k$ elementi.
:::

## Molteplicità

La @prop:hwm-weight-set dà i pesi di $L(\lambda)$, ma non le loro molteplicità. Un metodo diretto usa il fatto seguente: un vettore di peso $\nu \neq \lambda$ in $L(\lambda)$ che tutti gli $e_j$ annullano è $0$. Altrimenti sarebbe un vettore di peso massimo e genererebbe un sottomodulo proprio. Quindi un vettore $w$ di peso $\nu$ è determinato quando sono noti i vettori $e_1w, \dots, e_\ell w$. Per il @lem:hwm-generators, i vettori $f_iu$ con $u$ di peso $\nu + \alpha_i$ generano $L(\lambda)_\nu$. Le immagini $e_jf_iu$ si ricavano da $[e_j, f_i] = \delta_{ij}h_i$. Per $i \neq j$ ciò vale perché $\alpha_j - \alpha_i$ non è una radice. Così possiamo calcolare gli spazi di peso livello per livello da $\lambda$ verso il basso, con un rango per ogni peso. La funzione `Multiplicities` in `examples/A9/weights` lo fa con frazioni esatte. Il Capitolo 12 dimostra due formule per le molteplicità e una per la dimensione.

::: example ex:hwm-27 (Un modulo di $\mathfrak{sl}_3$ di dimensione $27$)
Sia $\lambda = 2\omega_1 + 2\omega_2$. Per l'@ex:hwm-dominant i $19$ pesi costituiscono cinque orbite. Il programma dà molteplicità $1$ per $(2, 2)$, $(3, 0)$ e $(0, 3)$, poi $2$ per $(1, 1)$, e $3$ per $(0, 0)$. Quindi $\dim L(2, 2) = 12 \cdot 1 + 6 \cdot 2 + 1 \cdot 3 = 27$. La molteplicità $2$ segue anche dall'@exr:hwm-structure, perché $\omega_1 + \omega_2 = \lambda - \alpha_1 - \alpha_2$. La @fig:hwm-27 mostra gli esagoni.
:::

::: figure fig:hwm-27 {fig=a9-hwm-27 width=0.72}
I pesi del modulo $L(2, 2)$ di $\mathfrak{sl}_3$ con le loro molteplicità. L'esagono esterno ha $12$ pesi di molteplicità $1$, e quello interno ne ha $6$ di molteplicità $2$. Il peso $0$ ha molteplicità $3$.
:::

::: example ex:hwm-g2-seven (Il modulo di $G_2$ di dimensione $7$)
Sia $\mathfrak{g}$ di tipo $G_2$ con la radice semplice corta $\alpha_1$. Per l'@ex:hwm-lattice-rank-two, $\omega_1 = 2\alpha_1 + \alpha_2$, che è la radice corta più alta. L'altro peso fondamentale $\omega_2 = 3\alpha_1 + 2\alpha_2$ è la radice massima, quindi $L(0, 1)$ è il modulo aggiunto, di dimensione $14$.

Un peso dominante $\mu \leq \omega_1$ appartiene a $Q$ e soddisfa $(\mu, \mu) \leq (\omega_1, \omega_1)$ per l'@eq:hwm-norm. Per $\mu = a\omega_1 + b\omega_2$ con interi $a, b \geq 0$ restano solo $\omega_1$ e $0$, perché $\omega_2$ è più lunga e $(\omega_1, \omega_2) > 0$. Quindi i pesi di $L(1, 0)$ sono le sei radici corte, di molteplicità $1$, e $0$ (@fig:hwm-g2-seven). La radice lunga $\alpha_2$ non è un peso, quindi $L(1, 0)_0 = f_1L(1, 0)_{\alpha_1}$ ha dimensione $1$. Dunque $\dim L(1, 0) = 7$.
:::

::: figure fig:hwm-g2-seven {fig=a9-hwm-g2-seven width=0.6}
I sette pesi del modulo $L(1, 0)$ di $G_2$: le sei radici corte e $0$, ciascuno di molteplicità $1$. Le frecce sottili sono le sei radici lunghe, che non sono pesi. Il cammino mostra le applicazioni $f_1$ e $f_2$ dal peso massimo $\omega_1$ al peso più basso $-\omega_1$.
:::

::: example ex:hwm-b2 (Moduli di $B_2$)
Sia $\mathfrak{g} = \mathfrak{so}_5$, con $\omega_1 = \varepsilon_1$ e $\omega_2 = \tfrac12(\varepsilon_1 + \varepsilon_2)$. L'unico peso dominante $\leq \omega_2$ è $\omega_2$ stesso, poiché nessun peso dominante più corto appartiene a $\omega_2 + Q$. Quindi $L(0, 1)$ ha i quattro pesi $\tfrac12(\pm\varepsilon_1 \pm \varepsilon_2)$ con molteplicità $1$. Questo modulo di dimensione $4$ è il modulo spin di $\mathfrak{so}_5$.

Il modulo naturale $\mathbb{C}^5$ ha come peso massimo $\varepsilon_1$. I pesi di $L(1, 0)$ sono $\pm\varepsilon_1$, $\pm\varepsilon_2$ e $0$, quindi la sua dimensione è almeno $5$, e $L(1, 0) \cong \mathbb{C}^5$. La tabella riporta le molteplicità fornite dal programma. Un'orbita ha $4$ punti, tranne $1$ per $(0, 0)$ e $8$ per $(1, 1)$.

| Modulo | Pesi dominanti | Molteplicità | Dimensione |
| --- | --- | --- | --- |
| $L(1, 0)$ | $(1, 0)$, $(0, 0)$ | $1$, $1$ | $5$ |
| $L(0, 1)$ | $(0, 1)$ | $1$ | $4$ |
| $L(0, 2)$, aggiunto | $(0, 2)$, $(1, 0)$, $(0, 0)$ | $1$, $1$, $2$ | $10$ |
| $L(1, 1)$ | $(1, 1)$, $(0, 1)$ | $1$, $2$ | $16$ |
:::

## Il duale di un modulo irriducibile

Sia $w_0$ l'[[longest-element|elemento più lungo]] di $W$, con $w_0(\Phi^+) = \Phi^-$.

::: proposition prop:hwm-dual (Duali) {lean="none: needs the theorem of the highest weight and the longest element, which Mathlib does not have"}
Sia $\lambda \in \Lambda^+$. Allora $L(\lambda)^* \cong L(-w_0\lambda)$. Per $\mathfrak{sl}_3$ questo dà $L(a, b)^* \cong L(b, a)$.
:::

::: proof
Sia $V = L(\lambda)$. Se $N \subseteq V^*$ è un sottomodulo, allora $\{v \in V : \varphi(v) = 0 \text{ per ogni } \varphi \in N\}$ è un sottomodulo di $V$, quindi è $0$ oppure $V$. Perciò $N$ è $V^*$ oppure $0$, e $V^*$ è irriducibile. Per la @prop:hwm-finite-dominant, $V^* \cong L(\lambda')$ per un certo $\lambda' \in \Lambda^+$.

Per la @prop:lalg-new-modules un elemento $h \in H$ agisce su $V^*$ tramite $(h\varphi)(v) = -\varphi(hv)$. Quindi i pesi di $V^*$ sono gli opposti dei pesi di $V$. Sia $\mu$ un peso di $V$. Allora $w_0^{-1}\mu$ è un peso, quindi $\lambda - w_0^{-1}\mu \in Q^+$. Poiché $w_0$ manda $Q^+$ su $-Q^+$, si ottiene $w_0\lambda - \mu \in -Q^+$, cioè $\mu \geq w_0\lambda$. Quindi ogni peso $-\mu$ di $V^*$ è $\leq -w_0\lambda$, e $-w_0\lambda$ è un peso di $V^*$. Perciò $\lambda' = -w_0\lambda$.

In $A_2$ si ha $w_0(\alpha_1) = -\alpha_2$ e $w_0(\alpha_2) = -\alpha_1$ (@ex:wgrp-longest-plane). Quindi $-w_0$ scambia $\omega_1$ e $\omega_2$.
:::

Per $\mathfrak{sl}_n$ l'elemento $w_0$ manda $\varepsilon_i$ in $\varepsilon_{n+1-i}$, quindi $-w_0\omega_k = \omega_{n-k}$ e $(\Lambda^k\mathbb{C}^n)^* \cong \Lambda^{n-k}\mathbb{C}^n$. In $B_2$ e $G_2$ si ha $w_0 = -1$ (@ex:wgrp-longest-plane), quindi ogni modulo di dimensione finita è isomorfo al proprio duale.

::: check chk:hwm-examples
1. A quale $L(\lambda)$ è isomorfo $\Lambda^2\mathbb{C}^4$ con $\mathfrak{sl}_4$? È isomorfo al proprio duale?
2. Qual è il duale del quadrato simmetrico $L(2, 0)$ di $\mathfrak{sl}_3$? Trova i suoi pesi.
3. Sia $\theta$ il peso massimo del modulo aggiunto di un $\mathfrak{g}$ semplice. Usa la @prop:hwm-dual per dimostrare che $w_0\theta = -\theta$.
:::
