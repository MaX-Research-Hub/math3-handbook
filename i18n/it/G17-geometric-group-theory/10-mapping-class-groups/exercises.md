---
title: Esercizi
source: content/G17-geometric-group-theory/10-mapping-class-groups/exercises.md
source_hash: "f5be3266"
translator: agent
reviewed_by: ""
---

::: exercise exr:mcgs-slopes {level=1}
Calcola i numeri di intersezione geometrici sul toro per le pendenze $\frac12, \frac34$, per $\frac25, -\frac13$ e per $\frac58, \frac35$.
:::

::: exercise exr:mcgs-diagonal-twist {level=1}
Sia $c$ la curva di pendenza $\frac11$ sul toro. Calcola la matrice di $T_c$ con l'@eq:mcgs-transvection e poi con l'@eq:mcgs-conjugation da $c = T_a(b)$.
:::

::: exercise exr:mcgs-finite-order {level=1}
Quali delle matrici $\begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$, $\begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$ e $\begin{pmatrix} -1 & 1 \\ 0 & -1 \end{pmatrix}$ hanno ordine finito, e quale ordine?
:::

::: exercise exr:mcgs-regions {level=1}
Due curve strette su $S_2$ si incontrano $n \geq 1$ volte e tagliano la superficie in dischi. Quanti dischi ci sono? Dimostra che ogni disco ha un numero pari di lati, almeno $4$, e che $n \geq 3$. Per $n = 4$, quanti lati ci sono in tutto?
:::

::: exercise exr:mcgs-conjugation {level=2}
Sia $f \colon S \to S$ un omeomorfismo che inverte l'orientamento. Dimostra che $fT_af^{-1} = T_{f(a)}^{-1}$. Trova una riflessione del toro per la quale puoi verificare questo con le matrici.
:::

::: exercise exr:mcgs-conjugate-twists {level=2}
Sia $i(a, b) = 1$. Dimostra senza la @prop:mcgs-change che $T_a$ e $T_b$ sono coniugate. Deduci con il @lem:mcgs-connected che tutti i twist attorno a curve non separanti sono coniugati in $\operatorname{Mod}(S_g)$ per $g \geq 1$.
:::

::: exercise exr:mcgs-orders {level=2}
Dimostra che gli ordini finiti degli elementi di $\mathrm{SL}(2, \mathbb{Z})$ sono $1, 2, 3, 4$ e $6$. Scrivi un elemento di ogni ordine come prodotto di $T_a$ e $T_b$.
:::

::: exercise exr:mcgs-pants {level=2}
Un *paio di pantaloni* $R$ è un disco con due buchi. Dimostra che $\operatorname{Mod}(R) \cong \mathbb{Z}^3$, generato dai twist attorno alle tre circonferenze di bordo $d_0, d_1, d_2$. *Suggerimento:* puoi usare il fatto che un arco incorporato in $R$ da $d_0$ a $d_1$ è unico a meno di isotopie nelle quali i suoi estremi scorrono lungo le circonferenze.
:::

::: exercise exr:mcgs-free {level=3}
Siano $a, b$ curve con $n = i(a, b) \geq 2$. Dimostra con il ping-pong che $T_a$ e $T_b$ sono una base di un gruppo libero. *Suggerimento:* usa le classi di isotopia delle curve $c$ con $i(c, a) > i(c, b)$ e quelle con $i(c, a) < i(c, b)$.
:::

::: exercise exr:mcgs-centre {level=3}
Dimostra che il centro di $\operatorname{Mod}(S_g)$ è banale per $g \geq 3$. Usa un insieme di curve disgiunte che tagliano $S_g$ in paia di pantaloni, e l'@exr:mcgs-pants.
:::

::: exercise exr:mcgs-braids {level=3}
Sia $D$ il disco unitario con $n$ punti marcati $P$ nel suo interno (un disco aperto, quindi un piano). Dimostra che $\operatorname{Mod}(D)$ è isomorfo al gruppo delle trecce $B_n = \pi_1(\operatorname{UConf}_n(\operatorname{int} D), P)$ della @prop:covr-braids. Puoi usare questo fatto: per un laccio $P_t$ di insiemi di $n$ punti esistono omeomorfismi $h_t$ di $D$ che fissano il bordo, con $h_0 = \mathrm{id}$ e $h_t(P) = P_t$. Per una famiglia continua di lacci si possono scegliere in modo continuo.
:::

::: exercise exr:mcgs-humphries {level=4 source=humphries1979}
Sia $g \geq 3$. Dai per buono il teorema di Lickorish: i twist attorno a $a_1, \dots, a_g$, $b_1, \dots, b_g$, $c_1, \dots, c_{g-1}$ generano $\operatorname{Mod}(S_g)$, con $a_i, b_i$ come nella @fig:mcgs-curves e $c_i$ come nella @fig:mcgs-chain. Le curve $b_i, c_i, b_{i+1}$ delimitano insieme un paio di pantaloni. Dimostra che i twist attorno a tutti gli $a_i$, a tutti i $c_i$ e a $b_1$ e $b_2$ bastano. *Suggerimento:* trova un prodotto $h$ di twist attorno a $a_i, c_i, a_{i+1}, b_{i+1}, c_{i+1}, a_{i+2}$ tale che $h(b_i) = b_{i+2}$.
:::

::: exercise exr:mcgs-growth {level=2 compute=true}
Parti dalla curva $a$ sul toro con un punto marcato. Applica $1000$ volte una delle applicazioni $T_a, T_a^{-1}, T_b, T_b^{-1}$, scelta a caso. Segui la classe della curva in $\mathbb{Z}^2$ e stampa il numero di cifre di $i(\cdot, a)$ dopo ogni $100$ passi. La crescita è esponenziale?
:::

::: exercise exr:mcgs-lean {level=2 lean=true}
Enuncia e dimostra in Lean la relazione di treccia per le matrici $T_a$ e $T_b$ dell'@eq:mcgs-torus-twists su $\mathbb{Z}$, e $(T_aT_b)^6 = 1$.
:::
