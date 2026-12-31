---
title: Sfere, tori e numeri di Betti
source: content/G4-manifolds/10-de-rham/04-drc-spheres-tori.md
source_hash: "a6079f24"
translator: agent
reviewed_by: ""
---

Il Capitolo 9 ha mostrato che la forma d'area di $S^2$ è chiusa ma non esatta, poiché il suo integrale è $4\pi$. Quindi $H^2(S^2) \ne 0$. La successione di Mayer-Vietoris dà ora la risposta completa per ogni sfera, per induzione sulla dimensione.

## Le sfere

::: theorem thm:drc-spheres (Coomologia delle sfere) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
Sia $n \ge 1$. Allora $H^k(S^n) \cong \mathbb{R}$ per $k = 0$ e $k = n$, e $H^k(S^n) = 0$ per tutti gli altri $k$. La classe della forma di volume di $S^n$ genera $H^n(S^n)$.
:::

::: proof
Il caso $n = 1$ è la @prop:drc-circle. Sia $n \ge 2$ e supponi il risultato valido per $S^{n-1}$. Siano $U = S^n \setminus \{N\}$ e $V = S^n \setminus \{S\}$, la sfera privata del polo nord e la sfera privata del polo sud. Le proiezioni stereografiche sono diffeomorfismi di $U$ e $V$ su $\mathbb{R}^n$, e mandano $U \cap V$ su $\mathbb{R}^n \setminus \{0\}$. Quindi $U$ e $V$ hanno coomologia $\mathbb{R}$ in grado $0$ e $0$ in gradi superiori (@thm:drc-poincare-lemma), e $H^k(U \cap V) \cong H^k(S^{n-1})$ per l'@eq:drc-punctured.
1. Per $k \ge 1$, la parte $H^k(U) \oplus H^k(V) \to H^k(U \cap V) \to H^{k+1}(S^n) \to H^{k+1}(U) \oplus H^{k+1}(V)$ dell'@eq:drc-mayer-vietoris ha $0$ ai due estremi. Quindi $\delta \colon H^k(S^{n-1}) \cong H^{k+1}(S^n)$. Per l'ipotesi induttiva si ottiene $H^n(S^n) \cong \mathbb{R}$ e $H^{k+1}(S^n) = 0$ per $1 \le k \le n - 2$.
2. In grado $0$ la successione è $0 \to H^0(S^n) \to \mathbb{R}^2 \to H^0(U \cap V) \to H^1(S^n) \to 0$. Qui $U \cap V$ è connesso e $H^0(U \cap V) \cong \mathbb{R}$. L'applicazione $\beta^*(a, b) = b - a$ è suriettiva, quindi $H^1(S^n) = 0$ e $H^0(S^n) \cong \mathbb{R}$.
3. In gradi superiori a $n$ tutti i gruppi sono $0$. La forma di volume ha integrale positivo, quindi non è esatta (@prop:stk-exact-zero), e la sua classe genera la retta $H^n(S^n)$.
:::

La @fig:drc-staircase disegna il caso $n = 2$. Ne seguono subito due conseguenze. Prima, $H^{n-1}(\mathbb{R}^n \setminus \{0\}) \cong \mathbb{R}$ per $n \ge 2$, per l'@eq:drc-punctured. Seconda, se $m \ne n$, le sfere $S^m$ e $S^n$ non sono omotopicamente equivalenti, poiché i loro gruppi di de Rham differiscono. Per l'@eq:drc-punctured, lo stesso vale per $\mathbb{R}^m \setminus \{0\}$ e $\mathbb{R}^n \setminus \{0\}$. La derivata di un diffeomorfismo mostra già che $\mathbb{R}^m$ e $\mathbb{R}^n$ non sono diffeomorfi, ma l'equivalenza omotopica è una relazione più debole.

## Il toro

Il toro $T^2 = S^1 \times S^1$ ha le coordinate angolari $\theta$ e $\varphi$, definite a meno di multipli di $2\pi$. Le forme $d\theta$ e $d\varphi$ sono $1$-forme chiuse su $T^2$, e $d\theta \wedge d\varphi$ è una $2$-forma. Sia $a$ il laccio $t \mapsto (t, 0)$ e $b$ il laccio $t \mapsto (0, t)$ per $t \in [0, 2\pi]$, i due lacci della @fig:drc-opening.

::: proposition prop:drc-torus (Il toro) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$H^0(T^2) \cong \mathbb{R}$. $H^1(T^2) \cong \mathbb{R}^2$, con base $[d\theta], [d\varphi]$, e la classe di una $1$-forma chiusa $\omega$ è $\frac{1}{2\pi} \big( \int_a \omega \big) [d\theta] + \frac{1}{2\pi} \big( \int_b \omega \big) [d\varphi]$. $H^2(T^2) \cong \mathbb{R}$, generato da $[d\theta \wedge d\varphi]$.
:::

::: proof
1. Il toro è connesso. Sia $\omega$ una $1$-forma chiusa e sia $\omega' = \omega - \frac{1}{2\pi} (\int_a \omega) d\theta - \frac{1}{2\pi} (\int_b \omega) d\varphi$. Allora $\omega'$ è chiusa con $\int_a \omega' = \int_b \omega' = 0$. Sia $P \colon \mathbb{R}^2 \to T^2$ il rivestimento $P(s, t) = (s, t)$ negli angoli. Per il @thm:drc-poincare-lemma, $P^*\omega' = df$ per una funzione $f$ su $\mathbb{R}^2$, con $f(s, t) = \int_\gamma \omega'$ lungo un cammino $\gamma$ da $(0, 0)$ a $(s, t)$ per l'@eq:drc-ray-primitive.
2. La funzione $g(s, t) = f(s + 2\pi, t) - f(s, t)$ ha $dg = 0$, quindi è costante. Il suo valore in $(0, 0)$ è $\int_a \omega' = 0$. Allo stesso modo $f(s, t + 2\pi) = f(s, t)$. Quindi $f$ è il pullback di una funzione $\bar{f}$ su $T^2$, e $P^*(d\bar{f}) = P^*\omega'$. Poiché $P$ è un diffeomorfismo locale, $d\bar{f} = \omega'$. Questo dimostra la formula per $[\omega]$, quindi $[d\theta]$ e $[d\varphi]$ generano $H^1(T^2)$.
3. Sono indipendenti, poiché $\int_a d\theta = 2\pi$, $\int_b d\theta = 0$, $\int_a d\varphi = 0$, $\int_b d\varphi = 2\pi$, e l'integrale di una forma chiusa lungo un laccio dipende solo dalla sua classe.
4. Per $H^2$, taglia il toro lungo le circonferenze $\theta = 0$ e $\theta = \pi$. Sia $U$ il toro privato della prima circonferenza e $V$ il toro privato della seconda. Ognuno è un cilindro $(\text{intervallo}) \times S^1$, omotopicamente equivalente a $S^1$, e $U \cap V$ è composto da due cilindri di questo tipo. La parte finale dell'@eq:drc-mayer-vietoris è $H^1(U) \oplus H^1(V) \to H^1(U \cap V) \to H^2(T^2) \to 0$, cioè $\mathbb{R}^2 \to \mathbb{R}^2 \to H^2(T^2) \to 0$. Ogni $H^1$ è generato dalla classe di $d\varphi$, e la prima applicazione è $(a, b) \mapsto (b - a, b - a)$, di rango $1$. Quindi $H^2(T^2) \cong \mathbb{R}$. La forma $d\theta \wedge d\varphi$ ha integrale $4\pi^2 \ne 0$, quindi la sua classe genera $H^2(T^2)$.
:::

La struttura ad anello dell'@eq:drc-wedge si vede già qui: $[d\theta] \wedge [d\varphi]$ genera $H^2(T^2)$, mentre $[d\theta] \wedge [d\theta] = 0$. L'@exr:drc-torus-mv calcola $H^1(T^2)$ dallo stesso ricoprimento.

Lo stesso schema vale per prodotti in generale. Se $M$ e $N$ hanno ricoprimenti buoni finiti (@def:drc-good-cover, definita nella @sec:drc-de-rham-theorem), allora la formula di Künneth
$$ H^k(M \times N) \cong \bigoplus_{i + j = k} H^i(M) \otimes H^j(N) $$ {#eq:drc-kunneth}
è valida, con $[\omega] \otimes [\eta] \mapsto [\pi_M^*\omega \wedge \pi_N^*\eta]$. Qui non ne diamo la dimostrazione [@bott1982, Sezione 5]. Per il toro $T^n = (S^1)^n$ si ottiene $\dim H^k(T^n) = \binom{n}{k}$, con base data dalle classi $[d\theta^{i_1} \wedge \dots \wedge d\theta^{i_k}]$ per $i_1 < \dots < i_k$.

## Numeri di Betti

::: definition def:drc-betti-number (Numero di Betti) {lean="none: the definition uses de Rham cohomology, which Mathlib does not have"}
Sia $M$ una varietà. Se $H^k(M)$ ha dimensione finita, il **numero di Betti** è $b_k(M) = \dim H^k(M)$. Se tutti i numeri di Betti sono finiti, la **caratteristica di Eulero** di una varietà $M$ di dimensione $n$ è
$$ \chi(M) = \sum_{k=0}^n (-1)^k b_k(M) . $$ {#eq:drc-euler-characteristic}
:::

Finora: $b_0$ conta le componenti, $\chi(S^n) = 1 + (-1)^n$, e $\chi(T^2) = 1 - 2 + 1 = 0$. La superficie chiusa $\Sigma_g$ di genere $g$ è connessa e orientabile, e l'@ex:drc-genus calcola i suoi numeri di Betti.

::: example ex:drc-genus (La superficie di genere $g$)
Sia $S$ una superficie compatta, connessa e orientabile con $H^2(S) \cong \mathbb{R}$, sia $D$ un disco aperto in $S$ e sia $S^\circ$ la superficie $S$ privata di un disco chiuso più piccolo contenuto in $D$. Allora $S = S^\circ \cup D$, e $A = S^\circ \cap D$ è una corona circolare, con $H^1(A)$ generato da $[\sigma]$, $\sigma = d\theta / 2\pi$.

1. I tre insiemi sono connessi, quindi nell'@eq:drc-mayer-vietoris il primo $\delta$ è $0$. Poiché $H^1(D) = H^2(D) = H^2(A) = 0$, la successione prosegue con $0 \to H^1(S) \to H^1(S^\circ) \to H^1(A) \xrightarrow{\delta} H^2(S) \to H^2(S^\circ) \to 0$.
2. Per l'@eq:drc-connecting, $\delta[\sigma]$ è la classe di $d\rho \wedge \sigma$, con $\rho$ una funzione del raggio che passa da $0$ a $1$ attraverso $A$. Il suo integrale è $\pm 1$, quindi $\delta \ne 0$ (@prop:stk-exact-zero).
3. Quindi $\delta$ è un isomorfismo su $H^2(S)$. Così $H^1(S^\circ) \to H^1(A)$ è $0$, $H^1(S^\circ) \cong H^1(S)$ e $H^2(S^\circ) = 0$.

Ora sia $g \ge 1$. Incolla $U = \Sigma_{g-1}^\circ$ e $V = (T^2)^\circ$ lungo le loro corone circolari, in modo che $\Sigma_g = U \cup V$ e $U \cap V = A$. Ancora una volta il primo $\delta$ è $0$, e la successione è
$$ 0 \to H^1(\Sigma_g) \to H^1(U) \oplus H^1(V) \to H^1(A) \xrightarrow{\delta} H^2(\Sigma_g) \to H^2(U) \oplus H^2(V) . $$
Applica il passo 3 a $\Sigma_{g-1}$, con $H^2 \cong \mathbb{R}$ per induzione, e a $T^2$ (@prop:drc-torus). Allora la terza applicazione e l'ultimo gruppo sono $0$. Quindi $b_1(\Sigma_g) = b_1(\Sigma_{g-1}) + 2$ e $H^2(\Sigma_g) \cong \mathbb{R}$. L'induzione partendo da $\Sigma_0 = S^2$ (@thm:drc-spheres) dà $b_1(\Sigma_g) = 2g$, $b_2(\Sigma_g) = 1$ e $\chi(\Sigma_g) = 2 - 2g$.
:::

Questo è il valore di G3 (@def:ggb-euler-characteristic). La @sec:drc-link-g3 spiega perché le due definizioni coincidono. La @fig:drc-betti-table elenca i numeri di Betti calcolati in questo capitolo. Su una varietà compatta tutti i numeri di Betti sono finiti (@sec:drc-de-rham-theorem).

::: figure fig:drc-betti-table {fig=g4-drc-betti-table width=1.0}
I numeri di Betti $b_0, b_1, b_2, b_3$ di sei varietà compatte, rappresentati come barre, con la caratteristica di Eulero sotto ognuna: $S^1$, $S^2$, il toro $T^2$, la superficie $\Sigma_2$ di genere $2$, il piano proiettivo $\mathbb{R}P^2$ e $SO(3)$. Il gruppo $SO(3)$ è omeomorfo a $\mathbb{R}P^3$. Per quelle orientabili la fila di barre è simmetrica rispetto al centro, come dice la dualità di Poincaré. $\mathbb{R}P^2$ non è orientabile e la sua fila non è simmetrica.
:::

::: check chk:drc-spheres-tori
1. Usa il @thm:drc-spheres per determinare i gruppi di de Rham di $\mathbb{R}^3$ privato dell'origine e della palla chiusa privata del centro.
2. Calcola $\chi(T^3)$ e $\chi(S^2 \times S^2)$ dall'@eq:drc-kunneth.
3. Dimostra che $\omega = \cos\theta \, d\theta + 3 \, d\varphi$ su $T^2$ è chiusa, e scrivi la sua classe nella base $[d\theta], [d\varphi]$.
:::
