---
title: "Collegamento: i periodi di una curva ellittica"
source: content/G6-riemann-surfaces/07-abel-jacobi/08-ajac-link-t4.md
source_hash: "716a3554"
translator: agent
reviewed_by: ""
---

Questa sezione è per chi legge T4. Il resto del volume non la usa.

## Il logaritmo ellittico è un'applicazione di Abel-Jacobi {#sec:ajac-link-t4-periods link=T4}

Sia $E$ una curva ellittica su $\mathbb{C}$ con il punto $O$ all'infinito e il differenziale invariante $\omega$. Nella forma data dal reticolo è $Y^2 = 4X^3 - g_2 X - g_3$ con $\omega = dX/Y$. Come nell'@ex:ajac-cubic, $E(\mathbb{C})$ è una superficie di Riemann compatta di genere $1$, e $\omega$ è una base dei suoi differenziali olomorfi.

*I periodi.* T4 definisce l'insieme $\Lambda_E$ con i cammini chiusi in $E(\mathbb{C})$ che evitano quattro punti (@def:ctor-periods). Un'omotopia entro dischi piccoli allontana un cammino chiuso da un numero finito di punti, e non modifica l'integrale di un differenziale olomorfo. Quindi $\Lambda_E$ è il reticolo dei periodi $\Lambda$ di questo capitolo, e $\mathbb{C}/\Lambda_E$ è la jacobiana di $E(\mathbb{C})$. Una matrice dei periodi è $\tau = \omega_2/\omega_1$ per una base $\omega_1, \omega_2$ di $\Lambda_E$ con $\operatorname{Im} \tau > 0$.

*L'applicazione.* L'applicazione di Abel-Jacobi $A(P) = \int_O^P \omega$ con punto base $O$ è l'inversa della parametrizzazione mediante $\wp$ e $\wp'$. Sui punti reali è il logaritmo ellittico della @sec:ctor-real.

*La legge di gruppo.* Sia una retta diversa dalla retta all'infinito che incontra $E$ in $P$, $Q$ e $R$, contati con molteplicità (uno di loro può essere $O$). Sia $\ell$ il quoziente della sua equazione per l'equazione della retta all'infinito. Allora $\operatorname{div} \ell = P + Q + R - 3O$, e il @thm:ajac-abel dà $A(P) + A(Q) + A(R) = 0$. Quindi $A$ trasforma la regola dei tre punti allineati in addizione in $\mathbb{C}/\Lambda_E$. Poiché $A$ è iniettiva (@thm:ajac-embedding), questa è una seconda dimostrazione che la regola della corda e della tangente è associativa su $\mathbb{C}$.

*Applicazioni.* Sia $f \colon E \to E'$ un'applicazione olomorfa tra curve ellittiche con $f(O) = O'$. Allora $f^* \omega' = \alpha \omega$ per un qualche $\alpha \in \mathbb{C}$, poiché $\Omega(E)$ ha dimensione $1$. L'integrazione lungo un cammino da $O$ a $P$ dà $A'(f(P)) = \alpha \, A(P)$. Quindi $f$ è la moltiplicazione per $\alpha$ sulle jacobiane, come afferma il @thm:ctor-maps, e rispetta le leggi di gruppo.
