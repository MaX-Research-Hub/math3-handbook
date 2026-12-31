---
title: Prime conseguenze
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/04-hori-consequences.md
source_hash: "2a9fc956"
translator: agent
reviewed_by: ""
---

## Quali varietà sono complete

Una varietà compatta connessa è completa, quindi tra due punti qualsiasi esiste una geodetica minima. Molte varietà che non sono compatte sono comunque complete.

::: proposition prop:hori-homogeneous (Varietà omogenee)
Ogni varietà riemanniana omogenea $M$ è completa.
:::

::: proof
Sia $p \in M$. Esiste un $\varepsilon > 0$ tale che $\exp_p$ è definita su $B_{2\varepsilon}(0) \subset T_pM$. Un'isometria $\varphi$ con $\varphi(p) = q$ trasforma geodetiche in geodetiche, quindi $\exp_q$ è definita su $B_{2\varepsilon}(0) \subset T_qM$, con lo stesso $\varepsilon$ per ogni $q$. Quindi una geodetica di velocità unitaria definita in un istante $t$ è definita fino all'istante $t + \varepsilon$ e all'indietro fino a $t - \varepsilon$. Così il suo intervallo massimale non ha estremi finiti.
:::

Una metrica invariante a sinistra rende un gruppo di Lie omogeneo, quindi è completa.

::: proposition prop:hori-submanifold (Sottovarietà chiuse)
Sia $M$ una varietà riemanniana completa e sia $N \subseteq M$ una sottovarietà regolare che è un insieme chiuso. Allora $N$ con la metrica indotta è completa.
:::

::: proof
Una componente di $N$ è chiusa in $N$, quindi è chiusa in $M$. Quindi possiamo supporre $N$ e $M$ connesse. Una curva in $N$ è una curva in $M$ della stessa lunghezza, quindi $d_M \le d_N$ su $N$. Sia $(x_k)$ una successione di Cauchy rispetto a $d_N$. È di Cauchy anche rispetto a $d_M$, quindi ha un limite $x \in M$. Poiché $N$ è chiusa, $x \in N$. La topologia di $N$ è quella indotta da $M$, e $d_N$ la induce (@thm:tlie-distance-metrizes). Quindi $d_N(x_k, x) \to 0$. Per il @thm:hori-hopf-rinow $N$ è completa.
:::

Quindi un paraboloide in $\mathbb{R}^3$ è completo. Il viceversa non vale (@exr:hori-closed-subset).

Una curva $c \colon [0, \infty) \to M$ lascia ogni insieme compatto se per ogni compatto $K \subseteq M$ esiste un istante $T$ tale che $c(t) \notin K$ per $t \ge T$.

::: proposition prop:hori-divergent (Curve che lasciano ogni compatto)
Una varietà riemanniana connessa $M$ è completa esattamente quando ogni curva liscia a tratti $c \colon [0, \infty) \to M$ che lascia ogni insieme compatto ha lunghezza infinita.
:::

Una curva di lunghezza finita resta in una palla chiusa. Viceversa, una geodetica che si ferma lascia ogni insieme compatto e ha lunghezza finita. I dettagli sono nell'@exr:hori-divergent.

## Gruppi di Lie compatti

::: corollary cor:hori-group-exp (L'applicazione esponenziale di un gruppo compatto)
Sia $G$ un gruppo di Lie compatto e connesso. Allora $\exp \colon T_eG \to G$ è suriettiva: ogni elemento sta in un sottogruppo a un parametro.
:::

::: proof
Per la @prop:rmet-biinvariant $G$ ha una metrica biinvariante. Per la @prop:rgeo-lie-group le sue geodetiche per $e$ sono le curve $t \mapsto \exp(tX)$. Poiché $G$ è compatto, la metrica è completa. Per il @thm:hori-hopf-rinow ogni $g \in G$ appartiene a una geodetica per $e$, quindi $g = \exp(X)$ per un opportuno $X$.
:::

::: example ex:hori-sl2 (Il gruppo SL(2, R))
Ogni metrica invariante a sinistra su $SL(2, \mathbb{R})$ è completa per la @prop:hori-homogeneous. Quindi ogni elemento appartiene a una geodetica per l'elemento neutro $1$. Però l'applicazione esponenziale del gruppo non è suriettiva (@prop:lgp-sl2-not-onto). Sia
$$ g = \begin{pmatrix} -2 & 0 \\ 0 & -\frac12 \end{pmatrix} , $$
e supponi che $g = \exp(X)$. Allora $h = \exp(\frac12 X)$ è una matrice reale con $h^2 = g$. Commuta con $g$, e $g$ è diagonale con due autovalori distinti, quindi $h$ è diagonale. Il suo primo elemento diagonale $a$ soddisfa $a^2 = -2$, e questo è impossibile.

Quindi non esiste alcuna metrica invariante a sinistra per la quale tutte le geodetiche per $1$ siano sottogruppi a un parametro. In particolare il gruppo non ha una metrica biinvariante, come nell'@exr:rmet-sl2.
:::

## Un fattore che rende completa una metrica

Un fattore davanti alla metrica può spostare i punti mancanti all'infinito, come fa $1/y^2$ per il semipiano piatto nell'@ex:hori-powers. La @fig:hori-conformal lo mostra per il disco.

::: theorem thm:hori-nomizu-ozeki (Nomizu e Ozeki)
Sia $(M, g)$ una varietà riemanniana connessa.

1. Esiste una funzione liscia $f > 0$ su $M$ tale che $f^2 g$ sia completa.
2. Esiste una funzione liscia $f > 0$ su $M$ tale che la distanza di $f^2 g$ sia limitata.
:::

::: proof
Per una funzione continua $\kappa \ge 0$ su $M$ esiste una funzione liscia $f > \kappa$. Prendi una partizione dell'unità $(\psi_i)$ con supporti compatti (@thm:pou-partition-exists), costanti $c_i > \max_{\operatorname{supp} \psi_i} \kappa$ e $f = \sum_i c_i \psi_i$.

*Parte 1.* Se $g$ è completa, prendi $f = 1$. Supponi che $g$ non sia completa. Per $p \in M$ sia $\rho(p)$ l'estremo superiore di tutti gli $r > 0$ tali che $\bar{B}_r(p)$ sia compatta. È positiva, poiché le palle chiuse piccole sono compatte. È finita: altrimenti tutte le palle chiuse attorno a $p$ sono compatte, quindi ogni insieme chiuso e limitato è compatto e $g$ sarebbe completa.

La funzione $\rho$ soddisfa $|\rho(p) - \rho(q)| \le d(p, q)$. Infatti se $0 < r < \rho(p) - d(p, q)$, allora $\bar{B}_r(q)$ è un sottoinsieme chiuso di $\bar{B}_{r + d(p, q)}(p)$, che è compatto. Quindi $\rho(q) \ge \rho(p) - d(p, q)$. Quindi $\rho$ è continua, ma può avere angoli. Scegli una funzione liscia $f > 1/\rho$ e sia $d'$ la distanza di $g' = f^2 g$. Affermiamo che
$$ d'(p, q) < \tfrac13 \quad \Longrightarrow \quad d(p, q) < \tfrac12 \rho(p) . $$ {#eq:hori-third}
Sia $c$ una curva da $p$ con $g$-lunghezza $\ell = \frac12 \rho(p)$. Su $c$ si ha $\rho \le \rho(p) + \ell = \frac32 \rho(p)$, quindi $f > \frac{2}{3\rho(p)}$. Così la $g'$-lunghezza di $c$ è maggiore di $\frac{2}{3\rho(p)} \cdot \frac{\rho(p)}{2} = \frac13$. Una curva la cui $g$-lunghezza è maggiore di $\ell$ ha una parte come questa. Quindi una curva da $p$ a $q$ con $g'$-lunghezza minore di $\frac13$ ha $g$-lunghezza minore di $\frac12\rho(p)$. Questo dimostra l'@eq:hori-third.

Sia $(x_k)$ una successione di Cauchy rispetto a $d'$. Esiste un $m$ tale che $d'(x_m, x_k) < \frac13$ per ogni $k \ge m$. Per l'@eq:hori-third questi $x_k$ stanno nella palla chiusa per $g$ attorno a $x_m$ di raggio $\frac12\rho(x_m)$, che è compatta. Quindi una successione estratta converge e $(x_k)$ converge. Tutte e due le distanze inducono la topologia di $M$, quindi questo vale anche per $d'$. Per il @thm:hori-hopf-rinow $g'$ è completa.

*Parte 2.* Grazie alla parte 1 possiamo supporre che $g$ sia completa, poiché il prodotto di due fattori è un fattore. Fissa $p \in M$ e scegli una funzione liscia $h$ tale che $h(x) > d(p, x)$ per ogni $x$. Sia $f = e^{-h}$. Per $x \in M$ sia $\gamma \colon [0, r] \to M$ una geodetica $g$-minima di velocità unitaria da $p$ a $x$. Allora $d(p, \gamma(t)) = t$, quindi la lunghezza di $\gamma$ rispetto a $f^2 g$ è
$$ \int_0^r e^{-h(\gamma(t))} \, dt \le \int_0^r e^{-t} \, dt < 1 . $$ {#eq:hori-bounded}
Quindi due punti qualsiasi hanno distanza minore di $2$ rispetto a $f^2 g$.
:::

::: figure fig:hori-conformal {fig=g8-hori-conformal width=1.0}
Il disco unitario con due metriche. Sugli otto raggi dal centro un punto segna ogni lunghezza $1$. (a) La metrica del piano. Ogni raggio si ferma alla lunghezza $1$. La circonferenza ha raggio $\frac12$. (b) La metrica $4|dx|^2/(1 - |x|^2)^2$, con le circonferenze alle distanze $1$, $2$, $3$ e $4$ dal centro. Ogni raggio ha lunghezza infinita.
:::

::: example ex:hori-bounded (Una metrica limitata sul piano)
Su $\mathbb{R}^2$ sia $g = |dx|^2/(1 + |x|^2)^2$. Una semiretta da $0$ è una geodetica, a meno del parametro, di lunghezza $\int_0^\infty \frac{ds}{1 + s^2} = \frac{\pi}{2}$. Quindi tra due punti qualsiasi la distanza è minore di $\pi$ e $g$ non è completa. Per la @prop:tlie-round-metric, $4g$ è la metrica rotonda della sfera unitaria nella carta stereografica. Quindi $(\mathbb{R}^2, g)$ è la sfera di raggio $\frac12$ privata di un punto.
:::

::: check chk:hori-consequences
1. $\mathbb{R}^n \setminus \{0\}$ è omogenea con la metrica $|dx|^2/|x|^2$? È completa?
2. Sia $M$ compatta e $g$ una metrica su $M$. Quali metriche $f^2 g$ sono complete?
3. Quali sono $\rho$ e un fattore $f$ con $f > 1/\rho$ per il semipiano piatto $y > 0$?
:::
