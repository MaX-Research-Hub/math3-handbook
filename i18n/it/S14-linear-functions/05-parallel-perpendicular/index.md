---
title: "Rette parallele e perpendicolari"
source: content/S14-linear-functions/05-parallel-perpendicular/index.md
source_hash: "ab59b6f0"
translator: agent
reviewed_by: ""
---

Un urbanista disegna su una griglia un nuovo quartiere di una città. La @fig:ppl-opening mostra tre delle sue strade. Due strade lunghe corrono affiancate e non devono mai incontrarsi. Una strada breve le attraversa tutte e due ad angolo retto, così che gli angoli degli isolati siano retti. L'urbanista scrive l'equazione di ogni strada: $y = \tfrac{1}{2}x + 1$ e $y = \tfrac{1}{2}x - 4$ per le strade lunghe, e $y = -2x + 6$ per la strada breve. Riesce a vedere dalle equazioni che il piano è corretto?

::: figure fig:ppl-opening {fig=s14-ppl-opening width=0.6}
Tre strade su una griglia. Le due strade lunghe $y = \tfrac{1}{2}x + 1$ e $y = \tfrac{1}{2}x - 4$ non si incontrano mai. La strada breve $y = -2x + 6$ le attraversa entrambe ad angolo retto, in $(2, 2)$ e $(4, -2)$.
:::

Sì, ci riesce. Le due strade lunghe hanno la stessa pendenza $\tfrac{1}{2}$, e questo capitolo dimostra che due rette diverse con la stessa pendenza non si incontrano mai. La strada breve ha pendenza $-2$. Il prodotto tra $\tfrac{1}{2}$ e $-2$ è $-1$, e questo capitolo dimostra che due rette le cui pendenze hanno prodotto $-1$ si incontrano ad angolo retto. Quindi le pendenze ci dicono quando le rette sono parallele e quando sono perpendicolari. Con questi due fatti possiamo scrivere le equazioni di rette parallele e perpendicolari e possiamo verificare con i numeri le figure su una griglia, come rettangoli e triangoli rettangoli.

::: note {for=teachers}
Il capitolo dimostra che due rette diverse non verticali sono parallele esattamente quando hanno la stessa pendenza. La dimostrazione risolve l'equazione $m_1 x + b_1 = m_2 x + b_2$. Poi ruota un triangolo di pendenza di un angolo retto attorno a un punto, come in S12, e mostra che la retta ruotata ha pendenza $-\tfrac{1}{m}$. Questo porta al teorema che due rette non verticali sono perpendicolari esattamente quando il prodotto delle loro pendenze è $-1$. Le ultime due sezioni scrivono le rette per un punto parallele o perpendicolari a una retta data, e l'asse di un segmento, e verificano le figure su una griglia. Gli errori tipici sono prendere il reciproco della pendenza mantenendo il segno, come 2 e $\tfrac{1}{2}$, oppure cambiarne il segno senza fare il reciproco, come 2 e $-2$. Gli studenti dimenticano anche le rette verticali e orizzontali, per cui il prodotto delle pendenze non esiste.
:::

## Obiettivi

Dopo questo capitolo saprai:

- stabilire dalle equazioni se due rette sono parallele, e spiegare perché;
- trovare l'opposto del reciproco di un numero;
- stabilire dalle pendenze se due rette sono perpendicolari, e spiegare perché il prodotto delle pendenze è $-1$;
- scrivere l'equazione della retta per un punto parallela o perpendicolare a una retta data;
- trovare l'asse di un segmento;
- verificare con le pendenze se una figura su una griglia è un parallelogramma, un rettangolo o un triangolo rettangolo.

## Prima di cominciare

Dai Capitoli da 2 a 4 ti servono la [[slope-of-line|pendenza]] di una retta, la [[slope-intercept-form|forma esplicita]] $y = mx + b$ e la [[point-slope-form|forma punto-pendenza]] $y - y_1 = m(x - x_1)$. Da S5 ti serve il reciproco di una frazione. Da S12 ti servono tre fatti di geometria, che richiamiamo a parole. Due rette di un piano sono parallele quando non si incontrano mai, e sono perpendicolari quando si incontrano ad angolo retto (S12, Capitolo 1). Una rotazione attorno a un punto conserva lunghezze e angoli, e trasforma una figura in una figura congruente (S12, Capitoli 4 e 5). Per un punto passa esattamente una retta perpendicolare a una retta data (S12, Capitoli 1 e 2).
