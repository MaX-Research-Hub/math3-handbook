---
title: Il fascio canonico
source: content/G13-schemes/10-smooth-morphisms/10-smo-canonical.md
source_hash: "679e12b2"
translator: agent
reviewed_by: ""
---

## Determinanti

Su una curva liscia il fascio delle differenziali ha rango $1$. In dimensione superiore si ottiene un fascio di rango $1$ dalla potenza esterna superiore. Se $M$ è un $B$-modulo libero con base $m_1, \dots, m_r$, allora $\Lambda^rM$ è libero con base $m_1 \wedge \dots \wedge m_r$. Un cambio di base moltiplica questo elemento per il determinante (A6, @prop:talg-det-top).

Sia $\mathcal{E}$ un fascio localmente libero di rango $r$ su uno schema $X$. Il *determinante* $\det\mathcal{E} = \Lambda^r\mathcal{E}$ è il fascio definito da $\Lambda^r\mathcal{E}(U)$ sugli aperti affini $U$ sui quali $\mathcal{E}$ è libero. Per un aperto più piccolo $U'$ una base si manda in una base, quindi questi fasci coincidono sulle intersezioni e si incollano. Il fascio $\det\mathcal{E}$ è localmente libero di rango $1$. Il Capitolo 9 lo chiama fascio invertibile (@def:lbd-invertible). Il suo duale è $\mathcal{L}^\vee = \mathcal{H}om(\mathcal{L}, \mathcal{O}_X)$.

::: lemma lem:smo-det (Determinanti in una successione esatta) {lean="none: the proof is long and is left to a later pass"}
Sia $0 \to \mathcal{E}' \to \mathcal{E} \to \mathcal{E}'' \to 0$ una successione esatta di fasci localmente liberi di ranghi $a$, $a + b$ e $b$. Allora $\det\mathcal{E}' \otimes \det\mathcal{E}'' \cong \det\mathcal{E}$.
:::

::: proof
Sia $U$ un aperto affine sul quale $\mathcal{E}'$ e $\mathcal{E}''$ sono liberi, con basi $e_1, \dots, e_a$ e $\bar{e}_{a + 1}, \dots, \bar{e}_{a + b}$. Su $U$ la successione di sezioni è esatta (@cor:qcoh-sections-exact). Solleva i $\bar{e}_j$ in $e_j \in \mathcal{E}(U)$. Allora $e_1, \dots, e_{a + b}$ è una base di $\mathcal{E}(U)$. Manda
$$ (e_1 \wedge \dots \wedge e_a) \otimes (\bar{e}_{a + 1} \wedge \dots \wedge \bar{e}_{a + b}) \mapsto e_1 \wedge \dots \wedge e_{a + b} . $$
Gli altri sollevamenti differiscono per elementi di $\mathcal{E}'(U)$, e $e_1 \wedge \dots \wedge e_a \wedge e' = 0$ per $e' \in \mathcal{E}'(U)$. Quindi i sollevamenti non contano. Altre basi moltiplicano entrambi i membri per gli stessi due determinanti. Così le applicazioni per tutti gli $U$ coincidono sulle intersezioni e si incollano in un isomorfismo.
:::

::: definition def:smo-canonical (Fascio canonico) {lean="none: the definition uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
Sia $X \to S$ liscio di dimensione relativa $d$. Il **fascio canonico** di $X$ su $S$ è $\omega_{X/S} = \det\Omega_{X/S} = \Lambda^d\Omega_{X/S}$. Se $X$ è liscio su un campo $k$, scriviamo $\omega_X$ per $\omega_{X/\operatorname{Spec} k}$.
:::

Per il @thm:smo-euler e il lemma, $\omega_{\mathbb{P}^n_A/A} \otimes \mathcal{O} \cong \det(\mathcal{O}(-1)^{n + 1}) = \mathcal{O}(-1)^{\otimes(n + 1)}$. Quindi
$$ \omega_{\mathbb{P}^n_A/A} \cong \mathcal{O}(-n - 1) . $$ {#eq:smo-canonical-projective}
Su $U_0$ con coordinate $t_i = x_i/x_0$ la forma $dt_1 \wedge \dots \wedge dt_n$ corrisponde a $\pm x_0^{-n - 1}$. Una forma con coefficiente costante ha un polo di ordine $n + 1$ lungo l'iperpiano $x_0 = 0$.

Se $X$ è integro, allora $\omega_X \cong \mathcal{O}_X(K_X)$ per un divisore di Cartier $K_X$ (@thm:lbd-cartier-pic). È chiamato *divisore canonico*. Per una curva liscia e proietta su un campo algebricamente chiuso di caratteristica $0$ è il divisore canonico di G7 (@prop:cdiv-canonical). G7 osserva che ciò resta valido in caratteristica $p$.

## La formula di attinenza

Sia $Y$ una curva liscia su una superficie liscia $X$. In un punto di $Y$ le differenziali di $X$ hanno due direzioni: una lungo $Y$ e una trasversale a $Y$ (@fig:smo-adjunction). La seconda appartiene all'equazione di $Y$.

::: figure fig:smo-adjunction {fig=g13-smo-adjunction width=0.75}
Una curva liscia $Y$ su una superficie liscia $X$, con un vettore tangente e un vettore normale in un punto. L'equazione locale $f$ di $Y$ non varia al primo ordine lungo il vettore tangente, e varia lungo il vettore normale.
:::

::: theorem thm:smo-adjunction (Formula di aggiunzione) {lean="none: the statement uses the canonical sheaf, which this library has not stated yet"}
Sia $X$ liscio di dimensione relativa $d \ge 1$ su un campo $k$. Sia $i : Y \to X$ uno sottoschema chiuso tale che il suo ideale $\mathcal{I}$ sia localmente generato da un elemento che non è divisore di zero. Sia $Y$ liscio su $k$. Allora $Y$ ha dimensione relativa $d - 1$, la successione
$$ 0 \to \mathcal{I}/\mathcal{I}^2 \to i^\ast\Omega_{X/k} \to \Omega_{Y/k} \to 0 $$ {#eq:smo-conormal-exact}
è esatta, e
$$ \omega_Y \cong i^\ast(\omega_X \otimes \mathcal{I}^\vee) . $$ {#eq:smo-adjunction}
:::

::: proof
Sia $y \in Y$ e sia $f$ un generatore di $\mathcal{I}$ vicino a $y$. L'anello $\mathcal{O}_{X,y}$ è un dominio, per il @thm:smo-regular e il @thm:rlr-domain. Quindi $\dim\mathcal{O}_{Y,y} = \dim\mathcal{O}_{X,y} - 1$ (A7, @prop:hsam-hypersurface). Per il @thm:smo-regular per $X$ e $Y$, la dimensione relativa di $Y$ in $y$ è $d - 1$.

Per la @prop:smo-sheaf-rules la successione è esatta tranne forse a sinistra. Il fascio $\mathcal{I}/\mathcal{I}^2 = i^\ast\mathcal{I}$ è libero di rango $1$ vicino a $y$, con base $f$. Nelle fibre in $y$ abbiamo le dimensioni $1$, $d$ e $d - 1$. Quindi $df$ non è $0$ nella fibra di $i^\ast\Omega_{X/k}$. Scegli $g_2, \dots, g_d \in \mathcal{O}_{X,y}$ tali che $dg_2, \dots, dg_d$ siano una base di $\Omega_{Y/k} \otimes \kappa(y)$. Allora $df, dg_2, \dots, dg_d$ generano il modulo libero $(i^\ast\Omega_{X/k})_y$ di rango $d$, per il lemma di Nakayama. Quindi sono una base (A6, @prop:talg-surjective-injective). Quindi $f \mapsto df$ è iniettivo su $\mathcal{O}_{Y,y} \cdot f$.

Per il @lem:smo-det, $i^\ast\omega_X \cong i^\ast\mathcal{I} \otimes \omega_Y$. Il prodotto tensoriale con il duale di $i^\ast\mathcal{I}$ dà l'@eq:smo-adjunction.
:::

L'isomorfismo @eq:smo-adjunction è la **formula di attinenza per gli schemi**. L'ipotesi che $Y$ sia liscia è necessaria. Se $Y$ non è liscia su $k$, allora $df$ è $0$ nella fibra in qualche punto, e $\Omega_{Y/k}$ non è localmente libero di rango $d - 1$. Se $X$ è integro, $\mathcal{I}^\vee = \mathcal{O}_X(Y)$ nella notazione del Capitolo 9 (@def:lbd-cartier), e la formula diventa $K_Y = (K_X + Y)|_Y$ per classi di divisori.

::: corollary cor:smo-hypersurface (Iper superfici) {lean="none: the statement uses the canonical sheaf, which this library has not stated yet"}
Sia $n \ge 2$, sia $k$ un campo e $F \in k[x_0, \dots, x_n]$ una forma non nulla di grado $d \ge 1$. Supponi che $Y = V_+(F) \subset \mathbb{P}^n_k$ sia liscio su $k$. Allora $\omega_Y \cong \mathcal{O}(d - n - 1)|_Y$.
:::

::: proof
La moltiplicazione per $F$ è un isomorfismo da $\mathcal{O}(-d)$ sull'ideale $\mathcal{I}$ di $Y$. Quindi $\mathcal{I}^\vee \cong \mathcal{O}(d)$. Ora usa l'@eq:smo-canonical-projective e il @thm:smo-adjunction.
:::

Quando $Y$ è liscio su $k$? Su $U_i$ la sua equazione è $f = F/x_i^d$, un polinomio nelle $x_j/x_i$. Per il @thm:smo-regular, $Y$ è liscio in $y \in U_i$ esattamente quando uno dei $\partial F/\partial x_j$ con $j \neq i$ non è $0$ in $y$. Per la formula di Eulero $\sum x_j\,\partial F/\partial x_j = d \cdot F$, questo equivale a: non tutte le $n + 1$ derivate si annullano in $y$.

::: example ex:smo-hypersurfaces (Curve e superfici)
1. *Curve piane.* Una cubica liscia ha $\omega_Y \cong \mathcal{O}_Y$. Per la cubica dell'@ex:smo-cubic-coordinates abbiamo visto ciò nella parte affine: $dx/2y$ è una base di $\Omega$. Per una curva liscia di grado $d$ ottieni $\mathcal{O}(d - 3)|_Y$. Cfr. G7, @thm:cdiv-plane-genus.
2. *Una superficie quartica.* Sia la caratteristica di $k$ diversa da $2$ e sia $F = x_0^4 + x_1^4 + x_2^4 + x_3^4$. Le derivate $4x_i^3$ non hanno uno zero comune in $\mathbb{P}^3_k$, quindi $Y$ è liscio. Qui $d - n - 1 = 0$ e $\omega_Y \cong \mathcal{O}_Y$. Quindi $Y$ ammette una $2$-forma senza zeri. In caratteristica $2$ la stessa $F$ è $(x_0 + x_1 + x_2 + x_3)^4$ e $Y$ non è ridotto.
3. *Una superficie quadrica* ha $\omega_Y \cong \mathcal{O}(-2)|_Y$. Per $x_0x_3 = x_1x_2$ ciò coincide con $\mathbb{P}^1 \times \mathbb{P}^1$, dove l'@exr:smo-products dà $\Omega$ come somma di due tiraggi indietro di $\mathcal{O}(-2)$.
:::

::: check chk:smo-canonical
1. Sia $\mathcal{E}$ localmente libero di rango $2$ e $\mathcal{L}$ localmente libero di rango $1$. Dimostra che $\det(\mathcal{E} \otimes \mathcal{L}) \cong \det\mathcal{E} \otimes \mathcal{L}^{\otimes 2}$.
2. Per quali valori di $d$ il fascio canonico di un'ipersuperficie liscia di grado $d$ in $\mathbb{P}^4_k$ è banale?
3. Calcola $\omega_Y$ per una retta $Y$ in $\mathbb{P}^2_k$ mediante il corollario, e confronta con $\mathbb{P}^1_k$.
4. L'equazione $x_0^3 + x_1^3 + x_2^3 = 0$ è liscia su $\mathbb{F}_2$, $\mathbb{F}_3$ e $\mathbb{F}_5$?
:::
