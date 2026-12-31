---
title: Perché il finito non basta
source: content/P1-probability/01-probability-spaces/02-ps-beyond-finite.md
source_hash: "d67716ac"
translator: agent
reviewed_by: ""
---

Tre esperimenti mostrano dove il modello finito non arriva. Tutti e tre sono semplici da descrivere, e ognuno chiede una regola nuova.

## Lanciare fino alla prima testa

Lancia una moneta equilibrata finché non esce testa. L'esito è il numero $n$ del lancio in cui esce la prima testa, quindi $\Omega = \{1, 2, 3, \ldots\}$. La prima testa esce al lancio $n$ quando i primi $n - 1$ lanci danno croce e il lancio $n$ dà testa. Nel modello finito di $n$ lanci, questo esito è la parola $T \cdots T H$ con $n - 1$ lettere $T$, e ha probabilità $2^{-n}$. Quindi vogliamo
$$ \mathbb{P}(\{n\}) = 2^{-n} \quad \text{per } n = 1, 2, 3, \ldots $$
La somma di questi numeri è 1, per la serie geometrica del corso di analisi: $\frac12 + \frac14 + \frac18 + \cdots = 1$.

Ora chiediamoci qual è la probabilità che la prima testa esca a un lancio di posto pari. L'evento è $E = \{2, 4, 6, \ldots\}$, un'unione infinita degli eventi disgiunti $\{2\}, \{4\}, \{6\}, \ldots$. La risposta naturale è la somma
$$ \mathbb{P}(E) = \frac14 + \frac{1}{16} + \frac{1}{64} + \cdots = \frac{1/4}{1 - 1/4} = \frac13 . $$
La regola «la probabilità di un'unione disgiunta è la somma», scritta per due insiemi, vale per un numero finito di insiemi, per induzione. Non dice niente su infiniti insiemi. Quindi il modello ha bisogno di un assioma: la regola per una quantità numerabile di eventi disgiunti. È l'assioma dell'additività numerabile, nella @sec:ps-axioms.

## Infiniti lanci

Lancia una moneta equilibrata infinite volte. Un esito è una sequenza infinita di lettere, come $HTTHHTH\ldots$, quindi $\Omega = \{H, T\}^{\mathbb{N}}$. La @fig:ps-coin-tree disegna $\Omega$ come un albero binario infinito: a ogni lancio ogni ramo si divide in due, e un esito è un cammino che scende all'infinito.

::: figure fig:ps-coin-tree {fig=p1-coin-tree-infinite width=0.85}
I primi quattro lanci di una sequenza infinita di lanci di moneta come albero binario. Ogni livello è un lancio, e ogni ramo si divide in $H$ e $T$. Il cammino $TTHT$ è disegnato in colore. Ognuno dei 16 cammini di lunghezza 4 ha probabilità $\frac{1}{16}$, e un cammino infinito è contenuto in cammini di tutte le lunghezze.
:::

Questo $\Omega$ non è numerabile. Lo dimostra l'argomento diagonale con cui si vede che $\mathbb{R}$ non è numerabile (@thm:reals-uncountable). Supponi che $\omega^{(1)}, \omega^{(2)}, \ldots$ sia un elenco di sequenze. Costruisci la sequenza $\eta$ la cui $k$-esima lettera è quella diversa dalla $k$-esima lettera di $\omega^{(k)}$. Allora $\eta$ è diversa da ogni $\omega^{(k)}$ nella posizione $k$, quindi $\eta$ non è nell'elenco.

Qual è la probabilità di un dato esito $\omega$? L'esito $\omega$ appartiene all'evento «i primi $n$ lanci coincidono con $\omega$», che ha probabilità $2^{-n}$. Quindi $\mathbb{P}(\{\omega\}) \le 2^{-n}$ per ogni $n$, e perciò $\mathbb{P}(\{\omega\}) = 0$. Ogni esito ha probabilità 0, eppure un esito si verifica sempre. Quindi la probabilità di un evento non può essere la somma delle probabilità dei suoi esiti. La ricetta finita, che somma pesi, qui fallisce completamente.

## Un dardo su un quadrato

Lancia un dardo sul quadrato unitario $\Omega = [0, 1] \times [0, 1]$, in modo che nessuna regione sia preferita. Un modello uniforme dice che la probabilità di una regione $D$ è la sua area. Nella @fig:ps-dart la regione è un disco di raggio $0.3$, con area $\pi \cdot 0.09 \approx 0.28$. Dei 400 dardi simulati nella figura, 105 vi cadono dentro, una frazione di circa $0.26$.

::: figure fig:ps-dart {fig=p1-dart-board width=0.9}
Un punto uniforme nel quadrato unitario. (a) 400 dardi casuali; la probabilità del disco $D$ è la sua area, circa $0.28$, e la frazione di dardi che cade in $D$ è circa questa. (b) Un singolo punto $\omega$ appartiene a un quadratino di lato $\varepsilon$, quindi la sua probabilità è al più $\varepsilon^2$ per ogni $\varepsilon > 0$, ed è 0.
:::

Anche qui ogni singolo punto ha probabilità 0: un punto $\omega$ appartiene a un quadratino di lato $\varepsilon$, la cui area è $\varepsilon^2$, e $\varepsilon$ può essere piccolo quanto si vuole. Ma l'area di un disco è positiva. La probabilità vive sulle regioni, non sui punti.

## Che cosa insegnano gli esempi

I tre esempi danno tre lezioni.

1. Serve l'additività per una quantità numerabile di eventi disgiunti, non solo per due.
2. Su un $\Omega$ non numerabile, la probabilità di un evento non è una somma sui suoi esiti. Deve essere una funzione definita direttamente sugli insiemi.
3. Una funzione come «area» funziona bene su dischi, rettangoli e sugli insiemi che si costruiscono a partire da questi. La @sec:ps-vitali mostra che una funzione di questo tipo non può funzionare su tutti i sottoinsiemi, nemmeno per la lunghezza su $[0, 1)$.

Quindi il modello assegna probabilità a una famiglia di sottoinsiemi di $\Omega$, e questa famiglia deve essere chiusa rispetto alle operazioni che usiamo: complementari e unioni numerabili. La sezione successiva lo dice in modo preciso.

::: example ex:ps-never-head (La probabilità di nessuna testa)
Nei lanci infiniti, sia $N$ l'evento «nessun lancio dà testa». È contenuto nell'evento «i primi $n$ lanci danno croce», che ha probabilità $2^{-n}$. Quindi $\mathbb{P}(N) \le 2^{-n}$ per ogni $n$, e $\mathbb{P}(N) = 0$. L'evento $N$ non è vuoto: la sequenza $TTT\ldots$ ne fa parte. Quindi un evento di probabilità 0 può, in linea di principio, verificarsi.
:::

::: pitfall pit:ps-zero-impossible (Probabilità 0 non vuol dire impossibile)
In un modello finito con pesi positivi, $\mathbb{P}(A) = 0$ significa $A = \varnothing$. Nel modello del dardo, ogni punto ha probabilità 0, eppure il dardo colpisce sempre un punto. Quindi «probabilità 0» e «impossibile» sono cose diverse quando $\Omega$ è infinito. Allo stesso modo, probabilità 1 non significa «certo»: si dice «quasi certamente».
:::

::: check chk:ps-beyond-finite
1. Con i pesi $2^{-n}$, qual è la probabilità che la prima testa esca dopo il lancio 3?
2. Perché non possiamo definire $\mathbb{P}(A)$ come $\sum_{\omega \in A} \mathbb{P}(\{\omega\})$ nel modello del dardo?
3. Nel modello del dardo, qual è la probabilità che il dardo cada sulla diagonale $\{(x, x) : 0 \le x \le 1\}$? Giustifica la risposta con rettangoli piccoli.
:::
