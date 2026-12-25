---
title: Valori anomali e scelta di un indice di posizione centrale
source: content/S13-data-and-chance/03-mean-median-mode/04-mid-outliers.md
source_hash: "9994a72a"
translator: agent
reviewed_by: ""
---

Minh misura il tempo che impiega per andare a scuola in 9 giorni: 6, 7, 7, 8, 8, 8, 9, 9 e 10 minuti. La media è 8 minuti, e la mediana è 8 minuti. L'ultimo giorno una strada è chiusa, e il tragitto dura 46 minuti invece di 10. La @fig:mid-outlier mostra che cosa fa questo solo giorno ai due indici di posizione centrale.

::: figure fig:mid-outlier {fig=s13-mid-outlier width=1}
I tempi di Minh in 9 giorni. In alto: la media e la mediana sono entrambe 8. In basso: l'ultimo tempo è 46 invece di 10. La mediana resta 8, e la media passa a 12.
:::

## Valori lontani dagli altri

::: definition def:mid-outlier (Valore anomalo) {lean="none: the school name for a data value that lies far from the other values; the book gives a rule for far in Chapter 5"}
Un **valore anomalo** è un dato così lontano dagli altri da non seguire il loro andamento.
:::

Il tempo di 46 minuti è un valore anomalo. Nel Capitolo 5 diamo una regola che stabilisce quando un valore è abbastanza lontano da essere anomalo. Per ora giudichiamo a occhio, da un diagramma a punti.

Un valore anomalo fa nascere una domanda, come nel Capitolo 2. Può essere un errore, per esempio 46 scritto al posto di 4.6. Allora lo correggiamo. Oppure può essere reale, come la strada chiusa di Minh. Allora lo teniamo, e spieghiamo che cosa è successo.

::: proposition prop:mid-outlier (Un valore anomalo sposta la media ma non la mediana)
I dati hanno $n \geq 3$ valori. Quando il valore massimo aumenta di $d$, la media aumenta di $\dfrac{d}{n}$, e la mediana non cambia.
:::

::: proof
La somma dei dati aumenta di $d$, quindi la media, cioè la somma divisa per $n$, aumenta di $\dfrac{d}{n}$. Il valore massimo resta il massimo, quindi resta al posto $n$, e gli altri valori mantengono i loro posti. La mediana usa solo i posti centrali: il posto $\dfrac{n + 1}{2}$ quando $n$ è dispari, e i posti $\dfrac{n}{2}$ e $\dfrac{n}{2} + 1$ quando $n$ è pari. Per $n \geq 3$, questi posti sono tutti minori di $n$. Quindi la mediana usa gli stessi valori di prima, e non cambia.
:::

Per Minh, $n = 9$ e $d = 46 - 10 = 36$. La media aumenta di $36 \div 9 = 4$, da 8 a 12. La mediana resta 8. Diciamo che la mediana è resistente ai valori anomali, e la media no.

::: example ex:mid-not-outlier (Un controesempio: il valore massimo in una coda)
Nell'esempio della paghetta all'inizio del capitolo, 25 è il valore massimo dei primi nove importi. Ma è solo 5 in più di 20, e i valori da 5 a 25 si susseguono senza salti. Il valore 25 segue l'andamento, quindi non è un valore anomalo. Il valore 120 lo è.
:::

## Forma e centro

Con dati simmetrici, la media e la mediana coincidono.

::: proposition prop:mid-symmetric (La media di dati simmetrici)
Se i dati sono simmetrici rispetto al valore $c$, allora la loro media è $c$.
:::

::: proof
Per ogni numero $d > 0$, i valori $c - d$ e $c + d$ hanno la stessa frequenza, diciamo $f$. La somma di questi $2 \times f$ valori è $f \times (c - d) + f \times (c + d) = 2 \times f \times c$, come se ciascuno fosse $c$. I valori uguali a $c$ sono già $c$. Quindi la somma di tutti gli $n$ dati è $n \times c$, e la media è $n \times c \div n = c$.
:::

In un esercizio dimostrerai che anche la mediana di dati simmetrici è $c$. Con dati asimmetrici, la media e la mediana si separano, come nella @fig:mid-shapes. I pochi valori grandi di una coda a destra trascinano la media verso destra, come fa un valore anomalo. La mediana non li segue. Quindi per dati asimmetrici a destra, la media è di solito più grande della mediana.

::: figure fig:mid-shapes {fig=s13-mid-shapes width=1}
La media e la mediana per tre forme. (a) Simmetrici: entrambe valgono 5. (b) Asimmetrici a destra: la media 3.55 è a destra della mediana 3. (c) Asimmetrici a sinistra: la media 6.45 è a sinistra della mediana 7.
:::

## Scegliere un indice di posizione centrale

Ogni indice risponde a una domanda diversa.

- La media risponde a: se il totale fosse diviso in parti uguali, quanto toccherebbe a ciascuno? Usala quando conta il totale, e quando i dati non hanno valori anomali né code lunghe.
- La mediana risponde a: quanto ha il membro centrale del gruppo? Usala per dati asimmetrici e per dati con valori anomali, come i prezzi delle case o la paghetta.
- La moda risponde a: quale valore compare più spesso? Usala per dati qualitativi, e quando conta il valore più comune, come i numeri di scarpa in un negozio.

::: example ex:mid-choose (Scegliere per la paghetta)
Quale indice di posizione centrale descrive meglio la paghetta all'inizio del capitolo?

Passo 1. Guarda la forma nella @fig:mid-opening. Nove valori vanno da 5 a 25, e un valore, 120, è un valore anomalo.

Passo 2. La media, 25, è alzata dal valore anomalo. Otto alunni su dieci prendono meno di 25.

Passo 3. La mediana, 15, sta al centro della lista ordinata. Descrive un alunno tipico, quindi scegliamo la mediana. Possiamo anche indicare la media, e dire che un alunno prende molto più degli altri.
:::

::: pitfall pit:mid-mean-skewed (La media di dati asimmetrici come valore tipico)
Un giornale scrive: «Il prezzo medio di un appartamento in questa via è di 900 000 monete.» La maggior parte degli appartamenti costa circa 300 000 monete, ma due appartamenti grandi costano diversi milioni. La media è vera, ma un lettore pensa che sia il prezzo di un appartamento tipico. Con dati asimmetrici, indica la mediana, oppure tutte e due.
:::

::: check chk:mid-outliers
1. I dati sono 4, 5, 5, 6, 30. Calcola la media e la mediana. Quale valore è anomalo?
2. Nella domanda 1, il 30 è scritto per errore al posto di 3. Calcola la media e la mediana dopo la correzione.
3. I dati sono simmetrici rispetto a 7, e ci sono 11 valori. Quanto vale la loro media?
4. Quale indice di posizione centrale useresti per il reddito delle famiglie di una città? Perché?
:::
