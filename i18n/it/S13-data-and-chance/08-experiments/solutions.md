---
title: Soluzioni
source: content/S13-data-and-chance/08-experiments/solutions.md
source_hash: "288ab242"
translator: agent
reviewed_by: ""
---

::: answer chk:frq-relative
1. Testa: $\tfrac{28}{50} = 0.56$. Croce: $\tfrac{22}{50} = 0.44$, oppure $1 - 0.56$.
2. $\tfrac{34}{80} = 0.425$, cioè $42.5\%$.
3. Le facce 1 e 2 sono uscite $8 + 11 = 19$ volte, quindi la frequenza relativa è $\tfrac{19}{60} \approx 0.32$.
4. $0.4 + 0.35 + 0.3 = 1.05$. Per la @prop:frq-rf le frequenze relative di tutti gli esiti hanno somma 1, quindi una di queste è sbagliata.
:::

::: answer chk:frq-settle
1. Mai: 0.48 dista 0.02 da $\tfrac{1}{2}$, mentre il 0.42 di Leo ne dista 0.08. La serie di Mai era più vicina.
2. Se accade A: $\tfrac{10}{25} = 0.4$, una variazione di $0.4 - 0.375 = 0.025$. Se non accade: $\tfrac{9}{25} = 0.36$, una variazione di 0.015. Entrambe sono al massimo $\tfrac{1}{25} = 0.04$.
3. No. Per la @prop:frq-jump, la prova 1001 cambia la frequenza relativa al massimo di $\tfrac{1}{1001}$, meno di 0.001.
4. No. Se il dado è equilibrato, un 6 ha probabilità $\tfrac{1}{6}$ a ogni lancio. Il dado non ricorda i lanci precedenti.
:::

::: answer chk:frq-estimate
1. $\tfrac{132}{200} = 0.66$.
2. Circa $0.66 \times 50 = 33$ volte.
3. No. Per la @prop:frq-pool la frequenza relativa complessiva è tra 0.3 e 0.42.
4. Una testa con una moneta piegata. Gli altri due hanno esiti equiprobabili che possiamo contare: $\tfrac{1}{6}$ e $\tfrac{3}{8}$.
:::

::: answer chk:frq-simulation
1. Quattro cifre qualsiasi, per esempio 0, 1, 2 e 3.
2. Lancia un dado e fai corrispondere le facce 1 e 2 al rosso. Due facce su sei danno $\tfrac{2}{6} = \tfrac{1}{3}$.
3. Usa 35 delle 100 coppie, per esempio le coppie da 00 a 34.
4. Nessun blocco ha tre cifre comprese tra 7 e 9, quindi la probabilità sperimentale è $\tfrac{0}{20} = 0$. L'evento non è impossibile: il Capitolo 9 trova la sua probabilità $0.3 \times 0.3 \times 0.3 = 0.027$. Venti prove sono troppo poche per vederlo.
:::

::: solution exr:frq-spin
Rosso $\tfrac{18}{50} = 0.36$, blu $\tfrac{20}{50} = 0.4$ e bianco $\tfrac{12}{50} = 0.24$. Verifica: $0.36 + 0.4 + 0.24 = 1$.
:::

::: solution exr:frq-coin30
Testa: $\tfrac{17}{30} \approx 0.57$. Croce: $\tfrac{13}{30} \approx 0.43$.
:::

::: solution exr:frq-die-rf
Un 1: $\tfrac{8}{60} \approx 0.13$. Un numero pari: $\tfrac{11 + 12 + 13}{60} = \tfrac{36}{60} = 0.6$. Non un 6: $1 - \tfrac{13}{60} = \tfrac{47}{60} \approx 0.78$.
:::

::: solution exr:frq-read
1. Le differenze sono $0.7 - 0.3 = 0.4$ dopo 10 lanci, poi 0.2, 0.06, 0.13 e 0.02. La distanza maggiore è quella dopo 10 lanci.
2. Lo 0.54 di Mai dista 0.04 da $\tfrac{1}{2}$, mentre lo 0.41 di Leo ne dista 0.09. La serie di Leo era più lontana.
3. $200 - 98 = 102$ croci.
:::

::: solution exr:frq-predict
Circa $0.62 \times 50 = 31$ volte in 50 lanci, e circa $0.62 \times 1000 = 620$ volte in 1000 lanci.
:::

::: solution exr:frq-digits
Per 0.3, tre cifre qualsiasi, per esempio 0, 1 e 2. Per 0.5, cinque cifre qualsiasi, per esempio le cifre pari. Per 0.25, 25 delle 100 coppie, per esempio da 00 a 24 (@prop:frq-digits).
:::

::: solution exr:frq-true
1. Falso. Per la @prop:frq-rf una frequenza relativa è tra 0 e 1.
2. Falso. Mai ha ottenuto 7 teste nei suoi primi 10 lanci, una frequenza relativa di 0.7.
3. Vero. Le frequenze relative cambiano da una serie di prove all'altra, come nella @fig:frq-pins.
:::

::: solution exr:frq-jump
1. Con una testa: $\tfrac{5}{10} = 0.5$. Con una croce: $\tfrac{4}{10} = 0.4$.
2. $\tfrac{5}{10} - \tfrac{4}{9} = \tfrac{45 - 40}{90} = \tfrac{1}{18} \approx 0.056$, e $\tfrac{4}{10} - \tfrac{4}{9} = \tfrac{36 - 40}{90} = -\tfrac{2}{45} \approx -0.044$. Entrambe le variazioni sono al massimo $\tfrac{1}{10}$ in valore assoluto, come dice la @prop:frq-jump.
:::

::: solution exr:frq-kerrich
$44 + 450 = 494$ teste in 1000 lanci, quindi la frequenza relativa è $\tfrac{494}{1000} = 0.494$. I lanci successivi non hanno recuperato le teste mancanti: Kerrich è ancora a 6 teste in meno della metà. Ma 6 teste mancanti su 1000 lanci sono una frazione più piccola di 6 su 100.
:::

::: solution exr:frq-owed
Nessuno dei due. Se il dado è equilibrato, un 6 ha probabilità $\tfrac{1}{6}$ a ogni lancio, indipendentemente dai lanci precedenti. Il dado non ha memoria, quindi il 6 non è in ritardo e non porta sfortuna.
:::

::: solution exr:frq-pool
1. Gruppo A: $\tfrac{12}{20} = 0.6$. Gruppo B: $\tfrac{33}{50} = 0.66$. Insieme: $\tfrac{12 + 33}{20 + 50} = \tfrac{45}{70} \approx 0.643$.
2. La media è $\tfrac{0.6 + 0.66}{2} = 0.63$. La media dà lo stesso peso ai due gruppi, ma il gruppo B ha fatto 50 prove e il gruppo A solo 20. Il risultato complessivo conta ogni lancio una volta, quindi è più vicino al risultato del gruppo B.
:::

::: solution exr:frq-cap
Lato aperto in alto: $\tfrac{52}{80} = 0.65$. Lato aperto in basso: $1 - 0.65 = 0.35$. In 300 lanci, il lato aperto sarà in basso circa $0.35 \times 300 = 105$ volte.
:::

::: solution exr:frq-fair
1. $\tfrac{1}{6} \times 600 = 100$.
2. $\tfrac{160}{600} \approx 0.27$. Con 600 lanci la frequenza relativa dovrebbe essere vicina a $\tfrac{1}{6} \approx 0.17$, e 160 è ben più di 100. C'è un buon motivo per dubitare che il dado sia equilibrato.
3. Non altrettanto. La frequenza relativa è la stessa, ma 60 lanci sono pochi e le loro frequenze relative variano di più. Il dado equilibrato di Leo nella @fig:frq-die60 ha dato tredici 6 in 60 lanci.
:::

::: solution exr:frq-girls
Due femmine significa due cifre pari. Questo accade per 64, 46 e 80, quindi la probabilità sperimentale è $\tfrac{3}{10} = 0.3$. Dieci prove sono troppo poche per una buona stima. Le quattro famiglie equiprobabili femmina-femmina, femmina-maschio, maschio-femmina e maschio-maschio danno la probabilità $\tfrac{1}{4}$.
:::

::: solution exr:frq-bus
Una cifra casuale per ogni giorno: le cifre 0 e 1 significano «in ritardo», quelle da 2 a 9 «in orario», quindi la probabilità di ritardo è 0.2. Una prova è un blocco di cinque cifre, per una settimana. Conta i blocchi con almeno due cifre uguali a 0 o 1. Esegui molte prove, per esempio 100, e dividi il conteggio per il numero di prove.
:::

::: solution exr:frq-rain
Un solo giorno non può dimostrare che la previsione era sbagliata. La previsione significa che, tra molti giorni con queste condizioni, piove in circa il 70% dei casi. Quindi in circa il 30% di questi giorni non piove, e domani è uno di questi. Per verificare le previsioni, raccogli molti giorni con «70%» e trova la frequenza relativa della pioggia.
:::

::: solution exr:frq-which
1. Conteggio: 4 delle 36 coppie danno 9, quindi $\tfrac{4}{36} = \tfrac{1}{9}$.
2. Dati: canestro ed errore non sono esiti equiprobabili.
3. Esperimento: un cucchiaio non ha simmetria tra i due modi in cui può cadere.
4. Conteggio: EXPERIMENT ha 10 lettere, di cui 3 sono E, quindi $\tfrac{3}{10}$.
:::

::: hint exr:frq-odd
Supponi che $\tfrac{f}{n} = \tfrac{1}{2}$ e moltiplica entrambi i membri per $2 \times n$.
:::

::: solution exr:frq-odd
Supponiamo che ci siano $f$ teste in $n$ lanci e che $\tfrac{f}{n} = \tfrac{1}{2}$. Moltiplica per $2 \times n$: $2 \times f = n$. Quindi $n$ è pari. Con un $n$ dispari questo è impossibile, quindi la frequenza relativa non è $\tfrac{1}{2}$. Con un $n$ pari $= 2 \times k$, i lanci possono dare $k$ teste e $k$ croci, e allora la frequenza relativa è $\tfrac{k}{2 \times k} = \tfrac{1}{2}$.
:::

::: hint exr:frq-gap
Sia $h$ il numero di teste e $t$ il numero di croci. Allora $h + t = n$ e $h - t = d$. Somma le due equazioni.
:::

::: solution exr:frq-gap
1. Con $h + t = n$ e $h - t = d$, sommando si ottiene $2 \times h = n + d$, quindi $h = \tfrac{n + d}{2}$. La frequenza relativa è $\tfrac{h}{n} = \tfrac{n + d}{2 \times n} = \tfrac{1}{2} + \tfrac{d}{2 \times n}$.
2. Kerrich ha avuto $10000 - 5067 = 4933$ croci, quindi $d = 5067 - 4933 = 134$. La frequenza relativa è $\tfrac{1}{2} + \tfrac{134}{20000} = 0.5 + 0.0067 = 0.5067$.
3. La frequenza relativa differisce da $\tfrac{1}{2}$ di $\tfrac{d}{2 \times n}$. Quando $n$ cresce più in fretta di $d$, questa frazione si riduce. Dopo i primi 100 lanci di Kerrich, $d = 44 - 56 = -12$ e $\tfrac{d}{2 \times n} = -0.06$. Dopo 10 000 lanci, $d = 134$ è più grande in valore assoluto, ma $\tfrac{d}{2 \times n} = 0.0067$ è molto più piccolo.
:::

::: hint exr:frq-mean-pool
Scrivi la frequenza relativa complessiva come $\tfrac{r_1 \times n_1 + r_2 \times n_2}{n_1 + n_2}$ e sottrai la media.
:::

::: solution exr:frq-mean-pool
I gruppi hanno $r_1 \times n_1$ e $r_2 \times n_2$ prove con l'evento, quindi la frequenza relativa aggregata è $\tfrac{r_1 \times n_1 + r_2 \times n_2}{n_1 + n_2}$. La sua differenza dalla media è
$$\frac{r_1 \times n_1 + r_2 \times n_2}{n_1 + n_2} - \frac{r_1 + r_2}{2} = \frac{2 \times r_1 \times n_1 + 2 \times r_2 \times n_2 - (r_1 + r_2) \times (n_1 + n_2)}{2 \times (n_1 + n_2)}.$$
Sviluppiamo il numeratore: $r_1 \times n_1 + r_2 \times n_2 - r_1 \times n_2 - r_2 \times n_1 = (r_1 - r_2) \times (n_1 - n_2)$. Un prodotto è 0 esattamente quando uno dei suoi fattori è 0. Quindi la frequenza relativa aggregata è uguale alla media esattamente quando $r_1 = r_2$ oppure $n_1 = n_2$.
:::
