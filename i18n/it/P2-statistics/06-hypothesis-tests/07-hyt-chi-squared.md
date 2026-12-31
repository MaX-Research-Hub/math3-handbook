---
title: Test chi-quadrato
source: content/P2-statistics/06-hypothesis-tests/07-hyt-chi-squared.md
source_hash: "f97f0a29"
translator: agent
reviewed_by: ""
---

P1 ha usato la [[chi-squared-statistic|statistica chi-quadrato]] di una tabella di conteggi (@def:sim-chi-squared) per verificare una simulazione, e ha enunciato la legge limite di Pearson senza dimostrazione. Questa sezione la ricava dal teorema di Wilks, poi tratta i parametri stimati e le tabelle con due fattori.

Siano $n$ valori che cadono in $k$ celle, in modo indipendente, con probabilità $p_1, \ldots, p_k$, e sia $O_i$ il conteggio della cella $i$. Il vettore dei conteggi ha legge multinomiale e la sua log-verosimiglianza è $\sum_i O_i \ln p_i$ a meno di una costante. Lo stimatore di massima verosimiglianza senza vincoli è $\hat p_i = \frac{O_i}{n}$.

## Una legge fissata

Per testare $H_0 : p = p^0$ per un dato vettore $p^0$, poni $E_i = n p_i^0$. La statistica di Pearson è $X^2 = \sum_i \frac{(O_i - E_i)^2}{E_i}$. La statistica del rapporto di verosimiglianza è
$$ G = -2 \ln \Lambda_n = 2 \sum_{i=1}^k O_i \ln \frac{O_i}{E_i} , $$
con $0 \ln 0 = 0$.

::: proposition prop:hyt-pearson-lr (La statistica di Pearson approssima il rapporto di verosimiglianza) {lean="none: needs the limit law of the multinomial counts in several dimensions and the second order expansion of the logarithm; the proof is long"}
Sia $p_i^0 > 0$ per ogni $i$. Sotto $H_0$, $G - X^2 \to 0$ in probabilità, e sia $G$ sia $X^2$ convergono in legge a $\chi^2(k-1)$.
:::

::: proof
Scrivi $O_i = E_i + \Delta_i$. Allora $\sum_i \Delta_i = 0$, e $\frac{\Delta_i}{\sqrt n}$ converge in legge per il teorema del limite centrale (@thm:clt), quindi $\frac{\Delta_i}{E_i} \to 0$ in probabilità. Per $|u| \le \frac12$, il teorema di Taylor dà $(1 + u) \ln(1 + u) = u + \frac{u^2}{2} + \rho(u)$ con $|\rho(u)| \le |u|^3$. Ponendo $u_i = \frac{\Delta_i}{E_i}$, sull'evento in cui $|u_i| \le \frac12$ per ogni $i$,
$$ G = 2 \sum_i E_i (1 + u_i) \ln(1 + u_i) = 2 \sum_i \Delta_i + \sum_i \frac{\Delta_i^2}{E_i} + 2 \sum_i E_i \rho(u_i) = X^2 + 2 \sum_i E_i \rho(u_i) . $$
Il valore assoluto dell'ultimo termine è al più $2 \sum_i \frac{|\Delta_i|^3}{E_i^2}$, che è dell'ordine di $\frac{n^{3/2}}{n^2}$ e tende a 0 in probabilità. L'evento ha probabilità che tende a 1, quindi $G - X^2 \to 0$ in probabilità.

Il modello è il simplesso aperto dei vettori $p$ a componenti positive e somma 1, di dimensione $k - 1$, e $H_0$ fissa tutte le $k - 1$ coordinate libere. La parte 2 del @thm:hyt-wilks dà $G \to \chi^2(k-1)$ in legge, e il teorema di Slutsky dà lo stesso limite per $X^2 = G - (G - X^2)$.
:::

Il test che rifiuta quando $X^2 > \chi^2_{k-1, \alpha}$ è il **test di adattamento** di Pearson. Karl Pearson lo pubblicò nel 1900, con la statistica e la probabilità di un valore almeno grande così, che chiamò «valore di P» [@pearson1900; @miller2026p].

## Parametri stimati

Quasi tutti i modelli sono famiglie, non leggi singole. Un dado può essere equilibrato; i conteggi dei calci di cavallo possono avere legge di Poisson con media ignota. Allora $H_0$ dice che $p = p(\theta)$ per qualche $\theta$ in un aperto di $\mathbb R^d$, con $d < k - 1$.

::: proposition prop:hyt-pearson-df (Gradi di libertà con parametri stimati) {lean="none: the regularity conditions are not listed in the statement; Mathlib has no limit law of the maximum likelihood estimate of a multinomial model"}
Sia $\hat\theta$ lo stimatore di massima verosimiglianza di $\theta$ a partire dai conteggi $O_1, \ldots, O_k$, e sia $E_i = n p_i(\hat\theta)$. Sotto $H_0$ e condizioni di regolarità, $X^2 = \sum_i \frac{(O_i - E_i)^2}{E_i}$ converge in legge a $\chi^2(k-1-d)$.
:::

::: proof
La statistica del rapporto di verosimiglianza per $H_0$ è $G = 2 \sum_i O_i \ln \frac{O_i}{E_i}$, con gli $E_i$ dell'enunciato. L'insieme dei $p(\theta)$ ha dimensione $d$ dentro il simplesso di dimensione $k - 1$, quindi la parte 2 del @thm:hyt-wilks dà $G \to \chi^2(k-1-d)$. Il ragionamento di Taylor della @prop:hyt-pearson-lr si applica con questi $E_i$, perché $\hat\theta$ è consistente e $O_i - E_i$ è di nuovo dell'ordine di $\sqrt n$. Quindi $G - X^2 \to 0$ in probabilità.
:::

Ogni parametro stimato elimina un grado di libertà: l'adattamento spinge gli $E_i$ verso gli $O_i$, e $X^2$ si riduce. Fisher introdusse i gradi di libertà in statistica nel 1922, in un articolo sul test chi-quadrato per le tabelle di contingenza [@fisher1922b; @miller2026d].

::: example ex:hyt-horse-fit (I calci di cavallo)
I 200 anni-corpo di Bortkiewicz (@ex:desc-horse-kicks) hanno i conteggi 109, 65, 22, 3 e 1 per 0, 1, 2, 3 e 4 morti. Raggruppa 3 e 4 in una cella «3 o più», con conteggio 4, così che nessun conteggio atteso sia troppo piccolo. La media di Poisson stimata dai dati è $\hat\lambda = 0.61$ (@ex:cint-horse-kicks). I conteggi attesi $200\,e^{-0.61} \frac{0.61^j}{j!}$ e il resto sono

| morti | 0 | 1 | 2 | 3 o più |
|---|---|---|---|---|
| osservati | 109 | 65 | 22 | 4 |
| attesi | 108.67 | 66.29 | 20.22 | 4.82 |

Quindi $X^2 = 0.324$, con $4 - 1 - 1 = 2$ gradi di libertà, e il valore p è $P(\chi^2(2) > 0.324) = 0.851$. La statistica del rapporto di verosimiglianza è $G = 0.328$. La legge di Poisson si adatta bene ai dati. A rigore, $\hat\lambda$ dovrebbe essere ricavato dai quattro conteggi raggruppati; la media dei dati grezzi è poco diversa.
:::

La funzione `PearsonFit` di `examples/P2/hypothesis` prende i conteggi, le probabilità delle celle e il numero $d$ di parametri stimati, e restituisce $X^2$, $k - 1 - d$ e il valore p.

## Indipendenza in una tabella

Un campione di $n$ unità è classificato secondo due fattori, con $r$ e $c$ livelli. Il conteggio $O_{ij}$ è il numero di unità con livello $i$ del primo fattore e livello $j$ del secondo. Siano $R_i$ e $C_j$ i totali di riga e di colonna. L'ipotesi nulla è che i due fattori siano indipendenti: $p_{ij} = a_i b_j$ per certe probabilità di riga $a_i$ e certe probabilità di colonna $b_j$.

::: proposition prop:hyt-independence-test (Il test d'indipendenza) {lean="none: rests on prop:hyt-pearson-df"}
Sotto indipendenza, con $a_i, b_j > 0$ per ogni $i$ e $j$, la statistica
$$ X^2 = \sum_{i=1}^r \sum_{j=1}^c \frac{(O_{ij} - E_{ij})^2}{E_{ij}} , \qquad E_{ij} = \frac{R_i C_j}{n} , $$
converge in legge a $\chi^2((r-1)(c-1))$.
:::

::: proof
La tabella ha $k = rc$ celle. Sotto $H_0$, la log-verosimiglianza è $\sum_i R_i \ln a_i + \sum_j C_j \ln b_j$, che le stime $\hat a_i = \frac{R_i}{n}$ e $\hat b_j = \frac{C_j}{n}$ massimizzano, quindi $E_{ij} = n \hat a_i \hat b_j = \frac{R_i C_j}{n}$. L'ipotesi nulla ha $d = (r - 1) + (c - 1)$ parametri liberi, e la @prop:hyt-pearson-df dà i gradi di libertà $rc - 1 - (r - 1) - (c - 1) = (r - 1)(c - 1)$.
:::

Il test che rifiuta quando $X^2 > \chi^2_{(r-1)(c-1), \alpha}$ è il **test chi-quadrato d'indipendenza**. La funzione `Independence` lo calcola a partire da una tabella di conteggi.

::: example ex:hyt-study-places (Dove studiano gli studenti)
Minh chiede a 100 studenti che vivono in campus e 100 che vivono a casa dove studiano più spesso: in biblioteca, a casa o in un caffè. I conteggi qui sono simulati con un seme fisso a partire da due insiemi di probabilità diversi.

| | biblioteca | casa | caffè | totale |
|---|---|---|---|---|
| campus | 44 | 35 | 21 | 100 |
| casa | 28 | 36 | 36 | 100 |
| totale | 72 | 71 | 57 | 200 |

I conteggi attesi sono 36, 35.5 e 28.5 in ogni riga. I sei termini di $X^2$ sono 1.778, 0.007 e 1.974 in ogni riga, quindi $X^2 = 7.517$, con $(2 - 1)(3 - 1) = 2$ gradi di libertà. Il valore p è $P(\chi^2(2) > 7.517) = 0.0233$, e i dati rifiutano l'indipendenza al 5%. I termini mostrano dove la tabella si discosta dall'indipendenza: gli studenti in campus usano più la biblioteca e meno i caffè (@fig:hyt-table).
:::

::: figure fig:hyt-table {fig=p2-hyt-table width=1}
Grafici a mosaico della tabella di Minh. Ogni colonna ha la larghezza del proprio totale: biblioteca 72, casa 71, caffè 57. La parte inferiore colorata è la quota di studenti che vivono in campus. A sinistra: sotto indipendenza, ogni quota è 0.5. A destra: le quote osservate 0.61, 0.49 e 0.37 decrescono da sinistra a destra.
:::

::: pitfall pit:hyt-small-counts (Conteggi attesi piccoli)
La legge chi-quadrato è un limite, e può essere approssimata male quando alcuni $E_i$ sono piccoli. Una regola comune richiede che ogni $E_i \ge 5$, come disse P1. Quando la regola non è soddisfatta, raggruppa le celle rare, come per i calci di cavallo, oppure calcola il valore p per simulazione dalla legge nulla, come in P1, Capitolo 13. Non eliminare le celle rare: ciò cambierebbe l'ipotesi.
:::

::: check chk:hyt-chi-squared
1. Un modello per una tabella di 6 celle ha 2 parametri stimati dai conteggi. Quanti gradi di libertà ha il test di Pearson?
2. Dimostra che i totali di riga degli $E_{ij}$ sono uguali ai totali di riga $R_i$ della tabella.
3. In una tabella 2 per 2, dimostra che tutti e quattro gli $O_{ij} - E_{ij}$ hanno lo stesso valore assoluto.
:::
