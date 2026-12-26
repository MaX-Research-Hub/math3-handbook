---
title: Moduli duali
source: content/A6-modules/06-hom-adjunction/03-hadj-dual.md
source_hash: "135a3a69"
translator: agent
reviewed_by: ""
---

## Il duale di un modulo

In questa sezione $R$ è un anello commutativo. In A2 abbiamo studiato lo spazio duale $V^* = \operatorname{Hom}(V, F)$ di uno spazio vettoriale (@def:dual-space). La stessa definizione funziona su qualsiasi anello commutativo, ma il duale può perdere gran parte del modulo.

::: definition def:hadj-dual-module (Modulo duale)
Sia $M$ un modulo su un anello commutativo $R$. Il **modulo duale** di $M$ è $M^* = \operatorname{Hom}_R(M, R)$. Per un omomorfismo $f: M \to N$, l'applicazione duale è $f^*: N^* \to M^*$, $\varphi \mapsto \varphi f$.
:::

::: lean def:hadj-dual-module
:::

Su un campo, $M^*$ è lo spazio duale e $f^*$ è l'applicazione duale di A2 (@def:dual-map).

::: example ex:hadj-duals (Moduli duali)
1. $(R^n)^* \cong R^n$. Come nella @def:dual-basis, le forme $e_i^*$ con $e_i^*(e_j) = \delta_{ij}$ sono una base di $(R^n)^*$, poiché una forma è determinata dai suoi valori su $e_1, \dots, e_n$ (@prop:hadj-sums-products).
2. $(\mathbb{Z}/n)^* = \operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Z}) = 0$ (@ex:hadj-cyclic). Più in generale, sia $R$ un dominio d'integrità e $M$ un modulo di torsione. Per $m \in M$ esiste $a \neq 0$ tale che $am = 0$, quindi $a\varphi(m) = 0$ e $\varphi(m) = 0$. Dunque $M^* = 0$.
3. $\mathbb{Q}^* = 0$ su $\mathbb{Z}$ (@ex:hadj-cyclic), benché $\mathbb{Q}$ non abbia torsione.
4. Per un gruppo abeliano finitamente generato $A \cong \mathbb{Z}^r \oplus T$ con $T$ finito, $A^* \cong (\mathbb{Z}^r)^* \oplus T^* \cong \mathbb{Z}^r$.
5. Su $R = \mathbb{Z}/6$ il modulo $\mathbb{Z}/2$ è annullato da $2$, ma $(\mathbb{Z}/2)^* \cong \{0, 3\} \cong \mathbb{Z}/2$ (@prop:hadj-cyclic-hom). Il punto 2 richiede che $R$ sia un dominio d'integrità.
:::

## Il doppio duale

Ogni $m \in M$ definisce una forma su $M^*$, la valutazione in $m$. L'applicazione di valutazione è
$$ \mathrm{ev}_M: M \to M^{**}, \qquad \mathrm{ev}_M(m)(\varphi) = \varphi(m) , $$
come nella @def:dual-evaluation-map. Per uno spazio vettoriale di dimensione finita è un isomorfismo (@thm:dual-double-dual). Su $\mathbb{Z}$ questa applicazione perde la torsione.

::: proposition prop:hadj-double-dual (Il doppio duale di un modulo)
1. $\mathrm{ev}_M$ è $R$-lineare e, per ogni omomorfismo $f: M \to N$, $f^{**}\, \mathrm{ev}_M = \mathrm{ev}_N\, f$.
2. Se $M$ è finitamente generato e proiettivo, $\mathrm{ev}_M$ è un isomorfismo.
3. Per un gruppo abeliano finitamente generato $A$, $\mathrm{ev}_A$ è suriettiva e il suo nucleo è il sottogruppo di torsione di $A$.
:::

::: proof
1. $\mathrm{ev}_M(rm)(\varphi) = \varphi(rm) = r\varphi(m)$. Per $\psi \in N^*$,
$$ f^{**}(\mathrm{ev}_M(m))(\psi) = \mathrm{ev}_M(m)(\psi f) = \psi(f(m)) = \mathrm{ev}_N(f(m))(\psi) . $$

2. Per $M = R^n$, $\mathrm{ev}(e_i)(e_j^*) = \delta_{ij}$, quindi $\mathrm{ev}$ manda la base $e_i$ nella base duale degli $e_j^*$, ed è un isomorfismo. Ora sia $M$ finitamente generato e proiettivo, e sia $F = M \oplus Q \cong R^n$ (@thm:proj-equivalent). Per il punto 1, applicato ale inclusioni e alle proiezioni, $\mathrm{ev}_F$ è $\mathrm{ev}_M \oplus \mathrm{ev}_Q$ sotto $F^{**} \cong M^{**} \oplus Q^{**}$ (@prop:hadj-sums-products). Un'applicazione $u \oplus v$ è iniettiva e suriettiva solo se lo sono anche $u$ e $v$. Dunque $\mathrm{ev}_M$ è un isomorfismo.

3. Scriviamo $A = \mathbb{Z}^r \oplus T$ con $T$ finito (@cor:snf-abelian-groups). Come nel punto 2, $\mathrm{ev}_A = \mathrm{ev}_{\mathbb{Z}^r} \oplus \mathrm{ev}_T$. La prima applicazione è un isomorfismo, e $T^{**} = 0$ poiché $T^* = 0$. Dunque $\mathrm{ev}_A$ è suriettiva con nucleo $T$.
:::

::: lean prop:hadj-double-dual
:::

La @fig:hadj-double-dual illustra il punto 3 per $A = \mathbb{Z} \oplus \mathbb{Z}/2$. La regola del punto 1 afferma che $\mathrm{ev}$ non dipende da scelte. Un gruppo abeliano finito $A$ e il suo duale $\operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z})$ sono isomorfi, ma solo attraverso una scelta di generatori (@exr:hadj-pontryagin).

::: figure fig:hadj-double-dual {fig=a6-hadj-double-dual width=0.85}
L'applicazione $\mathrm{ev}: A \to A^{**}$ per $A = \mathbb{Z} \oplus \mathbb{Z}/2$. Gli elementi $(k, t)$ con $-2 \leq k \leq 2$ sono disposti in due righe, $t = 0$ e $t = 1$. Qui $A^* \cong \mathbb{Z}$ è generato dalla forma $(k, t) \mapsto k$, e $A^{**} \cong \mathbb{Z}$. L'applicazione manda $(k, 0)$ e $(k, 1)$ nello stesso punto $k$, quindi il suo nucleo è la torsione $\{(0, 0), (0, 1)\}$.
:::

## Applicazioni come tensori

In A2 abbiamo scritto ogni applicazione lineare $V \to W$ tra spazi di dimensione finita come un tensore in $V^* \otimes W$ (@thm:tp-hom). Per i moduli esiste la stessa applicazione, ed è un isomorfismo quando $M$ è finitamente generato e proiettivo.

::: theorem thm:hadj-dual-tensor (Le applicazioni da un modulo proiettivo sono tensori)
Siano $M$ e $N$ moduli su un anello commutativo $R$. Esiste una sola applicazione $R$-lineare
$$ \theta: M^* \otimes_R N \to \operatorname{Hom}_R(M, N), \qquad \theta(\varphi \otimes n)(m) = \varphi(m)\, n . $$
Se $M$ è finitamente generato e proiettivo, $\theta$ è un isomorfismo.
:::

::: proof
L'applicazione $(\varphi, n) \mapsto (m \mapsto \varphi(m)n)$ è $R$-bilineare, quindi $\theta$ esiste ed è unica per il @thm:tnsm-universal, ed è $R$-lineare per la @prop:tnsm-commutative. Per $u: M' \to M$, sia $\theta_{M'}(u^*\varphi \otimes n)$ sia $\theta_M(\varphi \otimes n)u$ mandano $m'$ in $\varphi(u(m'))n$.

Per $M = R$, usiamo $R^* \cong R$ con $\varphi \mapsto \varphi(1)$, $R \otimes N \cong N$ (@prop:tnsm-unit) e $\operatorname{Hom}(R, N) \cong N$ con $h \mapsto h(1)$ (@prop:modh-hom-from-r). Sia $\varphi \otimes n$ sia $\theta(\varphi \otimes n)$ vanno in $\varphi(1)n$, quindi $\theta_R$ è un isomorfismo.

Per $M = M_1 \oplus M_2$, entrambi i membri si spezzano in due addendi per la @prop:hadj-sums-products e la @prop:tnsm-direct-sums. Per la regola relativa a $u$, applicata ale inclusioni e alle proiezioni, $\theta_M = \theta_{M_1} \oplus \theta_{M_2}$. Dunque $\theta$ è un isomorfismo per $M = R^n$. Se $M \oplus Q \cong R^n$, allora $\theta_{R^n} = \theta_M \oplus \theta_Q$ è un isomorfismo, quindi $\theta_M$ lo è.
:::

::: lean thm:hadj-dual-tensor
:::

La condizione su $M$ è necessaria. Per $M = N = \mathbb{Z}/2$ su $\mathbb{Z}$, $M^* = 0$, quindi $M^* \otimes N = 0$, ma $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$. Per uno spazio vettoriale di dimensione infinita, l'immagine di $\theta$ è l'insieme delle applicazioni di rango finito (@exr:hadj-finite-rank). Per $M = N = R^n$, $\theta(e_j^* \otimes e_i)$ è la matrice elementare $E_{ij}$, e l'applicazione $\varphi \otimes m \mapsto \varphi(m)$ manda $E_{ij}$ in $\delta_{ij}$. Quindi è la traccia, come nella @prop:tp-trace-contraction.

::: check chk:hadj-dual
1. Trova il rango di $(\mathbb{Z}^2 \oplus \mathbb{Z}/5)^*$ e il nucleo di $\mathrm{ev}$ per questo gruppo.
2. Scrivi la forma $\varphi(x, y) = 2x + 3y$ su $\mathbb{Z}^2$ nella base duale $e_1^*, e_2^*$.
3. Su $R = \mathbb{Z}/4$, trova $(\mathbb{Z}/2)^*$.
4. Scrivi la matrice $\begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix}$ come $\theta(t)$ per un tensore puro $t \in (\mathbb{Z}^2)^* \otimes \mathbb{Z}^2$.
:::
