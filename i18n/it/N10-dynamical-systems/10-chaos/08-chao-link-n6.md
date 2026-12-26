---
title: Dimensione di Hausdorff
source: content/N10-dynamical-systems/10-chaos/08-chao-link-n6.md
source_hash: "67c5faa0"
translator: agent
reviewed_by: ""
---

## Misura e dimensione di Hausdorff {#sec:chao-hausdorff link=N6}

La dimensione di box-counting ricopre un insieme con pezzi tutti uguali. La dimensione di Hausdorff (N6, Capitolo 13) permette pezzi di grandezza diversa, ed è quella che usa la teoria della misura. Per $s \ge 0$ e $\eta > 0$ sia
$$ \mathcal{H}^s_\eta(X) = \inf \Bigl\{ \sum_i (\operatorname{diam} U_i)^s : X \subseteq \bigcup_i U_i , \ \operatorname{diam} U_i \le \eta \Bigr\} , $$
dove l'estremo inferiore è sui ricoprimenti numerabili, e sia $\mathcal{H}^s(X) = \lim_{\eta \to 0} \mathcal{H}^s_\eta(X)$, la misura di Hausdorff $s$-dimensionale. Quando $s$ cresce, $\mathcal{H}^s(X)$ passa da $\infty$ a $0$ in un solo valore, la dimensione di Hausdorff $\dim_H X$.

Un ricoprimento con $N(\varepsilon)$ cubi di lato $\varepsilon$ è uno di quelli ammessi nell'estremo inferiore, con diametri $\sqrt d \, \varepsilon$. Quindi $\mathcal{H}^s_\eta(X) \le N(\varepsilon) (\sqrt d\, \varepsilon)^s$, che tende a $0$ quando $s > \dim_B X$, e
$$ \dim_H X \le \dim_B X $$
ogni volta che la dimensione di box-counting esiste. La disuguaglianza può essere stretta. Un insieme numerabile ha $\mathcal{H}^s = 0$ per ogni $s > 0$, quindi l'insieme $\{ 0, 1, \frac12, \frac13, \ldots \}$ ha dimensione di Hausdorff $0$ e dimensione di box-counting $\frac12$. Per l'attrattore di similitudini con immagini disgiunte, come l'insieme di Cantor, le due dimensioni coincidono: $\dim_H C = \log 2 / \log 3$. La dimostrazione della disuguaglianza opposta richiede una distribuzione di massa su $C$, che N6 dà.

Il ferro di cavallo del Capitolo 9 è il prodotto di due insiemi di Cantor, uno lungo la direzione stabile e uno lungo la direzione instabile. Quando l'applicazione è affine sulle sue due strisce, ogni insieme di Cantor è costruito con due pezzi in un rapporto fisso, $r$ lungo una direzione e $q$ lungo l'altra. Allora le due dimensioni, di Hausdorff e di box-counting, dell'insieme invariante valgono
$$ \frac{\log 2}{\log(1/r)} + \frac{\log 2}{\log(1/q)} , $$
che è minore di $2$ quando $r, q < \frac12$. Per un ferro di cavallo non affine, i tassi variano da punto a punto, e la dimensione è la soluzione di un'equazione che ne fa la media, e per questo servono le misure di N6.
