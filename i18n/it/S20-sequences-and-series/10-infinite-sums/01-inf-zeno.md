---
title: "Il corridore di Zenone"
source: content/S20-sequences-and-series/10-infinite-sums/01-inf-zeno.md
source_hash: "2de6f540"
translator: agent
reviewed_by: ""
---

Circa 2500 anni fa il filosofo greco Zenone di Elea pose sul moto delle domande che portano ancora oggi il suo nome. Il suo libro è andato perduto, e le sue domande ci sono giunte soprattutto attraverso Aristotele e gli autori successivi [@huggett2024]. Questa sezione ne espone due e le trasforma in domande su somme.

## Il corridore e le metà

La prima domanda è la Dicotomia, che significa «taglio in due». Un corridore vuole attraversare una pista di lunghezza 1. Aristotele riporta il ragionamento in questa forma: il corridore «deve arrivare alla metà del percorso prima di arrivare al traguardo» [@huggett2024, Sezione 3.1]. Prima di completare la seconda metà, il corridore deve coprirne la metà, cioè $\frac14$. Poi la metà di ciò che resta, $\frac18$, e così via. Quindi la corsa è fatta di infinite parti:
$$ \frac12 + \frac14 + \frac18 + \frac1{16} + \dots $$
Zenone si chiese come può un corridore portare a termine infiniti compiti in un tempo finito. Per lui la risposta sembrava essere che il corridore non arriva mai.

Somiamo le parti una alla volta. Sia $S_n$ la somma delle prime $n$ parti. Il Capitolo 8 ha dimostrato nella @prop:dmn-halves che
$$ S_n = \frac12 + \frac14 + \dots + \frac1{2^n} = 1 - \frac1{2^n}. $$

| $n$ | 1 | 2 | 3 | 4 | 10 | 20 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| $S_n$ | $0.5$ | $0.75$ | $0.875$ | $0.9375$ | $0.99902\dots$ | $0.99999904\dots$ |
| scarto $1 - S_n$ | $\frac12$ | $\frac14$ | $\frac18$ | $\frac1{16}$ | $\frac{1}{1024}$ | $\frac{1}{1\,048\,576}$ |

Nessuna somma $S_n$ è uguale a 1, poiché lo scarto $\frac1{2^n}$ non è mai 0. Ma lo scarto si dimezza a ogni passo. Dopo 10 parti è minore di un millesimo, e dopo 20 parti è minore di un milionesimo. Le somme $S_n$ si stabilizzano intorno a 1, nel senso del Capitolo 1: per ogni fascia intorno a 1, per quanto stretta, le somme vi entrano e poi ci restano.

## Achille e la tartaruga

La seconda domanda ha un corridore veloce, Achille, e una lenta tartaruga. Achille corre a $10$ m/s e la tartaruga si muove a $1$ m/s. La tartaruga parte $10$ m avanti. Zenone sosteneva che Achille non raggiunge mai la tartaruga. Quando Achille arriva nel punto dove era partita la tartaruga, questa si è già spostata. Quando Achille raggiunge quel nuovo punto, la tartaruga si è spostata di nuovo, e così via senza fine [@huggett2024, Sezione 3.2].

Misuriamo il tempo di ogni fase. Achille percorre i primi $10$ m in $1$ s. In quel secondo la tartaruga avanza di $1$ m, e Achille copre questo metro in $0.1$ s. In quel tempo la tartaruga avanza di $0.1$ m, che Achille percorre in $0.01$ s. Ogni fase richiede $\frac1{10}$ del tempo della fase precedente. Il tempo totale è
$$ 1 + 0.1 + 0.01 + 0.001 + \dots $$

::: example ex:inf-achilles (Il tempo dell'inseguimento)
I tempi delle prime $n$ fasi formano una serie geometrica con $a = 1$ e $r = \frac1{10}$. Per il @thm:gsm-sum richiedono
$$ S_n = 1 \cdot \frac{1 - 0.1^n}{1 - 0.1} = \frac{10}{9}\left(1 - \frac1{10^n}\right) \text{ s}. $$
Quindi $S_1 = 1$, $S_2 = 1.1$, $S_3 = 1.11$ e $S_4 = 1.111$. Lo scarto $\frac{10}{9} - S_n = \frac{10}{9 \cdot 10^n}$ si divide per 10 a ogni fase, quindi le somme si stabilizzano intorno a $\frac{10}{9}$ s.

L'algebra dà lo stesso tempo in una riga. Dopo $t$ secondi Achille si trova a $10t$ m e la tartaruga a $10 + t$ m. Si incontrano quando $10t = 10 + t$, quindi a $t = \frac{10}{9}$ s $\approx 1.11$ s, nel punto $\frac{100}{9}$ m $\approx 11.1$ m (@fig:inf-achilles).
:::

::: figure fig:inf-achilles {fig=s20-inf-achilles width=0.65}
Le posizioni di Achille (retta ripida) e della tartaruga (retta piatta) in funzione del tempo. I punti segnano la fine delle prime fasi, ai tempi $1$, $1.1$ e $1.11$ s. Si accumulano verso il punto d'incontro a $t = \frac{10}{9}$ s.
:::

La @fig:inf-achilles mostra perché il ragionamento di Zenone non ferma Achille. Le infinite fasi accadono tutte prima del tempo $\frac{10}{9}$ s.

## Che cosa significa una somma infinita?

Ora abbiamo incontrato due somme infinite, $\frac12 + \frac14 + \dots$ e $1 + 0.1 + 0.01 + \dots$. Non possiamo sommare tutti i termini, poiché non esiste un ultimo termine. Ma possiamo sommare i primi $n$ termini per ogni $n$, e osservare la successione di queste somme finite. In tutti e due gli esempi la successione si stabilizza intorno a un numero, e quel numero è la lunghezza della corsa o il tempo dell'inseguimento.

Non tutte le somme infinite si comportano così. La somma $1 + 1 + 1 + \dots$ cresce oltre ogni numero. La somma $1 - 1 + 1 - 1 + \dots$ dà le somme finite $1, 0, 1, 0, \dots$, che non si stabilizzano mai. La prossima sezione trasforma l'idea «le somme finite si stabilizzano intorno a un numero» in una definizione, e quelle dopo studiano i casi in cui questo non succede.

::: check chk:inf-zeno
1. Scrivi le prime cinque somme $S_1, \dots, S_5$ di $\frac12 + \frac14 + \frac18 + \dots$ come frazioni.
2. Da quale $n$ in poi lo scarto $1 - S_n$ è minore di $0.0001$?
3. Una tartaruga parte $20$ m avanti rispetto a Minh, che corre a $10$ m/s. La tartaruga si muove a $1$ m/s. Scrivi i tempi delle prime tre fasi dell'inseguimento e trova il tempo in cui Minh raggiunge la tartaruga.
4. Scrivi le prime sei somme finite di $2 - 2 + 2 - 2 + \dots$. Si stabilizzano intorno a un numero?
:::
