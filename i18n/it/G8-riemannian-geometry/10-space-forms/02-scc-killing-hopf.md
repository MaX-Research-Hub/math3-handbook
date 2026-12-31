---
title: Il teorema di Killing e Hopf
source: content/G8-riemannian-geometry/10-space-forms/02-scc-killing-hopf.md
source_hash: "4423c744"
translator: agent
reviewed_by: ""
---

Fissa $n \ge 2$ e $k \in \mathbb{R}$. Lo *spazio modello* $M_k^n$ è la sfera di raggio $1/\sqrt{k}$ in $\mathbb{R}^{n+1}$ per $k > 0$, lo spazio $\mathbb{R}^n$ per $k = 0$, e $\mathbb{H}^n$ con la sua metrica moltiplicata per $1/|k|$ per $k < 0$. È completo e semplicemente connesso, e ha curvatura costante $k$. Poni $D_k = \pi/\sqrt{k}$ per $k > 0$ e $D_k = \infty$ per $k \le 0$. Per ogni $p$ l'applicazione $\exp_p$ è un diffeomorfismo dalla palla di raggio $D_k$ in $T_pM_k^n$ su $M_k^n$, oppure su $M_k^n$ privato del punto $-p$ per $k > 0$.

::: definition def:scc-space-form (Forma spaziale)
Una **forma spaziale** è una varietà riemanniana completa, connessa, di dimensione $n \ge 2$ a curvatura sezionale costante.
:::

In dimensione $1$ non c'è curvatura. Una varietà completa e connessa di dimensione $1$ è una retta o una circonferenza, e $\mathbb{R}$ la riveste con un'isometria locale.

Se un gruppo $\Gamma$ di isometrie di $M_k^n$ ha un'azione di rivestimento, allora $M_k^n/\Gamma$ è una forma spaziale (@prop:rmet-covering-metric, @thm:hori-covering). Il **teorema di Killing-Hopf** afferma che non ce ne sono altri.

::: theorem thm:scc-killing-hopf (Killing, Hopf)
Sia $M$ una forma spaziale di dimensione $n$ e curvatura $k$.

1. Esiste un'isometria locale $F \colon M_k^n \to M$. È il rivestimento universale di $M$. Il suo gruppo delle trasformazioni di rivestimento $\Gamma \cong \pi_1(M)$ è costituito da isometrie, e $M$ è isometrica a $M_k^n/\Gamma$.
2. Siano $\Gamma$ e $\Gamma'$ gruppi di isometrie di $M_k^n$ con azioni di rivestimento. Allora $M_k^n/\Gamma$ e $M_k^n/\Gamma'$ sono isometrici se e solo se $\psi \Gamma \psi^{-1} = \Gamma'$ per una qualche isometria $\psi$ di $M_k^n$.
:::

*Idea per la parte 1:* dai a una palla in $T_pM$ il pullback della metrica con $\exp_p$. Questa palla è una copia del modello. Per $k > 0$ manca un punto, e un secondo centro riempie il buco.

::: proof
*Parte 1. Un'isometria locale da un centro.* Sia $p \in M$ e sia $B \subseteq T_pM$ la palla aperta di raggio $D_k$ centrata in $0$. Per la @prop:jac-constant un campo di Jacobi lungo una geodetica da $p$ che si annulla in $0$ ed è ortogonale alla geodetica è $\mathrm{sn}_k(t)E(t)$. Non ha zeri per $0 < t < D_k$. Quindi $\exp_p$ è un diffeomorfismo locale su $B$ (@thm:jac-conjugate-critical), e $h = \exp_p^* g$ è una metrica su $B$ a curvatura costante $k$. I raggi $t \mapsto tv$ sono geodetiche di $h$, perché $\exp_p \colon (B, h) \to M$ è un'isometria locale. Quindi l'applicazione esponenziale di $h$ in $0$ è l'identità di $B$.

Sia $\bar{p} \in M_k^n$ e sia $L \colon T_pM \to T_{\bar{p}}M_k^n$ un'isometria lineare. Per ogni $\rho < D_k$ le applicazioni esponenziali di $(B, h)$ in $0$ e di $M_k^n$ in $\bar{p}$ sono diffeomorfismi sulle palle di raggio $\rho$. Per il @thm:jac-local-isometry esiste esattamente un'isometria fra queste palle che manda $0$ in $\bar{p}$ con derivata $L$. Per l'unicità queste isometrie si incollano per tutti i $\rho < D_k$. Il risultato è un'isometria $\varphi$ da $(B, h)$ su $M_k^n$ per $k \le 0$, e su $M_k^n \setminus \{-\bar{p}\}$ per $k > 0$. Allora $F = \exp_p \circ \varphi^{-1}$ è un'isometria locale in $M$, con $F(\bar{p}) = p$ e $dF_{\bar{p}} = L^{-1}$.

*Il punto mancante.* Sia $k > 0$ e scegli $\bar{q} \in M_k^n$ con $\bar{q} \ne \pm\bar{p}$. La costruzione con il centro $\bar{q}$ dà un'isometria locale $F' \colon M_k^n \setminus \{-\bar{q}\} \to M$ con $F'(\bar{q}) = F(\bar{q})$ e $dF'_{\bar{q}} = dF_{\bar{q}}$. Una sfera di dimensione $n \ge 2$ privata di due punti è connessa. Quindi $F = F'$ su $M_k^n \setminus \{-\bar{p}, -\bar{q}\}$ per il @thm:rgeo-isometry-rigidity. Insieme definiscono un'isometria locale su tutta la sfera, che chiamiamo di nuovo $F$.

*Il quoziente.* Poiché $M_k^n$ è completa e $M$ è connessa, $F$ è un rivestimento di $M$ (@thm:hori-covering). $M_k^n$ è semplicemente connessa, quindi questo è il rivestimento universale, e il suo gruppo delle trasformazioni di rivestimento $\Gamma$ è isomorfo a $\pi_1(M)$ ed è transitivo su ogni fibra (@thm:covr-deck-group). Per la @prop:rmet-covering-metric gli elementi di $\Gamma$ sono isometrie. I fogli sopra un insieme aperto connesso uniformemente rivestito sono permutati senza fogli fissi, quindi $\Gamma$ ha un'azione di rivestimento. L'applicazione $M_k^n/\Gamma \to M$ è biiettiva ed è un'isometria locale, quindi è un'isometria.

*Parte 2.* Siano $q$ e $q'$ le due applicazioni quoziente. Se $\psi\Gamma\psi^{-1} = \Gamma'$, allora $\psi$ manda le orbite di $\Gamma$ nelle orbite di $\Gamma'$. Quindi dà un'isometria locale biiettiva tra i quozienti. Viceversa, sia $f \colon M_k^n/\Gamma \to M_k^n/\Gamma'$ un'isometria. Per il @cor:covr-simply-connected-lift l'applicazione $f \circ q$ si solleva a un'applicazione $\psi \colon M_k^n \to M_k^n$ con $q' \circ \psi = f \circ q$. È un'isometria locale, quindi per il @thm:hori-covering è un rivestimento, ed è biiettiva perché $M_k^n$ è semplicemente connessa. Per $\gamma \in \Gamma$
$$ q' \circ \psi\gamma\psi^{-1} = f \circ q \circ \gamma\psi^{-1} = f \circ q \circ \psi^{-1} = q' . $$
Quindi $\psi\gamma\psi^{-1}$ è una trasformazione di rivestimento di $q'$, cioè un elemento di $\Gamma'$. Allo stesso modo $\psi^{-1}\Gamma'\psi \subseteq \Gamma$.
:::

Quindi la geometria di una forma spaziale sta nel suo gruppo. Per $k > 0$ la varietà $M$ è compatta e $\Gamma$ è finito. Per $k \le 0$ il modello ha $K \le 0$, quindi per il @cor:chad-torsion-free ogni elemento di $\Gamma$ diverso da $1$ ha ordine infinito.

::: pitfall pit:scc-conjugate (Un isomorfismo di gruppi non basta)
Due forme spaziali con lo stesso $k$, la stessa dimensione e gruppi isomorfi possono non essere isometriche. I gruppi devono essere coniugati nel gruppo di *tutte* le isometrie di $M_k^n$. I tori del reticolo quadrato e del reticolo esagonale hanno tutti e due il gruppo $\mathbb{Z}^2$. La Sezione 10.5 mostra spazi lenticolari con questa proprietà.
:::

::: check chk:scc-killing-hopf
1. Dove la dimostrazione usa che $M$ è completa? Trova una varietà con $K = 0$ che non è un quoziente di $\mathbb{R}^2$.
2. Perché la dimostrazione per $k > 0$ ha bisogno di un secondo centro?
3. Quali forme spaziali con $k > 0$ sono semplicemente connesse?
:::
