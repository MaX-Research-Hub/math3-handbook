---
title: Esercizi
source: content/S13-data-and-chance/08-experiments/exercises.md
source_hash: "6dfc3574"
translator: agent
reviewed_by: ""
---

::: exercise exr:frq-spin {level=1}
Una ruota viene girata 50 volte. Esce rosso 18 volte, blu 20 volte e bianco 12 volte. Calcola la frequenza relativa di ogni colore come decimale e verifica che la somma sia 1.
:::

::: exercise exr:frq-coin30 {level=1}
Una moneta viene lanciata 30 volte ed esce testa 17 volte. Calcola la frequenza relativa di testa e di croce, come frazioni e come decimali arrotondati a due cifre decimali.
:::

::: exercise exr:frq-die-rf {level=1}
Usa i 60 lanci di Leo nella @fig:frq-die60. Calcola la frequenza relativa di un 1, di un numero pari e di «non un 6».
:::

::: exercise exr:frq-read {level=1}
Usa la tabella dell'@ex:frq-table.

1. Dopo quanti lanci le frequenze relative di Mai e Leo erano più distanti?
2. Dopo 100 lanci, quale serie era più lontana da $\tfrac{1}{2}$?
3. Quante croci ha ottenuto Leo dopo 200 lanci?
:::

::: exercise exr:frq-predict {level=1}
La probabilità sperimentale che una puntina da disegno cada con la punta verso l'alto è 0.62. Quante volte, circa, cadrà con la punta verso l'alto in 50 lanci? In 1000 lanci?
:::

::: exercise exr:frq-digits {level=1}
Quali cifre casuali puoi usare per simulare un evento con probabilità 0.3? Con 0.5? Quali coppie di cifre possono simulare un evento con probabilità 0.25?
:::

::: exercise exr:frq-true {level=1}
Vero o falso? Giustifica la risposta.

1. Una frequenza relativa può essere 1.2.
2. Dopo 10 lanci di una moneta equilibrata, la frequenza relativa di testa è sempre 0.5.
3. Due classi che lanciano 100 volte la stessa puntina possono ottenere probabilità sperimentali diverse.
:::

::: exercise exr:frq-jump {level=2}
Dopo 9 lanci, Mai ha 4 teste.

1. Calcola le due possibili frequenze relative di testa dopo il lancio 10.
2. Calcola la variazione in ogni caso e verifica la @prop:frq-jump.
:::

::: exercise exr:frq-kerrich {level=2}
Nei suoi primi 100 lanci, Kerrich ha ottenuto 44 teste. Supponiamo che nei 900 lanci successivi escano esattamente 450 teste. Calcola la frequenza relativa di testa dopo 1000 lanci. I lanci successivi hanno compensato le teste mancanti?
:::

::: exercise exr:frq-owed {level=2}
In 15 lanci di un dado equilibrato non è mai uscito il 6. Mai dice che ormai il 6 è in ritardo, quindi la sua probabilità al lancio successivo è maggiore di $\tfrac{1}{6}$. Leo dice che con questo dado il 6 porta sfortuna, quindi la sua probabilità è minore di $\tfrac{1}{6}$. Chi ha ragione?
:::

::: exercise exr:frq-pool {level=2}
Il gruppo A lancia un tappo di bottiglia 20 volte e il tappo cade con il lato aperto in alto 12 volte. Il gruppo B lo lancia 50 volte e il lato aperto è in alto 33 volte.

1. Calcola la frequenza relativa di ogni gruppo e la frequenza relativa complessiva.
2. Leo fa la media delle due frequenze relative. Perché il suo numero non è la frequenza relativa complessiva?
:::

::: exercise exr:frq-cap {level=2}
Un tappo di bottiglia cade con il lato aperto in alto 52 volte su 80 lanci. Calcola la probabilità sperimentale di «lato aperto in alto» e di «lato aperto in basso». Quante volte, circa, cadrà con il lato aperto in basso in 300 lanci?
:::

::: exercise exr:frq-fair {level=2}
Leo lancia un dado 600 volte e la faccia 6 esce 160 volte.

1. Quanti 6 ti aspetti da un dado equilibrato in 600 lanci?
2. Calcola la frequenza relativa di un 6. Credi che il dado sia equilibrato?
3. Sedici 6 su 60 lanci ti farebbero dubitare altrettanto? Spiega.
:::

::: exercise exr:frq-girls {level=2}
Una famiglia ha due figli e ogni figlio è maschio o femmina con la stessa probabilità. Mai simula una famiglia con una coppia di cifre casuali: una cifra pari è una femmina e una cifra dispari è un maschio. Ecco dieci coppie:
$$38 \quad 15 \quad 72 \quad 64 \quad 90 \quad 27 \quad 46 \quad 51 \quad 80 \quad 09$$
Calcola la probabilità sperimentale di due femmine. È una buona stima?
:::

::: exercise exr:frq-bus {level=2}
Un autobus è in ritardo con probabilità 0.2 ogni giorno di scuola, indipendentemente dagli altri giorni. Progetta una simulazione con cifre casuali per stimare la probabilità che l'autobus sia in ritardo per almeno due giorni su una settimana scolastica di 5 giorni. Di' che cos'è una prova e che cosa conti.
:::

::: exercise exr:frq-rain {level=2}
Un bollettino meteo dice: «La probabilità di pioggia domani è del 70%.» Domani non piove. Il bollettino si è sbagliato? Spiega usando le frequenze relative.
:::

::: exercise exr:frq-which {level=2}
Per ogni probabilità, di' se puoi calcolarla contando esiti equiprobabili o se serve un esperimento o dei dati.

1. Una somma di 9 con due dadi equilibrati.
2. Mai fa canestro con un tiro libero.
3. Un cucchiaio fatto cadere per terra cade con la cavità verso l'alto.
4. Una lettera scelta a caso nella parola inglese EXPERIMENT è una E.
:::

::: exercise exr:frq-odd {level=3}
Dimostra che dopo un numero dispari di lanci la frequenza relativa di testa non è mai esattamente $\tfrac{1}{2}$. Poi dimostra che dopo un numero pari $n$ di lanci può essere $\tfrac{1}{2}$.
:::

::: exercise exr:frq-gap {level=3}
Dopo $n$ lanci ci sono $d$ teste in più delle croci, dove $d$ può essere negativo.

1. Dimostra che la frequenza relativa di testa è $\tfrac{1}{2} + \tfrac{d}{2 \times n}$.
2. Usa il punto 1 per i 10 000 lanci di Kerrich con 5067 teste.
3. Spiega come può accadere che $d$ cresca mentre la frequenza relativa si avvicina a $\tfrac{1}{2}$.
:::

::: exercise exr:frq-mean-pool {level=3}
Due gruppi eseguono $n_1$ e $n_2$ prove e trovano le frequenze relative $r_1$ e $r_2$. Dimostra che la frequenza relativa complessiva è uguale alla media $\tfrac{r_1 + r_2}{2}$ esattamente quando $n_1 = n_2$ oppure $r_1 = r_2$.
:::

## Parliamone

1. Leo dice che la probabilità è ciò che succede nel lungo periodo, quindi non abbiamo mai bisogno di contare gli esiti. Mai dice che la probabilità deriva dagli esiti, quindi non abbiamo mai bisogno di esperimenti. Che cosa risponderesti a ciascuno?
2. Perché è più facile barare con un dado che scoprire che un dado non è equilibrato?
3. Un computer può eseguire un milione di prove di una simulazione in un secondo. Questo rende esatta la risposta?
