---
title: Esercizi
source: content/N10-dynamical-systems/09-horseshoe/exercises.md
source_hash: "d8653a06"
translator: agent
reviewed_by: ""
---

::: exercise exr:hors-itinerary {level=1}
Sia $p = (0.1, 0.8)$ e sia $f$ l'applicazione del ferro di cavallo della @def:hors-horseshoe.

1. Calcola $f(p)$, $f^2(p)$, $f^3(p)$ e $f^{-1}(p)$, e dimostra che $f^{-1}(p)$ non ha controimmagine in $S$.
2. Quale delle quattro caselle della @fig:hors-opening contiene $p$? Dai i simboli $s_{-1}$, $s_0$, $s_1$, $s_2$ e $s_3$ delle strisce che $f^k(p)$ visita.
3. Dimostra che l'orbita in avanti di $p$ resta per sempre in $S$, e che $f^k(p)$ si avvicina all'orbita di periodo $2$ per $(\frac{3}{10}, \frac{9}{10})$.
:::

::: exercise exr:hors-henon-inverse {level=1}
1. Verifica con le due composizioni che $H^{-1}$ dell'@eq:hors-henon è l'inversa di $H$.
2. Verifica che $L \circ H = F \circ L$ per $L(x, y) = (ax, ay/b)$ e per $F$ dell'@eq:hors-henon-f, e che $L \circ H^{-1} = F^{-1} \circ L$.
3. Per $a = 1.4$ e $b = 0.3$, calcola $H(0, 0)$, $H^2(0, 0)$ e $H^{-1}(0, 0)$.
:::

::: exercise exr:hors-henon-fixed {level=1}
1. Dimostra che i punti fissi di $H$ sono i punti $(x, bx)$ con $a x^2 + (1 - b) x - 1 = 0$, e che per $a \ne 0$ esistono se e solo se $4a \ge -(1 - b)^2$.
2. Calcolali per $a = 1.4$ e $b = 0.3$, e confronta con l'@ex:hgr-henon.
3. Dimostra che i punti fissi di $F$ sono i punti $(u, u)$ con $u^2 + (1 - b) u - a = 0$, e calcolali per $a = 5$ e $b = 0.3$.
:::

::: exercise exr:hors-period-two {level=2}
1. Trova i punti del ferro di cavallo con $f^2(p) = p$, e i loro codici.
2. Quanti punti hanno $f^4(p) = p$, quanti di questi hanno periodo minimo $4$, e quante orbite formano?
3. Trova il punto con il codice che ripete $0001$, col metodo dell'@ex:hors-period-three.
:::

::: exercise exr:hors-linear-dimension {level=2}
Modifica il ferro di cavallo in modo che dilati del fattore $4$ e contragga del fattore $5$: $V_0 = [0, \frac14] \times [0, 1]$, $V_1 = [\frac34, 1] \times [0, 1]$, e $f(x, y) = (4x, \frac15 y)$ su $V_0$ e $(4 - 4x, 1 - \frac15 y)$ su $V_1$.

1. Dimostra che $\Lambda = C' \times C''$, dove $C'$ è l'insieme di Cantor costruito tenendo i quarti esterni e $C''$ quello costruito tenendo i quinti esterni.
2. Un insieme di Cantor costruito da $2$ copie di se stesso ridotte del fattore $r$ ha dimensione di similitudine $\log 2 / \log(1/r)$. Calcolala per $C'$ e $C''$, e la loro somma.
3. Dimostra che $f$ su $\Lambda$ è ancora coniugata allo shift a due lati.
:::

::: exercise exr:hors-cat-cones {level=2}
Sia $A$ la matrice dell'applicazione del gatto, e $F_k$ i numeri di Fibonacci, $F_0 = 0$, $F_1 = 1$.

1. Dimostra che $A^n$ ha righe $(F_{2n+1}, F_{2n})$ e $(F_{2n}, F_{2n-1})$, e che le pendenze dei lati di $A^n C$, per il quadrante $C$, tendono a $S = (\sqrt5 - 1)/2$.
2. Con la norma $\lvert v_1 \rvert + \lvert v_2 \rvert$, dimostra che $\lVert A v \rVert \ge 2 \lVert v \rVert$ per $v$ nel quadrante $\{ v_1, v_2 \ge 0 \}$, e che $A^{-1}$ manda il quadrante $\{ v_1 \ge 0 \ge v_2 \}$ in se stesso con $\lVert A^{-1} v \rVert \ge 2 \lVert v \rVert$.
3. Spiega come la parte 2 dia per l'applicazione del gatto un criterio con coni invarianti come quello della @prop:hors-cones.
:::

::: exercise exr:hors-jacobian {level=2}
1. Dimostra che $\det DH(x, y) = -b$ in ogni punto, e che anche $\det DF = -b$.
2. Calcola l'area del quadrilatero $Q$ di Hénon della @fig:hors-henon-attractor con la formula di Gauss (o dell'allacciatura), e l'area di $H^5(Q)$.
3. Spiega perché $H$ inverte l'orientamento per $b > 0$, seguendo gli angoli di un quadratino.
:::

::: exercise exr:hors-henon-period-two {level=2}
1. Dimostra che $F$ ha un'orbita di periodo minimo $2$ se e solo se $4a > 3(1 - b)^2$, e che allora $u_0 + u_1 = 1 - b$ e $u_0 u_1 = (1 - b)^2 - a$.
2. Calcola l'orbita per $a = 5$ e $b = 0.3$, e confronta con il risultato dell'@alg:hors-periodic nella Sezione 9.5.
3. Calcola l'orbita di periodo $2$ di $H$ per $a = 1.4$ e $b = 0.3$, e verifica che ha davvero periodo $2$.
:::

::: exercise exr:hors-henon-expansive {level=2}
1. Sia $a$ che soddisfa l'@eq:hors-threshold. Dimostra che $F$ su $\Lambda_F$ è espansiva con ogni costante $c < 2m$ nella norma del massimo.
2. Calcola $2m$ per $a = 5$, $b = 0.3$, e per $a = 10$, $b = 0.3$.
3. Perché non è possibile una costante maggiore di $2R$?
:::

::: exercise exr:hors-model {level=2}
Prendi il modello della Sezione 9.6 con $\kappa = 2$, $\delta = 0.2$ e $N = 1$.

1. Trova il più piccolo $n$, poi $M$, $D_0$, $D_1$, $F(D_0)$ e $F(D_1)$.
2. Trova il punto fisso di $F$ in $D_1$ e la sua orbita rispetto a $f$. Qual è il suo periodo?
3. Trova il punto di periodo $2$ di $F$ la cui orbita visita $D_0$ e $D_1$.
:::

::: exercise exr:hors-compute {level=2 compute=true}
Usa le funzioni `Orbit`, `Periodic` e `Boxes` del pacchetto `horseshoe` (@alg:hors-periodic, @alg:hors-henon), con $a = 5$ e $b = 0.3$.

1. Calcola le orbite con i codici $0011$, $0111$ e $0001$, e i loro residui.
2. Conta i punti con $F^n(z) = z$ per $n \le 12$, e confronta con $2^n$. Ripeti per $b = -0.3$ e $n \le 4$.
3. Esegui `Boxes` con la tolleranza $0.01$ per $n = 1, 2, 3$, e conta i rettangoli e i codici distinti. Che cosa restituisce `Orbit` per $a = 4$?
:::

::: exercise exr:hors-lean {level=2 lean=true}
In Lean, definisci le due applicazioni dell'@eq:hors-henon come funzioni `ℝ × ℝ → ℝ × ℝ` con parametri `a b : ℝ`. Dimostra che per `b ≠ 0` ciascuna è l'inversa sinistra e destra dell'altra. Separa la coppia con `Prod.mk.injEq`, e chiudi ogni coordinata con `field_simp` e `ring`.
:::

::: exercise exr:hors-two-branches {level=3}
Sia $I = [c, d]$, e siano $I_0, I_1 \subset I$ intervalli chiusi disgiunti, con applicazioni affini $g_i$ di $I_i$ su $I$ di pendenza di modulo almeno $\kappa > 1$.

1. Dimostra che l'insieme $K$ dei punti di $I$ le cui orbite rispetto a $g = g_0 \cup g_1$ restano in $I_0 \cup I_1$ è compatto e non ha punti interni.
2. Dimostra l'analogo del @lem:hors-tent-itinerary: l'itinerario è un omeomorfismo da $K$ su $\Sigma_2$.
3. Spiega come questo completi la dimostrazione del @thm:hors-smale-birkhoff nel modello.
:::

::: exercise exr:hors-cones {level=3}
Completa la dimostrazione della @prop:hors-cones: costruisci $E^s_p \subset C^s$ dalla condizione (S), dimostra che è una retta con $Df(p) E^s_p = E^s_{f(p)}$, e dimostra che $\lVert Df^n(p) v \rVert \le \mu^{-n} \lVert v \rVert$ per $v \in E^s_p$.
:::

::: exercise exr:hors-henon-bound {level=3}
Sia $a$ che soddisfa l'@eq:hors-threshold, e siano $u$ e $u'$ le orbite in $\Lambda_F$ con codici $s$ e $s'$ che coincidono nelle posizioni $\lvert k \rvert \le n$.

1. Dimostra che $e_k = \lvert u_k - u'_k \rvert$ soddisfa $e_k \le 2R$ per ogni $k$, e $e_k \le \theta \max(e_{k-1}, e_{k+1})$ per $\lvert k \rvert \le n$.
2. Deduci $e_k \le 2R \theta^{n + 1 - \lvert k \rvert}$ per $\lvert k \rvert \le n$, e che i punti $(u_0, u_{-1})$ e $(u'_0, u'_{-1})$ distano al più $2R\theta^n$.
3. Usa la parte 2 per dimostrare direttamente che l'inversa del codice $h$ del @thm:hors-henon è continua, e maggiora il diametro dell'insieme dei punti di $\Lambda_F$ i cui codici hanno simboli dati $s_{-n}, \ldots, s_{n-1}$.
:::

::: exercise exr:hors-hyperbolic-limit {level=3}
Con le ipotesi della @prop:hors-cones, dimostra che per ogni $v \in C^u$ con $v \ne 0$ le rette per $Df^n(f^{-n}(p)) v$ convergono a $E^u_p$ per $n \to \infty$, a tasso geometrico. Usa questo per dimostrare che $E^u_p$ dipende in modo continuo da $p$, senza la parte 2 del @thm:hors-hyperbolic.
:::

::: exercise exr:hors-smale-source {level=4 source=smale1965}
Leggi l'articolo di Smale sui diffeomorfismi con molti punti periodici. Confronta il suo ferro di cavallo con la @def:hors-horseshoe. Come ottiene la coniugazione a uno shift, e che cosa ne deduce sui punti periodici di un diffeomorfismo con un punto omoclinico trasversale?
:::

::: exercise exr:hors-henon-source {level=4 source=henon1976}
Leggi l'articolo di Hénon sull'applicazione che porta il suo nome. Confronta la sua applicazione con l'@eq:hors-henon e i parametri con quelli della @fig:hors-henon-attractor. Verifica con un breve programma che l'applicazione manda il suo quadrilatero in se stesso, e descrivi che cosa osservò quando ingrandì l'attrattore.
:::
