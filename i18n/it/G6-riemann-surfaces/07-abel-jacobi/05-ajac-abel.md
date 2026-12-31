---
title: Il teorema di Abel
source: content/G6-riemann-surfaces/07-abel-jacobi/05-ajac-abel.md
source_hash: "21ea0880"
translator: agent
reviewed_by: ""
---

Un divisore di grado $0$ è principale esattamente quando la sua immagine nella jacobiana è $0$. La dimostrazione di un'implicazione fa muovere il divisore di $f - t$ al variare di $t$. La dimostrazione dell'altra costruisce la funzione a partire dai cammini.

## Una somma su una fibra

Sia $f$ una funzione meromorfa non costante su $X$ di grado $d$, cioè un'applicazione olomorfa $f \colon X \to \mathbb{P}^1$ di grado $d$ (@prop:rsurf-meromorphic-maps, @thm:brc-degree). Per $t \in \mathbb{P}^1$ sia $f^*[t]$ il divisore dei punti sopra $t$, ognuno con la sua molteplicità. È effettivo di grado $d$, e $\operatorname{div} f = f^*[0] - f^*[\infty]$. La @fig:ajac-trace mostra come i $d$ punti si muovono al variare di $t$.

::: figure fig:ajac-trace {fig=g6-ajac-trace width=0.95}
I divisori $f^*[t]$ per la funzione $f = \wp'$ di grado $3$ su un toro quadrato. (a) I valori $t$ percorrono un cammino nel piano, dal punto alla freccia. (b) I tre punti di $f^*[t]$ si muovono sul toro, ognuno lungo una curva. La curva tratteggiata esce dal quadrato a destra e rientra a sinistra. La loro somma nel gruppo del toro è $0$ a ogni istante.
:::

::: proposition prop:ajac-trace (La somma su una fibra è costante) {lean="none: the proof uses the Abel-Jacobi map and the degree of a holomorphic map, which Mathlib does not have"}
Per una funzione meromorfa non costante $f$ su $X$ il punto $A(f^*[t]) \in \operatorname{Jac} X$ è lo stesso per ogni $t \in \mathbb{P}^1$.
:::

::: proof
Sia $\Phi(t) = A(f^*[t])$.

*Continuità.* Sia $t_0 \in \mathbb{P}^1$ e siano $p_1, \dots, p_r$ i punti sopra $t_0$, con molteplicità $m_1, \dots, m_r$. Per il @thm:rsurf-local-normal-form esistono dischi piccoli e disgiunti $U_i$ attorno a ogni $p_i$ su cui $f$ è l'applicazione $w \mapsto w^{m_i}$ in carte attorno a $p_i$ e a $t_0$. Per $t \neq t_0$ vicino a $t_0$, il disco $U_i$ contiene esattamente $m_i$ punti sopra $t$, ognuno con molteplicità $1$. Sono $\sum_i m_i = d$ punti, quindi non ce ne sono altri. Per $t \to t_0$, gli $m_i$ punti in $U_i$ tendono a $p_i$. Poiché $A$ è continua, $\Phi(t) \to \sum_i m_i A(p_i) = \Phi(t_0)$.

*Olomorfia.* Se $t_0$ non è un punto di diramazione, tutti gli $m_i$ valgono $1$ e vicino a $t_0$ i punti sopra $t$ sono $g_1(t), \dots, g_d(t)$ con inverse locali olomorfe $g_i$ di $f$. Quindi $\Phi = \sum_i A \circ g_i$ è olomorfa vicino a $t_0$. I punti di diramazione sono in numero finito. Vicino a un punto di diramazione $t_0$, l'applicazione continua $\Phi$ assume valori in una piccola palla di $\operatorname{Jac} X$, che è una carta. In questa carta $\Phi$ è un vettore di $g$ funzioni continue che sono olomorfe per $t \neq t_0$. Per il @thm:laur-riemann-removable sono olomorfe anche in $t_0$.

*Sollevamento.* $\mathbb{P}^1$ è semplicemente connessa e $\mathbb{C}^g \to \operatorname{Jac} X$ è un rivestimento. Per il @cor:covr-simply-connected-lift l'applicazione $\Phi$ si solleva a un'applicazione continua $\tilde\Phi \colon \mathbb{P}^1 \to \mathbb{C}^g$, che è olomorfa, poiché il rivestimento è localmente biolomorfo. Per il @thm:rsurf-compact-constant le sue $g$ componenti sono costanti.
:::

Quindi $A(\operatorname{div} f) = A(f^*[0]) - A(f^*[\infty]) = 0$. Nel linguaggio degli integrali: se $\gamma_1, \dots, \gamma_d$ sono cammini dai poli di $f$ agli zeri, allora $\sum_k \int_{\gamma_k} \omega$ è un periodo di $\omega$, per ogni $\omega \in \Omega(X)$.

## Funzioni quasi olomorfe

Per l'altra implicazione costruiamo prima una funzione liscia con gli zeri e i poli giusti, e poi la correggiamo. È la via di Forster [@forster1981].

::: lemma lem:ajac-weak-solution (Una funzione liscia per un cammino) {lean="none: the proof builds a smooth function with given logarithmic jumps along a path from cutoff functions in charts, and Mathlib has no such construction"}
Sia $\gamma$ un cammino su $X$ da $q$ a $p$. Esiste una funzione liscia $\psi \colon X \setminus \{p, q\} \to \mathbb{C} \setminus \{0\}$ con le proprietà seguenti.

1. Se $p \neq q$ e $z$ è una carta in $p$ o in $q$ che vale $0$ lì, allora $\psi = z u$ vicino a $p$ e $\psi = z^{-1} u$ vicino a $q$, dove $u$ è liscia e non è $0$. Se $p = q$, allora $\psi$ si estende a una funzione liscia senza zeri su $X$.
2. La forma $\bar\partial \psi / \psi$ si estende a una forma liscia di tipo $(0, 1)$ su $X$, e per ogni $\omega \in \Omega(X)$
$$ \int_X \frac{\bar\partial \psi}{\psi} \wedge \omega = 2 \pi i \int_\gamma \omega . $$ {#eq:ajac-weak-integral}
:::

::: proof
*Un cammino in un disco.* Supponi che $\gamma$ stia in un disco di carta $U$, che la carta manda su $|z| < 1$. Indica ancora con $p$ e $q$ i valori di $z$ e scegli $r < 1$ con $|p|, |q| < r$. Per $|z| > r$ la funzione $\ell(z) = \operatorname{Log}(1 - p/z) - \operatorname{Log}(1 - q/z)$ è olomorfa, e $e^{\ell(z)} = (z - p)/(z - q)$. Sia $\chi$ una funzione liscia su $U$ con $\chi = 1$ per $|z| \leq r'$ e $\chi = 0$ per $|z| \geq r''$, dove $r < r' < r'' < 1$. Poni
$$ \psi = \frac{z - p}{z - q} \ \text{ per } |z| \leq r' , \qquad \psi = e^{\chi \ell} \ \text{ per } r < |z| < 1 , \qquad \psi = 1 \ \text{ fuori da } U . $$ {#eq:ajac-weak-psi}
Le parti coincidono dove si sovrappongono. La proprietà 1 è chiara dalla prima parte, dove $\psi$ è meromorfa. Quindi lì $\bar\partial \psi = 0$, e $\bar\partial\psi/\psi$ è liscia dopo l'estensione per $0$ in $p$ e $q$.

Sia $\omega = dF$ su $U$, con $F$ olomorfa. La forma $\partial\psi/\psi \wedge \omega$ è $0$, poiché tutti e due i fattori hanno tipo $(1, 0)$. Quindi $\frac{\bar\partial \psi}{\psi} \wedge \omega = \frac{d\psi}{\psi} \wedge dF = - d\big( F \, \frac{d\psi}{\psi} \big)$ su $U \setminus \{p, q\}$, poiché $d\psi/\psi$ è chiusa. Integra su $U$ privato di due dischi piccoli attorno a $p$ e $q$. La forma è $0$ vicino al bordo di $U$, e le circonferenze attorno a $p$ e $q$ sono percorse in senso orario come parti del bordo. Se $p \neq q$, il risultato è il limite degli integrali di $F \, d\psi/\psi$ sulle due piccole circonferenze in senso antiorario. Poiché lì $d\psi/\psi = \frac{dz}{z - p} - \frac{dz}{z - q}$, il limite è $2 \pi i (F(p) - F(q)) = 2 \pi i \int_\gamma \omega$. Se $p = q$, allora $\psi = 1$, e tutti e due i membri valgono $0$.

*Un cammino generale.* Dividi $\gamma$ in cammini $\gamma_1, \dots, \gamma_m$, ognuno in un disco di carta, e sia $\psi$ il prodotto delle loro funzioni $\psi_1, \dots, \psi_m$. Il punto fra due parti consecutive dà un fattore $z u$ e un fattore $z^{-1} u'$ con $u, u'$ lisce e non nulle. Lì $\psi$ si estende a una funzione liscia non nulla. Se $\gamma$ è chiuso, lo stesso vale in $p = q$. Le forme $\bar\partial\psi_k/\psi_k$ e gli integrali si sommano, quindi la proprietà 2 vale.
:::

## Il teorema

::: theorem thm:ajac-abel (Teorema di Abel) {lean="none: the proof needs the Abel-Jacobi map and the Hodge decomposition, which Mathlib does not have"}
Sia $D$ un divisore di grado $0$ su una superficie di Riemann compatta $X$. Esiste una funzione meromorfa $f$ su $X$ con $\operatorname{div} f = D$ se e solo se $A(D) = 0$ in $\operatorname{Jac} X$.
:::

Questo è il **teorema di Abel per le superfici di Riemann compatte**.

::: proof
*Necessità.* Se $f$ è costante, allora $D = 0$ e $A(D) = 0$. Altrimenti usa la @prop:ajac-trace per $t = 0$ e $t = \infty$.

*Sufficienza.* Supponi $A(D) = 0$.

*Passo 1. Cammini senza integrali.* Scrivi $D = \sum_{k=1}^n (p_k - q_k)$ e scegli i cammini $\gamma_k$ da $q_k$ a $p_k$. Per l'@eq:ajac-chain, $\sum_k \Pi(\gamma_k) \in \Lambda$. Quindi esiste una classe $c \in H_1(X, \mathbb{Z})$ con $\sum_k \Pi(\gamma_k) = \Pi(c)$. Poiché $X$ è connessa, $-c$ è la classe di un cammino chiuso $\gamma_0$. Allora
$$ \sum_{k=0}^n \int_{\gamma_k} \omega = 0 \qquad \text{per ogni } \omega \in \Omega(X) , $$ {#eq:ajac-zero-integrals}
prima per la base $\omega_1, \dots, \omega_g$ e poi per ogni $\omega$ per linearità.

*Passo 2. Una soluzione liscia.* Sia $\psi$ il prodotto delle funzioni del @lem:ajac-weak-solution relative a $\gamma_0, \dots, \gamma_n$. Vicino a un punto $p$, con una carta $z$ tale che $z(p) = 0$, vale $z^{D(p)} u$ con $u$ liscia e non nulla. La forma $\eta = \bar\partial\psi/\psi$ è liscia su $X$, e per l'@eq:ajac-weak-integral e l'@eq:ajac-zero-integrals si ha $\int_X \eta \wedge \omega = 0$ per ogni $\omega \in \Omega(X)$.

*Passo 3. La correzione.* Per il @cor:hodg-dbar esiste una funzione liscia $G$ su $X$ con $\bar\partial G = \eta$. Poni $f = e^{-G} \psi$. Fuori dal supporto di $D$ questa funzione è liscia e non nulla, e $\bar\partial f = e^{-G} (\bar\partial\psi - \psi \, \bar\partial G) = 0$. Quindi $f$ è olomorfa lì. Vicino a un punto $p$ del supporto, $z^{-D(p)} f = e^{-G} u$ è limitata e olomorfa per $z \neq 0$, quindi è olomorfa in $p$ per il @thm:laur-riemann-removable. Non è nulla in $p$. Quindi $f$ ha ordine $D(p)$ in $p$, e $\operatorname{div} f = D$.
:::

Il reticolo entra in gioco nel Passo 1: il cammino $\gamma_0$ cambia $\psi$ senza cambiare il divisore. Una dimostrazione più vecchia della sufficienza prende un differenziale del terzo tipo con i residui $D(p)$ (@thm:hodg-singularities) e ne corregge i periodi, così che diventi $df/f$ (@eq:sdf-residue-log). L'@exr:ajac-reciprocity porta a questa dimostrazione.

::: example ex:ajac-abel-torus (Due casi)
1. Su $\mathbb{P}^1$ la jacobiana è un punto, e ogni divisore di grado $0$ è principale. Su $\mathbb{C}/\Lambda$ il teorema è la @prop:divl-torus-classes.
2. Su $y^2 = x^5 - 1$, con $w_k = (\zeta^k, 0)$, la funzione $y$, che ha divisore $w_0 + \dots + w_4 - 5\infty$, dà $A(w_0) + \dots + A(w_4) = 0$. Nessuna somma su un sottoinsieme proprio non vuoto $S$ dei cinque punti è $0$. Infatti se $\sum_{k \in S} A(w_k) = 0$ e $m = |S|$, allora una funzione $f$ ha divisore $\sum_{k \in S} w_k - m \infty$. Per $m \leq 2$ appartiene a $L(2\infty)$. Il differenziale $dx/y$ ha divisore $2\infty$, quindi $l(2\infty) = l(K) = 2$, e $1, x$ è una base. Quindi $f$ è un multiplo di $x - c$ per qualche $c$. I suoi zeri sono un punto di ramificazione contato due volte oppure due punti che non sono di ramificazione, quindi non sono $S$. Per $m = 3, 4$ usa il complementare di $S$, poiché la somma sui cinque punti è $0$.
:::

## L'embedding

::: theorem thm:ajac-embedding (Embedding di Abel-Jacobi) {lean="none: the proof uses the theorem of Abel on compact surfaces, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $g \geq 1$. L'applicazione di Abel-Jacobi $A \colon X \to \operatorname{Jac} X$ è un'immersione olomorfa iniettiva, ed è un omeomorfismo sulla sua immagine.
:::

::: proof
Supponi che $A(p) = A(q)$ con $p \neq q$. Allora $A(p - q) = 0$ e, per il @thm:ajac-abel, esiste una funzione $f$ con $\operatorname{div} f = p - q$. Ha un solo polo, di ordine $1$, quindi $X$ è biolomorfa a $\mathbb{P}^1$ per il @cor:brc-simple-pole. Questo contraddice $g \geq 1$. Quindi $A$ è iniettiva. È un'immersione per l'@eq:ajac-derivative. Un'applicazione continua iniettiva da uno spazio compatto a uno spazio di Hausdorff è un omeomorfismo sulla sua immagine (@thm:tcpt-homeomorphism).
:::

::: check chk:ajac-abel
1. Sia $X = \mathbb{C}/\Lambda$ e $f = \wp$. Verifica la @prop:ajac-trace per $f$ con un argomento diretto.
2. Nel Passo 2 della dimostrazione del @thm:ajac-abel, quale proprietà di $\psi$ viene a mancare se si omette il cammino $\gamma_0$?
3. Sia $D = 2p - 2q$ su una superficie di genere $g \geq 1$ con $p \neq q$ e $A(D) = 0$. Che cosa puoi dire del grado della funzione $f$ del teorema, e di $X$ se $g \geq 2$?
:::
