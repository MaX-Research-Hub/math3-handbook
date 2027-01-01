---
title: Il metodo di Newton e l'IRLS
source: content/C5-data-analysis/05-classification/05-clf-irls.md
source_hash: "a1869f38"
translator: agent
reviewed_by: ""
---

La log-verosimiglianza @eq:clf-loglik non ha un punto di massimo in forma chiusa. La sua hessiana è nota ed è definita negativa, quindi il metodo di Newton è la scelta naturale. Ogni passo di Newton si rivela essere una regressione ai minimi quadrati pesati.

## Il passo di Newton come minimi quadrati

Supponi che $X$ abbia rango massimo per colonne e sia $\beta$ il punto corrente con $\eta_i = x_i^T \beta$, $p_i = \sigma(\eta_i)$ e $w_i = p_i (1 - p_i) > 0$. La risposta di lavoro è
$$ z_i = \eta_i + \frac{y_i - p_i}{w_i} . $$

::: theorem thm:clf-irls-newton (Il passo di Newton è una regressione ai minimi quadrati pesati)
Il passo di Newton $\beta^+ = \beta - (\nabla^2 \ell(\beta))^{-1} \nabla \ell(\beta)$ per la log-verosimiglianza @eq:clf-loglik è l'unico punto di minimo di
$$ \sum_{i=1}^n w_i \big( z_i - x_i^T b \big)^2 , \qquad \text{cioè} \qquad \beta^+ = (X^T W X)^{-1} X^T W z . $$
:::

::: proof
Per l'@eq:clf-gradient, il passo di Newton è $\beta^+ = \beta + (X^T W X)^{-1} X^T (y - p)$. Poiché $W z = W X \beta + (y - p)$, si ha $X^T W z = X^T W X \beta + X^T (y - p)$ e quindi $(X^T W X)^{-1} X^T W z = \beta^+$. La somma pesata dei quadrati è una funzione quadratica strettamente convessa in $b$, perché $X^T W X$ è definita positiva. Il suo punto di minimo risolve le equazioni normali $X^T W X \, b = X^T W z$, cioè è $\beta^+$.
:::

::: lean thm:clf-irls-newton
:::

Quindi il metodo di Newton rifà una regressione ai minimi quadrati pesati a ogni passo, con pesi e risposte di lavoro ricavati dall'adattamento precedente. Questo è il metodo dei [[iteratively-reweighted-least-squares|minimi quadrati a pesi ricalcolati in modo iterativo]] (IRLS). Il Capitolo 2 usava lo stesso nome nella @def:linm-irls, dove i pesi derivano dai residui. Qui derivano dalla varianza $p_i (1 - p_i)$ di $Y_i$.

La hessiana $-X^T W X$ non dipende da $y$, quindi coincide con il suo valore atteso, cioè l'informazione di Fisher negativa. Il metodo di Newton coincide allora con lo [[fisher-scoring|scoring di Fisher]] (@prop:mle-fisher-scoring). Lo stesso vale per ogni famiglia esponenziale nella sua parametrizzazione naturale.

Ammettiamo anche una penalizzazione ridge, che serve alla fine di questa sezione. Sia $D$ la matrice diagonale con $D_{11} = 0$ e $D_{jj} = 1$ per $j \ge 2$, così che l'intercetta non venga penalizzata, e poni
$$ \ell_\lambda(\beta) = \ell(\beta) - \tfrac{\lambda}{2} \beta^T D \beta , \qquad \lambda \ge 0 . $$ {#eq:clf-ridge}
Lo stesso calcolo mostra che il passo di Newton per $\ell_\lambda$ risolve $(X^T W X + \lambda D) \beta^+ = X^T W z$.

::: algorithm alg:clf-irls (IRLS per il modello logistico)
Input: una matrice $X$, $n \times q$, con prima colonna 1, classi $y_i \in \{0, 1\}$, una penalizzazione $\lambda \ge 0$, una tolleranza $\varepsilon$ e un limite di passi.
1. poni $\beta = 0$.
2. Per ogni $i$, calcola $\eta_i = x_i^T \beta$, $p_i = \sigma(\eta_i)$, $w_i = p_i (1 - p_i)$ e $u_i = w_i z_i = w_i \eta_i + y_i - p_i$.
3. Forma $A = X^T W X + \lambda D$ e $b = X^T u$.
4. Risolvi $A \beta^+ = b$ con la fattorizzazione di Cholesky e poni $\beta = \beta^+$.
5. Fermati quando $|\nabla \ell_\lambda(\beta)| < \varepsilon$ o al limite di passi. Altrimenti torna al passo 2.
:::

Ogni passo costa $O(n q^2)$ operazioni per formare $A$ e $O(q^3)$ per risolvere. La funzione `IRLS` esegue i passi da 2 a 4 nel modo seguente.

```go file=examples/C5/classify/logistic.go region=clf-irls
A := make([][]float64, q)
for a := range A {
    A[a] = make([]float64, q)
    if a > 0 {
        A[a][a] = lambda
    }
}
b := make([]float64, q)
for i, x := range D {
    eta := dot(beta, x)
    p := Sigmoid(eta)
    w := p * (1 - p)
    u := w*eta + float64(y[i]) - p // u_i = w_i z_i
    for a := 0; a < q; a++ {
        b[a] += x[a] * u
        for c := 0; c < q; c++ {
            A[a][c] += w * x[a] * x[c]
        }
    }
}
next, err := solve(A, b)
```

## Convergenza quadratica

Sulle 10 misurazioni medie dei 400 tumori di addestramento, l'IRLS parte da $\ell(0) = -400 \log 2 = -277.26$. Dopo 10 passi raggiunge $\ell(\hat\beta) = -54.0822$ con una norma del gradiente di circa $10^{-13}$. Le norme del gradiente dei passi da 6 a 9 sono $0.414$, $2.13 \times 10^{-2}$, $6.27 \times 10^{-5}$ e $5.17 \times 10^{-10}$. Ognuna è circa 0.13 volte il quadrato della precedente: è la convergenza quadratica del @thm:qnwt-local-quadratic.

L'ascesa del gradiente non richiede la hessiana. Poiché $X^T W X \preceq \frac14 X^T X$, il passo $4 / \lambda_{\max}(X^T X)$ è sicuro. Il suo errore $\ell(\hat\beta) - \ell$ è ancora 23.0 dopo 10 passi, 5.81 dopo 100 e 0.090 dopo 100000. La collinearità tra raggio, perimetro e area rende la hessiana mal condizionata, e i passi del gradiente avanzano lentissimi lungo la sua direzione piatta. La @fig:clf-newton confronta i due metodi.

::: figure fig:clf-newton {fig=c5-clf-newton width=0.95}
L'errore $\ell(\hat\beta) - \ell$ dopo $s$ passi in funzione di $s + 1$, entrambi su scale logaritmiche, per le 10 misurazioni medie dei tumori di addestramento. L'IRLS (punti pieni) scende da 223 a meno di $10^{-9}$ in 8 passi. L'ascesa del gradiente (linea) è ancora a 0.090 dopo 100000 passi.
:::

## Il primo passo

Con $\beta = 0$ ogni $p_i$ vale $1/2$ e ogni $w_i$ vale $1/4$, quindi $z_i = 4 (y_i - \frac12)$. I pesi sono uguali e, per il @thm:clf-irls-newton, il primo passo è una regressione ai minimi quadrati ordinaria di $z_i$ su $X$. Questo adattamento trova già la direzione dell'LDA.

::: proposition prop:clf-first-step (Il primo passo dell'IRLS punta nella direzione dell'LDA)
Supponi che ci siano due classi con medie $\hat\mu_0 \ne \hat\mu_1$ e che la matrice entro le classi $S_W$ della @sec:clf-lda sia definita positiva. Allora i coefficienti angolari del primo passo dell'IRLS da $\beta = 0$, con $\lambda = 0$, sono $c \, S_W^{-1} (\hat\mu_1 - \hat\mu_0)$ per un numero $c > 0$.
:::

::: proof
Indica con $x_i$ le misurazioni senza l'1 iniziale e poni $d = \hat\mu_1 - \hat\mu_0$ e $m = n_0 n_1 / n$. Con un'intercetta, i coefficienti angolari $\gamma$ dei minimi quadrati per una risposta $r_i$ risolvono $S \gamma = \sum_i (x_i - \bar x) r_i$, dove $S = \sum_i (x_i - \bar x)(x_i - \bar x)^T$. Scrivi $x_i - \bar x = (x_i - \hat\mu_{y_i}) + (\hat\mu_{y_i} - \bar x)$. I termini misti si annullano, perché le deviazioni all'interno di ogni classe sommano a zero, quindi $S = S_W + B$. Per la @prop:clf-fisher-lda, $B = m \, d d^T$, e $S$ è definita positiva.

Per $r_i = 4 y_i - 2$, la costante $-2$ sparisce perché $\sum_i (x_i - \bar x) = 0$. Il secondo membro diventa allora $4 n_1 (\hat\mu_1 - \bar x) = 4 m d$. Poni $v = S_W^{-1} d$. Allora
$$ S v = S_W v + m \, d \, (d^T v) = (1 + m \, d^T S_W^{-1} d) \, d , $$
quindi $\gamma = 4 m \, v / (1 + m \, d^T S_W^{-1} d)$. Poiché $d^T S_W^{-1} d > 0$, il fattore $c$ è positivo.
:::

::: lean prop:clf-first-step
:::

Quindi il primo passo è la direzione di Fisher della @sec:clf-lda con l'intercetta dei minimi quadrati. Sui tumori di addestramento porta $\ell$ da $-277.26$ a $-117.40$. La sua intercetta differisce dalla soglia dell'LDA, ma la sua regola classifica ciascuno dei 569 tumori come fa l'LDA, con 29 errori in addestramento e 9 in prova. I passi successivi ruotano la direzione, e la regola di massima verosimiglianza commette 24 errori in addestramento e 12 in prova (@sec:clf-logistic). Un adattamento migliore sull'insieme di addestramento non promette un errore di prova migliore.

## Classi separate e la penalizzazione ridge

Con tutte le 30 misurazioni le classi sono separate (@sec:clf-logistic) e l'IRLS non può convergere. I suoi iterati si allontanano lungo una direzione di separazione. La log-verosimiglianza è $-0.64$ dopo 10 passi, $-3.0 \times 10^{-5}$ dopo 20 e $-1.3 \times 10^{-9}$ dopo 30, e ogni passo la moltiplica per circa $0.37 \approx e^{-1}$. Ben oltre, $\ell$ si comporta come $-c \, e^{-a t}$ lungo la direzione, e un passo di Newton su quella funzione sposta $t$ di $1/a$. Il test sul gradiente ferma allora il programma al passo 32 con $|\beta| = 7378$. Lì un gradiente piccolo non significa massimo.

Una penalizzazione ridge $\lambda > 0$, come nella regressione ridge del Capitolo 4 (@eq:rgl-ridge), risolve il problema. La $\ell_\lambda$ penalizzata dell'@eq:clf-ridge è strettamente concava. Tende a $-\infty$ per $|\beta| \to \infty$: la penalizzazione si occupa dei coefficienti angolari e le due classi si occupano dell'intercetta. Quindi $\ell_\lambda$ ha un unico punto di massimo. Con $\lambda = 1$, l'IRLS sulle 30 misurazioni si ferma dopo 9 passi con $|\beta| = 3.63$, e la regola ottenuta commette 2 errori sui 169 tumori di prova. Con $\lambda = 0.1$ e $\lambda = 10$ ne commette ancora 2. Questo è il miglior risultato di prova del capitolo. Il Capitolo 4 ha scelto il suo peso su un insieme di prova (@sec:rgl-choose), e il prossimo capitolo sceglie pesi di questo tipo con la validazione incrociata.

## Molte classi

::: definition def:clf-softmax (Funzione softmax e modello logistico multinomiale)
La **funzione softmax** associa a $\eta \in \mathbb{R}^K$ il vettore di probabilità con componenti
$$ \operatorname{softmax}(\eta)_k = \frac{e^{\eta_k}}{\sum_{l=1}^K e^{\eta_l}} . $$
Il **modello logistico multinomiale** per classi $y_i \in \{1, \dots, K\}$ ha vettori di coefficienti $\beta_1, \dots, \beta_K \in \mathbb{R}^q$ e afferma che le $Y_i$ sono indipendenti con $P(Y_i = k) = p_{ik} = \operatorname{softmax}(\eta_i)_k$, dove $\eta_{ik} = x_i^T \beta_k$.
:::

::: lean def:clf-softmax
:::

Aggiungere lo stesso vettore a ogni $\beta_k$ non cambia le probabilità, quindi il modello ha bisogno di un vincolo o di una penalizzazione. Usiamo la penalizzazione $\frac{\lambda}{2} \sum_k |\beta_k|^2$ su tutti i coefficienti, che seleziona una soluzione. Per $K = 2$ con $\beta_1 = 0$, la classe 2 gioca il ruolo di $y = 1$ nel modello logistico. La log-verosimiglianza
$$ \ell(\beta_1, \dots, \beta_K) = \sum_{i=1}^n \Big( \eta_{i y_i} - \log \sum_{l=1}^K e^{\eta_{il}} \Big) $$
contiene la funzione [[log-sum-exp|log-sum-exp]] di C4. Con la penalizzazione massimizziamo $\ell_\lambda = \ell - \frac{\lambda}{2} \sum_k |\beta_k|^2$, come nell'@eq:clf-ridge, ma penalizzando anche le intercette.

::: proposition prop:clf-softmax-hessian (La hessiana della log-verosimiglianza multinomiale)
Il gradiente di $\ell$ rispetto a $\beta_k$ è $\sum_i (\mathbf{1}\{y_i = k\} - p_{ik}) \, x_i$. Il blocco $(k, l)$ della hessiana è
$$ \frac{\partial^2 \ell}{\partial \beta_k \, \partial \beta_l^T} = -\sum_{i=1}^n p_{ik} (\delta_{kl} - p_{il}) \, x_i x_i^T . $$
La hessiana è semidefinita negativa, quindi $\ell$ è concava.
:::

::: lean prop:clf-softmax-hessian
:::

La dimostrazione è l'@exr:clf-softmax-hessian. Con la penalizzazione, il passo di Newton risolve un sistema lineare con matrice $H + \lambda I$, dove $-H$ è questa hessiana.

::: algorithm alg:clf-softmax-newton (Il metodo di Newton per il modello logistico multinomiale)
Input: una matrice $X$, $n \times q$, con prima colonna 1, classi $y_i \in \{1, \dots, K\}$, una penalizzazione $\lambda > 0$, una tolleranza $\varepsilon$ e un limite di passi.
1. poni ogni $\beta_k = 0$.
2. Per ogni $i$, calcola $\eta_{ik} = x_i^T \beta_k$ e $p_{ik}$ con la softmax dopo aver sottratto $\max_k \eta_{ik}$ da ogni $\eta_{ik}$.
3. Forma il gradiente $g$ con blocchi $g_k = \sum_i (\mathbf{1}\{y_i = k\} - p_{ik}) x_i - \lambda \beta_k$.
4. Forma la matrice $H + \lambda I$, $Kq \times Kq$, con i blocchi della @prop:clf-softmax-hessian, senza il loro segno meno.
5. Risolvi $(H + \lambda I) d = g$ con la fattorizzazione di Cholesky e aggiungi il blocco $d_k$ a $\beta_k$ per ogni $k$.
6. Fermati quando $|g| < \varepsilon$ o al limite di passi. Altrimenti torna al passo 2.
:::

Il passo 4 costa $O(n K^2 q^2)$ e il passo 5 costa $O(K^3 q^3)$. Sottrarre il massimo nel passo 2 evita che $e^{\eta}$ superi il massimo numero rappresentabile.

Le cifre mettono tutto alla prova. Le 1797 cifre scritte a mano del Capitolo 1 hanno 64 pixel ciascuna, che raggruppiamo in 16. Una mescolatura con seme 20260505 mette 597 cifre nell'insieme di prova e 1200 in quello di addestramento. Qui $K = 10$ e $q = 65$, quindi il sistema del passo 5 ha 650 incognite. Con $\lambda = 0.1$, il metodo di Newton porta $\ell_\lambda$ da $-1200 \log 10 = -2763.10$ a $-85.07$ in 8 passi, con un gradiente finale di $3.1 \times 10^{-9}$. Nel punto trovato, la log-verosimiglianza $\ell$ stessa vale $-37.81$. Il modello commette 3 errori sulle cifre di addestramento e 23 sulle 597 cifre di prova, come nella @fig:clf-digits-confusion.

::: figure fig:clf-digits-confusion {fig=c5-clf-digits-confusion width=0.95}
La matrice di confusione del modello logistico multinomiale ($\lambda = 0.1$) sulle 597 cifre di prova: la cifra vera lungo le righe e la cifra prevista lungo le colonne. La diagonale contiene le 574 classificazioni esatte, e 23 cifre ne escono fuori. Gli errori più frequenti sono quattro cinque classificati nove e tre otto classificati uno.
:::

Con $\lambda = 0.01$ il modello non commette errori in addestramento, quindi le cifre di addestramento sono separate, come i tumori. Allora la stima non penalizzata non esiste, e la penalizzazione serve di nuovo.

::: check chk:clf-irls
1. Trova la risposta di lavoro $z_i$ quando $\eta_i = 0$ e $y_i = 1$.
2. Perché il test sul gradiente può fermare l'IRLS su classi separate, anche se non esiste un massimo?
3. Dimostra che $\operatorname{softmax}(\eta + c \mathbf{1}) = \operatorname{softmax}(\eta)$ per ogni numero $c$.
:::
