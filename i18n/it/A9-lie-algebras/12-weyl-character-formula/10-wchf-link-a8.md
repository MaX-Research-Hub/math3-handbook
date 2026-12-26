---
title: "Collegamento: caratteri dei gruppi"
source: content/A9-lie-algebras/12-weyl-character-formula/10-wchf-link-a8.md
source_hash: "0c614f5c"
translator: agent
reviewed_by: ""
---

Per un gruppo finito il carattere di una rappresentazione è una funzione sul gruppo, la traccia di ogni elemento. I caratteri formali di questo capitolo sono anch'essi funzioni di questo tipo, ma per un gruppo compatto al posto di uno finito.

## Tracce di matrici diagonali {#sec:wchf-link-a8-torus link=A8}

In *Rappresentazioni dei gruppi finiti* il carattere di una rappresentazione $V$ di un gruppo finito $G$ è la funzione $\chi_V(g) = \operatorname{tr}(g_V)$. È una [[class-function|funzione di classe]]: assume lo stesso valore su elementi coniugati. I caratteri delle rappresentazioni irriducibili formano una base ortonormale dello spazio delle funzioni di classe.

Sostituiamo $G$ con il gruppo $SU(3)$ delle matrici unitarie $3 \times 3$ di determinante $1$. Una matrice $x \in \mathfrak{sl}_3$ agisce su $L(\lambda)$ come operatore $x_{L(\lambda)}$. Vediamo anzitutto che $SU(3)$ agisce anche su questo spazio. Il modulo $L(a, b)$ è un sottomodulo di un prodotto tensoriale di $a$ copie di $\mathbb{C}^3$ e $b$ copie di $(\mathbb{C}^3)^*$. Il prodotto contiene infatti il vettore di peso massimo $e_1 \otimes \dots \otimes e_1 \otimes e_3^* \otimes \dots \otimes e_3^*$ di peso $(a, b)$. Il gruppo agisce su questo prodotto tensoriale. Ciascun $g \in SU(3)$ è $\exp(x)$ per un $x \in \mathfrak{sl}_3$ antihermitiano, perché $g$ ammette una base ortonormale di autovettori. I suoi autovalori sono $e^{i\theta_1}, e^{i\theta_2}, e^{i\theta_3}$ con $\theta_1 + \theta_2 + \theta_3 \in 2\pi\mathbb{Z}$, e possiamo sostituire $\theta_3$ con un valore che ne differisce per un multiplo di $2\pi$, in modo che la somma sia $0$. Allora $g$ agisce come l'esponenziale dell'azione di $x$, quindi manda $L(a, b)$ in sé.

Sia $T \subseteq SU(3)$ il gruppo delle matrici diagonali $t = \operatorname{diag}(t_1, t_2, t_3)$ con $\lvert t_i\rvert = 1$ e $t_1t_2t_3 = 1$. Se $t = \exp(h)$ con $h \in H$, allora $t$ agisce su un vettore di peso $\mu$ come $e^{\mu(h)}$. Per $\mu = \sum c_i\varepsilon_i$ con $c_i$ interi questo è $t_1^{c_1}t_2^{c_2}t_3^{c_3}$. Quindi
$$ \chi_{L(\lambda)}(t) = \sum_{\mu} m_\lambda(\mu)\, t_1^{c_1}t_2^{c_2}t_3^{c_3} , $$ {#eq:wchf-torus}
e questo è il carattere formale con $e^{\varepsilon_i}$ sostituito da $t_i$. Ogni elemento di $SU(3)$ è coniugato a un elemento di $T$. Dunque il carattere formale determina la funzione $\chi_{L(\lambda)}$ sull'intero gruppo.

::: example ex:wchf-torus-values (Valori del carattere di $L(1, 1)$)
Per la @prop:wchf-tensor-sl3, $\chi_{L(1, 1)}(t) = \lvert t_1 + t_2 + t_3\rvert^2 - 1$. Nei tre multipli dell'identità vale $8$. In $\operatorname{diag}(1, -1, -1)$ vale $0$. In $\operatorname{diag}(1, \zeta, \zeta^2)$ con $\zeta = e^{2\pi i/3}$ vale $-1$, il valore minimo. L'ordine dei tre elementi non conta. La @fig:wchf-torus mostra la funzione su $T$.
:::

::: figure fig:wchf-torus {fig=a9-wchf-torus width=0.8}
Il carattere di $L(1, 1)$ sulle matrici diagonali $\operatorname{diag}(e^{iu}, e^{iv}, e^{-i(u + v)})$ di $SU(3)$, con $u$ e $v$ compresi tra $-\pi$ e $\pi$. I punti grandi indicano valori grandi. I tre punti contrassegnati con il valore $8$ sono i multipli dell'identità. Nei sei punti con valore $-1$ gli autovalori sono le tre radici cubiche di $1$. Il valore $0$ è contrassegnato in $\operatorname{diag}(1, -1, -1)$.
:::

## Ortogonalità {#sec:wchf-link-a8-orthogonality link=A8}

Per i gruppi finiti si prende la media su tutti gli elementi del gruppo. Su un gruppo compatto esiste anch'essa una media: l'integrale rispetto all'unica misura di probabilità invariante per traslazioni. La formula di integrazione di Weyl la riduce alle matrici diagonali. La enunciamo senza dimostrazione.

Sia $K$ un gruppo di Lie compatto e connesso con un toro massimale $T$, cioè un sottogruppo chiuso, connesso, commutativo e massimale. Sia $W$ il gruppo di Weyl di $(K, T)$ e sia $f$ una funzione di classe continua su $K$. Allora, con le misure di probabilità invarianti da entrambe le parti [@etingof2022, Proposizione 44.21],
$$ \int_K f(k)\,dk = \frac1{\lvert W\rvert}\int_T f(t)\prod_{\alpha \in \Phi} (1 - e^\alpha(t))\,dt . $$ {#eq:wchf-integration}
Qui $\Phi$ è l'insieme delle radici, i pesi non nulli di $T$ sull'algebra di Lie complessa di $K$. Il numero $e^\alpha(t)$ è quello per cui $t$ agisce nel peso $\alpha$.

Per $K = SU(3)$ il gruppo $T$ è quello di sopra, e $\lvert W\rvert = 6$. Il prodotto su $\Phi$ è $\lvert D(t)\rvert^2$, perché i fattori per $\alpha$ e $-\alpha$ sono coniugati complessi. Siano $\lambda, \mu \in \Lambda^+$. Per la formula dei caratteri $\chi_{L(\lambda)}(t)D(t) = A_{\lambda + \rho}(t)$. Quindi
$$ \int_K \chi_{L(\lambda)}\overline{\chi_{L(\mu)}}\,dk = \frac16\int_T A_{\lambda + \rho}(t)\,\overline{A_{\mu + \rho}(t)}\,dt . $$
Le funzioni $e^\nu(t)$ per $\nu \in \Lambda$ sono ortonormali su $T$. Se $\lambda \neq \mu$, le due somme alternate non hanno pesi in comune, e l'integrale è $0$. Se $\lambda = \mu$, è $\tfrac16 \cdot 6 = 1$. Dunque i caratteri irriducibili sono ortonormali, come per i gruppi finiti.

Weyl procedette nella direzione opposta. Usò la formula di integrazione e l'ortogonalità per determinare i caratteri [@weyl1925]. I gruppi compatti sono trattati nel volume *Gruppi di Lie*.

::: check chk:wchf-link-a8
1. Calcola $\chi_{L(2, 0)}$ in $\operatorname{diag}(1, -1, -1)$.
2. Per $SU(2)$ scrivi $\chi_{V(m)}$ in $\operatorname{diag}(e^{iu}, e^{-iu})$ come quoziente di due seni.
:::
