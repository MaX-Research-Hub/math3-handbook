---
title: Vicino al caso ideale
source: content/C5-data-analysis/09-spectral-clustering/06-spc-perturbation.md
source_hash: "550e72c7"
translator: agent
reviewed_by: ""
---

I grafi reali sono connessi, e quello gaussiano lo è sempre. Il @thm:spc-ideal richiede componenti, quindi non si applica. Ma quando pochi archi leggeri uniscono i gruppi, il grafo cambia poco rispetto a uno con componenti. Questa sezione maggiora lo spostamento degli autovettori con il teorema sin Θ del Capitolo 3. Lavoriamo con $L$, dove la variazione è un laplaciano.

## Gli archi tra i gruppi come perturbazione

Fissa una partizione di $V$ in gruppi $A_1, \dots, A_k$. Dividi i pesi come $W = W_0 + W_1$, dove $W_0$ contiene gli archi interni ai gruppi e $W_1$ quelli tra i gruppi. Il laplaciano è lineare nei pesi, quindi $L = L_0 + E$, dove $L_0$ è il laplaciano di $W_0$ ed $E$ quello di $W_1$. Entrambi sono semidefiniti positivi. Sia
$$ d_{\mathrm{out}} = \max_i \sum_{j \text{ in un altro gruppo}} w_{ij} $$
il peso massimo che un vertice invia agli altri gruppi.

::: theorem thm:spc-perturbation (Autovettori vicini al caso ideale) {lean="none: Mathlib has the Laplacian matrix of a simple graph, but not the canonical angles between two subspaces or the Davis-Kahan theorem"}
In questo contesto supponi che ogni gruppo sia connesso in $W_0$, e sia $Z$ la matrice con colonne $\mathbf{1}_{A_j} / \sqrt{\lvert A_j \rvert}$. Sia $\hat U$ una matrice $n \times k$ le cui colonne ortonormali sono autovettori di $L$ relativi a $\lambda_1(L), \dots, \lambda_k(L)$. Allora $\lVert E \rVert \le 2 d_{\mathrm{out}}$ e $\lambda_k(L) \le \lVert E \rVert$. Se
$$ \delta = \lambda_{k + 1}(L_0) - \lambda_k(L) > 0, $$
allora gli angoli canonici tra gli spazi delle colonne di $Z$ e $\hat U$ soddisfano
$$ \lVert \sin \Theta(Z, \hat U) \rVert \le \frac{\lVert E \rVert}{\delta} \le \frac{2 d_{\mathrm{out}}}{\delta} . $$
:::

::: proof
$E$ è il laplaciano del grafo $W_1$, il cui grado massimo è $d_{\mathrm{out}}$. Per la @prop:spc-spectrum-range i suoi autovalori appartengono a $[0, 2 d_{\mathrm{out}}]$, quindi $\lVert E \rVert \le 2 d_{\mathrm{out}}$.

Ogni gruppo è una componente connessa di $W_0$. Per il @thm:spc-laplacians il nucleo di $L_0$ ha dimensione $k$, la sua base ortonormale è data dalle colonne di $Z$, e $\lambda_k(L_0) = 0$. Per la disuguaglianza di Weyl (@cor:man-weyl), $\lambda_k(L) \le \lambda_k(L_0) + \lVert E \rVert = \lVert E \rVert$.

Applica ora il @thm:ept-davis-kahan con $A = L_0$, $A + E = L$, $\hat X = \hat U$ e $X_1 = Z$. Gli autovalori di $L$ relativi a $\hat U$ appartengono a $[a, b] = [0, \lambda_k(L)]$. Gli altri autovalori di $L_0$ sono almeno $\lambda_{k + 1}(L_0) = b + \delta$, quindi appartengono al complementare di $(a - \delta, b + \delta)$. Il teorema dà $\lVert \sin \Theta(Z, \hat U) \rVert \le \lVert E \rVert / \delta$.
:::

Il divario $\delta$ confronta due quantità. $\lambda_{k + 1}(L_0)$ misura quanto ogni gruppo è coeso, secondo la @sec:spc-cheeger. $\lambda_k(L) \le \lVert E \rVert$ misura quanto fortemente i gruppi sono uniti tra loro. Di nuovo per la disuguaglianza di Weyl, $\delta \ge \lambda_{k + 1}(L_0) - \lVert E \rVert$. Quindi la stima è utile quando i pesi tra i gruppi sono piccoli rispetto alla connettività interna ai gruppi.

Un angolo piccolo significa che $\hat U$ è vicina a $Z Q$ per una certa matrice ortogonale $Q$, nella norma di Frobenius (@exr:spc-perturbation-rows). Le righe di $Z Q$ sono le righe ideali $q_j / \sqrt{\lvert A_j \rvert}$ del @thm:spc-ideal, quindi poche righe di $\hat U$ possono essere lontane dalla loro riga ideale. Allora il k-means sulle righe trova i gruppi, salvo pochi punti. Ng, Jordan e Weiss dimostrano una stima di questo tipo per $L_{\mathrm{sym}}$ e per le loro righe riscalate [@ngjordanweiss2002]. Per $L_{\mathrm{sym}}$ l'argomento è meno pulito, poiché gli archi tra i gruppi cambiano anche i gradi in $D^{-1/2}$.

## Un percorso dal caso ideale

La @fig:spc-perturbation segue i tre gruppi simulati della @fig:spc-spectrum al crescere degli archi tra i gruppi. Prendi il grafo gaussiano con $\sigma = 0.7$, suddiviso secondo i gruppi veri, e moltiplica i pesi tra i gruppi per $t$: $W(t) = W_0 + t W_1$. Per $t = 0$ il grafo ha i tre gruppi come componenti, con $\lambda_4(L_0) = 1.7174$. Per $t = 1$ è il grafo gaussiano.

::: figure fig:spc-perturbation {fig=c5-spc-perturbation width=0.95}
Il seno dell'angolo canonico massimo tra i vettori indicatori dei tre gruppi simulati della @fig:spc-spectrum e i tre autovettori minori di $L$, per i pesi $W_0 + t W_1$, con la stima $\lVert E \rVert / \delta$ del @thm:spc-perturbation. Per $t = 0.05$ il seno è $0.0181$ e la stima è $0.1399$. La stima supera 1 tra $t = 0.3$ e $t = 0.35$. Per $t = 1$ il seno è $0.1572$, mentre $\lVert E \rVert = 4.7626$ e $\delta = 1.5488$.
:::

La stima vale per ciascuno dei 20 valori $t = 0.05, 0.1, \dots, 1$, ed è compresa tra 7.7 e 19.6 volte il seno vero. Per $t = 1$ il grado massimo tra i gruppi è $d_{\mathrm{out}} = 4.3203$, quindi $2 d_{\mathrm{out}} = 8.6406$ è una stima larga per $\lVert E \rVert = 4.7626$. Il divario si riduce da $1.7174$ per $t = 0$ a $1.5488$ per $t = 1$. La stima usa la direzione peggiore di $E$ su tutto lo spazio, mentre conta solo la sua azione su $\hat U$, come mostra il termine centrale dell'@eq:ept-davis-kahan.

La stima non è precisa, ma ha la forma giusta. L'angolo cresce con il peso tra i gruppi, e il divario di $L_0$ ne determina la scala. Per $t = 1$ l'angolo è ancora piccolo, e l'@alg:spc-njw colloca male un punto su 150, lo stesso punto del k-means.

::: check chk:spc-perturbation
1. Perché $L = L_0 + E$ con $E$ laplaciano di $W_1$?
2. Cosa misura $\lambda_{k + 1}(L_0)$ e perché deve essere grande perché la stima sia utile?
3. La stima per $t = 1$ supera 1. Che cosa dice allora sull'angolo?
:::
