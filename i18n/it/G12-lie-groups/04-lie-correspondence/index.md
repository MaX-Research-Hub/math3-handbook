---
title: La corrispondenza di Lie
source: content/G12-lie-groups/04-lie-correspondence/index.md
source_hash: "80214a25"
translator: agent
reviewed_by: ""
---

Tieni un vassoio sulla mano appoggiata e fallo ruotare una volta attorno all'asse verticale, di $360°$. Il vassoio è tornato com'era, ma il braccio è attorcigliato. Ruotalo ancora una volta nello stesso senso, e il braccio può tornare disteso. Il laccio di un giro completo non si può ridurre a punto in $SO(3)$, mentre quello di due giri completi si può. La @fig:lcor-opening mostra i due lacci e le curve che stanno sopra di essi in $SU(2)$.

::: figure fig:lcor-opening {fig=g12-lcor-opening width=1.0}
(a) Un disco ruota da $0°$ a $720°$ attorno al proprio asse. Il segno è in alto a $0°$, $360°$ e $720°$. (b) Il quaternione unitario $\cos(\theta/2) + \sin(\theta/2)k$ corrispondente alla rotazione di $\theta$. Dopo $360°$ si trova in $-1$, e solo dopo $720°$ torna in $1$.
:::

I gruppi $SO(3)$ e $SU(2)$ hanno la stessa algebra di Lie, e un'algebra di Lie non sa nulla di questi lacci. Quanto di un gruppo possiamo recuperare dalla sua algebra? La risposta ha tre parti. Ogni sott'algebra proviene da esattamente un sottogruppo connesso. Ogni omomorfismo di algebras proviene da un omomorfismo di gruppi, se i lacci nel primo gruppo si possono ridurre a punto. E ogni algebra di Lie proviene da un gruppo.

La Sezione 4.1 esamina $SU(2)$ e $SO(3)$. La Sezione 4.2 costruisce il sottogruppo connesso di una sott'algebra. La Sezione 4.3 fa del rivestimento universale di un gruppo un gruppo, e la Sezione 4.4 integra gli omomorfismi. La Sezione 4.5 riguarda il terzo teorema di Lie ed elenca tutti i gruppi connessi con una data algebra. La Sezione 4.6 determina i gruppi di spin fino a dimensione $6$. Il gruppo della Sezione 4.7 non è un gruppo di matrici. La Sezione 4.8 passa tra $SU(n)$ e $SL(n, \mathbb{C})$, e la Sezione 4.9 calcola sollevamenti e numeri di avvolgimento.

## Obiettivi

Dopo questo capitolo potrai:

- descrivere il sottogruppo di Lie connesso che appartiene a una sott'algebra;
- calcolare il nucleo del rivestimento universale di un gruppo di Lie e ricavarne il gruppo fondamentale;
- decidere se un omomorfismo di algebras di Lie proviene da un omomorfismo di gruppi di Lie;
- elencare tutti i gruppi di Lie connessi con una data algebra di Lie;
- usare i rivestimenti di $SO(3)$, $SO(4)$, $SO(5)$, $SO(6)$ e $SO(1, 3)_0$;
- calcolare il sollevamento di un cammino di rotazioni e il numero di avvolgimento di un cammino chiuso in $SL(2, \mathbb{R})$.

## Prerequisiti

Dai Capitoli 1 e 2: i gruppi classici, rango costante, $\operatorname{Ad}$, prodotti semidiretti e il prodotto $X * Y$. Dal Capitolo 3: sottogruppi di Lie, quozienti, la decomposizione polare e i gruppi fondamentali dei gruppi classici. Da G4: le distribuzioni nel Capitolo 11 e i quaternioni nella Sezione 12.7. Da G5: i rivestimenti nel Capitolo 4. Da A9: algebras di Lie semisemplici e risolubili.
