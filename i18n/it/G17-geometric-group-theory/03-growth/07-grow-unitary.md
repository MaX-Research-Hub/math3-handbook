---
title: Gruppi di matrici unitarie
source: content/G17-geometric-group-theory/03-growth/07-grow-unitary.md
source_hash: "ef7df2cb"
translator: agent
reviewed_by: ""
---

Le funzioni armoniche danno uno spazio di dimensione finita su cui $G$ agisce. Nella prossima sezione la trasformiamo in un'azione per matrici unitarie. Ci chiediamo quindi quali gruppi di matrici unitarie abbiano crescita polinomiale. La risposta è netta: solo quelli virtualmente abeliani. Il gruppo di Heisenberg, per esempio, non è isomorfo a un gruppo di matrici unitarie.

In questa sezione $\|g\|$ è la norma operazionale di una matrice complessa con $n$ righe, e $U(n)$ è il gruppo delle matrici unitarie. Per $u \in U(n)$ si ha $\|ugv\| = \|g\|$ per ogni $g$ e ogni $v \in U(n)$. Il motivo della risposta è la disuguaglianza seguente. Vicino a $1$ il commutatore è molto più vicino a $1$ dei suoi fattori.

::: lemma lem:grow-commutator (Commutatori vicini a 1)
Per $g, h \in U(n)$ si ha $\|[g, h] - 1\| \leq 2 \, \|g - 1\| \, \|h - 1\|$.
:::

::: proof
Si ha $[g, h] - 1 = (gh - hg) g^{-1}h^{-1}$ e $gh - hg = (g - 1)(h - 1) - (h - 1)(g - 1)$.
:::

::: example ex:grow-rotations (Due rotazioni)
Una rotazione $g$ di $\mathbb{R}^3$ dell'angolo $\alpha \in [0, \pi]$ è una matrice unitaria con autovalori $1, e^{\pm i\alpha}$. Quindi $\|g - 1\| = 2 \sin \frac{\alpha}{2}$. Sia $h$ una rotazione di angolo $\beta$ attorno a un asse perpendicolare all'asse di $g$. Allora $[g, h]$ è una rotazione di angolo $\gamma$ con
$$ \sin \frac{\gamma}{4} = \sin \frac{\alpha}{2} \, \sin \frac{\beta}{2} . $$ {#eq:grow-rotation-angle}
Questo segue dal prodotto di quaternioni unitari, e il programma della @fig:grow-commutator lo verifica con le matrici. Per $\alpha = \beta = 30°$ ottieni $\gamma = 15.4°$, e per $\alpha = \beta = 3°$ ottieni $\gamma = 0.157°$ (@fig:grow-commutator).
:::

::: figure fig:grow-commutator {fig=g17-grow-commutator width=1.0}
Il commutatore di due rotazioni dello stesso angolo $\alpha$ attorno ad assi perpendicolari. (a) L'angolo $\gamma$ di $[g, h]$ dato dall'@eq:grow-rotation-angle. La linea tratteggiata è $\gamma = \alpha$. Sotto i $62.6°$ il commutatore è più vicino a $1$ di quanto lo siano $g$ e $h$. (b) Un punto sulla sfera si muove per $h^{-1}$, $g^{-1}$, $h$ e $g$, ogni volta di $30°$ attorno a un asse. Il punto finale è vicino a quello iniziale.
:::

::: theorem thm:grow-unitary (Gruppi unitari di crescita polinomiale)
Sia $\Gamma$ un sottogruppo finitamente generato di $U(n)$ con crescita polinomiale. Allora $\Gamma$ è virtualmente abeliano.
:::

*Piano.* Gli elementi vicini a $1$ generano un sottogruppo di indice finito. Se esso contiene un elemento centrale che non è uno scalare, gli autospazi di questo elemento riducono le matrici. Altrimenti prendi commutatori più e più volte. Ottieni così una successione $h_1, h_2, \dots$ che tende a $1$ rapidamente, e i prodotti dei suoi elementi sono troppi per una crescita polinomiale.

::: proof
Usiamo l'induzione su $n$. Il gruppo $U(1)$ è abeliano. Sia $n \geq 2$ e supponi che il teorema valga per matrici di dimensione minore. La crescita di $\Gamma$ sia al più $Ck^d$ con un intero $d \geq 1$. Sia
$$ q = 2^{d+1} - 1 , \qquad 0 < \epsilon \leq \frac{1}{16q} , \qquad \epsilon < 2 \sin \frac{\pi}{n} . $$

*Passo 1: elementi vicini a $1$.* Sia $\Gamma_\epsilon$ il sottogruppo di $\Gamma$ generato da tutti gli elementi $g \in \Gamma$ con $\|g - 1\| \leq \epsilon$. Il gruppo $U(n)$ è compatto, quindi è unione di un numero finito di insiemi di diametro al più $\epsilon$. Se $g$ e $g'$ appartengono allo stesso insieme, allora $\|g^{-1}g' - 1\| = \|g' - g\| \leq \epsilon$, quindi $g' \in g\Gamma_\epsilon$. Quindi $\Gamma_\epsilon$ ha indice finito in $\Gamma$. Quindi è finitamente generato. Ogni elemento di un insieme finito di generatori è un prodotto di un numero finito di elementi di $\Gamma$ entro $\epsilon$ da $1$. Quindi $\Gamma_\epsilon$ ammette un insieme finito di generatori simmetrico $S'$ con $\|s - 1\| \leq \epsilon$ per ogni $s \in S'$. Per la @prop:grow-invariant la funzione di crescita di $\Gamma_\epsilon$ rispetto a $S'$ è al più $C'k^d$ per una qualche costante $C'$. Mostriamo che $\Gamma_\epsilon$ è virtualmente abeliano.

*Passo 2: un elemento centrale che non è uno scalare.* Supponi che il centro di $\Gamma_\epsilon$ contenga un $z$ di questo tipo. Allora $\mathbb{C}^n$ è la somma ortogonale degli autospazi $E_1, \dots, E_k$ di $z$ con $k \geq 2$. Ogni elemento di $\Gamma_\epsilon$ commuta con $z$, quindi lascia invariante ogni $E_i$. L'immagine di $\Gamma_\epsilon$ in $U(E_i)$ è un quoziente di $\Gamma_\epsilon$, quindi ha crescita polinomiale. Per induzione essa ha un sottogruppo abeliano di indice finito. L'intersezione delle controimmagini di questi $k$ sottogruppi ha indice finito in $\Gamma_\epsilon$. Il commutatore di due suoi elementi è $1$ su ogni $E_i$, quindi è $1$. Questo sottogruppo è abeliano.

*Passo 3: una successione di commutatori.* Ora supponi che ogni elemento centrale di $\Gamma_\epsilon$ sia uno scalare. Se tutti gli $s \in S'$ sono scalari, allora $\Gamma_\epsilon$ è abeliano. Altrimenti sia $h_1 \in S'$ non uno scalare. Se $h_k \in \Gamma_\epsilon$ non è uno scalare, allora non è centrale, quindi esiste $s \in S'$ tale che $h_{k+1} = [s, h_k] \neq 1$. Per il @lem:grow-commutator
$$ 0 < \|h_{k+1} - 1\| \leq 2\epsilon \, \|h_k - 1\| . $$ {#eq:grow-shrinking}
Supponi che $h_{k+1}$ sia uno scalare $\zeta$. Essendo un commutatore, il suo determinante è $\zeta^n = 1$. Poiché $\zeta \neq 1$, ottieni $\|h_{k+1} - 1\| = |\zeta - 1| \geq 2 \sin \frac{\pi}{n} > \epsilon$. Ma l'@eq:grow-shrinking dice che è minore di $\epsilon$. Quindi $h_{k+1}$ non è uno scalare, e la successione continua all'infinito. Le lunghezze soddisfano $|h_1| = 1$ e $|h_{k+1}| \leq 2|h_k| + 2$, quindi $|h_k| \leq 3 \cdot 2^{k-1}$.

*Passo 4: molti prodotti.* Sia $m \geq 1$. Affermiamo che i $(q + 1)^m$ prodotti
$$ h_1^{i_1} h_2^{i_2} \cdots h_m^{i_m} , \qquad 0 \leq i_1, \dots, i_m \leq q , $$
sono tutti distinti. Supponi che due di essi siano uguali, sia $j$ il primo indice in cui gli esponenti differiscono e sia $e > 0$ la differenza degli esponenti in quella posizione. Cancella i fattori uguali a sinistra. Allora $h_j^e$ è un prodotto di potenze di $h_{j+1}, \dots, h_m$ e dei loro inversi, con al più $2q$ fattori $h_k^{\pm 1}$ per ogni $k > j$. Sia $\delta = \|h_j - 1\| \leq \epsilon$. Per matrici unitarie vale $\|gh - 1\| \leq \|g - 1\| + \|h - 1\|$. Quindi per l'@eq:grow-shrinking
$$ \|h_j^e - 1\| \leq 2q \sum_{k > j} \|h_k - 1\| \leq 2q \delta \cdot \frac{2\epsilon}{1 - 2\epsilon} \leq 2q\delta \cdot \frac{1}{8q} \cdot \frac87 = \frac27 \, \delta . $$
D'altra parte, $h_j^e - 1 = (h_j - 1) \big( e + \sum_{i=0}^{e-1} (h_j^i - 1) \big)$ e $\|h_j^i - 1\| \leq i\delta$. Con $e \leq q$ ottieni
$$ \|h_j^e - 1\| \geq e\delta - \delta \cdot \frac{e(e-1)}{2} \, \delta \geq e\delta \Big( 1 - \frac{q\epsilon}{2} \Big) \geq \frac{31}{32} \, \delta . $$
Poiché $\delta > 0$, questa è una contraddizione.

*Passo 5: conteggio.* Ognuno dei prodotti ha lunghezza al più $q \sum_{k=1}^{m} 3 \cdot 2^{k-1} \leq 3q \cdot 2^m$. Quindi
$$ 2^{(d+1)m} = (q + 1)^m \leq C' (3q \cdot 2^m)^d , $$
e $2^m \leq C'(3q)^d$ per ogni $m$. Questo è falso per $m$ sufficientemente grande. Quindi il caso del Passo 3 in cui esiste $h_1$ non può capitare.
:::

Il numero $\epsilon$ dipende da $n$ e $d$, ma non da $C$. Questo è importante, perché $S'$ e $C'$ sono scelti dopo $\epsilon$.

::: check chk:grow-unitary
1. Calcola l'angolo $\gamma$ dell'@eq:grow-rotation-angle per $\alpha = \beta = 90°$ e per $\alpha = \beta = 180°$.
2. Le matrici di $H(\mathbb{Z})$ non sono unitarie. Perché nessun sottogruppo di un $U(n)$ è isomorfo a $H(\mathbb{Z})$?
3. Quali $q$ e quale $\epsilon$ sceglie la dimostrazione per $n = 2$ e $d = 1$?
:::
