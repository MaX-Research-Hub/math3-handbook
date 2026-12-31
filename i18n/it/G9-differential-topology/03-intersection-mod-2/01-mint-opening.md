---
title: Pari o dispari
source: content/G9-differential-topology/03-intersection-mod-2/01-mint-opening.md
source_hash: "d8160f19"
translator: agent
reviewed_by: ""
---

Perché il numero di intersezioni nel piano è pari? Questa sezione risponde per i poligoni, dove non serve alcuna teoria. Poi mostra che cosa non va sul toro.

## Due poligoni nel piano

Siano $P$ e $Q$ poligoni chiusi nel piano. Supponi che nessun vertice di uno stia sull'altro. Scegli un punto $\mathbf{o}$ che non stia su nessuna retta passante per due punti distinti tra i vertici di $P$ e $Q$. Allora nessun vertice di $Q$ sta su un segmento da $\mathbf{o}$ a un vertice di $P$, e $\mathbf{o}$ non sta in $Q$.

Siano $\mathbf{p}_1, \dots, \mathbf{p}_m$ i vertici di $P$ nel loro ordine, e sia $T_i$ il triangolo $\mathbf{o}\mathbf{p}_i\mathbf{p}_{i+1}$ con $\mathbf{p}_{m+1} = \mathbf{p}_1$. Percorri $Q$ una volta. A ogni intersezione con il bordo di $T_i$ entri nel triangolo o ne esci, e torni dove hai cominciato. Quindi $Q$ incontra il bordo di ogni $T_i$ un numero pari di volte. Ora somma questi numeri per tutti gli $i$. Un'intersezione di $Q$ con un segmento $\mathbf{o}\mathbf{p}_i$ viene contata due volte, poiché il segmento è un lato sia di $T_{i-1}$ sia di $T_i$. Un'intersezione con un lato di $P$ viene contata una volta. Quindi il numero di intersezioni di $Q$ con $P$ è pari.

La dimostrazione riempie $P$ con triangoli, e i triangoli possono sovrapporsi. Questa è l'idea del capitolo: un'applicazione riempibile ha un numero pari. Il @thm:mint-boundary lo enuncia per le varietà.

## Il toro

Sul toro $T^2 = \mathbb{R}^2/\mathbb{Z}^2$ il meridiano $x = 0$ e il parallelo $y = 0$ si incontrano in un punto, e sono trasversali in quel punto. Quindi il parallelo non può essere riempito con triangoli, e una dimostrazione come quella precedente deve fallire. Nella @fig:mint-opening (c) il parallelo è piegato, e ha tre intersezioni con il meridiano. Le due nuove intersezioni sono arrivate a coppia, quando la curva ha toccato il meridiano e lo ha attraversato. Questo è il quadro generale, e il @thm:mint-homotopy lo dimostra: un'intersezione può scomparire solo insieme a un'altra.

Quindi la parità dipende dalla superficie e dal modo in cui le curve la percorrono, non dal disegno. La sezione successiva la definisce per una varietà compatta $X$ con un'applicazione in $N$ e una sottovarietà $Z$ di $N$, se
$$ \dim X + \dim Z = \dim N . $$ {#eq:mint-dimensions}
Allora le intersezioni trasversali sono punti. Il disegno di due curve su una superficie nasconde altri casi con la stessa equazione. Una curva chiusa incontra una superficie in $\mathbb{R}^3$ in punti. Due superfici si incontrano in punti in dimensione $4$, dove nessun disegno le mostra.

::: check chk:mint-opening
1. Una circonferenza e un triangolo nel piano hanno cinque intersezioni. Che cosa non va?
2. Nella prova per i poligoni, dove usiamo che il piano non è un toro?
3. Una curva chiusa sul toro incontra il meridiano $x = 0$ tre volte, sempre nella direzione di crescita di $x$. Quante volte percorre il toro nella direzione di $x$? Si può allontanare dal meridiano?
:::
