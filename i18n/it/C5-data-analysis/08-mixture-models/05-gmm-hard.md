---
title: Cluster morbidi e rigidi
source: content/C5-data-analysis/08-mixture-models/05-gmm-hard.md
source_hash: "04ef2e94"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra l'osservazione del Capitolo 7 secondo cui l'algoritmo di Lloyd è un limite dell'EM, e confronta cluster morbidi e rigidi sui pinguini.

## L'algoritmo di Lloyd come limite

Fissa $\sigma > 0$ e prendi la mistura con pesi uguali $\pi_j = 1/k$ e covarianze $\Sigma_j = \sigma^2 I$, così che solo le medie siano libere. Le densità normali condividono allora la loro costante, e l'@eq:gmm-responsibility diventa
$$ \gamma_{ij} = \frac{\exp\big( -\lVert x_i - \mu_j \rVert^2 / (2\sigma^2) \big)}{\sum_{l=1}^{k} \exp\big( -\lVert x_i - \mu_l \rVert^2 / (2\sigma^2) \big)} . $$ {#eq:gmm-spherical}
Il passo M per le medie è la parte centrale dell'@eq:gmm-m-step. Indica con $E_\sigma(M)$ le medie dopo un passo di EM dalle medie $M = (\mu_1, \dots, \mu_k)$. Indica con $L(M)$ le medie dopo un ciclo dell'algoritmo di Lloyd (@def:kmc-lloyd): assegna ogni punto al suo centro più vicino in $M$ e sposta ogni centro alla media del suo cluster.

::: theorem thm:gmm-hard-limit (L'algoritmo di Lloyd è il limite dell'EM)
1. Supponi che $x_i$ abbia un unico centro più vicino $\mu_c$ in $M$. Allora $\gamma_{ij} \to [j = c]$ per $\sigma \to 0$.
2. Sia $M^0$ un punto di partenza e sia $M^{t+1} = L(M^t)$ l'esecuzione dell'algoritmo di Lloyd. Supponi che per $t < T$ ogni punto abbia un unico centro più vicino in $M^t$ e che nessun cluster sia vuoto. Sia $M_\sigma^0 = M^0$ e $M_\sigma^{t+1} = E_\sigma(M_\sigma^t)$. Allora $M_\sigma^t \to M^t$ per $\sigma \to 0$, per ogni $t \le T$.
:::

::: proof
Indica con $d_{il} = \lVert x_i - \mu_l \rVert^2$. Dividi il numeratore e il denominatore dell'@eq:gmm-spherical per $\exp(-d_{ic}/(2\sigma^2))$:
$$ \gamma_{ij} = \frac{\exp\big( -(d_{ij} - d_{ic}) / (2\sigma^2) \big)}{1 + \sum_{l \ne c} \exp\big( -(d_{il} - d_{ic}) / (2\sigma^2) \big)} . $$
Per $l \ne c$ la differenza $d_{il} - d_{ic}$ è positiva, quindi il suo termine tende a 0. Questo dimostra la parte 1.

Per la parte 2 dimostriamo qualcosa di più: se $M_\sigma \to M$ per $\sigma \to 0$, e i punti hanno centri più vicini unici in $M$ e nessun cluster vuoto, allora $E_\sigma(M_\sigma) \to L(M)$. Sia $\delta > 0$ il più piccolo divario $d_{il} - d_{ic}$ su tutti gli $i$ e tutti gli $l \ne c$, calcolato per $M$. I divari sono continui nelle medie, quindi per $\sigma$ piccolo sono almeno $\delta / 2$ per $M_\sigma$, con gli stessi centri più vicini. Ogni termine con $l \ne c$ è allora al più $\exp(-\delta / (4\sigma^2))$, così che le responsabilità per $M_\sigma$ tendono alle indicatrici dei cluster $C_j$ di $M$. Quindi $N_j \to \lvert C_j \rvert > 0$, e $\sum_i \gamma_{ij} x_i \to \sum_{i \in C_j} x_i$. Il rapporto tende alla media di $C_j$, che è il $j$-esimo centro di $L(M)$. La parte 2 segue per induzione su $t$.
:::

::: lean thm:gmm-hard-limit
:::

Le ipotesi contano. In caso di parità e con $M$ fisso, il limite della parte 1 divide il punto tra i centri più vicini. Nella parte 2 una parità può allontanare il limite dall'algoritmo di Lloyd con la sua regola per le parità. La @fig:gmm-hard mostra il limite su dati simulati, a partire dalla stessa condizione iniziale per tutti i valori di $\sigma$.

::: figure fig:gmm-hard {fig=c5-gmm-hard width=0.95}
Dati simulati: 60 punti da $\mathcal{N}((0, 0), I)$ e 60 da $\mathcal{N}((3, 0), I)$, seme 20261222. EM con $\pi_j = \frac12$ e $\Sigma_j = \sigma^2 I$ a partire dai primi due punti come medie, per $\sigma = 2$, $0.5$ e $0.1$. Ogni esecuzione si ferma quando nessuna etichetta rigida cambia, e ogni punto è colorato in base alla sua responsabilità. Per $\sigma = 2$ tutti i 120 punti hanno responsabilità comprese tra 0.1 e 0.9, per $\sigma = 0.5$ ce ne sono 7, e per $\sigma = 0.1$ non ce ne sono.
:::

Per $\sigma = 0.1$ i cluster finali sono quelli dell'algoritmo di Lloyd dalla stessa condizione iniziale, che si ferma dopo 6 passi.

Quindi il k-means è l'EM per componenti sferiche di uguale dimensione e peso, con le responsabilità arrotondate a 0 o 1. La mistura gaussiana completa fa a meno delle prime due ipotesi.

## Cluster morbidi dei pinguini

Adattiamo $k = 3$ componenti gaussiane complete alle quattro misure [[standardized-data|standardizzate]] dei 342 pinguini, con la migliore di 20 esecuzioni. La tabella confronta i cluster rigidi con le specie.

| cluster | peso | Adelie | Chinstrap | Gentoo |
| --- | --- | --- | --- | --- |
| 1 | 0.4457 | 149 | 3 | 0 |
| 2 | 0.1946 | 2 | 65 | 0 |
| 3 | 0.3596 | 0 | 0 | 123 |

La mistura colloca male 5 uccelli (@fig:gmm-penguins), e il suo indice di Rand aggiustato rispetto alle specie è 0.960 (@def:kmc-ari). Il k-means sugli stessi dati colloca male 29 uccelli, con indice 0.793. All'interno di una specie la lunghezza del becco e la lunghezza della pinna crescono insieme, quindi i cluster sono ellissoidi inclinati, e il k-means li taglia con pareti piatte.

::: figure fig:gmm-penguins {fig=c5-gmm-penguins width=0.95}
I 342 pinguini in funzione della lunghezza e della profondità del becco in mm, con i cluster della mistura gaussiana con $k = 3$ adattata alle quattro misure standardizzate. Ogni uccello ha il segno della specie a cui corrisponde il suo cluster, come nel Capitolo 7. Un anello contrassegna i 5 uccelli il cui cluster non corrisponde alla loro specie, e un quadrato contrassegna gli 8 uccelli la cui responsabilità massima è inferiore a 0.9. Le ellissi tratteggiate sono le leggi adattate per le due misure del becco, in mm, alla distanza di Mahalanobis 2.
:::

Le responsabilità misurano anche l'incertezza: gli 8 uccelli incerti della @fig:gmm-penguins si trovano tutti tra i cluster Adelie e Chinstrap.

::: check chk:gmm-hard
1. Nell'@eq:gmm-spherical con $k = 2$, un punto si trova alla distanza al quadrato 1 da $\mu_1$ e 3 da $\mu_2$. Quanto vale $\gamma_{i1}$ per $\sigma = 1$?
2. Quale ipotesi del @thm:gmm-hard-limit non vale quando un punto si trova alla stessa distanza da due centri?
3. Perché il k-means non può fornire una misura dell'incertezza per un singolo uccello?
:::
