---
title: Vettori di peso massimo
source: content/A9-lie-algebras/11-highest-weight-modules/03-hwm-highest.md
source_hash: "e991fcc1"
translator: agent
reviewed_by: ""
---

In $\mathfrak{sl}_2$ l'elemento $e$ alza i pesi e $f$ li abbassa. La base $\Delta$ scompone ogni algebra semisemplice nello stesso modo.

## Tre parti dell'algebra

Due fatti sulle radici positive sono sufficienti. Per la @def:rsys-base ogni radice è una combinazione delle radici semplici con coefficienti interi tutti $\geq 0$ o tutti $\leq 0$. Quindi ogni radice positiva è una somma di radici semplici, anche ripetute. Se $\alpha, \beta \in \Phi^+$ e $\alpha + \beta$ è una radice, allora i suoi coefficienti sono $\geq 0$, ed essa è positiva.

::: definition def:hwm-borel (Sottoalgebra di Borel)
Sia $\Phi^+$ l'insieme delle radici positive rispetto a $\Delta$. Poniamo
$$ \mathfrak{n}^+ = \bigoplus_{\alpha \in \Phi^+} L_\alpha, \qquad \mathfrak{n}^- = \bigoplus_{\alpha \in \Phi^+} L_{-\alpha}, \qquad \mathfrak{b} = H \oplus \mathfrak{n}^+ . $$
Lo spazio $\mathfrak{b}$ è la sottoalgebra di Borel di $\mathfrak{g}$ rispetto a $H$ e $\Delta$.
:::

::: lean def:hwm-borel
:::

Ogni radice è positiva o negativa, quindi la decomposizione in spazi delle radici @eq:rtsp-decomposition diventa
$$ \mathfrak{g} = \mathfrak{n}^- \oplus H \oplus \mathfrak{n}^+ = \mathfrak{n}^- \oplus \mathfrak{b} . $$ {#eq:hwm-triangular}

::: lemma lem:hwm-triangular (Le parti sono sottoalgebre) {lean="none: needs the triangular decomposition of a semisimple Lie algebra, which Mathlib does not have"}
Gli spazi $\mathfrak{n}^+$, $\mathfrak{n}^-$ e $\mathfrak{b}$ sono sottoalgebre di $\mathfrak{g}$, e $[\mathfrak{b}, \mathfrak{b}] \subseteq \mathfrak{n}^+$.
:::

::: proof
Siano $\alpha, \beta \in \Phi^+$. Allora $\alpha + \beta \neq 0$, perché i suoi coefficienti sono $\geq 0$ e non tutti $0$. Per la @prop:rtsp-decomposition, $[L_\alpha, L_\beta]$ è $0$ oppure sta in $L_{\alpha + \beta}$ con $\alpha + \beta$ radice. Questa radice è positiva, quindi $[\mathfrak{n}^+, \mathfrak{n}^+] \subseteq \mathfrak{n}^+$. Con i segni cambiati, lo stesso ragionamento vale per $\mathfrak{n}^-$. Inoltre $[H, H] = 0$ e $[H, L_\alpha] \subseteq L_\alpha$. Dunque $[\mathfrak{b}, \mathfrak{b}] \subseteq \mathfrak{n}^+ \subseteq \mathfrak{b}$.
:::

In $\mathfrak{sl}_n$ l'algebra $\mathfrak{n}^+$ è formata dalle matrici triangolari superiori a diagonale nulla, $\mathfrak{n}^-$ dalle triangolari inferiori a diagonale nulla, e $\mathfrak{b}$ dalle triangolari superiori di traccia $0$.

## Pesi in moduli di dimensione qualsiasi

In un modulo di dimensione infinita $H$ potrebbe non avere autovettori.

::: lemma lem:hwm-weights (Spazi di peso e sottomoduli) {lean="none: needs weight spaces of modules of infinite dimension in the book form; Mathlib does not state it"}
Sia $V$ un $\mathfrak{g}$-modulo di dimensione qualsiasi.

1. $L_\alpha V_\mu \subseteq V_{\mu + \alpha}$ per $\alpha \in \Phi$ e $\mu \in H^*$.
2. La somma degli spazi di peso di $V$ è diretta.
3. Se $V$ è la somma dei suoi spazi di peso, allora ogni sottomodulo $W$ è la somma diretta degli spazi $W \cap V_\mu$.
:::

::: proof
1. Per $x \in L_\alpha$, $v \in V_\mu$ e $h \in H$ si ha $hxv = [h, x]v + xhv = (\alpha(h) + \mu(h))xv$.

2 e 3. Sia $W$ un sottomodulo e sia $w = v_1 + \dots + v_r \in W$, con $v_i \in V_{\mu_i}$ e $\mu_1, \dots, \mu_r$ distinti. Dimostriamo che ogni $v_i$ appartiene a $W$. Questo dà l'enunciato 3. Per $W = 0$ esso afferma che $v_1 + \dots + v_r = 0$ implica $v_i = 0$ per ogni $i$, che è l'enunciato 2.

Ogni differenza $\mu_i - \mu_j$ con $i \neq j$ è $0$ su un sottospazio di $H$ più piccolo di $H$. Uno spazio vettoriale complesso non è un'unione finita di sottospazi di questo tipo. Quindi esiste $h \in H$ per cui i numeri $c_i = \mu_i(h)$ sono distinti. Prendiamo il polinomio
$$ P_i(t) = \prod_{j \neq i} \frac{t - c_j}{c_i - c_j} . $$
Esso vale $1$ in $c_i$ e $0$ negli altri $c_j$. L'operatore $P_i(h)$ moltiplica $v_j$ per $P_i(c_j)$. Quindi $P_i(h)w = v_i$. Questo vettore appartiene a $W$, perché $W$ è un sottomodulo.
:::

## I vettori annullati dagli spazi delle radici positive

::: definition def:hwm-maximal-vector (Vettore di peso massimo)
Sia $V$ un $\mathfrak{g}$-modulo e $\lambda \in H^*$. Un **vettore di peso massimo** di peso $\lambda$ in $V$ è un vettore non nullo $v \in V_\lambda$ tale che $xv = 0$ per ogni $x \in \mathfrak{n}^+$. È detto anche vettore massimale.
:::

::: lean def:hwm-maximal-vector
:::

Per $\mathfrak{sl}_2$ con $\Delta = \{\alpha\}$ e $\mathfrak{n}^+ = \mathbb{C}e$ questi sono i vettori primitivi della @def:sltw-primitive.

::: definition def:hwm-highest-weight-module (Modulo di peso massimo)
Un $\mathfrak{g}$-modulo $V$ è un **modulo di peso massimo** di peso massimo $\lambda$ se contiene un vettore di peso massimo $v$ di peso $\lambda$ con $V = U(\mathfrak{g})v$.
:::

::: lean def:hwm-highest-weight-module
:::

Per l'@exr:pbw-modules, $U(\mathfrak{g})v$ è il più piccolo sottomodulo che contiene $v$. Quindi $v$ genera $V$.

::: pitfall pit:hwm-generates (Un vettore di peso massimo può non generare il modulo)
Un vettore di peso massimo genera un sottomodulo, che può essere più piccolo del modulo. In $\mathbb{C}^3 \otimes \mathbb{C}^3$ i vettori $e_1 \otimes e_1$ e $e_1 \otimes e_2 - e_2 \otimes e_1$ sono entrambi vettori di peso massimo, con pesi $2\varepsilon_1$ e $\varepsilon_1 + \varepsilon_2$ rispettivamente. Il primo genera un sottomodulo di tensori simmetrici, e il secondo uno di tensori antisimmetrici.
:::

## La struttura di un modulo di peso massimo

Sia $Q^+$ l'insieme delle somme $\gamma = k_1\alpha_1 + \dots + k_\ell\alpha_\ell$ con interi $k_i \geq 0$. Per $\lambda, \mu \in H^*$ scriviamo
$$ \mu \leq \lambda \quad \text{se} \quad \lambda - \mu \in Q^+ . $$ {#eq:hwm-order}
Le radici semplici sono linearmente indipendenti. Quindi se $\gamma$ e $-\gamma$ sono entrambi in $Q^+$, allora $\gamma = 0$, e l'@eq:hwm-order è un ordine parziale su $H^*$. L'indipendenza su $\mathbb{C}$ vale perché $\Delta$ ha $\ell = \dim H$ elementi e genera $H^*$ (@thm:rtsp-euclidean, @thm:rsys-from-lie).

Numeriamo le radici positive $\beta_1, \dots, \beta_N$. Scegliamo vettori non nulli $x_j \in L_{\beta_j}$ e $y_j \in L_{-\beta_j}$. Gli spazi delle radici sono rette (@thm:rtsp-dim-one), quindi i $y_j$ formano una base di $\mathfrak{n}^-$ e gli $x_j$ una base di $\mathfrak{n}^+$.

::: theorem thm:hwm-structure (Moduli di peso massimo) {lean="none: needs the enveloping algebra and the PBW theorem, which Mathlib does not have"}
Sia $V$ un modulo di peso massimo di peso massimo $\lambda$, generato dal vettore di peso massimo $v$.

1. I vettori $y_1^{a_1} \cdots y_N^{a_N}v$ con interi $a_j \geq 0$ generano $V$. Quindi $V = U(\mathfrak{n}^-)v$.
2. $V$ è la somma diretta dei suoi spazi di peso. Hanno dimensione finita, e ogni peso $\mu$ di $V$ soddisfa $\mu \leq \lambda$.
3. $V_\lambda = \mathbb{C}v$.
4. $V$ ha un unico sottomodulo massimale $V'$, e $V'$ contiene ogni sottomodulo di $V$ diverso da $V$. Quindi $V/V'$ è l'unico quoziente irriducibile di $V$.
:::

::: proof
L'idea è di ordinare la base PBW mettendo $\mathfrak{n}^-$ per prima, e di contare i monomi di ogni peso. I sottomoduli si scompongono allora in spazi di peso.

1. Siano $h_1, \dots, h_\ell$ una base di $H$. Per l'@eq:hwm-triangular e il @thm:pbw-theorem i prodotti
$$ y_1^{a_1} \cdots y_N^{a_N}\, h_1^{b_1} \cdots h_\ell^{b_\ell}\, x_1^{c_1} \cdots x_N^{c_N} $$ {#eq:hwm-pbw-order}
formano una base di $U(\mathfrak{g})$. Applichiamone uno a $v$. Se qualche $c_j > 0$, il risultato è $0$. Se tutti i $c_j$ sono $0$, i fattori $h_i$ moltiplicano $v$ per numeri. Quindi $U(\mathfrak{g})v$ è generato dai vettori $y_1^{a_1} \cdots y_N^{a_N}v$.

2. Per il @lem:hwm-weights il vettore $y_1^{a_1} \cdots y_N^{a_N}v$ appartiene a $V_{\lambda - \gamma}$ con
$$ \gamma = a_1\beta_1 + \dots + a_N\beta_N \in Q^+ . $$ {#eq:hwm-gamma}
Quindi $V$ è la somma degli spazi $V_{\lambda - \gamma}$ con $\gamma \in Q^+$. La somma di tutti gli spazi di peso è diretta, quindi $V$ non ha altri pesi, e $V_{\lambda - \gamma}$ è generato dai monomi con l'@eq:hwm-gamma. La somma dei coefficienti di $\gamma$ è almeno $a_1 + \dots + a_N$. Quindi questi monomi sono in numero finito, e $\dim V_{\lambda - \gamma}$ è finita.

3. Per $\gamma = 0$ tutti gli $a_j$ sono $0$, e l'unico monomio è $v$ stesso.

4. Sia $W \neq V$ un sottomodulo. Per il @lem:hwm-weights esso è la somma diretta degli spazi $W \cap V_\mu$. Se $W \cap V_\lambda \neq 0$, allora $v \in W$ per l'enunciato 3, e $W = V$. Quindi
$$ W \subseteq \bigoplus_{\mu \neq \lambda} V_\mu . $$
Sia $V'$ la somma di tutti i sottomoduli $W \neq V$. Sta nella stessa somma diretta, quindi $v \notin V'$ e $V' \neq V$. Perciò $V'$ è l'unico sottomodulo massimale, e $V/V'$ è l'unico quoziente irriducibile.
:::

Per gli enunciati 2 e 3 il peso massimo di $V$ è davvero il più grande dei pesi rispetto all'ordine @eq:hwm-order. Quindi $V$ determina $\lambda$, e determina $v$ a meno di un fattore.

In dimensione finita il teorema di Weyl dà di più.

::: corollary cor:hwm-irreducible (Dimensione finita) {lean="none: needs the structure theorem for highest weight modules, which Mathlib does not have"}
Un modulo di peso massimo di dimensione finita è irriducibile.
:::

::: proof
Sia $V'$ il sottomodulo massimale di $V$. Per il @thm:ssla-weyl esiste un sottomodulo $W$ con $V = V' \oplus W$. Poiché $V' \neq V$, si ha $W \neq 0$, e quindi $W$ non è contenuto in $V'$. Per il @thm:hwm-structure, $W = V$. Quindi $V' = 0$.
:::

::: example ex:hwm-sym2 (Il quadrato simmetrico)
In $S^2\mathbb{C}^3$ il vettore $e_1^2$ è un vettore di peso massimo di peso $2\varepsilon_1$. Genera il modulo:
$$ E_{21}e_1^2 = 2e_1e_2, \quad E_{31}e_1^2 = 2e_1e_3, \quad E_{21}^2e_1^2 = 2e_2^2, \quad E_{21}E_{31}e_1^2 = 2e_2e_3, \quad E_{31}^2e_1^2 = 2e_3^2 . $$
Per il @cor:hwm-irreducible, $S^2\mathbb{C}^3$ è irriducibile. Con $\lambda = 2\varepsilon_1$ i sei pesi sono $\lambda - a\alpha_1 - b\alpha_2$ per $(a, b) = (0, 0), (1, 0), (1, 1), (2, 0), (2, 1), (2, 2)$.
:::

::: check chk:hwm-highest
1. Sia $V$ il modulo aggiunto di $\mathfrak{sl}_n$ con $n \geq 2$. Trova un vettore di peso massimo e scrivi il suo peso in termini delle radici semplici.
2. Siano $V$ e $V'$ due moduli di peso massimo con pesi massimi diversi. Può $V \oplus V'$ essere un modulo di peso massimo?
:::
