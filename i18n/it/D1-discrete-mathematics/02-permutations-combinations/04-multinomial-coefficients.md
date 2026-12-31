---
title: Coefficienti multinomiali
source: content/D1-discrete-mathematics/02-permutations-combinations/04-multinomial-coefficients.md
source_hash: "3c4dac02"
translator: agent
reviewed_by: ""
---

La parola MATHS ha 120 anagrammi, uno per ogni permutazione delle sue 5 lettere diverse. La parola BOOK ne ha meno di $4! = 24$, poiché scambiare le due lettere O dà la stessa parola. Questa sezione conta le parole con lettere ripetute e il conteggio porta ai coefficienti multinomiali.

## Anagrammi

Contrassegna le due lettere O come O$_1$ e O$_2$. Le 4 lettere B, O$_1$, O$_2$, K sono allora diverse, quindi hanno $4! = 24$ disposizioni. Cancella i contrassegni: ogni anagramma di BOOK deriva da esattamente 2 disposizioni, una con O$_1$ davanti a O$_2$ e una con O$_2$ davanti a O$_1$, come nella @fig:anagrams. Quindi BOOK ha $24 / 2 = 12$ anagrammi. La stessa idea funziona con qualsiasi numero di lettere ripetute.

::: figure fig:anagrams {fig=d1-anagrams width=0.9}
Le $4! = 24$ disposizioni di B, O$_1$, O$_2$, K, con le due lettere O distinte da un contrassegno, si raggruppano in 12 coppie. Ogni coppia differisce solo per lo scambio tra O$_1$ e O$_2$ e dà uno dei 12 anagrammi di BOOK.
:::

::: definition def:multinomial-coefficient (Coefficiente multinomiale)
Siano $k_1, \dots, k_m \ge 0$ interi di somma $n$. Il **coefficiente multinomiale** è
$$ \binom{n}{k_1, k_2, \dots, k_m} = \frac{n!}{k_1! \, k_2! \cdots k_m!} . $$
:::

::: lean def:multinomial-coefficient
:::

Per $m = 2$ il coefficiente multinomiale $\binom{n}{k, n - k}$ è il coefficiente binomiale $\binom{n}{k}$. La definizione non mostra che il quoziente sia un intero. Il teorema successivo lo mostra, poiché un conteggio è sempre un intero.

::: theorem thm:multinomial-count (Conteggio di parole con dati numeri di lettere)
Siano $k_1, \dots, k_m \ge 0$ di somma $n$. Il numero di parole di lunghezza $n$ nelle lettere $a_1, \dots, a_m$ in cui $a_i$ compare esattamente $k_i$ volte è $\binom{n}{k_1, \dots, k_m}$. Lo stesso numero conta i modi per collocare $n$ oggetti distinti in $m$ scatole etichettate in modo che la scatola $i$ contenga $k_i$ oggetti.
:::

::: proof
Usiamo la regola del prodotto. Una parola è determinata dall'insieme dei $k_1$ posti che contengono $a_1$, poi dall'insieme dei $k_2$ posti che contengono $a_2$ tra gli $n - k_1$ posti rimasti, e così via. Il passo $i$ sceglie $k_i$ posti tra gli $n - k_1 - \cdots - k_{i-1}$ posti liberi, e il numero di opzioni non dipende dai passi precedenti. Quindi il conteggio è
$$ \binom{n}{k_1} \binom{n - k_1}{k_2} \binom{n - k_1 - k_2}{k_3} \cdots \binom{k_m}{k_m} . $$
Scrivi ogni fattore come $\frac{(n - k_1 - \cdots - k_{i-1})!}{k_i! \, (n - k_1 - \cdots - k_i)!}$. Il denominatore del fattore $i$ cancella il numeratore del fattore $i + 1$, e l'ultimo denominatore contiene $0! = 1$. Ciò che resta è $n! / (k_1! \cdots k_m!)$. Per le scatole, numera gli oggetti $1, \dots, n$ e scrivi la parola la cui lettera $j$ è $a_i$ quando l'oggetto $j$ va nella scatola $i$. Questa è una biiezione tra collocamenti e parole.
:::

::: lean thm:multinomial-count
:::

Il ragionamento del contrassegno per BOOK dà una seconda dimostrazione, per doppio conteggio. Distingui con un contrassegno le copie di ogni lettera, in modo che tutte le $n$ lettere siano diverse. Ogni parola con $k_i$ copie di $a_i$ deriva da $k_1! \cdots k_m!$ disposizioni contrassegnate, una per ogni modo di ordinare i contrassegni di ogni lettera, per la regola del prodotto. Le $n!$ disposizioni contrassegnate si raggruppano in classi di questa dimensione comune, quindi ci sono $n! / (k_1! \cdots k_m!)$ parole.

::: example ex:sel-mississippi (MISSISSIPPI)
La parola MISSISSIPPI ha 11 lettere: una M, quattro I, quattro S e due P. Ha
$$ \binom{11}{1, 4, 4, 2} = \frac{11!}{1! \, 4! \, 4! \, 2!} = \frac{39\,916\,800}{1152} = 34\,650 $$
anagrammi. Nella forma del prodotto, colloca la M in 11 modi e le quattro I tra gli altri 10 posti in $\binom{10}{4} = 210$ modi. Poi colloca le quattro S in $\binom{6}{4} = 15$ modi, e le due P vanno negli ultimi 2 posti. Infatti $11 \cdot 210 \cdot 15 = 34\,650$.
:::

::: example ex:sel-teams (Squadre con nomi)
Dodici studenti si dividono in una squadra di 5 per il teatro, una squadra di 4 per la musica e una squadra di 3 per le scenografie. Ci sono $\binom{12}{5, 4, 3} = \frac{12!}{5! \, 4! \, 3!} = 27\,720$ divisioni. Se invece i 12 studenti formano tre squadre di 4 senza nomi, ogni divisione in squadre senza nomi deriva da $3! = 6$ divisioni in squadre con nomi, quindi ci sono $\binom{12}{4, 4, 4} / 6 = 34\,650 / 6 = 5775$ divisioni.
:::

L'ultimo esempio divide per $3!$, e qui la divisione è corretta. Le tre squadre di una divisione sono insiemi diversi, poiché non hanno alcun membro in comune e nessuna è vuota. Quindi i $3!$ modi di dare loro i nomi teatro, musica e scenografie danno $3!$ divisioni distinte con nomi.

## Il teorema multinomiale

::: theorem thm:sel-multinomial-theorem (Il teorema multinomiale)
Per numeri $x_1, \dots, x_m$ e un intero $n \ge 0$,
$$ (x_1 + x_2 + \cdots + x_m)^n = \sum \binom{n}{k_1, \dots, k_m} x_1^{k_1} x_2^{k_2} \cdots x_m^{k_m} , $$
dove la somma è su tutte le liste $(k_1, \dots, k_m)$ di interi non negativi di somma $n$.
:::

::: proof
Sviluppa il prodotto degli $n$ fattori $(x_1 + \cdots + x_m)$ senza raggruppare i termini. Ogni termine dello sviluppo sceglie una variabile da ogni fattore. Quindi i termini corrispondono alle parole di lunghezza $n$ nelle lettere $\{x_1, \dots, x_m\}$, e la parola $w$ dà il termine che è il prodotto delle sue lettere. Quel termine è $x_1^{k_1} \cdots x_m^{k_m}$, dove $k_i$ è il numero di volte che $x_i$ compare in $w$. Per il @thm:multinomial-count, esattamente $\binom{n}{k_1, \dots, k_m}$ parole danno questo termine.
:::

::: lean thm:sel-multinomial-theorem
:::

Ad esempio, il coefficiente di $a^2 b c$ in $(a + b + c)^4$ è $\binom{4}{2, 1, 1} = 12$, il numero di anagrammi di AABC. La somma di tutti i coefficienti è il valore in $x_1 = \cdots = x_m = 1$, che è $m^n$: ogni parola di lunghezza $n$ in $m$ lettere ha una sua lista di quantità. Il caso $m = 2$ è il teorema binomiale, che il Capitolo 3 studia.

::: pitfall pit:sel-divide-equal-classes (Dividi solo per classi di dimensioni uguali)
La regola «dividi per il numero di ordini» è sicura solo quando ogni risultato deriva dallo stesso numero di disposizioni. Per gli anagrammi di BOOK, ogni parola deriva da esattamente 2 disposizioni contrassegnate. Per tre dadi comuni nella Sezione 3, i risultati derivano da 1, 3 o 6 lanci colorati, e dividere per 6 dà una risposta sbagliata. Controlla le dimensioni delle classi prima di dividere.
:::

::: check chk:sel-multinomial
1. Quanti anagrammi ha la parola LEVEL?
2. Qual è il coefficiente di $x^2 y^3 z$ in $(x + y + z)^6$?
3. In quanti modi 9 libri diversi possono andare a 3 studenti in modo che ognuno riceva 3?
:::
