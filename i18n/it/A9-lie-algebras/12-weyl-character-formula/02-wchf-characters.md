---
title: Caratteri formali
source: content/A9-lie-algebras/12-weyl-character-formula/02-wchf-characters.md
source_hash: "b24435f9"
translator: agent
reviewed_by: ""
---

Un modulo di dimensione finita è una somma di spazi di peso. Scriviamo i suoi pesi, con le loro molteplicità, come elementi di un anello, in modo che somme e prodotti tensoriali di moduli diventino somme e prodotti.

## L'anello di gruppo del reticolo dei pesi

::: definition def:wchf-group-ring (Anello di gruppo del reticolo dei pesi)
Sia $\mathbb{Z}[\Lambda]$ il gruppo abeliano libero con base $\{e^\mu : \mu \in \Lambda\}$. I suoi elementi sono le somme $\sum_\mu a_\mu e^\mu$ con $a_\mu \in \mathbb{Z}$, quasi tutte nulle. Il prodotto è bilineare con
$$ e^\mu e^\nu = e^{\mu + \nu} . $$
Con questo prodotto $\mathbb{Z}[\Lambda]$ è un anello commutativo con $1 = e^0$, l'anello di gruppo di $\Lambda$.
:::

::: lean def:wchf-group-ring
:::

Qui $e^\mu$ è un simbolo, non un valore della funzione esponenziale. Sia $x_i = e^{\omega_i}$. I pesi fondamentali sono una base di $\Lambda$ (@prop:hwm-lattice-basis). Quindi $e^\mu$ con $\mu = \sum p_i\omega_i$ è il monomio $x_1^{p_1} \cdots x_\ell^{p_\ell}$. Perciò $\mathbb{Z}[\Lambda]$ è l'anello dei polinomi in $x_1, \dots, x_\ell$ e i loro inversi. È contenuto nel campo delle funzioni razionali, quindi è un dominio d'integrità.

Il gruppo di Weyl agisce su quest'anello tramite $w(e^\mu) = e^{w\mu}$. Ciascun $w$ è un automorfismo dell'anello, perché $w(\mu + \nu) = w\mu + w\nu$.

## Il carattere

::: definition def:wchf-formal-character (Carattere formale)
Sia $V$ un $\mathfrak{g}$-modulo di dimensione finita. Il suo **carattere formale** è
$$ \operatorname{ch} V = \sum_{\mu \in \Lambda} (\dim V_\mu)\, e^\mu \in \mathbb{Z}[\Lambda] . $$
Per $\lambda \in \Lambda^+$ e $\mu \in \Lambda$ poniamo $m_\lambda(\mu) = \dim L(\lambda)_\mu$.
:::

::: lean def:wchf-formal-character
:::

Per la @prop:hwm-weights-integral tutti i pesi di $V$ stanno in $\Lambda$, quindi nessun peso va perso. La somma dei coefficienti di $\operatorname{ch} V$ è $\dim V$.

::: proposition prop:wchf-character-ring (Regole per i caratteri) {lean="none: needs characters of modules of finite dimension, which Mathlib does not have for Lie algebras"}
Siano $V$ e $V'$ due $\mathfrak{g}$-moduli di dimensione finita, e sia $w \in W$.

1. $\operatorname{ch}(V \oplus V') = \operatorname{ch} V + \operatorname{ch} V'$. Se $U$ è un sottomodulo di $V$, allora $\operatorname{ch} V = \operatorname{ch} U + \operatorname{ch}(V/U)$.
2. $\operatorname{ch}(V \otimes V') = \operatorname{ch} V \cdot \operatorname{ch} V'$.
3. $w(\operatorname{ch} V) = \operatorname{ch} V$.
4. $\operatorname{ch} V^*$ si ottiene da $\operatorname{ch} V$ sostituendo ogni $e^\mu$ con $e^{-\mu}$.
:::

::: proof
1. Per il @lem:hwm-weights, $U$ è la somma diretta degli spazi $U \cap V_\mu$. Quindi $(V/U)_\mu \cong V_\mu/(U \cap V_\mu)$, e le dimensioni si sommano. Il caso $U = V'$ in $V \oplus V'$ dà il primo enunciato.

2. Scegliamo basi $(v_i)$ di $V$ e $(v'_j)$ di $V'$ formate da vettori di peso, di pesi rispettivamente $\mu_i$ e $\nu_j$. Per $h \in H$ si ha $h(v_i \otimes v'_j) = hv_i \otimes v'_j + v_i \otimes hv'_j = (\mu_i + \nu_j)(h)\, v_i \otimes v'_j$. I $v_i \otimes v'_j$ sono una base di $V \otimes V'$, quindi
$$ \operatorname{ch}(V \otimes V') = \sum_{i,j} e^{\mu_i + \nu_j} = \Bigl(\sum_i e^{\mu_i}\Bigr)\Bigl(\sum_j e^{\nu_j}\Bigr) . $$

3. Per la @prop:hwm-weights-integral, $\dim V_{w\mu} = \dim V_\mu$.

4. Nella base di $V^*$ duale a $(v_i)$, l'elemento $h$ agisce sull'$i$-esimo vettore come $-\mu_i(h)$.
:::

::: proposition prop:wchf-character-determines (Il carattere determina il modulo) {lean="none: needs Weyl's theorem and the theorem of the highest weight, which Mathlib does not have"}
Siano $V$ e $V'$ due $\mathfrak{g}$-moduli di dimensione finita. Se $\operatorname{ch} V = \operatorname{ch} V'$, allora $V \cong V'$.
:::

::: proof
Usiamo l'induzione su $\dim V = \dim V'$. Se è $0$, non c'è nulla da dimostrare. Altrimenti sia $\lambda$ massimale, rispetto all'ordine $\leq$, tra i $\mu$ con coefficiente $\neq 0$ in $\operatorname{ch} V$. Allora $\mathfrak{n}^+V_\lambda = 0$, quindi ogni $v \in V_\lambda$ non nullo è un vettore di peso massimo. Per il @cor:hwm-irreducible esso genera un sottomodulo irriducibile isomorfo a $L(\lambda)$. Per il teorema di Weyl $V \cong L(\lambda) \oplus U$ per un modulo $U$. Lo stesso vale per $V'$ con un modulo $U'$. Per la @prop:wchf-character-ring, $\operatorname{ch} U = \operatorname{ch} V - \operatorname{ch} L(\lambda) = \operatorname{ch} U'$. Per induzione $U \cong U'$, e quindi $V \cong V'$.
:::

Quindi la decomposizione di un modulo è un calcolo in $\mathbb{Z}[\Lambda]$: si sottrae $\operatorname{ch} L(\lambda)$ per un peso massimo $\lambda$ e si ripete. Per questo servono i caratteri $\operatorname{ch} L(\lambda)$.

## Due esempi

::: example ex:wchf-sl2-character (Caratteri di $\mathfrak{sl}_2$)
Qui $\Lambda = \mathbb{Z}\omega_1$ e $x = e^{\omega_1}$, quindi $\mathbb{Z}[\Lambda] = \mathbb{Z}[x, x^{-1}]$. Il modulo $V(m)$ ha i pesi $m, m - 2, \dots, -m$, ciascuno una volta. Quindi l'@eq:wchf-sl2-quotient dice
$$ \operatorname{ch} V(m) = \frac{x^{m+1} - x^{-m-1}}{x - x^{-1}} . $$ {#eq:wchf-sl2-character}
Il quoziente significa che $(x - x^{-1})\operatorname{ch} V(m) = x^{m+1} - x^{-m-1}$. In un dominio d'integrità questo determina $\operatorname{ch} V(m)$. La @fig:wchf-sl2-character mostra il prodotto per $m = 4$.
:::

::: figure fig:wchf-sl2-character {fig=a9-wchf-sl2-character width=0.92}
A sinistra, i cinque termini di $\operatorname{ch} V(4)$, nei pesi $4, 2, 0, -2, -4$. A destra, il prodotto con $x - x^{-1}$. La moltiplicazione per $x$ sposta i punti di un passo verso l'alto, e la moltiplicazione per $-x^{-1}$ li sposta di un passo verso il basso con segno $-$. Quattro coppie si cancellano, e resta $x^5 - x^{-5}$.
:::

::: example ex:wchf-sl3-characters (Caratteri di $\mathfrak{sl}_3$)
Sia $x_i = e^{\varepsilon_i}$ per $i = 1, 2, 3$. Poiché $\varepsilon_1 + \varepsilon_2 + \varepsilon_3 = 0$ su $H$, si ha $x_1x_2x_3 = 1$. Allora
$$ \operatorname{ch} \mathbb{C}^3 = x_1 + x_2 + x_3, \qquad \operatorname{ch}(\mathbb{C}^3)^* = x_1^{-1} + x_2^{-1} + x_3^{-1} . $$
Il modulo aggiunto ha carattere $2 + \sum_{i \neq j} x_ix_j^{-1}$. Questo è $\operatorname{ch} \mathbb{C}^3 \cdot \operatorname{ch}(\mathbb{C}^3)^* - 1$. Per la @prop:wchf-character-determines, $\mathbb{C}^3 \otimes (\mathbb{C}^3)^* \cong L(1, 1) \oplus L(0, 0)$.
:::

Qui il gruppo $W$ è $S_3$. Permuta $x_1, x_2, x_3$, e i caratteri sono simmetrici in queste variabili.

::: check chk:wchf-characters
1. Calcola $\operatorname{ch} V(2) \cdot \operatorname{ch} V(2)$ per $\mathfrak{sl}_2$ e scrivilo come somma di caratteri $\operatorname{ch} V(m)$.
2. Sia $f = e^{\omega_1}$ in rango uno. Perché $f$ non è il carattere di un modulo?
3. Sia $V$ un modulo di $\mathfrak{sl}_3$ con $\operatorname{ch} V = \operatorname{ch} V^*$. $V$ è isomorfo a $V^*$?
:::
