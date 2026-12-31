---
title: Spazi lenticolari e la sfera di Poincaré
source: content/G8-riemannian-geometry/10-space-forms/05-scc-lens.md
source_hash: "30a9292e"
translator: agent
reviewed_by: ""
---

## Spazi lenticolari

Sia $p \ge 1$ e sia $q$ primo con $p$. Con $\zeta = e^{2\pi i/p}$ la matrice
$$ T_q(z_1, z_2) = (\zeta z_1, \zeta^q z_2) $$ {#eq:scc-lens}
di $O(4)$ genera un gruppo ciclico di ordine $p$. Questa è l'azione dell'@eq:covr-lens-action. Nessuna potenza $T_q^j \ne 1$ ha autovalore $1$, quindi lo [[lens-space|spazio lenticolare]] $L(p, q) = S^3/\langle T_q\rangle$ è una forma spaziale sferica con $\pi_1 \cong \mathbb{Z}/p$ (@prop:covr-lens) e volume $2\pi^2/p$. $L(1, 1)$ è $S^3$, e $L(2, 1)$ è $\mathbb{R}P^3$. La @fig:scc-lens mostra una cella di $L(5, 2)$.

::: figure fig:scc-lens {fig=g8-scc-lens width=0.9}
(a) Una cella di $L(5, 2)$: i punti di $S^3$ con $|\arg z_1| \le \frac{\pi}{5}$, in proiezione stereografica da $(-1, 0)$. Le sue due calotte sono metà di sfere massime. Si incontrano nella circonferenza $z_1 = 0$ con angolo $\frac{2\pi}{5}$. (b) La calotta superiore e (c) la calotta inferiore, tutte e due viste dall'alto. L'applicazione $T_2$ porta la calotta inferiore su quella superiore dopo una rotazione di $\frac{2}{5}$ di giro completo, quindi i settori con lo stesso numero vengono incollati.
:::

$T_q$ aggiunge $\frac{2\pi}{p}$ a $\arg z_1$, quindi le $p$ immagini della cella $|\arg z_1| \le \frac{\pi}{p}$ riempiono $S^3$ senza un punto interno comune.

::: proposition prop:scc-lens-isometry (Spazi lenticolari isometrici)
Siano $q$ e $q'$ primi con $p$. Allora $L(p, q)$ e $L(p, q')$ sono isometrici se e solo se $q' \equiv \pm q$ oppure $qq' \equiv \pm 1$ modulo $p$.
:::

::: proof
*Condizione sufficiente.* L'isometria $(z_1, z_2) \mapsto (z_1, \bar{z}_2)$ di $S^3$ coniuga $T_q$ in $T_{-q}$. Sia $qq' \equiv 1$. L'isometria $(z_1, z_2) \mapsto (z_2, z_1)$ coniuga $T_q$ in $(z_1, z_2) \mapsto (\zeta^q z_1, \zeta z_2)$, e la potenza $q'$ di questa applicazione è $T_{q'}$. Poiché $q'$ è primo con $p$, la potenza genera lo stesso gruppo. Quindi i gruppi sono coniugati, e il @thm:scc-killing-hopf si applica. Il caso $qq' \equiv -1$ unisce i due precedenti.

*Condizione necessaria.* Per il @thm:scc-killing-hopf esiste un $\psi \in O(4)$ che coniuga i due gruppi. Quindi $\psi T_q \psi^{-1} = T_{q'}^j$ con $j$ primo con $p$. Come matrice reale, $T_q$ ha gli autovalori complessi $\zeta^{\pm 1}$ e $\zeta^{\pm q}$. Quindi, con le molteplicità e modulo $p$,
$$ \{1, -1, q, -q\} = \{j, -j, jq', -jq'\} . $$
Se $j \equiv \pm 1$, elimina $1$ e $-1$ da tutti e due i membri. Resta $\{q, -q\} = \{q', -q'\}$, quindi $q' \equiv \pm q$. Altrimenti $1 \equiv \pm jq'$. Elimina ancora questi: $\{q, -q\} = \{j, -j\}$, quindi $j \equiv \pm q$ e $qq' \equiv \pm jq' \equiv \pm 1$.
:::

La dimostrazione ha isometrie che cambiano l'orientamento. Da qui vengono i segni.

::: example ex:scc-lens-five (L(5, 1) e L(5, 2))
$2 \not\equiv \pm 1$ e $1 \cdot 2 \not\equiv \pm 1$ modulo $5$. Quindi $L(5, 1)$ e $L(5, 2)$ non sono isometrici, benché abbiano la stessa curvatura, lo stesso volume e lo stesso gruppo fondamentale. Ma $L(7, 2)$ e $L(7, 4)$ sono isometrici, poiché $2 \cdot 4 = 8 \equiv 1$ modulo $7$.

La differenza è visibile nelle lunghezze. $T_1$ moltiplica tutto il vettore per $\zeta$. Quindi sposta ogni punto di una distanza $\frac{2\pi}{5}$, e per ogni punto di $L(5, 1)$ passa una geodetica chiusa di questa lunghezza. In $L(5, 2)$ le potenze di $T_2$ spostano un punto di una distanza $t$ con $\cos t = |z_1|^2\cos\frac{2\pi j}{5} + |z_2|^2\cos\frac{4\pi j}{5}$. Il valore $t = \frac{2\pi}{5}$ si ha solo per $z_2 = 0$ oppure $z_1 = 0$. Quindi esattamente due geodetiche chiuse hanno questa lunghezza. La @fig:scc-clifford mostra un toro tra loro.
:::

::: figure fig:scc-clifford {fig=g8-scc-clifford width=1.0}
Il toro $|z_1| = |z_2| = \frac{1}{\sqrt{2}}$ in $S^3$ è un quadrato piatto con lati opposti incollati. I suoi assi sono $\arg z_1$ e $\arg z_2$ in frazioni di giro completo. I punti sono l'orbita dell'angolo. (a) Il gruppo di $L(5, 1)$ sposta ogni punto lungo la diagonale della distanza $\frac{2\pi}{5} = 1.2566$ in $S^3$. (b) Per $L(5, 2)$ i punti formano uno schema quadrato, e i vicini hanno distanza $1.8235$ in $S^3$.
:::

## Una sfera di omologia che non è una sfera

Per l'@ex:rmet-su2 il gruppo $SU(2)$ dei quaternioni unitari è $S^3$, e la moltiplicazione a sinistra per un elemento è un'isometria. Non ha punti fissi se l'elemento non è $1$. Quindi per ogni sottogruppo finito $G$ di $SU(2)$ il quoziente $S^3/G$ è una forma spaziale sferica.

Sia $\mathcal{I} \subset SO(3)$ il gruppo delle $60$ rotazioni dell'icosaedro, e sia $\rho \colon SU(2) \to SO(3)$ il rivestimento doppio del @thm:lgp-su2-so3. Il gruppo $\mathcal{I}^* = \rho^{-1}(\mathcal{I})$ ha $120$ elementi. La **sfera di Poincaré** è $S^3/\mathcal{I}^*$.

::: proposition prop:scc-poincare (La sfera di Poincaré)
1. $S^3/\mathcal{I}^*$ ha i gruppi di omologia di $S^3$, ma il suo gruppo fondamentale ha ordine $120$. Il suo volume è $\frac{\pi^2}{60} = 0.164493$.
2. È isometrica al dodecaedro regolare di $S^3$ con angoli diedri $120°$, in cui ogni faccia è incollata alla faccia opposta dopo una rotazione di $\frac{1}{10}$ di giro completo.
:::

::: proof
*Parte 1.* L'ordine è quello di $\mathcal{I}^*$ per il @thm:covr-deck-group, e il volume è $\frac{2\pi^2}{120}$. Mostriamo che $\mathcal{I}^*$ è uguale al suo sottogruppo commutatore $C$. Il gruppo $\mathcal{I} \cong A_5$ (@thm:isp-icosahedral) è semplice e non abeliano (@thm:alt-a5-simple), quindi è il proprio sottogruppo commutatore, e $\rho(C) = \mathcal{I}$. Quindi $C$ ha ordine $120$ oppure $60$. Se avesse ordine $60$, allora $\rho$ sarebbe un isomorfismo da $C$ ad $A_5$, e $C$ avrebbe un elemento di ordine $2$. Per il @thm:scc-cyclic questo è $-1$. Ma $\rho(-1) = 1$, e questa è una contraddizione. Quindi $C = \mathcal{I}^*$, e $H_1 = 0$ per il @thm:shom-hurewicz. Le moltiplicazioni a sinistra formano un gruppo connesso, quindi conservano l'orientamento, e il quoziente $X$ è orientato. Per il @thm:pdual-closed $H_3(X) \cong \mathbb{Z}$ e $H_2(X) \cong H^1(X) \cong \mathrm{Hom}(H_1(X), \mathbb{Z}) = 0$.

*Parte 2.* Se $\rho(g)$ è una rotazione di angolo $\theta$, allora $g$ ha distanza $\frac{\theta}{2}$ oppure $\pi - \frac{\theta}{2}$ da $1$. Gli angoli in $\mathcal{I}$ sono $0°$, $72°$, $144°$, $120°$ e $180°$. Quindi gli elementi di $\mathcal{I}^*$ diversi da $1$ più vicini a $1$ sono i dodici $g_{\mathbf{n}} = \cos 36° + \sin 36°\,\mathbf{n}$, dove $\mathbf{n}$ è un vertice dell'icosaedro. Tutti gli altri hanno distanza di almeno $60°$. Sia $P$ l'insieme dei punti $x = \cos r + \sin r\,\mathbf{v}$, $|\mathbf{v}| = 1$, che non sono più lontani da $1$ che da ogni $g_{\mathbf{n}}$. La condizione è $\cos r \ge \cos r\cos 36° + \sin r\sin 36°\,\mathbf{v} \cdot \mathbf{n}$. Qualche $\mathbf{n}$ ha $\mathbf{v} \cdot \mathbf{n} > 0$, quindi $\cos r > 0$ su $P$, e la condizione è
$$ (\tan r\,\mathbf{v}) \cdot \mathbf{n} \le \tan 18° \quad \text{per ogni } \mathbf{n} . $$
Quindi nella proiezione $x \mapsto \tan r\,\mathbf{v}$ dal centro della sfera $P$ è un dodecaedro regolare di $\mathbb{R}^3$ con raggio inscritto $\tan 18°$. In un dodecaedro regolare di $\mathbb{R}^3$ il raggio inscritto è $0.794654$ volte il raggio circoscritto, quindi $\tan r \le 0.40888$ e $r \le 22.3° < 30°$ su $P$. Quindi i punti di $P$ sono più vicini a $1$ che agli altri elementi di $\mathcal{I}^*$. Quindi $P$ è formato dai punti per cui $1$ è un elemento più vicino. La moltiplicazione a sinistra per $g$ porta $P$ nello stesso insieme per $g$. Quindi le $120$ immagini di $P$ riempiono $S^3$ senza punti interni comuni, e il quoziente è $P$ con le facce incollate.

La faccia di $P$ nella direzione $-\mathbf{n}$ è $P \cap g_{\mathbf{n}}^{-1}P$. L'elemento $g_{\mathbf{n}}$ la porta in $g_{\mathbf{n}}P \cap P$, la faccia nella direzione $\mathbf{n}$. Con $h = \cos 18° + \sin 18°\,\mathbf{n}$ si ha $g_{\mathbf{n}}x = h(hxh^{-1})h$. L'applicazione $x \mapsto hxh^{-1}$ è la rotazione di $36°$ attorno all'asse $\mathbf{n}$. L'applicazione $x \mapsto hxh$ sposta $1$ in $g_{\mathbf{n}}$, e fissa ogni vettore ortogonale a $1$ e $\mathbf{n}$. Quindi è la traslazione lungo l'asse senza rotazione.

Siano $\mathbf{n}$ e $\mathbf{n}'$ vicini, quindi $\mathbf{n} \cdot \mathbf{n}' = \frac{1}{\sqrt{5}}$. I prodotti scalari di $1$, $g_{\mathbf{n}}$ e $g_{\mathbf{n}'}$ sono tutti $\cos 36°$, poiché $\cos^2 36° + \frac{1}{\sqrt{5}}\sin^2 36° = \cos 36°$. Quindi le tre celle allo spigolo comune sono disposte simmetricamente, e ognuna ha angolo $120°$.
:::

Threlfall e Seifert trovarono questa cella del gruppo [@seifertthrelfall1931], e Weber e Seifert incollarono dodecaedri con rotazioni di $\frac{1}{10}$ e $\frac{3}{10}$ [@weberseifert1933].

::: check chk:scc-lens
1. $L(8, 3)$ è isometrico a $L(8, 5)$? È isometrico a $L(8, 1)$?
2. Il numero di fogli di $S^3 \to S^3/\mathcal{I}^*$ è $120$. Quante celle si incontrano in ogni vertice dello schema delle celle?
3. Perché lo stesso argomento non mostra che $S^3/Q_8$ ha $H_1 = 0$?
:::
