---
title: La cubica sghemba e i punti in posizione generale
source: content/G7-algebraic-varieties/02-projective-varieties/07-pvar-twisted-cubic.md
source_hash: "15ce27c4"
translator: agent
reviewed_by: ""
---

## La cubica sghemba

La conica di rango $3$ è l'immagine di $[s : t] \mapsto [s^2 : st : t^2]$. Prendi un grado in più, e la retta si piega fuori da ogni piano.

::: definition def:pvar-twisted-cubic (Cubica sghemba)
La **cubica sghemba** è l'insieme
$$ C = \{ [s^3 : s^2t : st^2 : t^3] : [s : t] \in \mathbb{P}^1 \} \subset \mathbb{P}^3 . $$
L'immagine di $C$ mediante un'applicazione proiettiva di $\mathbb{P}^3$ è anch'essa detta cubica sghemba.
:::

::: lean def:pvar-twisted-cubic
:::

Un fattore $\lambda$ su $s$ e $t$ dà il fattore $\lambda^3$ sulle quattro coordinate, e queste non sono tutte $0$. Nel pezzo $x_0 \ne 0$ poni $s = 1$, e $C$ è la curva affine $(t, t^2, t^3)$ dell'@ex:pvar-extra-line. L'unico altro punto è $[0 : 0 : 0 : 1]$, per $s = 0$ (@fig:pvar-twisted).

::: figure fig:pvar-twisted {fig=g7-pvar-twisted width=0.55}
I punti reali della cubica sghemba nel pezzo $x_0 = 1$, la curva $(t, t^2, t^3)$ per $-1 \le t \le 1$, dentro una scatola. Le curve grigie sono le sue ombre su due pareti e sul pavimento: $x_2 = x_1^2$, $x_3 = x_1^3$ e $x_3^2 = x_2^3$.
:::

I punti di $C$ soddisfano tre equazioni di grado $2$:
$$ Q_1 = x_0x_2 - x_1^2 , \qquad Q_2 = x_0x_3 - x_1x_2 , \qquad Q_3 = x_1x_3 - x_2^2 . $$ {#eq:pvar-three-quadrics}

::: proposition prop:pvar-twisted-cubic (Equazioni della cubica sghemba) {lean="none: Mathlib has no projective closure, and the ideal of the twisted cubic needs a computation with polynomial ideals that Mathlib does not give"}
1. $C = V(Q_1, Q_2, Q_3)$, quindi $C$ è una varietà proiettiva.
2. $C$ è la chiusura proiettiva della curva affine $\{ (t, t^2, t^3) : t \in k \}$.
3. $I(C) = (Q_1, Q_2, Q_3)$.
:::

::: proof
1. Poni $x_i = s^{3 - i}t^i$. Tutte e tre le forme diventano $0$, quindi $C \subseteq V(Q_1, Q_2, Q_3)$. Viceversa, sia $p = [a_0 : a_1 : a_2 : a_3]$ uno zero comune. Se $a_0 \ne 0$, possiamo supporre $a_0 = 1$. Allora $a_2 = a_1^2$ e $a_3 = a_1a_2 = a_1^3$, quindi $p$ è il punto di $C$ con $[s : t] = [1 : a_1]$. Se $a_0 = 0$, allora $Q_1$ dà $a_1 = 0$ e $Q_3$ dà $a_2 = 0$. Quindi $p = [0 : 0 : 0 : 1]$, che è il punto con $s = 0$.
2. Sia $X$ la curva affine. L'insieme $C$ è chiuso per la parte 1 e contiene $X$, quindi $\overline{X} \subseteq C$. L'insieme $C$ ha un punto in più di $X$. Sia $F$ una forma di grado $d$ che si annulla su $X$. Allora $F(s^3, s^2t, st^2, t^3)$ è una forma in $s$ e $t$ che si annulla in tutti i punti $[1 : t]$. Questi sono infiniti zeri, quindi è il polinomio nullo (@prop:pvar-line-hypersurface). Così $F$ si annulla anche nell'ultimo punto, e $C \subseteq \overline{X}$.
3. Questo è l'@exr:pvar-cubic-ideal.
:::

::: example ex:pvar-planes-cubic (I piani incontrano la cubica in al più tre punti)
Un piano $c_0x_0 + c_1x_1 + c_2x_2 + c_3x_3 = 0$ incontra $C$ dove $c_0s^3 + c_1s^2t + c_2st^2 + c_3t^3 = 0$. Questa è una forma non nulla di grado $3$ in due variabili, quindi per la @prop:pvar-line-hypersurface ha almeno uno e al più tre zeri. Il piano $x_3 = x_1$ dà $t^3 - s^2t = t(t - s)(t + s)$, quindi incontra $C$ nei punti con $t/s = 0$, $1$ e $-1$.
:::

Una retta in $\mathbb{P}^3$ è determinata da due equazioni. Ma nessuna coppia delle nostre tre quadriche basta, e la @fig:pvar-two-quadrics mostra che cosa hanno in comune la prima e la terza.

::: proposition prop:pvar-two-quadrics (Due delle tre quadriche) {lean="none: the zero sets of two of the three quadrics are a computation with points of P^3 that Mathlib does not give as a short proof"}
$$ V(Q_1, Q_2) = C \cup \{ x_0 = x_1 = 0 \} , \quad V(Q_1, Q_3) = C \cup \{ x_1 = x_2 = 0 \} , \quad V(Q_2, Q_3) = C \cup \{ x_2 = x_3 = 0 \} . $$
Nessuna delle tre rette è contenuta in $C$.
:::

::: proof
Per la parte 1 della @prop:pvar-twisted-cubic, $C$ è contenuta in tutti e tre gli insiemi, e ogni retta è contenuta nel suo, come si vede dalle equazioni. Una retta contenuta in $C$ sta in un piano, contro l'@ex:pvar-planes-cubic. Ora prendi uno zero comune $a$ delle due forme.

- Sia $Q_1(a) = Q_2(a) = 0$. Se $a_0 \ne 0$, allora $a \in C$ come nella dimostrazione della @prop:pvar-twisted-cubic, che usava solo queste due forme. Se $a_0 = 0$, allora $a_1^2 = 0$, e $a$ sta sulla retta.
- Sia $Q_1(a) = Q_3(a) = 0$. Allora $a_1^2a_2^2 = a_0a_2 \cdot a_1a_3$, quindi $a_1a_2(a_1a_2 - a_0a_3) = 0$. Se $a_1a_2 \ne 0$, allora $Q_2(a) = 0$ e $a \in C$. Se $a_1 = 0$, allora $Q_3$ dà $a_2 = 0$. Se $a_2 = 0$, allora $Q_1$ dà $a_1 = 0$. In tutti e due i casi $a$ sta sulla retta.
- Il caso $Q_2(a) = Q_3(a) = 0$ è il primo dopo il cambio di coordinate $x_i \mapsto x_{3 - i}$, che scambia $Q_1$ e $Q_3$ e lascia invariate $Q_2$ e $C$.
:::

::: figure fig:pvar-two-quadrics {fig=g7-pvar-two-quadrics width=0.55}
Le quadriche $x_2 = x_1^2$ e $x_1x_3 = x_2^2$ nel pezzo $x_0 = 1$. Si incontrano nella cubica sghemba, disegnata in grassetto, e nella retta verticale $x_1 = x_2 = 0$. La prima superficie è un cilindro su una parabola, e la seconda è un cono con vertice nell'origine.
:::

Due polinomi $f, g \in I(C)$ non generano mai $I(C)$. Questo ideale è omogeneo. Non contiene una costante non nulla, e per l'@ex:pvar-planes-cubic nessuna forma non nulla di grado $1$, quindi tutte le parti di $f$ e $g$ hanno grado almeno $2$. La parte di grado $2$ di $af + bg$ è $a(0)f_2 + b(0)g_2$. Queste forme generano uno spazio di dimensione al più $2$, e $Q_1, Q_2, Q_3$ sono indipendenti.

## Punti in posizione lineare generale

::: definition def:pvar-general-position (Posizione lineare generale)
Sia $n \ge 1$. $m \ge n + 1$ punti di $\mathbb{P}^n$ sono **punti in posizione lineare generale** se non ce ne sono $n + 1$ che stanno su uno stesso iperpiano. In altre parole, $n + 1$ qualsiasi dei loro vettori di coordinate formano una base di $k^{n + 1}$.
:::

::: lean def:pvar-general-position
:::

Su $\mathbb{P}^1$ questo significa che i punti sono distinti. In $\mathbb{P}^2$ significa che non ce ne sono tre su una retta. Per l'@ex:pvar-planes-cubic ogni insieme di almeno quattro punti della cubica sghemba è in posizione lineare generale in $\mathbb{P}^3$.

::: proposition prop:pvar-frames (Spostare punti) {lean="none: Mathlib has no projective maps of P^n, so the unique map that moves n + 2 points in general position has no statement there"}
Sia $n \ge 1$, e siano $p_0, \dots, p_{n + 1}$ e $q_0, \dots, q_{n + 1}$ due elenchi di $n + 2$ punti di $\mathbb{P}^n$ in posizione lineare generale. Esiste esattamente un'applicazione proiettiva $T$ tale che $T(p_i) = q_i$ per ogni $i$.
:::

::: proof
L'@exr:pvar-frames dimostra che ne esiste al più una. Qui ne costruiamo una. Sia $e_0, \dots, e_n$ la base standard e $u = e_0 + \dots + e_n$. Basta trovare un'applicazione proiettiva che porti $[e_0], \dots, [e_n], [u]$ in $p_0, \dots, p_{n + 1}$. Poi facciamo lo stesso per i $q_i$, e componiamo la seconda applicazione con l'inversa della prima.

Scegli vettori $a_i$ con $p_i = [a_i]$. I vettori $a_0, \dots, a_n$ formano una base, quindi $a_{n + 1} = c_0a_0 + \dots + c_na_n$ con $c_i \in k$. Se qualche $c_i$ è $0$, allora $a_{n + 1}$ e gli $n$ vettori $a_j$ con $j \le n$ e $j \ne i$ sono dipendenti, contro l'ipotesi. Quindi tutti i $c_i \ne 0$. La matrice $A$ con colonne $c_0a_0, \dots, c_na_n$ è invertibile, e $Ae_i = c_ia_i$, $Au = a_{n + 1}$. Quindi $[e_i] \mapsto p_i$ e $[u] \mapsto p_{n + 1}$.
:::

Su $\mathbb{P}^1$ la proposizione dice che ogni terna di punti distinti si può portare in ogni altra terna.

## La conica per cinque punti

Una forma di grado $2$ in $x, y, z$ ha sei coefficienti, e una condizione $Q(p) = 0$ è un'equazione lineare per essi. Quindi cinque punti dovrebbero determinare una conica. E lo fanno, con un'eccezione.

::: proposition prop:pvar-five-points (Conica per cinque punti) {lean="none: Mathlib has no count of the conditions that five points put on a conic, which needs the linear algebra of the space of quadratic forms in three variables"}
Siano $p_1, \dots, p_5$ cinque punti distinti di $\mathbb{P}^2$, senza quattro punti su una stessa retta. Allora esiste esattamente una conica per i cinque punti: a meno di un fattore costante esiste esattamente una forma non nulla $Q$ di grado $2$ con $Q(p_i) = 0$ per ogni $i$. Se inoltre non ci sono tre punti su una retta, allora $Q$ è irriducibile.
:::

::: proof
Le forme di grado $2$ formano uno spazio di dimensione $6$ per l'@eq:pvar-dim-forms. Cinque equazioni lineari lasciano uno spazio di dimensione almeno $1$, quindi esiste una forma $Q \ne 0$.

*Tre punti su una retta.* Siano $p_1, p_2, p_3$ sulla retta $\ell = 0$, e sia $Q$ una forma non nulla qualsiasi di grado $2$ che si annulla nei cinque punti. Su questa retta $Q$ ha almeno tre zeri, più del suo grado, quindi si annulla su tutta la retta. In coordinate con $\ell = x$, una forma che si annulla per $x = 0$ è divisibile per $x$. Quindi $Q = \ell m$ con una forma lineare $m$. I punti $p_4$ e $p_5$ non stanno su $\ell = 0$, perché non ci sono quattro punti su una retta. Quindi $m$ si annulla in $p_4$ e $p_5$, ed è l'equazione della retta per essi, a meno di un fattore. Quindi $Q$ è unica a meno di un fattore.

*Mai tre punti su una retta.* Supponi che $Q$ e $Q'$ si annullino nei cinque punti e non siano proporzionali. Sia $\ell = 0$ la retta per $p_1$ e $p_2$, e scegli un terzo punto $p$ su di essa. La condizione $aQ(p) + bQ'(p) = 0$ è un'equazione lineare in $(a, b)$, dove si calcola con un vettore di coordinate fissato di $p$. Ha una soluzione $(a, b) \ne (0, 0)$. La forma $R = aQ + bQ'$ non è $0$, e ha i tre zeri $p_1, p_2, p$ sulla retta. Come prima, $R = \ell m$. I punti $p_3, p_4, p_5$ non stanno su $\ell = 0$, quindi stanno sulla retta $m = 0$. Ma non ci sono tre punti su una retta, una contraddizione.

Se $Q$ è un prodotto di due forme lineari, allora i cinque punti stanno su due rette, e tre di essi stanno su una delle due. Quindi se non ci sono tre punti su una retta, $Q$ è irriducibile.
:::

L'ipotesi serve davvero. Se $p_1, \dots, p_4$ stanno sulla retta $\ell = 0$, allora ogni conica $\ell m = 0$ con $m(p_5) = 0$ passa per i cinque punti, e ci sono infinite rette $m$ di questo tipo.

::: example ex:pvar-five-points (Una conica per cinque punti)
Prendi $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[0 : 0 : 1]$, $[1 : 1 : 1]$ e $[1 : 2 : 3]$. I primi tre punti dicono che $x^2$, $y^2$ e $z^2$ hanno coefficiente $0$. Quindi $Q = axy + byz + cxz$, e gli altri due punti danno
$$ a + b + c = 0 , \qquad 2a + 6b + 3c = 0 . $$
Sostituisci $c = -a - b$ nella seconda equazione: $-a + 3b = 0$. Con $b = 1$ ottieni $a = 3$ e $c = -4$, quindi
$$ Q = 3xy + yz - 4xz . $$ {#eq:pvar-five}
Nel pezzo $z = 1$ la conica è $y = 4x/(3x + 1)$, un'iperbole che passa per $(0, 0)$, $(1, 1)$ e $(\tfrac13, \tfrac23)$. I suoi due punti all'infinito sono i primi due dell'elenco (@fig:pvar-five).
:::

::: figure fig:pvar-five {fig=g7-pvar-five width=0.95}
La conica $3xy + yz - 4xz = 0$ per cinque punti. (a) Il pezzo $z = 1$: tre dei punti sono visibili, e gli altri due sono all'infinito nelle direzioni degli assi. (b) Il punto $[x : y : z]$ è disegnato nel centro di massa delle masse $x, y, z$ nei vertici $A, B, C$ di un triangolo, e tutti e cinque i punti sono visibili.
:::

In (b) il centro di massa non cambia quando moltiplichiamo tutte e tre le masse per un numero, quindi dipende solo dal punto $[x : y : z]$. Una massa può essere negativa, e allora il punto è fuori dal triangolo. La retta all'infinito di questa figura è $x + y + z = 0$.

::: check chk:pvar-twisted-cubic
1. In quali punti il piano $x_0 = x_3$ incontra la cubica sghemba su $\mathbb{C}$?
2. I punti $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[1 : 1 : 0]$ e $[0 : 0 : 1]$ sono in posizione lineare generale in $\mathbb{P}^2$?
3. Trova la conica per $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[1 : 1 : 0]$, $[0 : 0 : 1]$ e $[1 : 1 : 1]$.
:::
