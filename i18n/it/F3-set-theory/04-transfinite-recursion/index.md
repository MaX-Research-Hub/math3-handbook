---
title: Induzione e ricorsione transfinita
source: content/F3-set-theory/04-transfinite-recursion/index.md
source_hash: "b1d6f581"
translator: agent
reviewed_by: ""
---

L'induzione sui numeri naturali procede un passo alla volta: da $0$ a $1$, da $1$ a $2$, e così via. Sugli ordinali questo non basta. L'ordinale $\omega$ viene dopo tutti i numeri naturali, ma non è il successore di nessuno di essi. Un'induzione sugli ordinali richiede un terzo caso, quello limite, e la @fig:tfr-opening mostra i tre casi sulla retta degli ordinali.

::: figure fig:tfr-opening {fig=f3-tfr-opening width=0.95}
Gli ordinali fino a $\omega \cdot 2$. Un'induzione o una ricorsione transfinita ha tre casi. Parte da $0$. Passa da ogni ordinale al suo successore, come da $\omega + 1$ a $\omega + 2$. In un limite come $\omega$, usa in una volta tutti gli ordinali sotto il limite, poiché nessun ordinale lo precede immediatamente.
:::

Questo capitolo dimostra i due principi che corrispondono ai tre casi. L'induzione transfinita dimostra un enunciato per tutti gli ordinali. La ricorsione transfinita definisce una funzione su tutti gli ordinali, ogni valore a partire dai valori che lo precedono. Entrambi i principi valgono per qualsiasi relazione ben fondata, cioè una relazione in cui ogni insieme non vuoto ha un elemento minimale. L'appartenenza è una relazione di questo tipo, per l'assioma di fondazione.

Il teorema di ricorsione è lo strumento che il resto del libro usa più spesso. Il Capitolo 5 definisce la somma, il prodotto e la potenza di ordinali per ricorsione. Il Capitolo 10 definisce gli stadi $V_\alpha$ della gerarchia cumulativa e il rango di un insieme nello stesso modo. Questo capitolo dà anche due prime applicazioni. Una funzione normale sugli ordinali ha punti fissi, e il primo punto fisso di $\alpha \mapsto \omega + \alpha$ è $\omega^2$. Una relazione ben fondata che distingue i suoi punti tramite i loro predecessori è una copia dell'appartenenza su un insieme transitivo: questo è il collasso di Mostowski.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare enunciati su tutti gli ordinali per induzione transfinita, con un caso o con tre casi;
- distinguere le relazioni ben fondate da quelle che non lo sono, e calcolare i ranghi di una relazione ben fondata finita;
- enunciare e dimostrare il teorema di ricorsione transfinita, e indicare dove usa il rimpiazzamento;
- definire funzioni sugli ordinali per ricorsione con tre casi;
- dimostrare che una funzione normale ha punti fissi arbitrariamente grandi, e trovare il primo punto fisso di $\alpha \mapsto \omega + \alpha$;
- costruire il collasso di Mostowski di una relazione estensionale finita, a mano e con un programma;
- leggere la ricorsione ben fondata e le funzioni normali in Mathlib.

## Prerequisiti

Ti serve il Capitolo 3: buoni ordinamenti, segmenti iniziali, ordinali di von Neumann e i tre tipi di ordinali (@def:wo-well-order, @def:wo-ordinal, @prop:wo-three-kinds). Dal Capitolo 1 ti servono le classi, il rimpiazzamento e la fondazione (@def:zfc-class, @def:zfc-replacement, @def:zfc-foundation). Dal Capitolo 2 ti serve il teorema di ricorsione su $\omega$ (@thm:zrel-recursion), che questo capitolo estende. Da F1 ti serve l'induzione forte (@thm:strong-induction). La Sezione 4.7 usa il Lean della Sezione 3.8.
