---
title: Convergenza e numero delle componenti
source: content/C5-data-analysis/08-mixture-models/06-gmm-convergence.md
source_hash: "e71f92e2"
translator: agent
reviewed_by: ""
---

## Dove converge EM

C. F. J. Wu trovò condizioni alle quali i limiti di EM sono punti critici di $\ell$ [@wu1983].

::: theorem thm:gmm-wu (Teorema di convergenza di Wu) {lean="none: Mathlib has no EM algorithm and no theory of the limit points of the iterates of a point-to-set map, the Zangwill theorem of the proof"}
Supponi che i parametri varino in un insieme aperto $\Theta \subseteq \mathbb{R}^d$, sia $f(x, z; \theta)$ derivabile rispetto a $\theta$ per ogni $z$ e sia $Q(\theta \mid \theta')$ continua in entrambi gli argomenti. Supponi che per ogni $\theta' \in \Theta$ il passo M ammetta un punto di massimo di $Q(\cdot \mid \theta')$ in $\Theta$ e che l'insieme $\{\theta \in \Theta : \ell(\theta) \ge \ell(\theta_0)\}$ sia compatto. Allora ogni punto limite $\theta^*$ di una successione EM $\theta_0, \theta_1, \dots$ è un [[critical-point|punto critico]] di $\ell$ e $\ell(\theta_t)$ cresce fino a $\ell(\theta^*)$.
:::

L'@exr:gmm-wu fornisce la dimostrazione. Un punto critico può essere un [[local-maximum|massimo locale]] o un punto di sella, oppure persino un minimo locale se l'esecuzione ci capita esattamente. Il teorema non afferma che la successione $\theta_t$ converga. Wu ha inoltre dimostrato che converge quando i punti critici con il valore limite di $\ell$ si riducono a un solo punto, oppure formano un insieme discreto e $\lVert \theta_{t+1} - \theta_t \rVert \to 0$.

Per una mistura gaussiana l'insieme compatto non esiste, per la parte 1 del @thm:gmm-unbounded: una successione può avvicinarsi a un picco, dove $\Sigma_j$ diventa singolare. La soglia minima rende $\ell$ limitata superiormente, ma l'insieme del teorema può comunque non essere compatto, per esempio quando un peso tende a 0. Con la soglia l'insieme dei parametri non è nemmeno aperto, quindi un limite fermato dalla soglia può non essere un punto critico di $\ell$. Perciò controlliamo ogni adattamento e l'@alg:gmm-bic scarta gli adattamenti fermati dalla soglia.

## Quanto in fretta converge EM

Vicino a un limite $\theta^*$, la mappa EM $\theta_t \mapsto \theta_{t+1}$ si comporta come la sua parte lineare:
$$ \theta_{t+1} - \theta^* \approx J (\theta_t - \theta^*) , $$
dove $J$ è la derivata della mappa in $\theta^*$. Dempster, Laird e Rubin hanno dimostrato che quando l'informazione osservata $-\nabla^2 \ell(\theta^*)$ è definita positiva, gli autovalori di $J$ appartengono a $[0, 1)$ e misurano la quota di informazione che le variabili latenti nascondono [@dempster1977]. L'errore si riduce di circa l'autovalore massimo a ogni passo. Quindi EM ha [[order-of-convergence|ordine di convergenza]] 1, e la convergenza è lenta quando le componenti si sovrappongono (@fig:gmm-convergence).

::: figure fig:gmm-convergence {fig=c5-gmm-convergence width=0.85}
Dati simulati: 200 punti da $\mathcal{N}(0, 1)$ e 200 da $\mathcal{N}(\Delta, 1)$, seme 20261221. Il divario $\ell^* - \ell(\theta_t)$ su scala logaritmica in funzione del passo $t$ di EM con $k = 2$, partendo dai pesi $\frac12$, dalle medie $\bar x \pm s$ e da entrambe le varianze $s^2$. Per $\Delta = 4$ il divario si moltiplica per circa 0.55 a ogni passo ed è sotto $10^{-6}$ dopo 26 passi. Per $\Delta = 1.5$ si moltiplica per circa 0.9986 a ogni passo e servono 2288 passi.
:::

Con $\Delta = 4$ l'adattamento è vicino alla verità. Con $\Delta = 1.5$ le gobbe si fondono e l'adattamento è lontano dalla verità. Un EM lento è spesso segno di una verosimiglianza piatta.

## Ripartenze

Il @thm:gmm-wu ammette qualsiasi punto critico, quindi eseguiamo EM da 20 avvii k-means++ e teniamo la $\ell$ più grande. Tutte e 20 le esecuzioni raggiungono $-1157.54$ per le attese, ma per Old Faithful in due dimensioni 7 esecuzioni si fermano a un massimo locale (@fig:gmm-responsibilities). La migliore esecuzione dà il miglior massimo locale che abbiamo trovato, non un massimo globale dimostrato.

## Scegliere il numero delle componenti

Un $k$ più grande non abbassa mai la verosimiglianza massima, quindi la verosimiglianza non può scegliere $k$. Il Capitolo 6 studia criteri che fanno pagare i parametri, come il criterio informativo bayesiano di Schwarz [@schwarz1978],
$$ \mathrm{BIC} = -2 \ell(\hat\theta) + d \log n , $$ {#eq:gmm-bic}
dove $\hat\theta$ è l'adattamento, $d$ è il numero di parametri liberi (@eq:gmm-params) e $n$ è il numero di punti. Un valore minore è migliore. Ogni parametro in più deve aumentare $\ell$ di più di $\frac12 \log n$ per ripagarsi.

::: algorithm alg:gmm-bic (Scegliere $k$ con il BIC)
1. in ingresso i punti, il valore massimo $k_{\max}$, il numero $R$ di esecuzioni
2. per $k = 1, \dots, k_{\max}$:
3. | esegui l'@alg:gmm-em da $R$ avvii k-means++
4. | scarta ogni esecuzione fermata dalla soglia: un autovalore di un certo $\Sigma_j$ uguale a $\varepsilon$, oppure un certo $\pi_j < (p + 1)/n$
5. | sia $\ell_k$ la log-verosimiglianza finale più grande tra le altre esecuzioni
6. | $\mathrm{BIC}_k \leftarrow -2 \ell_k + d_k \log n$, con $d_k$ dato dall'@eq:gmm-params
7. restituisci il $k$ con $\mathrm{BIC}_k$ minore
:::

Il passo 4 elimina i picchi del @thm:gmm-unbounded, le componenti su meno di $p + 1$ punti. La funzione `Fit` lo applica:

```go file=examples/C5/mixture/mixture.go region=gmm-fit
var best Model
bl := math.Inf(-1)
for range runs {
    m, trace, _ := EM(X, Start(r, X, k), iters, floor, tol)
    if Held(m, len(X), floor) {
        continue // a spike: discard the run
    }
    if ll := trace[len(trace)-1]; ll > bl {
        best, bl = m, ll
    }
}
```

| $k$ | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Old Faithful, $\ell_k$ | $-1191.28$ | $-1046.39$ | $-1015.68$ | $-993.76$ | $-984.45$ |
| Old Faithful, BIC | 2409.56 | 2152.16 | 2123.12 | 2111.68 | 2125.44 |
| pinguini, $\ell_k$ | $-1516.15$ | $-1206.79$ | $-1146.43$ | $-1121.63$ | $-1102.37$ |
| pinguini, BIC | 3113.99 | 2582.79 | 2549.60 | 2587.50 | 2636.51 |

Nella @fig:gmm-bic il BIC sceglie $k = 3$ per i pinguini, il numero delle specie. A $k = 5$, 4 delle 20 esecuzioni terminano su un picco, con $\ell$ fino a $-1081.30$, e il passo 4 le scarta. Il BIC non significa nulla per un adattamento fermato dalla soglia. Ogni volta che $\varepsilon$ cala di un fattore 10, la sua $\ell$ cresce di circa $\frac{N_j}{2} \log 10$ per ogni autovalore di $\Sigma_j$ uguale alla soglia, dove $N_j$ è il conteggio morbido del picco. Quindi una soglia abbastanza piccola fa vincere un tale adattamento.

::: figure fig:gmm-bic {fig=c5-gmm-bic width=0.95}
Il BIC in funzione del numero $k$ di componenti, per ogni adattamento il migliore tra 20 esecuzioni non fermate dalla soglia. Nel primo riquadro: le 221 eruzioni misurate di Old Faithful, con il valore minimo 2111.68 a $k = 4$. Nel secondo riquadro: i 342 pinguini standardizzati, con il valore minimo 2549.60 a $k = 3$.
:::

Per Old Faithful il BIC sceglie $k = 4$, con $k = 3$ vicino, e queste componenti descrivono la densità, ma non sono tipi fisici di eruzione.

::: check chk:gmm-convergence
1. Perché la verosimiglianza massima non cala mai quando $k$ cresce?
2. Con $n = 221$, di quanto deve aumentare $\ell$ un parametro in più perché il BIC cali?
3. EM richiede 2000 passi su un insieme di dati. Che cosa suggerisce questo sulle componenti?
:::
