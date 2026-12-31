---
title: Curvatura e crescita
source: content/G8-riemannian-geometry/05-jacobi-fields/05-jac-growth.md
source_hash: "dadf85a5"
translator: agent
reviewed_by: ""
---

## Geodetiche brevi

::: proposition prop:jac-taylor (La prima correzione)
Siano $v, w \in T_pM$ ortonormali e $K = K(v, w)$. Il campo di Jacobi lungo $\gamma_v$ con $J(0) = 0$ e $J'(0) = w$ soddisfa
$$ |J(t)|^2 = t^2 - \tfrac{1}{3} K t^4 + O(t^5) , \qquad |J(t)| = t - \tfrac{1}{6} K t^3 + O(t^4) . $$ {#eq:jac-taylor}
:::

::: proof
Scrivi $J$ in un riferimento parallelo, così che le derivate di $J$ siano le derivate delle sue componenti. Per l'@eq:jac-equation si ha $J''(0) = -R_\gamma J(0) = 0$. Un'altra derivata dà $J''' = -R_\gamma' J - R_\gamma J'$, dove $R_\gamma'$ è la derivata della matrice. Quindi $J'''(0) = -R_\gamma w$, con $R_\gamma$ in $t = 0$. La formula di Taylor è $J(t) = tw - \frac{t^3}{6} R_\gamma w + O(t^4)$, e
$$ |J(t)|^2 = t^2 - \tfrac{2}{6} \, t^4 \langle R_\gamma w, w \rangle + O(t^5) . $$
Qui $\langle R_\gamma w, w \rangle = \langle R(w, v)v, w \rangle = K$. La seconda formula è la radice quadrata.
:::

Quindi $K(v, w)$ è il primo termine per cui due geodetiche nel piano di $v, w$ si allontanano in modo diverso dalle rette. La @fig:jac-growth confronta questo con le funzioni esatte. Integrata lungo una circonferenza si ritrova l'@eq:rcur-circle.

::: figure fig:jac-growth {fig=g8-jac-growth width=1.0}
(a) La lunghezza $|J| = \mathrm{sn}_k(t)$ per le curvature costanti $k = -1, -\frac{1}{2}, 0, \frac{1}{2}, 1$, dalla curva più alta alla più bassa. (b) Il numero $6(t - |J|)/t^3$ per le stesse curve. Per $t \to 0$ ha limite $k$, come afferma l'@eq:jac-taylor.
:::

## Curvature non positiva

::: proposition prop:jac-nonpositive (Niente punti coniugati se $K \le 0$)
Sia $\gamma \colon [0, b] \to M$ una geodetica non costante e supponi che $K(\sigma) \le 0$ per ogni piano $\sigma$ che contiene qualche $\gamma'(t)$. Allora $\gamma(0)$ non ha punti coniugati lungo $\gamma$. Se $J$ è un campo di Jacobi con $J(0) = 0$ e $J'(0) = w$, allora $|J|$ è una funzione convessa e
$$ |J(t)| \ge t \, |w| \qquad \text{per } 0 \le t \le b . $$ {#eq:jac-growth}
:::

::: proof
Sia $w \ne 0$. Per ogni $t$ il numero $\langle R_\gamma J, J \rangle$ è $K(J, \gamma')$ moltiplicato per il quadrato dell'area del parallelogramma di $J, \gamma'$, oppure $0$ se i due sono dipendenti. Quindi $\langle R_\gamma J, J \rangle \le 0$, e
$$ \tfrac{1}{2} \big( |J|^2 \big)'' = |J'|^2 + \langle J, J'' \rangle = |J'|^2 - \langle R_\gamma J, J \rangle \ge 0 . $$
Quindi $(|J|^2)'$ non decresce mai. Per $t > 0$ piccolo è positivo, perché $J = tw + O(t^2)$ in un riferimento parallelo. Quindi $|J|^2$ è strettamente crescente, e $J \ne 0$ su $(0, b]$. Non esiste alcun punto coniugato.

Su $(0, b]$ la funzione $|J|$ è liscia con $|J|' = \langle J, J' \rangle / |J|$, e
$$ |J|'' = \frac{|J'|^2 - \langle R_\gamma J, J \rangle}{|J|} - \frac{\langle J, J' \rangle^2}{|J|^3} \ge -\frac{\langle R_\gamma J, J \rangle}{|J|} \ge 0 $$ {#eq:jac-convex}
per la disuguaglianza di Cauchy-Schwarz. Quindi $|J|$ è convessa. Una funzione convessa sta sopra la propria tangente in $0$. Poiché $|J|(0) = 0$ e $|J|/t \to |w|$ per $t \to 0$, ottieni l'@eq:jac-growth.
:::

Quindi, se $K \le 0$, $\exp_p$ non accorcia mai un vettore. Con $v \in \mathcal{E}_p$ e $J(1) = d(\exp_p)_v(w)$ la disuguaglianza è
$$ | d(\exp_p)_v(w) | \ge |w| . $$ {#eq:jac-expanding}
Il Capitolo 8 ne deduce che $\exp_p$ è un rivestimento se $M$ è completa con $K \le 0$.

*L'ipotesi è ottimale.* In $\mathbb{R}^n$ vale l'uguaglianza per ogni $t$. Su una sfera di raggio $a$ grande a piacere la curvatura $\frac{1}{a^2}$ è piccola quanto si vuole, ma $|J| = a \sin\frac{t}{a} < t$, e in $a\pi$ c'è un punto coniugato. Se vale l'uguaglianza nell'@eq:jac-growth in $t = b$, allora la funzione convessa $|J|$ è $t|w|$ su $[0, b]$. Per l'@eq:jac-convex vale $\langle R_\gamma J, J \rangle = 0$. Ma la curvatura può essere negativa quanto si vuole vicino a $\gamma$ (@exr:jac-linear-growth).

Con un'altra costante $k$ al posto di $0$ si hanno limitazioni analoghe con $\mathrm{sn}_k$, sia superiormente che inferiormente (Capitolo 9).

::: check chk:jac-growth
1. Stima la distanza a $t = \frac{1}{2}$ di due geodetiche di velocità unitaria con angolo $0.01$ se $K = 4$ all'inizio.
2. Sia $K \le 0$ e sia $J$ un campo di Jacobi con $J(0) = 0$ e $|J(1)| = 3$. Che cosa dice la convessità su $|J(2)|$?
3. Dove nella dimostrazione della @prop:jac-nonpositive si usa $J(0) = 0$?
:::
