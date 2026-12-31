---
title: La relazione della lanterna
source: content/G17-geometric-group-theory/10-mapping-class-groups/06-mcgs-lantern.md
source_hash: "06b68e1f"
translator: agent
reviewed_by: ""
---

Sia $L$ un disco con tre buchi. Il suo bordo è formato dalla circonferenza esterna $d_0$ e dalle circonferenze $d_1, d_2, d_3$ dei buchi. Indichiamo con $T_{d_j}$ il twist attorno a una curva parallela a $d_j$. I buchi si trovano nei vertici di un triangolo, in senso orario nell'ordine $1, 2, 3$. La curva $x$ circonda i buchi $1$ e $2$, la curva $y$ circonda $2$ e $3$, e $z$ circonda $3$ e $1$ (@fig:mcgs-lantern).

::: figure fig:mcgs-lantern {fig=g17-mcgs-lantern width=1.0}
(a) Il disco con tre buchi e le curve $x, y, z$, ognuna attorno a due buchi. (b) Gli archi $e_1, e_2, e_3$ dal punto $*$ ai buchi. (c) L'immagine di $e_1$ con $T_xT_yT_z$. Fa un giro attorno a tutti i buchi e un giro attorno al buco $1$.
:::

::: proposition prop:mcgs-lantern (La relazione della lanterna) {lean="none: not in Mathlib"}
In $\operatorname{Mod}(L)$, e in $\operatorname{Mod}(S)$ per ogni superficie $S$ che contiene $L$,
$$ T_xT_yT_z = T_{d_0}T_{d_1}T_{d_2}T_{d_3} . $$ {#eq:mcgs-lantern}
:::

Questa è la **relazione della lanterna**. L'ordine conta: $T_z$ viene per primo.

::: proof
Scegli archi $e_j$ da un punto $*$ su $d_0$ a $d_j$ come in figura. Tagliano $L$ in un disco. Per il @lem:mcgs-arcs basta confrontare le immagini degli $e_j$ a meno di omotopia con estremi fissi.

Sia $u_j$ il laccio che parte da $*$ lungo $e_j$, fa un giro in senso antiorario attorno a $d_j$ e ritorna. Siano $X = u_1u_2$, $Y = u_2u_3$ e $U = u_1u_2u_3$, che fa un giro attorno a tutti i buchi. La curva $x$ è il laccio $X$ privato del suo punto base, e $y$ è $Y$. La curva $z$ passa sotto il buco $2$. Se vai a $z$ lungo $e_1$ e poi fai un giro, ottieni $Z_1 = Uu_2^{-1}$, e lungo $e_3$ ottieni $Z_3 = u_2^{-1}U$. Un arco che entra in una delle curve gira a sinistra, quindi prima fa un giro in senso orario. Questo dà la tabella. Gli archi non nominati restano fissi.

| Applicazione | Immagini degli archi | Immagini dei lacci |
| --- | --- | --- |
| $T_x$ | $e_j \mapsto X^{-1}e_j$ per $j = 1, 2$ | $u_j \mapsto X^{-1}u_jX$ |
| $T_y$ | $e_j \mapsto Y^{-1}e_j$ per $j = 2, 3$ | $u_j \mapsto Y^{-1}u_jY$ |
| $T_z$ | $e_j \mapsto Z_j^{-1}e_j$ per $j = 1, 3$ | $u_j \mapsto Z_j^{-1}u_jZ_j$ |

Ora calcoliamo. Il twist $T_y$ fissa $Y$ e $u_1$, quindi manda $Z_1 = u_1Yu_2^{-1}$ in $u_1u_2^{-1}Y = u_1u_3$. Quindi
$$ T_xT_yT_z(e_1) = T_x(u_3^{-1}u_1^{-1}e_1) = u_3^{-1} \cdot X^{-1}u_1^{-1}X \cdot X^{-1}e_1 = U^{-1}u_1^{-1}e_1 . $$
Allo stesso modo $T_xT_yT_z(e_2) = T_x(u_3^{-1}u_2^{-1}e_2) = U^{-1}u_2^{-1}e_2$. Per il terzo arco $T_y$ manda $Z_3 = u_2^{-1}u_1Y$ in $Y^{-1}u_2^{-1}Yu_1Y$, quindi $T_yT_z(e_3) = Y^{-1}u_1^{-1}Y^{-1}u_2 \cdot e_3 = Y^{-1}u_1^{-1}u_3^{-1}e_3$, e $T_x$ manda questo in $u_3^{-1}X^{-1}u_2^{-1}X \cdot X^{-1}u_1^{-1}X \cdot u_3^{-1}e_3 = U^{-1}u_3^{-1}e_3$. Dall'altra parte della relazione si ha $T_{d_j}(e_j) = u_j^{-1}e_j$ e $T_{d_0}(e_j) = U^{-1}e_j$, poiché ogni arco gira a sinistra in $d_0$ e in $d_j$. Quindi anche il secondo membro manda $e_j$ in $U^{-1}u_j^{-1}e_j$.

Le applicazioni di $L$ si estendono a $S$ come identità, quindi la relazione vale in $\operatorname{Mod}(S)$.
:::

Dehn conosceva questa relazione, e Johnson l'ha riscoperta [@johnson1979]. Ha tre twist da una parte e quattro dall'altra, e questo ha una conseguenza forte.

::: theorem thm:mcgs-perfect (L'abelianizzazione) {lean="none: not in Mathlib"}
1. Per $g \geq 3$ ogni omomorfismo da $\operatorname{Mod}(S_g)$ a un gruppo abeliano è banale.
2. L'abelianizzazione di $\operatorname{Mod}(S_1) = \mathrm{SL}(2, \mathbb{Z})$ è $\mathbb{Z}/12$.
:::

::: proof
1. Sia $C$ una superficie connessa di genere $g - 3$ con quattro circonferenze di bordo. Incolla $L$ e $C$ lungo le loro circonferenze. Il risultato è una superficie chiusa, di genere $(g - 3) + 3 = g$, quindi è $S_g$. Nessuna delle sette curve nell'@eq:mcgs-lantern la separa. Per $d_j$ questo vale perché tre circonferenze collegano ancora $C$ e $L$. Le curve $x$, $y$ e $z$ tagliano $L$ in due pezzi, e tutti e due toccano $C$. Per la @prop:mcgs-change e l'@eq:mcgs-conjugation tutti i twist attorno a curve non separanti sono coniugati. Quindi hanno la stessa immagine $t$ in un gruppo abeliano, in notazione additiva. La relazione della lanterna dà $3t = 4t$, quindi $t = 0$. Per il @thm:mcgs-dehn-lickorish questi twist generano $\operatorname{Mod}(S_g)$.
2. Sia $h$ un omomorfismo in un gruppo abeliano. Per la relazione di treccia $h(T_a) = h(T_b) = t$, e $t$ genera l'immagine. Da $(T_aT_b)^6 = 1$ ottieni $12t = 0$. Quindi l'abelianizzazione è ciclica e il suo ordine divide $12$. Per il @thm:bsth-sl2 esiste un omomorfismo in $\mathbb{Z}/12$ con $S \mapsto 3$ e $U \mapsto 2$, poiché $4 \cdot 3 = 6 \cdot 2 = 0$ e $2 \cdot 3 = 3 \cdot 2$. È suriettivo, perché $3 - 2 = 1$.
:::

Per $g = 2$ l'abelianizzazione è $\mathbb{Z}/10$. Questo segue da una presentazione del gruppo, che non abbiamo [@korkmaz2002]. Powell è stato il primo a dimostrare la parte 1 [@powell1978], e la breve dimostrazione con la lanterna è di Harer [@farbmargalit2012].

::: check chk:mcgs-lantern
1. Perché la dimostrazione della parte 1 non funziona per $g = 2$?
2. Sia $g \geq 3$. Dimostra che $\operatorname{Mod}(S_g)$ non ha sottogruppi di indice $2$.
:::
