---
title: Perché dimostrare?
source: content/S16-euclidean-geometry/01-what-is-a-proof/01-prf-why.md
source_hash: "32e34615"
translator: agent
reviewed_by: ""
---

L'apertura del capitolo ha mostrato una regolarità: 1, 2, 4, 8, 16. Ogni numero è il doppio del precedente, e prevedere 32 regioni per 6 punti sembra sicuro. La @fig:prf-six-points mostra due disegni con 6 punti.

::: figure fig:prf-six-points {fig=s16-prf-six-points width=0.68}
Sei punti su una circonferenza. (a) Punti in posizione generale danno 31 regioni. (b) Ai vertici di un esagono regolare, tre rette si incontrano nel centro, e ci sono solo 30 regioni.
:::

Nella parte (a) non ci sono tre rette che passano per uno stesso punto, e ci sono 31 regioni. Nella parte (b) le tre rette lunghe passano per il centro, e una piccola regione al centro è sparita: 30 regioni. Nessun disegno dà 32. Con 7 punti in posizione generale ci sono 57 regioni, lontano da 64. L'@exr:prf-regions-formula trova la vera regola.

Questo esempio insegna due cose. La prima: una regolarità che vale per cinque casi può fallire nel sesto. La seconda: un disegno può mostrare un caso speciale senza che ce ne accorgiamo. L'esagono della parte (b) sembra una scelta naturale, ed è proprio la scelta che dà una risposta diversa.

::: example ex:prf-euler-primes (Una regolarità che vale 40 volte e poi fallisce)
Calcola $n^2 + n + 41$ per $n = 0, 1, 2, 3, \dots$. I valori sono 41, 43, 47, 53, 61, 71, e così via. Ciascuno di essi è un numero primo, e la cosa continua fino a $n = 39$, dove il valore è 1601, di nuovo un primo. Funziona per quaranta casi di fila. Ma per $n = 40$,
$$ 40^2 + 40 + 41 = 40 \cdot 40 + 40 + 41 = 40 \cdot 41 + 41 = 41 \cdot 41, $$
che non è un primo. Un solo caso basta a rendere falso l'enunciato «$n^2 + n + 41$ è sempre primo». Come in S11, Capitolo 4, un caso del genere è un controesempio.
:::

## Misurare non è dimostrare

In S7 hai misurato gli angoli di triangoli di carta e hai trovato che hanno somma circa $180^\circ$. Un goniometro legge con una precisione di circa mezzo grado, quindi una somma di $179^\circ$ o $181^\circ$ rientra nell'errore. La misurazione non distingue $180^\circ$ da $180.01^\circ$. E non dice nulla sui triangoli che non abbiamo disegnato: triangoli di un chilometro, triangoli con un angolo di $0.001^\circ$. I triangoli sono infiniti, e noi possiamo misurarne solo pochi.

Nell'altra direzione, una misurazione può suggerire un fatto falso. Nell'@exr:prf-pattern-fails una congettura ben nota vale in quattro casi e poi fallisce. In geometria succede la stessa cosa: un disegno fatto con cura suggerisce che alcuni punti sono su una retta, e un disegno migliore mostra che ci sono quasi.

## Che cos'è una dimostrazione

Una *dimostrazione* di un enunciato in questo libro è un elenco di enunciati. L'ultimo è l'enunciato che vogliamo. Ogni enunciato dell'elenco ha un motivo, e un motivo è uno dei seguenti:

- i dati del problema, che l'enunciato suppone;
- un assioma: un enunciato che accettiamo senza dimostrazione;
- una definizione;
- un teorema che abbiamo già dimostrato;
- enunciati precedenti dell'elenco, con una regola di logica o di algebra.

Un *teorema* è un enunciato con una dimostrazione. Alcuni teoremi hanno altri nomi. Un lemma è un teorema che dimostriamo principalmente per usarlo nella dimostrazione di un altro. Un corollario è un teorema che segue in poche righe dal teorema che lo precede.

Gli assiomi sono il punto di partenza di ogni catena di motivi. Senza di essi dovremmo dimostrare ogni enunciato a partire da enunciati precedenti, e quelli a partire da altri ancora precedenti, senza fine. Quindi scegliamo alcuni enunciati, li chiamiamo assiomi, e li accettiamo. Questa è stata l'idea di Euclide, circa 2300 anni fa, nei suoi *Elementi* [@heath1908]. Questo libro usa otto assiomi. I primi quattro arrivano in questo capitolo, gli altri nei Capitoli 2, 3, 10 e 11.

Una dimostrazione non dipende da una figura. Disegniamo una figura per trovare la dimostrazione e per seguirla. Ma ogni passo deve venire dall'elenco di motivi qui sopra, e «si vede in figura» non è nell'elenco. La dimostrazione è allora vera per ogni figura che rispetta i dati: per un triangolo lungo e sottile come per quello sulla pagina.

::: remark rem:prf-why-bother (Perché dimostrare ciò che tutti credono?)
Alcuni teoremi di questo libro, come la somma degli angoli di un triangolo, li credi già. Le dimostrazioni servono comunque, per tre motivi. Una dimostrazione ti dice che l'enunciato è vero per tutte le figure, non solo per quelle che hai disegnato. Una dimostrazione mostra perché l'enunciato è vero, e la stessa idea spesso dimostra altri enunciati. E una dimostrazione mostra quali assiomi l'enunciato richiede. Nel Capitolo 3 scopriamo che la somma degli angoli richiede esattamente un assioma sulle rette parallele, e che esistono geometrie senza di esso, in cui la somma degli angoli è minore di $180^\circ$.
:::

::: check chk:prf-why
1. Disegna 5 punti su una circonferenza, in modo che non ci siano tre rette per uno stesso punto, e conta le regioni. Ti vengono 16?
2. Calcola $n^2 + n + 41$ per $n = 41$. È un primo?
3. «L'ho misurato» è un motivo valido in una dimostrazione? «È la definizione di punto medio»?
:::
