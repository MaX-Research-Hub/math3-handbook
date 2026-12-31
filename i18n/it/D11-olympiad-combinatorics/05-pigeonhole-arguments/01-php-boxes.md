---
title: Di nuovo i cassetti
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/01-php-boxes.md
source_hash: "278a67e6"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 di D1 ha enunciato il principio come un fatto sulle funzioni. Se $f \colon A \to B$ è una funzione tra insiemi finiti e $\lvert A \rvert > \lvert B \rvert$, allora due elementi diversi di $A$ hanno la stessa immagine (@thm:pigeonhole). Nella forma generale, $m$ oggetti in $n$ cassetti mettono almeno $\lceil m/n \rceil$ oggetti in qualche cassetto (@thm:pigeonhole-general). Qui gli elementi di $A$ sono gli oggetti, gli elementi di $B$ sono i cassetti e $f$ indica in quale cassetto finisce ogni oggetto.

Una dimostrazione con il principio risponde a tre domande.

1. Quali sono gli oggetti? Sono le cose di cui vogliamo due: due numeri, due sottoinsiemi, due punti.
2. Quali sono i cassetti? Due oggetti nello stesso cassetto devono dare ciò che il problema chiede. Questa è la parte difficile.
3. Perché gli oggetti sono più dei cassetti? Questo è un conteggio, spesso degli uni e degli altri.

## Cassetti che contengono coppie

Un cassetto non deve contenere per forza un solo valore. Un cassetto può contenere due valori che lavorano insieme, come nell'esempio successivo.

::: example ex:php-sum-difference (Somma o differenza)
Tra sette interi qualsiasi, ce ne sono due la cui somma o differenza è divisibile per 10. Gli oggetti sono i sette interi. Ordiniamoli secondo i resti modulo 10 in sei cassetti:
$$ \{0\}, \quad \{5\}, \quad \{1, 9\}, \quad \{2, 8\}, \quad \{3, 7\}, \quad \{4, 6\} . $$
Sette interi in sei cassetti mettono due interi $a$ e $b$ nello stesso cassetto. Se $a$ e $b$ hanno lo stesso resto, allora $10$ divide $a - b$. Se hanno i resti $r$ e $10 - r$, allora $10$ divide $a + b$. Sei interi non bastano: in $0, 1, 2, 3, 4, 5$ ogni somma di due elementi è compresa tra 1 e 9, e così pure ogni differenza.
:::

Con dieci cassetti, uno per ogni resto, il ragionamento richiede undici interi. Le coppie $\{r, 10 - r\}$ fanno ciascuna il lavoro di due cassetti, perché una somma va bene quanto una differenza. Una buona scelta di cassetti sfrutta tutto ciò che il problema permette.

## Sottoinsiemi con somme uguali

Il problema seguente era il primo delle Olimpiadi del 1972, e il Capitolo 4 di D1 ne ha risolto una versione con i numeri da 1 a 100 (@ex:pig-equal-sums).

::: proposition prop:php-equal-sums (IMO 1972, Problema 1)
Da un insieme qualsiasi di dieci numeri distinti a due cifre si possono scegliere due sottoinsiemi non vuoti e disgiunti con la stessa somma [@imo1972].
:::

::: proof
Gli oggetti sono i $2^{10} - 1 = 1023$ sottoinsiemi non vuoti dei dieci numeri. Il cassetto di un sottoinsieme è la sua somma. Un numero a due cifre è almeno 10, e i dieci numeri sono al più $90, 91, \dots, 99$, quindi ogni somma è compresa tra 10 e
$$ 90 + 91 + \dots + 99 = 945 . $$
Questo dà $945 - 10 + 1 = 936$ cassetti per 1023 oggetti. Quindi due sottoinsiemi diversi $S$ e $T$ hanno la stessa somma. Togliamo gli elementi comuni: gli insiemi $S \setminus T$ e $T \setminus S$ sono disgiunti e le loro somme sono uguali, poiché abbiamo tolto gli stessi numeri da entrambe le somme. Se $S \setminus T$ fosse vuoto, allora $S$ sarebbe una parte di $T$, e $T \setminus S$ sarebbe un insieme non vuoto di numeri positivi con somma 0, dato che $S \ne T$. Questo è impossibile, quindi $S \setminus T$ non è vuoto e allo stesso modo $T \setminus S$ non è vuoto.
:::

::: lean prop:php-equal-sums
:::

L'ultimo passo è importante. Due sottoinsiemi con somme uguali possono sovrapporsi, e il problema chiede che siano disgiunti. Togliere la parte comune mantiene le somme uguali e mantiene entrambi gli insiemi non vuoti.

## La dimostrazione come programma

La dimostrazione è una ricerca. Esamina i sottoinsiemi non vuoti uno alla volta e conserva una tabella delle somme incontrate finora. Poiché ci sono al più 936 somme, una somma deve ripetersi al più tardi al 937° sottoinsieme. Il programma examples/D11/subsetsum codifica ogni sottoinsieme come una maschera: il bit $i$ della maschera vale 1 quando l'$i$-esimo numero appartiene al sottoinsieme.

```go file=examples/D11/subsetsum/subsetsum.go region=equalsums
seen := map[int]uint{} // a sum, and the first subset with that sum
for mask := uint(1); mask < 1<<len(nums); mask++ {
    looked++
    s := Sum(nums, mask)
    if old, found := seen[s]; found {
        common := old & mask
        return old &^ common, mask &^ common, looked, true
    }
    seen[s] = mask
}
return 0, 0, looked, false
```

L'operazione `old & mask` dà gli elementi comuni, e `&^` li toglie. Sui numeri della @fig:php-opening, il programma si ferma al 32° sottoinsieme, l'insieme $\{57\}$, perché il 17° sottoinsieme era $\{12, 45\}$ con la stessa somma 57. La dimostrazione promette una ripetizione entro 937 sottoinsiemi. I test eseguono il programma su 5000 insiemi casuali di dieci numeri a due cifre, e il numero massimo di sottoinsiemi necessari è stato 144. La stima della dimostrazione è ben lontana dal valore vero, e le barre della @fig:php-opening mostrano il perché: la maggior parte delle somme compare più volte.

## Quando il conteggio non funziona

Con nove numeri a due cifre ci sono $2^9 - 1 = 511$ sottoinsiemi non vuoti. Le loro somme possono arrivare a $91 + 92 + \dots + 99 = 855$, quindi possono esserci più cassetti che oggetti, e la dimostrazione non dice niente. Il conteggio che fallisce non dice che l'enunciato è falso: è solo uno strumento. Con otto numeri, però, l'enunciato è falso. I numeri
$$ 55, \ 75, \ 86, \ 92, \ 95, \ 97, \ 98, \ 99 $$
hanno 255 sottoinsiemi non vuoti con 255 somme diverse, e il programma lo conferma: esamina tutti i 255 sottoinsiemi e non restituisce alcuna coppia. Gli insiemi con tutte le somme dei sottoinsiemi diverse sono rari e difficili da trovare, e l'@exr:php-distinct-sums chiede perché i numeri di un insieme così non possono essere troppo piccoli.

La lezione per i problemi è: conta prima di dimostrare. Se gli oggetti superano i cassetti di un buon margine, una scelta più grossolana dei cassetti può funzionare comunque. Se il conteggio è stretto, i cassetti vanno scelti con cura, come nelle sezioni seguenti.

::: check chk:php-boxes
1. Trova sette interi per i quali l'unica coppia nell'@ex:php-sum-difference proviene dal cassetto $\{5\}$.
2. Nella dimostrazione della @prop:php-equal-sums, perché una somma è almeno 10 e al più 945?
3. Scrivi 17 e 32 in base 2, e verifica che le maschere 17 e 32 corrispondano ai sottoinsiemi $\{12, 45\}$ e $\{57\}$ dei numeri della @fig:php-opening.
:::
