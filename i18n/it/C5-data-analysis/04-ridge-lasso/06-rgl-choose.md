---
title: Scegliere il peso
source: content/C5-data-analysis/04-ridge-lasso/06-rgl-choose.md
source_hash: "b500c5ad"
translator: agent
reviewed_by: ""
---

Entrambi i metodi hanno un peso che i dati devono scegliere. Questa sezione confronta gli errori di prova lungo entrambi i percorsi e indica che cosa il confronto può e non può mostrare.

## Errore di prova lungo i percorsi

La @fig:rgl-test-error dà l'errore di prova @eq:rgl-test-error della regressione ridge ai 161 pesi $10^{k/20}$ con $k = -40, \dots, 120$, e del lasso ai 100 pesi della @sec:rgl-coordinate.

::: figure fig:rgl-test-error {fig=c5-rgl-test-error width=1}
L'errore di prova sui 400 vini di prova in funzione del peso, su scale logaritmiche che decrescono verso destra. Nel primo riquadro: regressione ridge, minimo a $\lambda = 224$. Nel secondo riquadro: il lasso, minimo a $\lambda = 0.0298$. Le linee tratteggiate indicano i minimi quadrati, 0.436.
:::

La regressione ridge ha il suo errore di prova minimo, 0.430, a $\lambda = 10^{2.35} = 224$, con $\operatorname{df}(\lambda) = 8.07$. Il lasso ha il suo errore di prova minimo, 0.432, a $\lambda = 0.0298$, con sei coefficienti non nulli: acidità volatile, cloruri, anidride solforosa totale, pH, solfati e alcol. Le cinque misure che elimina sono esattamente le cinque le cui barre attraversano 0 nella @fig:rgl-opening. I minimi quadrati danno 0.436, e la previsione $\bar y$ dà 0.635.

## Cosa mostra il confronto

Questi guadagni sono reali? Per ogni vino di prova, calcola l'errore al quadrato dei minimi quadrati meno l'errore al quadrato dell'altro metodo. La media delle 400 differenze è 0.0062 per la regressione ridge, con errore standard 0.0060, e 0.0037 per il lasso, con errore standard 0.0074. Entrambi i guadagni sono entro circa un errore standard da 0. L'insieme di prova non riesce a distinguere i tre metodi.

È quello che ci si aspetta in questo caso. Con 1199 vini e undici misure di correlazione modesta, i minimi quadrati hanno una varianza piccola, e c'è poco da guadagnare contraendo. La contrazione conviene quando il numero di colonne è grande rispetto al numero di righe, come nella @sec:rgl-recovery. Il lasso comunque dà qualcosa sui vini: un modello con sei misure che predice altrettanto bene del modello con undici.

I due errori 0.430 e 0.432 sono anche troppo buoni. Ciascuno è il minimo di molti errori di prova, quindi è l'errore di prova di un peso scelto sull'insieme di prova. Un procedimento onesto sceglie $\lambda$ usando solo i vini di addestramento, per esempio con [[cross-validation|validazione incrociata]], e poi misura una sola volta l'adattamento scelto sull'insieme di prova. Il Capitolo 6 sviluppa la validazione incrociata. L'@exr:rgl-wine-seed ripete la scelta con un'altra partizione, e il lasso tiene allora dieci misure.

## Gradi di libertà del lasso

Per qualsiasi regola di adattamento che trasformi $y$ in $\hat y$, con $y$ di covarianza $\sigma^2 I$, i gradi di libertà sono $\sum_i \operatorname{Cov}(\hat y_i, y_i) / \sigma^2$. Per una matrice cappello fissa, $\hat y = H y$ e la somma è $\operatorname{tr} H$, quindi per la regressione ridge è $\operatorname{df}(\lambda)$ della @def:rgl-effective-df. Il lasso non è lineare in $y$, perché il suo insieme attivo dipende da $y$. Tuttavia H. Zou, T. Hastie e R. Tibshirani hanno dimostrato che, per rumore normale, il numero di coefficienti non nulli è una stima non distorta dei gradi di libertà del lasso [@zou2007]. Quindi il lasso con sei coefficienti non nulli spende circa sei parametri, anche se ha cercato su tutte le undici misure per sceglierli. Una stima del genere permette al criterio $C_p$ di C. Mallows di scegliere $\lambda$ senza un insieme di prova. Aggiunge un costo per i parametri all'errore di addestramento:
$$ C_p(\lambda) = \frac{1}{n} \lVert y - X\hat\beta_\lambda \rVert^2 + \frac{2\hat\sigma^2}{n} \operatorname{df}(\lambda) . $$
Per il lasso, $\operatorname{df}(\lambda)$ qui è il numero di coefficienti non nulli. Sui vini di addestramento, con $\hat\sigma^2 = 0.416$ dai minimi quadrati, $C_p$ sceglie $\lambda = 0.00148$ per il lasso, con dieci coefficienti non nulli e errore di prova 0.436. Per la regressione ridge sceglie $\lambda = 10^{1.55} = 35.5$, con $\operatorname{df}(\lambda) = 10.2$ e errore di prova 0.433. Entrambe le scelte restano vicine ai minimi quadrati, come suggeriscono le differenze accoppiate.

::: check chk:rgl-choose
1. Perché l'errore di prova minimo lungo un percorso è una stima ottimistica dell'errore dell'adattamento scelto?
2. Un metodo guadagna 0.004 in errore quadratico medio su 400 casi di prova, con errore standard 0.007. Diresti che prevede meglio?
3. Quali sono i gradi di libertà dell'adattamento $\hat y = \bar y \mathbf{1}$?
:::
