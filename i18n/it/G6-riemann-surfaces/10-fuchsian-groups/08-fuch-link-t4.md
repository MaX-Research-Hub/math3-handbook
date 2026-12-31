---
title: "Collegamento: forme modulari"
source: content/G6-riemann-surfaces/10-fuchsian-groups/08-fuch-link-t4.md
source_hash: "bc3fec23"
translator: agent
reviewed_by: ""
---

Questa sezione è per chi legge T4. Il resto del volume non la usa.

## Forme cuspidali di peso 2 come differenziali {#sec:fuch-link-t4-modular-forms link=T4}

T4 definisce le forme modulari e le forme cuspidali di peso $2$ per $\Gamma_0(N)$ (@def:bsdm-modular-form, @def:bsdm-cusp-form) e dice che $\dim S_2(\Gamma_0(N))$ è il genere di $X_0(N)$. Ora possiamo vedere perché.

Per $\gamma \in \Gamma_0(N)$ con la riga inferiore $(c, d)$ si ha $d(\gamma \tau) = (c \tau + d)^{-2} \, d\tau$. Quindi $f(\gamma \tau) = (c \tau + d)^2 f(\tau)$ vale per ogni $\gamma$ esattamente quando il differenziale $f(\tau) \, d\tau$ su $H$ è invariante per $\Gamma_0(N)$. Verifichiamo come si comporta nelle carte del @thm:fuch-quotient.

*Punti ellittici.* Sia $w$ una coordinata di disco in un punto di ordine $m$, e scrivi $f(\tau) \, d\tau = \varphi(w) \, dw$. L'invarianza per $w \mapsto \zeta w$, con $\zeta^m = 1$, dice che $\varphi(\zeta w) \zeta = \varphi(w)$. Quindi in $\varphi$ compaiono solo le potenze $w^{mk - 1}$ con $k \geq 1$. Nella carta $u = w^m$ si ha $w^{mk - 1} \, dw = \frac{1}{m} u^{k - 1} \, du$, e il differenziale è olomorfo.

*Cuspidi.* Sia $\sigma \infty$ una cuspide di larghezza $h$. La funzione $f_\sigma(\tau) = (c \tau + d)^{-2} f(\sigma \tau)$, con la riga inferiore $(c, d)$ di $\sigma$, ha periodo $h$. Quindi è una funzione $\tilde{f}(q)$ di $q = e^{2 \pi i \tau/h}$. Il pullback di $f(\tau) \, d\tau$ con $\sigma$ è
$$ f_\sigma(\tau) \, d\tau = \frac{h}{2 \pi i} \, \tilde{f}(q) \, \frac{dq}{q} . $$ {#eq:fuch-cusp-differential}
Per una forma modulare $\tilde{f}$ è limitata, quindi è olomorfa in $q = 0$. Il differenziale è allora olomorfo nella cuspide oppure ha un polo semplice. È olomorfo esattamente quando $\tilde{f}(0) = 0$, che è la condizione per una forma cuspidale.

Viceversa, il pullback di un differenziale olomorfo su $X_0(N)$ è un certo $f(\tau) \, d\tau$ su $H$ con queste proprietà. Quindi $f \mapsto f(\tau) \, d\tau$ è un isomorfismo da $S_2(\Gamma_0(N))$ a $\Omega(X_0(N))$, e
$$ \dim S_2(\Gamma_0(N)) = g(X_0(N)) . $$ {#eq:fuch-cusp-forms-genus}
Una forma modulare che non è cuspidale dà un differenziale con poli semplici in alcune cuspidi, i cui residui hanno somma $0$.

Per la @prop:fuch-x011 lo spazio per $N = 11$ ha dimensione $1$, e per il programma è $0$ per $N \leq 10$. Questo dimostra l'@eq:bsdm-small-levels, che T4 cita. La forma $f_{11}$ della @prop:bsdm-level-11 genera lo spazio. Il grado del divisore di $f_{11}(\tau) \, d\tau$ è $2g - 2 = 0$, quindi $f_{11}$ non ha zeri in $H$. Il prodotto @eq:bsdm-f11 mostra la stessa cosa.
