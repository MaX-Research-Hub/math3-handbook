---
title: Esercizi
source: content/S22-statistics/02-distributions/exercises.md
source_hash: "2b9db083"
translator: agent
reviewed_by: ""
---

::: exercise exr:dst-kinds {level=1}
Ogni variabile è qualitativa, un conteggio o una misura?

(a) Il gruppo sanguigno di un paziente. (b) Il numero di fratelli e sorelle di uno studente. (c) Il tempo di un corridore nei 100 m. (d) Il codice postale di un'abitazione.
:::

::: exercise exr:dst-rel-freq {level=1}
I 25 studenti di una classe ricevono i voti A, B, C, D ed E con le frequenze 4, 9, 8, 3 e 1. Calcola le frequenze relative e verifica che la loro somma sia 1.
:::

::: exercise exr:dst-density-height {level=1}
Una tabella ha le classi 0-10, 10-30 e 30-60, con il 20%, il 50% e il 30% dei dati. Calcola l'altezza di ogni barra su una scala di densità. Quale barra è la più alta?
:::

::: exercise exr:dst-area-read {level=1}
Su una scala di densità, la barra relativa alla classe 2-5 ha altezza 8 per cento per unità. Quale percentuale dei dati rientra in questa classe?
:::

::: exercise exr:dst-shape-name {level=1}
Disegna la forma probabile di ciascuna distribuzione e dalle un nome.

(a) Il reddito di tutte le famiglie di un paese. (b) I voti in una verifica facile. (c) L'altezza di tutti gli adulti di una città, donne e uomini insieme.
:::

::: exercise exr:dst-mean-sigma {level=1}
Siano $x_1, \ldots, x_5$ i valori 4, 7, 7, 10, 12. Calcola $\sum_{i=1}^{5} x_i$, la media $\bar{x}$ e $\sum_{i=1}^{5} (x_i - \bar{x})$.
:::

::: exercise exr:dst-weighted {level=1}
In un corso i compiti hanno peso 20%, le verifiche 50% e l'esame finale 30%. Uno studente ha 85 nei compiti, 72 nelle verifiche e 64 all'esame. Calcola il voto finale del corso.
:::

::: exercise exr:dst-mean-median {level=1}
Calcola la media e la mediana della lista 1, 2, 2, 3, 47. Quale delle due descrive un valore tipico della lista?
:::

::: exercise exr:dst-unequal {level=2}
Le età degli abitanti di un piccolo paese (dati inventati) sono date in classi di ampiezza diversa. Le classi sono 0-5 anni 6%, 5-15 anni 12%, 15-25 anni 14%, 25-45 anni 26%, 45-65 anni 26% e 65-90 anni 16%.

(a) Calcola l'altezza di ogni barra su una scala di densità. In quale classe le età sono più concentrate?

(b) Stima la percentuale di persone di età compresa tra 20 e 30 anni.
:::

::: exercise exr:dst-combine {level=2}
In una classe, i 30 ragazzi hanno altezza media 165 cm e le 20 ragazze hanno altezza media 158 cm. Calcola l'altezza media della classe. Perché non è 161.5 cm?
:::

::: exercise exr:dst-missing {level=2}
Una lista di 5 valori ha media 12. Quattro dei valori sono 8, 10, 15 e 16. Trova il quinto valore.
:::

::: exercise exr:dst-dev-zero {level=2}
Gli scarti dalla media di una lista di cinque valori sono $-3$, 1, $d$, 4 e $-1$.

(a) Trova $d$.

(b) La media è 10. Trova la lista.
:::

::: exercise exr:dst-median-min {level=2}
Sia $S(c) = |1 - c| + |3 - c| + |8 - c| + |10 - c|$.

(a) Calcola $S(0)$, $S(3)$, $S(5)$ e $S(8)$.

(b) Per quali numeri $c$ la funzione $S(c)$ è minima? Usa la @prop:dst-median-min.
:::

::: exercise exr:dst-geyser-mean {level=2}
La @fig:dst-opening usa classi di 5 minuti comprese tra 40 e 110 minuti. Le loro frequenze sono 1, 15, 38, 22, 16, 16, 26, 55, 50, 40, 16, 3, 0 e 1. Stima il tempo di attesa medio a partire dai centri delle classi e confrontalo con la media vera, 72.3 minuti.
:::

::: exercise exr:dst-move-one {level=2}
Una lista di 20 voti ha media 64. Poi la professoressa scopre che un 38 è stato scritto per errore come 83.

(a) Calcola la media corretta.

(b) La mediana può cambiare più della media? Spiega.
:::

::: exercise exr:dst-between-proof {level=3}
Siano $\bar{x}_A$ e $\bar{x}_B$ le medie di due gruppi con $\bar{x}_A \leq \bar{x}_B$. Dimostra che la media dei due gruppi messi insieme è compresa tra $\bar{x}_A$ e $\bar{x}_B$. Quando è uguale a $\bar{x}_A$?
:::

::: exercise exr:dst-skew-counter {level=3}
Trova una lista di dieci valori la cui coda lunga sia a sinistra ma la cui media sia maggiore della mediana. Spiega perché la tua lista non contraddice la @prop:mid-symmetric.
:::

::: exercise exr:dst-resistant-proof {level=3}
Siano $x_1 \leq x_2 \leq \cdots \leq x_n$ con $n = 2k + 1 \geq 3$, quindi la mediana è $x_{k+1}$. Un valore della lista viene sostituito con un numero qualsiasi. Dimostra che la nuova mediana è compresa tra $x_k$ e $x_{k+2}$.
:::

::: exercise exr:dst-hippel {level=4 source=vonhippel2005}
In un'indagine inventata, 1000 famiglie dichiarano il numero di figli di età inferiore a 10 anni. Ce ne sono 138 con 0, 302 con 1, 298 con 2, 174 con 3, 67 con 4, 18 con 5 e 3 con 6.

(a) Disegna l'istogramma e descrivi la sua forma.

(b) Calcola la media e la mediana.

(c) La lista segue la regola del @pit:dst-skew-rule? Von Hippel [@vonhippel2005] afferma che la regola fallisce spesso per i conteggi. Usa le frequenze vicino alla mediana per spiegare perché.
:::

## Parliamone

1. Spiega a un amico perché un istogramma con classi di ampiezza diversa deve usare una scala di densità. Disegna due grafici degli stessi dati: uno con altezze in percentuale e uno su scala di densità. Quale dei due grafici è onesto e perché?
2. Un servizio giornalistico afferma che «la famiglia media» di una città guadagna una certa somma. Quali domande ti porresti prima di fidarti di questo numero?
3. Un piccolo progetto con dati reali. Registra il tempo in minuti che ogni studente della tua classe impiega per arrivare a scuola. Disegna un istogramma su scala di densità, descrivi la sua forma e calcola la media e la mediana. Spiega quale numero daresti a un nuovo studente e perché.
