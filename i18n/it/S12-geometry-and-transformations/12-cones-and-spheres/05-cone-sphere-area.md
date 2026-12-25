---
title: L'area di una sfera
source: content/S12-geometry-and-transformations/12-cones-and-spheres/05-cone-sphere-area.md
source_hash: "3cf4203d"
translator: agent
reviewed_by: ""
---

Non puoi aprire la superficie di una palla e stenderla in un piano come fai con un cono. Prova con la buccia di un'arancia: i pezzi si spezzano e non restano piani. Quindi troviamo l'area di una sfera in un altro modo, dal suo volume.

## Piramidi sottili

Taglia una palla di raggio $r$ e centro $O$ in molti pezzi sottili. Ogni pezzo ha il vertice in $O$ e un pezzetto della superficie come base, come nella @fig:cone-thin-pyramids. Se i pezzi sono piccoli, ogni base è quasi piana. Allora ogni pezzo è quasi una piramide con vertice $O$, e la sua altezza è quasi $r$.

::: figure fig:cone-thin-pyramids {fig=s12-cone-thin-pyramids width=0.45}
Una sfera tagliata in molte piramidi sottili. Ogni piramide ha il vertice nel centro $O$ e un pezzetto della superficie come base. I suoi spigoli laterali sono raggi, quindi la sua altezza è quasi $r$.
:::

::: theorem thm:cone-sphere-area (L'area della superficie di una sfera)
L'**area della superficie di una sfera** di raggio $r$ è
$$S = 4\pi r^2.$$
:::

::: proof (Perché funziona)
Siano $B_1, B_2, B_3$ e così via le aree delle basi dei pezzi. Queste aree sommate danno l'area della superficie $S$. Ogni pezzo è quasi una piramide di altezza $r$, quindi ha quasi volume $\frac{1}{3}B_1 r$, $\frac{1}{3}B_2 r$, e così via. Insieme i pezzi riempiono la palla, quindi
$$\frac{4}{3}\pi r^3 \approx \frac{1}{3}B_1 r + \frac{1}{3}B_2 r + \dots = \frac{1}{3}r\,(B_1 + B_2 + \dots) = \frac{1}{3}rS.$$
Con pezzi sempre più piccoli, l'errore diventa piccolo quanto vuoi. Quindi $\frac{1}{3}rS = \frac{4}{3}\pi r^3$. Moltiplica entrambi i membri per 3 e dividi per $r$: $S = 4\pi r^2$.
:::

Questo ragionamento non è una dimostrazione completa, perché «quasi» richiede attenzione. Libri più avanzati lo rendono esatto. Archimede dimostrò la regola in un altro modo, con molti passi accurati.

La regola $4\pi r^2$ dice che la superficie di una palla è quattro volte l'area $\pi r^2$ di un cerchio che passa per il suo centro. Puoi verificarlo con un'arancia. Disegna su carta quattro cerchi con il raggio dell'arancia. Sbuccia l'arancia e copri i cerchi con i pezzi di buccia. La buccia riempie circa quattro cerchi.

La regola dà anche un fatto di cui Archimede era orgoglioso. Il cilindro attorno alla palla nella @fig:cone-in-cylinder ha una superficie laterale di area $2\pi r \times 2r = 4\pi r^2$, per la @prop:cyl-cylinder-surface. Quindi la superficie della palla ha esattamente la stessa area della superficie laterale del cilindro che la circonda.

Per una palla di raggio 3 cm,
$$S = 4 \times \pi \times 3^2 = 36\pi \approx 113.1\ \text{cm}^2.$$
Il numero $36\pi$ è lo stesso del volume nella Sezione 4, ma le unità sono diverse: centimetri quadrati qui e centimetri cubi là. Per altri raggi i due numeri sono diversi.

::: example ex:cone-earth (La superficie della Terra)
La Terra è quasi una palla di raggio 6370 km. La sua superficie ha area
$$S = 4 \times \pi \times 6370^2 \approx 4 \times 3.14 \times 40\,580\,000 \approx 510\,000\,000\ \text{km}^2.$$
Circa sette decimi sono mare.
:::

## Il raggio dal volume

A volte sai quanto contiene una palla e vuoi il suo raggio. Risolvi $V = \frac{4}{3}\pi r^3$ rispetto a $r^3$ e prendi la [[cube-root|radice cubica]] del Capitolo 7.

::: example ex:cone-litre-ball (Una palla da un litro)
Una lampada di vetro sferica deve contenere un litro, cioè $1000\ \text{cm}^3$. Quanto è grande il suo raggio? Da $\frac{4}{3}\pi r^3 = 1000$ ricaviamo
$$r^3 = \frac{3 \times 1000}{4\pi} \approx 238.7, \qquad r = \sqrt[3]{238.7} \approx 6.2\ \text{cm}.$$
Verifica: $6.2^3 \approx 238.3$, che è vicino a $238.7$. Quindi la lampada è larga circa 12.4 cm.
:::

## Palle più grandi

Raddoppia il raggio di una palla. Tutte le sue lunghezze raddoppiano, quindi per S9 la sua area superficiale diventa $2 \times 2 = 4$ volte più grande, e il suo volume diventa $2 \times 2 \times 2 = 8$ volte più grande. Le formule lo confermano: $4\pi (2r)^2 = 4 \times 4\pi r^2$ e $\frac{4}{3}\pi (2r)^3 = 8 \times \frac{4}{3}\pi r^3$.

Quindi una palla grande ha meno superficie per ogni centimetro cubo rispetto a una palla piccola. È per questo che un grande melone ha meno buccia, in rapporto al peso, di uno piccolo, e che tante goccioline d'acqua si asciugano più in fretta di una pozzanghera grande con la stessa quantità d'acqua.

::: pitfall pit:cone-area-volume (Quadrato per l'area, cubo per il volume)
Kim scrive l'area della superficie di una palla come $\frac{4}{3}\pi r^3$. Scambia le due formule. Un'area si misura in unità quadrate, quindi la sua formula ha $r^2$. Un volume si misura in unità cubiche, quindi la sua formula ha $r^3$.
:::

::: check chk:cone-sphere-area
1. Calcola l'area della superficie di una palla di raggio 10 cm. Dai la risposta con $\pi$ e arrotondata al numero intero più vicino.
2. Una palla ha volume $288\pi\ \text{cm}^3$. Calcola il suo raggio.
3. Il raggio di una palla viene moltiplicato per 3. Quante volte più grandi diventano la sua area e il suo volume?
:::
