---
title: "I campioni variano"
source: content/S22-statistics/08-sampling-distributions/02-sdi-simulation.md
source_hash: "e58ce04c"
translator: agent
reviewed_by: ""
---

Di quanto cambia una proporzione campionaria da campione a campione? Possiamo scoprirlo con un esperimento. Non possiamo interrogare la stessa scuola più volte, ma possiamo far lavorare il caso al posto nostro con monete, dadi o un computer. In questa sezione simuliamo molti campioni ed esaminiamo insieme tutti i risultati.

## Un esperimento con le monete

Una moneta equilibrata mostra testa con probabilità $\frac12$. Quindi un lancio di moneta è un'estrazione casuale da una popolazione in cui metà degli elementi ha la caratteristica «testa». Lancia una moneta 10 volte e scrivi la proporzione di teste. Questa è $\hat{p}$ per un campione con $n = 10$ e $p = 0.5$.

::: example ex:sdi-coins (Una classe lancia monete)
Ognuno dei 30 studenti lancia una moneta 10 volte e riporta $\hat{p}$. I risultati sono numeri come 0.4, 0.5, 0.7 e 0.5. Pochi studenti ottengono esattamente 0.5. Per la distribuzione binomiale, la probabilità di 5 teste in 10 lanci è $\binom{10}{5} \cdot \frac{1}{2^{10}} = \frac{252}{1024} \approx 0.246$. Quindi in una classe di 30 ci aspettiamo circa 7 studenti con $\hat{p} = 0.5$. La probabilità di ottenere da 3 a 7 teste è $\frac{120 + 210 + 252 + 210 + 120}{1024} = \frac{912}{1024} \approx 0.891$, quindi la maggior parte dei risultati è compresa tra 0.3 e 0.7.
:::

Con un dado, un'estrazione con probabilità $\frac16$ è l'evento «un sei», e un'estrazione con probabilità $\frac12$ è l'evento «un numero pari». Due dadi danno le probabilità $\frac{k}{36}$.

## Una simulazione con un foglio di calcolo

Per altri valori di $p$ e per campioni grandi, un foglio di calcolo è più veloce. La funzione `RAND()` restituisce un numero casuale tra 0 e 1, e ogni numero ha la stessa probabilità di qualsiasi altro. Quindi `RAND() < 0.4` è vero con probabilità 0.4. Nelle versioni italiane RAND si chiama CASUALE, IF si chiama SE, AVERAGE si chiama MEDIA, e al posto delle virgole si usa il punto e virgola. Per simulare la scuola dell'esempio iniziale:

1. Nelle celle da A1 a Y1, scrivi `=IF(RAND()<0.4,1,0)`. Ogni cella è uno studente del campione: 1 per un pendolare e 0 per gli altri.
2. In Z1, scrivi `=AVERAGE(A1:Y1)`. Questa è $\hat{p}$ per un campione di 25 studenti.
3. Copia la prima riga fino alla riga 1000. Ora hai 1000 campioni.
4. Disegna un istogramma della colonna Z e calcola la sua media e la sua deviazione standard.

Ogni volta che il foglio ricalcola, tutti i numeri casuali cambiano e l'istogramma cambia un po'. Il suo centro, la sua dispersione e la sua forma restano quasi uguali.

La @fig:sdi-simulate mostra il risultato di una simulazione di questo tipo, con campioni di 25 e con campioni di 100. Per i campioni di 25, la media dei 1000 valori di $\hat{p}$ era 0.396 e la loro deviazione standard era 0.095. Per i campioni di 100, la media era 0.400 e la deviazione standard era 0.049. Tre cose saltano agli occhi.

1. Centro. Entrambi gli istogrammi sono centrati vicino al valore vero 0.4.
2. Dispersione. L'istogramma per $n = 100$ è largo circa la metà di quello per $n = 25$. Il campione è quattro volte più grande e la dispersione è la metà.
3. Forma. Entrambi gli istogrammi hanno la forma di una campana, e la forma è più regolare per $n = 100$.

::: figure fig:sdi-simulate {fig=s22-sdi-simulate width=1}
Istogrammi delle proporzioni campionarie di 1000 campioni simulati da una popolazione con $p = 0.4$: (a) campioni di 25, (b) campioni di 100. Ogni barra copre un intervallo di ampiezza 0.04.
:::

## La distribuzione campionaria

::: definition def:sdi-sampling-distribution (Distribuzione campionaria)
Fissiamo una popolazione, una dimensione $n$ e un modo di estrarre un campione casuale. Una statistica calcolata dal campione è allora una variabile casuale. La sua distribuzione di probabilità è la **distribuzione campionaria** della statistica.
:::

L'istogramma di una simulazione con molti campioni è vicino alla distribuzione campionaria, così come la frequenza relativa di un evento è vicina alla sua probabilità dopo molte prove. Per la proporzione campionaria non serve nessuna simulazione, perché conosciamo esattamente la distribuzione: $\hat{p} = \frac{X}{n}$, e $X$ è binomiale. Quindi $\hat{p}$ assume il valore $\frac{k}{n}$ con probabilità $\binom{n}{k}p^k(1 - p)^{n - k}$. La simulazione ci permette di vedere questa distribuzione, e funziona anche per statistiche la cui distribuzione è difficile da calcolare.

::: example ex:sdi-small-exact (Una distribuzione campionaria a mano)
Sia $p = 0.4$ e $n = 3$. Allora $\hat{p}$ assume i valori $0, \frac13, \frac23, 1$ con probabilità
$$ 0.6^3 = 0.216, \quad 3 \cdot 0.4 \cdot 0.6^2 = 0.432, \quad 3 \cdot 0.4^2 \cdot 0.6 = 0.288, \quad 0.4^3 = 0.064 . $$
La loro somma è 1. Il valore atteso di $\hat{p}$ è $\frac{0.432 + 2 \cdot 0.288 + 3 \cdot 0.064}{3} = \frac{1.2}{3} = 0.4$, che è $p$. Nessun campione di 3 può dare $\hat{p} = 0.4$, ma in media $\hat{p}$ dà esattamente il valore giusto.
:::

::: pitfall
La distribuzione campionaria non è la distribuzione dei dati in un singolo campione. I dati di un campione di 25 studenti sono una lista di 25 zeri e uni. La distribuzione campionaria riguarda i valori di $\hat{p}$ su tutti i campioni possibili. Chiediti sempre: «la distribuzione di che cosa?»
:::

::: check chk:sdi-simulation
1. In una simulazione di campioni di 25 da una popolazione con $p = 0.4$, quale risultato è più sorprendente: $\hat{p} = 0.44$ oppure $\hat{p} = 0.76$? Usa la @fig:sdi-simulate.
2. Scrivi la formula per una cella di un foglio di calcolo che simula un lancio di dado, con 1 per un sei e 0 per gli altri risultati.
3. Sia $p = 0.5$ e $n = 2$. Dai la distribuzione campionaria di $\hat{p}$.
:::
