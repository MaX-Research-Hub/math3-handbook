---
title: Note
source: content/S18-exponentials-and-logarithms/01-doubling/notes.md
source_hash: "16525581"
translator: agent
reviewed_by: ""
---

## Storia

La storia della scacchiera è antica e si presenta in molte forme. Intorno all'anno 1000 lo studioso al-Biruni calcolò i chicchi di riso sulla scacchiera nel suo libro sui calendari di molti popoli. Non raddoppiò 63 volte: elevò al quadrato. Il numero sulla casella 2 è 2, il suo quadrato è il numero sulla casella 3, il quadrato successivo è il numero sulla casella 5, e così via fino a $2^{32} = 4\,294\,967\,296$ sulla casella 33. Un altro elevamento al quadrato dà $2^{64}$, e il totale è uno in meno: $18\,446\,744\,073\,709\,551\,615$ chicchi [@biruni1879]. Il suo totale usa il fatto della @fig:dbl-sum, cioè che ogni casella contiene un chicco più di tutte le caselle precedenti messe insieme. L'@exr:dbl-squaring segue i suoi passi (@fig:dbl-biruni).

::: figure fig:dbl-biruni {fig=s18-dbl-biruni width=0.55}
La catena di elevamenti al quadrato di al-Biruni. Le caselle segnate, 2, 3, 5, 9, 17 e 33, contengono 2, 4, 16, 256, $65\,536$ e $2^{32}$ chicchi. Il numero su ogni casella segnata è il quadrato del numero sulla casella segnata precedente.
:::

Nel 1202 Fibonacci inserì il raddoppio della scacchiera nel suo *Liber abaci*, il libro che portò in Europa le cifre indo-arabeche. Lo stesso capitolo contiene il suo problema dei conigli [@sigler2002, Capitolo 12]. Nel 1883 Édouard Lucas presentò l'enigma delle torri di Hanoi. La sua leggenda racconta di 64 dischi d'oro, che richiedono $2^{64} - 1$ mosse, di nuovo il numero della scacchiera [@lucas1893]. L'@exr:dbl-hanoi lo dimostra.

La disuguaglianza della @prop:dbl-bernoulli porta il nome di Jakob Bernoulli di Basilea, che la usò nel suo lavoro sulle serie infinite. Il suo libro sulla probabilità, l'*Ars conjectandi*, uscì nel 1713, dopo la sua morte [@bernoulli1713]. Bernoulli studiò anche il denaro su cui gli interessi si aggiungono sempre più spesso. Il Capitolo 6 segue questa domanda fino al numero $e$.

## Dove porta questo capitolo

Tutti gli esponenti in questo capitolo sono interi. La domanda alla fine della @sec:dbl-back-in-time, sul fattore per un passo di un minuto, richiede le radici, e il Capitolo 2 le definisce insieme agli esponenti frazionari. Il Capitolo 3 passa a ogni esponente reale, e il Capitolo 4 studia la funzione $y = a \cdot b^x$. Il Capitolo 5 applica la crescita per un fattore al denaro, e il Capitolo 10 misura crescita e decadimento con il tempo che impiegano a raddoppiare o dimezzarsi. La domanda «dopo quanti passi?» delle domande di verifica richiede i logaritmi, oggetto del Capitolo 7.

Le successioni $a, ab, ab^2, \dots$ di questo capitolo sono progressioni geometriche, e la somma dei raddoppi è una serie geometrica. S20, *Successioni e serie*, tratta entrambe e trasforma la scala usata nella dimostrazione della @prop:dbl-bernoulli in una dimostrazione per induzione. La gara della @sec:dbl-linear ritorna in N1, *Analisi*, che dimostra che $b^x$ cresce più rapidamente di ogni potenza di $x$. Simmons [@simmons1981] e Axler [@axler2012] trattano lo stesso materiale per un corso di precalcolo, e Wu [@wu2020c] lo spiega per insegnanti.
