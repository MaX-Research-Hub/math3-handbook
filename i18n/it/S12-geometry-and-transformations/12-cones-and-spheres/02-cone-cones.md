---
title: Coni
source: content/S12-geometry-and-transformations/12-cones-and-spheres/02-cone-cones.md
source_hash: "f0800ab7"
translator: agent
reviewed_by: ""
---

Un cono gelato, un imbuto, un mucchio di sabbia e il tetto di una torre rotonda sono coni. Un [[cone|cono]] è come una piramide con la base rotonda. In questa sezione confrontiamo un cono con una piramide, usando il principio di Cavalieri, e ne troviamo il volume.

## Le parti di un cono

Un cono ha una base che è un cerchio, e un vertice fuori dal piano della base. La sua superficie curva è formata da tutti i segmenti che vanno dal vertice alla circonferenza di base. Il raggio $r$ del cono è il raggio della base. L'altezza $h$ è la distanza dal vertice al piano della base, perpendicolarmente a esso, come nella @fig:cone-parts (c). In un cono retto il piede dell'altezza è il centro della base. In un cono obliquo non lo è.

Un piano parallelo alla base taglia un cono secondo un cerchio. Il motivo è lo stesso della piramide nella @prop:cone-section. Ogni punto del taglio sta su un segmento dal vertice alla circonferenza di base, alla frazione $k = \frac{h - z}{h}$ del percorso. Quindi il taglio è una copia della base ridotta con fattore di scala $k$. È un cerchio di raggio $kr$, e la sua area è $k^2 \pi r^2$.

## Confrontare un cono con una piramide

Metti su un pavimento un cono di raggio $r$ e altezza $h$. Accanto, metti una piramide a base quadrata con la stessa altezza $h$, la cui base ha la stessa area $\pi r^2$, come nella @fig:cone-cavalieri.

::: figure fig:cone-cavalieri {fig=s12-cone-cavalieri width=0.75}
Una piramide a base quadrata e un cono stanno sullo stesso pavimento. Le loro basi hanno la stessa area 4, e hanno la stessa altezza 3. Un piano parallelo al pavimento taglia ciascun solido. I due tagli (scuri) hanno di nuovo aree uguali.
:::

Un piano all'altezza $z$ taglia il cono secondo un cerchio di area $k^2 \pi r^2$. Taglia la piramide secondo un quadrato di area $k^2 \pi r^2$, con lo stesso $k$. Quindi i tagli hanno aree uguali a ogni altezza, e i due solidi hanno volumi uguali. Questo dimostra la regola per il cono.

::: theorem thm:cone-cone-volume (Il volume di un cono)
Il **volume di un cono** di raggio $r$ e altezza $h$ è
$$V = \frac{1}{3}\pi r^2 h.$$
Questo vale sia per coni retti sia per coni obliqui.
:::

::: proof
Confrontiamo il cono con una piramide a base quadrata che ha la stessa altezza $h$ e la stessa area di base $\pi r^2$, come sopra. A ogni altezza i due tagli hanno aree uguali, quindi i due solidi hanno volumi uguali per il principio di Cavalieri. La piramide ha volume $\frac{1}{3} \times \pi r^2 \times h$ per il @thm:cone-pyramid-volume.
:::

La base del cono ha area $B = \pi r^2$. Quindi la regola per il cono è ancora una volta la regola della piramide: un terzo della base per l'altezza. Un cilindro con la stessa base e la stessa altezza ha volume $\pi r^2 h$. Quindi un cono ha un terzo del volume del cilindro che lo circonda.

Ora possiamo rispondere alla domanda iniziale. Il bicchiere tondo della @fig:cone-opening è un cilindro di raggio 3 cm e altezza 9 cm. Il cono ha lo stesso raggio e la stessa altezza. Quindi
$$V_\text{bicchiere} = \pi \times 3^2 \times 9 = 81\pi \approx 254\ \text{cm}^3, \qquad V_\text{cono} = \frac{1}{3} \times 81\pi = 27\pi \approx 85\ \text{cm}^3.$$
Un bicchiere tondo riempie esattamente tre coni. La risposta non dipende dalle misure: è 3 per ogni cilindro e cono con la stessa base e la stessa altezza.

::: example ex:cone-sand-pile (Un mucchio di sabbia)
Un camion scarica la sabbia in un mucchio che è un cono. Il mucchio è largo 4 m alla base e alto 1.5 m. Il suo raggio è $r = 2$ m, quindi
$$V = \frac{1}{3} \times \pi \times 2^2 \times 1.5 = 2\pi \approx 6.28\ \text{m}^3.$$
:::

::: example ex:cone-funnel (Un'altezza mancante)
Un cono di carta per i popcorn deve contenere $300\ \text{cm}^3$, e la sua apertura deve essere larga 10 cm. Quanto deve essere alto il cono? Il raggio è 5 cm, quindi la base ha area $\pi \times 5^2 = 25\pi \approx 78.5\ \text{cm}^2$. Chiama l'altezza $h$. Allora $\frac{1}{3} \times 78.5 \times h = 300$, quindi $78.5h = 900$ e $h = \frac{900}{78.5} \approx 11.5$ cm.
:::

::: example ex:cone-radius (Un raggio mancante)
Un cono è alto 6 cm e ha volume $50\pi\ \text{cm}^3$. Allora $\frac{1}{3}\pi r^2 \times 6 = 50\pi$, quindi $2r^2 = 50$ e $r^2 = 25$. Il raggio è la radice quadrata positiva, $r = \sqrt{25} = 5$ cm.
:::

::: pitfall pit:cone-third (Non dimenticare il terzo)
Ben trova il volume del mucchio di sabbia dell'@ex:cone-sand-pile come $\pi \times 2^2 \times 1.5 = 6\pi \approx 18.8\ \text{m}^3$. Dimentica il fattore $\frac{1}{3}$ e trova il volume di un cilindro, tre volte troppo grande. Un cono e una piramide si restringono verso il vertice, quindi contengono meno del cilindro o del prisma sulla stessa base.
:::

Anche qui c'è la trappola del diametro del riquadro @pit:cyl-diameter. Se un problema ti dà la larghezza di un cono, dividila a metà per ottenere il raggio prima di elevarlo al quadrato.

::: check chk:cone-cones
1. Trova il volume di un cono di raggio 3 cm e altezza 7 cm. Dai la risposta esatta con $\pi$, e una risposta con una cifra decimale.
2. Un cilindro contiene $600\ \text{cm}^3$. Quanto contiene un cono con la stessa base e la stessa altezza?
3. Un cono ha base di area $20\ \text{cm}^2$ e volume $100\ \text{cm}^3$. Trova la sua altezza.
:::
