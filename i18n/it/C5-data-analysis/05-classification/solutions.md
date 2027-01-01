---
title: Soluzioni
source: content/C5-data-analysis/05-classification/solutions.md
source_hash: "7cd7966d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:clf-opening
1. Fa 37 errori su 400 tumori di addestramento, quindi è corretto su $363 / 400 = 0.9075$ di essi. Sull'insieme di prova è corretto su $156 / 169 = 0.923$.
2. Classifica ogni tumore maligno come benigno, quindi commette 59 errori, con un tasso di 0.349.
3. Una soglia scelta sull'insieme di prova si adatta all'insieme di prova. Il suo errore di prova è allora un errore di addestramento ed è ottimistico per nuovi tumori.
:::

::: answer chk:clf-bayes
1. Per $x = 1.4236$ i due termini $\pi_k f_k(x)$ sono uguali, quindi $p(x) = 1/2$. Per $x = 0$, $p(0) = 0.3 e^{-2} / (0.7 + 0.3 e^{-2}) = 0.0548$.
2. Le $p_k(x)$ hanno somma 1, quindi la più grande è almeno $1/K$. Quindi $R^* = 1 - E[\max_k p_k(X)] \le 1 - 1/K$.
3. Con $c_0 = 3 c_1$, la soglia è $c_0 / (c_0 + c_1) = 3/4$.
:::

::: answer chk:clf-lda
1. Ogni coppia di classi è in parità su una retta. In generale i confini sono tre semirette da un punto. Se le tre medie giacciono su una retta, i confini sono al massimo due rette parallele (una se la classe intermedia non è mai quella più probabile).
2. Due medie danno 20 numeri, due matrici di covarianza danno $2 \cdot 55 = 110$, e una probabilità a priori dà 1: in tutto 131. L'LDA richiede $20 + 55 + 1 = 76$.
3. Sia $w^T B w$ che $w^T S_W w$ vengono moltiplicati per $c^2$. Quindi solo la direzione di $w_1$ è fissata, mentre la sua lunghezza è una scelta, ad esempio $w_1^T S_W w_1 = 1$.
:::

::: answer chk:clf-logistic
1. La quota è $0.8 / 0.2 = 4$ e il suo logaritmo è $\log 4 = 1.386$.
2. Le classi entrano in $\ell$ solo attraverso i termini $y_i \eta_i$, che sono lineari in $\beta$. Le loro derivate seconde sono 0.
3. Sì. La matrice con righe $(1, 1)$, $(1, 2)$, $(1, 3)$ ha rango massimo per colonne. Un $b$ separante soddisferebbe $b_0 + b_1 \le 0$, $b_0 + 2 b_1 \ge 0$ e $b_0 + 3 b_1 \le 0$. La prima e la terza danno $b_0 + 2 b_1 \le 0$, quindi $b_0 + 2 b_1 = 0$. Allora $b_0 + b_1 = -b_1 \le 0$ e $b_0 + 3 b_1 = b_1 \le 0$, quindi $b_1 = 0$ e $b_0 = 0$. Nessun $b \ne 0$ separa, e il @thm:clf-logistic-existence si applica.
:::

::: answer chk:clf-irls
1. $p_i = 1/2$ e $w_i = 1/4$, quindi $z_i = 0 + (1 - 1/2) / (1/4) = 2$.
2. Lungo una direzione separante ogni $p_i$ tende a $y_i$, quindi il gradiente $X^T (y - p)$ tende a 0 mentre $|\beta|$ cresce. Il test vede un gradiente piccolo lontano da qualsiasi massimo, poiché nessuno esiste.
3. Moltiplica il numeratore e il denominatore di ogni elemento per $e^{-c}$.
:::

::: answer chk:clf-knn
1. Ogni punto di addestramento ha distanza 0 da sé stesso e una distanza positiva dagli altri punti. Quindi è il proprio primo vicino e riceve la propria classe.
2. Ogni punto riceve la classe prevalente dell'insieme di addestramento, con un pareggio risolto dalla classe del punto più vicino.
3. Tra $0.05$ e $2 \cdot 0.05 \cdot 0.95 = 0.095$.
:::

::: answer chk:clf-roc
1. La curva va da $(0, 0)$ in verticale fino a $(0, 1)$ e in orizzontale fino a $(1, 1)$, e l'AUC è 1.
2. La funzione $e^s$ è crescente, quindi $e^{s_i} > e^c$ esattamente quando $s_i > c$, e l'ordine e i pareggi dei punteggi non cambiano. I punti $(F, T)$ sono gli stessi.
3. Ogni punto è classificato come positivo. La sensibilità è 1 e la specificità è 0.
:::

## Esercizi

::: solution exr:clf-bayes-1d
Con probabilità a priori uguali, la classe 1 vince quando $f_1(x) > f_0(x)$, cioè $(x - b)^2 < (x - a)^2$, cioè $x > m = (a + b)/2$. Un punto di classe 0 sbaglia quando supera $m$, con probabilità $1 - \Phi((m - a)/s) = \Phi(-(b - a)/(2 s))$. Un punto di classe 1 sbaglia quando è sotto $m$, con la stessa probabilità. Con pesi $1/2$ ciascuno, $R^* = \Phi(-(b - a)/(2 s))$.
:::

::: solution exr:clf-logit
I logit sono $\log (1/9) = -2.197$, $0$ e $\log 99 = 4.595$. Con $t = \log (p / (1 - p))$, $\sigma(t) = 1 / (1 + (1 - p)/p) = p$. Infine, $1 - \sigma(t) = e^{-t} / (1 + e^{-t}) = 1 / (e^t + 1) = \sigma(-t)$.
:::

::: solution exr:clf-sens-spec
La sensibilità è $56 / 59 = 0.949$, la specificità $100 / 110 = 0.909$ e il tasso di errore $13 / 169 = 0.077$. Un paziente con un tumore benigno è interessato alla specificità: 10 su 110 di questi pazienti ricevono un falso allarme.
:::

::: hint exr:clf-penguins-two
Ci sono 151 Adelie e 68 Chinstrap con entrambe le misurazioni del becco. Standardizza prima le due misure. Se l'IRLS non converge, verifica la separazione delle due classi con il @thm:clf-logistic-existence.
:::

::: solution exr:clf-cost-matrix
Come nella dimostrazione del @thm:clf-bayes-optimal, il costo atteso di $g$ è $\int \sum_k C_{k g(x)} \, p_k(x) f(x) \, dx$. Per ogni $x$, la funzione integranda è minima quando $g(x)$ minimizza $\sum_k C_{kl} \, p_k(x)$ rispetto a $l$. Per $K = 2$, poni $c_0 = C_{01}$ e $c_1 = C_{10}$. Classificare come classe 1 costa $c_0 (1 - p(x))$ e classificare come classe 0 costa $c_1 p(x)$, quindi la classe 1 vince quando $p(x) > c_0 / (c_0 + c_1)$.
:::

::: solution exr:clf-concave
La log-verosimiglianza dipende da $\beta$ solo attraverso $X \beta$. Se $X v = 0$ per un certo $v \ne 0$, allora $\ell(\beta + t v) = \ell(\beta)$ per ogni $t$, quindi $\ell$ è costante su una retta e non è strettamente concava. Ogni termine dell'@eq:clf-loglik è strettamente concavo in $\eta_i$, quindi $\eta \mapsto \ell$ è strettamente concava in $\eta = X \beta$. Se $\hat\beta$ è un punto di massimo, ogni punto di massimo ha lo stesso $X \beta = X \hat\beta$, e i punti di massimo sono l'insieme $\hat\beta + \ker X$.
:::

::: solution exr:clf-softmax-hessian
Il termine del punto $i$ è $\ell_i = \eta_{i y_i} - \log \sum_l e^{\eta_{il}}$. La sua derivata rispetto a $\eta_{ik}$ è $\mathbf{1}\{y_i = k\} - p_{ik}$, e $\partial p_{ik} / \partial \eta_{il} = p_{ik} (\delta_{kl} - p_{il})$. Poiché $\partial \eta_{ik} / \partial \beta_k = x_i$, la regola della catena dà il gradiente e i blocchi. Per $v = (v_1, \dots, v_K)$ poni $a_k = x_i^T v_k$. Il punto $i$ aggiunge a $-v^T \nabla^2 \ell \, v$ la quantità
$$ \sum_{k, l} a_k \, p_{ik} (\delta_{kl} - p_{il}) \, a_l = \sum_k p_{ik} a_k^2 - \Big( \sum_k p_{ik} a_k \Big)^2 , $$
cioè la varianza di $a_Y$ quando $P(Y = k) = p_{ik}$. È almeno 0. In forma matriciale, $\operatorname{diag}(p) - p p^T = E[e_Y e_Y^T] - E[e_Y] E[e_Y]^T$, la matrice di covarianza di $e_Y$.
:::

::: solution exr:clf-first-step-midpoint
L'intercetta dei minimi quadrati è $a = \bar r - \gamma^T \bar x$. Qui $\bar r = 4 n_1 / n - 2 = 0$ e $\bar x = (\hat\mu_0 + \hat\mu_1) / 2$. Quindi il primo passo classifica come classe 1 quando $\gamma^T \big( x - \frac12 (\hat\mu_0 + \hat\mu_1) \big) > 0$. Per la @prop:clf-first-step e $S_W = (n - 2) \hat\Sigma$, le pendenze sono $\gamma = c' \hat\Sigma^{-1} d$ con $c' > 0$. Quindi la regola è $w^T x - \frac12 (\hat\mu_1 + \hat\mu_0)^T w > 0$ con $w = \hat\Sigma^{-1} d$. Questa è la regola LDA dell'@eq:clf-lda-odds, il cui termine $\log (\hat\pi_1 / \hat\pi_0)$ è 0 per dimensioni uguali.
:::

::: solution exr:clf-auc-small
In ordine decrescente i gruppi sono 0.9 (positivo), 0.8 (positivo), 0.7 (negativo), 0.6 (due positivi e uno negativo), 0.3 (positivo), 0.2 e 0.1 (negativi), con $n_1 = 5$ e $n_0 = 4$. La curva sale fino a $(0, 0.4)$, va in orizzontale fino a $(0.25, 0.4)$, in diagonale fino a $(0.5, 0.8)$, sale fino a $(0.5, 1)$ e va in orizzontale fino a $(1, 1)$. Le aree sono $0.1 + 0.15 + 0.25 + 0.25 = 0.75$. Per coppie, i positivi superano $4, 4, 2.5, 2.5, 2$ negativi, con somma 15, e $15 / 20 = 0.75$.
:::

::: hint exr:clf-digits-k
Gli errori con 1-NN, 3-NN e 5-NN sono 7, 9 e 9. Molti pixel sul bordo sono quasi sempre 0. La standardizzazione li divide per una deviazione standard piccola, e un po' di rumore lì conta quanto i tratti della cifra.
:::

::: hint exr:clf-ridge-path
Per $\lambda = 0.1$, 1 e 10, l'IRLS richiede 11, 9 e 8 passi, e ogni adattamento commette 2 errori di prova. Al diminuire di $\lambda$ verso 0, $|\beta|$ cresce senza limite, poiché le classi sono separate.
:::

::: solution exr:clf-lean-sigmoid
Mathlib ha l'identità come `Real.sigmoid_neg`.

```lean
import Mathlib.Analysis.SpecialFunctions.Sigmoid

theorem clf_sigmoid_neg (x : ℝ) : Real.sigmoid (-x) = 1 - Real.sigmoid x :=
  Real.sigmoid_neg x
```
:::

::: hint exr:clf-tumour-four
Con le 10 medie, gli errori di prova sono 9, 10, 12 e 12. Con tutte le 30 misure, l'LDA ne commette 7, la QDA 8 e il modello logistico penalizzato 2.
:::

::: solution exr:clf-excess-risk
Per la dimostrazione del @thm:clf-bayes-optimal, $1 - R(g) = E[p_{g(X)}(X)]$, quindi $R(g) - R^* = E[p_{g^*(X)}(X) - p_{g(X)}(X)]$. Dove $g = g^*$ la differenza è 0. Dove differiscono è $\max(p, 1 - p) - \min(p, 1 - p) = |2 p - 1|$. Per la seconda affermazione, supponi $g(x) \ne g^*(x)$. Allora $p(x)$ e $\hat p(x)$ stanno da parti opposte di $1/2$, oppure una di esse vi è uguale, quindi $|2 p - 1| = 2 |p - \tfrac12| \le 2 |p - \hat p|$.
:::

::: solution exr:clf-fisher-nearest-mean
Con $w_j = L^{-T} v_j$ si ha $w_j^T S_W w_j = v_j^T v_j = 1$, e $\sum_j w_j w_j^T = L^{-T} \big( \sum_j v_j v_j^T \big) L^{-1} = L^{-T} L^{-1} = S_W^{-1}$. Se $\lambda_j = 0$, allora $0 = w_j^T B w_j = \sum_k n_k (w_j^T (\hat\mu_k - \bar x))^2$, quindi $w_j^T \hat\mu_k = w_j^T \bar x$ per ogni $k$. Con probabilità a priori uguali, l'LDA minimizza
$$ (x - \hat\mu_k)^T \hat\Sigma^{-1} (x - \hat\mu_k) = (n - K) \sum_j \big( w_j^T x - w_j^T \hat\mu_k \big)^2 . $$
I termini con $\lambda_j = 0$ non dipendono da $k$. Al massimo $K - 1$ autovalori sono positivi, quindi le prime $K - 1$ coordinate decidono.
:::

::: solution exr:clf-separation-limits
Le righe della matrice del disegno sono $(1, -1)$, $(1, 0)$, $(1, 0)$, $(1, 1)$. Il vettore $b = (0, 1)$ dà $x_i^T b = -1, 0$ sulla classe 0 e $0, 1$ sulla classe 1, quindi separa, con uguaglianza nei due punti $x = 0$. I due punti in $x = 0$ hanno lo stesso $\eta = \beta_0$, uno in ciascuna classe, quindi i loro termini sommano a $\log \sigma(\beta_0) + \log (1 - \sigma(\beta_0)) \le -2 \log 2$. Quindi $\ell \le -2 \log 2$. Lungo $\beta = (0, t)$ gli altri due termini tendono a 0 e la somma tende a $-2 \log 2$. Non esiste un punto di massimo per il @thm:clf-logistic-existence. Nessun $b$ separa completamente: i due punti $x = 0$ richiedono $b_0 < 0$ per la classe 0 e $b_0 > 0$ per la classe 1. In una separazione completa da parte di $b$, ogni termine $-\log (1 + e^{-t s_i x_i^T b})$ tende a 0 per $t \to \infty$, e $\ell < 0$ sempre, quindi $\sup \ell = 0$.
:::

::: solution exr:clf-auc-ranks
Il rango di un punteggio è il numero di punteggi minori più $(t + 1)/2$, dove $t$ conta i punteggi uguali a esso, compreso lui stesso. Per un $i$ positivo, separa questi conteggi in negativi e positivi. I negativi danno $N_i = \#\{\text{negativi sotto}\} + \frac12 \#\{\text{negativi pari}\}$, e la somma degli $N_i$ è il numero di coppie $n_0 n_1 \cdot \mathrm{AUC}$ dell'@eq:clf-auc. I positivi danno il rango di $i$ solo tra i positivi, e questi ranghi hanno somma $n_1 (n_1 + 1)/2$.
:::

::: solution exr:clf-cover-hart
Sia $m = \min(p, 1 - p) \le 1/2$, così che $R^* = E[m]$ e $2 p (1 - p) = 2 m (1 - m)$. Poiché $1 - m \ge 1/2$, $2 m (1 - m) \ge m$, il che dà $R^* \le R_{\mathrm{NN}}$. La funzione $m \mapsto 2 m (1 - m)$ è concava, quindi la disuguaglianza di Jensen dà $E[2 m (1 - m)] \le 2 E[m] (1 - E[m])$. Per $K$ classi, poni $r = 1 - \max_k p_k$, quindi $R^* = E[r]$. Le altre $K - 1$ probabilità a posteriori hanno somma $r$, quindi i loro quadrati hanno somma almeno $r^2 / (K - 1)$ per Cauchy e Schwarz. Allora $1 - \sum_k p_k^2 \le 1 - (1 - r)^2 - r^2 / (K - 1) = 2 r - K r^2 / (K - 1)$. Questa è concava in $r$, e la disuguaglianza di Jensen dà $R_{\mathrm{NN}} \le R^* (2 - K R^* / (K - 1))$.
:::

::: solution exr:clf-albert-anderson
Siano le colonne di una matrice $X_1$, $n \times r$, una base dello spazio delle colonne di $X$. Ogni $X \beta$ è uguale a $X_1 \gamma$ per un $\gamma$, e $\ell(\beta)$ dipende solo da $\gamma$. Un $b$ con $X b \ne 0$ separa esattamente quando $\gamma \ne 0$ con $X_1 \gamma = X b$ separa per $X_1$. Poiché $X_1$ ha rango massimo per colonne, il @thm:clf-logistic-existence si applica a essa. Dà un punto di massimo $\hat\gamma$ esattamente quando nessun $b$ di questo tipo esiste, e $\hat\gamma$ è unico. I punti di massimo di $\ell$ sono allora i $\beta$ con $X \beta = X_1 \hat\gamma$, l'insieme $\hat\beta + \ker X$.
:::
