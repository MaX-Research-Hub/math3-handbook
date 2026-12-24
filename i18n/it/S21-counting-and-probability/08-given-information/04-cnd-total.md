---
title: "La formula della probabilità totale"
source: content/S21-counting-and-probability/08-given-information/04-cnd-total.md
source_hash: "e352a642"
translator: agent
reviewed_by: ""
---

Una fabbrica ha tre macchine che producono bulloni. La macchina 1 produce metà dei bulloni, la macchina 2 il 30% e la macchina 3 il 20%. Dei bulloni della macchina 1, il 2% è difettoso. Per la macchina 2 la quota è del 3%, e per la macchina 3 è del 5%. Si prende un bullone a caso dalla produzione del giorno. Qual è la probabilità che sia difettoso? Conosciamo la risposta per ciascuna macchina. Questa sezione mette insieme le tre risposte.

## Dividere lo spazio campionario in parti

::: definition def:cnd-partition (Partizione) {lean="none: the school name for a finite family of pairwise disjoint events whose union is the whole sample space"}
Gli eventi $B_1, B_2, \dots, B_k$ formano una partizione dello spazio campionario quando sono a due a due incompatibili e la loro unione è $\Omega$. Allora ogni esito appartiene a uno solo di questi eventi.
:::

Le tre macchine danno una partizione: ogni bullone proviene da una sola macchina. Un evento $B$ e il suo complementare $B^{c}$ danno sempre una partizione con $k = 2$.

::: theorem thm:cnd-total (La formula della probabilità totale)
Sia $B_1, \dots, B_k$ una partizione di $\Omega$, con $P(B_i) > 0$ per ogni $i$. Allora per ogni evento $A$,
$$ P(A) = P(B_1) \cdot P(A \mid B_1) + P(B_2) \cdot P(A \mid B_2) + \dots + P(B_k) \cdot P(A \mid B_k). $$
:::

::: proof
Ogni esito di $A$ appartiene a uno solo dei $B_i$. Quindi $A$ è l'unione degli eventi $A \cap B_1, \dots, A \cap B_k$, e questi sono a due a due incompatibili, perché lo sono i $B_i$. Per la regola della somma,
$$ P(A) = P(A \cap B_1) + \dots + P(A \cap B_k). $$
Per la regola del prodotto, $P(A \cap B_i) = P(B_i) \cdot P(A \mid B_i)$ per ogni $i$.
:::

Questa è la **formula della probabilità totale**. A parole: la probabilità di $A$ è una media ponderata delle sue probabilità condizionate, e i pesi sono le probabilità delle parti. Quando le parti sono solo $B$ e $B^{c}$, si scrive
$$ P(A) = P(B) \cdot P(A \mid B) + P(B^{c}) \cdot P(A \mid B^{c}). $$

## L'albero della formula

In un diagramma ad albero, le parti $B_1, \dots, B_k$ sono i rami della prima fase, e $A$ è un risultato della seconda. Ogni prodotto $P(B_i) \cdot P(A \mid B_i)$ è un cammino che termina in $A$. La formula somma questi cammini.

::: example ex:cnd-bolts (Bulloni difettosi)
Per i bulloni dell'inizio, la @fig:cnd-total mostra l'albero. I cammini che terminano in «difettoso» danno
$$ P(\text{difettoso}) = 0.5 \cdot 0.02 + 0.3 \cdot 0.03 + 0.2 \cdot 0.05 = 0.010 + 0.009 + 0.010 = 0.029. $$
Quindi il 2.9% di tutti i bulloni è difettoso.
:::

::: figure fig:cnd-total {fig=s21-cnd-total width=0.8}
L'albero dei bulloni. La prima fase è la macchina, con le probabilità 0.5, 0.3 e 0.2. La seconda fase è «difettoso» o «buono», con le probabilità condizionate di ciascuna macchina. I tre cammini che terminano in «difettoso» hanno probabilità 0.010, 0.009 e 0.010, e la loro somma è 0.029.
:::

Un conteggio dei bulloni dà lo stesso numero, ed è un buon controllo. Pensiamo a 1000 bulloni. La macchina 1 ne produce 500, e il 2% di questi, 10 bulloni, è difettoso. La macchina 2 ne produce 300, con 9 difettosi. La macchina 3 ne produce 200, con 10 difettosi. Quindi 29 dei 1000 bulloni sono difettosi.

::: example ex:cnd-two-bags (Un sacchetto scelto con un dado)
Il sacchetto 1 ha 3 gettoni rossi e 1 blu. Il sacchetto 2 ha 1 gettone rosso e 2 blu. Si lancia un dado. Se esce 1 o 2, si prende un gettone dal sacchetto 1, altrimenti dal sacchetto 2. Trova la probabilità di ottenere un gettone rosso.

La partizione è «sacchetto 1» e «sacchetto 2», con probabilità $\frac{1}{3}$ e $\frac{2}{3}$. Quindi
$$ P(\text{rosso}) = \frac{1}{3} \cdot \frac{3}{4} + \frac{2}{3} \cdot \frac{1}{3} = \frac{1}{4} + \frac{2}{9} = \frac{17}{36} \approx 0.47. $$
I gettoni non sono equiprobabili. Un gettone rosso del sacchetto 2 viene estratto più spesso di un gettone rosso del sacchetto 1, quindi non basta contare i 7 gettoni.
:::

::: example ex:cnd-second-heart (La seconda carta)
Si estraggono due carte senza reinserimento. Trova la probabilità che la seconda carta sia un cuore.

Dividiamo in base alla prima carta: è un cuore oppure non è un cuore. Se lo è, 12 delle 51 carte rimaste sono cuori. Se non lo è, i cuori rimasti sono 13 su 51. Quindi
$$ P(\text{la seconda è di cuori}) = \frac{13}{52} \cdot \frac{12}{51} + \frac{39}{52} \cdot \frac{13}{51} = \frac{156 + 507}{2652} = \frac{663}{2652} = \frac{1}{4}. $$
È lo stesso valore della prima carta, come l'@ex:eql-second-card ha trovato per simmetria.
:::

::: pitfall pit:cnd-plain-mean (Una media senza pesi)
Le quote di difettosi delle tre macchine sono 2%, 3% e 5%. La loro media semplice è $\frac{2 + 3 + 5}{3} \approx 3.3\%$, ma la risposta corretta è 2.9%. La media semplice tratta le tre macchine come se producessero lo stesso numero di bulloni. La formula della probabilità totale pesa ogni quota con la probabilità della sua parte. La media semplice è corretta solo quando le parti sono equiprobabili.
:::

::: check chk:cnd-total
1. Nel 60% dei giorni di scuola non piove. L'autobus è in ritardo nel 10% dei giorni senza pioggia e nel 30% dei giorni di pioggia. Trova la probabilità che l'autobus sia in ritardo in un giorno qualsiasi.
2. Si lancia una moneta. Se esce testa, si lancia un dado; se esce croce, si lanciano due dadi. Trova la probabilità di ottenere almeno un sei.
3. Nell'@ex:cnd-two-bags, cambia la regola: si prende dal sacchetto 1 quando esce un numero pari. Trova la probabilità di rosso.
4. In una classe, il 40% degli alunni fa parte del circolo di scacchi. Tra i membri del circolo il 75% ama gli enigmi, tra gli altri il 50%. Quale frazione della classe ama gli enigmi?
:::
