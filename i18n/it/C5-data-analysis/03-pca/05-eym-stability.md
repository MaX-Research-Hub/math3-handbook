---
title: Stabilità delle componenti principali
source: content/C5-data-analysis/03-pca/05-eym-stability.md
source_hash: "80cabe58"
translator: agent
reviewed_by: ""
---

I 342 pinguini sono un campione di una popolazione più ampia, così come le 1797 cifre. Un altro campione darebbe altri carichi. Questa sezione si chiede di quanto le direzioni campionarie possano allontanarsi dalle direzioni della popolazione.

Siano le righe $x_1, \dots, x_n$ estrazioni indipendenti da una legge su $\mathbb{R}^p$ con media $\mu$ e matrice di covarianza $\Sigma$. In questa sezione $\Sigma$ è la matrice di covarianza della legge delle righe, come in P2, e non una matrice di valori singolari. Supponi che la legge abbia momenti quarti finiti. La covarianza campionaria $S$ stima $\Sigma$, e $S \to \Sigma$ per $n \to \infty$ per la legge dei grandi numeri. Trattiamo quindi $S$ come una perturbazione di $\Sigma$:
$$ S = \Sigma + E , \qquad E = S - \Sigma . $$
Siano $\lambda_j(\Sigma)$ e $\lambda_j(S)$ gli autovalori in ordine decrescente. Sia $\Gamma_k$ la matrice formata dai primi $k$ autovettori ortonormali di $\Sigma$, le vere direzioni principali, e sia $V_k$ la matrice dei primi $k$ carichi campionari.

## Autovalori e sottospazi

Gli autovalori sono stabili. Per il teorema di Weyl (@cor:man-weyl), $\lvert \lambda_j(S) - \lambda_j(\Sigma) \rvert \le \lVert E \rVert_2$ per ogni $j$. Le direzioni sono un'altra questione, come ha mostrato C3. Se $\lambda_1(\Sigma) = \lambda_2(\Sigma)$, ogni versore nel piano generato da $\gamma_1$ e $\gamma_2$ è una prima direzione. Allora una perturbazione piccola $E$ può mandare $v_1$ in qualsiasi punto di quel piano. Ciò che una perturbazione conserva è un sottospazio i cui autovalori sono separati dagli altri.

C3 misura la distanza tra due sottospazi della stessa dimensione con i loro [[canonical-angles|angoli canonici]] $\theta_1, \dots, \theta_k$ (@def:ept-canonical-angles). La matrice $\sin \Theta$ è diagonale con elementi $\sin \theta_i$, e $\lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 = \sin \theta_{\max}$ (@eq:ept-sin-theta). Per $k = 1$ l'angolo è l'angolo tra le rette di $\gamma_1$ e $v_1$, in $[0, \pi/2]$. Si confrontano rette e non vettori, poiché il segno di un carico è arbitrario.

::: theorem thm:eym-direction-stability (Stabilità del sottospazio principale) {lean="none: Mathlib has the eigenvalues of a Hermitian matrix, but not the canonical angles between two subspaces or the Davis-Kahan bound"}
Siano $\Sigma$ e $S$ matrici simmetriche $p \times p$, con $1 \le k < p$, e
$$ \delta = \lambda_k(S) - \lambda_{k+1}(\Sigma) > 0 . $$
Allora
$$ \lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 \le \frac{\lVert S - \Sigma \rVert_2}{\delta} . $$ {#eq:eym-stability}
Se $g = \lambda_k(\Sigma) - \lambda_{k+1}(\Sigma) > 0$ e $\lVert S - \Sigma \rVert_2 \le g / 2$, allora $\delta \ge g / 2$ e $\lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 \le 2 \lVert S - \Sigma \rVert_2 / g$.
:::

::: proof
Applica il teorema di Davis e Kahan nella forma di C3 (@thm:ept-davis-kahan) con $A = \Sigma$, $E = S - \Sigma$ e $A + E = S$. Prendi $\hat X = V_k$, così che $S V_k = V_k \hat \Lambda_1$ con $\hat \Lambda_1 = \operatorname{diag}(\lambda_1(S), \dots, \lambda_k(S))$. I suoi elementi appartengono a $[a, b]$ con $a = \lambda_k(S)$ e $b = \lambda_1(S)$. Scomponi $\Sigma = [\Gamma_k, \Gamma'] \operatorname{diag}(\Lambda_1, \Lambda_2) [\Gamma_k, \Gamma']^{\mathsf T}$ con $\Lambda_2 = \operatorname{diag}(\lambda_{k+1}(\Sigma), \dots, \lambda_p(\Sigma))$. Ogni autovalore in $\Lambda_2$ è al più $\lambda_{k+1}(\Sigma) = a - \delta$, quindi appartiene al complementare di $(a - \delta, b + \delta)$. Il teorema dà $\lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 \le \lVert E V_k \rVert_2 / \delta \le \lVert E \rVert_2 / \delta$.

La seconda affermazione usa il teorema di Weyl, e la chiede l'@exr:eym-direction-stability.
:::

La disuguaglianza @eq:eym-stability contiene l'autovalore campionario $\lambda_k(S)$ nel suo divario $\delta$. La seconda forma contiene il vero divario $g$. Con i momenti quarti finiti, il teorema centrale del limite di P2 rende gli elementi di $S - \Sigma$ dell'ordine di $1 / \sqrt n$. Allora l'angolo è dell'ordine di $1 / (g \sqrt n)$: diminuisce lentamente con la dimensione del campione e in fretta con il divario. Per un cluster di autovalori vicini le singole direzioni sono instabili, ma il sottospazio dell'intero cluster è stabile quando il cluster è separato dagli altri.

## Campioni simulati

La @fig:eym-stability mostra l'effetto del divario su dati simulati. Ogni riquadro estrae 200 campioni di dimensione $n = 50$ da una legge normale su $\mathbb{R}^2$ con media 0 (seme 20260302). Nel primo $\Sigma = \operatorname{diag}(4, 1)$, con divario $g = 3$, e nel secondo $\Sigma = \operatorname{diag}(1.2, 1)$, con $g = 0.2$. La vera prima direzione è $e_1$ in entrambi i casi.

::: figure fig:eym-stability {fig=c5-eym-stability width=0.95}
Le prime direzioni principali di 200 campioni simulati di dimensione $n = 50$ da una legge normale con media 0 e covarianza $\operatorname{diag}(4, 1)$ (primo riquadro) e $\operatorname{diag}(1.2, 1)$ (secondo riquadro), ciascuna disegnata come un segmento passante per l'origine (seme 20260302). La vera prima direzione è l'asse orizzontale. L'angolo mediano rispetto ad essa è di 3.8 gradi nel primo e di 28.3 gradi nel secondo, e gli angoli massimi sono 14.6 e 89.8 gradi.
:::

Con il divario grande ogni direzione campionaria si trova entro 15 gradi da $e_1$. Con il divario piccolo le direzioni girano per tutto il semicerchio, con angolo mediano di 28.3 gradi e massimo di 89.8 gradi. Il programma verifica la disuguaglianza @eq:eym-stability per ogni campione con $\delta > 0$: tutti i 200 campioni nel primo caso e 194 nel secondo. Nel secondo la maggiorazione supera spesso 1 e non dice niente, che è la risposta onesta quando il divario è piccolo.

## Il bootstrap dei pinguini

Per dati reali $\Sigma$ è sconosciuta, e il bootstrap di P2 [@efron1979] stima la dispersione delle direzioni. Estrai 342 uccelli con reinserimento dai 342 pinguini, standardizza di nuovo il campione ottenuto e calcola il suo primo carico. Registra poi l'angolo tra la sua retta e la retta di $v_1$. Con 1000 ricampionamenti (seme 20260303) l'angolo mediano è di 1.8 gradi e il 95° percentile è di 4.3 gradi.

Quindi il primo carico dei pinguini $v_1 = (0.455, -0.400, 0.576, 0.548)$ è ben determinato. Questo è coerente con il @thm:eym-direction-stability: il divario $\lambda_1 - \lambda_2 = 2.754 - 0.773$ è grande rispetto all'errore di campionamento di una matrice di correlazione di 342 uccelli. Per le cifre i divari tra autovalori vicini come $\lambda_9 = 40.31$ e $\lambda_{10} = 37.01$ sono piccoli. I singoli carichi dopo i primissimi sono fragili, e ci si può fidare solo degli spazi generati da più di essi.

::: check chk:eym-stability
1. Perché misuriamo l'angolo tra le rette di due carichi e non tra i vettori?
2. Sia $g = 1$ e $\lVert S - \Sigma \rVert_2 = 0.1$. Quale disuguaglianza dà il @thm:eym-direction-stability per $\sin \theta_{\max}$?
3. Se $\lambda_1(\Sigma) = \lambda_2(\Sigma) > \lambda_3(\Sigma)$, quale oggetto calcolato da $S$ è stabile?
:::
