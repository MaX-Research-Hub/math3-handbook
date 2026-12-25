---
title: La superficie di prismi e cilindri
source: content/S12-geometry-and-transformations/11-prisms-and-cylinders/05-cyl-surface.md
source_hash: "6ffd62de"
translator: agent
reviewed_by: ""
---

Il volume ti dice quanto contiene una lattina. L'area della superficie ti dice quanto metallo serve per costruirla, o quanta carta serve per l'etichetta. In S7, Capitolo 11, hai trovato l'area della superficie di un parallelepipedo rettangolo dal suo sviluppo piano. In questa sezione fai lo stesso per un prisma retto qualsiasi e per un cilindro.

## Lo sviluppo piano di un prisma retto

Taglia un prisma retto lungo alcuni dei suoi spigoli e stendilo su un piano. Ottieni il suo [[net|sviluppo piano]]: le due basi, e un rettangolo per ogni lato della base. Nella @fig:cyl-prism-net la base è un triangolo rettangolo con lati 3 cm, 4 cm e 5 cm, e il prisma è alto 6 cm.

::: figure fig:cyl-prism-net {fig=s12-cyl-prism-net width=0.8}
Lo sviluppo piano di un prisma retto alto 6 cm la cui base è un triangolo rettangolo con lati 3 cm, 4 cm e 5 cm. I tre rettangoli laterali formano un rettangolo lungo, di 12 cm di lunghezza e 6 cm di altezza.
:::

I rettangoli laterali hanno tutti l'altezza $h$ del prisma. Le loro larghezze sono i lati della base. Messi fianco a fianco, formano un unico rettangolo lungo. La sua lunghezza è il perimetro $P$ della base e la sua altezza è $h$.

::: proposition prop:cyl-prism-surface (L'area della superficie di un prisma retto)
Un prisma retto con area della base $B$, perimetro della base $P$ e altezza $h$ ha area della superficie
$$S = 2B + Ph.$$
:::

::: proof
La superficie è formata dalle due basi e dai lati. Le due basi hanno area $B$ ciascuna, quindi insieme $2B$. I lati sono rettangoli di altezza $h$. Le loro larghezze hanno somma $P$, quindi insieme formano un rettangolo di $P$ per $h$, con area $Ph$.
:::

Per il prisma della @fig:cyl-prism-net la base ha area $B = \frac{1}{2} \times 3 \times 4 = 6\ \text{cm}^2$ e perimetro $P = 3 + 4 + 5 = 12$ cm. Quindi
$$S = 2 \times 6 + 12 \times 6 = 12 + 72 = 84\ \text{cm}^2.$$

Per un parallelepipedo rettangolo con spigoli $a$, $b$ e $c$, prendi la base $a$ per $b$. Allora $B = ab$ e $P = 2a + 2b$, quindi $S = 2ab + (2a + 2b)c = 2ab + 2bc + 2ca$. Questa è la regola della @prop:nets-box-surface.

## Lo sviluppo piano di un cilindro

Prendi una lattina vuota e taglia via le due basi. Poi taglia il fianco curvo in verticale, dall'alto in basso, e stendilo su un piano. Ottieni un rettangolo, come nella @fig:cyl-net.

::: figure fig:cyl-net {fig=s12-cyl-net width=0.7}
Lo sviluppo piano di un cilindro con raggio $r$ e altezza $h$: due cerchi di raggio $r$ e un rettangolo. Il rettangolo è alto $h$ e la sua lunghezza è la circonferenza di una base, $2\pi r$.
:::

L'altezza del rettangolo è l'altezza $h$ del cilindro. La sua lunghezza avvolge una volta il bordo di una base, quindi è la circonferenza $2\pi r$. Il fianco curvo ha quindi area $2\pi r \times h$. Il cilindro è come un prisma con molti lati piccoli, e $2\pi r$ fa la parte del perimetro della base.

::: proposition prop:cyl-cylinder-surface (L'area della superficie di un cilindro)
L'**area della superficie di un cilindro** è l'area delle due basi e del fianco curvo messe insieme. Un cilindro retto con raggio $r$ e altezza $h$ ha un fianco curvo di area $2\pi r h$ e area della superficie
$$S = 2\pi r^2 + 2\pi r h.$$
:::

::: proof
Lo sviluppo piano del cilindro è formato da due cerchi di raggio $r$ e da un rettangolo $2\pi r$ per $h$. I cerchi hanno ciascuno area $\pi r^2$ e il rettangolo ha area $2\pi r h$. Lo sviluppo piano copre la superficie senza spazi vuoti e senza sovrapposizioni, quindi le aree si sommano.
:::

::: example ex:cyl-label (L'etichetta di una lattina)
La lattina dell'@ex:cyl-can ha raggio 3.5 cm e altezza 11 cm. L'etichetta copre il fianco curvo:
$$2\pi \times 3.5 \times 11 = 77\pi \approx 241.9\ \text{cm}^2.$$
Le due basi hanno area $2 \times \pi \times 3.5^2 = 24.5\pi \approx 77.0\ \text{cm}^2$. Quindi la lattina intera richiede $101.5\pi \approx 318.9\ \text{cm}^2$ di metallo, se non si perde nulla nelle giunzioni.
:::

::: example ex:cyl-pillar (Dipingere una colonna)
Una colonna rotonda ha raggio 0.3 m e altezza 4 m. Le sue basi toccano il pavimento e il soffitto, quindi si dipinge solo il fianco curvo:
$$2\pi \times 0.3 \times 4 = 2.4\pi \approx 7.54\ \text{m}^2.$$
Un litro di vernice copre $8\ \text{m}^2$, quindi un litro basta per una mano.
:::

::: example ex:cyl-open-tank (Un serbatoio senza coperchio)
Il serbatoio dell'@ex:cyl-tank ha raggio 0.5 m e altezza 1.2 m, e non ha coperchio. La sua superficie è formata da una base e dal fianco curvo:
$$\pi \times 0.5^2 + 2\pi \times 0.5 \times 1.2 = 0.25\pi + 1.2\pi = 1.45\pi \approx 4.56\ \text{m}^2.$$
:::

L'area della superficie e il volume crescono in modi diversi. Se raddoppi il raggio e l'altezza di un cilindro, ogni lunghezza nel suo sviluppo piano raddoppia, quindi l'area della superficie diventa 4 volte più grande. Il volume diventa $2^2 \times 2 = 8$ volte più grande.

::: pitfall pit:cyl-area-volume (Area o volume)
I numeri $2\pi r h$ e $\pi r^2 h$ si somigliano, ma misurano cose diverse. Il primo è un'area, in unità quadrate come $\text{cm}^2$. Il secondo è un volume, in unità cubiche come $\text{cm}^3$. Scrivi l'unità con ogni risposta, e chiedi quale vuole il problema.
:::

::: pitfall pit:cyl-slanted-net (Un fianco obliquo non è un rettangolo)
La regola $S = 2B + Ph$ vale per i prismi retti, e $2\pi r h$ per i cilindri retti. I lati di un prisma obliquo sono parallelogrammi e la loro altezza non è $h$. I volumi non cambiano quando spingi una pila, le aree della superficie sì.
:::

::: check chk:cyl-surface
1. Un prisma retto è alto 10 cm e la sua base è un quadrato di lato 4 cm. Trova la sua area della superficie.
2. Un cilindro ha raggio 2 cm e altezza 5 cm. Trova l'area del fianco curvo e l'area della superficie. Dai risposte esatte con $\pi$.
3. Un tubo di carta è aperto a entrambe le estremità. Ha raggio 2 cm e lunghezza 30 cm. Quanta carta serve per farlo?
:::
