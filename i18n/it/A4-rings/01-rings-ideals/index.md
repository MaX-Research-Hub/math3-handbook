---
title: Anelli, ideali e omomorfismi
source: content/A4-rings/01-rings-ideals/index.md
source_hash: "ddd965b8"
translator: agent
reviewed_by: ""
---

Scrivi la tabella moltiplicativa dell'orologio a dodici ore, $\mathbb{Z}/12$, come nella @fig:rng-opening. Alcune righe contengono un $1$: i numeri $1$, $5$, $7$ e $11$ hanno un inverso. Altre righe contengono uno $0$ lontano dalla prima colonna: $3 \cdot 4 = 0$ e $2 \cdot 6 = 0$, benché nessuno dei due fattori sia $0$. Ogni riga non nulla è di un tipo o dell'altro, e nessuna è di entrambi i tipi. Gli interi non hanno prodotti di questo genere, e i razionali hanno inversi per tutti i numeri non nulli. L'orologio si trova in mezzo fra i due.

::: figure fig:rng-opening {fig=a4-rng-opening width=0.75}
La tabella moltiplicativa di $\mathbb{Z}/12$. Le intestazioni degli elementi invertibili $1, 5, 7, 11$ hanno una tinta e le intestazioni dei divisori dello zero $2, 3, 4, 6, 8, 9, 10$ un'altra. Una casella che contiene $0$ è scura, e una casella che contiene $1$ è cerchiata. Ogni casella cerchiata si trova nella riga di un elemento invertibile, e ogni riga non nulla senza caselle cerchiate ha una casella scura lontano dalla colonna dello $0$.
:::

Un anello è un insieme dotato di un'addizione e di una moltiplicazione che soddisfano le regole abituali dell'aritmetica, forse tranne $ab = ba$ e l'esistenza degli inversi. Gli interi, gli interi modulo $n$, i polinomi, le matrici quadrate e le funzioni reali sono tutti anelli. A3 ha studiato un'operazione alla volta. Questo volume studia due operazioni legate dalla legge distributiva, e il legame produce fenomeni nuovi: i divisori dello zero, gli elementi invertibili e gli ideali, che hanno il ruolo che i sottogruppi normali hanno per i gruppi.

Il capitolo enuncia gli assiomi e raccoglie gli esempi. Poi studia gli elementi speciali di un anello, i sottoanelli, le applicazioni che conservano entrambe le operazioni e gli ideali. Si conclude con un primo uso degli ideali: un anello commutativo è un campo esattamente quando non ha altri ideali oltre ai due ovvi.

## Obiettivi

Dopo questo capitolo sei in grado di:

- verificare se un insieme con due operazioni è un anello, e dedurre dagli assiomi regole come $0a = 0$ e $(-a)b = -(ab)$;
- calcolare in $\mathbb{Z}/n$, in anelli di matrici, in anelli di polinomi, in $\mathbb{Z}[i]$ e nei quaternioni;
- trovare gli elementi invertibili, i divisori dello zero, gli elementi nilpotenti e gli elementi idempotenti di un anello come $\mathbb{Z}/n$;
- verificare se un sottoinsieme è un sottoanello o un ideale, e se un'applicazione è un omomorfismo di anelli;
- trovare il nucleo e l'immagine di un omomorfismo di anelli;
- trovare gli ideali di $\mathbb{Z}$ e di $\mathbb{Z}/n$, e formare la somma, il prodotto e l'intersezione di due ideali;
- decidere quando un anello è un campo a partire dai suoi ideali.

## Prerequisiti

Da F1 ti servono le [[equivalence-relation|relazioni di equivalenza]] (Capitolo 6), la [[divides|divisibilità]], il [[greatest-common-divisor|massimo comune divisore]] e l'[[extended-euclidean-algorithm|algoritmo di Euclide esteso]] (Capitolo 8), le [[residue-class|classi di resto]] e le [[congruence|congruenze]] (Capitolo 9). Da A1 ti servono il [[matrix-product|prodotto di matrici]] (Capitolo 3), i [[field|campi]] (Capitolo 4) e il [[determinant|determinante]] (Capitolo 7). Da A3 ti servono i [[group|gruppi]] e i [[abelian-group|gruppi abeliani]] (Capitolo 1), i [[subgroup|sottogruppi]] (Capitolo 2), gli [[group-homomorphism|omomorfismi]] e i loro [[group-kernel|nuclei]] (Capitolo 3), e l'[[class-equation|equazione delle classi]] (Capitolo 4) per un esercizio.
