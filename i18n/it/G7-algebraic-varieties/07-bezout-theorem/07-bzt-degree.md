---
title: Grado nello spazio proiettivo
source: content/G7-algebraic-varieties/07-bezout-theorem/07-bzt-degree.md
source_hash: "6df15bdb"
translator: agent
reviewed_by: ""
---

## Il polinomio di Hilbert

Un piano generale incontra la cubica sghemba in $3$ punti. La cubica sghemba $C$ è l'insieme dei punti $[s^3 : s^2t : st^2 : t^3]$. La sostituzione manda le forme di grado $m$ sulle forme binarie di grado $3m$, e il nucleo è $I(C)_m$. Così le parti dell'anello omogeneo di coordinate hanno dimensioni $1, 4, 7, 10, \dots$, cioè $3m + 1$. Il fattore di $m$ è il numero di punti in un piano generale. In questo modo definiamo il grado di ogni varietà proiettiva e dimostriamo un conteggio come nel @thm:bzt-bezout.

Sia $S = k[x_0, \dots, x_n]$ e sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva non vuota, eventualmente riducibile. Il suo anello omogeneo di coordinate $S(X) = S/I(X)$ è un anello graduato. Il numero $\dim_k S(X)_m$ conta le forme di grado $m$ a meno di quelle che si annullano su $X$. Per il @thm:hsam-hilbert esiste un unico polinomio $P_X \in \mathbb{Q}[m]$ tale che $\dim_k S(X)_m = P_X(m)$ per ogni $m$ sufficientemente grande.

::: definition def:bzt-hilbert-polynomial (Polinomio di Hilbert)
Il polinomio $P_X$ è il **polinomio di Hilbert di una varietà proiettiva** $X \subseteq \mathbb{P}^n$.
:::

::: lean def:bzt-hilbert-polynomial
:::

::: proposition prop:bzt-hilbert-dimension (Dimensione e coefficiente direttore) {lean="none: the Lean files define the Hilbert polynomial, but Mathlib has no relation between its degree and the dimension of a projective variety"}
Sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva non vuota di dimensione $r$. Allora $P_X$ ha grado $r$ e il suo coefficiente direttore è $\delta/r!$ con $\delta$ intero, $\delta \ge 1$.
:::

::: proof
Confronta $S(X)$ con un anello di polinomi. Per il @thm:vdim-projection esistono forme lineari $L_0, \dots, L_r$ senza uno zero comune su $X$, e l'applicazione $[L_0 : \dots : L_r] : X \to \mathbb{P}^r$ è suriettiva. Fai agire $T = k[t_0, \dots, t_r]$ su $S(X)$ con $t_i \mapsto L_i$.

*Un modulo finito.* L'ideale $I(X) + (L_0, \dots, L_r)$ non ha zeri in $\mathbb{P}^n$, quindi contiene $S_c$ per un certo $c$ (@thm:pvar-nullstellensatz). Quindi $S(X)_m = \sum_i L_iS(X)_{m - 1}$ per $m \ge c$, e le parti di grado minore di $c$ generano $S(X)$ su $T$. Se una forma $P \in T$ agisce come $0$, allora $P(L_0, \dots, L_r)$ si annulla su $X$. Per la suriettività $P$ si annulla su $\mathbb{P}^r$, quindi $P = 0$. Così $T \to S(X)$ è iniettiva.

*Il conteggio.* Sia $\delta$ il numero massimo di elementi omogenei di $S(X)$ linearmente indipendenti su $T$. È almeno $1$, perché $1$ è indipendente. È al più il numero dei generatori. Siano $u_1, \dots, u_\delta$ questi elementi, di gradi $a_1, \dots, a_\delta$, e sia $N$ il sottomodulo libero con questa base. Per ogni $v$ omogeneo in $S(X)$ esiste una forma $q \ne 0$ in $T$ con $qv \in N$. Applicalo a un numero finito di generatori. Così una forma $q \ne 0$ annulla $S(X)/N$, e questo modulo è finitamente generato su $T/(q)$. Ora $\dim T_m = \binom{m + r}{r}$, e $\dim (T/(q))_m$ è per $m$ grande un polinomio di grado minore di $r$, oppure $0$. Quindi
$$ \dim_k S(X)_m = \sum_{j = 1}^{\delta} \binom{m - a_j + r}{r} + (\text{al più una costante per } m^{r - 1}) , $$
e il termine principale è $\delta m^r/r!$. Per $r = 0$ l'ultimo termine è $0$ per $m$ grande.
:::

::: definition def:bzt-degree (Grado)
Sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva non vuota di dimensione $r$. Il **grado di una varietà proiettiva** $X$ è $\deg X = r!$ volte il coefficiente direttore di $P_X$.
:::

::: lean def:bzt-degree
:::

::: example ex:bzt-degrees (Alcuni gradi)
1. $\mathbb{P}^n$ ha $P(m) = \binom{m + n}{n}$ e grado $1$.
2. Sia $F$ una forma di grado $d$ senza fattori ripetuti, $n \ge 1$, e sia $X = V(F)$. Per la fattorizzazione unica $(F)$ è un ideale radicale, quindi $I(X) = (F)$ (per il @thm:pvar-nullstellensatz), e $P_X(m) = \binom{m + n}{n} - \binom{m - d + n}{n}$ ha termine principale $dm^{n - 1}/(n - 1)!$. Quindi $\deg X = d$. Per una curva piana $P_X(m) = dm - \frac{1}{2}d(d - 3)$.
3. Per $s$ punti e $m$ abbastanza grande c'è una forma di grado $m$ che non è $0$ in uno di loro ed è $0$ negli altri: prendi un prodotto di forme lineari. Quindi $P_X = s$ e il grado è il numero dei punti.
4. La cubica sghemba $C$ ha $P_C(m) = 3m + 1$ e grado $3$ (@fig:bzt-hilbert).
:::

::: figure fig:bzt-hilbert {fig=g7-bzt-hilbert width=0.6}
Le dimensioni delle parti di grado $m$ degli anelli omogenei di coordinate della cubica sghemba (punti pieni) e di una cubica piana (punti vuoti). I polinomi di Hilbert $3m + 1$ e $3m$ hanno lo stesso coefficiente direttore $3$, il grado. Per la cubica piana il valore in $m = 0$ è $1$ e non $0$.
:::

## Lunghezze

Se tagliamo $X$ con un'ipersuperficie, una componente $Z$ del taglio può contare più volte. Il numero è una lunghezza, cioè il numero di quozienti in una catena di sottomoduli con quozienti semplici (A6, @def:flen-length). Per trovarlo, spezziamo un modulo graduato in parti $S/P$ con ideali primi $P$. Per un modulo graduato $M$ sia $M(-a)$ il modulo con i gradi spostati: $M(-a)_m = M_{m - a}$.

Ecco un caso semplice. In $\mathbb{P}^3$ con coordinate $x, y, z, w$ tagliamo il cono $xy = z^2$ con il piano $x = 0$. L'anello del taglio è $S/(x, z^2)$, e il suo insieme degli zeri è la retta con ideale $P = (x, z)$. La classe di $z$ genera un sottomodulo isomorfo a $(S/P)(-1)$, e il quoziente è $S/P$. Quindi ci sono due parti, e la retta conta due volte.

::: lemma lem:bzt-filtration (Una catena di sottomoduli graduati) {lean="none: Mathlib has no filtrations of graded modules with quotients (S/P)(-a) by homogeneous prime ideals"}
Sia $I \subset S$ un ideale omogeneo con $Y = V(I) \ne \emptyset$ in $\mathbb{P}^n$ e $r = \dim Y$. Per una componente $Z$ di $Y$ sia $\mu_Z$ la lunghezza della localizzazione $(S/I)_{I(Z)}$ su $S_{I(Z)}$.

1. Esistono sottomoduli graduati $0 = M_0 \subset M_1 \subset \dots \subset M_l = S/I$ con $M_i/M_{i - 1} \cong (S/P_i)(-a_i)$, dove $P_i \supseteq I$ è un ideale primo omogeneo.
2. $I(Z)$ compare esattamente $\mu_Z$ volte tra $P_1, \dots, P_l$, e $1 \le \mu_Z < \infty$.
3. Per $m$ grande il numero $\dim_k (S/I)_m$ è un polinomio in $m$ di grado $r$ con coefficiente direttore $\frac{1}{r!}\sum_{\dim Z = r} \mu_Z \deg Z$.
:::

::: proof
*Parte 1.* Sia $M \ne 0$ un $S$-modulo graduato finitamente generato. Tra gli annullatori degli elementi omogenei non nulli di $M$ scegline uno massimale, $P = \operatorname{Ann}(u)$. È un ideale omogeneo. Se $a, b \notin P$ sono omogenei, allora $bu \ne 0$. Vale $P \subseteq \operatorname{Ann}(bu)$ e, per la scelta di $P$, i due coincidono. Quindi $abu \ne 0$ e $ab \notin P$. Quindi $P$ è primo: per $a, b \notin P$ qualsiasi considera le parti di grado massimo che non appartengono a $P$. Il sottomodulo $Su$ è $(S/P)(-a)$, dove $a$ è il grado di $u$. Procedi con $M/Su$. Il processo termina perché $M$ è noetheriano.

*Parte 2.* Localizza la catena in $Q = I(Z)$. Sia $P_i \subseteq Q$. Per il @thm:pvar-nullstellensatz $P_i = I(W)$ con $W = V(P_i)$ irriducibile, e $Z \subseteq W \subseteq Y$. Poiché $Z$ è una componente, $W = Z$ e $P_i = Q$. Allora $(S/P_i)_Q$ è un campo, di lunghezza $1$. Se $P_i \not\subseteq Q$, allora $(S/P_i)_Q = 0$. La lunghezza è additiva (A6, @thm:flen-length-additive), quindi $Q$ compare $\mu_Z$ volte. Poiché $I \subseteq Q$, il modulo $(S/I)_Q$ non è $0$.

*Parte 3.* $\dim_k(S/I)_m$ è la somma dei numeri $\dim_k(S/P_i)_{m - a_i}$. Se $V(P_i) = \emptyset$, questo numero è $0$ per $m$ grande. Altrimenti $P_i = I(W)$ con $W \subseteq Y$ irriducibile, e il numero è $P_W(m - a_i)$. Per la @prop:bzt-hilbert-dimension ha grado $\dim W$. La dimensione $r$ compare solo se $W$ è una componente $Z$ di dimensione $r$. Allora il coefficiente direttore è $\deg Z/r!$, e per la parte 2 questo accade $\mu_Z$ volte.
:::

Per $I = I(X)$ tutti i $\mu_Z$ valgono $1$, perché la localizzazione di un ideale radicale in un ideale primo minimale è l'ideale massimale. Quindi $\deg X$ è la somma dei gradi delle componenti di dimensione massima.

::: definition def:bzt-component-multiplicity (Molteplicità di una componente)
Sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva irriducibile con $\dim X \ge 1$, e sia $F$ una forma di grado almeno $1$ che non è $0$ su $X$. Per una componente $Z$ di $X \cap V(F)$ sia $i_Z(X, F)$ la lunghezza della localizzazione di $S/(I(X) + (F))$ in $I(Z)$.
:::

::: lean def:bzt-component-multiplicity
:::

Per il lemma è un numero finito $\ge 1$. Per calcolarlo, scegli un punto $p \in Z$ e una forma lineare $L$ con $L(p) \ne 0$. Una forma $H$ di grado $h$ è $(H/L^h)L^h$, e $H/L^h$ è una funzione vicino a $p$. Quindi
$$ S_{I(p)} \ \text{ è la localizzazione di } \ \mathcal{O}_{\mathbb{P}^n, p}[L] \ \text{ nell'ideale primo } \ \mathfrak{m}\mathcal{O}_{\mathbb{P}^n, p}[L] , $$ {#eq:bzt-cone-ring}
dove $\mathfrak{m}$ è l'ideale massimale di $\mathcal{O}_{\mathbb{P}^n, p}$. L'ideale è primo perché il quoziente è $k[L]$. Non contiene $L$, quindi $L$ diventa un'unità.

Nel piano sia $X = V(F_1)$ con $F_1$ irriducibile, e sia $Z = \{ p \}$. In $S_{I(p)}$ le forme $F_1$ e $G$ differiscono solo per potenze dell'unità $L$ da funzioni vicino a $p$, e queste generano $(F_1, G)_p$. L'anello $\mathcal{O}_p/(F_1, G)_p$ ha una catena di ideali con $i_p(F_1, G)$ quozienti isomorfi a $k$. Poiché $\mathcal{O}_p[L]$ è libero su $\mathcal{O}_p$, ognuno di questi diventa $k[L]$ in $\mathcal{O}_p[L]/(F_1, G)_p$. Nessun polinomio non nullo a coefficienti in $k$ sta nell'ideale primo. Quindi tutti diventano unità, e ogni quoziente diventa il campo $k(L)$, di lunghezza $1$. Così $i_Z(X, G) = i_p(F_1, G)$, e il nuovo numero generalizza il vecchio.

::: theorem thm:bzt-hypersurface (Taglio con un'ipersuperficie) {lean="none: Mathlib has no Hilbert polynomial of a projective variety with its degree, so the degree of a hypersurface section has no statement there"}
Sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva irriducibile di dimensione $r \ge 1$, e sia $F$ una forma di grado $e \ge 1$ che non è $0$ su $X$. Allora ogni componente $Z$ di $X \cap V(F)$ ha dimensione $r - 1$, e
$$ \sum_Z i_Z(X, F) \deg Z = e \cdot \deg X . $$
:::

::: proof
Per il @thm:vdim-hypersurface il taglio non è vuoto e tutte le sue componenti hanno dimensione $r - 1$. Poni $I = I(X) + (F)$. L'anello $S(X)$ è un dominio, e lì $F$ non è $0$. Quindi per ogni $m$ la successione
$$ 0 \longrightarrow S(X)_{m - e} \xrightarrow{\ F\ } S(X)_m \longrightarrow (S/I)_m \longrightarrow 0 $$
è esatta, e $\dim_k(S/I)_m = P_X(m) - P_X(m - e)$ per $m$ grande. Con $P_X = \frac{\deg X}{r!}m^r + \cdots$ il termine principale della differenza è
$$ \frac{\deg X}{r!} \cdot re \cdot m^{r - 1} = \frac{e \deg X}{(r - 1)!}\,m^{r - 1} . $$
Per la parte 3 del @lem:bzt-filtration, per $I$ e la dimensione $r - 1$, il coefficiente direttore è $\frac{1}{(r - 1)!}\sum_Z i_Z(X, F)\deg Z$.
:::

Per una curva irriducibile $X$ in $\mathbb{P}^2$ questo è di nuovo il @thm:bzt-bezout.

## Taglio fino ai punti

Una proprietà vale per forme lineari *generali* $L_1, \dots, L_r$ se vale per tutti i punti $(L_1, \dots, L_r)$ di un sottoinsieme aperto non vuoto dello spazio affine $W = (k^{n + 1})^r$.

::: proposition prop:bzt-linear-section (Sezioni lineari generali) {lean="none: Mathlib has no degree of a projective variety and no general linear sections, so this statement is not there"}
Sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva irriducibile di dimensione $r \ge 1$. Per forme lineari generali $L_1, \dots, L_r$ l'insieme $X \cap V(L_1, \dots, L_r)$ è formato da esattamente $\deg X$ punti. Questo vale in ogni caratteristica.
:::

::: proof
Per $p \in X$ le forme lineari che si annullano in $p$ formano uno spazio $p^\perp$ di dimensione $n$. Sia $p$ liscio su $X$, e sia $\mathbb{T}_pX$ lo spazio tangente proiettivo della @def:tspc-projective, di dimensione $r$. Le forme lineari che si annullano su $\mathbb{T}_pX$ hanno codimensione $r$ in $p^\perp$.

*Scelte cattive.* Siano $L_1, \dots, L_r \in p^\perp$. Diciamo che la scelta è cattiva in $p$ se $p$ è singolare su $X$, oppure se $p$ è liscio e una qualche combinazione $\sum c_iL_i$ con $c \ne 0$ si annulla su $\mathbb{T}_pX$. Mostriamo che le scelte cattive stanno in un sottoinsieme chiuso proprio di $W$, dove $\dim W = (n + 1)r$. Le coppie di un punto singolare $p$ e una scelta di vettori in $(p^\perp)^r$ formano un insieme di dimensione al più $(r - 1) + nr$. Le terne di un punto liscio $p$, un punto $[c] \in \mathbb{P}^{r - 1}$ e una scelta di vettori in $(p^\perp)^r$ con $\sum c_iL_i = 0$ su $\mathbb{T}_pX$ formano un insieme di dimensione $r + (r - 1) + (nr - r)$, perché l'ultima condizione è data da $r$ equazioni lineari indipendenti. Per tutti e due i conteggi applica il @thm:vdim-fibres a ogni componente dell'insieme e alla chiusura della sua immagine con la proiezione che dimentica la scelta. La fibra generale ha la dimensione della componente meno quella dell'immagine. Quindi la dimensione della componente è al più la dimensione della base più la dimensione massima di una fibra. Tutti e due i numeri sono minori di $(n + 1)r$. Così le chiusure delle due immagini in $W$ non sono tutto $W$.

*L'anello locale.* Sia la scelta fuori da queste chiusure, e sia $p \in X$ con $L_i(p) = 0$ per ogni $i$. Allora $p$ è liscio su $X$. Scegli $M$ con $M(p) \ne 0$ e poni $l_i = L_i/M$. Una combinazione degli $L_i$ che si annulla sullo spazio tangente a $X$ in $p$ nel pezzo affine $M \ne 0$ si annulla anche sulla sua chiusura $\mathbb{T}_pX$ (@lem:tspc-chart). Quindi i differenziali degli $l_i$ in $p$ sono linearmente indipendenti sullo spazio tangente. Così $l_1, \dots, l_r$ sono parametri locali in $p$ (@def:tspc-parameters), e per ogni $i$ l'anello $\mathcal{O}_{X, p}/(l_1, \dots, l_i)$ è un anello locale regolare di dimensione $r - i$ (A7, @prop:rlr-quotient). Quindi è un dominio (A7, @thm:rlr-domain).

*Induzione.* Sia $X_i = X \cap V(L_1, \dots, L_i)$. Affermiamo che $X_i$ ha dimensione pura $r - i$ e che i gradi delle sue componenti sommano a $\deg X$. Per $i = 0$ non c'è niente da dimostrare. Supponi che valga per $i - 1$, e sia $Z'$ una componente di $X_{i - 1}$. Ha dimensione $r - i + 1 \ge 1$. Per il @cor:vdim-many-equations ogni componente di $Z' \cap V(L_i, \dots, L_r)$ ha dimensione almeno $0$, e l'insieme contiene un punto $p$. L'ideale $(l_1, \dots, l_{i - 1})$ di $\mathcal{O}_{X, p}$ è primo, e vicino a $p$ il suo insieme degli zeri è $X_{i - 1}$. Quindi è l'ideale di $X_{i - 1}$ in $p$, e $Z'$ è l'unica componente per $p$. Nel quoziente $\mathcal{O}_{Z', p}$ la funzione $l_i$ non è $0$, poiché la dimensione cala di $1$ quando si passa al quoziente. Quindi $L_i$ non è $0$ su $Z'$, e possiamo usare il @thm:bzt-hypersurface per $Z'$ e $L_i$.

Sia $Z$ una componente di $Z' \cap V(L_i)$. Come prima $Z$ contiene un punto $p$ di $V(L_1, \dots, L_r)$. L'anello $\mathcal{O}_{Z', p}/(l_i) = \mathcal{O}_{X, p}/(l_1, \dots, l_i)$ è un dominio. Per l'@eq:bzt-cone-ring la localizzazione di $S/(I(Z') + (L_i))$ in $I(p)$ è ancora un dominio. Quindi la sua localizzazione in $I(Z)$ è un campo, e $i_Z(Z', L_i) = 1$. Inoltre $Z$ non sta in nessun'altra componente di $X_{i - 1}$, poiché $p$ sta solo in $Z'$. Così le componenti di $X_i$ sono le componenti degli insiemi $Z' \cap V(L_i)$, ognuna una volta, e i loro gradi sommano a $\sum_{Z'} \deg Z' = \deg X$.

Per $i = r$ le componenti sono punti, di grado $1$. Quindi ce ne sono $\deg X$.
:::

La cubica sghemba interseca il piano $\sum a_ix_i = 0$ nei punti con $a_0s^3 + a_1s^2t + a_2st^2 + a_3t^3 = 0$. Sono tre punti, a meno che la cubica binaria non abbia un fattore ripetuto.

::: check chk:bzt-degree
1. Una curva irriducibile $X \subset \mathbb{P}^3$ ha $P_X(m) = 4m$. Quali sono la sua dimensione e il suo grado? Quanti punti ha in comune con un piano generale?
2. Sia $X \subset \mathbb{P}^3$ una quadrica liscia e $H$ un piano che la taglia in due rette. Verifica il @thm:bzt-hypersurface per $X$ e $H$.
3. In quanti punti il piano $x_0 = x_3$ interseca la cubica sghemba? Perché la risposta in caratteristica $3$ non contraddice la @prop:bzt-linear-section?
:::
