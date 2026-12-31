---
title: Condizionamento a una variabile discreta
source: content/P1-probability/08-conditional-expectation/01-ce-discrete.md
source_hash: "eb4fd29f"
translator: agent
reviewed_by: ""
---

Lancia una moneta equilibrata quattro volte. Sia $X$ il numero di teste nei primi due lanci e $Y$ il numero di teste in tutti e quattro. Prima del gioco, $Y$ ha le probabilità binomiali $\frac{1}{16}, \frac{4}{16}, \frac{6}{16}, \frac{4}{16}, \frac{1}{16}$ su $0, 1, 2, 3, 4$. Ora un amico osserva i primi due lanci e ti dice che $X = 1$. Che cosa sai adesso su $Y$?

Il valore $Y = 0$ ora è impossibile, e anche $Y = 4$. Una testa c'è già, e gli ultimi due lanci aggiungono 0, 1 o 2 teste con le probabilità $\frac14, \frac12, \frac14$. Quindi, dato $X = 1$, la variabile $Y$ assume i valori 1, 2, 3 con le probabilità $\frac14, \frac12, \frac14$. Possiamo leggere gli stessi numeri dalla funzione di massa congiunta del Capitolo 7. Dei 16 esiti equiprobabili, 8 hanno $X = 1$. Tra questi 8, due hanno $Y = 1$, quattro hanno $Y = 2$ e due hanno $Y = 3$. Ogni probabilità è una probabilità condizionata $\mathbb{P}(Y = y \mid X = 1)$ nel senso della @def:conditional-probability.

La @fig:ce-table mostra il calcolo su tutta la tabella. La riga $X = 1$ contiene le probabilità $\frac{2}{16}, \frac{4}{16}, \frac{2}{16}$, e la loro somma è la marginale $p_X(1) = \frac{8}{16}$. Dividi la riga per la sua somma e ottieni una nuova funzione di massa sui valori di $Y$.

::: figure fig:ce-table (Una funzione di massa condizionata da una tabella) {fig=p1-conditional-table width=1}
Una funzione di massa condizionata da una tabella. (a) La funzione di massa congiunta di $X$ (teste nei primi due di quattro lanci) e $Y$ (teste in tutti e quattro), in unità di $\frac{1}{16}$, con le marginali ai bordi. (b) La riga $X = 1$ divisa per la sua somma $p_X(1) = \frac12$: le probabilità condizionate $\frac14, \frac12, \frac14$, con la media 2.
:::

## La definizione

::: definition def:conditional-pmf (Funzione di massa condizionata)
Siano $X$ e $Y$ variabili aleatorie discrete su uno stesso spazio di probabilità, con funzione di massa congiunta $p_{X,Y}$, e sia $x$ un valore con $p_X(x) > 0$. La **funzione di massa condizionata** di $Y$ dato $X = x$ è la funzione
$$ p_{Y \mid X}(y \mid x) = \mathbb{P}(Y = y \mid X = x) = \frac{p_{X,Y}(x, y)}{p_X(x)} . $$
:::

::: lean def:conditional-pmf
:::

Scriviamo $p_{Y \mid X}(\cdot \mid x)$ quando la consideriamo come funzione di $y$ per un $x$ fissato.

::: proposition prop:ce-conditional-pmf (Una funzione di massa condizionata è una funzione di massa)
Sia $p_X(x) > 0$. Allora $p_{Y \mid X}(y \mid x) \ge 0$ per ogni $y$, e $\sum_y p_{Y \mid X}(y \mid x) = 1$, dove la somma è estesa ai valori di $Y$.
:::

::: proof
Ogni termine è il quoziente tra una probabilità e un numero positivo, quindi è non negativo. Gli eventi $\{X = x, Y = y\}$ per i valori $y$ di $Y$ sono disgiunti, e la loro unione è $\{X = x\}$. Per l'additività numerabile, $\sum_y p_{X,Y}(x, y) = p_X(x)$; questa è la formula della marginale della @def:marginal. Dividi per $p_X(x)$.
:::

::: lean prop:ce-conditional-pmf
:::

La stessa dimostrazione mostra di più. Per il @thm:conditional-is-probability, $A \mapsto \mathbb{P}(A \mid X = x)$ è una misura di probabilità, e $p_{Y \mid X}(\cdot \mid x)$ è la funzione di massa di $Y$ rispetto a questa misura. Quindi ogni regola dei Capitoli 3 e 4 vale per la distribuzione condizionata, con $\mathbb{P}(\cdot \mid X = x)$ al posto di $\mathbb{P}$.

La definizione dà tre formule. Sono le regole del Capitolo 2 per la partizione di $\Omega$ negli eventi $\{X = x\}$. La prima è la regola del prodotto:
$$ p_{X,Y}(x, y) = p_X(x) \, p_{Y \mid X}(y \mid x) . $$
La seconda è la formula della probabilità totale (@thm:total-probability):
$$ p_Y(y) = \sum_x p_{Y \mid X}(y \mid x) \, p_X(x) . $$
La terza è la formula di Bayes (@thm:bayes), che trasforma la legge condizionata di $Y$ dato $X$ nella legge condizionata di $X$ dato $Y$:
$$ p_{X \mid Y}(x \mid y) = \frac{p_{Y \mid X}(y \mid x) \, p_X(x)}{\sum_{x'} p_{Y \mid X}(y \mid x') \, p_X(x')} \quad \text{quando } p_Y(y) > 0 . $$
In molti modelli conosciamo prima la legge condizionata e la legge di $X$, e la legge congiunta deriva dalla regola del prodotto.

::: example ex:ce-pmf-examples (Funzioni di massa condizionate)
1. Nei quattro lanci, la colonna $Y = 2$ della @fig:ce-table contiene $\frac{1}{16}, \frac{4}{16}, \frac{1}{16}$ per $X = 0, 1, 2$, con somma $\frac{6}{16}$. Quindi dato $Y = 2$, la variabile $X$ assume i valori 0, 1, 2 con le probabilità $\frac16, \frac23, \frac16$. Due teste in quattro lanci cadono più spesso una in ogni metà.
2. Lancia due dadi equilibrati, e sia $X$ il primo dado e $S$ la somma. Dato $S = 4$, restano gli esiti $(1, 3)$, $(2, 2)$ e $(3, 1)$, ognuno con probabilità $\frac{1}{36}$. Quindi $p_{X \mid S}(x \mid 4) = \frac13$ per $x = 1, 2, 3$, e 0 altrimenti.
3. Siano $X$ e $Y$ indipendenti (@def:independent-random-variables). Allora $p_{X,Y}(x, y) = p_X(x) \, p_Y(y)$, quindi $p_{Y \mid X}(y \mid x) = p_Y(y)$: una notizia su $X$ non cambia la legge di $Y$.
:::

Un controesempio mostra il limite della definizione. Sia $X$ il numero di un dado equilibrato. Allora $p_{Y \mid X}(\cdot \mid 7)$ non ha significato: l'evento $\{X = 7\}$ ha probabilità 0, e una divisione per 0 non è definita. Per una $X$ discreta questo non è un problema, perché valori del genere non si verificano mai. La Sezione 2 mostra che il problema è serio quando $X$ ha una densità.

## Il valore atteso condizionato a un valore

Una volta che abbiamo una legge condizionata, possiamo calcolare la sua media. Nei quattro lanci, la legge condizionata di $Y$ dato $X = 1$ ha media $1 \cdot \frac14 + 2 \cdot \frac12 + 3 \cdot \frac14 = 2$. Allo stesso modo, la media dato $X = 0$ è 1 e la media dato $X = 2$ è 3.

::: definition def:conditional-expectation-value (Valore atteso condizionato a un valore)
Siano $X$ e $Y$ discrete, e sia $p_X(x) > 0$. Se $\sum_y |y| \, p_{Y \mid X}(y \mid x) < \infty$, il valore atteso condizionato di $Y$ dato $X = x$ è il numero
$$ \mathbb{E}[Y \mid X = x] = \sum_y y \, p_{Y \mid X}(y \mid x) . $$
:::

::: lean def:conditional-expectation-value
:::

È il valore atteso della @def:expectation-discrete rispetto alla probabilità $\mathbb{P}(\cdot \mid X = x)$. Quindi è lineare in $Y$, e vale la legge dello statistico inconsapevole: $\mathbb{E}[h(Y) \mid X = x] = \sum_y h(y) \, p_{Y \mid X}(y \mid x)$ quando questa serie converge assolutamente. Se $Y$ ha un valore atteso, allora ogni $\mathbb{E}[Y \mid X = x]$ esiste, perché $|y| \, p_{Y \mid X}(y \mid x) \le |y| \, p_Y(y) / p_X(x)$.

Per ogni valore $x$ con $p_X(x) > 0$ si ottiene un numero, quindi il risultato è una funzione di $x$:
$$ g(x) = \mathbb{E}[Y \mid X = x] . $$
Gli statistici chiamano $g$ la [funzione di regressione]{.idx} di $Y$ su $X$, in onore di Francis Galton, che nel 1886 tracciò l'altezza media dei figli rispetto all'altezza dei loro padri [@galton1886]. Nei quattro lanci, $g(x) = x + 1$: tieni le teste che hai visto e ne aspetti in media ancora una dai due lanci che non hai visto. La funzione nella direzione opposta è $\mathbb{E}[X \mid Y = y] = \frac{y}{2}$, che non è l'inversa di $g$.

::: example ex:ce-dice-max (Il massimo di due dadi dato il primo)
Lancia due dadi equilibrati, sia $X$ il primo e $M$ il maggiore dei due. Dato $X = x$, il secondo dado è minore di $x$ con probabilità $\frac{x - 1}{6}$, e allora $M = x$; è uguale a $x$ con probabilità $\frac16$; e vale $y$, per ogni $y > x$, con probabilità $\frac16$. Quindi
$$ \mathbb{E}[M \mid X = x] = x \cdot \frac{x}{6} + \sum_{y=x+1}^{6} \frac{y}{6} = \frac{x^2}{6} + \frac{42 - x(x + 1)}{12} = \frac{x^2 - x + 42}{12} . $$
Questo dà $\frac{42}{12} = 3.5$ per $x = 1$, come deve essere: in tal caso $M$ è il secondo dado. Per $x = 6$ dà $6$.
:::

## Un esempio svolto: analisi del primo passo

Molti valori attesi sono più facili da trovare condizionando al primo passo di un esperimento casuale. Lancia una moneta equilibrata fino alla prima testa, e sia $T$ il numero di lanci. Sia $X$ il risultato del primo lancio. Dato $X = \text{testa}$, $T = 1$. Dato $X = \text{croce}$, il gioco ricomincia dopo un lancio a vuoto, quindi $T$ ha la legge di $1 + T'$, dove $T'$ è una nuova copia di $T$. Con $m = \mathbb{E}[T]$ questo dà
$$ \mathbb{E}[T \mid X = \text{testa}] = 1, \qquad \mathbb{E}[T \mid X = \text{croce}] = 1 + m . $$
La Sezione 3 dimostra che $\mathbb{E}[T]$ è la media di questi due numeri con pesi $\mathbb{P}(X = \text{testa}) = \mathbb{P}(X = \text{croce}) = \frac12$. Quindi $m = \frac12 \cdot 1 + \frac12 (1 + m)$, e $m = 2$. Il metodo non richiede serie, e funziona dove le serie sono difficili, come nell'@exr:ce-two-heads. C'è però una condizione nascosta: l'equazione $m = 1 + \frac{m}{2}$ dà $m$ solo quando $m < \infty$. Qui $T$ ha la coda $\mathbb{P}(T > n) = 2^{-n}$, quindi $m$ è finito per la @prop:tail-formula.

::: pitfall pit:ce-row-not-column (Dividi per la marginale giusta)
Per condizionare a $X = x$, dividi la riga di $x$ per la somma di riga $p_X(x)$, non per $p_Y(y)$ e non per la somma di tutta la tabella. Un controllo rapido: i numeri che ottieni devono avere somma 1 lungo la riga. E $p_{Y \mid X}(y \mid x)$ è una funzione di $y$ per ogni $x$ fissato; come funzione di $x$ per un $y$ fissato non c'è nessun motivo per cui la somma sia 1.
:::

::: check chk:ce-discrete
1. Nei quattro lanci di questa sezione, trova la legge condizionata di $Y$ dato $X = 0$ e di $X$ dato $Y = 3$.
2. Due dadi mostrano $X$ e $X'$, e $S = X + X'$. Trova $p_{X \mid S}(\cdot \mid 7)$ e $\mathbb{E}[X \mid S = 7]$.
3. È $\sum_x p_{Y \mid X}(y \mid x)$ uguale a 1? Verificalo sulla @fig:ce-table.
:::
