---
title: Passeggiate aleatorie
source: content/G17-geometric-group-theory/07-amenability/07-amen-walks.md
source_hash: "d4341e1c"
translator: agent
reviewed_by: ""
---

Un camminatore si trova nel vertice $1$ del grafo di Cayley. A ogni passo sceglie uno dei $|S|$ generatori, ognuno con la stessa probabilità, e si sposta da $x$ a $xs$. Nella griglia del piano torna sempre di nuovo. Nell'albero ci sono tre vie per allontanarsi da $1$ e una sola per tornare indietro.

::: definition def:amen-walk (Passeggiata aleatoria semplice su un gruppo)
La **passeggiata aleatoria semplice su un gruppo** $G$ per $S$ parte da $X_0 = 1$ e ha $X_n = s_1s_2 \cdots s_n$, dove le lettere $s_i$ sono scelte in modo indipendente e uniforme da $S$. Quindi
$$ p_n(x) = P(X_n = x) = \frac{1}{|S|^n} \, \big| \{ (s_1, \dots, s_n) \in S^n : s_1 \cdots s_n = x \} \big| . $$ {#eq:amen-walk}
Il numero $p_n(1)$ è la *probabilità di ritorno* dopo $n$ passi.
:::

Sia $\delta_x$ la funzione che vale $1$ in $x$ e $0$ in tutti gli altri punti. In particolare $\delta_1$ è quella dell'elemento $1$ del gruppo. Per l'@eq:amen-average $(A^n\delta_1)(x)$ è la probabilità che $xs_1 \cdots s_n = 1$, quindi è $p_n(x^{-1})$. Leggi la parola $s_1 \cdots s_n$ all'indietro con lettere inverse. Poiché $S$ è simmetrico, questo mostra che $p_n(x^{-1}) = p_n(x)$. Quindi
$$ p_n(x) = (A^n\delta_1)(x) , \qquad p_n(1) = \langle A^n\delta_1, \delta_1 \rangle . $$ {#eq:amen-return}
In un grafo di Cayley bipartito, come quello di $\mathbb{Z}^2$ o $F_2$, non c'è ritorno dopo un numero dispari di passi. Quindi guardiamo solo i numeri pari.

::: example ex:amen-return-free (Ritorni nel gruppo libero)
In $F_2$ ci sono $4$ parole di lunghezza $2$ con valore $1$. Per la lunghezza $4$ ce ne sono $28$: dopo $sts'$ con $|sts'| = 1$ l'ultima lettera è fissata. Se $t = s^{-1}$, allora $s'$ è libera, il che dà $16$ parole. Se $t \neq s^{-1}$, ci sono $4 \cdot 3$ scelte e $s' = t^{-1}$. Per la lunghezza $6$ ce ne sono $232$. Le probabilità di ritorno sono
$$ p_2(1) = \tfrac{4}{16} = \tfrac14 , \qquad p_4(1) = \tfrac{28}{256} = \tfrac{7}{64} , \qquad p_6(1) = \tfrac{232}{4096} . $$
In $\mathbb{Z}^2$ i conteggi sono $4$, $36$ e $400$.
:::

::: theorem thm:amen-return (Le probabilità di ritorno danno la norma)
La successione $p_{2n}(1)^{1/2n}$ converge, e
$$ \lim_{n \to \infty} p_{2n}(1)^{1/2n} = \|A\| . $$ {#eq:amen-return-limit}
Quindi $G$ è amenabile esattamente quando le probabilità di ritorno $p_{2n}(1)$ non decrescono in modo esponenziale.
:::

Il numero $\langle A^{2n}\delta_1, \delta_1 \rangle$ è al più $\|A\|^{2n}$. La disuguaglianza opposta è il punto del teorema: un solo vettore, $\delta_1$, deve vedere tutta la norma. Questo funziona perché tutti i vettori $\delta_x$ si somigliano.

::: proof
Per $f \in \ell^2(G)$ poni $r_n(f) = \|A^nf\|$. Poiché $A$ è autoaggiunto, $\|A^nf\|^2 = \langle A^{n-1}f, A^{n+1}f \rangle$, quindi
$$ r_n(f)^2 \leq r_{n-1}(f) \, r_{n+1}(f) \qquad \text{per } n \geq 1 . $$ {#eq:amen-convex}
Se $Af \neq 0$, allora nessun $r_n(f)$ è $0$: da $r_{n+1}(f) = 0$ e dall'@eq:amen-convex ottieni $r_n(f) = 0$, e così via a ritroso fino a $r_1(f) = 0$. In tal caso l'@eq:amen-convex dice che i quozienti $r_{n+1}(f) / r_n(f)$ crescono.

*Il limite.* Vale $A\delta_1 \neq 0$ e $r_n(\delta_1)^2 = \langle A^{2n}\delta_1, \delta_1 \rangle = p_{2n}(1)$. I quozienti $r_{n+1}(\delta_1) / r_n(\delta_1)$ crescono e sono al più $\|A\|$. Sia $r \leq \|A\|$ il loro limite. Il numero $r_n(\delta_1)$ è il prodotto dei primi $n$ quozienti, poiché $r_0(\delta_1) = 1$. Quindi $r_n(\delta_1) \leq r^n$, e $r_n(\delta_1)^{1/n} \to r$. Questo equivale a $p_{2n}(1)^{1/2n} \to r$.

*Il limite non è troppo piccolo.* Dimostriamo che $\|Af\| \leq r\|f\|$ per ogni $f$ a supporto finito. Questo dà $\|A\| \leq r$. L'operatore $A$ commuta con le traslazioni $(g \cdot f)(x) = f(g^{-1}x)$, poiché queste agiscono dall'altra parte. Le traslazioni non cambiano le norme, e $x \cdot \delta_1 = \delta_x$. Quindi $r_n(\delta_x) = r_n(\delta_1) \leq r^n$ per ogni $x$. Per $f = \sum f(x)\delta_x$ la disuguaglianza triangolare dà
$$ r_n(f) \leq \sum_x |f(x)| \, r_n(\delta_x) \leq C r^n , \qquad C = \sum_x |f(x)| . $$
Supponi che $\|Af\| = q\|f\|$ con $q > r$. Allora il primo quoziente $r_1(f) / r_0(f)$ è $q$, e quelli successivi sono almeno $q$. Quindi $r_n(f) \geq q^n\|f\|$, il che supera $Cr^n$ per $n$ sufficientemente grande. Questa è una contraddizione.

*Gruppi amenabili.* Per il @thm:amen-kesten $G$ è amenabile esattamente quando il limite è $1$. Se è minore di $1$, allora $p_{2n}(1) \leq \|A\|^{2n}$ decresce in modo esponenziale.
:::

Quindi per $F_2$ la probabilità di essere a casa dopo $2n$ passi è al più $(\frac34)^n$, e la base $\frac34$ è la migliore possibile. Per $\mathbb{Z}$ la probabilità è circa $1/\sqrt{\pi n}$ (@exr:amen-return-integers). In $L_2$ il numero di vertici in una palla cresce in modo esponenziale, eppure la probabilità di ritorno non decresce in modo esponenziale, poiché $L_2$ è amenabile. La @fig:amen-return mostra quanto lentamente le radici distinguono questi gruppi.

::: figure fig:amen-return {fig=g17-amen-return width=1.0}
Le radici $p_{2n}(1)^{1/2n}$ da conteggi esatti, per i generatori $\pm e_1, \pm e_2$ di $\mathbb{Z}^2$, per $x^{\pm 1}, y^{\pm 1}$ nel gruppo di Heisenberg, per $a, t^{\pm 1}$ in $L_2$ e per la base di $F_2$. Tre delle successioni tendono a $1$. Quella per $F_2$ tende a $\frac{\sqrt3}{2}$, la linea orizzontale tratteggiata.
:::

::: check chk:amen-walks
1. Calcola $p_2(1)$ per ogni gruppo e ogni $S$ simmetrico.
2. Sia $G$ finito con $S = G$. Calcola $p_n(1)$ per ogni $n \geq 1$ e verifica l'@eq:amen-return-limit.
3. Le prime radici per $F_2$ sono $0.5$, $0.5751$ e $0.6197$. Che cosa provano su $\|A\|$? È possibile che un numero finito di radici dimostri che un gruppo non è amenabile?
:::
