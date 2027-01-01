---
title: Soluzioni
source: content/C5-data-analysis/09-spectral-clustering/solutions.md
source_hash: "0a2549a0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:spc-opening
1. La somma dei gradi è il doppio del numero di archi, $2 \cdot 78 = 156$. La diagonale di $L = D - A$ è formata dai gradi, quindi la traccia di $L$ è anch'essa 156.
2. Il vettore di Fiedler $f$ è ortogonale all'autovettore $\mathbf{1}$ relativo a $\lambda_1 = 0$, quindi $\sum_i f_i = 0$. Poiché $f \ne 0$, ha componenti di entrambi i segni.
3. Se manteniamo la regola secondo cui una componente negativa indica il club dell'istruttore, il segno classifica erroneamente tutti i membri tranne 3 e 9. Ma la partizione in due insiemi è la stessa. Se associamo ogni lato al club della maggioranza dei suoi membri, il segno classifica di nuovo erroneamente solo i membri 3 e 9.
:::

::: answer chk:spc-graphs
1. $\sum_i d_i = \sum_i \sum_j w_{ij}$. I termini diagonali sono 0 e ogni coppia $i < j$ compare due volte, come $w_{ij}$ e $w_{ji} = w_{ij}$.
2. Nel grafo dei $k$ primi vicini ogni punto è collegato ai propri $k$ punti più vicini. Nel grafo reciproco un punto è collegato a $j$ solo se $j$ è anch'esso tra i $k$ più vicini di quel punto. Un punto lontano da tutti gli altri non è tra i più vicini di nessuno, quindi il suo grado è 0.
3. Per $\sigma \to 0$ ogni peso tende a 0 e il peso delle coppie più vicine domina sempre di più gli altri. Per $\sigma \to \infty$ ogni peso tende a 1 e $W$ tende al grafo completo, che non contiene alcuna informazione sui dati.
:::

::: answer chk:spc-laplacians
1. $D^{-1/2} L_{\mathrm{sym}} D^{1/2} = D^{-1/2} D^{-1/2} L D^{-1/2} D^{1/2} = D^{-1} L = L_{\mathrm{rw}}$.
2. La dimensione è 3. Una base è data da $D^{1/2} \mathbf{1}_{A_1}$, $D^{1/2} \mathbf{1}_{A_2}$, $D^{1/2} \mathbf{1}_{A_3}$ relative alle tre componenti $A_j$.
3. Un grafo connesso ha una sola componente, quindi per la parte 4 del @thm:spc-laplacians l'autovalore 0 ha molteplicità 1 e $\lambda_2 > \lambda_1 = 0$.
:::

::: answer chk:spc-cuts
1. Le metà $\{1, 2\}$ e $\{3, 4\}$ hanno un taglio di peso 1, dimensioni 2 e 2 e volumi 3 e 3. Quindi il taglio rapportato è $\frac12 + \frac12 = 1$ e il taglio normalizzato è $\frac13 + \frac13 = \frac23$.
2. Il taglio di un singolo vertice è il suo grado, che è piccolo per un vertice con pochi archi. Una partizione in due insiemi grandi di un grafo con gruppi densi deve tagliare molti archi, a meno che non segua i gruppi.
3. Un autovettore $g$ di $L_{\mathrm{rw}}$ relativo a $\lambda_2$, cioè $g = D^{-1/2} u$ per un autovettore $u$ di $L_{\mathrm{sym}}$. Soddisfa $L g = \lambda_2 D g$.
:::

::: answer chk:spc-algorithm
1. Un'altra base è $U Q$ con $Q$ ortogonale, e questa manda $t_i$ in $Q^{\mathsf T} t_i$. Tutte le distanze tra i punti restano invariate, quindi ogni partizione ha lo stesso valore della funzione obiettivo e k-means++ sceglie con le stesse probabilità.
2. Le righe sono $u_i = \sqrt{d_i / \operatorname{vol} A_j} \, q_j$ per $i \in A_j$. La loro lunghezza $\sqrt{d_i / \operatorname{vol} A_j}$ è piccola quando $d_i$ è piccolo.
3. Ogni passo di Lanczos richiede un prodotto per $L_{\mathrm{sym}}$, che costa $O(nk)$ operazioni, e poche centinaia di passi forniscono gli autovettori che ci servono. Un risolutore denso costa $O(n^3)$ operazioni e memorizza $n^2$ numeri.
:::

::: answer chk:spc-perturbation
1. La matrice dei gradi e $W$ sono entrambe lineari nei pesi, quindi il laplaciano di $W_0 + W_1$ è $(D_0 + D_1) - (W_0 + W_1) = L_0 + E$.
2. $\lambda_{k + 1}(L_0)$ è il più piccolo autovalore non nullo tra i gruppi, quindi misura quanto bene il gruppo peggiore resta unito. Il divario soddisfa $\delta \ge \lambda_{k + 1}(L_0) - \lVert E \rVert$, quindi un $\lambda_{k + 1}(L_0)$ piccolo dà un divario piccolo e una stima grande.
3. Nulla, poiché il seno di un angolo è al più 1 in ogni caso.
:::

::: answer chk:spc-cheeger
1. Per $a, b > 0$, $\frac{1}{\min(a, b)} \le \frac1a + \frac1b \le \frac{2}{\min(a, b)}$. Moltiplica per $w(S, \bar S)$ con $a = \operatorname{vol} S$ e $b = \operatorname{vol} \bar S$.
2. La @prop:spc-sweep richiede un supporto di volume al più $\operatorname{vol} V / 2$. Sottrarre la mediana pesata rende i supporti sia di $z^+$ sia di $z^-$ abbastanza piccoli e non aumenta il quoziente di Rayleigh.
3. $0.01 \le \varphi(G) \le \sqrt{0.04} = 0.2$.
:::

## Esercizi

::: solution exr:spc-path-laplacian
$D = \operatorname{diag}(1, 2, 2, 1)$. $L$ ha le righe $(1, -1, 0, 0)$, $(-1, 2, -1, 0)$, $(0, -1, 2, -1)$, $(0, 0, -1, 1)$. $L_{\mathrm{sym}}$ ha diagonale 1, gli elementi $-1/\sqrt 2$ per gli archi $\{1, 2\}$ e $\{3, 4\}$, e $-\frac12$ per $\{2, 3\}$. Per $L_{\mathrm{rw}} g = \lambda g$, le prime due righe danno $g_1 - g_2 = \lambda g_1$ e $g_2 - (g_1 + g_3)/2 = \lambda g_2$. Per $g = (a, b, b, a)$ esse danno $b = (1 - \lambda) a$ e $\lambda = 0$ oppure $\lambda = \frac32$. Per $g = (a, b, -b, -a)$ esse danno $\lambda = \frac12$ oppure $\lambda = 2$. Gli autovettori sono $(1, 1, 1, 1)$, $(2, 1, -1, -2)$, $(2, -1, -1, 2)$ e $(1, -1, 1, -1)$ relativi a $0$, $\frac12$, $\frac32$, $2$. Per il @thm:spc-laplacians, $L_{\mathrm{sym}}$ ha gli stessi autovalori di $L_{\mathrm{rw}}$.
:::

::: solution exr:spc-conductance-hand
I gradi sono 5 per i vertici 0, 2, 3, 7, 8, poi 4 per 1, 4, 5, 6, 9, e 1 per la foglia, quindi $\operatorname{vol} V = 46$. La foglia ha $\varphi = 1/1 = 1$. Il gruppo di destra ha taglio 2 e volume 22, quindi $\varphi = 2/22 = 1/11 = 0.0909$. L'insieme $\{0, \dots, 4\}$ ha taglio 3, dovuto ai due ponti e alla foglia, e volume 23, quindi $\varphi = 3/23 = 0.1304$. Tutti e tre superano $\lambda_2 / 2 = 0.0695$.
:::

::: solution exr:spc-star
Il centro ha grado $m$ e ogni foglia grado 1, quindi $M = D^{-1/2} W D^{-1/2}$ ha gli elementi $1/\sqrt m$ tra il centro e ogni foglia. Un vettore che vale 0 nel centro e somma 0 sulle foglie soddisfa $M x = 0$, e questo dà l'autovalore 1 di $L_{\mathrm{sym}} = I - M$ con molteplicità $m - 1$. Sul sottospazio generato dal vettore indicatore del centro $e_c$ e da quello delle foglie $v$, si ha $M e_c = v / \sqrt m$ e $M v = \sqrt m \, e_c$. Quindi $M$ ha lì gli autovalori $\pm 1$, e $L_{\mathrm{sym}}$ ha 0 e 2. Un insieme di $a$ foglie ha taglio $a$ e volume $a \le m$, quindi $\varphi = 1$. Un insieme contenente il centro ha come complementare un insieme di foglie, con la stessa conduttanza. Quindi $\varphi(K_{1, m}) = 1$.
:::

::: solution exr:spc-incidence
La riga $e$ di $B$ ha $+1$ in $i$ e $-1$ in $j$, quindi $(B f)_e = f_i - f_j$, e $f^{\mathsf T} B^{\mathsf T} \Omega B f = \sum_e w_e (f_i - f_j)^2$. L'elemento $(i, i)$ di $B^{\mathsf T} \Omega B$ è $\sum_{e \ni i} w_e = d_i$, e l'elemento $(i, j)$ è $-w_{ij}$. Quindi $B^{\mathsf T} \Omega B = L$, e la forma è la somma sugli archi.
:::

::: solution exr:spc-gershgorin
La riga $i$ di $L_{\mathrm{rw}} = I - D^{-1} W$ ha elemento diagonale 1 e gli altri elementi $-w_{ij} / d_i$, i cui valori assoluti hanno somma 1. Quindi ogni disco ha centro 1 e raggio 1, e interseca l'asse reale in $[0, 2]$. Gli autovalori sono reali per il @thm:spc-laplacians, quindi appartengono a $[0, 2]$. Per $L$, il disco della riga $i$ ha centro $d_i$ e raggio $d_i$, e si ottiene $[0, 2 d_{\max}]$.
:::

::: solution exr:spc-d-inner
$\langle L_{\mathrm{rw}} x, y \rangle_D = (D^{-1} L x)^{\mathsf T} D y = x^{\mathsf T} L y$, che è simmetrico in $x$ e $y$ poiché $L$ è simmetrica. Quindi $L_{\mathrm{rw}}$ è autoaggiunto rispetto al prodotto scalare $\langle \cdot, \cdot \rangle_D$, e il teorema spettrale in questo spazio con prodotto scalare dà autovalori reali e una base di autovettori ortonormali rispetto ad esso.
:::

::: solution exr:spc-bipartite
Sia una componente $C$ bipartita con le parti $X$ e $Y$, e sia $g = \mathbf{1}_X - \mathbf{1}_Y$. Ogni arco di $C$ ha $(g_i - g_j)^2 = 4 = 2 g_i^2 + 2 g_j^2$, e gli altri archi danno 0 in entrambi i membri. Quindi $g^{\mathsf T} L g = 2 g^{\mathsf T} D g$, e $R(g) = 2$. Il più grande autovalore di $L_{\mathrm{sym}}$ è il massimo di $R(D^{-1/2} v)$, che è al più 2 e qui è uguale a 2, quindi 2 è un autovalore. Viceversa, sia $R(g) = 2$. L'uguaglianza in $(g_i - g_j)^2 \le 2 g_i^2 + 2 g_j^2$ implica $(g_i + g_j)^2 = 0$, quindi $g_j = -g_i$ su ogni arco. Su una componente dove $g$ non è identicamente nullo, $\lvert g \rvert$ è costante e positiva, e gli insiemi dove $g > 0$ e $g < 0$ la dividono in due parti senza archi interni in nessuna delle due.
:::

::: solution exr:spc-kway-ratio
1. Le colonne hanno supporti disgiunti e lunghezza 1. Per la colonna $j$, un arco dà $(h_{ij} - h_{lj})^2 = 1 / \lvert A_j \rvert$ quando collega $A_j$ a $\bar A_j$, e 0 altrimenti. Quindi $h_j^{\mathsf T} L h_j = w(A_j, \bar A_j) / \lvert A_j \rvert$, e la traccia è la somma.
2. Per l'@eq:eym-trace-max, il massimo di $\operatorname{tr}(H^{\mathsf T} (-L) H)$ è la somma dei $k$ autovalori più grandi di $-L$, cioè $-(\lambda_1 + \dots + \lambda_k)$, raggiunto negli autovettori.
3. $\lambda_1 = 0$, quindi $\operatorname{RatioCut} = \operatorname{tr}(H^{\mathsf T} L H) \ge \lambda_2 + \dots + \lambda_k$.
:::

::: solution exr:spc-kway-ncut
Ora $h_j^{\mathsf T} D h_j = \operatorname{vol} A_j / \operatorname{vol} A_j = 1$ e gli altri elementi di $H^{\mathsf T} D H$ sono 0. Come prima, $h_j^{\mathsf T} L h_j = w(A_j, \bar A_j) / \operatorname{vol} A_j$. Con $T = D^{1/2} H$, $T^{\mathsf T} T = I_k$ e $\operatorname{tr}(H^{\mathsf T} L H) = \operatorname{tr}(T^{\mathsf T} L_{\mathrm{sym}} T)$. L'@eq:eym-trace-max per $-L_{\mathrm{sym}}$ dà la minorazione $\lambda_1 + \dots + \lambda_k$ di $L_{\mathrm{sym}}$, con $\lambda_1 = 0$. Il valore minimo su tutte le $T$ a colonne ortonormali è raggiunto negli autovettori, cioè in $U$.
:::

::: solution exr:spc-perturbation-rows
1. $\lVert \hat U - Z Q \rVert_F^2 = \operatorname{tr}(\hat U^{\mathsf T} \hat U) + \operatorname{tr}(Q^{\mathsf T} Z^{\mathsf T} Z Q) - 2 \operatorname{tr}(Q^{\mathsf T} Z^{\mathsf T} \hat U) = 2k - 2 \operatorname{tr}(R P^{\mathsf T} P \cos \Theta \, R^{\mathsf T}) = 2k - 2 \sum_i \cos \theta_i$. Per $c \in [0, 1]$, $1 - c \le 1 - c^2$.
2. Con $\theta_{\max}$ l'angolo più grande, $\sum_i \sin^2 \theta_i \le k \sin^2 \theta_{\max} = k \lVert \sin \Theta \rVert^2 \le k \lVert E \rVert^2 / \delta^2$ per il @thm:spc-perturbation.
3. Se $N$ righe si trovano a distanza $r$ o più, allora $N r^2 \le \lVert \hat U - Z Q \rVert_F^2 \le 2k \lVert E \rVert^2 / \delta^2$.
:::

::: solution exr:spc-cheeger-tight
1. I vertici di $Q_d$ sono i vettori $x \in \{0, 1\}^d$. Per $s \subseteq \{1, \dots, d\}$ sia $\chi_s(x) = (-1)^{\sum_{b \in s} x_b}$. Cambiare la coordinata $b$ cambia il segno di $\chi_s$ quando $b \in s$, quindi $L \chi_s = 2 \lvert s \rvert \chi_s$. Il grafo è $d$-regolare, quindi $L_{\mathrm{sym}} = L / d$ e $\lambda_2 = 2/d$. L'insieme $\{x_1 = 0\}$ ha $2^{d - 1}$ vertici, volume $d \, 2^{d - 1}$ e taglio $2^{d - 1}$, quindi la sua conduttanza è $1/d = \lambda_2 / 2$. Quindi $\varphi(Q_d) \le 1/d$, e il primo membro del @thm:spc-cheeger dà $\varphi(Q_d) \ge \lambda_2 / 2 = 1/d$.
2. I vettori $\cos(2 \pi j v / n)$ e $\sin(2 \pi j v / n)$ sono autovettori di $L$ relativi a $2 - 2 \cos(2 \pi j / n)$, e $L_{\mathrm{sym}} = L / 2$, quindi $\lambda_2 = 1 - \cos(2\pi/n)$. Un insieme che è unione di $r \ge 1$ archi del ciclo ha taglio $2r \ge 2$, e il lato più piccolo ha volume al più $n$, quindi $\varphi \ge 2/n$, con uguaglianza per un arco di $n/2$ vertici. Poiché $\sqrt{2 \lambda_2} = 2 \sin(\pi/n)$, il rapporto è $(2/n) / (2 \sin(\pi / n)) \to 1/\pi$.
:::

::: solution exr:spc-ncut-assoc
$\operatorname{vol} A = w(A, A) + w(A, B)$, quindi $w(A, B) / \operatorname{vol} A = 1 - w(A, A) / \operatorname{vol} A$, e lo stesso vale per $B$. Sommando si ottiene $\operatorname{Ncut} = 2 - \operatorname{Nassoc}$. Per il taglio rapportato non vale un'identità di questo tipo: $\lvert A \rvert$ non dipende dagli archi, e due partizioni con le stesse dimensioni e lo stesso taglio possono differire molto nei pesi interni.
:::

::: solution exr:spc-ncut-walk
$(\pi P)_j = \sum_i (d_i / \operatorname{vol} V) (w_{ij} / d_i) = d_j / \operatorname{vol} V$, quindi $\pi$ è stazionaria. $\Pr(X_0 \in A, X_1 \in \bar A) = \sum_{i \in A} \sum_{j \in \bar A} (d_i / \operatorname{vol} V)(w_{ij} / d_i) = w(A, \bar A) / \operatorname{vol} V$, e $\Pr(X_0 \in A) = \operatorname{vol} A / \operatorname{vol} V$. Quindi la prima probabilità condizionata è $w(A, \bar A) / \operatorname{vol} A$, la seconda è $w(A, \bar A) / \operatorname{vol} \bar A$, e la loro somma è $\operatorname{Ncut}(A, \bar A)$. La conduttanza $\varphi(A)$ è la maggiore delle due.
:::

::: hint exr:spc-karate-lanczos
Con il vettore iniziale della @sec:spc-algorithm, 17 passi sono sufficienti. L'errore su $\lambda_2$ è $5.3 \cdot 10^{-10}$ dopo 16 passi e $3.0 \cdot 10^{-11}$ dopo 17. Il vettore converge più lentamente, come ci si aspetta dal @thm:arn-kaniel-paige: dopo 16 passi l'errore massimo sulla sua componente è $1.0 \cdot 10^{-5}$. Il miglior insieme di scansione è il club del responsabile con il membro 9, di conduttanza $10/76 = 0.1316$.
:::

::: hint exr:spc-moons-graph
Conta prima le componenti. Un grafo con più di due componenti divide una luna, e un grafo con archi tra le lune nelle loro zone vicine può unirle. Il grafo gaussiano è sempre connesso, quindi conta solo l'entità dei pesi tra le lune.
:::

::: hint exr:spc-digits-variants
Usa il metodo di Lanczos con riortogonalizzazione completa per ogni grafo, con 200 passi, e controlla i residui delle coppie di Ritz. Trova i cluster degli 1 nella tabella di contingenza, come nella @fig:spc-digits.
:::

::: hint exr:spc-blobs-gap
Calcola i sei autovalori più piccoli con un risolutore denso per ogni $\sigma$. Per $\sigma$ piccolo il grafo si spezza in più di tre pezzi, e per $\sigma$ grande i tre gruppi si fondono.
:::

::: solution exr:spc-lean-ones
Dopo `ext i`, l'obiettivo è la riga $i$ di $L \mathbf{1}$. La formula della riga la trasforma in $\sum_{j \sim i} (1 - 1)$, che `simp` riduce a 0.

```lean
import Mathlib.Combinatorics.SimpleGraph.LapMatrix

open Matrix

theorem spc_lap_ones {V : Type*} [Fintype V] [DecidableEq V] (G : SimpleGraph V) [DecidableRel G.Adj] :
    G.lapMatrix ℝ *ᵥ (fun _ => (1 : ℝ)) = 0 := by
  ext i
  rw [SimpleGraph.lapMatrix_mulVec_apply']
  simp
```
:::
