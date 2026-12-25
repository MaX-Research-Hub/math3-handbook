---
title: Norme e numero di condizionamento
source: content/A1-linear-algebra/13-svd/04-norms.md
source_hash: "4a5a0442"
translator: agent
reviewed_by: ""
---

Quanto è grande una matrice? Per un vettore la risposta è la sua lunghezza. Per una matrice ci sono due risposte naturali, e i valori singolari le danno entrambe.

::: definition def:spectral-norm (Norma spettrale)
La **norma spettrale** di una matrice reale $A$, $m \times n$, è il massimo fattore di cui $A$ dilata un vettore,
$$ \lVert A \rVert = \max_{\mathbf{x} \neq \mathbf{0}} \frac{\lVert A\mathbf{x} \rVert}{\lVert \mathbf{x} \rVert} = \max_{\lVert \mathbf{x} \rVert = 1} \lVert A\mathbf{x} \rVert . $$
:::

::: definition def:frobenius-norm (Norma di Frobenius)
La **norma di Frobenius** di $A$ è la lunghezza di $A$ vista come una lista di $mn$ numeri,
$$ \lVert A \rVert_F = \Big( \sum_{i=1}^{m} \sum_{j=1}^{n} a_{ij}^2 \Big)^{1/2} = \sqrt{\operatorname{tr}(A^{\mathsf T}A)} . $$
:::

Le due formule per $\lVert A \rVert_F$ coincidono perché l'elemento diagonale $j$ di $A^{\mathsf T}A$ è il quadrato della lunghezza della colonna $j$ di $A$. Entrambe le norme hanno le tre proprietà di una lunghezza: $\lVert A \rVert \ge 0$ con uguaglianza solo per $A = 0$, $\lVert cA \rVert = |c|\,\lVert A \rVert$, e la disuguaglianza triangolare $\lVert A + B \rVert \le \lVert A \rVert + \lVert B \rVert$. Per la norma di Frobenius questa è la disuguaglianza triangolare in $\mathbb{R}^{mn}$. Per la norma spettrale segue da $\lVert (A + B)\mathbf{x} \rVert \le \lVert A\mathbf{x} \rVert + \lVert B\mathbf{x} \rVert$. La norma spettrale soddisfa inoltre $\lVert A\mathbf{x} \rVert \le \lVert A \rVert\,\lVert \mathbf{x} \rVert$ e $\lVert AB \rVert \le \lVert A \rVert\,\lVert B \rVert$.

::: theorem thm:norm-sigma (Le norme dai valori singolari)
Sia $A$ una matrice con valori singolari $\sigma_1 \ge \dots \ge \sigma_p$. Allora
$$ \lVert A \rVert = \sigma_1 \qquad\text{e}\qquad \lVert A \rVert_F = \sqrt{\sigma_1^2 + \sigma_2^2 + \dots + \sigma_p^2} . $$ {#eq:norm-sigma}
Entrambe le norme non cambiano quando $A$ viene moltiplicata a sinistra o a destra per una matrice ortogonale.
:::

::: proof
Per l'@eq:svd-length-squared, $\lVert A\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x}$. Sui versori $\mathbf{x}$ questo è il quoziente di Rayleigh della matrice simmetrica $A^{\mathsf T}A$, e il suo massimo è il più grande autovalore $\lambda_1 = \sigma_1^2$ per il @thm:rayleigh. Quindi $\lVert A \rVert = \sigma_1$. La formula per $\lVert A \rVert_F$ è l'@exr:svd-norm-sigma. Moltiplicare per matrici ortogonali non cambia i valori singolari, poiché $(QAR)^{\mathsf T}(QAR) = R^{\mathsf T}A^{\mathsf T}AR$ ha gli autovalori di $A^{\mathsf T}A$ quando $Q$ e $R$ sono ortogonali.
:::

::: lean thm:norm-sigma
:::

Nel nostro esempio, $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$, la norma spettrale è $\sigma_1 = 3\sqrt5 \approx 6.71$, la lunghezza del semiasse maggiore dell'ellisse nella @fig:circle-ellipse. La norma di Frobenius è $\sqrt{9 + 16 + 25} = \sqrt{50}$, e infatti $\sigma_1^2 + \sigma_2^2 = 45 + 5 = 50$. La norma spettrale non supera mai la norma di Frobenius, che a sua volta è al massimo $\sqrt{p}$ volte la norma spettrale.

::: remark rem:frobenius-cheap
La norma di Frobenius costa $mn$ moltiplicazioni e non richiede alcuna decomposizione. La norma spettrale richiede il valore singolare massimo. In pratica si stima spesso con pochi passi del metodo delle potenze della @sec:power-method su $A^{\mathsf T}A$, che richiede solo prodotti con $A$ e $A^{\mathsf T}$.
:::

## Il numero di condizionamento

Il Capitolo 2 ha risolto il sistema $H\mathbf{x} = \mathbf{b}$ con la matrice di Hilbert e ha osservato le cifre corrette sparire al crescere della dimensione. Il Capitolo 7 ha avvertito che un determinante piccolo non significa che una matrice sia vicina a una matrice singolare. I valori singolari spiegano entrambe le cose.

Supponiamo che $A$ sia quadrata e invertibile, $A\mathbf{x} = \mathbf{b}$, e che il termine noto diventi $\mathbf{b} + \delta\mathbf{b}$. La soluzione cambia di $\delta\mathbf{x} = A^{-1}\delta\mathbf{b}$. Per l'@eq:svd-inverse la norma spettrale di $A^{-1}$ è $1/\sigma_n$, quindi $\lVert \delta\mathbf{x} \rVert \le \lVert \delta\mathbf{b} \rVert/\sigma_n$. Inoltre $\lVert \mathbf{b} \rVert = \lVert A\mathbf{x} \rVert \le \sigma_1\lVert \mathbf{x} \rVert$. Dividendo la prima disuguaglianza per la seconda,
$$ \frac{\lVert \delta\mathbf{x} \rVert}{\lVert \mathbf{x} \rVert} \le \frac{\sigma_1}{\sigma_n}\,\frac{\lVert \delta\mathbf{b} \rVert}{\lVert \mathbf{b} \rVert} . $$ {#eq:condition-bound}

::: definition def:condition-number (Numero di condizionamento)
Il **numero di condizionamento** di una matrice invertibile $A$ di ordine $n$ è
$$ \kappa(A) = \lVert A \rVert\,\lVert A^{-1} \rVert = \frac{\sigma_1}{\sigma_n} . $$
Per una matrice quadrata singolare poniamo $\kappa(A) = \infty$.
:::

L'@eq:condition-bound dice che un errore relativo in $\mathbf{b}$ può crescere del fattore $\kappa(A)$ nella soluzione, e non di più. La stima non si può migliorare: vale l'uguaglianza quando $\mathbf{b}$ è diretto lungo $\mathbf{u}_1$ e $\delta\mathbf{b}$ lungo $\mathbf{u}_n$. Allora $\mathbf{x}$ è diretto lungo $\mathbf{v}_1$ e $\delta\mathbf{x}$ lungo $\mathbf{v}_n$, la direzione che $A$ dilata di meno. La @fig:condition-ellipse mostra i due casi: una matrice la cui ellisse è quasi una circonferenza, e una la cui ellisse è lunga e sottile.

::: figure fig:condition-ellipse {fig=a1-condition-ellipse width=0.85}
La circonferenza goniometrica e la sua immagine sotto due matrici. A sinistra: $\kappa = 3$, l'ellisse è larga, e una piccola variazione di $\mathbf{b}$ sposta $\mathbf{x}$ di una quantità simile. A destra: $\kappa = 40$, l'ellisse è sottile, e una piccola variazione di $\mathbf{b}$ attraverso l'ellisse corrisponde a una variazione di $\mathbf{x}$ quaranta volte maggiore, in rapporto alle dimensioni di $\mathbf{x}$ e $\mathbf{b}$.
:::

Si ha sempre $\kappa(A) \ge 1$. Il valore 1 spetta ai multipli delle matrici ortogonali, che mandano la circonferenza in una circonferenza. La matrice $0.1\,I$ del Capitolo 7 ha $\det = 10^{-100}$ in dimensione 100, ma i suoi valori singolari sono tutti $0.1$ e $\kappa = 1$: è buona quanto l'identità. Il numero di condizionamento non cambia quando $A$ viene moltiplicata per un numero, perché $\sigma_1$ e $\sigma_n$ cambiano dello stesso fattore. Il determinante invece cambia, e per questo misura male la vicinanza a una matrice singolare.

I valori singolari misurano proprio quella distanza. La matrice singolare più vicina ad $A$ nella norma spettrale è a distanza $\sigma_n$, per il @thm:eckart-young con $k = n - 1$. Quindi $1/\kappa(A) = \sigma_n/\sigma_1$ è la distanza relativa di $A$ dalle matrici singolari.

::: example ex:hilbert-condition
Le matrici di Hilbert $H_n$ con elementi $1/(i + j - 1)$ del Capitolo 2 hanno i numeri di condizionamento

| $n$ | 3 | 5 | 8 | 10 |
|---|---|---|---|---|
| $\kappa(H_n)$ | $5.2 \times 10^2$ | $4.8 \times 10^5$ | $1.5 \times 10^{10}$ | $1.6 \times 10^{13}$ |

Un `float64` conserva circa 16 cifre decimali, e gli elementi di $H_n$ e $\mathbf{b}$ si arrotondano quando si memorizzano. Per l'@eq:condition-bound, un errore nella sedicesima cifra può crescere di un fattore $\kappa$, quindi possiamo aspettarci circa $16 - \log_{10}\kappa$ cifre corrette. Per $n = 10$ sono circa 3 cifre, come ha trovato la @fig:hilbert-digits. La regola pratica è: si perdono circa $\log_{10}\kappa(A)$ cifre.
:::

Le equazioni normali dei minimi quadrati usano $A^{\mathsf T}A$. I suoi valori singolari sono i $\sigma_i^2$, quindi $\kappa(A^{\mathsf T}A) = \kappa(A)^2$, come la @sec:conditioning ha trovato sperimentalmente, e il numero di cifre perse raddoppia. È il motivo, in numeri, per cui i buoni programmi risolvono i problemi ai minimi quadrati con la fattorizzazione QR del Capitolo 10 o con la SVD, e per cui il metodo della @sec:decomposition non forma mai $A^{\mathsf T}A$.

::: check chk:svd-norms
1. Calcola $\lVert A \rVert$, $\lVert A \rVert_F$ e $\kappa(A)$ per $A = \operatorname{diag}(4, -1, 2)$.
2. Una matrice $Q$ è ortogonale. Quanto valgono $\lVert Q \rVert$ e $\kappa(Q)$?
3. Un sistema ha $\kappa(A) = 10^{6}$ e i suoi dati sono corretti a 10 cifre. Di quante cifre della soluzione puoi fidarti?
:::
