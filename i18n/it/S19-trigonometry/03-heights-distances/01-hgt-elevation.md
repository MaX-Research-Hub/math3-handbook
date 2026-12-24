---
title: "Angoli di elevazione e di depressione"
source: content/S19-trigonometry/03-heights-distances/01-hgt-elevation.md
source_hash: "66b84643"
translator: agent
reviewed_by: ""
---

Per trovare l'altezza di un albero, mettiti a una distanza nota dall'albero e misura un angolo. In questa sezione diamo un nome agli angoli che misuriamo e costruiamo uno strumento semplice per misurarli.

## Guardare in alto e guardare in basso

La retta dall'occhio di un osservatore a un oggetto è la linea di vista. La retta orizzontale per l'occhio è parallela al suolo. Quando l'oggetto è più in alto dell'occhio, l'osservatore guarda in alto. Quando è più in basso, l'osservatore guarda in basso.

::: definition def:hgt-elevation (Angolo di elevazione e angolo di depressione)
Sia $E$ l'occhio di un osservatore e $T$ un oggetto. Se $T$ è sopra la retta orizzontale per $E$, l'angolo tra questa retta orizzontale e la linea di vista $ET$ è l'**angolo di elevazione** di $T$ da $E$. Se $T$ è sotto la retta orizzontale, questo angolo è l'**angolo di depressione** di $T$ da $E$.
:::

Entrambi gli angoli si misurano dall'orizzontale, mai dalla verticale. Sono entrambi compresi tra $0^\circ$ e $90^\circ$. La @fig:hgt-elevation mostra entrambi.

::: figure fig:hgt-elevation {fig=s19-hgt-elevation width=1}
(a) Un occhio a 1.6 m dal suolo vede la cima di un albero a 25 m con un'elevazione di $32^\circ$. (b) Dalla cima $C$ di una scogliera alta 80 m, l'angolo di depressione di una barca $B$ è $12^\circ$. Dalla barca, l'angolo di elevazione di $C$ è anch'esso $12^\circ$.
:::

::: example ex:hgt-tree (L'altezza di un albero)
Una persona si trova a 25 m da un albero su terreno piano e ne vede la cima con un angolo di elevazione di $32^\circ$. L'occhio della persona è a 1.6 m dal suolo. Quanto è alto l'albero?

Osserva la @fig:hgt-elevation (a). La retta orizzontale per l'occhio incontra l'albero a 1.6 m dal suolo. Il triangolo rettangolo sopra questa retta ha l'angolo $32^\circ$ e il cateto adiacente di 25 m. Il suo cateto opposto è $25 \tan 32^\circ \approx 15.62$ m. L'albero è alto circa $15.62 + 1.6 = 17.22$ m.
:::

::: pitfall pit:hgt-eye (L'altezza dell'occhio)
L'angolo si misura all'occhio, non ai piedi. Quindi il triangolo rettangolo inizia all'altezza dell'occhio e alla fine devi aggiungere questa altezza. Se la dimentichi nell'@ex:hgt-tree, la risposta è 1.6 m troppo piccola.
:::

## Elevazione e depressione sono uguali

::: proposition prop:hgt-equal (Elevazione e depressione)
Siano $A$ e $B$ due punti, con $A$ più in alto di $B$. L'angolo di depressione di $B$ da $A$ è uguale all'angolo di elevazione di $A$ da $B$.
:::

::: proof
Le rette orizzontali per $A$ e per $B$ giacciono in un piano verticale con la retta $AB$, e sono parallele tra loro. La retta $AB$ le interseca entrambe. L'angolo di depressione in $A$ e l'angolo di elevazione in $B$ sono angoli alterni interni tra queste rette parallele, come nella @fig:hgt-elevation (b). Quindi sono uguali (per il @thm:pll-parallel-alternate).
:::

Quindi quando un problema dà un angolo di depressione da un punto elevato, puoi porre lo stesso angolo nel punto basso, dentro il triangolo rettangolo.

::: example ex:hgt-cliff (Una barca vista da una scogliera)
Dalla cima di una scogliera alta 80 m sul mare, l'angolo di depressione di una barca è $12^\circ$. Quanto è distante la barca dal piede della scogliera?

Per la @prop:hgt-equal, l'angolo di elevazione della sommità della scogliera dalla barca è $12^\circ$. Nel triangolo rettangolo con il cateto verticale di 80 m, il cateto adiacente a $12^\circ$ è la distanza $x$. Quindi $\tan 12^\circ = \frac{80}{x}$, e $x = \frac{80}{\tan 12^\circ} \approx 376.4$ m.
:::

::: example ex:hgt-sun (L'elevazione del sole)
Un edificio alto 30 m proietta un'ombra lunga 45 m su terreno piano. Il raggio del sole che passa per la sommità dell'edificio termina all'estremità dell'ombra. Quindi l'elevazione $\alpha$ del sole soddisfa $\tan \alpha = \frac{30}{45} = \frac23$, e $\alpha \approx 33.69^\circ$.
:::

## Un goniometro e un filo

Puoi misurare un angolo di elevazione con un goniometro, un filo e un piccolo peso. Fissa il filo al centro del goniometro e appendi il peso al filo. Guarda lungo il bordo retto del goniometro verso la cima dell'albero. Il filo pende verticalmente. Leggi l'angolo tra il filo e la tacca dei $90^\circ$ del goniometro (@fig:hgt-clinometer). Uno strumento di questo tipo è un clinometro.

::: figure fig:hgt-clinometer {fig=s19-hgt-clinometer width=0.55}
Un goniometro inclinato lungo la linea di vista all'angolo $\alpha$ sopra l'orizzontale. Il filo pende verticalmente dal centro. Il filo e la tacca dei $90^\circ$ formano lo stesso angolo $\alpha$.
:::

Perché funziona? La tacca dei $90^\circ$ è perpendicolare al bordo retto, e il filo è perpendicolare all'orizzontale. Ruota il bordo retto e la tacca dei $90^\circ$ insieme di un angolo $\alpha$ rispetto all'orizzontale. La tacca dei $90^\circ$ forma allora un angolo $\alpha$ con la verticale. Quindi l'angolo tra il filo e la tacca è l'elevazione. Sulla maggior parte dei goniometri leggi il numero sulla scala dove il filo la attraversa. Questo numero è $90^\circ - \alpha$ oppure $90^\circ + \alpha$, quindi sottrai $90^\circ$ oppure sottrailo da $90^\circ$.

Un clinometro fatto a mano misura con una precisione di circa un grado. La Sezione 2 mostra come un tale errore modifica il risultato.

::: check chk:hgt-elevation
1. Da un punto a 40 m dal piede di un pennone, l'elevazione della sua cima è $27^\circ$. L'occhio è a 1.5 m dal suolo. Quanto è alto il pennone?
2. Un pilota all'altitudine di 1200 m vede un aeroporto con un angolo di depressione di $8^\circ$. Quanto è distante l'aereo dall'aeroporto, misurando lungo il suolo?
3. L'angolo di elevazione del sole è $45^\circ$. Quanto è lunga l'ombra di un palo alto 3 m?
:::
