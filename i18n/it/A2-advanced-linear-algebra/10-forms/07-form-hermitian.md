---
title: Forme hermitiane
source: content/A2-advanced-linear-algebra/10-forms/07-form-hermitian.md
source_hash: "fd4d3b80"
translator: agent
reviewed_by: ""
---

## Forme con simmetria hermitiana

Una forma bilineare su uno spazio complesso non può misurare lunghezze. Ha $B(cv, cv) = c^2B(v, v)$ e, per un numero $c$ con $c^2 = i$, entrambi i membri sono reali solo quando $B(v, v) = 0$. Quindi su $\mathbb{C}$ le forme per le lunghezze e le energie sono quelle del Capitolo 8: lineari nel secondo argomento e semilineari nel primo.

::: definition def:form-hermitian (Forma hermitiana)
Sia $V$ uno spazio vettoriale complesso. Una **forma hermitiana** su $V$ è un'applicazione $H : V \times V \to \mathbb{C}$ lineare nel secondo argomento e tale che $H(v, u) = \overline{H(u, v)}$ per ogni $u$ e $v$.
:::

::: lean def:form-hermitian
:::

Le due condizioni insieme rendono $H$ semilineare nel primo argomento, $H(cu, v) = \overline{c}H(u, v)$. Rendono inoltre $H(v, v)$ reale per ogni $v$. Un prodotto scalare hermitiano (@def:cip-hermitian-inner-product) è una forma hermitiana con $H(v, v) > 0$ per ogni $v \neq 0$. La forma $H(z, w) = \overline{z_1}w_1 - \overline{z_2}w_2$ su $\mathbb{C}^2$ è hermitiana e $H(z, z) = |z_1|^2 - |z_2|^2$ assume entrambi i segni.

In una base $v_1, \dots, v_n$ la matrice $A$ con elementi $a_{jk} = H(v_j, v_k)$ è hermitiana, $A^* = A$, e $H(u, v) = x^*Ay$ per i vettori di coordinate $x$ e $y$. Se le colonne di $P$ danno una seconda base, la nuova matrice è $P^*AP$. Il coniugato appare perché il primo argomento è semilineare. Quando $V$ ha un prodotto scalare e la base è ortonormale, $H(u, v) = \langle u, Tv \rangle$ per l'operatore $T$ con matrice $A$, e $T$ è autoaggiunto.

## Inerzia

::: theorem thm:form-hermitian-inertia (Legge di Sylvester per le forme hermitiane) {lean="none: Mathlib has the signature of a real quadratic form, but not the law of inertia for Hermitian forms"}
Sia $H$ una forma hermitiana su uno spazio complesso $V$ di dimensione $n$. Allora $V$ ha una base $v_1, \dots, v_n$ con $H(v_j, v_k) = 0$ per $j \neq k$ e ogni $H(v_k, v_k)$ uguale a $1$, $-1$ o $0$. I numeri $n_+$, $n_-$ e $n_0$ di ciascun valore non dipendono dalla base. Per ogni matrice $A$ di $H$, $n_+$ e $n_-$ contano gli autovalori positivi e negativi di $A$, con molteplicità.
:::

::: proof
La matrice $A$ è normale, quindi il @thm:spec-complex dà $A = UDU^*$ con $U$ unitaria e $D$ diagonale, e gli elementi diagonali di $D$ sono reali per il @thm:cip-self-adjoint-real. Poiché $U^* = U^{-1}$, la matrice $D = U^*AU$ è la matrice di $H$ nella base delle colonne di $U$. Dividiamo ogni vettore di base con $d_k \neq 0$ per $\sqrt{|d_k|}$. Questo dà la base del teorema, e i suoi conti sono i conti dei segni degli autovalori. La dimostrazione del @thm:form-sylvester si applica parola per parola agli spazi complessi, perché $H(u, u)$ è reale. Quindi $n_+$ è la massima dimensione di un sottospazio su cui $H(u, u) > 0$ per ogni $u \neq 0$, e lo stesso vale per $n_-$.
:::

Così due matrici hermitiane sono congruenti nel senso $A' = P^*AP$ esattamente quando hanno la stessa segnatura. L'eliminazione simmetrica funziona con una modifica. Per annullare l'elemento $a_{ki}$, sostituiamo $v_i$ con $v_i - (a_{ki}/a_{kk})v_k$, e l'operazione sulle colonne è quella coniugata dell'operazione sulle righe. La correzione per un pivot nullo richiede attenzione, perché $H(v_k + v_j, v_k + v_j) = a_{kk} + a_{jj} + 2\operatorname{Re}a_{kj}$, e $\operatorname{Re}a_{kj}$ può essere 0. In tal caso funziona invece $v_k + iv_j$.

Una forma hermitiana è determinata dai suoi valori reali $q(v) = H(v, v)$. La dimostrazione dell'@eq:cip-operator-polarization dà
$$ H(u, v) = \frac14\sum_{k=0}^{3} i^k\,q(i^ku + v) . $$ {#eq:form-hermitian-polarization}
Questa ha il ruolo dell'@eq:form-polarization e non richiede alcuna condizione sul campo.

## Il punto di vista reale

Uno spazio complesso $V$ di dimensione $n$ è anche uno spazio reale di dimensione $2n$. Una forma hermitiana si spezza come $H = S + i\,\omega$ in due forme reali su di esso. La parte reale $S(u, v) = \operatorname{Re}H(u, v)$ è una forma bilineare simmetrica su $\mathbb{R}$. La parte immaginaria $\omega(u, v) = \operatorname{Im}H(u, v)$ è alternante, perché $H(v, v)$ è reale. Le due parti sono legate da $\omega(u, v) = S(iu, v)$. Prendiamo il prodotto scalare standard di $\mathbb{C}^n$ e scriviamo $z_k = x_k + iy_k$. Allora la parte reale è il prodotto scalare di $\mathbb{R}^{2n}$, e la parte immaginaria è la forma standard $\omega$ della @sec:form-alternating, con $x_k$ come posizioni e $y_k$ come impulsi. Quindi le tre strutture di questa parte del libro si incastrano: un prodotto scalare, una forma simmetrica e una forma simplettica. L'@exr:form-hermitian-real-part calcola la segnatura di $S$.

Le matrici hermitiane $2 \times 2$ danno un secondo legame. Formano uno spazio reale di dimensione 4, con le coordinate $t$, $x$, $y$ e $z$ in
$$ X = \begin{pmatrix} t + x & y - iz \\ y + iz & t - x \end{pmatrix}, \qquad \det X = t^2 - x^2 - y^2 - z^2 . $$ {#eq:form-hermitian-det}
Quindi il determinante è una forma quadratica reale di segnatura $(1, 3)$, la forma dello spazio e del tempo. Per il @thm:form-hermitian-inertia la segnatura di $X$ come forma hermitiana è $(2, 0)$ quando $\det X > 0$ e $t > 0$, $(0, 2)$ quando $\det X > 0$ e $t < 0$, e $(1, 1)$ quando $\det X < 0$. La @fig:form-hermitian-cone mostra il caso $z = 0$, le matrici reali simmetriche.

::: figure fig:form-hermitian-cone {fig=a2-form-hermitian-cone width=0.75}
Le matrici reali simmetriche $\begin{pmatrix} t + x & y \\ y & t - x \end{pmatrix}$ come punti $(x, y, t)$. Il cono $t^2 = x^2 + y^2$ è l'insieme delle matrici singolari. All'interno della sua metà superiore (colorata) la matrice è definita positiva, all'interno della metà inferiore (in grigio) è definita negativa, e all'esterno del cono la sua segnatura è $(1, 1)$. Gli operatori positivi del Capitolo 9 riempiono la metà superiore chiusa.
:::

::: check chk:form-hermitian
Trova una base di $\mathbb{C}^2$ che sia ortogonale rispetto alla forma hermitiana con matrice $\begin{pmatrix} 1 & 2i \\ -2i & 1 \end{pmatrix}$, e la segnatura della forma.
:::
