---
title: Note
source: content/S20-sequences-and-series/01-number-patterns/notes.md
source_hash: "0f3728ac"
translator: agent
reviewed_by: ""
---

## Storia

Da molto tempo si raccolgono schemi di numeri, ma oggi un unico catalogo li contiene quasi tutti. All'inizio del 1964 N. J. A. Sloane era un dottorando a Cornell e cominciò a scrivere su schede le successioni che incontrava. Il suo primo libro, un manuale di successioni di numeri interi, uscì nel 1973 con 2372 successioni. Il secondo libro, *The Encyclopedia of Integer Sequences*, scritto con Simon Plouffe, uscì nel 1995 con 5487 successioni. Nel 1996 la raccolta passò su Internet come *On-Line Encyclopedia of Integer Sequences*, e ora contiene più di 400 000 successioni [@oeis2026]. Digita su oeis.org i primi termini di una successione e il sito restituisce le successioni che iniziano così, con le loro formule e i problemi che portano a loro (@fig:npt-timeline).

::: figure fig:npt-timeline {fig=s20-npt-timeline width=0.9}
La raccolta di successioni di Sloane, dalle schede del 1964 al sito di oggi.
:::

La ricerca dà molte risposte per un inizio breve, ed è la lezione della @sec:npt-many-rules. I termini $1, 2, 4, 8, 16, 31$ del problema della circonferenza sono nel catalogo come successione A000127, con la formula della @sec:npt-many-rules.

Nel 1988 Richard Guy scrisse un articolo intitolato «The strong law of small numbers». Vi presenta 35 successioni i cui primi termini suggeriscono uno schema, e chiede al lettore quali di questi schemi siano veri. Le regioni di una circonferenza sono uno dei suoi esempi [@guy1988]. La sua sintesi della lezione è che i numeri piccoli non bastano a tutto quello che si chiede loro. Conway e Guy contano le regioni con un disegno e trovano la formula $1 + \frac{n(n-1)}{2} + \frac{n(n-1)(n-2)(n-3)}{24}$ [@conway1996, pagine 76-79].

Le differenze di una successione sono l'inizio di un'analisi delle successioni, con le somme al posto degli integrali. Graham, Knuth e Patashnik lo sviluppano [@graham1994, Sezione 2.6]. L'introduzione all'algebra di Gelfand e Shen contiene molti problemi di questo tipo [@gelfand1993], e Zeitz spiega come esaminare i casi piccoli e poi dimostrare lo schema [@zeitz2017].

## Dove porta questo capitolo

Il resto di questo volume studia tipi particolari di successioni. Il Capitolo 2 tratta le successioni con differenze costanti, le progressioni aritmetiche, e il Capitolo 3 somma i loro termini (@thm:gau-sum). Il Capitolo 4 tratta le successioni con un rapporto costante, e il Capitolo 5 somma i loro termini per risparmi e prestiti. Il Capitolo 6 scrive somme con il segno $\sum$, e l'idea dell'@exr:npt-sums diventa lì una somma telescopica. Il Capitolo 7 definisce le successioni con una regola di passo, come i numeri di Fibonacci. Il Capitolo 8 presenta la dimostrazione per induzione, lo strumento che trasforma uno schema in un fatto valido per ogni $n$. Il Capitolo 9 usa le terze differenze dell'@exr:npt-cubes per le somme di quadrati. I Capitoli 10 e 11 sommano infiniti termini, e la stabilizzazione della @sec:npt-behaviour porta alla somma di una serie infinita.

N1, *Analisi*, rende precisa questa idea con il limite di una successione. Il conteggio nel problema della circonferenza usa i coefficienti binomiali di F1, e D1 studia le regole di passo e le differenze finite più a fondo.
