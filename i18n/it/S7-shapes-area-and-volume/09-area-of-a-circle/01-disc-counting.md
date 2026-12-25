---
title: Contare i quadratini dentro un cerchio
source: content/S7-shapes-area-and-volume/09-area-of-a-circle/01-disc-counting.md
source_hash: "814a4c5f"
translator: agent
reviewed_by: ""
---

Il modo più antico per trovare un'area è contare i quadratini. Con un cerchio è più difficile che con un rettangolo, perché il bordo taglia in pezzi molti quadratini.

## Conta i quadratini

Disegna un cerchio di raggio 5 cm su quadretti di 1 cm, come nella @fig:disc-grid. Metti la punta del compasso in un incrocio della griglia. Allora alcuni quadratini stanno tutti dentro il cerchio, e altri sono tagliati dal bordo.

::: figure fig:disc-grid {fig=s7-disc-grid width=0.6}
Un cerchio di raggio 5 cm su quadretti di 1 cm. Ci sono 60 quadratini interi dentro, 20 quadratini tagliati con più della metà dentro e 8 quadratini tagliati con meno della metà dentro.
:::

Conta prima i quadratini scuri. Sono quelli che stanno tutti dentro il cerchio. Sono 60, 15 in ogni quarto di cerchio. Quindi l'area del cerchio è più di $60\ \text{cm}^2$.

Ora conta i quadratini tagliati dal bordo. Sono 28, 7 in ogni quarto. Se li aggiungi tutti, ottieni $60 + 28 = 88$. Il cerchio non copre per intero i quadratini tagliati, quindi la sua area è meno di $88\ \text{cm}^2$.

L'area è tra 60 e 88 centimetri quadrati. Per andare più vicino, guarda uno per uno i quadratini tagliati. Se più della metà è dentro il cerchio, contalo come un quadratino intero. Se è dentro meno della metà, non contarlo. Nella @fig:disc-grid, 20 quadratini tagliati hanno più della metà dentro: sono quelli chiari. L'area è circa $60 + 20 = 80\ \text{cm}^2$.

::: example ex:disc-count-quarter (Conta un quarto)
Non serve contare tutto il cerchio. Il cerchio ha due assi di simmetria lungo le linee della griglia che passano per il suo centro, quindi i suoi quattro quarti sono uguali. Conta un quarto e moltiplica per 4. Nel quarto in alto a destra della @fig:disc-grid ci sono 15 quadratini interi e 5 quadratini chiari. Anche così trovi $4 \times (15 + 5) = 80$ quadratini.
:::

Ogni quadratino che contiamo può avere un pezzetto fuori dal cerchio, e ogni quadratino che non contiamo può averne un pezzetto dentro. Quindi 80 è solo una stima.

## Chiudi il cerchio tra due quadrati

Metti un quadrato dentro il cerchio e uno intorno, come nella @fig:disc-bounds. L'area del cerchio è tra le aree dei due quadrati.

::: figure fig:disc-bounds {fig=s7-disc-bounds width=0.65}
(a) Un quadrato dentro un cerchio di raggio 5 cm, con i suoi quattro vertici sul cerchio. Le linee tratteggiate lo dividono in 4 triangoli. (b) Un quadrato intorno allo stesso cerchio.
:::

Il quadrato esterno ha i lati lunghi quanto il diametro, $2 \times 5 = 10$ cm. La sua area è $10 \times 10 = 100\ \text{cm}^2$. Il quadrato interno è girato, quindi è più difficile. Ma le linee tratteggiate lo dividono in 4 triangoli. Ogni triangolo ha una base di 5 cm e un'altezza di 5 cm, quindi la sua area è $5 \times 5 \div 2 = 12.5\ \text{cm}^2$ (Capitolo 7). I 4 triangoli insieme fanno $4 \times 12.5 = 50\ \text{cm}^2$. Quindi l'area del cerchio è tra 50 e 100 centimetri quadrati. Il nostro 80 sta proprio in mezzo.

Lo stesso vale per ogni cerchio. Chiamiamo «quadrato del raggio» il quadrato con i lati lunghi quanto il raggio. La sua area è $r \times r$.

::: proposition prop:disc-trap (Un cerchio tra due quadrati)
L'area di un cerchio di raggio $r$ è più di 2 quadrati del raggio e meno di 4 quadrati del raggio:
$$2 \times r \times r < \text{area del cerchio} < 4 \times r \times r.$$
:::

::: proof (Perché funziona)
Disegna due diametri perpendicolari tra loro. I loro quattro estremi stanno sul cerchio e sono i vertici di un quadrato dentro il cerchio. I diametri dividono questo quadrato in 4 triangoli. Ogni triangolo ha base $r$ e altezza $r$, perché i due diametri si incontrano ad angolo retto. Quindi ogni triangolo ha area $r \times r \div 2$, e il quadrato interno ha area $4 \times r \times r \div 2 = 2 \times r \times r$. Il cerchio copre questo quadrato e qualcosa in più, quindi la sua area è più di $2 \times r \times r$. Il quadrato esterno ha i lati lunghi $2 \times r$, quindi la sua area è $2 \times r \times 2 \times r = 4 \times r \times r$. Copre il cerchio e anche i quattro angoli, quindi l'area del cerchio è meno di $4 \times r \times r$.
:::

## Quanti quadrati del raggio?

Il quadrato intorno al cerchio è formato da 4 quadrati del raggio, come nella @fig:disc-radius-squares (a). Il cerchio ne copre la maggior parte, ma non i 4 angoli. Quanti quadrati del raggio copre il cerchio?

::: figure fig:disc-radius-squares {fig=s7-disc-radius-squares width=0.85}
(a) Il quadrato intorno a un cerchio è formato da 4 quadrati del raggio. Gli angoli grigi sono fuori dal cerchio. (b) Il cerchio copre circa 3.14 quadrati del raggio: 3 interi e una striscia sottile del quarto.
:::

Per il cerchio di raggio 5 cm, il quadrato del raggio è $5 \times 5 = 25\ \text{cm}^2$. Contando abbiamo trovato circa $80\ \text{cm}^2$, e $80 \div 25 = 3.2$. Quindi il cerchio copre un po' più di 3 quadrati del raggio. Se disegni un cerchio più grande sugli stessi quadretti, contando vai più vicino. Un cerchio di raggio 10 cm copre 316 quadratini, con la regola del «più della metà». Il suo quadrato del raggio è $100\ \text{cm}^2$, quindi copre circa $316 \div 100 = 3.16$ quadrati del raggio.

Nel Capitolo 8 hai scoperto che la circonferenza è $\pi$ volte il diametro, e $\pi$ è circa 3.14. Nella Sezione 2 vedrai che il numero che compare qui è lo stesso $\pi$.

::: check chk:disc-count
1. Un cerchio su quadretti di 1 cm copre 45 quadratini interi. Ci sono 24 quadratini tagliati, e 12 di questi hanno più della metà dentro. Stima l'area del cerchio.
2. Un cerchio ha raggio 4 cm. Tra quali due aree sta la sua area?
3. Lan dice che un cerchio di raggio 6 cm ha un'area di $150\ \text{cm}^2$. Usa la @prop:disc-trap per dimostrare che si sbaglia.
:::
