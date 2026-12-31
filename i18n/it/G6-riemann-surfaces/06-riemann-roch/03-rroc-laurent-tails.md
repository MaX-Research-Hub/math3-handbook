---
title: Code di Laurent e la prima forma
source: content/G6-riemann-surfaces/06-riemann-roch/03-rroc-laurent-tails.md
source_hash: "6f346cd6"
translator: agent
reviewed_by: ""
---

Il conteggio di Riemann parte dai differenziali. Un secondo modo parte direttamente dai poli: scrivi le code di Laurent che una funzione dovrebbe avere, e misura l'ostacolo a trovare la funzione.

## Famiglie di germi

Un germe in $p$ di una funzione meromorfa è una funzione meromorfa su qualche intorno di $p$, e due germi sono uguali se coincidono in un intorno di $p$. In una carta $z$ centrata in $p$ un germe è una serie di Laurent convergente con un numero finito di potenze negative. Ha un ordine in $p$, con $\operatorname{ord}_p 0 = \infty$.

Sia $\mathcal{M}(X)$ il campo delle funzioni meromorfe su $X$. Sia $\mathcal{R}$ l'insieme delle famiglie $r = (r_p)_{p \in X}$, dove $r_p$ è un germe in $p$ di una funzione meromorfa, e $r_p$ è olomorfa in $p$ per ogni $p$ tranne un numero finito. I germi $r_p$ in punti diversi non hanno nulla in comune tra loro. Le famiglie si sommano e si moltiplicano punto per punto, quindi $\mathcal{R}$ è una corona circolare e uno spazio vettoriale complesso. Una funzione $f \in \mathcal{M}(X)$ ha solo un numero finito di poli, quindi i suoi germi formano una famiglia, che indichiamo ancora con $f$. In questo modo $\mathcal{M}(X) \subseteq \mathcal{R}$. Per un divisore $D$ sia
$$ \mathcal{R}(D) = \{ r \in \mathcal{R} : \operatorname{ord}_p r_p \geq - D(p) \text{ per ogni } p \in X \} . $$ {#eq:rroc-families-bounded}
Allora $\mathcal{R}(D) \cap \mathcal{M}(X) = L(D)$. Lo spazio più grande $\mathcal{R}(D)$ chiede la stessa condizione in ogni punto, ma non chiede che i germi siano legati tra loro.

::: definition def:rroc-laurent-tail (Divisore di code di Laurent)
Sia $D$ un divisore su $X$. Un **divisore di code di Laurent** per $D$ è un elemento dello spazio quoziente $\mathcal{T}(D) = \mathcal{R}/\mathcal{R}(D)$.
:::

::: lean def:rroc-laurent-tail
:::

Scegli una carta $z_p$ centrata in ogni $p$. Togliere i termini di ordine almeno $-D(p)$ dal germe $r_p$ non cambia la classe di $r$. Quindi ogni elemento di $\mathcal{T}(D)$ è determinato da esattamente una famiglia di somme finite
$$ \sum_{j < - D(p)} c_{p, j} \, z_p^{\, j} , $$ {#eq:rroc-tail}
di cui tutte tranne un numero finito sono $0$ (@fig:rroc-tails). Per $D = 0$ queste sono le parti principali dei $r_p$. Per $D(p) > 0$ i primi termini di un polo non vengono registrati, e per $D(p) < 0$ vengono registrati anche alcuni termini della parte regolare.

::: figure fig:rroc-tails {fig=g6-rroc-tails width=0.95}
Un divisore di code di Laurent per $D = 2 p_1 - p_2$. In $p_1$ vengono registrati i termini $z^j$ con $j < -2$, in $p_2$ quelli con $j < 1$, e in ogni altro punto, come in $p_3$, quelli con $j < 0$. Un punto pieno è un termine che viene registrato, e un punto vuoto è un termine che viene eliminato.
:::

## La prima coomologia

Una funzione meromorfa $f$ ha le code dei suoi germi. Ci chiediamo quali code si ottengono in questo modo. Questo è il problema di Mittag-Leffler su una superficie compatta. Su $\mathbb{C}$ ogni scelta di parti principali proviene da una funzione (@thm:ent-mittag-leffler). Su $X$ c'è un ostacolo.

::: definition def:rroc-h1 (Prima coomologia)
La **prima coomologia di un divisore** $D$ su $X$ è lo spazio quoziente
$$ H^1(D) = \mathcal{R}/(\mathcal{R}(D) + \mathcal{M}(X)) , $$ {#eq:rroc-h1}
cioè $\mathcal{T}(D)$ modulo le code delle funzioni meromorfe. La sua dimensione, che a prima vista potrebbe essere infinita, si indica con $h^1(D)$.
:::

::: lean def:rroc-h1
:::

La classe di $r$ in $H^1(D)$ è $0$ esattamente quando esiste $f \in \mathcal{M}(X)$ con $\operatorname{ord}_p(r_p - f) \geq - D(p)$ per ogni $p$.

::: example ex:rroc-h1-sphere (La sfera)
Sia $X = \mathbb{P}^1$. Sia $r \in \mathcal{R}$. Somma le sue parti principali nei punti di $\mathbb{C}$ e un polinomio per la parte principale in $\infty$. La somma è una funzione razionale $f$ tale che tutti gli $r_p - f$ sono olomorfi. Quindi $H^1(0) = 0$. Ora sia $D = -2 [0]$. Serve che $r_0 - f$ si annulli con ordine $2$ in $0$. La funzione $f$ è determinata a meno di una costante, quindi possiamo imporre $(r_0 - f)(0) = 0$. Allora il coefficiente di $z$ in $r_0 - f$ è un numero che dipende linearmente da $r$. È $0$ esattamente per $r \in \mathcal{R}(D) + \mathcal{M}(X)$. Quindi $h^1(-2 [0]) = 1$. La famiglia con $r_0 = z$ e $r_p = 0$ per $p \neq 0$ dà una base.
:::

## Due divisori

::: lemma lem:rroc-add-point (Confronto tra due divisori) {lean="none: the proof needs that l(D) is finite, which rests on the degree of a holomorphic map that Mathlib does not have"}
Siano $D \leq E$ divisori su $X$. L'applicazione naturale $H^1(D) \to H^1(E)$ è suriettiva, e il suo nucleo ha dimensione
$$ (\deg E - \deg D) - (l(E) - l(D)) . $$ {#eq:rroc-kernel}
Quindi $h^1(D)$ è finita se e solo se lo è $h^1(E)$, e allora
$$ l(E) - h^1(E) - \deg E = l(D) - h^1(D) - \deg D . $$ {#eq:rroc-invariant}
:::

::: proof
Poiché $\mathcal{R}(D) \subseteq \mathcal{R}(E)$, l'applicazione è ben definita e suriettiva. Il suo nucleo è
$$ \frac{\mathcal{R}(E) + \mathcal{M}(X)}{\mathcal{R}(D) + \mathcal{M}(X)} \cong \frac{\mathcal{R}(E)}{\mathcal{R}(E) \cap (\mathcal{R}(D) + \mathcal{M}(X))} . $$
Sia $r = s + f$ un elemento dello spazio nell'ultimo denominatore, con $s \in \mathcal{R}(D)$ e $f \in \mathcal{M}(X)$. Allora $f = r - s \in \mathcal{R}(E) \cap \mathcal{M}(X) = L(E)$. Quindi questo spazio è $\mathcal{R}(D) + L(E)$, e il nucleo è il quoziente di $\mathcal{R}(E)/\mathcal{R}(D)$ per l'immagine di $L(E)$.

Un elemento di $\mathcal{R}(E)/\mathcal{R}(D)$ è determinato dai coefficienti di $z_p^{\, j}$ con $-E(p) \leq j < -D(p)$. Quindi la sua dimensione è $\sum_p (E(p) - D(p)) = \deg E - \deg D$. L'immagine di $L(E)$ in questo quoziente è $L(E)/L(D)$, poiché $L(E) \cap \mathcal{R}(D) = L(D)$. Questo dimostra l'@eq:rroc-kernel. Il resto segue da $h^1(D) = h^1(E) + \dim(\text{kernel})$.
:::

Per $E = D + p$ la differenza dei gradi è $1$. Quindi quando si aggiunge un punto, che $D$ sia effettivo o no, succede esattamente una di due cose: o $l$ cresce di $1$ e $h^1$ non cambia, oppure $l$ non cambia e $h^1$ cala di $1$. Un nuovo polo dà una nuova funzione, oppure elimina un ostacolo (@fig:rroc-add-point).

::: figure fig:rroc-add-point {fig=g6-rroc-add-point width=0.85}
Il passo da $n \infty$ a $(n + 1) \infty$ su $y^2 = x^5 - 1$. Le barre sopra l'asse mostrano $l(n \infty)$, e le barre sotto l'asse mostrano $h^1(n \infty)$. A ogni passo esattamente una delle due cambia: la barra superiore cresce di un'unità, oppure quella inferiore perde un'unità.
:::

Il lemma non dice che ogni $h^1(D)$ è finito. Per questo serve un divisore per cui lo si sa.

## Il caso D = 0

Per $r \in \mathcal{R}$ e $\omega \in \Omega(X)$ il residuo $\operatorname{Res}_p(r_p \omega)$ è $0$ in ogni $p$ dove $r_p$ è olomorfo. Quindi la somma di questi residui su $X$ è finita.

::: proposition prop:rroc-h1-zero (La prima coomologia di 0) {lean="none: the proof needs the residue theorem on a compact surface and differentials with given singularities, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $g$, e sia $r \in \mathcal{R}$. La classe di $r$ in $H^1(0)$ è $0$ se e solo se
$$ \sum_{p \in X} \operatorname{Res}_p(r_p \, \omega) = 0 \qquad \text{per ogni } \omega \in \Omega(X) . $$ {#eq:rroc-mittag-leffler}
Lo spazio $H^1(0)$ è duale di $\Omega(X)$ rispetto a questo accoppiamento, e $h^1(0) = g$.
:::

::: proof
*Passo 1. Da una coda a una forma.* Sia $S$ l'insieme finito dei punti dove $r_p$ non è olomorfo. Per $p \in S$ scegli dischi di carta chiusi $|z_p| \leq \delta$, disgiunti tra loro, tali che $r_p$ sia meromorfo in un intorno del suo disco senza poli tranne $p$. Sia $\chi_p$ una funzione liscia su $X$ che vale $1$ vicino a $p$ e $0$ fuori dal disco di $p$. Allora
$$ \rho = \sum_{p \in S} \chi_p \, r_p $$ {#eq:rroc-rho}
è una funzione liscia su $X \setminus S$. Vicino a $p \in S$ coincide con la funzione olomorfa $r_p$ escluso $p$, quindi $\bar\partial \rho = 0$ lì. Sia $\eta$ uguale a $\bar\partial \rho$ su $X \setminus S$ e $0$ su $S$. Questa è una forma liscia di tipo $(0, 1)$ su $X$.

*Passo 2. La classe di $r$ è $0$ se e solo se $\eta = \bar\partial F$ per una funzione liscia $F$ su $X$.* Supponi che $r_p - f$ sia olomorfa per ogni $p$, con $f \in \mathcal{M}(X)$. Allora $f$ è olomorfa fuori da $S$. La funzione $F = \rho - f$ è liscia fuori da $S$, e vicino a $p \in S$ vale $r_p - f$, che è olomorfa in $p$. Quindi $F$ è liscia su $X$, e $\bar\partial F = \eta$. Viceversa sia $\eta = \bar\partial F$, e poni $f = \rho - F$ su $X \setminus S$. Lì $\bar\partial f = 0$, quindi $f$ è olomorfa. Vicino a $p \in S$ si ha $\bar\partial F = \eta = 0$, quindi $F$ è olomorfa lì, e $f = r_p - F$. Quindi $f \in \mathcal{M}(X)$, e $r_p - f$ è olomorfa per ogni $p$.

*Passo 3. L'integrale.* Sia $\omega \in \Omega(X)$, e sia $X_\varepsilon$ la superficie $X$ privata dei dischi aperti $|z_p| < \varepsilon$, $p \in S$, con $\varepsilon$ abbastanza piccolo perché sia $\eta = 0$ su questi dischi. Su $X_\varepsilon$ si ha $d(\rho \, \omega) = \bar\partial \rho \wedge \omega$, poiché $d \omega = 0$ e $\partial \rho \wedge \omega = 0$. Il bordo di $X_\varepsilon$ è formato dalle circonferenze $|z_p| = \varepsilon$, e come bordo di $X_\varepsilon$ ognuna è percorsa in senso orario. Per il teorema di Stokes (@eq:sdf-stokes)
$$ \int_X \eta \wedge \omega = \int_{\partial X_\varepsilon} \rho \, \omega = - \sum_{p \in S} \int_{|z_p| = \varepsilon} r_p \, \omega = - 2 \pi i \sum_{p \in X} \operatorname{Res}_p(r_p \, \omega) , $$ {#eq:rroc-residue-integral}
dove le circonferenze nel terzo termine sono percorse in senso antiorario.

*Passo 4. La prima affermazione.* Per il @cor:hodg-dbar, $\eta = \bar\partial F$ per una funzione liscia $F$ se e solo se $\int_X \eta \wedge \omega = 0$ per ogni $\omega \in \Omega(X)$. Con i passi 2 e 3 questo dà l'@eq:rroc-mittag-leffler.

*Passo 5. Dualità.* Per il passo 4 l'applicazione che manda la classe di $r$ nel funzionale $\omega \mapsto \sum_p \operatorname{Res}_p(r_p \, \omega)$ è ben definita e iniettiva da $H^1(0)$ allo spazio duale di $\Omega(X)$. Se non fosse suriettiva, ci sarebbe un $\omega \in \Omega(X)$ non nullo su cui tutti i funzionali dell'immagine sono $0$. Ma prendi un punto qualsiasi $p$, una carta $z$ centrata in $p$, e scrivi $\omega = (a z^k + \cdots) \, dz$ con $a \neq 0$. La famiglia con $r_p = z^{-k - 1}$ e $r_q = 0$ per $q \neq p$ dà il valore $a \neq 0$. Quindi l'applicazione è un isomorfismo, e $h^1(0) = \dim \Omega(X) = g$.
:::

Questo risolve il problema di Mittag-Leffler per le parti principali, e mantiene una promessa della Sezione 3.6.

::: corollary cor:rroc-mittag-leffler (Parti principali su una superficie compatta) {lean="none: the proof uses that the first cohomology of the divisor 0 is zero, which needs the residue theorem on a compact surface that Mathlib does not have"}
Siano date delle parti principali in un numero finito di punti $p_1, \dots, p_k$ di $X$, mediante dei germi $r_1, \dots, r_k$. Esiste una funzione meromorfa su $X$ con queste parti principali, e senza altri poli, se e solo se $\sum_i \operatorname{Res}_{p_i}(r_i \, \omega) = 0$ per ogni $\omega \in \Omega(X)$. È unica a meno di una costante additiva.
:::

::: proof
La famiglia con i germi $r_i$ in $p_i$, e $0$ altrove, ha classe $0$ in $H^1(0)$ esattamente quando esiste una funzione di questo tipo. La differenza di due soluzioni è olomorfa su $X$, quindi è costante.
:::

Quindi $g$ condizioni lineari sulle parti principali sono necessarie e sufficienti. Su $\mathbb{C}/\Lambda$ ce n'è una, per $\omega = dz$: la somma dei residui delle funzioni $r_i$ nella coordinata $z$ è $0$.

## La prima forma

::: theorem thm:rroc-first-form (Riemann-Roch, prima forma) {lean="none: the proof uses that the first cohomology of the divisor 0 is zero, which needs the residue theorem on a compact surface that Mathlib does not have"}
Sia $D$ un divisore su una superficie di Riemann compatta $X$ di genere $g$. Allora $h^1(D)$ è finito, e
$$ l(D) - h^1(D) = \deg D + 1 - g . $$ {#eq:rroc-first-form}
:::

::: proof
Per $D = 0$ si ha $l(0) - h^1(0) = 1 - g$ per la @prop:rroc-h1-zero. Sia $D$ un divisore qualsiasi, e sia $E$ il divisore con $E(p) = \max(D(p), 0)$. Allora $0 \leq E$ e $D \leq E$. Per il @lem:rroc-add-point con $0 \leq E$, $h^1(E)$ è finito e l'@eq:rroc-first-form vale per $E$. Per lo stesso lemma con $D \leq E$, $h^1(D)$ è finito e l'@eq:rroc-first-form vale per $D$.
:::

Poiché $h^1(D) \geq 0$, la disuguaglianza di Riemann @eq:rroc-riemann-inequality ora vale per ogni divisore $D$, effettivo o no. L'eccesso di $l(D)$ su $\deg D + 1 - g$ è $h^1(D)$. Conta gli ostacoli. La sezione successiva lo calcola mediante i differenziali.

::: check chk:rroc-laurent-tails
1. Dimostra che $H^1(D) = 0$ per ogni divisore $D$ su $\mathbb{P}^1$ con $\deg D \geq -1$.
2. Su $\mathbb{C}/\Lambda$ sia $r$ con germe $1/z$ in $0$ e $0$ altrove. Dimostra che la sua classe in $H^1(0)$ non è $0$, mentre la sua classe in $H^1([0])$ è $0$.
3. Sia $D \leq E$ e $h^1(D) = 0$. Dimostra che $h^1(E) = 0$ e $l(E) - l(D) = \deg E - \deg D$.
:::
