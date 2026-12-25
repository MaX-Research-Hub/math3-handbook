---
title: Le parti di un cerchio
source: content/S7-shapes-area-and-volume/08-around-a-circle/01-circum-parts.md
source_hash: "818c004f"
translator: agent
reviewed_by: ""
---

Hai incontrato il [[circle|cerchio]] in S1. È una linea curva chiusa, e tutti i suoi punti hanno la stessa distanza da un punto che sta nel mezzo.

## Centro, raggio e diametro

Guarda la @fig:circum-parts (a). Il punto O nel mezzo è il **centro** del cerchio. Un [[line-segment|segmento]] che va dal centro a un punto del cerchio è un **raggio** del cerchio. Quando ne hai più di uno, si dice **raggi**. Tutti i raggi di un cerchio hanno la stessa lunghezza, e anche questa lunghezza si chiama raggio. La indichiamo con $r$.

::: figure fig:circum-parts {fig=s7-circum-parts width=0.9}
(a) Il centro O e quattro raggi. Tutti i raggi hanno la stessa lunghezza. (b) Un diametro BC va da una parte all'altra del cerchio passando per il centro. È fatto di due raggi.
:::

Ora guarda la @fig:circum-parts (b). Il segmento BC va da un punto del cerchio, passando per il centro, fino alla parte opposta. È un **diametro** del cerchio. Anche la sua lunghezza si chiama diametro, e la indichiamo con $d$. Il diametro è il segmento più lungo che si può disegnare dentro il cerchio. Un piatto «largo 24 cm» ha un diametro di 24 cm.

::: proposition prop:circum-diameter (Diametro e raggio)
Il diametro di un cerchio è il doppio del raggio, e il raggio è la metà del diametro:
$$d = 2 \times r, \qquad r = d \div 2.$$
:::

::: proof (Perché funziona)
Un diametro passa per il centro O, quindi O lo divide in due parti. Ogni parte va dal centro a un punto del cerchio, quindi ogni parte è un raggio. I due raggi hanno la stessa lunghezza $r$, quindi il diametro è $r + r = 2 \times r$.
:::

::: example ex:circum-d-and-r (Dall'uno all'altro)
Una moneta ha un raggio di 1.25 cm. Il suo diametro è $2 \times 1.25 = 2.5$ cm. Un tavolo rotondo è largo 1.2 m. Questo è il suo diametro, quindi il suo raggio è $1.2 \div 2 = 0.6$ m, cioè 60 cm.
:::

## Disegnare un cerchio

Un compasso ha due gambe: una finisce con una punta e l'altra tiene una matita. Guarda la @fig:circum-draw (a). Per disegnare un cerchio di raggio 3 cm, apri il compasso in modo che la punta e la matita distino 3 cm su un righello. Appoggia la punta sulla carta, dove vuoi il centro. Poi tieni il compasso dall'alto e gira la matita tutto intorno. Non cambiare l'apertura mentre giri.

::: figure fig:circum-draw {fig=s7-circum-draw width=0.9}
(a) Un compasso aperto di 3 cm. La punta resta nel centro e la matita gira intorno. (b) Un picchetto, uno spago e una matita fanno la stessa cosa per un cerchio grande.
:::

Il compasso funziona perché la distanza tra la punta e la matita non cambia. Quindi ogni punto che la matita disegna dista 3 cm dal centro, ed è proprio questo che fa un cerchio.

Per un cerchio grande, come un'aiuola in un giardino, un compasso è troppo piccolo. Guarda la @fig:circum-draw (b). Pianta un picchetto o un bastoncino nel centro. Lega uno spago al picchetto, e all'altro capo lega una matita o un bastoncino. Tieni lo spago teso e fai tutto il giro. La lunghezza dello spago dal picchetto alla matita è il raggio.

## Trovare il centro

Un cerchio di carta non ha un segno nel centro. Puoi trovare il centro piegandolo. Nel Capitolo 4 hai visto che ogni retta che passa per il centro di un cerchio è un asse di simmetria. Quindi, se pieghi un cerchio a metà in modo che le due parti combacino, la piega passa per il centro. La piega è un diametro. Guarda la @fig:circum-fold-centre.

::: figure fig:circum-fold-centre {fig=s7-circum-fold-centre width=0.7}
(a) Piega il cerchio a metà: la piega è un diametro. (b) Piegalo di nuovo in un'altra direzione. Le due pieghe si incontrano nel centro.
:::

Piega il cerchio a metà una volta e riaprilo. Poi piegalo a metà in un'altra direzione e riaprilo. Due diametri diversi si incontrano in un punto, e quel punto è il centro.

::: pitfall pit:circum-r-or-d (Raggio o diametro?)
Leggi bene ogni domanda. Una ruota «larga 6 cm» ha un diametro di 6 cm e un raggio di 3 cm. Un compasso «aperto di 6 cm» disegna un cerchio di raggio 6 cm, e il suo diametro è di 12 cm.
:::

::: check chk:circum-parts
1. Un cerchio ha un raggio di 4.5 cm. Quanto è lungo il suo diametro?
2. Uno stagno rotondo è largo 7 m. Quanto è lungo il suo raggio?
3. Di quanto devi aprire un compasso per disegnare un cerchio con diametro 10 cm?
4. Kim disegna un cerchio con uno spago lungo 2.5 m, dal picchetto al bastoncino. Quanto è largo il cerchio?
:::
