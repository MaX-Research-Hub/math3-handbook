---
title: "Archi, settori e ruote che girano"
source: content/S19-trigonometry/06-radians/02-rad-arcs.md
source_hash: "f04f65d1"
translator: agent
reviewed_by: ""
---

Con i gradi, l'arco di una circonferenza ha lunghezza $\frac{\pi a}{180}\, r$ e un settore ha area $\frac{a}{360}\pi r^2$. Con i radianti entrambe le formule perdono i loro fattori scomodi. In questa sezione le usiamo per gli archi sulla Terra, per le fette di pizza e per le ruote che girano.

## Archi e settori

::: proposition prop:rad-arc-sector (Arco e settore in radianti)
Sia dato un settore circolare di raggio $r$ e angolo al centro $\theta$ in radianti, con $0 < \theta \le 2\pi$. Allora la lunghezza $s$ del suo arco e la sua area $A$ sono
$$ s = r\theta, \qquad A = \frac12 r^2 \theta = \frac12 r s . $$
:::

::: proof
Sia l'angolo di $a$ gradi, quindi $\theta = \frac{\pi a}{180}$ per la @prop:rad-convert. Per la @prop:rad-arc-degrees, $s = \frac{\pi a}{180}\, r = r\theta$. Per la @prop:disc-sector, sostituendo il valore esatto $\pi$ al posto di 3.14, l'area è $A = \frac{a}{360} \pi r^2 = \frac12 \cdot \frac{\pi a}{180} \cdot r^2 = \frac12 r^2\theta$. Infine, $\frac12 r^2\theta = \frac12 r \cdot r\theta = \frac12 rs$.
:::

La @fig:rad-sector mostra le tre grandezze $r$, $\theta$ e $s$. La formula $A = \frac12 rs$ ricorda l'area di un triangolo con base $s$ e altezza $r$. Dividi il settore in tanti settori sottili: ciascuno è quasi un triangolo di altezza $r$ e le loro basi sommate danno l'arco $s$.

::: figure fig:rad-sector {fig=s19-rad-sector width=0.4}
Un settore circolare di raggio $r$ e angolo $\theta$. L'arco è $s = r\theta$ e l'area è $A = \frac12 r^2\theta$.
:::

::: example ex:rad-pendulum (Il pendolo)
Il pendolo della @fig:rad-opening ha $r = 1$ m e $\theta = 20^\circ = \frac{\pi}{9}$. Il peso percorre $s = 1 \cdot \frac{\pi}{9} \approx 0.349$ m dal punto più basso all'estremo destro. In un'oscillazione completa, dall'estremo sinistro all'estremo destro, percorre $2 \cdot 0.349 \approx 0.698$ m.
:::

::: example ex:rad-pizza (Una fetta di pizza)
Una pizza ha raggio 15 cm e una fetta ha angolo al centro pari a 0.8. La crosta della fetta è lunga $15 \cdot 0.8 = 12$ cm. L'area della fetta è $\frac12 \cdot 15^2 \cdot 0.8 = 90\ \text{cm}^2$.
:::

La formula funziona anche al contrario: un arco $s$ su una circonferenza di raggio $r$ corrisponde all'angolo $\theta = \frac{s}{r}$.

::: example ex:rad-earth (Distanze sulla Terra)
La Terra è approssimativamente una sfera di raggio 6371 km. Hanoi si trova alla latitudine $21^\circ$ nord. L'angolo al centro della Terra tra Hanoi e il punto dell'equatore sullo stesso meridiano è $21^\circ = \frac{21\pi}{180}$. Quindi Hanoi dista circa $6371 \cdot \frac{21\pi}{180} \approx 2335$ km dall'equatore, lungo il meridiano. Un grado di latitudine corrisponde a circa $6371 \cdot \frac{\pi}{180} \approx 111$ km.

Una strada presenta una curva che è un arco di circonferenza di raggio 200 m. L'arco ha lunghezza 150 m. La strada gira di un angolo $\frac{150}{200} = 0.75$, che è circa $42.97^\circ$.
:::

::: pitfall pit:rad-arc-degrees (Gradi in una formula in radianti)
Le formule $s = r\theta$ e $A = \frac12 r^2\theta$ valgono solo per $\theta$ in radianti. Con $\theta = 20$ per un angolo di $20^\circ$, il pendolo percorrerebbe 20 m con un filo di 1 m. Converti prima i gradi in radianti.
:::

## Velocità angolare

Una ruota che gira a velocità costante gira di angoli uguali in tempi uguali. Ogni punto della ruota gira dello stesso angolo, ma i punti più lontani dal centro percorrono una distanza maggiore.

::: definition def:rad-angular-speed (Velocità angolare)
Una ruota gira attorno al proprio centro a velocità costante. Se compie una rotazione di angolo $\theta$ in radianti nel tempo $t$, la sua **velocità angolare** è $\omega = \frac{\theta}{t}$.
:::

La velocità angolare si misura in radianti al secondo, oppure radianti al minuto, oppure radianti all'ora. Una ruota che compie $n$ giri completi al minuto ha velocità angolare $2\pi n$ radianti al minuto.

::: proposition prop:rad-speed (Velocità di un punto su una ruota)
Un punto alla distanza $r$ dal centro di una ruota con velocità angolare $\omega$ si muove lungo la propria circonferenza con velocità $v = r\omega$.
:::

::: proof
Nel tempo $t$ la ruota compie una rotazione di angolo $\omega t$. Per la @prop:rad-arc-sector il punto percorre l'arco $r \cdot \omega t$ lungo la propria circonferenza. La sua velocità è la distanza divisa per il tempo, $\frac{r\omega t}{t} = r\omega$.
:::

::: example ex:rad-bicycle (La ruota di una bicicletta)
La ruota di una bicicletta ha raggio 0.35 m e compie 3 giri al secondo. La sua velocità angolare è $\omega = 3 \cdot 2\pi = 6\pi \approx 18.85$ radianti al secondo. Lo pneumatico tocca la strada, quindi la bicicletta si muove alla velocità di un punto dello pneumatico: $v = 0.35 \cdot 6\pi \approx 6.60$ m al secondo, cioè circa 23.8 km all'ora.
:::

::: example ex:rad-rotation (La Terra che ruota)
La Terra compie un giro completo attorno al proprio asse in circa 24 ore, quindi $\omega = \frac{2\pi}{24} \approx 0.262$ radianti all'ora. Un punto sull'equatore si muove su una circonferenza di raggio 6371 km, con velocità $6371 \cdot \frac{2\pi}{24} \approx 1668$ km all'ora. Hanoi si muove su una circonferenza più piccola. La sua distanza dall'asse è $6371\cos 21^\circ$ per la @prop:uci-point, quindi la sua velocità è circa $6371 \cos 21^\circ \cdot \frac{2\pi}{24} \approx 1557$ km all'ora.
:::

Una catena o una cinghia che collega due ruote, come nella @fig:rad-gears, si muove con un'unica velocità $v$. Ogni ruota gira in modo che i punti sul suo bordo si muovano con questa velocità. Quindi $r_1\omega_1 = r_2\omega_2 = v$, e la ruota piccola gira più velocemente.

::: figure fig:rad-gears {fig=s19-rad-gears width=0.62}
La catena di una bicicletta collega una corona di raggio $r_1$ e un pignone di raggio $r_2$. La catena si muove con velocità $v = r_1\omega_1 = r_2\omega_2$.
:::

::: check chk:rad-arcs
1. Una circonferenza ha raggio 6 cm. Trova la lunghezza dell'arco e l'area del settore con angolo $\frac{2\pi}{3}$.
2. Un arco di lunghezza 10 cm si trova su una circonferenza di raggio 4 cm. Trova il suo angolo in radianti e in gradi.
3. Una ventola compie 900 giri al minuto e le sue pale sono lunghe 20 cm. Trova la velocità angolare in radianti al secondo e la velocità della punta di una pala.
:::
