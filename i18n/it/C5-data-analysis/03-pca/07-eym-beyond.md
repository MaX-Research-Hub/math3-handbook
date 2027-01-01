---
title: Oltre le componenti principali
source: content/C5-data-analysis/03-pca/07-eym-beyond.md
source_hash: "984d3588"
translator: agent
reviewed_by: ""
---

Questa sezione mostra tre usi e limiti del metodo. Il biplot rappresenta righe e variabili in un'unica figura. Il modello probabilistico trasforma le componenti principali in un modello statistico con una verosimiglianza. Un valore anomalo mostra fino a che punto una singola riga anomala può spostare le componenti.

## Il biplot

Sia $Z$ il dataset standardizzato dei pinguini del Capitolo 1 di questo volume, una matrice $342 \times 4$ con colonne di media 0 e varianza 1. Sia $Z = U \Sigma V^{\mathsf T}$ la sua SVD sottile, con $\lambda_j = \sigma_j^2 / 341$. Per il @thm:eym-mirsky-approximation la migliore approssimazione di rango 2 è $U_2 \Sigma_2 V_2^{\mathsf T}$, e la spezziamo in due fattori:
$$ Z \approx G H^{\mathsf T} , \qquad G = \sqrt{n - 1} \, U_2 , \qquad H = V_2 \Lambda_2^{1/2} , $$ {#eq:eym-biplot}
con $\Lambda_2 = \operatorname{diag}(\lambda_1, \lambda_2)$. La riga $i$ di $G$ è $g_i = (z_{i1} / \sqrt{\lambda_1}, z_{i2} / \sqrt{\lambda_2})$, i due punteggi riscalati a varianza 1. La riga $j$ di $H$ è $h_j = (\sqrt{\lambda_1} v_{j1}, \sqrt{\lambda_2} v_{j2})$, i carichi scalati.

Un **biplot** rappresenta gli $n$ punti $g_i$ e le $p$ frecce $h_j$ in un unico piano. K. Gabriel lo introdusse nel 1971 [@gabriel1971]. Il prodotto scalare $g_i^{\mathsf T} h_j$ approssima il valore standardizzato $z_{ij}$ della variabile $j$ per la riga $i$. Per l'@eq:eym-reconstruction-error l'errore al quadrato di tutta la figura è
$$ \lVert Z - G H^{\mathsf T} \rVert_F^2 = (n - 1)(\lambda_3 + \lambda_4) = 161.54 , $$
cioè l'11.84 per cento di $\lVert Z \rVert_F^2 = 341 \cdot 4$.

Poiché $Z^{\mathsf T} Z / (n - 1)$ è la matrice di correlazione $R$, si ha $H H^{\mathsf T} \approx R$. Ciascun $h_j$ ha norma al più 1 e contiene le correlazioni della variabile $j$ con i due punteggi. Nella @fig:eym-penguins le frecce della lunghezza della pinna e della massa corporea coincidono quasi. Il loro prodotto scalare 0.870 è vicino alla correlazione 0.871. Per i becchi la situazione è peggiore: il prodotto scalare è $-0.134$ contro la correlazione $-0.235$, perché gran parte della loro variazione risiede nelle componenti eliminate.

::: figure fig:eym-penguins {fig=c5-eym-penguins width=0.85}
Il biplot dei 342 pinguini standardizzati: ogni uccello in $g_i$, con un segno per ogni specie, e ogni variabile come una freccia $h_j$. I carichi sono $v_1 = (0.455, -0.400, 0.576, 0.548)$ e $v_2 = (0.597, 0.798, 0.002, 0.084)$ per lunghezza del becco, profondità del becco, lunghezza della pinna e massa corporea. Le frecce sono $(0.755, 0.525)$, $(-0.664, 0.701)$, $(0.956, 0.002)$ e $(0.910, 0.074)$. Le due componenti trattengono l'88.16 per cento della varianza.
:::

Il primo asse è la dimensione: pinna, massa e lunghezza del becco puntano a destra, e lì si trovano i grossi uccelli Gentoo. Il secondo asse è il becco. La lunghezza e la profondità del becco puntano entrambe verso l'alto, e gli uccelli Chinstrap, con becchi lunghi e profondi, si trovano in alto. Quindi la seconda componente, che la regola di Kaiser e l'analisi parallela scartano, separa una specie. Una regola per $k$ risponde a una domanda, e un biplot può rispondere a un'altra.

## Componenti principali probabilistiche

Le componenti principali sono definite per geometria e non da un modello. M. Tipping e C. Bishop proposero un modello la cui stima di massima verosimiglianza è la SVD [@tipping1999].

::: definition def:eym-ppca (Componenti principali probabilistiche)
Sia $1 \le q < p$. Il modello di **analisi delle componenti principali probabilistiche** con $q$ fattori afferma che una riga è
$$ x = \mu + W y + \varepsilon , $$ {#eq:eym-ppca}
con $\mu \in \mathbb{R}^p$, $W \in \mathbb{R}^{p \times q}$, $y \sim N(0, I_q)$ e $\varepsilon \sim N(0, \sigma^2 I_p)$ indipendenti, e $\sigma^2 > 0$.
:::

::: lean def:eym-ppca
:::

Il nome è spesso abbreviato in PCA probabilistica. Sotto il modello $x$ ha la [[multivariate-normal-distribution|distribuzione normale multivariata]] $N(\mu, C)$ con $C = W W^{\mathsf T} + \sigma^2 I_p$. Qui $C$ è la matrice di covarianza della legge delle righe, come in P2. Il vettore $y$ contiene $q$ fattori latenti, e il rumore $\varepsilon$ ha la stessa varianza in ogni direzione. Sostituendo $W$ con $W R$ per una $R$ ortogonale non si cambia $C$, quindi solo lo spazio delle colonne di $W$ è stimabile.

::: theorem thm:eym-ppca (Tipping e Bishop) {lean="none: Mathlib has no maximum likelihood theory for the normal model with the covariance W W^T + sigma^2 I"}
Siano $x_1, \dots, x_n$ estrazioni indipendenti dal modello @eq:eym-ppca. Sia $S_n = X_c^{\mathsf T} X_c / n$ con autovalori $\lambda_1 \ge \dots \ge \lambda_p$ e autovettori ortonormali $v_1, \dots, v_p$, con $\lambda_q > \lambda_{q+1}$ e $\lambda_{q+1} + \dots + \lambda_p > 0$, così che $\hat \sigma^2 > 0$ di seguito. Allora una [[maximum-likelihood-estimator|stima di massima verosimiglianza]] di $(\mu, W, \sigma^2)$ è
$$ \hat \mu = \bar x , \qquad \hat \sigma^2 = \frac{\lambda_{q+1} + \dots + \lambda_p}{p - q} , \qquad \hat W = V_q \bigl( \Lambda_q - \hat \sigma^2 I_q \bigr)^{1/2} R , $$ {#eq:eym-ppca-mle}
con $\Lambda_q = \operatorname{diag}(\lambda_1, \dots, \lambda_q)$ e qualsiasi $R \in \mathbb{R}^{q \times q}$ ortogonale. Ogni stima di massima verosimiglianza ha questa forma.
:::

Enunciamo il teorema senza dimostrazione, e l'@exr:eym-ppca lo deriva. La stima usa il divisore $n$ della massima verosimiglianza, quindi i suoi autovalori sono $(n - 1)/n$ volte quelli di $S$. La varianza del rumore $\hat \sigma^2$ è la media della varianza nelle direzioni scartate. La colonna $j$ di $\hat W$ è il carico $v_j$ scalato per la varianza $\lambda_j - \hat \sigma^2$ al di sopra del rumore. Per i pinguini standardizzati con $q = 2$, $\hat \sigma^2 = 0.2362$.

Il modello porta con sé gli strumenti della statistica. Due valori di $q$ si possono confrontare con le loro verosimiglianze. I valori mancanti si possono gestire con l'algoritmo EM, poiché il modello fornisce la legge della parte mancante dato il resto. Per $\sigma^2 \to 0$ la media di $y$ dato $x$ tende ai primi $q$ punteggi, ciascuno diviso per $\sqrt{\lambda_j}$.

## Un valore anomalo

Il @thm:eym-mirsky-approximation misura l'errore con una somma di quadrati, oppure con un'altra norma dei valori singolari. Un punto lontano dagli altri ha una distanza al quadrato grande, quindi attira le componenti verso di sé. La @fig:eym-outlier mostra questo su dati simulati.

::: figure fig:eym-outlier {fig=c5-eym-outlier width=0.75}
Cinquanta punti simulati da una legge normale con deviazioni standard 2 e 0.6 nelle direzioni a 30 e 120 gradi (grigio, seme 20260304), e un punto aggiunto in $(2, -12)$ (in colore). La prima direzione principale dei 50 punti è a 32.8 gradi (linea continua). Con il valore anomalo ruota a 55.6 gradi (linea tratteggiata), di 22.8 gradi.
:::

Un punto su 51 ruota la prima direzione di 22.8 gradi. La seconda varianza cresce da 0.28 a 2.31, quindi il valore anomalo inventa anche una seconda dimensione. Una singola riga può spostare le componenti quanto vuole, quindi il punto di rottura del metodo è $1/n$, che tende a 0.

Due famiglie di metodi affrontano il problema. La prima è l'analisi delle componenti principali robusta. Sostituisce $S$ con una stima della covarianza che i valori anomali spostano poco, oppure suddivide la matrice dei dati in una parte di basso rango e una parte sparsa di errori grossolani. La suddivisione usa la norma nucleare del @cor:eym-nuclear come sostituto convesso del rango, e il Capitolo 12 di questo volume la espone. La seconda, l'analisi delle componenti indipendenti, chiede più di punteggi non correlati. Cerca direzioni in cui i punteggi sono indipendenti e lontani dalla normalità, e spesso parte dai punteggi principali sbiancati.

Il volume C12 Matematica del apprendimento automatico approfondisce queste idee, per esempio con i kernel al posto dei prodotti scalari della @prop:eym-gram-trick. Il volume C30 Analisi topologica dei dati incontra di nuovo lo scaling classico quando rappresenta dati la cui forma conta più delle loro coordinate.

::: check chk:eym-beyond
1. In un biplot di dati standardizzati, perché la lunghezza di ogni freccia $h_j$ è al più 1?
2. Sotto il modello @eq:eym-ppca con $p = 5$ e $q = 2$, gli autovalori di $S_n$ sono 6, 3, 1, 1 e 1. Calcola $\hat \sigma^2$ e le lunghezze al quadrato delle colonne di $\hat W$.
3. Perché un valore anomalo sposta le componenti più di una riga con un piccolo errore?
:::
