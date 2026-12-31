---
title: Capovolgere uno spazio in un punto
source: content/G8-riemannian-geometry/11-symmetric-spaces/01-rsym-opening.md
source_hash: "1b71820e"
translator: agent
reviewed_by: ""
---

In $\mathbb{R}^n$ l'applicazione $s_p(x) = 2p - x$ è un'isometria che fissa $p$ e ha derivata $-1$ in quel punto. Anche gli altri spazi modello ammettono applicazioni di questo tipo:
$$ s_p(x) = 2 \langle x, p \rangle p - x \ \text{ su } S^n , \qquad s_p(x) = -2 \langle x, p \rangle_L \, p - x \ \text{ su } \mathbb{H}^n . $$ {#eq:rsym-models}
Qui $\mathbb{H}^n$ è l'iperboloide $\langle x, x \rangle_L = -1$. Tutte e due le applicazioni sono lineari e conservano la forma, il punto $p$ e il modello. Sui vettori ortogonali a $p$ valgono $-1$. Nel disco della @fig:rsym-opening (c) la simmetria nel centro è $z \mapsto -z$.

Lo spazio successivo accompagna l'intero capitolo.

::: example ex:rsym-inverse (Matrici definite positive)
Sia $\mathcal{P}_n$ l'insieme delle matrici simmetriche $n \times n$ definite positive. È aperto nello spazio vettoriale $\operatorname{Sym}(n)$ delle matrici simmetriche. Quindi un vettore tangente in $A \in \mathcal{P}_n$ è una matrice $V \in \operatorname{Sym}(n)$. La sua lunghezza è data da
$$ |V|_A^2 = \operatorname{tr} \big( (A^{-1} V)^2 \big) = \operatorname{tr} \big( (A^{-1/2} V A^{-1/2})^2 \big) , $$
che è positivo per $V \ne 0$. Per $n = 1$ ottieni la metrica $\frac{dx^2}{x^2}$ di $(0, \infty)$, e la distanza da $x$ a $y$ è $|\log \frac{y}{x}|$.

L'applicazione $S(A) = A^{-1}$ manda $\mathcal{P}_n$ in sé. Ha un unico punto fisso: $A^2 = 1$ e $A > 0$ implicano $A = 1$. La sua derivata in $A$ è $dS_A(V) = -A^{-1} V A^{-1}$, e $|dS_A(V)|_{A^{-1}}^2 = \operatorname{tr} \big( (V A^{-1})^2 \big) = |V|_A^2$. Quindi $S$ è un'isometria e nel punto $1$ la sua derivata è $V \mapsto -V$. L'inversione delle matrici capovolge questo spazio in $1$, come fa $x \mapsto \frac{1}{x}$ su $(0, \infty)$.
:::

Quanto è forte questa condizione? Supponi che una superficie ammetta un'isometria con derivata $-1$ in ogni suo punto. Se $m$ è il punto medio di una geodetica minima da $x$ a $y$, l'isometria in $m$ scambia $x$ e $y$. Quindi la curvatura gaussiana è la stessa in $x$ e in $y$. Una superficie di questo genere ha curvatura costante.

In dimensioni superiori lo stesso ragionamento mostra che tutti i punti sono equivalenti, ma non tutti i piani. Nello spazio $\mathcal{P}_n$ si ha $K = 0$ per alcuni piani e $K < 0$ per altri.

Il capitolo risponde a tre domande. Quale proprietà locale della metrica corrisponde alla simmetria (Sezione 11.3)? Quali dati algebrici descrivono tutti questi spazi (Sezioni da 11.4 a 11.6)? Che cosa ne segue per i calcoli con le matrici (Sezioni da 11.7 a 11.9)?

::: check chk:rsym-opening
1. Verifica che $s_p$ dell'@eq:rsym-models su $S^n$ conservi il prodotto scalare. Quali sono i suoi punti fissi?
2. Su un cilindro rotondo in $\mathbb{R}^3$, esiste un'isometria con derivata $-1$ in ogni punto?
3. Trova un'isometria di $\mathcal{P}_n$ con punto fisso $4 \cdot 1$ e derivata $-1$ in quel punto.
:::
