---
title: Macchine a vettori di supporto
source: content/C5-data-analysis/11-kernel-methods/05-krn-svm.md
source_hash: "17913e06"
translator: agent
reviewed_by: ""
---

C4 ha ricavato la macchina a vettori di supporto per punti $x_i \in \mathbb{R}^p$ (lì $a_i$) con etichette $y_i \in \{-1, +1\}$. La sua versione a margine morbido, l'@eq:ldual-soft-margin, minimizza $\frac12 \lVert w \rVert^2 + C \sum_i \xi_i$ con il vincolo $y_i (\langle w, x_i \rangle + \beta) \ge 1 - \xi_i$ e $\xi \ge 0$. Il suo duale è l'@eq:ldual-svm-dual con il vincolo di intervallo $0 \le \lambda_i \le C$ (@prop:ldual-svm-dual), e l'@alg:ldual-svm-coordinate risolve il duale due moltiplicatori alla volta. Questa sezione porta il metodo in un RKHS e dimostra che il kernel entra in gioco solo attraverso la matrice di Gram.

## La perdita a cerniera

Un classificatore $g = f + \beta$ predice l'etichetta di $x$ con il segno di $g(x)$. Su un punto etichettato $(x, y)$ il suo *margine* è $m = y \, g(x)$: positivo quando il segno è corretto, e grande quando il punto è lontano dal confine e dalla parte giusta.

::: definition def:krn-hinge (Perdita a cerniera)
La **perdita a cerniera** di un margine $m \in \mathbb{R}$ è $\max(0, 1 - m)$.
:::

::: lean def:krn-hinge
:::

La perdita a cerniera sta sopra la perdita 0-1, che vale 1 per $m \le 0$ e 0 per $m > 0$, quindi la somma delle perdite a cerniera è una maggiorazione del numero di errori di addestramento. La @fig:krn-hinge la confronta con altre due perdite convesse che sostituiscono la perdita 0-1.

::: figure fig:krn-hinge {fig=c5-krn-hinge width=0.95}
Quattro perdite in funzione del margine $m$: la perdita 0-1, la perdita a cerniera $\max(0, 1 - m)$, la perdita logistica $\log_2(1 + e^{-m})$, che vale 1 in $m = 0$, e la perdita quadratica $(1 - m)^2$, che ricomincia a crescere per $m > 1$. Le ultime tre stanno sopra la perdita 0-1.
:::

Il margine morbido è la perdita a cerniera sotto altra forma. Per $w$ e $\beta$ fissi, la funzione obiettivo cresce con $\xi_i$, quindi il valore migliore di $\xi_i$ è il maggiore tra i suoi limiti $1 - y_i (\langle w, x_i \rangle + \beta)$ e 0, cioè la perdita a cerniera del margine di $x_i$. Eliminando $\xi$, il problema @eq:ldual-soft-margin diventa la minimizzazione di $\frac12 \lVert w \rVert^2 + C \sum_i \max(0, 1 - y_i (\langle w, x_i \rangle + \beta))$, senza vincoli.

## La forma con il kernel

Nell'RKHS del kernel lineare la norma di $\langle w, \cdot \rangle$ è $\lVert w \rVert$ (@sec:krn-rkhs), e questo suggerisce la forma generale.

::: definition def:krn-soft-svm (Macchina a vettori di supporto con margine morbido)
Sia $k$ un kernel definito positivo su $\mathcal{X}$ con RKHS $\mathcal{H}$, siano $(x_i, y_i)$, $i = 1, \dots, n$, punti etichettati con $y_i \in \{-1, +1\}$, e sia $C > 0$. La **macchina a vettori di supporto con margine morbido** minimizza
$$ \frac12 \lVert f \rVert_{\mathcal{H}}^2 + C \sum_{i = 1}^n \max\big(0, \, 1 - y_i (f(x_i) + \beta)\big) $$ {#eq:krn-soft-svm}
su $f \in \mathcal{H}$ e $\beta \in \mathbb{R}$, e classifica $x$ con il segno di $f(x) + \beta$.
:::

::: lean def:krn-soft-svm
:::

::: theorem thm:krn-svm-dual (Il duale con il kernel)
Nella @def:krn-soft-svm, supponi che entrambe le etichette compaiano, e sia $K$ la matrice di Gram dei punti.

1. Il problema dell'@eq:krn-soft-svm ammette un punto di minimo $(f^*, \beta^*)$ e $f^*$ è unico.
2. Il problema duale
$$ \text{massimizza } \sum_i \lambda_i - \frac12 \sum_{i, l} \lambda_i \lambda_l \, y_i y_l \, K_{il} \quad \text{con il vincolo} \quad 0 \le \lambda_i \le C , \quad \sum_i \lambda_i y_i = 0 $$ {#eq:krn-svm-dual}
ammette un punto di massimo, il cui valore è uguale al minimo dell'@eq:krn-soft-svm e per ogni punto di massimo $\lambda^*$
$$ f^*(x) + \beta^* = \sum_{i = 1}^n \lambda^*_i y_i \, k(x, x_i) + \beta^* . $$
:::

::: proof
*Punti con la stessa matrice di Gram.* Per il teorema spettrale $K = \sum_j \mu_j u_j u_j^{\mathsf T}$ con $\mu_j \ge 0$. Sia $a_i \in \mathbb{R}^n$ con componenti $\sqrt{\mu_j} \, u_{ji}$. Allora $\langle a_i, a_l \rangle = K_{il}$.

*Riduzione a C4.* La funzione obiettivo ha la forma dell'@eq:krn-penalized con un'intercetta e $\Omega(t) = t^2 / 2$, quindi per il @thm:krn-representer possiamo prendere $f = \sum_l c_l k(\cdot, x_l)$. Poni $w = \sum_l c_l a_l$. Per l'@eq:krn-finite, $f(x_i) = (K c)_i = \langle w, a_i \rangle$ e $\lVert f \rVert_{\mathcal{H}}^2 = c^{\mathsf T} K c = \lVert w \rVert^2$. Quindi su queste $f$ la funzione obiettivo coincide con quella del problema del margine morbido per i punti $a_i$, con $\xi$ eliminato, in $w$ nello spazio generato dagli $a_i$. Un vettore $w$ fuori da questo spazio è la somma della sua proiezione sullo spazio e di una parte ortogonale a tutti gli $a_i$. Quella parte non cambia alcun $\langle w, a_i \rangle$ e fa solo aumentare $\lVert w \rVert^2$. Così i due problemi hanno lo stesso minimo, e un punto di minimo $w^*$ in $\mathbb{R}^n$ sta nello spazio generato e fornisce un punto di minimo $f^*$.

*Esistenza.* Il punto $w = 0$, $\beta = 0$, $\xi_i = 2$ è ammissibile e ha valore $2 C n$. Sui punti ammissibili con valore al più $2 C n$ vale $\lVert w \rVert^2 \le 4 C n$ e $0 \le \xi_i \le 2 n$. Un punto con $y_i = 1$ dà $\beta \ge 1 - \xi_i - \langle w, a_i \rangle$, e un punto con $y_l = -1$ dà $\beta \le \xi_l - 1 - \langle w, a_l \rangle$. Quindi questo insieme è chiuso e limitato, e la funzione obiettivo continua ha un minimo su di esso. La funzione obiettivo è strettamente convessa in $w$, quindi $w^*$ è unico, e lo è anche $f^*$ tra i punti di minimo nello spazio $S$ generato dalle $k(\cdot, x_i)$. Poiché $\Omega(t) = t^2 / 2$ è strettamente crescente per $t \ge 0$, la parte 2 del @thm:krn-representer colloca ogni punto di minimo in $S$, quindi $f^*$ è unico.

*Dualità.* Lo stesso punto soddisfa le disuguaglianze strette $y_i (\langle w, a_i \rangle + \beta) = 0 > 1 - \xi_i = -1$ e $\xi_i > 0$, quindi verifica la condizione di Slater. Per il @thm:ldual-strong-duality il duale ha un punto di massimo e lo stesso valore. Il duale del problema del margine morbido è l'@eq:ldual-svm-dual con il vincolo di intervallo, e $\lVert \sum_i \lambda_i y_i a_i \rVert^2 = \sum_{i, l} \lambda_i \lambda_l y_i y_l K_{il}$ lo trasforma nell'@eq:krn-svm-dual. Per un punto di massimo $\lambda^*$, il punto di minimo $(w^*, \beta^*, \xi^*)$ minimizza la lagrangiana in $\lambda^*$ (@thm:kkt-convex-slater). La lagrangiana è $\frac12 \lVert w \rVert^2 - \sum_i \lambda^*_i y_i \langle w, a_i \rangle$ più termini indipendenti da $w$, quindi $w^* = \sum_i \lambda^*_i y_i a_i$. Allora $f^*(x) = \sum_i \lambda^*_i y_i k(x, x_i)$, come si voleva dimostrare.
:::

::: lean thm:krn-svm-dual
:::

La funzione di decisione richiede $k(x, x_i)$ per i punti con $\lambda^*_i > 0$, i [[support-vector|vettori di supporto]]. La condizione di complementarità di C4 dice quali sono.

::: proposition prop:krn-support-vectors (Vettori di supporto e condizioni KKT)
Siano $(f^*, \beta^*)$ e $\lambda^*$ come nel @thm:krn-svm-dual, e sia $m_i = y_i (f^*(x_i) + \beta^*)$. Allora
$$ \lambda^*_i = 0 \Rightarrow m_i \ge 1 , \qquad 0 < \lambda^*_i < C \Rightarrow m_i = 1 , \qquad \lambda^*_i = C \Rightarrow m_i \le 1 . $$
Quindi un punto con $m_i > 1$ ha $\lambda^*_i = 0$, un punto con $m_i < 1$ ha $\lambda^*_i = C$, e $\beta^* = y_i - f^*(x_i)$ per ogni $i$ con $0 < \lambda^*_i < C$.
:::

::: proof
Sia $\eta_i \ge 0$ il moltiplicatore di $\xi_i \ge 0$. Come in C4, la stazionarietà in $\xi_i$ dà $\lambda^*_i + \eta^*_i = C$ e per il @thm:kkt-convex-slater la condizione di complementarità dà $\lambda^*_i (1 - \xi^*_i - m_i) = 0$ e $\eta^*_i \xi^*_i = 0$. Se $\lambda^*_i < C$, allora $\eta^*_i > 0$, quindi $\xi^*_i = 0$ e l'ammissibilità dà $m_i \ge 1$. Se $\lambda^*_i > 0$, allora $m_i = 1 - \xi^*_i \le 1$. Entrambe valgono quando $0 < \lambda^*_i < C$, quindi $m_i = 1$, e allora $f^*(x_i) + \beta^* = y_i$ poiché $y_i^2 = 1$.
:::

::: lean prop:krn-support-vectors
:::

## Ottimizzazione sequenziale minima

Poni $G_i = 1 - y_i \sum_l \lambda_l y_l K_{il}$, la derivata parziale della funzione obiettivo duale rispetto a $\lambda_i$. Allora $f(x_i) = y_i (1 - G_i)$, e $m_i \ge 1$ si legge come $y_i \beta \ge G_i$. Ordiniamo le condizioni della @prop:krn-support-vectors secondo il segno di $y_i$. Valgono per un certo $\beta$ esattamente quando $\beta \ge y_i G_i$ per $i$ in
$$ I_{\mathrm{up}} = \{i : y_i = 1, \lambda_i < C\} \cup \{i : y_i = -1, \lambda_i > 0\} , $$
e $\beta \le y_i G_i$ per $i$ in $I_{\mathrm{low}}$, lo stesso insieme con $C$ e $0$ scambiati. Questi sono gli indici nei quali $\lambda_i$ può variare di $+y_i t$, oppure di $-y_i t$, per un piccolo $t > 0$. Quindi un $\lambda$ ammissibile soddisfa le condizioni KKT esattamente quando $\max_{I_{\mathrm{up}}} y_i G_i \le \min_{I_{\mathrm{low}}} y_i G_i$.

Il metodo di Platt sposta due moltiplicatori alla volta [@platt1998]. Si sposta $\lambda_r$ di $y_r t$ e $\lambda_s$ di $-y_s t$, e così si conserva $\sum_i \lambda_i y_i$. La funzione obiettivo duale varia lungo questa retta con pendenza $y_r G_r - y_s G_s$ in $t = 0$ e derivata seconda $-(K_{rr} + K_{ss} - 2 K_{rs})$. Dove C4 prendeva tutte le coppie a turno, noi prendiamo la coppia che viola di più la condizione, con $r$ indice del valore massimo di $y_i G_i$ in $I_{\mathrm{up}}$ e $s$ quello del valore minimo in $I_{\mathrm{low}}$.

::: algorithm alg:krn-svm-smo (SMO per il duale con il kernel)
Input: la matrice di Gram $K$, le etichette $y$, il limite $C$, una tolleranza $\tau > 0$.
1. $\lambda \leftarrow 0$, $G \leftarrow \mathbf{1}$
2. ripeti:
3. $\quad r \leftarrow \arg\max_{i \in I_{\mathrm{up}}} y_i G_i$, $\; s \leftarrow \arg\min_{i \in I_{\mathrm{low}}} y_i G_i$, $\; \delta \leftarrow y_r G_r - y_s G_s$
4. $\quad$ se $\delta \le \tau$: fermati
5. $\quad t \leftarrow \delta / (K_{rr} + K_{ss} - 2 K_{rs})$, oppure $+\infty$ quando il denominatore è 0, ridotto in modo che $\lambda_r + y_r t$ e $\lambda_s - y_s t$ restino in $[0, C]$
6. $\quad \lambda_r \leftarrow \lambda_r + y_r t$, $\; \lambda_s \leftarrow \lambda_s - y_s t$, $\; G_i \leftarrow G_i - t \, y_i (K_{ir} - K_{is})$ per ogni $i$
7. $\beta \leftarrow$ la media di $y_i G_i$ sugli $i$ con $0 < \lambda_i < C$, oppure il punto medio tra i due estremi quando non ce ne sono
:::

La funzione `SMO` del pacchetto `kernel` segue l'algoritmo. Il suo passo 6 è:

```go file=examples/C5/kernel/smo.go region=krn-svm-smo
lam[r] += y[r] * t
lam[s] -= y[s] * t
for i := 0; i < n; i++ {
    G[i] -= t * y[i] * (K[i][r] - K[i][s])
}
```

Ogni passo costa $O(n)$ operazioni e aumenta la funzione obiettivo duale. Il programma non calcola mai $w$: al suo posto conserva $G$.

## Tre esempi

La @fig:krn-svm esegue il metodo con il kernel lineare e $C = 1$ su 40 punti simulati in due nuvole sovrapposte (seme 20261226). Trova $w = (1.1726, 0.8966)$, $\beta = -2.9080$ e 8 vettori di supporto. Tre hanno $0 < \lambda_i < C$ e stanno sui bordi della striscia; dei 5 con $\lambda_i = C$, 4 stanno dentro la striscia e 1 dalla parte sbagliata.

::: figure fig:krn-svm {fig=c5-krn-svm width=0.95}
La macchina a vettori di supporto con margine morbido, con kernel lineare e $C = 1$, su 40 punti simulati: 20 con etichetta $-1$ attorno a $(0, 0)$ (vuoti) e 20 con etichetta $+1$ attorno a $(2.5, 2.5)$ (pieni). La linea continua è $\langle w, x \rangle + \beta = 0$ e le linee tratteggiate sono i livelli $\pm 1$, una striscia di larghezza $2 / \lVert w \rVert = 1.355$. Gli 8 vettori di supporto sono cerchiati. Un punto pieno non cerchiato sta un po' fuori dalla striscia, con margine 1.216.
:::

La @fig:krn-svm-rings torna agli anelli con il kernel gaussiano di ampiezza 1 e $C = 10$. L'SMO si ferma quando $\delta \le 10^{-9}$, e le condizioni KKT, verificate di nuovo a partire da $K$, valgono entro $10^{-6}$. Ci sono 23 vettori di supporto, nessuno con $\lambda_i = C$, quindi il classificatore separa gli anelli di addestramento. Non commette alcun errore sui 300 punti di prova, contro i 104 errori del kernel lineare nella @sec:krn-opening.

::: figure fig:krn-svm-rings {fig=c5-krn-svm-rings width=0.95}
La macchina a vettori di supporto con kernel gaussiano sugli anelli simulati, con ampiezza 1 e $C = 10$. La curva continua è il confine $f(x) + \beta = 0$, a una distanza dal centro tra 1.75 e 2. Le curve tratteggiate sono i livelli $\pm 1$: il livello $+1$ lungo il bordo esterno dell'anello interno, e il livello $-1$ poco dentro l'anello esterno e di nuovo in alcuni archi al di fuori di esso. I 23 vettori di supporto sono cerchiati.
:::

I tumori del Capitolo 5 sono 569 tumori mammari, 212 maligni e 357 benigni, misurati da immagini [@street1993]. Come fa il Capitolo 5, usiamo le 10 misure il cui nome termina con `_mean`, e assegniamo ai tumori maligni l'etichetta $+1$. Una divisione casuale (seme 20261111) mette 400 tumori nell'insieme di addestramento e 169, di cui 59 maligni, nell'insieme di prova. Ogni misura è standardizzata con la media e la deviazione standard dell'insieme di addestramento (@def:dmx-standardized).

La @fig:krn-tumours mostra gli errori di prova per 25 coppie di ampiezza e penalità. La coppia migliore, $\sigma = 2$ e $C = 1$, commette 5 errori: 3 tumori maligni chiamati benigni e 2 tumori benigni chiamati maligni. Ha 118 vettori di supporto, 69 dei quali con $\lambda_i = C$. Il kernel lineare con $C = 1$ commette 11 errori. Una coppia scelta guardando l'insieme di prova è ottimistica; l'@exr:krn-tumour-cv la sceglie per validazione incrociata.

::: figure fig:krn-tumours {fig=c5-krn-tumours width=0.95}
Errori di prova della macchina a vettori di supporto con kernel gaussiano sui 169 tumori di prova, per le ampiezze $\sigma = 0.5, 1, 2, 4, 8$ (righe) e le penalità $C = 0.1, 1, 10, 100, 1000$ (colonne). Le celle più scure hanno meno errori. Il minimo, 5 errori, è in $\sigma = 2$ e $C = 1$. La cella con $\sigma = 0.5$ e $C = 0.1$ chiama benigni tutti i 59 tumori maligni.
:::

::: check chk:krn-svm
1. Calcola la perdita a cerniera dei margini $-1$, $0.5$ e $2$.
2. Nella @fig:krn-svm, quali punti cambierebbero la soluzione se si spostassero di poco?
3. Perché l'@alg:krn-svm-smo mantiene l'equazione $\sum_i \lambda_i y_i = 0$ a ogni passo?
:::
