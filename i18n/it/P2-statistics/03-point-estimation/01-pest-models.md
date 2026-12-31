---
title: Modelli statistici
source: content/P2-statistics/03-point-estimation/01-pest-models.md
source_hash: "e7b1ea31"
translator: agent
reviewed_by: ""
---

Minh vuole sapere quanti pesci vivono in un piccolo lago. Non può contarli, ma può catturarne alcuni. Cattura $M = 50$ pesci, mette un contrassegno a ognuno e li rilascia. Una settimana dopo cattura $n = 40$ pesci, e $k = 8$ di essi portano un contrassegno. I pesci contrassegnati sono una frazione $\frac{50}{N}$ del lago, dove $N$ è il numero, ignoto, di pesci. Nella seconda cattura la frazione è $\frac{8}{40}$. Se le due frazioni sono uguali, allora $N = \frac{40 \cdot 50}{8} = 250$.

Questo ragionamento nasconde un modello. Suppone che la seconda cattura sia un campione casuale del lago, cioè che tutti i gruppi di 40 pesci abbiano la stessa probabilità. Allora il numero $K$ di pesci contrassegnati nella cattura ha la legge ipergeometrica (@def:hypergeometric):
$$ P_N(K = k) = \frac{\binom{M}{k} \binom{N - M}{n - k}}{\binom{N}{n}} , \qquad E_N K = \frac{nM}{N} $$
per la @prop:dl-hypergeometric-mean-variance. La legge dipende da $N$, che è ignoto, e i dati ci dicono qualcosa su $N$ perché valori diversi di $N$ rendono il valore $k = 8$ più o meno probabile. La stima $\hat N = \frac{nM}{k}$ risolve l'equazione $E_N K = k$. La @fig:pest-capture mostra i due lati del problema: la legge di $K$ per un valore di $N$, e la probabilità del valore osservato $k = 8$ per ogni $N$.

::: figure fig:pest-capture (Il modello di cattura) {fig=p2-pest-capture width=1}
Il modello di cattura con $M = 50$ pesci contrassegnati e una seconda cattura di $n = 40$. (a) La legge ipergeometrica del numero $K$ di pesci contrassegnati nella cattura quando $N = 250$, con la media 8. (b) La probabilità $P_N(K = 8)$ del conteggio osservato in funzione di $N$. È massima in $N = 249$ e $N = 250$, che sono a pari merito, e decresce lentamente per $N$ grandi.
:::

## Modelli e parametri

Il problema dei pesci ha la forma di ogni problema di questo libro. I dati sono un valore di un oggetto casuale. La legge di quell'oggetto non è nota, ma supponi che appartenga a una famiglia nota.

::: definition def:pest-model (Modello statistico)
Sia $X$ un oggetto casuale a valori in un insieme $\mathcal{X}$, lo spazio campionario. Un **modello statistico** per $X$ è una famiglia $\{P_\theta : \theta \in \Theta\}$ di leggi su $\mathcal{X}$. L'indice $\theta$ è il parametro, e l'insieme $\Theta$ è lo spazio dei parametri. Il modello è parametrico quando $\Theta$ è un sottoinsieme di $\mathbb{R}^k$ per qualche $k$. Supponi che $X$ abbia la legge $P_\theta$ per un valore di $\theta$, il valore vero, che non è noto.
:::

::: lean def:pest-model
:::

Scrivi $P_\theta(X \in B)$ per una probabilità, ed $E_\theta$ e $\operatorname{Var}_\theta$ per la media e la varianza, quando $X$ ha la legge $P_\theta$. L'indice ci ricorda che ognuno di questi numeri è una funzione di $\theta$.

::: example ex:pest-models-list
Questi modelli tornano più volte nel capitolo.

1. Il modello normale. $X = (X_1, \dots, X_n)$, dove le $X_i$ sono indipendenti con legge $\mathcal{N}(\mu, \sigma^2)$ (@def:normal-law). Il parametro è $\theta = (\mu, \sigma^2)$, e $\Theta = \mathbb{R} \times (0, \infty)$.
2. Il modello di Bernoulli. Le $X_i$ sono indipendenti con legge $\operatorname{Bernoulli}(p)$ (@def:bernoulli), e $\Theta = [0, 1]$. La moneta di Ana è questo modello con $n = 10$.
3. I modelli di Poisson ed esponenziale. Le $X_i$ sono indipendenti con legge $\operatorname{Poisson}(\lambda)$ (@def:poisson), oppure con la legge esponenziale di tasso $\lambda$ (@def:exponential-law). In tutti e due i casi, $\Theta = (0, \infty)$.
4. Il modello uniforme. Le $X_i$ sono indipendenti e uniformi su $(0, \theta)$ (@def:uniform-law), e $\Theta = (0, \infty)$.
5. Il modello dei numeri di serie. Una fabbrica numera le sue macchine $1, 2, \dots, N$. Vediamo $n$ numeri scelti a caso senza reinserimento. Il parametro è $N$, e $\Theta = \{n, n + 1, \dots\}$.
6. Il modello di cattura. I dati sono il conteggio $K$, con la legge ipergeometrica qui sopra. $M$ e $n$ sono noti, e il parametro è $N \ge \max(M, n)$.
:::

Nei primi quattro modelli i dati sono un [[iid-sample|campione i.i.d.]] (@def:desc-iid-sample): variabili aleatorie indipendenti $X_1, \dots, X_n$ con una legge comune. La maggior parte del capitolo lavora con questi campioni. Quando la legge comune di un'osservazione ha una densità o una funzione di massa $f(x; \theta)$, il campione $X = (X_1, \dots, X_n)$ ha la densità o funzione di massa congiunta
$$ f(x_1, \dots, x_n; \theta) = \prod_{i=1}^n f(x_i; \theta) , $$
perché le osservazioni sono indipendenti. Nei modelli dei numeri di serie e della cattura le osservazioni non sono indipendenti, perché ogni pesce o ogni macchina può comparire una sola volta.

Spesso vogliamo un numero che dipenda da $\theta$, non da $\theta$ stesso. Nel modello normale può servirci la deviazione standard $\sigma$, oppure la probabilità $P_\theta(X_1 > 0) = \Phi(\mu/\sigma)$. In generale vogliamo $g(\theta)$ per una funzione nota $g$.

## Modelli identificabili

Un modello può avere due valori del parametro con la stessa legge. Allora nessuna quantità di dati può distinguerli.

::: definition def:pest-identifiable (Modello identificabile)
Un modello $\{P_\theta : \theta \in \Theta\}$ è **identificabile** quando l'applicazione $\theta \mapsto P_\theta$ è iniettiva: se $\theta \ne \theta'$, allora $P_\theta \ne P_{\theta'}$, quindi qualche evento $B$ soddisfa $P_\theta(X \in B) \ne P_{\theta'}(X \in B)$.
:::

::: lean def:pest-identifiable
:::

I sei modelli dell'@ex:pest-models-list sono identificabili. Per il modello normale, la legge $\mathcal{N}(\mu, \sigma^2)$ ha media $\mu$ e varianza $\sigma^2$, quindi due coppie diverse danno due leggi con momenti diversi. Per il modello di cattura, la media $\frac{nM}{N}$ di $K$ cambia con $N$.

::: example ex:pest-mixture-labels
Tom misura la lunghezza dei pesci di due specie. Una frazione $\lambda$ dei pesci appartiene alla prima specie, con lunghezze $\mathcal{N}(\mu, 1)$, e il resto ha lunghezze $\mathcal{N}(\nu, 1)$. Una lunghezza ha densità
$$ f(x; \lambda, \mu, \nu) = \lambda \varphi(x - \mu) + (1 - \lambda) \varphi(x - \nu) , $$
dove $\varphi$ è la densità normale standard. Il parametro $(\lambda, \mu, \nu)$ e il parametro $(1 - \lambda, \nu, \mu)$ danno la stessa densità: ci limitiamo a scambiare i nomi delle due specie. Quindi il modello con $\Theta = (0, 1) \times \mathbb{R}^2$ non è identificabile. Possiamo rimediare con uno spazio dei parametri più piccolo, per esempio con la condizione $\mu < \nu$. Con questa condizione il modello è identificabile, ma la dimostrazione richiede più della media e della varianza. Nella @sec:pest-moments si trova un primo adattamento di questo modello ai dati.
:::

Se $P_\theta = P_{\theta'}$, ogni statistica ha la stessa legge sotto $\theta$ e sotto $\theta'$, quindi nessuno stimatore può distinguerli (@sec:pest-consistency).

## Di nuovo il modello di cattura

Torniamo ai pesci. Per quale $N$ il conteggio osservato $k$ è più probabile? Confronta le probabilità in $N$ e in $N - 1$. I coefficienti binomiali danno
$$ \frac{P_N(K = k)}{P_{N-1}(K = k)} = \frac{\binom{N-M}{n-k}}{\binom{N-1-M}{n-k}} \cdot \frac{\binom{N-1}{n}}{\binom{N}{n}} = \frac{(N - M)(N - n)}{N (N - M - n + k)} . $$
I termini $N^2$, $-NM$ e $-Nn$ si semplificano, quindi il rapporto è almeno 1 esattamente quando $N \le \frac{nM}{k}$. Quindi la probabilità è massima nella parte intera di $\frac{nM}{k}$. Con i numeri di Minh si ha $\frac{nM}{k} = 250$, e la @fig:pest-capture (b) mostra il pareggio tra 249 e 250.


Quindi due idee diverse, «far coincidere la media» e «rendere i dati più probabili», danno qui la stessa risposta. Il Capitolo 4 studia in generale la seconda idea. Questo capitolo pone una domanda diversa: una volta che si ha una regola come $\hat N = \frac{nM}{K}$, quanto è buona?

::: pitfall pit:pest-model-assumption (Il modello può essere sbagliato)
Ogni risultato su uno stimatore vale sotto il modello. Nel problema dei pesci, i pesci contrassegnati possono imparare a evitare la rete, i pesci possono morire o nascere tra le due catture, oppure la seconda cattura può venire da una sola baia. Allora $K$ non ha la legge ipergeometrica, e $\frac{nM}{K}$ può essere lontano da $N$ anche con catture grandi. Nessuna formula di questo capitolo scopre questi difetti. Controlla il modello con la conoscenza del problema e, dove possibile, con i dati.
:::

::: check chk:pest-models
1. Scrivi un modello statistico per il numero di teste in 20 lanci di una moneta. Cosa sono $\mathcal{X}$, $\theta$ e $\Theta$?
2. Il modello $\{\mathcal{N}(\theta^2, 1) : \theta \in \mathbb{R}\}$ è identificabile? E con $\theta \in [0, \infty)$?
3. Nel modello di cattura con $M = 30$, $n = 20$ e $k = 7$, trova il valore di $N$ che rende $k$ più probabile.
:::
