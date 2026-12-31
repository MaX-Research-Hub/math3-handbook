---
title: Il valore atteso di una variabile aleatoria discreta
source: content/P1-probability/04-expectation/01-exp-discrete.md
source_hash: "2b7b6854"
translator: agent
reviewed_by: ""
---

Lancia una moneta equilibrata fino a ottenere la prima testa, e sia $N$ il numero di lanci. Allora $\mathbb{P}(N = n) = 2^{-n}$ per $n = 1, 2, 3, \ldots$ Di quanti lanci hai bisogno in media? Il dado dell'introduzione aveva sei valori, e abbiamo preso la media ponderata $\sum x \, p(x)$. Qui la stessa ricetta dà una serie,
$$ 1 \cdot \tfrac12 + 2 \cdot \tfrac14 + 3 \cdot \tfrac18 + 4 \cdot \tfrac{1}{16} + \cdots , $$
e dobbiamo chiederci se converge e se la sua somma dipende dall'ordine dei termini.

## La definizione

Sia $X$ una variabile aleatoria discreta con funzione di massa $p_X$ (@def:pmf). Quindi $X$ assume i suoi valori in un insieme numerabile $S$, e $p_X(x) = \mathbb{P}(X = x)$ per $x \in S$. In generale i valori in $S$ non hanno un ordine naturale: $S$ potrebbe essere l'insieme dei numeri interi, oppure quello dei numeri razionali. Chiediamo quindi una somma che non dipenda dall'ordine, e per la @prop:ser-rearrange-absolute la convergenza assoluta garantisce una somma così.

::: definition def:expectation-discrete (Valore atteso di una variabile aleatoria discreta)
Sia $X$ una variabile aleatoria discreta con valori in un insieme numerabile $S$ e funzione di massa $p_X$. Se
$$ \sum_{x \in S} |x| \, p_X(x) < \infty , $$
allora $X$ ha un **valore atteso**, detto anche media, ed è il numero
$$ \mathbb{E}[X] = \sum_{x \in S} x \, p_X(x) . $$
Se la somma di $|x| \, p_X(x)$ è infinita, allora $X$ non ha valore atteso.
:::

::: lean def:expectation-discrete
:::

Quando $S$ è finito, la condizione è soddisfatta e $\mathbb{E}[X]$ è una media ponderata finita, come per il dado. Quando $S$ è infinito, elencane gli elementi come $x_1, x_2, \ldots$ La condizione afferma che la serie $\sum_k x_k \, p_X(x_k)$ converge assolutamente. Allora ogni enumerazione dà la stessa somma, per la @prop:ser-rearrange-absolute, e $\mathbb{E}[X]$ è ben definito.

Per una variabile aleatoria $X \ge 0$ i termini sono non negativi, e la somma $\sum_x x \, p_X(x)$ ha sempre un valore in $[0, \infty]$. Scrivi allora $\mathbb{E}[X] = \infty$ quando la somma diverge. Questo è un modo comodo di parlare, ma una $X$ così non ha valore atteso nel senso della @def:expectation-discrete.

## Esempi

::: example ex:exp-discrete-examples (Valori attesi di variabili aleatorie discrete)
1. Un dado equilibrato: $\mathbb{E}[X] = \frac16 (1 + 2 + \cdots + 6) = \frac{21}{6} = 3.5$.
2. Una costante: se $X = c$ per ogni esito, allora $\mathbb{E}[X] = c \cdot 1 = c$.
3. Un'indicatrice: per un evento $A$, sia $\mathbf{1}_A$ uguale a 1 su $A$ e a 0 fuori da $A$. Allora $\mathbb{E}[\mathbf{1}_A] = 0 \cdot \mathbb{P}(A^c) + 1 \cdot \mathbb{P}(A) = \mathbb{P}(A)$. Una moneta con probabilità di testa $p$, che vale 1 quando esce testa, ha media $p$.
4. La prima testa: $\mathbb{E}[N] = \sum_{n \ge 1} n \, 2^{-n}$. I termini sono non negativi, e il criterio del rapporto (@thm:ratio-test) mostra che la serie converge. Ne troviamo la somma più avanti.
:::

Per sommare la serie della prima testa, prendi una moneta con probabilità di testa $q \in (0, 1]$, in modo che $\mathbb{P}(N = n) = (1 - q)^{n - 1} q$. Poni $r = 1 - q$. Per $0 \le r < 1$ la serie geometrica $\sum_{n \ge 0} r^n = \frac{1}{1 - r}$ converge assolutamente, quindi il suo prodotto di Cauchy con se stesso converge a $\frac{1}{(1 - r)^2}$ (@thm:cauchy-product). Il termine numero $n$ del prodotto è $\sum_{k=0}^{n} r^k r^{n-k} = (n + 1) r^n$. Quindi
$$ \sum_{n=1}^{\infty} n r^{n-1} = \sum_{n=0}^{\infty} (n + 1) r^n = \frac{1}{(1 - r)^2} , \qquad \mathbb{E}[N] = q \sum_{n=1}^{\infty} n (1 - q)^{n-1} = \frac{q}{q^2} = \frac{1}{q} . $$
Con una moneta equilibrata servono in media 2 lanci, e con un dado servono in media 6 lanci per ottenere il primo sei. La @sec:exp-tail dà una seconda dimostrazione, senza il prodotto di Cauchy.

## Controesempi

Una variabile aleatoria può avere probabilità la cui somma è 1 e non avere lo stesso un valore atteso. Le probabilità devono tendere a 0, ma possono tendere a 0 troppo lentamente perché la somma ponderata converga.

::: example ex:exp-no-mean-discrete (Nessun valore atteso)
1. Sia $\mathbb{P}(X = n) = \frac{1}{n(n + 1)}$ per $n = 1, 2, 3, \ldots$ La somma di questi numeri è 1, perché è una somma telescopica. Però
$$ \sum_{n=1}^{\infty} n \cdot \frac{1}{n(n + 1)} = \sum_{n=1}^{\infty} \frac{1}{n + 1} = \infty $$
per la @prop:harmonic-diverges. Quindi $\mathbb{E}[X] = \infty$.
2. Sia $Y = (-1)^n n$ quando $X = n$, con $X$ come nella parte 1. La serie $\sum_n (-1)^n n \cdot \frac{1}{n(n+1)} = \sum_n \frac{(-1)^n}{n + 1}$ converge per il criterio delle serie alternate, ma non assolutamente. Per il @thm:riemann-rearrangement, un nuovo ordine dei valori può dare qualsiasi somma. Quindi nessuna somma è quella giusta, e $Y$ non ha valore atteso.
:::

## Valore atteso come somma sugli esiti

Su uno spazio di probabilità discreto (@def:discrete-probability-space) possiamo anche sommare sugli esiti. Questa forma è utile quando $X$ è una funzione complicata dell'esito.

::: proposition prop:exp-outcome-sum (Somma sugli esiti)
Sia $(\Omega, \mathcal{P}(\Omega), \mathbb{P})$ uno spazio di probabilità discreto con i pesi $p$, e sia $X : \Omega \to \mathbb{R}$. Allora $X$ ha un valore atteso esattamente quando $\sum_{\omega \in \Omega} |X(\omega)| \, p(\omega) < \infty$, e in tal caso
$$ \mathbb{E}[X] = \sum_{\omega \in \Omega} X(\omega) \, p(\omega) . $$
:::

::: proof
I valori di $X$ formano un insieme numerabile $S$, e gli eventi $\{X = x\}$ per $x \in S$ scompongono $\Omega$ in parti disgiunte. Una somma di termini non negativi su un insieme numerabile non cambia quando raggruppiamo i termini, perché tutti e due i membri sono l'estremo superiore delle stesse somme finite, come nella @sec:ps-discrete. Quindi
$$ \sum_{\omega \in \Omega} |X(\omega)| \, p(\omega) = \sum_{x \in S} \sum_{\omega : X(\omega) = x} |x| \, p(\omega) = \sum_{x \in S} |x| \, p_X(x) . $$
Questo dimostra la prima affermazione. Quando la somma è finita, lo stesso raggruppamento funziona separatamente per i valori positivi e per i valori negativi di $X$, poiché tutte e due le somme sono finite. Sottrai i due risultati.
:::

::: lean prop:exp-outcome-sum
:::

::: example ex:exp-two-dice (Un esempio svolto: il maggiore di due dadi)
Lancia due dadi equilibrati, e sia $M$ il maggiore dei due numeri. Calcola $\mathbb{E}[M]$.

Prima sommiamo sui valori. $M \le m$ significa che tutti e due i dadi mostrano al più $m$, quindi $\mathbb{P}(M \le m) = \frac{m^2}{36}$. Quindi $\mathbb{P}(M = m) = \frac{m^2 - (m-1)^2}{36} = \frac{2m - 1}{36}$, e
$$ \mathbb{E}[M] = \frac{1}{36} \sum_{m=1}^{6} m (2m - 1) = \frac{1 + 6 + 15 + 28 + 45 + 66}{36} = \frac{161}{36} \approx 4.47 . $$
Per la @prop:exp-outcome-sum possiamo anche sommare $\max(a, b)$ sulle 36 coppie $(a, b)$ e dividere per 36. La riga $a = 6$ dà $6 \cdot 6 = 36$, la riga $a = 5$ dà $5 \cdot 5 + 6 = 31$, e così via. Il totale è $36 + 31 + 27 + 24 + 22 + 21 = 161$, come prima.
:::

::: pitfall pit:exp-not-a-value (La media non è per forza un valore)
La media di un dado è 3.5, e nessuna faccia del dado mostra 3.5. La media non è nemmeno il valore più probabile: il maggiore di due dadi ha media 4.47, e il suo valore più probabile è 6. La media è un punto di equilibrio, come nella @fig:exp-balance. Un valore lontano con una probabilità piccola può spostarla di molto.
:::

::: check chk:exp-discrete
1. Una variabile aleatoria assume i valori $-1$, $0$, $2$ con le probabilità $0.3$, $0.5$, $0.2$. Calcola il suo valore atteso.
2. In una lotteria un biglietto costa 2 euro. Vince 1000 euro con probabilità $0.001$ e niente negli altri casi. Calcola il guadagno atteso di un biglietto.
3. Sia $\mathbb{P}(X = n) = \frac{6}{\pi^2 n^2}$ per $n = 1, 2, \ldots$ $X$ ha un valore atteso?
:::
