---
title: "Quale potenza dà 10?"
source: content/S18-exponentials-and-logarithms/07-logarithms/01-logd-question.md
source_hash: "2b2838a3"
translator: agent
reviewed_by: ""
---

Cerchiamo il numero $x$ tale che $2^x = 10$. Esiste un numero così? Esiste uno solo? E come si trovano le sue cifre decimali? In questa sezione rispondiamo a queste tre domande, per ogni base positiva diversa da 1, con gli strumenti dei Capitoli 3 e 4.

## Una ricerca con le cifre decimali

Poiché $2^3 = 8 < 10 < 16 = 2^4$, la regola d'ordine (@prop:rexp-order-real) dice che l'esponente sta tra 3 e 4. Ora proviamo gli esponenti $3.1$, $3.2$, e così via, con una calcolatrice. Si ottiene $2^{3.3} \approx 9.85 < 10$ e $2^{3.4} \approx 10.56 > 10$, quindi l'esponente sta tra $3.3$ e $3.4$. Un'altra cifra decimale: $2^{3.32} \approx 9.987 < 10$ e $2^{3.33} \approx 10.056 > 10$. La tabella mostra i primi passi.

| esponenti | potenza inferiore | potenza superiore |
|---|---|---|
| 3 e 4 | 8 | 16 |
| 3.3 e 3.4 | 9.849 | 10.556 |
| 3.32 e 3.33 | 9.987 | 10.056 |
| 3.321 e 3.322 | 9.9936 | 10.0005 |
| 3.3219 e 3.3220 | 9.99981 | 10.00050 |

Ogni riga fissa un'altra cifra decimale dell'esponente: $x = 3.3219\ldots$ È la morsa del Capitolo 3, usata al contrario. Lì conoscevamo l'esponente e catturavamo la potenza. Qui conosciamo la potenza e catturiamo l'esponente. La @fig:logd-search mostra i primi tre passi.

::: figure fig:logd-search {fig=s18-logd-search width=1}
La ricerca dell'esponente $x$ tale che $2^x = 10$. (a) Nel grafico di $y = 2^x$, la retta $y = 10$ interseca la curva tra $x = 3$ e $x = 4$. (b) Gli intervalli di esponenti $[3, 4]$, $[3.3, 3.4]$ e $[3.32, 3.33]$, ciascuno contenuto nel precedente.
:::

## Esattamente una soluzione

La ricerca vale per ogni base $b > 1$ e ogni numero $y > 0$. Il Capitolo 4 ha trasformato una ricerca di questo tipo in una dimostrazione. Lì l'intervallo di esponenti veniva dimezzato a ogni passo, e qui viene diviso in dieci parti, ma il ragionamento è lo stesso.

::: theorem thm:logd-exists (Un esponente per ogni numero positivo)
Sia $b > 0$ con $b \ne 1$. Se $y > 0$, esiste esattamente un numero reale $x$ tale che $b^x = y$. Se $y \le 0$, non esiste alcun numero reale $x$ tale che $b^x = y$.
:::

::: proof
Per $y > 0$, questo è il @thm:expf-range. La sua dimostrazione cattura l'esponente in intervalli uno dentro l'altro, e la completezza dei numeri reali (@rem:rexp-complete) dà un numero che sta in tutti. Per $y \le 0$, ogni potenza $b^x$ con $b > 0$ è positiva (@thm:expf-shape per $b > 1$, e @def:rexp-small-base per $0 < b < 1$). Quindi nessuna potenza è uguale a $y$.
:::

Sul grafico, il teorema dice che ogni retta orizzontale sopra l'asse $x$ interseca la curva $y = b^x$ esattamente una volta, e una retta sull'asse o sotto di esso non interseca mai la curva (@fig:expf-hline). La base 1 è esclusa, perché $1^x = 1$ per ogni $x$. L'equazione $1^x = 1$ ha ogni numero reale come soluzione, e $1^x = 2$ non ne ha nessuna.

## Ogni passo è un confronto tra numeri interi

Una calcolatrice dà $2^{3.3} \approx 9.85$. Possiamo verificare che $2^{3.3} < 10$ senza calcolatrice? L'esponente $3.3$ è la frazione $\frac{33}{10}$, e un esponente frazionario si può eliminare con una potenza.

::: proposition prop:logd-compare (Confronto con potenze a esponente intero)
Siano $b > 0$ e $y > 0$, e siano $p$ e $q$ interi con $q \ge 1$. Allora $b^{p/q} < y$ se e solo se $b^p < y^q$. Lo stesso vale con $>$ o $=$ al posto di $<$.
:::

::: proof
Per numeri positivi $u$ e $v$, la regola «$u < v$ implica $u^q < v^q$» segue moltiplicando la disuguaglianza $u < v$ per sé stessa $q$ volte. Vale anche il viceversa: se $u \ge v$, allora $u^q \ge v^q$. Quindi $u < v$ se e solo se $u^q < v^q$, e allo stesso modo per $>$ e $=$. Applichiamo questo fatto a $u = b^{p/q}$ e $v = y$. Per la proprietà della potenza di potenza (@thm:rexp-laws), $u^q = b^{(p/q) \cdot q} = b^p$.
:::

::: example ex:logd-compare
(a) È vero che $2^{3.3} < 10$? Per la @prop:logd-compare con $p = 33$ e $q = 10$, ciò vale se e solo se $2^{33} < 10^{10}$. Poiché $2^{33} = 8\,589\,934\,592 < 10\,000\,000\,000$, la risposta è sì.

(b) È vero che $2^{3.4} > 10$? Qui $3.4 = \frac{17}{5}$, quindi confrontiamo $2^{17} = 131\,072$ con $10^5 = 100\,000$. La potenza di 2 è maggiore, quindi $2^{3.4} > 10$.

Quindi la soluzione di $2^x = 10$ sta tra $3.3$ e $3.4$, senza calcolatrice.
:::

::: example ex:logd-whole
Trova l'esponente $x$ in ogni caso.

(a) $3^x = 81$. Poiché $3^4 = 81$, la soluzione è $x = 4$, e per il @thm:logd-exists è l'unica.

(b) $5^x = \frac{1}{25}$. Poiché $5^{-2} = \frac{1}{25}$, $x = -2$.

(c) $8^x = 2$. Poiché $8^{1/3} = 2$, $x = \frac{1}{3}$.

(d) $2^x = -4$. Non esiste soluzione, perché ogni potenza di 2 è positiva.
:::

::: pitfall pit:logd-negative-power
Uno studente scrive: «$2^x = -4$, quindi $x = -2$». Ma $2^{-2} = \frac{1}{4}$, un numero positivo. Un esponente negativo dà una potenza positiva piccola, mai una negativa. Controlla ogni risposta sostituendola nell'equazione.
:::

::: check chk:logd-question
1. Tra quali due numeri interi sta la soluzione di $3^x = 50$? Spiega perché.
2. Risolvi $4^x = 64$, $10^x = 0.01$ e $9^x = 3$.
3. Usa una calcolatrice per trovare la soluzione di $2^x = 5$ con una cifra decimale.
4. Perché l'equazione $\left(\frac{1}{3}\right)^x = 0$ non ha soluzione?
:::
