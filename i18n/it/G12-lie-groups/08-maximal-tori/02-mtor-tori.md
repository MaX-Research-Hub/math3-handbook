---
title: Tori
source: content/G12-lie-groups/08-maximal-tori/02-mtor-tori.md
source_hash: "9c42fcf3"
translator: agent
reviewed_by: ""
---

Per toro intendiamo un gruppo di Lie isomorfo a $U(1)^r$ per un qualche $r \ge 0$. Per il @thm:gexp-abelian questi sono i gruppi di Lie abeliani compatti e connessi. Il gruppo banale è il toro con $r = 0$.

## Retinati e caratteri

Sia $T$ un toro con algebra di Lie $\mathfrak{t}$ di dimensione $r$. Per il @thm:gexp-abelian l'applicazione $\exp \colon \mathfrak{t} \to T$ è un omomorfismo suriettivo su $T$ con nucleo discreto. Per un gruppo di matrici unitarie gli elementi di $\mathfrak{t}$ hanno autovalori immaginari. È quindi meglio lavorare con lo spazio vettoriale reale $i\mathfrak{t} \subset \mathfrak{t}_{\mathbb{C}}$, dove gli autovalori sono reali. Poni
$$ X_*(T) = \{ H \in i\mathfrak{t} : \exp(2\pi iH) = e \} , \qquad X^*(T) = \{ \lambda \in i\mathfrak{t}^* : \lambda(H) \in \mathbb{Z} \text{ per ogni } H \in X_*(T) \} . $$ {#eq:mtor-lattices}
Qui $i\mathfrak{t}^*$ è lo spazio delle applicazioni lineari $\lambda \colon \mathfrak{t}_{\mathbb{C}} \to \mathbb{C}$ a valori reali su $i\mathfrak{t}$. Per $T = U(1)^r$ il primo insieme è formato dalle matrici diagonali a elementi interi. Quindi $X_*(T)$ ha una base $H_1, \dots, H_r$ che è anche una base di $i\mathfrak{t}$, e $X^*(T)$ è l'insieme dei $\lambda$ con valori interi $m_j = \lambda(H_j)$. Gli elementi di $X_*(T)$ sono i [coratteri]{.idx} di $T$: un $H$ di questo tipo dà l'omomorfismo $e^{is} \mapsto \exp(isH)$ da $U(1)$ a $T$.

Sia $\chi \colon T \to U(1)$ un omomorfismo continuo. È liscio per il @thm:gexp-continuous-smooth, quindi $\chi(\exp H) = e^{\lambda(H)}$ per $H \in \mathfrak{t}$, con un'applicazione lineare $\lambda$ che ha valori immaginari su $\mathfrak{t}$. Estendiamo $\lambda$ a un'applicazione lineare complessa su $\mathfrak{t}_{\mathbb{C}}$. Allora $\lambda$ è reale su $i\mathfrak{t}$. Per $H \in X_*(T)$ otteniamo $e^{2\pi i\lambda(H)} = \chi(e) = 1$, quindi $\lambda \in X^*(T)$. Viceversa ogni $\lambda \in X^*(T)$ dà un omomorfismo in questo modo. Lo scriviamo come $e^\lambda$. Quindi
$$ e^\lambda(\exp H) = e^{\lambda(H)} \;\; (H \in \mathfrak{t}) , \qquad e^\lambda\Big( \exp\Big( 2\pi i \sum_j x_jH_j \Big) \Big) = e^{2\pi i(m_1x_1 + \dots + m_rx_r)} . $$ {#eq:mtor-character}
Gli elementi di $X^*(T)$ sono i [pesi]{.idx} interi di $T$, e $e^{\lambda + \mu} = e^\lambda e^\mu$.

::: example ex:mtor-diagonal (Matrici diagonali)
Sia $T$ il gruppo delle matrici diagonali in $U(n)$. Allora $i\mathfrak{t}$ è formato dalle matrici diagonali reali $H$, e indichiamo con $\theta_j(H)$ l'elemento in posizione $j$. Quindi $\exp(iH) = \operatorname{diag}(e^{i\theta_1}, \dots, e^{i\theta_n})$. $X_*(T)$ è formato dalle $H$ a elementi interi. $X^*(T)$ è formato dalle $m_1\theta_1 + \dots + m_n\theta_n$ con $m_j$ interi. Per $SU(n)$ la somma degli elementi di $H$ è $0$. Allora $\theta_1 + \dots + \theta_n = 0$ su $i\mathfrak{t}$, quindi interi $m_j$ diversi possono dare lo stesso peso.
:::

## Un elemento che genera un toro

::: definition def:mtor-generator (Generatore topologico)
Un elemento $t$ di un toro $T$ è un **generatore topologico** di $T$ se l'insieme delle sue potenze $t^n$, $n \in \mathbb{Z}$, è denso in $T$.
:::

::: lean def:mtor-generator
:::

::: theorem thm:mtor-kronecker (Teorema di Kronecker) {lean="none: Mathlib has no Kronecker theorem for tori"}
Sia $T$ un toro di dimensione $r$ e sia $t = \exp(2\pi i\sum_j x_jH_j)$ con $x \in \mathbb{R}^r$.

1. L'elemento $t$ è un generatore topologico di $T$ esattamente quando $e^\lambda(t) \ne 1$ per ogni $\lambda \ne 0$ in $X^*(T)$. Questo vale esattamente quando i numeri $1, x_1, \dots, x_r$ sono linearmente indipendenti su $\mathbb{Q}$.
2. Gli elementi che non sono generatori topologici formano un insieme di misura $0$ rispetto alla misura di Haar su $T$. In particolare ogni toro ha un generatore topologico, e i generatori topologici sono densi.
:::

::: proof
*Parte 1.* Sia $S$ la chiusura dell'insieme delle potenze di $t$. Questo è un sottogruppo chiuso. Se $e^\lambda(t) = 1$ con $\lambda \ne 0$, allora $e^\lambda = 1$ su $S$. Ma $e^\lambda$ non è costante su $T$, quindi $S \ne T$.

Ora supponi $S \ne T$. Il gruppo $T/S$ è un gruppo di Lie abeliano compatto e connesso (@cor:gsub-quotient-group), quindi è un toro. Non è banale, quindi è isomorfo a $U(1)^k$ con $k \ge 1$, e ammette un omomorfismo continuo non costante in $U(1)$. La sua composizione con $T \to T/S$ è un $e^\lambda$ con $\lambda \ne 0$ e $e^\lambda(t) = 1$.

Con l'@eq:mtor-character $e^\lambda(t) = 1$ significa che $m_1x_1 + \dots + m_rx_r$ è un intero. Una tale relazione con interi $m_j$ non tutti uguali a $0$ esiste esattamente quando $1, x_1, \dots, x_r$ sono linearmente dipendenti su $\mathbb{Q}$. Per vederlo, moltiplica una relazione razionale per un denominatore comune. In essa non tutti i $x_j$ hanno coefficiente $0$.

*Parte 2.* Sia $\lambda \ne 0$. L'applicazione $e^\lambda \colon T \to U(1)$ è suriettiva, perché la sua immagine è connessa e contiene più di un punto. Per $k = 1, 2, 3, \dots$ scegli $c_k$ con $e^\lambda(c_k) = e^{2\pi i/k}$. Le classi laterali $c_k\ker e^\lambda$ sono disgiunte e hanno la stessa misura, perché la misura su $T$ è invariante. La massa totale è $1$, quindi $\ker e^\lambda$ ha misura $0$. L'insieme $X^*(T)$ è numerabile. Per la parte 1 l'insieme in questione è l'unione dei $\ker e^\lambda$ con $\lambda \ne 0$, che sono numerabili. Un insieme aperto non vuoto ha misura positiva (@thm:lhaa-haar), quindi contiene un generatore topologico.
:::

Per $r = 1$ questo è un fatto sulla circonferenza: le potenze di $e^{2\pi ix}$ sono dense esattamente quando $x$ è irrazionale. La @fig:mtor-kronecker mostra che cosa succede in presenza di una relazione nascosta.

::: figure fig:mtor-kronecker {fig=g12-mtor-kronecker width=1.0}
Le prime $200$ potenze di $t$ nel toro $U(1)^2$, disegnate come un quadrato con i lati opposti identificati. A sinistra: $x = (\sqrt2, \sqrt3)$, un generatore topologico. A destra: $x = (\sqrt2, \sqrt2 + \frac12)$. Qui $2x_1 - 2x_2$ è un intero, quindi le potenze restano su due curve chiuse.
:::

Se $t$ è un generatore topologico, allora $t^k$ lo è per ogni $k \ne 0$, perché anche $1, kx_1, \dots, kx_r$ sono indipendenti. Useremo questo fatto per $k = 2$.

## Tori massimali

Sia $G$ un gruppo di Lie compatto. Un toro in $G$ è un sottogruppo chiuso di $G$ che è un toro.

::: definition def:mtor-maximal-torus (Toro massimale)
Un **toro massimale di un gruppo compatto** $G$ è un toro $T \subseteq G$ tale che nessun altro toro in $G$ contiene $T$ tranne $T$ stesso.
:::

::: lean def:mtor-maximal-torus
:::

::: proposition prop:mtor-maximal (Tori massimali e sottoalgebre abeliane massimali) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
Sia $G$ un gruppo di Lie compatto.

1. Se $\mathfrak{a}$ è una sottoalgebra abeliana massimale di $\mathfrak{g}$, allora $\exp\mathfrak{a}$ è un toro massimale di $G$ con algebra di Lie $\mathfrak{a}$.
2. Un toro $T \subseteq G$ è massimale esattamente quando $\mathfrak{t}$ è una sottoalgebra abeliana massimale di $\mathfrak{g}$.
3. Ogni toro in $G$ è contenuto in un toro massimale, e ogni $X \in \mathfrak{g}$ è contenuto nell'algebra di Lie di un toro massimale.
:::

::: proof
*Parte 1.* Per il @lem:gexp-commuting l'insieme $\exp\mathfrak{a}$ è un sottogruppo abeliano, e è connesso. La sua chiusura $A$ è un gruppo abeliano compatto e connesso, e è un gruppo di Lie per il @thm:gsub-closed-subgroup. Quindi $A$ è un toro. La sua algebra di Lie è abeliana e contiene $\mathfrak{a}$. Poiché $\mathfrak{a}$ è massimale, le due sono uguali. Ora $A = \exp\mathfrak{a}$ per il @thm:gexp-abelian, quindi l'insieme $\exp\mathfrak{a}$ era chiuso. Se un toro $T'$ contiene $A$, la sua algebra di Lie è abeliana e contiene $\mathfrak{a}$, quindi è $\mathfrak{a}$. Quindi $T' = \exp\mathfrak{a} = A$.

*Parti 2 e 3.* Se $\mathfrak{t}$ è abeliana massimale, allora $T = \exp\mathfrak{t}$ è un toro massimale per la parte 1. Sia $T$ un toro in $G$. Tra le sottoalgebre abeliane che contengono $\mathfrak{t}$, prendine una di dimensione massima, $\mathfrak{a}$. È abeliana massimale, e $T = \exp\mathfrak{t} \subseteq \exp\mathfrak{a}$. Questa è un toro massimale. Se $T$ stesso è massimale, allora $T = \exp\mathfrak{a}$ e $\mathfrak{t} = \mathfrak{a}$. Per $X \in \mathfrak{g}$ si usa la sottoalgebra abeliana $\mathbb{R}X$ al posto di $\mathfrak{t}$.
:::

::: example ex:mtor-classical-tori (Tori dei gruppi classici)
Questi gruppi sono tori massimali:

- in $U(n)$ e $SU(n)$, le matrici diagonali;
- in $SO(2n)$ e $SO(2n + 1)$, le matrici $R(\theta_1, \dots, \theta_n)$;
- in $Sp(n)$, le matrici diagonali con elementi $e^{i\theta_1}, \dots, e^{i\theta_n}$ in $\mathbb{C} \subset \mathbb{H}$.

Per la @prop:mtor-maximal basta mostrare che una matrice $X \in \mathfrak{g}$ che commuta con $\mathfrak{t}$ appartiene a $\mathfrak{t}$. Per $U(n)$ e $SU(n)$ sia $D \in \mathfrak{t}$ con elementi diversi a due a due. Una matrice che commuta con $D$ lascia invarianti i suoi autospazi, quindi è diagonale. Per $SO(m)$ sia $D \in \mathfrak{t}$ con rotazioni nei piani coordinati a velocità diverse $\theta_j > 0$. Allora $X$ lascia invarianti gli autospazi di $D^2$, che sono i piani coordinati e, per $m$ dispari, l'ultimo asse. Una matrice antisimmetrica $2 \times 2$ è un multiplo della derivata di $R(\theta)$, e una matrice antisimmetrica $1 \times 1$ è $0$. Quindi $X \in \mathfrak{t}$. Per $Sp(n)$ sia $D$ con elementi $i\theta_j$ con $\theta_j > 0$ diversi a due a due. L'elemento di $X$ nella riga $p$ e colonna $q$ è $a + b\mathbf{j}$ con $a, b \in \mathbb{C}$. Poiché $\mathbf{j}i = -i\mathbf{j}$, l'equazione $DX = XD$ dà $\theta_pa = \theta_qa$ e $\theta_pb = -\theta_qb$. Quindi $b = 0$, e $a = 0$ per $p \ne q$.
:::

Il prodotto di Lie di $\mathfrak{so}(3)$ è il prodotto vettoriale, quindi due elementi commutano esattamente quando sono paralleli. Quindi le sottoalgebre abeliane massimali sono le rette, e i tori massimali di $SO(3)$ sono i gruppi delle rotazioni attorno a un asse. La @fig:mtor-tori ne mostra tre.

::: figure fig:mtor-tori {fig=g12-mtor-tori width=0.75}
Tre tori massimali di $SO(3)$. Una rotazione di angolo $\theta$ attorno al versore $u$ è rappresentata dal punto $\theta u$ di una palla di raggio $\pi$. I punti antipodali della sfera sono la stessa rotazione, quindi ogni diametro è una curva chiusa. Una rotazione $g$ trasforma il toro dell'asse $u$ nel toro dell'asse $gu$.
:::

::: pitfall pit:mtor-four-group (Un gruppo commutativo non è necessariamente contenuto in un toro)
Le quattro matrici $\operatorname{diag}(\pm1, \pm1, \pm1)$ con determinante $1$ formano un sottogruppo abeliano di $SO(3)$. Tre di esse, diverse da $I$, sono le rotazioni di $180^\circ$ attorno ai tre assi coordinati. Un toro massimale di $SO(3)$ contiene una rotazione di $180^\circ$ e nessuna altra. Quindi nessun toro contiene questo gruppo, e i teoremi seguenti non valgono per i sottogruppi commutativi non connessi.
:::

::: check chk:mtor-tori
1. $(e^i, e^{2i})$ è un generatore topologico di $U(1)^2$? $e^i$ lo è di $U(1)$?
2. Trova $X_*(T)$ e $X^*(T)$ per il toro diagonale di $SU(2)$.
3. Quali sono i tori massimali di un gruppo finito, e di un toro?
:::
