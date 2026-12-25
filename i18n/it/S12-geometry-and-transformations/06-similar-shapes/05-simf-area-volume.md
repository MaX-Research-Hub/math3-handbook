---
title: Area, volume e il numero pi greco
source: content/S12-geometry-and-transformations/06-similar-shapes/05-simf-area-volume.md
source_hash: "8ca7fc07"
translator: agent
reviewed_by: ""
---

Quando una foto viene ingrandita con fattore di scala 2, serve 4 volte la carta, non 2 volte. In S9 hai trovato questa regola per i rettangoli (@prop:scl-area). Ora la dimostriamo per ogni triangolo, ogni poligono e ogni cerchio. Poi manteniamo la promessa fatta in S7 e dimostriamo che ogni circonferenza ha lo stesso $\pi$.

## Area

La @fig:simf-area-triangle mostra un triangolo e la sua immagine nell'omotetia di fattore 2 dal vertice $B$. La base raddoppia, e anche l'altezza raddoppia.

::: figure fig:simf-area-triangle {fig=s12-simf-area-triangle width=0.5}
Il triangolo $ABC$ e la sua immagine $A'BC'$ nell'omotetia di fattore 2 da $B$. Il piede $H$ dell'altezza va nel piede $H'$. La base e l'altezza raddoppiano entrambe, quindi l'area è $2 \times 2 = 4$ volte più grande.
:::

::: theorem thm:simf-area (Area di figure simili)
Se due triangoli, due poligoni o due cerchi sono simili con fattore di scala $k$, allora l'area della seconda è $k^2$ volte l'area della prima.
:::

::: proof
Triangoli. Sia $ABC$ il triangolo e sia $H$ il piede della perpendicolare da $A$ alla retta $BC$. L'omotetia porta $A$, $B$, $C$, $H$ in $A'$, $B'$, $C'$, $H'$. I punti $B$, $C$ e $H$ stanno su una retta, quindi anche le loro immagini stanno su una retta, per la @prop:simf-basic. L'angolo $AHB$ è un angolo retto e l'omotetia lo conserva. Quindi $A'H'$ è l'altezza di $A'B'C'$ rispetto alla base $B'C'$. Inoltre $B'C' = k \times BC$ e $A'H' = k \times AH$. Per la @prop:cutm-triangle,
$$
\text{area di } A'B'C' = \tfrac{1}{2} \times k \times BC \times k \times AH = k^2 \times \text{area di } ABC.
$$
I movimenti dopo l'omotetia conservano le lunghezze e gli angoli retti, quindi conservano la base, l'altezza e l'area.

Poligoni. Dividiamo il poligono in triangoli. L'omotetia e i movimenti portano questi triangoli in triangoli che formano il secondo poligono. L'area di ogni pezzo è moltiplicata per $k^2$, quindi anche la somma è moltiplicata per $k^2$.

Cerchi. L'omotetia dal centro manda il cerchio di raggio $r$ nel cerchio di raggio $kr$. Per la @prop:disc-area la sua area è
$$
\pi \times (kr)^2 = k^2 \times \pi r^2.
$$
:::

Un errore comune è moltiplicare l'area per $k$. Le lunghezze si moltiplicano per $k$, ma un'area ha lunghezze in due direzioni, quindi si moltiplica per $k \times k$.

::: example ex:simf-photo (Ingrandire una foto)
Una foto misura 10 cm per 15 cm. Viene ingrandita con fattore di scala 3. Quante volte la carta della prima serve per la foto ingrandita?

Passo 1. La foto ingrandita misura 30 cm per 45 cm.

Passo 2. Le aree sono $10 \times 15 = 150$ cm$^2$ e $30 \times 45 = 1350$ cm$^2$.

Passo 3. $1350 \div 150 = 9 = 3^2$. Per la foto ingrandita serve 9 volte la carta, non 3 volte.
:::

## Volume

Un solido ha lunghezze in tre direzioni. Se tutte vengono moltiplicate per $k$, il volume viene moltiplicato per $k \times k \times k$. In S9 hai trovato questa regola per i parallelepipedi rettangoli (@prop:scl-volume). Con il Capitolo 11 possiamo dimostrarla per i prismi e i cilindri.

::: proposition prop:simf-volume (Volume di prismi e cilindri simili)
Prendi un prisma retto o un cilindro. Sostituisci la sua base con una base simile con fattore di scala $k$, e la sua altezza $h$ con $k \times h$. Allora il volume viene moltiplicato per $k^3$.
:::

::: proof
Per il @thm:cyl-prism-volume e il @thm:cyl-cylinder-volume, il volume è l'area $B$ della base per l'altezza $h$. Per il @thm:simf-area la nuova base ha area $k^2 \times B$. Quindi il nuovo volume è
$$
k^2 B \times k h = k^3 \times Bh.
$$
:::

::: example ex:simf-tins (Due lattine)
Una lattina è alta 10 cm e contiene 0.3 L. Una lattina simile è alta 20 cm. Quanto contiene?

Passo 1. Il fattore di scala è $k = 20 \div 10 = 2$.

Passo 2. Il volume viene moltiplicato per $2^3 = 8$. La lattina grande contiene $8 \times 0.3 = 2.4$ L.
:::

## Ogni circonferenza ha lo stesso pi greco

In S7 hai misurato oggetti rotondi e hai trovato ogni volta che la lunghezza della circonferenza divisa per il diametro era circa 3.14 (@sec:circum-pi). S7 dava un motivo: in una circonferenza disegnata due volte più grande ogni lunghezza è doppia. Ora possiamo rendere preciso questo motivo. La @fig:simf-same-pi mostra l'idea.

::: figure fig:simf-same-pi {fig=s12-simf-same-pi width=0.4}
Due circonferenze con lo stesso centro $O$ e raggi 1 e 2. L'omotetia da $O$ di fattore 2 porta la circonferenza piccola in quella grande, e l'esagono piccolo nell'esagono grande.
:::

::: theorem thm:simf-same-pi (Ogni circonferenza ha lo stesso pi greco)
Il rapporto tra la lunghezza di una circonferenza e il suo diametro è lo stesso numero per tutte le circonferenze.
:::

::: proof
Prendiamo due circonferenze. Una traslazione conserva le lunghezze, quindi possiamo traslare una circonferenza finché entrambe hanno lo stesso centro $O$. Siano $d$ il diametro e $C$ la lunghezza della circonferenza piccola, e $D$ il diametro e $C'$ la lunghezza della circonferenza grande. Sia $k = D \div d$.

Passo 1. L'omotetia da $O$ con fattore $k$ porta ogni punto alla distanza $\tfrac{1}{2} d$ da $O$ in un punto alla distanza $\tfrac{1}{2} D$. Quindi porta la circonferenza piccola in quella grande.

Passo 2. Disegna un [[regular-polygon|poligono regolare]] con $n$ lati dentro la circonferenza piccola, con i vertici sulla circonferenza. Sia $p$ il suo perimetro. L'omotetia porta i vertici sulla circonferenza grande, e ogni lato in un lato lungo $k$ volte, per la @prop:simf-basic. Si ottiene un poligono regolare con $n$ lati dentro la circonferenza grande, con perimetro $kp$. I due poligoni danno lo stesso rapporto:
$$
\frac{kp}{D} = \frac{kp}{kd} = \frac{p}{d}.
$$

Passo 3. In S7 hai visto che, al crescere di $n$, i perimetri di questi poligoni si avvicinano quanto si vuole alla lunghezza della circonferenza. Quindi i rapporti $p \div d$ si avvicinano a $C \div d$ quanto si vuole, e gli stessi rapporti si avvicinano a $C' \div D$. Supponiamo che $C \div d$ e $C' \div D$ siano diversi. Allora per un $n$ grande un rapporto $p \div d$ sarebbe vicino a entrambi i numeri, a meno di metà della distanza tra loro. Questo non è possibile. Quindi $C \div d = C' \div D$.
:::

Questo numero è $\pi$. La dimostrazione usa un'idea di S7: la lunghezza della circonferenza è il numero a cui si avvicinano i perimetri dei poligoni interni. I volumi successivi studiano questi numeri con più cura.

::: check chk:simf-area-volume
1. Due triangoli sono simili con fattore di scala 3. Il più piccolo ha area 4 cm$^2$. Qual è l'area dell'altro?
2. Due cilindri simili sono alti 5 cm e 10 cm. Quante volte il volume del più grande contiene quello del più piccolo?
3. A un quadrato di lato 2 cm si applica un'omotetia con fattore di scala $\tfrac{1}{2}$. Quale frazione dell'area di partenza è la nuova area?
:::
