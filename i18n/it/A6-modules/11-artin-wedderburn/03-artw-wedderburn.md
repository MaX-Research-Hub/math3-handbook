---
title: Il teorema di Wedderburn
source: content/A6-modules/11-artin-wedderburn/03-artw-wedderburn.md
source_hash: "aff4008f"
translator: agent
reviewed_by: ""
---

## Un anello artiniano semplice è un anello di matrici

Gli anelli di matrici $M_n(D)$ sono semplici e artiniani a sinistra. Wedderburn dimostrò nel 1908 che per le algebre di dimensione finita non ce ne sono altri [@wedderburn1908], e Artin estese il risultato nel 1927 agli anelli con entrambe le condizioni sulle catene sugli ideali sinistri [@artin1927]. Hopkins dimostrò in seguito che la condizione della catena discendente è sufficiente [@hopkins1939], come spiega il Capitolo 12. La dimostrazione qui sotto usa solo quella condizione.

::: theorem thm:artw-wedderburn (Il teorema di Wedderburn)
Sia $R$ un anello semplice artiniano a sinistra. Allora $R \cong M_n(D)$ per un anello a divisione $D$ e un intero $n \geq 1$. L'intero $n$ è unico e $D$ è unico a meno di isomorfismo.
:::

::: lean thm:artw-wedderburn
:::

La dimostrazione ha quattro passi (@fig:artw-wedderburn-plan). L'anello $R$ ha un ideale sinistro minimale $L$. Allora ${}_R R$ è una somma di copie di $L$. Gli endomorfismi di ${}_R R$ formano l'anello $R^{\mathrm{op}}$ e gli endomorfismi di $L^n$ sono matrici.

::: figure fig:artw-wedderburn-plan {fig=a6-artw-wedderburn-plan width=1.0}
I quattro passi della dimostrazione del @thm:artw-wedderburn, con $E = \operatorname{End}_R(L)$. La condizione artiniana dà $L$, il @lem:artw-minimal-semisimple dà $R \cong L^n$, il @thm:lmod-end-of-r dà $\operatorname{End}_R({}_R R) \cong R^{\mathrm{op}}$ e il @thm:ssm-end-isotypic dà le matrici.
:::

::: proof
Passo 1. Poiché $R \neq 0$ è artiniano a sinistra, l'insieme degli ideali sinistri non nulli ha un elemento minimale $L$ (@def:flen-artinian-module). È un ideale sinistro minimale.

Passo 2. Per il @lem:artw-minimal-semisimple, ${}_R R \cong L^n$ per un certo $n \geq 1$.

Passo 3. Per il @thm:lmod-end-of-r, $R^{\mathrm{op}} \cong \operatorname{End}_R({}_R R)$.

Passo 4. Sia $E = \operatorname{End}_R(L)$, un anello a divisione per il lemma di Schur (@thm:ssm-schur). Per il @thm:ssm-end-isotypic con un solo tipo, $\operatorname{End}_R(L^n) \cong M_n(E)$. Mettendo insieme i passi,
$$ R^{\mathrm{op}} \cong \operatorname{End}_R({}_R R) \cong \operatorname{End}_R(L^n) \cong M_n(E) . $$
Prendiamo l'opposto di entrambi i membri. La trasposizione $A \mapsto A^{\mathsf{T}}$ è un isomorfismo $M_n(E)^{\mathrm{op}} \cong M_n(E^{\mathrm{op}})$, poiché $(AB)^{\mathsf{T}}$ calcolato in $E$ è $B^{\mathsf{T}} A^{\mathsf{T}}$ calcolato in $E^{\mathrm{op}}$. Quindi $R \cong M_n(D)$ con $D = E^{\mathrm{op}}$, un anello a divisione.

Unicità. Sia $R \cong M_n(D) \cong M_m(D')$. Per il @thm:artw-matrix-simple, $R$ ha un modulo semplice $S$ a meno di isomorfismo, e $S \cong D^n$. Il suo anello degli endomorfismi è $D^{\mathrm{op}}$ e anche $D'^{\mathrm{op}}$, quindi $D \cong D'$. Le colonne danno ${}_R R \cong S^n$ e ${}_R R \cong S^m$. Per il teorema di Jordan-Hölder (@thm:flen-jordan-holder) la lunghezza di ${}_R R$ è unica, quindi $n = m$.
:::

Per $R = M_2(\mathbb{Q})$ la dimostrazione ritrova quello che già sappiamo. La prima colonna $L = C_1$ è un ideale sinistro minimale, ${}_R R = C_1 \oplus C_2 \cong L^2$, e $E = \operatorname{End}_R(L) \cong \mathbb{Q}$. Quindi $R \cong M_2(\mathbb{Q})$ con $n = 2$.

Il Capitolo 9 ha osservato, dopo la @def:flen-left-artinian, che le condizioni sulle catene a sinistra e a destra possono essere diverse (@prop:flen-left-not-right). Per gli anelli semplici coincidono: un anello semplice artiniano a sinistra è anche artiniano a destra, poiché lo è $M_n(D)$. Un anello semplice non artiniano, come l'algebra di Weyl, non è un anello di matrici su un anello a divisione (@prop:artw-weyl-simple).

::: pitfall pit:artw-artinian-needed
La condizione artiniana non si può eliminare, e nemmeno la semplicità. L'algebra di Weyl è semplice ma non artiniana. L'anello $\mathbb{Z}/4$ è artiniano ma non semplice, e non è della forma $M_n(D)$. È commutativo, un $M_n(D)$ commutativo è un campo, e $\mathbb{Z}/4$ ha il nilpotente non nullo $2$. Inoltre $2\mathbb{Z}/4$ è un ideale nilpotente non nullo (@sec:artw-nilpotent). Il teorema usa la condizione artiniana a sinistra, non la condizione sugli ideali bilateri: un anello semplice ha solo due ideali bilateri, quindi quella condizione vale per ogni anello semplice.
:::

## I quaternioni su altri anelli

Il teorema di Wedderburn distingue un anello di matrici da un anello a divisione contando le dimensioni. Sia $R$ un anello semplice che contiene un campo $k$ nel suo centro, con $\dim_k R = 4$. I suoi ideali sinistri sono sottospazi, quindi $R$ è artiniano a sinistra, e $R \cong M_n(D)$ per il @thm:artw-wedderburn. L'isomorfismo è $k$-lineare, perché $k$ è centrale e va nelle matrici scalari di $Z(D)$. Quindi $4 = n^2 \dim_k D$, e $R$ è un anello a divisione ($n = 1$), oppure $R \cong M_2(k)$. Un divisore dello zero non nullo esclude il primo caso.

Sia $\mathbb{H}_{\mathbb{Z}} = \{ a + bi + cj + dk : a, b, c, d \in \mathbb{Z} \}$, un sottoanello di $\mathbb{H}$, e sia $\mathbb{H}_m = \mathbb{H}_{\mathbb{Z}} / m \mathbb{H}_{\mathbb{Z}}$. Per un primo dispari $p$ l'anello $\mathbb{H}_p$ è semplice. Sia $J \neq 0$ un ideale e $x = a + bi + cj + dk \in J$, $x \neq 0$. La coniugazione per $i$ fissa $1$ e $i$ e cambia i segni di $j$ e $k$. Quindi $x + ixi^{-1} = 2(a + bi)$ appartiene a $J$, e la coniugazione per $j$ dà allora $4a, 4bi \in J$. Allo stesso modo $4cj, 4dk \in J$. Uno dei coefficienti è non nullo, e $4$, $i$, $j$, $k$ sono elementi invertibili, quindi $J$ contiene un elemento invertibile.

Per $p = 3$ l'anello $\mathbb{H}_3$ è semplice di dimensione $4$ su $\mathbb{F}_3$, e $\mathbb{F}_3$ è contenuto nel suo centro. Ha un divisore dello zero:
$$ (1 + i + j)(1 - i - j) = 1 - (i + j)^2 = 1 - (i^2 + ij + ji + j^2) = 1 + 2 = 3 = 0 . $$
Quindi $\mathbb{H}_3 \cong M_2(\mathbb{F}_3)$. Lo stesso vale per ogni primo dispari $p$, poiché un anello a divisione finito è commutativo (@exr:rng-wedderburn) e $ij \neq ji$ in $\mathbb{H}_p$. Su $\mathbb{Q}$ i quaternioni razionali formano un anello a divisione, poiché $(a + bi + cj + dk)(a - bi - cj - dk) = a^2 + b^2 + c^2 + d^2$.

## La dimostrazione di Rieffel

Rieffel diede nel 1965 una dimostrazione di una pagina che non usa moduli semisemplici [@rieffel1965]. Sia $L$ un ideale sinistro non nullo di un anello $R$, e sia $E = \operatorname{End}_R(L)$. Allora $L$ è un $E$-modulo sinistro con $f \cdot x = f(x)$. Ogni $r \in R$ dà l'applicazione $\lambda(r) : L \to L$, $x \mapsto rx$. Quest'applicazione commuta con ogni $f \in E$, quindi $\lambda(r) \in \operatorname{End}_E(L)$, e $\lambda : R \to \operatorname{End}_E(L)$ è un omomorfismo di anelli.

::: proposition prop:artw-rieffel (Il teorema di Rieffel) {lean="none: Rieffel's proof needs a chain of steps with a two-sided ideal, a long argument that is not in Lean yet"}
Sia $R$ un anello semplice, $L$ un ideale sinistro non nullo, e $E = \operatorname{End}_R(L)$. Allora $\lambda : R \to \operatorname{End}_E(L)$ è un isomorfismo di anelli.
:::

::: proof
Il nucleo di $\lambda$ è un ideale bilatero. Non contiene $1$, poiché $\lambda(1)$ è l'identità di $L \neq 0$. Quindi il nucleo è $0$ e $\lambda$ è iniettiva.

Per $x \in L$, la moltiplicazione a destra $\rho_x : L \to L$, $y \mapsto yx$, è un'applicazione di $R$-moduli sinistri, quindi $\rho_x \in E$. Sia $\varphi \in \operatorname{End}_E(L)$ e $l \in L$. Poiché $\varphi$ commuta con $\rho_x$, si ottiene $\varphi(lx) = \varphi(l)x$ per ogni $x \in L$, cioè
$$ \varphi \circ \lambda(l) = \lambda(\varphi(l)) . $$ {#eq:artw-rieffel}
Quindi $\lambda(L)$ è un ideale sinistro di $\operatorname{End}_E(L)$. Ora $LR$ è un ideale bilatero non nullo di $R$, quindi $LR = R$, e $1 = \sum_i l_i r_i$ con $l_i \in L$, $r_i \in R$. Per l'@eq:artw-rieffel,
$$ \varphi = \varphi \circ \lambda(1) = \sum_i \varphi \circ \lambda(l_i) \circ \lambda(r_i) = \lambda\Bigl( \sum_i \varphi(l_i) r_i \Bigr) . $$
Quindi $\lambda$ è suriettiva.
:::

Il teorema di Rieffel dà una seconda dimostrazione del @thm:artw-wedderburn. Prendiamo $L$ minimale. Allora $E$ è un anello a divisione per il lemma di Schur, e $L$ è uno spazio vettoriale su $E$. Supponiamo che $x_1, x_2, \dots$ siano linearmente indipendenti su $E$. Sia $I_m$ l'insieme degli $r \in R$ tali che $r x_1 = \dots = r x_m = 0$. Questi ideali sinistri formano una catena discendente. Estendiamo $x_1, \dots, x_{m+1}$ a una base di $L$. L'applicazione $E$-lineare che annulla $x_1, \dots, x_m$ e fissa gli altri vettori della base non annulla $x_{m+1}$. Per il teorema di Rieffel quest'applicazione è $\lambda(r)$ per un certo $r$, quindi $r \in I_m$ e $r \notin I_{m+1}$. Questo contraddice la condizione artiniana. Quindi $L \cong E^n$ per un certo $n$, e per il @thm:lmod-end-free
$$ R \cong \operatorname{End}_E(E^n) \cong M_n(E^{\mathrm{op}}) . $$

::: check chk:artw-wedderburn
1. Per $R = M_3(\mathbb{H})$, quali sono $n$ e $D$ nel @thm:artw-wedderburn?
2. Sia $R$ semplice e artiniano a sinistra, con un modulo semplice di dimensione $6$ su un campo $k$ contenuto nel centro. Se $\dim_k R = 36$, trova $n$ e $\dim_k D$, dove $R \cong M_n(D)$.
3. Nel teorema di Rieffel per $R = M_2(\mathbb{Q})$ e $L = R$, che cos'è $E$?
:::
