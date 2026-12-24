---
title: "Palline che rimbalzano e dosi ripetute"
source: content/S20-sequences-and-series/11-infinite-geometric-series/04-igs-bounce.md
source_hash: "91ce5381"
translator: agent
reviewed_by: ""
---

Nel Capitolo 4 una pallina cade da 2 m e dopo ogni rimbalzo sale a $\frac34$ dell'altezza da cui è caduta. Nel modello rimbalza per sempre. Percorre una distanza infinita? Rimbalza per un tempo infinito?

## La distanza della pallina

::: example ex:igs-ball (14 metri)
La pallina cade per 2 m. Poi sale di 1.5 m e ricade di 1.5 m, sale di 1.125 m e ricade di 1.125 m, e così via. Ogni altezza dopo la prima caduta viene contata due volte. Le altezze $1.5, 1.125, \dots$ formano una serie geometrica con $a = 1.5$ e $r = \frac34$, quindi la distanza totale è (@fig:igs-bounce)
$$ 2 + 2\left(1.5 + 1.125 + \dots\right) = 2 + 2 \cdot \frac{1.5}{1 - \frac34} = 2 + 2 \cdot 6 = 14 \text{ m}. $$
:::

::: figure fig:igs-bounce {fig=s20-igs-bounce width=0.95}
L'altezza della pallina in funzione del tempo, per i primi otto rimbalzi. Ogni arco è alto $\frac34$ del precedente e lungo circa $0.87$ volte quello precedente. La pallina percorre in tutto 14 m e i rimbalzi terminano dopo circa $8.9$ s.
:::

La prima caduta non viene contata due volte, quindi non porre $a = 2$ nella formula per il percorso totale. Un modo sicuro è scrivere le prime distanze, $2 + 1.5 + 1.5 + 1.125 + 1.125 + \dots$, e riconoscervi la serie geometrica.

## Il tempo dei rimbalzi

Dalla fisica sappiamo che una pallina che cade da ferma da un'altezza di $h$ metri impiega $\sqrt{2h/g}$ secondi, con $g \approx 9.8$ m/s², se trascuriamo la resistenza dell'aria. Impiega lo stesso tempo a salire di $h$ metri dopo un rimbalzo. Ogni altezza è $\frac34$ della precedente, quindi ogni tempo è il precedente moltiplicato per $q = \sqrt{3/4} \approx 0.866$.

::: example ex:igs-ball-time (I rimbalzi terminano)
La prima caduta richiede $t_0 = \sqrt{4/9.8} \approx 0.639$ s. Ogni rimbalzo successivo richiede il doppio del tempo di una caduta, e i rimbalzi richiedono $2t_0q$, $2t_0q^2$, e così via. Il tempo totale è
$$ t_0 + 2t_0\left(q + q^2 + \dots\right) = t_0\left(1 + \frac{2q}{1 - q}\right) \approx 0.639 \cdot 13.93 \approx 8.9 \text{ s}. $$
:::

Quindi nel modello la pallina rimbalza un numero infinito di volte in meno di 9 s, e poi resta ferma. La ragione $q \approx 0.866$ è vicina a 1, quindi le somme dei tempi si stabilizzano lentamente, ma ha una somma perché $q < 1$. Una pallina reale si ferma prima, perché per i rimbalzi molto piccoli il modello non è più valido.

## Dosi ripetute

Il corpo elimina un farmaco lentamente. Supponiamo che un paziente assuma 80 mg ogni mattina e che in un giorno il corpo elimini la metà del farmaco presente. Dopo la prima dose ci sono 80 mg. Dopo la seconda ci sono $40 + 80 = 120$ mg, dopo la terza $60 + 80 = 140$ mg, e così via (@fig:igs-dose).

::: figure fig:igs-dose {fig=s20-igs-dose width=0.95}
La massa del farmaco nel corpo nell'arco di dieci giorni, con 80 mg ogni mattina e la metà eliminata in un giorno. Ogni salto è una dose. I massimi $80, 120, 140, \dots$ si avvicinano alla linea tratteggiata a 160 mg, e i minimi prima di ogni dose si avvicinano a 80 mg.
:::

Subito dopo la dose del giorno $n$, il corpo contiene la nuova dose, metà della dose precedente, un quarto di quella prima ancora, e così via fino alla prima dose. Quindi contiene $80\left(1 + \frac12 + \dots + \frac{1}{2^{n-1}}\right)$ mg. Sono le somme parziali di una serie geometrica con somma $\frac{80}{1 - \frac12} = 160$.

::: proposition prop:igs-dose (Il livello con dosi ripetute)
Si assume una dose $D$ a intervalli di tempo uguali e, in ogni intervallo, l'organismo conserva la frazione $f$ del farmaco, con $0 < f < 1$. Allora subito dopo la $n$-esima dose l'organismo contiene $D \cdot \frac{1 - f^n}{1 - f}$. Queste quantità crescono, restano minori di $\frac{D}{1 - f}$ e si avvicinano a questo valore quanto si vuole. Subito prima di ogni dose l'organismo contiene $f$ volte la quantità dopo la dose precedente.
:::

::: proof
Subito dopo la dose $n$, la dose $n$ è presente per intero. La dose $n - 1$ è nel corpo da un intervallo, quindi ne resta $fD$, e la dose $n - k$ è nel corpo da $k$ intervalli, quindi ne resta $f^kD$. La somma è $D\left(1 + f + \dots + f^{n-1}\right) = D \cdot \frac{1 - f^n}{1 - f}$ per il @thm:gsm-sum. Poiché $0 < f^n < 1$ e $f^n$ diminuisce al crescere di $n$, le quantità crescono e restano minori di $\frac{D}{1 - f}$. Lo scarto $\frac{Df^n}{1 - f}$ diventa minore di ogni numero positivo per il @thm:gsq-size.
:::

Il Capitolo 7 trova lo stesso livello in un altro modo. La quantità dopo ogni dose segue la regola $a_{n+1} = fa_n + D$, e il suo punto fisso è $p = \frac{D}{1 - f}$ (@prop:rcs-linear). La regola ricorsiva guarda un giorno alla volta. La serie prende ogni dose e la segue nei giorni.

::: example ex:igs-loading (Una prima dose più grande)
Si vuole un livello di 300 mg subito dopo ogni dose, e il corpo conserva $f = 0.4$ del farmaco in un intervallo tra le dosi. La dose deve essere $D = 300(1 - 0.4) = 180$ mg. Con 180 mg fin dall'inizio, il livello si avvicina ai 300 mg solo lentamente: 180, 252, 280.8, e così via. Una prima dose di 300 mg dà subito il livello desiderato: dopo un intervallo resta $0.4 \cdot 300 = 120$ mg, e $120 + 180 = 300$ mg di nuovo.
:::

::: check chk:igs-bounce
1. Una pallina cade da 3 m e dopo ogni rimbalzo risale al 60% dell'altezza. Trova la distanza totale.
2. Nel modello delle dosi, si assumono 50 mg ogni 8 ore, e dopo 8 ore ne resta il 70%. A quale livello tendono le quantità dopo ogni dose? A quale livello tendono le quantità prima di ogni dose?
:::
