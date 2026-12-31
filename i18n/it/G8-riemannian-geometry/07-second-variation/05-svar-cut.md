---
title: Il luogo di taglio
source: content/G8-riemannian-geometry/07-second-variation/05-svar-cut.md
source_hash: "63474e86"
translator: agent
reviewed_by: ""
---

In questa sezione $M$ è completa e connessa, e $p \in M$. Per un versore $\xi \in T_pM$ sia $\gamma_\xi(t) = \exp_p(t\xi)$, e sia $S_p$ la sfera unitaria di $T_pM$. Ci chiediamo fino a che punto $\gamma_\xi$ è geodetica minima tra tutte le curve, non solo tra quelle vicine.

## Punti di taglio

Se $\gamma_\xi$ è minima da $p$ a $\gamma_\xi(t)$, allora lo è fino a ogni punto precedente. Per il @thm:rgeo-locally-shortest lo è per $t$ piccolo.

::: definition def:svar-cut-point (Punto di taglio e luogo di taglio)
La *distanza di taglio* nella direzione $\xi$ è
$$ c(\xi) = \sup \{t > 0 : d(p, \gamma_\xi(t)) = t\} \in (0, \infty] . $$ {#eq:svar-cut-distance}
Se $c(\xi) < \infty$, il punto $\gamma_\xi(c(\xi))$ è il **punto di taglio lungo la geodetica** $\gamma_\xi$. Il **luogo di taglio** $\operatorname{Cut}(p)$ di $p$ è l'insieme di tutti i suoi punti di taglio.
:::

Per continuità $d(p, \gamma_\xi(c(\xi))) = c(\xi)$. Quindi la geodetica è ancora minima fino al suo punto di taglio, ma non oltre.

::: theorem thm:svar-cut-characterization (Punti di taglio)
Sia $\xi \in S_p$, $\gamma = \gamma_\xi$ e $0 < t_0 < \infty$.

1. Se $t_0 = c(\xi)$, allora $\gamma(t_0)$ è coniugato a $p$ lungo $\gamma$, oppure esiste una seconda geodetica minima da $p$ a $\gamma(t_0)$, diversa da $\gamma$. Tutte e due le condizioni possono valere insieme.
2. Se $\gamma(t_0)$ è coniugato a $p$ lungo $\gamma$, oppure se esiste una geodetica da $p$ a $\gamma(t_0)$ di lunghezza $t_0$ diversa da $\gamma$, allora $c(\xi) \le t_0$.
:::

::: proof
1. Sia $t_k \to t_0$ con $t_k > t_0$, e sia $r_k = d(p, \gamma(t_k)) < t_k$. Per il @thm:hori-hopf-rinow esistono $\xi_k \in S_p$ con $\exp_p(r_k \xi_k) = \gamma(t_k)$. Passa a una sottosuccessione con $\xi_k \to \zeta$. Poiché $r_k \to d(p, \gamma(t_0)) = t_0$, ottieni $\exp_p(t_0 \zeta) = \gamma(t_0)$. Se $\zeta \ne \xi$, allora $\gamma_\zeta$ è una seconda geodetica minima. Se $\zeta = \xi$, allora $r_k \xi_k$ e $t_k \xi$ tendono tutti e due a $t_0 \xi$. Hanno la stessa immagine con $\exp_p$, ma sono diversi perché $r_k < t_k$. Quindi $\exp_p$ non è iniettiva vicino a $t_0 \xi$. Per il @thm:bder-inverse-function la sua derivata in quel punto non è invertibile, e $\gamma(t_0)$ è coniugato a $p$ per il @thm:jac-conjugate-critical.

2. Se $\gamma(t_0)$ è coniugato, allora per il @thm:svar-jacobi $\gamma$ non è minima per alcun $t > t_0$. Ora sia $\sigma \ne \gamma$ una geodetica di lunghezza $t_0$ da $p$ a $\gamma(t_0)$. Per $t > t_0$ si percorre $\sigma$ e poi $\gamma$ fino a $\gamma(t)$. Questa curva ha lunghezza $t$ e un angolo in $\gamma(t_0)$, poiché due geodetiche con velocità comune sono uguali. Per il @cor:rgeo-shortest-is-geodesic non è minima. Quindi $d(p, \gamma(t)) < t$.
:::

Quindi $c(\xi)$ è il primo istante in cui accade uno dei due eventi. È al più la distanza dal primo punto coniugato. Se $K \le 0$, può accadere solo il secondo evento (@prop:jac-nonpositive). La relazione è simmetrica: se $q$ è un punto di taglio di $p$, allora $p$ è un punto di taglio di $q$ (@exr:svar-cut-symmetric).

::: example ex:svar-cut-examples (Quattro luoghi di taglio)
*La sfera $S^n$, $n \ge 2$.* Qui $c = \pi$ e $\operatorname{Cut}(p) = \{-p\}$. Qui accadono tutti e due gli eventi.

*Il toro quadrato $\mathbb{R}^2/\mathbb{Z}^2$.* La distanza da $0$ è $d(0, [x]) = \min_{m \in \mathbb{Z}^2} |x - m|$. Quindi $\gamma_\xi$ è geodetica minima finché $t\xi$ non è più vicino a un altro punto del reticolo, cioè finché $t \max(|\xi_1|, |\xi_2|) \le \frac12$. Il luogo di taglio è l'immagine del bordo del quadrato $[-\frac12, \frac12]^2$, che è formato da due circonferenze con un punto in comune (@fig:svar-cut-torus). Il punto comune $(\frac12, \frac12)$ è l'estremo di quattro geodetiche minime, mentre ogni altro punto è l'estremo di due. Non ci sono punti coniugati.

*Lo spazio proiettivo complesso.* In $\mathbb{C}P^n$ le geodetiche dell'@eq:rgeo-cpn hanno $d([z], \gamma(t)) = \arccos|\cos t|$, che è uguale a $t$ esattamente per $t \le \frac{\pi}{2}$ (@ex:rgeo-cpn). Quindi $c = \frac{\pi}{2}$ in ogni direzione. Il luogo di taglio è l'insieme di tutti i $[w]$ con $\langle z, w \rangle_{\mathbb{C}} = 0$, che è un $\mathbb{C}P^{n-1}$. Una circonferenza di geodetiche minime, con le direzioni $e^{is} w$, porta a ognuno dei suoi punti $[w]$. I punti sono anche coniugati (@ex:jac-cpn).

*Il paraboloide della @sec:svar-sharp.* Il luogo di taglio del suo punto più basso è vuoto, poiché i meridiani sono minimi per tutti i tempi.
:::

::: figure fig:svar-cut-torus {fig=g8-svar-cut-torus width=0.95}
(a) La cella quadrata del toro attorno a $p = 0$. Il luogo di taglio è il bordo della cella, con i lati opposti incollati. Al punto $a$ arrivano due geodetiche minime, all'angolo $q$ ne arrivano quattro. (b) La distanza di taglio come funzione della direzione. Passa da $\frac12$ sugli assi a $\frac{1}{\sqrt2} = 0.707$ sulle diagonali.
:::

## Il dominio di taglio

::: lemma lem:svar-cut-continuous (La distanza di taglio è continua)
La funzione $c \colon S_p \to (0, \infty]$ è continua.
:::

::: proof
Sia $\xi_k \to \xi$. È sufficiente esaminare le sottosuccessioni per cui $c(\xi_k)$ ha un limite $T \in [0, \infty]$. Per il @thm:rgeo-locally-shortest $T \ge \operatorname{inj}(p) > 0$.

*$T \le c(\xi)$.* Per ogni $t < T$ finito si ha $d(p, \exp_p(t\xi_k)) = t$ per $k$ sufficientemente grande. Nel limite $d(p, \exp_p(t\xi)) = t$. Quindi $c(\xi) \ge t$.

*$T \ge c(\xi)$.* Supponi che $T < c(\xi)$, e sia $t_k = c(\xi_k) \to T$. Per il @thm:svar-cut-characterization si può passare a una sottosuccessione con una delle due proprietà. O tutte le derivate di $\exp_p$ in $t_k \xi_k$ non sono invertibili. Allora quella in $T\xi$ non è invertibile, e $c(\xi) \le T$ per il teorema. Oppure esistono $\zeta_k \ne \xi_k$ in $S_p$ con $\exp_p(t_k \zeta_k) = \exp_p(t_k \xi_k)$. Si può supporre che $\zeta_k \to \zeta$. Se $\zeta \ne \xi$, allora $\gamma_\zeta$ e $\gamma_\xi$ si incontrano dopo lunghezza $T$, e $c(\xi) \le T$. Se $\zeta = \xi$, allora $\exp_p$ non è iniettiva vicino a $T\xi$, quindi la sua derivata in quel punto non è invertibile, e di nuovo $c(\xi) \le T$. Ogni caso porta a una contraddizione.
:::

::: theorem thm:svar-cut-domain (Il dominio di taglio)
Sia $M$ completa e connessa, $p \in M$, e $\Omega_p = \{t\xi : \xi \in S_p, \; 0 \le t < c(\xi)\} \subseteq T_pM$.

1. $\Omega_p$ è aperto e stellato rispetto a $0$, e $\exp_p$ è un diffeomorfismo da $\Omega_p$ a $M \setminus \operatorname{Cut}(p)$. Quindi $M \setminus \operatorname{Cut}(p)$ è diffeomorfo a $\mathbb{R}^n$.
2. $\operatorname{Cut}(p)$ è chiuso e ha misura $0$.
3. $M$ è compatta se e solo se $c(\xi) < \infty$ per ogni $\xi$. Allora la chiusura $\bar\Omega_p$ è omeomorfa a una palla chiusa. L'applicazione $\exp_p$ manda $\bar\Omega_p$ su $M$ e il suo bordo su $\operatorname{Cut}(p)$.
:::

::: proof
1. Per il @lem:svar-cut-continuous $\Omega_p$ è aperto. Per definizione è stellato.

*Suriettiva.* Sia $q \in M$ e $r = d(p, q)$. Per il @thm:hori-hopf-rinow $q = \exp_p(r\xi)$ per qualche $\xi \in S_p$, e $r \le c(\xi)$. Se $r < c(\xi)$, allora $q \in \exp_p(\Omega_p)$. Se $r = c(\xi)$, allora $q \in \operatorname{Cut}(p)$.

*Iniettiva, e disgiunta dal luogo di taglio.* Sia $t\xi \in \Omega_p$ e sia $\exp_p(t\xi) = \exp_p(s\zeta)$ con $s \le c(\zeta)$. Tutte e due le geodetiche sono minime, quindi $s = t$. Se $t > 0$ e $\zeta \ne \xi$, allora $c(\xi) \le t$ per la parte 2 del @thm:svar-cut-characterization, e questo è falso. Quindi $s\zeta = t\xi$. In particolare $s < c(\zeta)$, e il punto non appartiene a $\operatorname{Cut}(p)$.

*Diffeomorfismo locale.* Per $0 < t < c(\xi)$ il punto $\gamma_\xi(t)$ non è coniugato a $p$, per lo stesso teorema. Quindi $d\exp_p$ è invertibile su $\Omega_p$. L'ultima affermazione è il @lem:rgeo-star-shaped.

2. Il complementare di $\operatorname{Cut}(p)$ è aperto per la parte 1. In coordinate polari di $T_pM$ l'insieme $\{c(\xi)\xi : c(\xi) < \infty\}$ è il grafico di una funzione continua su un sottoinsieme aperto di $S_p$, quindi ha misura $0$. L'applicazione liscia $\exp_p$ tra spazi della stessa dimensione la manda in un insieme di misura $0$.

3. Se $M$ è compatta, allora $c \le \operatorname{diam} M$. Viceversa, supponi che $c$ sia finita. È continua sulla compatta $S_p$, quindi ha un massimo $\rho$. Per la parte 1 la palla compatta di raggio $\rho$ è mandata su $M$. L'applicazione $t\xi \mapsto \frac{t}{c(\xi)} \xi$ è un omeomorfismo da $\bar\Omega_p = \{t\xi : t \le c(\xi)\}$ alla palla unitaria chiusa. Il resto segue dalla parte 1 e dalla definizione di $\operatorname{Cut}(p)$.
:::

Quindi una varietà compatta è una palla chiusa con punti della sua sfera di bordo incollati tra loro, e quest'incollaggio contiene tutta la topologia di $M$. Per il toro la palla è il quadrato. Poiché $\operatorname{Cut}(p)$ ha misura $0$, un integrale su $M$ è un integrale su $\Omega_p$ con la densità della @def:jac-density. Il teorema dà anche il raggio di iniettività: $\operatorname{inj}(p) = \min_\xi c(\xi) = d(p, \operatorname{Cut}(p))$ se $\operatorname{Cut}(p) \ne \emptyset$. Su una palla $B_\rho(0) \subseteq \Omega_p$ l'applicazione $\exp_p$ è un diffeomorfismo sulla sua immagine. Viceversa, se lo è su $B_\rho(0)$, allora $c \ge \rho$ per il @thm:rgeo-locally-shortest.

## Il punto di taglio più vicino

::: lemma lem:svar-klingenberg (Klingenberg)
Sia $q \in \operatorname{Cut}(p)$ con $d(p, q) = d(p, \operatorname{Cut}(p)) = \ell$, e supponi che $q$ non sia coniugato a $p$ lungo alcuna geodetica minima da $p$ a $q$. Allora esistono esattamente due geodetiche minime $\gamma_1, \gamma_2 \colon [0, \ell] \to M$ di velocità unitaria da $p$ a $q$, e $\gamma_1'(\ell) = -\gamma_2'(\ell)$.
:::

::: proof
*Idea: se due geodetiche minime non si incontrano frontalmente, si può spostare $q$ in modo che tutte e due diventino più corte. Allora si avrebbero due geodetiche verso un punto troppo vicino.*

Per il @thm:svar-cut-characterization ce ne sono almeno due. Siano $\gamma_i = \gamma_{\xi_i}$ due diverse, e supponi che $\gamma_1'(\ell) \ne -\gamma_2'(\ell)$. Sia $u = -\gamma_1'(\ell) - \gamma_2'(\ell) \in T_qM$. Allora $\langle u, \gamma_i'(\ell) \rangle = -1 - \langle \gamma_1'(\ell), \gamma_2'(\ell) \rangle < 0$ per $i = 1, 2$. Poiché $q$ non è coniugato lungo $\gamma_i$, l'applicazione $\exp_p$ è un diffeomorfismo da un intorno $U_i$ di $\ell\xi_i$ a un intorno di $q$. Prendi $U_1$ e $U_2$ disgiunti. Per $s \ge 0$ piccolo sia $q(s) = \exp_q(su)$, e sia $\sigma_i(s) \in U_i$ il vettore con $\exp_p \sigma_i(s) = q(s)$. Per il lemma di Gauss la derivata di $|\sigma_i(s)|$ in $s = 0$ è $\langle \sigma_i'(0), \xi_i \rangle = \langle u, \gamma_i'(\ell) \rangle < 0$. Quindi per $s > 0$ piccolo tutti e due i vettori $\sigma_1(s) \ne \sigma_2(s)$ sono più corti di $\ell$ e hanno la stessa immagine. Ma $\exp_p$ è iniettiva su $B_\ell(0) \subseteq \Omega_p$. Questa è una contraddizione. Quindi due geodetiche minime qualsiasi da $p$ a $q$ hanno velocità opposte in $q$, e sono solo due.
:::

Vai da $p$ a $q$ lungo $\gamma_1$ e torna lungo $\gamma_2$. Questo è un laccio geodetico di lunghezza $2\ell$ senza un angolo in $q$. In $p$ potrebbe avere un angolo. Non ce n'è se $\ell = \operatorname{inj}(M)$: allora $p \in \operatorname{Cut}(q)$ ha distanza $\ell \le \operatorname{inj}(q)$ da $q$, quindi è un punto di taglio più vicino di $q$, e il lemma si applica con $p$ e $q$ scambiati (@exr:jac-conjugate-symmetric). Supponi quindi che $\operatorname{inj}(p) = \operatorname{inj}(M)$, e sia $q$ un punto di taglio più vicino di $p$. Allora $q$ è coniugato a $p$ lungo una geodetica minima, oppure $p$ e $q$ sono punti antipodali di una geodetica chiusa di lunghezza $2\operatorname{inj}(M)$. Il Capitolo 9 usa questo fatto.

::: check chk:svar-cut
1. Che cosa sono $c(\xi)$ e $\operatorname{Cut}(p)$ in $\mathbb{R}^n$ e in $\mathbb{H}^n$?
2. Sul toro $\mathbb{R}^2/\mathbb{Z}^2$ sia $q = (\frac12, 0)$. Quali due geodetiche dà il @lem:svar-klingenberg, e quale laccio formano?
3. Perché il lemma di Klingenberg non si applica a $S^n$ e a $\mathbb{C}P^n$?
:::
