---
title: Il primo autovalore
source: content/G8-riemannian-geometry/12-bochner-method/06-boch-eigenvalue.md
source_hash: "b1ed86bc"
translator: agent
reviewed_by: ""
---

Il metodo funziona anche per le funzioni: integriamo l'@eq:boch-functions per un'autofunzione. Un numero $\lambda$ è un *autovalore* di $-\Delta$ su una varietà $M$ compatta e connessa se esiste una funzione liscia $f \ne 0$ tale che $-\Delta f = \lambda f$. Per la @prop:boch-adjoint
$$ \lambda \int_M f^2 \, dV_g = (\delta \, df, f) = \int_M |\nabla f|^2 \, dV_g . $$ {#eq:boch-rayleigh}
Quindi $\lambda \ge 0$, e $\lambda = 0$ vale solo per le costanti. Il più piccolo autovalore positivo è $\lambda_1$. Esiste su ogni varietà $M$ compatta, ma non ne diamo la dimostrazione. In ogni esempio che segue lo determiniamo.

## La stima

::: theorem thm:boch-lichnerowicz (Lichnerowicz)
Sia $M$ una varietà riemanniana compatta e connessa di dimensione $n \ge 2$ con $\operatorname{Ric} \ge (n-1)k \, g$ per un numero $k > 0$. Allora ogni autovalore $\lambda > 0$ di $-\Delta$ soddisfa $\lambda \ge nk$. Se $\lambda = nk$, allora ogni autofunzione $f$ relativa a $\lambda$ soddisfa $\operatorname{Hess} f = -k f \, g$.
:::

Questa è la **stima di Lichnerowicz**.

::: proof
Siano $h_1, \dots, h_n$ gli autovalori della forma simmetrica $\operatorname{Hess} f$ in un punto. Allora $(\Delta f)^2 = (h_1 + \dots + h_n)^2 \le n(h_1^2 + \dots + h_n^2)$, cioè
$$ |\operatorname{Hess} f|^2 \ge \tfrac1n (\Delta f)^2 = \tfrac{\lambda^2}{n} f^2 , $$ {#eq:boch-trace}
con uguaglianza solo se $\operatorname{Hess} f = \frac1n \Delta f \, g$. Integra l'@eq:boch-functions con $\Delta f = -\lambda f$, e usa l'@eq:boch-trace, @eq:boch-rayleigh e la limitazione di $\operatorname{Ric}$:
$$ 0 \ge \Big( \frac{\lambda}{n} - \lambda + (n-1)k \Big) \int_M |\nabla f|^2 \, dV_g = (n-1) \Big( k - \frac{\lambda}{n} \Big) \int_M |\nabla f|^2 \, dV_g . $$ {#eq:boch-lichnerowicz}
Poiché $\lambda > 0$, $f$ non è costante e l'ultimo integrale è positivo. Quindi $\lambda \ge nk$. Se $\lambda = nk$, allora vale l'uguaglianza nell'@eq:boch-trace in ogni punto, e $\frac1n \Delta f = -kf$.
:::

Sulla sfera unitaria $S^n$ l'altezza $z$ soddisfa $\operatorname{Hess} z = -z g$. Quindi $-\Delta z = nz$, e con $k = 1$ la stima è raggiunta. Esiste un'altra varietà per cui vale l'uguaglianza?

## Uguaglianza

::: theorem thm:boch-obata (Obata)
Sia $M$ una varietà riemanniana completa e connessa di dimensione $n \ge 2$, e sia $k > 0$. Supponi che una funzione $f$ su $M$, non costante, soddisfi
$$ \operatorname{Hess} f = -k f \, g . $$ {#eq:boch-obata}
Allora $M$ è isometrica alla sfera $S^n(1/\sqrt{k})$. Quindi nel @thm:boch-lichnerowicz l'uguaglianza vale solo per questa sfera.
:::

Questo è il **teorema di Obata**. *Idea:* lungo le geodetiche $f$ è un coseno. Le geodetiche da un massimo $p$ di $f$ si allontanano come sulla sfera, e si incontrano tutte di nuovo alla distanza $\rho = \pi/\sqrt{k}$ (@fig:boch-obata). Questo dà un'isometria, prima lontano dall'ultimo punto e poi ovunque.

::: proof
*1. Un massimo.* Sia $\gamma$ una geodetica di velocità unitaria e $u = f \circ \gamma$. Per l'@eq:boch-obata $u'' = -ku$. Quindi $u$ è una combinazione di $\cos \sqrt{k} t$ e $\sin \sqrt{k} t$. Parti da un punto $x$ con $\nabla f(x) \ne 0$ nella direzione di $\nabla f$. Allora $u(t) = a \cos \sqrt{k}(t - t_0)$ con $a^2 = f(x)^2 + \frac1k |\nabla f(x)|^2$, $a > 0$ e $0 < t_0 < \rho$. Sia $p = \gamma(t_0)$, quindi $f(p) = a$. La funzione $|\nabla f|^2 + kf^2$ ha derivata $2 \operatorname{Hess} f(\nabla f, Y) + 2kf \, Yf = 0$ in ogni direzione $Y$. Quindi è costante e vale $ka^2$, e $\nabla f(p) = 0$. Dividi $f$ per $a$. Allora $f(p) = 1$ e
$$ |\nabla f|^2 = k(1 - f^2) , \qquad f(\exp_p(t\xi)) = \cos \sqrt{k} t \qquad (|\xi| = 1) . $$ {#eq:boch-cosine}
Sia $\gamma(t) = \exp_p(t\xi)$ con $0 < t < \rho$. Allora $\langle \nabla f, \gamma' \rangle = -\sqrt{k} \sin \sqrt{k} t$, e $|\nabla f|$ è il valore assoluto di questo numero. Quindi
$$ \nabla f = -\sqrt{k} \, \sin(\sqrt{k} t) \, \gamma'(t) . $$ {#eq:boch-gradient}

*2. La palla di raggio $\rho$.* L'applicazione $\exp_p$ è iniettiva su $B_\rho(0) \subset T_pM$. Per $q = \exp_p(t\xi)$ con $0 \le t < \rho$ il valore $f(q)$ determina $t$, e per $t > 0$ il vettore $\nabla f(q)$ determina $\gamma'(t)$ e quindi $\xi$. Ora sia $\xi_s$ una curva di versori con $\xi_0 = \xi$ e derivata $w \perp \xi$ in $s = 0$. Il campo di Jacobi della famiglia $\exp_p(t\xi_s)$ ha $J(0) = 0$ e $J'(0) = w$. Deriva l'@eq:boch-gradient rispetto a $s$. A sinistra ottieni $\nabla_J \nabla f = -kfJ$, e a destra $\gamma'$ diventa $J'$ per la simmetria dell'@eq:lcc-symmetry. Quindi per $0 < t < \rho$
$$ J' = \sqrt{k} \cot(\sqrt{k} t) \, J , \qquad J(t) = \mathrm{sn}_k(t) \, E(t) , $$ {#eq:boch-jacobi}
dove $\mathrm{sn}_k(t) = \frac{1}{\sqrt{k}} \sin \sqrt{k} t$ ed $E$ è il campo parallelo con $E(0) = w$. Per la @prop:jac-dexp e il @thm:rgeo-gauss-lemma $d\exp_p$ è biiettiva in $t\xi$, e nelle coordinate $(r, \xi)$ la metrica è $dr^2 + \mathrm{sn}_k(r)^2 \, ds^2$. Quindi $\exp_p$ è un diffeomorfismo da $B_\rho(0)$ a un insieme aperto $U$.

*3. Un altro punto.* Per l'@eq:boch-jacobi $J(\rho) = 0$. Quindi l'applicazione $\xi \mapsto \exp_p(\rho\xi)$ ha derivata $0$. La sfera unitaria di $T_pM$ è connessa, poiché $n \ge 2$, e l'applicazione è costante. Sia $q$ il suo valore. Allora $f(q) = -1$ e $q \notin U$. Mostriamo che $M = U \cup \{q\}$. Per $x \in M$ sia $\gamma(t) = \exp_p(t\xi)$, $0 \le t \le \ell$, una geodetica minima da $p$ a $x$ (@thm:hori-hopf-rinow). Se $\ell > \rho$, passa per $q$. Sostituisci la sua parte fino a $q$ con $\exp_p(t\xi')$ con $\xi' \ne \xi$. La nuova curva ha la stessa lunghezza e un angolo in $q$. Per il @cor:rgeo-shortest-is-geodesic non è una curva minima, e questa è una contraddizione. Quindi $\ell \le \rho$, e $x \in U$ oppure $x = q$.

*4. La sfera.* Sia $\bar{p} \in S = S^n(1/\sqrt{k})$ e sia $I \colon T_pM \to T_{\bar{p}}S$ un'isometria lineare. Su $S$ il passo 2 vale per la funzione $\sqrt{k} \, z$, con $\bar{p}$ come polo nord. Quindi $\Phi = \exp_{\bar{p}} \circ \, I \circ \exp_p^{-1}$ è un'isometria da $U$ a $S$ privata di $-\bar{p}$. Poni $\Phi(q) = -\bar{p}$. I punti $\exp_p(r\xi)$ e $\exp_{\bar{p}}(rI\xi)$ hanno distanze al più $\rho - r$ da $q$ e $-\bar{p}$. Per l'@eq:boch-cosine $r \to \rho$ se un punto tende a $q$, poiché $f \to -1$. Quindi $\Phi$ e $\Phi^{-1}$ sono continue. Una geodetica minima $c$ di $M$ da $x$ a $y$ incontra $q$ al più una volta. Le una o due parti di $\Phi \circ c$ hanno le lunghezze delle parti di $c$. Quindi $d_S(\Phi(x), \Phi(y)) \le d(x, y)$, e nello stesso modo per $\Phi^{-1}$. Quindi $\Phi$ conserva le distanze, e per il @thm:hori-myers-steenrod è un'isometria.

Se vale l'uguaglianza nel @thm:boch-lichnerowicz, allora un'autofunzione soddisfa l'@eq:boch-obata, e una varietà $M$ compatta è completa.
:::

::: figure fig:boch-obata {fig=g8-boch-obata width=0.95}
(a) La funzione $f = z$ sulla sfera unitaria ha $\operatorname{Hess} f = -f g$. Le linee di livello sono disegnate alle distanze $\frac{\pi}{8}, \frac{2\pi}{8}, \dots, \frac{7\pi}{8}$ da $p$. Le geodetiche da $p$ sono ortogonali a queste linee e si incontrano di nuovo in $q$. (b) Lungo ognuna di queste geodetiche $f = \cos t$, e il campo $J$ ha lunghezza $\sin t$.
:::

Perché $\mathbb{R}P^n$ con $K = k$ è esclusa? Lì una geodetica da $p$ ritorna a $p$ dopo lunghezza $\rho$. Quindi $f(p)$ sarebbe sia $1$ sia $-1$.

## Cinque spazi

Per conoscere $\lambda_1$ dobbiamo essere sicuri di aver trovato tutti gli autovalori.

::: lemma lem:boch-spectrum (Un elenco completo)
Sia $M$ compatta, e siano $V_1, V_2, \dots$ spazi lineari di funzioni lisce con $-\Delta f = \mu_j f$ per $f \in V_j$. Supponi che le somme finite di funzioni delle $V_j$ siano dense in $C(M)$ rispetto alla norma del massimo. Allora ogni autovalore di $-\Delta$ è uno dei $\mu_j$.
:::

::: proof
Sia $-\Delta f = \lambda f$ con $\lambda \ne \mu_j$ per ogni $j$. Per $h \in V_j$ si ha $\lambda(f, h) = (\delta \, df, h) = (f, \delta \, dh) = \mu_j(f, h)$, quindi $(f, h) = 0$. Quindi $(f, h) = 0$ per ogni $h \in C(M)$. Con $h = f$ questo dà $f = 0$.
:::

::: example ex:boch-sphere-spectrum (Gli autovalori di $S^n$)
Sia $P$ un polinomio omogeneo di grado $l$ su $\mathbb{R}^{n+1}$ tale che $\sum \partial_i^2 P = 0$. Per un versore $v \perp x$ la derivata seconda di $P(\cos t \, x + \sin t \, v)$ in $t = 0$ è $\operatorname{Hess} P(v, v) - lP(x)$. La derivata seconda di $P$ nella direzione $x$ è $l(l-1)P(x)$. Somma su una base ortonormale di $T_xS^n$:
$$ \Delta P = -l(l-1)P - nlP = -l(l+n-1)P \qquad \text{su } S^n . $$ {#eq:boch-sphere-spectrum}
Queste funzioni bastano. Sui polinomi omogenei di grado $d$ sia $\langle P, Q \rangle$ il numero che ottieni se l'operatore $P(\partial_0, \dots, \partial_n)$ agisce su $Q$. I monomi distinti sono ortogonali e $\langle P, P \rangle > 0$ per $P \ne 0$. Si ha $\langle |x|^2 P, Q \rangle = \langle P, \sum \partial_i^2 Q \rangle$. Quindi ogni $Q$ è somma di un polinomio armonico e di $|x|^2 P$ con $P$ di grado $d - 2$. Su $S^n$ si ha $|x|^2 = 1$ e per induzione lì ogni polinomio è somma di polinomi armonici. I polinomi sono densi in $C(S^n)$ per il @thm:sw-stone-weierstrass. Per ogni $l$ la parte reale di $(x_0 + ix_1)^l$ è armonica e non è $0$. Quindi per il @lem:boch-spectrum gli autovalori sono $l(l+n-1)$, $l = 0, 1, 2, \dots$, e $\lambda_1 = n$.
:::

::: example ex:boch-five (Cinque spazi)
In ogni caso $nk$ è la stima del @thm:boch-lichnerowicz con il miglior $k$ (@fig:boch-ratio).

- $S^2$ ha $\lambda_1 = 2$ e $nk = 2$.
- Le funzioni su $\mathbb{R}P^n$ sono le funzioni pari su $S^n$. La media di $P(x)$ e $P(-x)$ è $0$ per $l$ dispari, quindi restano esattamente i valori pari di $l$, e $\lambda_1 = 2(n+1)$. Per $\mathbb{R}P^2$ questo è $6$ contro $2$, per $\mathbb{R}P^3$ è $8$ contro $3$.
- Su $S^2 \times S^2$ le somme dei prodotti $P(x)Q(y)$ sono densi. Gli autovalori sono $l(l+1) + m(m+1)$, quindi $\lambda_1 = 2$. Qui $\operatorname{Ric} = g$, $k = \frac13$ e $nk = \frac43$.
- $\mathbb{C}P^2$ con $1 \le K \le 4$ ha $\operatorname{Ric} = 6g$ (@cor:rcur-cpn), $k = 2$ e $nk = 8$. Sia $\pi \colon S^{2n+1} \to \mathbb{C}P^n$ la submersione della @def:rmet-fubini-study. Per la parte 2 del @lem:rcur-lifts $\operatorname{Hess}(f \circ \pi)(\bar{X}, \bar{X}) = \operatorname{Hess} f(X, X) \circ \pi$. Le fibre sono circonferenze massime, quindi lì la seconda derivata di $f \circ \pi$ è $0$. Quindi $\Delta(f \circ \pi) = (\Delta f) \circ \pi$. La media rispetto all'azione della circonferenza trasforma un polinomio armonico di grado $l$ in uno invariante, ed è $0$ per $l$ dispari, poiché agisce $-1$. Con $l = 2j$ in dimensione $2n + 1$ gli autovalori sono $2j(2j + 2n) = 4j(j + n)$. Per $j = 1$ esiste la funzione $|z_0|^2 - |z_1|^2$. Quindi $\lambda_1 = 4(n+1)$, che è $12$ per $n = 2$.
:::

::: figure fig:boch-ratio {fig=g8-boch-ratio width=0.85}
Il primo autovalore $\lambda_1$ (cerchi pieni) e la stima $nk$ (cerchi vuoti) per cinque spazi. Coincidono solo per la sfera rotonda.
:::

::: check chk:boch-eigenvalue
1. Dove nella dimostrazione del @thm:boch-lichnerowicz si usa $n \ge 2$? Che cosa succede su una circonferenza?
2. Sia $M = S^1(R) \times S^2$, dove la circonferenza ha raggio $R$. Trova $\lambda_1$. Perché non esiste una minorazione positiva per tutti gli $R$?
3. Quali funzioni su $S^n$ soddisfano $\operatorname{Hess} f = -f g$?
:::
