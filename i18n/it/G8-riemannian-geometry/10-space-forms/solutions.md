---
title: Soluzioni
source: content/G8-riemannian-geometry/10-space-forms/solutions.md
source_hash: "f5c34713"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:scc-opening
1. Una classe, poiché ogni traslazione porta due vertici in altri due. La somma è $4 \cdot 90° = 360°$.
2. La faccia opposta ruota di $36°$. Una rotazione di $72°$ lascia invariata questa differenza, quindi un pentagono non coincide con l'altro.
3. No. Le curvature sono $\frac{1}{4}$ e $1$, e un'isometria locale conserva la curvatura.
:::

::: answer chk:scc-killing-hopf
1. Perché $\exp_p$ sia definita su tutta la palla $B$. Un disco aperto in $\mathbb{R}^2$ ha $K = 0$. Non è completo, quindi non è un quoziente di $\mathbb{R}^2$ per un gruppo di questo tipo.
2. La prima applicazione $F$ non è definita in $-\bar{p}$.
3. Solo $M_k^n$, la sfera di raggio $1/\sqrt{k}$, poiché $\Gamma \cong \pi_1(M)$ è banale.
:::

::: answer chk:scc-models
1. Infiniti. La retta è $\mathbb{H}^3 \cap U$ con $\dim U = 2$, e ogni sottospazio lineare di dimensione $3$ che contiene $U$ dà un iperpiano.
2. $\cos c = \cos a \cos b$, il teorema di Pitagora sulla sfera.
3. Per l'@eq:scc-angle-law $\cosh c = (\cos\frac{\pi}{4} + \cos^2\frac{\pi}{4})/\sin^2\frac{\pi}{4} = 1 + \sqrt{2}$.
:::

::: answer chk:scc-spherical
1. Solo $S^4$. La dimensione è pari e $\mathbb{R}P^4$ non è orientabile.
2. No. Il quadrato della rotazione è l'identità nel piano di $x_3$, $x_4$ e ha punti fissi su $S^3$, ma non è $1$.
3. No. Solo $-1$ può avere ordine $2$.
:::

::: answer chk:scc-lens
1. $L(8, 3) \cong L(8, 5)$, poiché $5 \equiv -3$. $L(8, 1)$ non è isometrico a questi, perché $3 \not\equiv \pm 1$ modulo $8$.
2. Quattro. Ci sono $120$ celle, $120 \cdot 12/2 = 720$ facce e $120 \cdot 30/3 = 1200$ spigoli. La caratteristica di Eulero di $S^3$ è $0$, quindi ci sono $1200 - 720 + 120 = 600$ vertici. Ogni cella ha $20$ angoli, e $120 \cdot 20/600 = 4$.
3. Il sottogruppo commutatore di $Q_8$ è $\{1, -1\}$, non $Q_8$. L'immagine $\rho(Q_8)$ è abeliana. Quindi $H_1 = Q_8/\{1, -1\} \cong (\mathbb{Z}/2)^2$.
:::

::: answer chk:scc-bieberbach
1. Il quoziente non è compatto, poiché la distanza dall'asse resta la stessa.
2. Nel Passo 1, dove i commutatori $h_i$ sono un numero finito di elementi, e nel Passo 3, dove le traslazioni per $(A - 1)^kc$ tendono a $0$. Anche nel Passo 4, per l'indice $m$.
3. $L = \mathbb{Z}^2$, generato da $\alpha^2$ e $\beta$, con indice $2$.
:::

::: answer chk:scc-flat
1. $a = b = 1$ e l'area è $\frac{1}{2}$.
2. I reticoli rettangolari. Il punto è $it$, dove $t \ge 1$ è il rapporto tra i lati.
3. $1 = |v_1|^2\operatorname{Im} z$ con $|v_1| = \frac{1}{2}$. Quindi $\operatorname{Im} z = 4$.
:::

::: answer chk:scc-hyperbolic
1. Due classi di tre vertici. Ognuna ha somma $3 \cdot 120° = 360°$, quindi la condizione è soddisfatta. Il risultato è un toro piatto.
2. Tutti e quattro i vertici stanno in un'unica classe e $4 \cdot 90° = 360°$. Quindi la condizione è soddisfatta. La parola non è orientabile e $\chi = 1 - 2 + 1 = 0$, quindi la superficie è una bottiglia di Klein. Per $aabbcc$ tutti e sei i vertici stanno in un'unica classe, quindi l'angolo deve essere $60°$. Un esagono di questo tipo sta in $\mathbb{H}^2$.
3. $\chi = 1 - 6 + 1 = -4$, quindi il genere è $3$. L'angolo è $\frac{2\pi}{12} = 30°$.
:::

::: answer chk:scc-computing
1. $\cosh\ell = 7$, quindi $\ell = 2.63392$.
2. No, poiché $m = 2$ è pari.
3. $z = 5 + i$ e $z - 5 = i$ sta in $D$. È il reticolo quadrato.
:::

## Esercizi

::: solution exr:scc-volume
$\mathrm{vol}(S^3) = 2\pi^2$, quindi $\mathrm{vol}\,L(p, q) = \frac{2\pi^2}{p}$ e $\mathrm{vol}(\mathbb{R}P^3) = \pi^2$. Per il @thm:lgp-su2-so3 l'elemento $\cos\frac{\theta}{2} + \sin\frac{\theta}{2}\,\mathbf{n}$ di $S^3$ corrisponde alla rotazione di angolo $\theta$. La sua distanza da $1$ è $\frac{\theta}{2}$, e da $-1$ è $\pi - \frac{\theta}{2} \ge \frac{\theta}{2}$. Così con $K = 1$ la rotazione ha distanza $\frac{\theta}{2}$ da $1$. Bisogna raddoppiare tutte le lunghezze. Il volume diventa $8\pi^2$, e $K = \frac{1}{4}$.
:::

::: solution exr:scc-area
1. Per il teorema di Gauss-Bonnet $K \cdot \text{area} = 2\pi\chi = 4\pi(1 - g)$. Quindi l'area è $4\pi(g - 1)$ per $K = -1$ e $4\pi(g - 1)/|k|$ per $K = k$.
2. Un triangolo ha area $\pi - \frac{3\pi}{7} = \frac{4\pi}{7}$, e la superficie ha area $8\pi$. Quindi $N = 14$. Verifica: i triangoli hanno $21$ spigoli e $14 \cdot 3/14 = 3$ vertici, e $3 - 21 + 14 = -4 = \chi$.
:::

::: solution exr:scc-seven
Le classi delle unità modulo $7$ rispetto a $q \mapsto -q$ e $q \mapsto q^{-1}$ sono $\{1, 6\}$ e $\{2, 5, 4, 3\}$, perché $2 \cdot 4 \equiv 1$ e $3 \cdot 5 \equiv 1$. Per la @prop:scc-lens-isometry ci sono due spazi distinti: $L(7, 1) \cong L(7, 6)$ e $L(7, 2) \cong L(7, 3) \cong L(7, 4) \cong L(7, 5)$.
:::

::: solution exr:scc-spherical-triangle
1. Se $\alpha + \beta \ge \pi$, l'enunciato è vero poiché $\gamma > 0$. Altrimenti $\cos c < 1$ e l'@eq:scc-angle-law dà $\cos\gamma < -\cos\alpha\cos\beta + \sin\alpha\sin\beta = \cos(\pi - \alpha - \beta)$. Il coseno decresce su $[0, \pi]$, quindi $\gamma > \pi - \alpha - \beta$.
2. Per il @thm:lgb-girard l'area è $3 \cdot \frac{2\pi}{3} - \pi = \pi$. Quattro triangoli di questo tipo ricoprono la sfera, la cui area è $4\pi$. Sono le facce di un tetraedro, proiettate sulla sfera dal suo centro. Il lato ha $\cos c = (-\frac{1}{2} + \frac{1}{4})/\frac{3}{4} = -\frac{1}{3}$, quindi $c = 1.91063$, cioè $109.47°$.
:::

::: solution exr:scc-hyperboloid
Sia $p \in \mathbb{H}^2$ il vertice con l'angolo $\gamma$, e siano $u$, $v$ i versori in $p$ lungo i lati. Per l'@eq:rgeo-models gli altri vertici sono $x = \cosh a\,p + \sinh a\,u$ e $y = \cosh b\,p + \sinh b\,v$. Due punti $x$ e $y = \cosh t\,x + \sinh t\,w$ di una geodetica soddisfano $\langle x, y \rangle = -\cosh t$. Quindi $\cosh c = -\langle x, y \rangle$. Con $\langle p, p \rangle = -1$, $\langle p, u \rangle = \langle p, v \rangle = 0$ e $\langle u, v \rangle = \cos\gamma = 1 - 2\sin^2\frac{\gamma}{2}$ ottieni
$$ \cosh c = \cosh a\cosh b - \sinh a\sinh b\cos\gamma = \cosh(a - b) + 2\sinh a\sinh b\sin^2\tfrac{\gamma}{2} . $$
Sostituisci $\cosh t = 1 + 2\sinh^2\frac{t}{2}$ in tutti e due i membri, sottrai $1$ e dividi per $2$.
:::

::: solution exr:scc-orientable
Sia $n$ dispari e $A \in O(n+1)$ con $\det A = -1$. Poiché $n + 1$ è pari,
$$ \det(A - 1) = \det A\,\det(1 - A^T) = -\det(1 - A) = -\det(A - 1) . $$
Quindi $\det(A - 1) = 0$ e $A$ ha un punto fisso su $S^n$. Quindi $\Gamma$ non contiene un $A$ di questo tipo, e $\Gamma \subset SO(n+1)$. Gli elementi di $\Gamma$ conservano l'orientamento di $S^n$, quindi $S^n/\Gamma$ è orientabile. Questa è la parte 2 del @thm:svar-synge per $K = 1$.
:::

::: solution exr:scc-rpn
Ogni $A \in O(n+1)$ commuta con $-1$, quindi induce un'isometria di $\mathbb{R}P^n$. Questo dà un omomorfismo da $O(n+1)$ al gruppo delle isometrie. È suriettivo, perché per la dimostrazione del @thm:scc-killing-hopf ogni isometria del quoziente si solleva a un'isometria di $S^n$. Sia $A$ un elemento che induce l'identità. Allora $Ax = \pm x$ per ogni $x \in S^n$, e il segno è costante perché $S^n$ è connesso. Quindi $A = \pm 1$ e il nucleo è $\{1, -1\}$.

Per $n$ pari la matrice $-1$ ha determinante $-1$. Quindi ogni classe $\{A, -A\}$ contiene esattamente un elemento di $SO(n+1)$, e $SO(n+1) \to O(n+1)/\{1, -1\}$ è un isomorfismo.
:::

::: solution exr:scc-even-order
1. Per $g \ne 1$ il numero di Lefschetz $L(g) = \sum_k (-1)^k\operatorname{tr}\big(g \mid H_k(X; \mathbb{Q})\big)$ è $0$ per la @prop:lef-free-action, e $L(1) = \chi(X)$. Quindi
$$ \frac{\chi(X)}{|G|} = \frac{1}{|G|}\sum_{g \in G} L(g) = \sum_k (-1)^k\,\frac{1}{|G|}\sum_{g \in G}\operatorname{tr}\big(g \mid H_k(X; \mathbb{Q})\big) = \sum_k (-1)^k\dim H_k(X; \mathbb{Q})^G , $$
che è un intero.
2. $\chi(S^n) = 2$ e $\chi(S^n \times S^n) = 4$. Quindi $|G|$ divide $2$ e $4$. L'omeomorfismo di ordine $2$ di $S^n$ qui può non essere $-1$, poiché non si suppone che sia un'isometria.
3. Le quattro applicazioni $(x, y) \mapsto (\pm x, \pm y)$ sono isometrie. Ognuna, tranne $1$, manda $x$ in $-x$ oppure $y$ in $-y$, quindi non ha punti fissi.
:::

::: solution exr:scc-klein-group
1. $\alpha^{-1}(x, y) = (x - \frac{a}{2}, -y)$, quindi $\alpha\beta\alpha^{-1}(x, y) = \alpha(x - \frac{a}{2}, -y + b) = (x, y - b) = \beta^{-1}(x, y)$. Quindi $\alpha\beta = \beta^{-1}\alpha$ e $\alpha^{-1}\beta = \beta^{-1}\alpha^{-1}$. Con queste regole tutte le potenze di $\alpha$ si spostano a destra. L'applicazione $\beta^l\alpha^m$ è $(x, y) \mapsto (x + \frac{ma}{2}, (-1)^my + lb)$, quindi determina $l$ e $m$.
2. $\alpha^2$ e $\beta$ sono le traslazioni di $(a, 0)$ e $(0, b)$. Generano le traslazioni di un reticolo. Gli elementi sono i $\beta^l\alpha^m$ con $m$ pari, quindi l'indice è $2$.
3. $\alpha$ e $\beta^2$ sono i generatori di $K_{a,2b}$. Gli elementi di $\langle \alpha, \beta^2 \rangle$ sono i $\beta^l\alpha^m$ con $l$ pari, quindi l'indice è $2$. Quindi $K_{a,2b}$ riveste $K_{a,b}$ con due fogli, e la bottiglia di Klein si riveste da sé come spazio topologico.
:::

::: solution exr:scc-quaternion
1. $\mathrm{vol}(M) = \frac{2\pi^2}{8} = \frac{\pi^2}{4}$. Poiché $iji^{-1}j^{-1} = -1$, il sottogruppo commutatore di $Q_8$ è $\{1, -1\}$, quindi $H_1(M) \cong (\mathbb{Z}/2)^2$. La moltiplicazione a destra per un quaternione unitario commuta con le moltiplicazioni a sinistra, quindi induce un'isometria di $M$. Su $S^3$ queste applicazioni agiscono in modo transitivo, quindi lo fanno anche su $M$.

2. Come nel @thm:scc-killing-hopf le isometrie di $M$ sono indotte dalle $\psi \in O(4)$ che normalizzano il gruppo delle applicazioni $\lambda_g(x) = gx$, $g \in Q_8$. Per $\psi(x) = pxq^{-1}$ si ha $\psi\lambda_g\psi^{-1} = \lambda_{pgp^{-1}}$. Quindi $p$ deve stare in $N = \{p : pQ_8p^{-1} = Q_8\}$, mentre $q$ è libera. Per $\psi(x) = p\bar{x}q^{-1}$ un calcolo dà $\psi\lambda_g\psi^{-1}(x) = x\,qg^{-1}q^{-1}$. Se questa è $\lambda_h$, allora $x = 1$ dà $h = qg^{-1}q^{-1}$, e $hx = xh$ per ogni $x$, quindi $h = \pm 1$. Questo è falso per $g = i$. Quindi queste $\psi$ non si realizzano.

Un'applicazione $x \mapsto pxq^{-1}$ induce l'identità di $M$ esattamente quando è una delle $\lambda_g$. Allora $x = 1$ dà $g = pq^{-1}$, e $gx = pxq^{-1}$ per ogni $x$ dà $qx = xq$, quindi $q = \pm 1$ e $p \in Q_8$. Così il gruppo delle isometrie è $(N \times S^3)/(Q_8 \times \{1, -1\}) \cong N/Q_8 \times SO(3)$.

L'elemento $p$ appartiene a $N$ esattamente quando $\rho(p)$ manda i tre assi coordinati in se stessi in qualche ordine. Quindi $\rho(N)$ è il gruppo delle $24$ rotazioni del cubo, e $|N| = 48$. Il gruppo $N/Q_8$ ha $6$ elementi. Agisce sui tre assi. Un elemento che lascia fisso ogni asse appartiene a $\rho(Q_8)$, quindi l'azione è iniettiva e $N/Q_8 \cong S_3$.
:::

::: solution exr:scc-noncompact
$M = \mathbb{R}^2/\Gamma$, e $\Gamma$ è discreto e agisce liberamente. Sia $L$ il gruppo delle sue traslazioni. Se $L$ avesse due traslazioni indipendenti, il quoziente sarebbe compatto. Quindi $L$ è banale o generato da una sola traslazione $t \ne 1$. Come nella dimostrazione della @prop:scc-flat-surfaces, gli altri elementi di $\Gamma$ sono glissoriflessioni, e il quadrato di una glissoriflessione è una traslazione diversa da $1$.

Se $L = 1$, allora $\Gamma = 1$ e $M$ è il piano. Se $\Gamma = L \ne 1$, allora $M$ è il cilindro con $c$ la lunghezza di $t$. Altrimenti sia $\gamma(x, y) = (x + s, -y)$ in $\Gamma$. Allora $\gamma^2 \in L$ è lungo l'asse $x$, quindi $L$ è formato dalle traslazioni per i multipli di un qualche $(c', 0)$, e $2s \in c'\mathbb{Z}$. Se $s \in c'\mathbb{Z}$, allora il prodotto di una traslazione di $L$ e di $\gamma$ ha punti fissi. Quindi $s \in \frac{c'}{2} + c'\mathbb{Z}$, e dopo aver moltiplicato $\gamma$ per un elemento di $L$ si ha $s = \frac{c'}{2}$. Allora $\gamma^2$ genera $L$, e $\Gamma = L \cup L\gamma = \langle\gamma\rangle$. Quindi $M$ è il nastro di Möbius con $c = \frac{c'}{2}$.

Il piano si ritrae a un punto. Negli altri casi le applicazioni $f_t(x, y) = (x, (1 - t)y)$, $0 \le t \le 1$, commutano con $\Gamma$. Quindi definiscono una retrazione per deformazione di $M$ sull'immagine della retta $y = 0$, una geodetica chiusa di lunghezza $c$.
:::

::: solution exr:scc-hw-homology
Scrivi $H_1$ additivamente. La dimostrazione della @prop:scc-hantzsche-wendt dà $2[e_i] = 0$, $2[a] = [e_1]$, $2[b] = [e_2]$, $2[c] = [e_3]$ e $[a] + [b] = -[e_3] + [c] = -[c]$. Quindi $[a]$ e $[b]$ generano $H_1$ e tutti e due hanno ordine che divide $4$. Quindi $H_1$ è un quoziente di $(\mathbb{Z}/4)^2$.

Definisci ora $f \colon \Gamma \to \mathbb{Z}/4$ ponendo $f(vw) = 2(v_1 + v_3) + f(w)$ per $v \in \mathbb{Z}^3$ e $w \in \{1, a, b, c\}$, con $f(1) = 0$, $f(a) = 1$, $f(b) = 0$ e $f(c) = -1$. Le parti di rotazione cambiano soltanto i segni di $v$, e $2 = -2$ in $\mathbb{Z}/4$. Quindi $f(wv) = f(vw)$, e basta verificare i prodotti di $a$, $b$, $c$:

| Prodotto | $a^2$ | $b^2$ | $c^2$ | $ab$ | $ba$ | $ac$ | $ca$ | $bc$ | $cb$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Traslazione $v$ | $e_1$ | $e_2$ | $e_3$ | $(0,0,-1)$ | $(-1,1,0)$ | $(1,0,-1)$ | $(0,-1,0)$ | $(-1,0,0)$ | $(0,-1,1)$ |
| Elemento $w$ | $1$ | $1$ | $1$ | $c$ | $c$ | $b$ | $b$ | $a$ | $a$ |
| $f$ | $2$ | $0$ | $2$ | $1$ | $1$ | $0$ | $0$ | $-1$ | $-1$ |

In ogni colonna l'ultima riga è la somma dei valori dei due fattori. Quindi $f$ è un omomorfismo. La permutazione ciclica delle coordinate $x \to y \to z \to x$ manda $a$ in $b$, $b$ in $c$ e $c$ in $a$. Esiste quindi anche un omomorfismo $f'$ con $f'(b) = 1$, $f'(c) = 0$ e $f'(a) = -1$. L'applicazione $(f, f')$ manda $a$ in $(1, -1)$ e $b$ in $(0, 1)$, quindi è suriettiva su $(\mathbb{Z}/4)^2$. Quindi $H_1 \cong (\mathbb{Z}/4)^2$.
:::

::: solution exr:scc-opposite
Sia $s_j = v_jv_{j+1}$, modulo $N$. La traslazione manda $s_{j+N/2}$ in $s_j$ e $v_{j+N/2}$ in $v_{j+1}$. Quindi $v_i$ viene incollato a $v_{i - (N/2 - 1)}$ e il numero delle classi è il massimo comun divisore tra $\frac{N}{2} - 1$ e $N$. Coincide con quello di $\frac{N}{2} - 1$ e $2$, perché $N = 2(\frac{N}{2} - 1) + 2$. Gli incollaggi per traslazione danno una parola orientabile.

1. $\frac{N}{2} - 1 = 2g - 1$ è dispari, quindi c'è una sola classe e l'angolo è $\frac{2\pi}{4g} = \frac{\pi}{2g}$. Per l'@eq:scc-regular si ha $\cosh R = \cot^2\frac{\pi}{4g}$. Inoltre $\chi = 1 - 2g + 1$, quindi il genere è $g$.
2. $\frac{N}{2} - 1 = 2g$ è pari, quindi ci sono due classi, ognuna con $2g + 1$ vertici. L'angolo è $\frac{2\pi}{2g + 1}$. Inoltre $\chi = 2 - (2g + 1) + 1 = 2 - 2g$, quindi il genere è $g$. Per $g = 1$ l'angolo è $120°$ e ottieni l'esagono di $\mathbb{R}^2$ e un toro piatto.
:::

::: solution exr:scc-seifert-weber
I vicini di $1$ sono $0$, $2$, $5$, $3'$, $4'$, e quelli delle altre facce $2, \dots, 5$ si ottengono da questi con passi nel ciclo $1, 2, 3, 4, 5$. Usiamo la direzione di rotazione per cui l'incollaggio $0' \to 0$ porta il lato con il vicino $2'$ al lato con il vicino $1$. Allora porta $(i + 1)'$ a $i$. L'incollaggio $1' \to 1$ porta i vicini $0', 2', 3, 4, 5'$ di $1'$ ai vicini $2, 4', 5, 3', 0$ di $1$. Gli altri incollaggi si ottengono con passi nel ciclo. L'altra direzione di rotazione è l'immagine speculare.

Scrivi $fg$ per lo spigolo tra le facce $f$ e $g$. Attraversa ogni volta la seconda faccia. Ottieni la catena
$$ 01 \to 1'5' \to 53' \to 32 \to 2'0' \to 01 , $$
quindi questi cinque spigoli formano una classe. I passi nel ciclo danno altre quattro classi di questo tipo. Contengono i cinque spigoli $0i$, i cinque spigoli $0'i'$, i cinque spigoli $i(i+1)$, i cinque spigoli $i'(i+1)'$ e cinque dei dieci spigoli $ij'$. Gli altri cinque formano l'ultima classe
$$ 13' \to 35' \to 52' \to 24' \to 41' \to 13' . $$
Il programma `Dodecahedron` trova gli stessi numeri. Per il @thm:scc-gluing il risultato $X$ è una varietà chiusa di dimensione $3$, quindi $\chi(X) = 0$ per il @thm:pdual-closed. Ha una cella di dimensione $3$, sei facce e sei spigoli. Quindi il numero $V$ di vertici soddisfa $V - 6 + 6 - 1 = 0$, e $V = 1$.
:::

::: solution exr:scc-buser
Sia $\mu = |A - 1| \le \frac12$. La matrice $(A - 1)^T(A - 1) = 2 - A - A^T$ è simmetrica e commuta con $A$. $E$ è il suo autospazio relativo al più grande autovalore $\mu^2$. Quindi $A$ lascia invarianti $E$ ed $E^\perp$, ed esiste un $\mu' < \mu$ tale che $|(A - 1)x| \le \mu'|x|$ su $E^\perp$. Scegli $\eta > 0$ con $\eta < \frac{1}{12}(\mu - \mu')$. In particolare $\eta < \frac{1}{24}$. Scrivi $b = b' + b''$ con $b' \in E$ e $b'' \in E^\perp$.

Sia $S$ l'insieme degli $h \in \Gamma$ con $|B - 1| \le \eta$ e $|b''| < |b'|$. Per il Passo 2, con un versore $u \in E$, quest'insieme non è vuoto. Poiché $\Gamma$ è discreto, esiste un $h \in S$ con $|b|$ minimo, e $b \ne 0$. Siano $C$ e $c$ le parti di $[g, h]$. Per l'@eq:scc-commutator si ha $|C - 1| \le 2\mu\eta \le \eta$. Per l'@eq:scc-commutator-shift si ha $c = (A - 1)b + e$ con $|e| \le \eta|a| + 2\mu\eta(|a| + |b|)$. Se $B = 1$, allora $e = 0$. Se $B \ne 1$, allora $h$ ha inoltre una piccola parte di rotazione diversa da $1$, quindi $|a| \le |b|$ per la scelta di $g$, e $|e| \le 3\eta|b|$. In tutti e due i casi
$$ |c'| - |c''| \ge \mu|b'| - \mu'|b''| - 2|e| \ge (\mu - \mu')|b'| - 6\eta|b| \ge (\mu - \mu' - 12\eta)|b'| > 0 , $$
perché $|b| \le \sqrt{2}\,|b'| \le 2|b'|$. Quindi $[g, h] \in S$. Ma $|c| \le (\frac12 + 3\eta)|b| < |b|$, in contraddizione con la scelta di $h$.

Così ogni elemento con $|A - 1| \le \frac12$ è una traslazione. Questa dimostrazione usa due elementi di lunghezza minima e un commutatore, e nessun lemma sulle matrici che commutano. La dimostrazione del testo usa molti commutatori, mostra prima che le parti di rotazione piccole commutano, e richiede $|A - 1| < \frac14$. Quando leggi l'articolo, cerca tre cose: quali rotazioni si contano come piccole, quale elemento si sceglie come minimo, e dove si usa il quoziente compatto.
:::

::: solution exr:scc-wolf
I gruppi sono, a meno di isomorfismi, i seguenti e i loro prodotti diretti con un gruppo ciclico $\mathbb{Z}/m$ il cui ordine è primo con l'ordine del gruppo.

1. Il gruppo banale. Con il fattore $\mathbb{Z}/m$ ottieni tutti i gruppi ciclici.
2. I gruppi $Q_{4n}$, $n \ge 2$, di ordine $4n$, generati da $e^{i\pi/n}$ e $j$ in $SU(2)$.
3. Le controimmagini $\mathcal{T}^*$, $\mathcal{O}^*$, $\mathcal{I}^*$ in $SU(2)$ dei gruppi di rotazione del tetraedro, del cubo e dell'icosaedro, di ordini $24$, $48$ e $120$.
4. I gruppi $D_{2^k(2n+1)} = \langle x, y \mid x^{2^k} = y^{2n+1} = 1,\ xyx^{-1} = y^{-1} \rangle$ con $k \ge 3$ e $n \ge 1$.
5. I gruppi $T'_{8 \cdot 3^r}$ con $r \ge 2$. Sono generati da $Q_8$ e da un elemento $z$ di ordine $3^r$ tale che $ziz^{-1} = j$, $zjz^{-1} = k$, $zkz^{-1} = i$.

Che l'elenco sia completo è l'enunciato del teorema nella fonte. Verifichiamo le azioni. L'applicazione $x \mapsto pxq$ con quaternioni unitari $p$, $q$ ha un punto fisso $x$ esattamente se $p = xq^{-1}x^{-1}$, cioè se $\operatorname{Re} p = \operatorname{Re} q$. Allora $p$ e $q$ hanno lo stesso ordine.

*I gruppi da 1 a 3* sono sottogruppi di $SU(2)$ e agiscono per moltiplicazione a sinistra.

*Gruppo 4.* L'elemento $y$ agisca a sinistra con $p = e^{2\pi i/(2n+1)}$, e $x$ agisca a sinistra con $p = j$ e a destra con $q = e^{2\pi i/2^k}$. Le relazioni sono soddisfatte, poiché $j^{2^k} = 1$ per $k \ge 2$. Considera $y^sx^t$. Se $t$ è dispari, allora $p$ è ortogonale a $1$ e ha ordine $4$, mentre $q$ ha ordine $2^k \ge 8$. Se $t$ è pari, allora $p = \pm e^{2\pi is/(2n+1)}$ e l'ordine di $q$ è una potenza di $2$. Se gli ordini sono uguali, allora $p = \pm 1$, quindi $q = p$. Ora $p = (-1)^{t/2}$ e $q = e^{2\pi it/2^k}$. Se $q = 1$, allora $2^k$ divide $t$ e l'elemento è $1$. Se $q = -1$, allora $t$ è un multiplo dispari di $2^{k-1}$, quindi $\frac{t}{2}$ è pari e $p = 1$, e questa è una contraddizione. Quindi l'azione è libera ed è fedele.

*Gruppo 5.* Il gruppo $Q_8$ agisca a sinistra. L'elemento $z$ agisca a sinistra con $p = -\frac{1}{2}(1 + i + j + k)$, che ha ordine $3$ e dà $pip^{-1} = j$, $pjp^{-1} = k$, $pkp^{-1} = i$, e a destra con $q = e^{2\pi i/3^r}$. Considera $hz^t$ con $h \in Q_8$. Se $3$ non divide $t$, allora $p \in \mathcal{T}^*$ ha ordine $3$ o $6$, e $q$ ha ordine $3^r \ge 9$. Se $3$ divide $t$, allora $p = h$ ha ordine $1$, $2$ o $4$, e l'ordine di $q$ è una potenza di $3$. Quindi tutti e due sono $1$, e l'elemento è $1$.

*Il fattore* $\mathbb{Z}/m$ agisce per $e^{2\pi i/m}$ a destra. Questo commuta con le altre applicazioni, perché i loro fattori a destra sono numeri complessi. Per un prodotto di $g$ e un elemento di $\mathbb{Z}/m$ confrontiamo $p$ con $qq'$, dove $q'$ è una radice $m$-esima dell'unità. Gli ordini di $p$ e $q$ sono primi con $m$. Quindi ordini uguali di $p$ e $qq'$ danno $q' = 1$, e allora $g$ ha un punto fisso, quindi $g = 1$.
:::

::: solution exr:scc-words
Usa `Lengths(8)` del pacchetto `examples/G8/spaceforms`. Esamina $8(1 + 7 + \dots + 7^7) = 7\,686\,400$ parole. I numeri $\alpha$ e $\beta/\sqrt{u}$ della @prop:scc-octagon-lengths sono salvati come combinazioni intere di $1, \varepsilon, \varepsilon^2, \varepsilon^3$, così che lunghezze uguali vengono riconosciute esattamente.

| $(m, n)$ | $\ell$ | lettere | | $(m, n)$ | $\ell$ | lettere |
| --- | --- | --- | --- | --- | --- | --- |
| $(1, 1)$ | $3.05714$ | $1$ | | $(9, 6)$ | $7.10738$ | $4$ |
| $(3, 2)$ | $4.89690$ | $2$ | | $(9, 7)$ | $7.26316$ | $4$ |
| $(5, 3)$ | $5.82807$ | $2$ | | $(11, 8)$ | $7.59569$ | $4$ |
| $(5, 4)$ | $6.11428$ | $2$ | | $(13, 9)$ | $7.88069$ | $3$ |
| $(7, 5)$ | $6.67201$ | $3$ | | $(15, 10)$ | $8.13008$ | $4$ |

Per la @prop:scc-octagon-lengths ogni lunghezza appartiene a una coppia con $m$ dispari e $|m - n\sqrt{2}| \le 1$. La funzione `Candidates` elenca queste coppie nell'ordine di $m + n\sqrt{2}$. Le dieci coppie della tabella sono le sue prime dieci e ognuna si realizza. Quindi l'elenco non ha lacune. Bastano già le parole di al più $4$ lettere. La lunghezza $6.11428$ è il doppio della più piccola: è la geodetica minima percorsa due volte.
:::

::: solution exr:scc-lean
Da $AA^T = 1$ ottieni $A - 1 = A(1 - A)^T$. Il determinante di una trasposta è lo stesso e una matrice di ordine $3$ soddisfa $\det(-X) = -\det X$.

```lean
open Matrix in
example (A : Matrix (Fin 3) (Fin 3) ℝ) (h : A * Aᵀ = 1) (hd : A.det = 1) :
    (A - 1).det = 0 := by
  have h₁ : A - 1 = A * (1 - A)ᵀ := by
    rw [transpose_sub, transpose_one, mul_sub, mul_one, h]
  have h₂ : (A - 1).det = (1 - A).det := by
    conv_lhs => rw [h₁, det_mul, hd, one_mul, det_transpose]
  have h₃ : (1 - A).det = -(A - 1).det := by
    rw [← neg_sub A 1, det_neg]
    norm_num
  linarith
```
:::
