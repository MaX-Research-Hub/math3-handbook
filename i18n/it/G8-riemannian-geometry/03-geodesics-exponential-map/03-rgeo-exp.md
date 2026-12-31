---
title: L'applicazione esponenziale
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/03-rgeo-exp.md
source_hash: "278c0426"
translator: agent
reviewed_by: ""
---

Fissa un punto $p$ e lancia tutte le geodetiche da $p$, ognuna per il tempo $1$. Un vettore iniziale più lungo arriva più lontano. Questo dà un'applicazione dallo spazio tangente alla varietà.

::: definition def:rgeo-exp (Applicazione esponenziale)
Sia $\mathcal{E} \subseteq TM$ l'insieme di tutti i $v$ tali che $1 \in I_v$. L'**applicazione esponenziale riemanniana** è
$$ \exp \colon \mathcal{E} \to M, \qquad \exp(v) = \gamma_v(1) . $$ {#eq:rgeo-exp}
La sua restrizione a $\mathcal{E}_p = \mathcal{E} \cap T_pM$ si scrive $\exp_p$.
:::

Per il @thm:rgeo-geodesic-flow l'insieme $\mathcal{E}$ è aperto in $TM$ ed $\exp$ è liscia. Per la parte 3 del teorema $\exp_p(tv) = \gamma_v(t)$. Quindi $\exp_p$ manda la semiretta per $v$ sulla geodetica con velocità $v$, e $\mathcal{E}_p$ è stellato: con $v$ contiene $tv$ per $0 \le t \le 1$. Su $S^n$ l'@eq:rgeo-models dà
$$ \exp_p(v) = \cos |v| \, p + \frac{\sin |v|}{|v|} \, v \qquad (v \ne 0) . $$ {#eq:rgeo-exp-sphere}
L'applicazione avvolge il disco $|v| \le \pi$ attorno alla sfera e manda tutto il suo bordo in $-p$. La @fig:rgeo-exp mostra una superficie su cui le immagini delle semirette si allargano e si incurvano.

::: figure fig:rgeo-exp {fig=g8-rgeo-exp width=1.0}
L'applicazione esponenziale nel punto $p$ del grafico di $z = 1.2 \, e^{-(x^2 + y^2)}$ con $x = -1.6$, $y = 0$. (a) Il piano $T_pM$ con $24$ semirette di lunghezza $3.2$ e circonferenze di raggio $0.8$, $1.6$, $2.4$ e $3.2$. (b) Le immagini delle semirette e delle circonferenze, viste dall'alto. La circonferenza tratteggiata segna la gobba. La gobba piega le geodetiche che le passano vicino, e dietro la gobba alcune si incontrano.
:::

Se $\varphi \colon M \to N$ è un'isometria locale e $v \in \mathcal{E}_p$, allora $\varphi \circ \gamma_v$ è la geodetica con velocità $d\varphi_p v$. Quindi
$$ \varphi(\exp_p v) = \exp_{\varphi(p)}(d\varphi_p v) . $$ {#eq:rgeo-exp-isometry}

## Intorno ai vettori nulli

::: proposition prop:rgeo-exp-local (La derivata nello zero)
1. La derivata di $\exp_p$ in $0$ è l'identità di $T_pM$. Quindi $\exp_p$ manda una palla intorno a $0$ in modo diffeomorfo su un insieme aperto intorno a $p$.
2. L'applicazione $F \colon \mathcal{E} \to M \times M$, $F(v) = (\pi(v), \exp v)$ con la proiezione $\pi \colon TM \to M$, ha derivata invertibile in ogni vettore nullo.
:::

::: proof
Lo spazio vettoriale $T_pM$ è il proprio spazio tangente in $0$. La derivata di $\exp_p$ nella direzione $v$ è $\frac{d}{dt} \exp_p(tv)$ in $t = 0$, cioè $\gamma_v'(0) = v$. Il teorema della funzione inversa dà il resto della parte 1.

Per la parte 2, usa le coordinate $(x, y)$ di $TM$ dalla dimostrazione del @thm:rgeo-geodesic-flow. In un vettore nullo $\exp(x, y)$ ha derivata $1$ rispetto a $x$, poiché $\exp(x, 0) = x$, e derivata $1$ rispetto a $y$ per la parte 1. Quindi la matrice di $dF$ ha blocchi $1, 0$ nella prima riga e $1, 1$ nella seconda riga. Il suo determinante è $1$.
:::

Un insieme $U = \exp_p(B_r(0))$ è una palla normale di raggio $r$ intorno a $p$ se $\exp_p$ è un diffeomorfismo dalla palla aperta $B_r(0) \subset T_pM$ su $U$ e $U$ è aperto. La parte 1 dà una palla normale intorno a ogni punto. Serve qualcosa di più: un raggio che valga per tutti i punti vicini a $p$.

::: lemma lem:rgeo-uniformly-normal (Intorni normali uniformi)
Ogni intorno di $p \in M$ contiene un insieme aperto $W$ con $p \in W$ che ha la seguente proprietà per qualche $\varepsilon > 0$. Per ogni $q \in W$, l'insieme $\exp_q(B_\varepsilon(0))$ è una palla normale di raggio $\varepsilon$ intorno a $q$ e contiene $W$. Il vettore $v \in B_\varepsilon(0) \subset T_qM$ con $\exp_q(v) = q'$ dipende in modo liscio da $(q, q') \in W \times W$.
:::

::: proof
Per la @prop:rgeo-exp-local l'applicazione $F$ è un diffeomorfismo da un insieme aperto $\mathcal{V} \subseteq \mathcal{E}$ che contiene il vettore nullo di $T_pM$ su un intorno aperto di $(p, p)$. Vicino a $p$ la metrica è limitata inferiormente da una costante per il quadrato delle coordinate. Quindi per un aperto piccolo $U' \ni p$ e un $\varepsilon > 0$ piccolo, l'insieme $\mathcal{V}' = \{v \in TM : \pi(v) \in U', |v| < \varepsilon\}$ sta in $\mathcal{V}$. L'insieme $F(\mathcal{V}')$ è aperto e contiene $(p, p)$. Quindi contiene $W \times W$ per un aperto $W \ni p$ piccolo quanto si vuole.

Sia $q \in W$. Su $B_\varepsilon(0) \subset T_qM$ si ha $F = (q, \exp_q)$. Quindi $\exp_q$ è iniettiva lì. Anche la sua derivata è iniettiva, perché $dF$ è invertibile, e quindi è un isomorfismo. Quindi $\exp_q$ è un diffeomorfismo da $B_\varepsilon(0)$ su un insieme aperto. Per $q' \in W$ il punto $(q, q')$ sta in $F(\mathcal{V}')$, quindi $q' = \exp_q(v)$ per qualche $v \in B_\varepsilon(0)$. Questo $v$ è $F^{-1}(q, q')$ e $F^{-1}$ è liscia su $F(\mathcal{V}')$.
:::

## Coordinate normali

Scegli una base ortonormale $e_1, \dots, e_n$ di $T_pM$ e una palla normale $U$ intorno a $p$. Le **coordinate normali** in $p$ del punto $\exp_p(x^i e_i) \in U$ sono i numeri $(x^1, \dots, x^n)$. Un'altra base dà le stesse coordinate a meno di una matrice ortogonale.

::: proposition prop:rgeo-normal-coordinates (La metrica in coordinate normali)
In coordinate normali in $p$ valgono le seguenti proprietà.

1. Le geodetiche per $p$ sono le rette $t \mapsto (tv^1, \dots, tv^n)$, purché restino in $U$.
2. $g_{ij}(0) = \delta_{ij}$, $\ \Gamma^k_{ij}(0) = 0$ e $\ \partial_k g_{ij}(0) = 0$.
:::

::: proof
La parte 1 è $\gamma_v(t) = \exp_p(tv)$. Nel punto $p$ si ha $\partial_i = e_i$ per la @prop:rgeo-exp-local, quindi $g_{ij}(0) = \delta_{ij}$. Sostituisci la retta $x = tv$ nell'@eq:rgeo-geodesic. Poiché $\ddot{x} = 0$, questo dà $\Gamma^k_{ij}(tv) v^i v^j = 0$. In $t = 0$ vale per ogni $v \in \mathbb{R}^n$. I coefficienti sono simmetrici in $i$ e $j$, quindi tutti i $\Gamma^k_{ij}(0)$ sono $0$. Infine la connessione è metrica, quindi $\partial_k g_{ij} = \Gamma^l_{ki} g_{lj} + \Gamma^l_{kj} g_{il}$, che è $0$ in $0$.
:::

Quindi $g_{ij}(x) = \delta_{ij} + O(|x|^2)$. Ogni metrica assomiglia a quella euclidea fino al secondo ordine. In generale nessuna coordinata elimina le derivate seconde: esse contengono la curvatura, come mostra il Capitolo 4. I calcoli tensoriali in un punto diventano brevi in coordinate normali, poiché lì $\nabla$ è la derivata ordinaria.

Sulla sfera unitaria la metrica è $dr^2 + \sin^2 r \, d\theta^2$, con $r = |x|$. Un versore alla distanza $r$ ha lunghezza coordinata $1$ nella direzione radiale e $r/\sin r$ in direzione perpendicolare. La @fig:rgeo-normal lo mostra.

::: figure fig:rgeo-normal {fig=g8-rgeo-normal width=1.0}
Coordinate normali nel punto $p$ della sfera unitaria. (a) Le linee della griglia $x^1, x^2 = -1.2, -0.8, \dots, 1.2$ sulla sfera. (b) La stessa griglia nel piano, con i versori della metrica in nove punti, disegnati in scala $0.25$. In $p$ formano una circonferenza. Alla distanza $1.2$ formano un'ellisse con semiassi $1$ e $1.29$.
:::

## Le isometrie sono rigide

::: theorem thm:rgeo-isometry-rigidity (Rigidità delle isometrie)
Sia $M$ connessa e siano $\varphi, \psi \colon M \to N$ isometrie locali. Se $\varphi(p) = \psi(p)$ e $d\varphi_p = d\psi_p$ in un punto $p$, allora $\varphi = \psi$.
:::

::: proof
Sia $A$ l'insieme di tutti i $q \in M$ con $\varphi(q) = \psi(q)$ e $d\varphi_q = d\psi_q$. Contiene $p$ ed è chiuso perché $\varphi$, $\psi$ e le loro derivate sono continue. Sia $q \in A$ e sia $U$ una palla normale intorno a $q$. Per l'@eq:rgeo-exp-isometry le due applicazioni coincidono in ogni punto $\exp_q v$ di $U$. Quindi anche le loro derivate coincidono su $U$ e $U \subseteq A$. Quindi $A$ è aperto. Poiché $M$ è connessa, $A = M$.
:::

Quindi un'isometria di una $n$-varietà connessa è determinata da un punto e da una matrice ortogonale. Il risultato successivo descrive i punti fissi di un'isometria. Una sottovarietà regolare $S \subseteq M$ è una **sottovarietà totalmente geodetica** se ogni geodetica di $M$ con $\gamma(0) \in S$ e $\gamma'(0) \in T_{\gamma(0)}S$ resta in $S$ per $|t|$ piccolo.

Allora le geodetiche di $S$, con la metrica indotta, sono geodetiche di $M$. Infatti sia $\gamma$ una geodetica di questo tipo di $M$ che resta in $S$ per $|t|$ piccolo. Per la @prop:lcc-submanifold la sua derivata $D_t \gamma'$ in $S$ è la parte tangenziale di $0$. Quindi $\gamma$ è una geodetica di $S$ e per unicità è l'unica con questo dato iniziale.

::: proposition prop:rgeo-fixed-set (Punti fissi di un'isometria)
Sia $\varphi$ un'isometria di $M$ e sia $F$ una componente connessa dell'insieme dei suoi punti fissi. Allora $F$ è una sottovarietà regolare chiusa e totalmente geodetica, e $T_pF = \{v \in T_pM : d\varphi_p v = v\}$ per $p \in F$.
:::

::: proof
Sia $p$ un punto fisso, $V = \{v \in T_pM : d\varphi_p v = v\}$ e sia $U = \exp_p(B_r(0))$ una palla normale. Per $|v| < r$ si ha $\varphi(\exp_p v) = \exp_p(d\varphi_p v)$ e $|d\varphi_p v| = |v| < r$. Poiché $\exp_p$ è iniettiva su $B_r(0)$, il punto $\exp_p v$ è fisso esattamente se $v \in V$. Quindi in coordinate normali i punti fissi in $U$ formano un pezzo del sottospazio lineare $V$.

Quindi l'insieme dei punti fissi è, vicino a ognuno dei suoi punti $p$, una sottovarietà regolare con spazio tangente $V$ in $p$. Le sue componenti sono aperte in esso e la dimensione è costante su ogni componente. Quindi ogni componente $F$ è una sottovarietà regolare. È chiusa nell'insieme di tutti i punti fissi, che è chiuso in $M$. Se $v \in T_pF = V$, allora $\varphi \circ \gamma_v$ e $\gamma_v$ hanno lo stesso dato iniziale e sono uguali. Quindi $\gamma_v$ è formata da punti fissi e resta nella componente $F$ per tutti i tempi in $I_v$.
:::

Componenti diverse possono avere dimensioni diverse e $F$ può essere un punto. Nell'@exr:rgeo-point-symmetry le componenti sono un punto e un $\mathbb{CP}^{n-1}$ in $\mathbb{CP}^n$.

Per esempio, un sottospazio lineare di $\mathbb{R}^{n+1}$ di dimensione $k + 1$ taglia $S^n$ in una $S^k$ totalmente geodetica. Questo è l'insieme dei punti fissi della riflessione che è $1$ sul sottospazio e $-1$ sul suo complementare.

::: check chk:rgeo-exp
1. Dove la derivata di $\exp_p$ su $S^2$ non è invertibile, per $|v| \le \pi$?
2. Sia $\varphi$ un'isometria di una $M$ connessa con $\varphi(p) = p$ e $d\varphi_p = -1$. Dimostra che $\varphi \circ \varphi = 1$.
3. Un parallelo di $S^2$, non l'equatore, può essere una componente dei punti fissi di un'isometria?
:::
