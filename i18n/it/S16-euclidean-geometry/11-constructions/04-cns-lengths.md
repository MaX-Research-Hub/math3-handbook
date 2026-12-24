---
title: Lunghezze costruibili
source: content/S16-euclidean-geometry/11-constructions/04-cns-lengths.md
source_hash: "7e89bf4a"
translator: agent
reviewed_by: ""
---

Un righello privo di graduazioni non può misurare. Per parlare di lunghezze, partiamo da due punti $O$ e $I$ e chiamiamo 1 la loro distanza. Questo segmento $OI$ è l'unità.

::: definition def:cns-constructible (Lunghezza costruibile)
Un numero positivo $a$ è una **lunghezza costruibile** se, partendo da due punti a distanza 1, una costruzione con riga e compasso produce due punti a distanza $a$.
:::

Per esempio, 2 è una lunghezza costruibile: copia due volte l'unità lungo una retta. Lo stesso vale per $\sqrt2$, la diagonale di un quadrato di lato 1, perché il quadrato si può costruire con perpendicolari. In questa sezione ne troviamo molte altre, con le quattro operazioni aritmetiche e la radice quadrata.

## Somme, differenze e parti uguali

Siano $a$ e $b$ lunghezze costruibili. Copia un segmento di lunghezza $a$ su una retta, da un punto $X$ a un punto $Y$. Copia $b$ da $Y$ sulla semiretta opposta a $YX$, fino a un punto $Z$. Allora $Y$ è compreso tra $X$ e $Z$, e $XZ = a + b$. Se $a > b$, copia $b$ da $Y$ sulla semiretta $YX$ invece. Allora $XZ = a - b$. Quindi le somme e le differenze di lunghezze costruibili sono costruibili.

::: proposition prop:cns-divide (Divisione di un segmento in parti uguali)
Sia $AB$ un segmento e $n \ge 2$ un numero intero. Traccia una semiretta da $A$ che non giaccia sulla retta $AB$, e segna su di essa i punti $A_1, A_2, \ldots, A_n$ con $A A_1 = A_1 A_2 = \cdots = A_{n-1} A_n$. Per ciascuno di $A_1, \ldots, A_{n-1}$, traccia la parallela a $A_n B$ e essa incontra $AB$ in $B_1, \ldots, B_{n-1}$. Questi punti dividono $AB$ in $n$ parti uguali (@fig:cns-divide).
:::

::: figure fig:cns-divide {fig=s16-cns-divide width=0.6}
Cinque passi uguali su una semiretta da $A$, e le parallele a $A_5 B$. Dividono $AB$ in cinque parti uguali.
:::

::: proof
Le parallele esistono per la @prop:cns-parallel. Fissa $k$ con $1 \le k \le n - 1$. Per il @lem:smr-one-point il segmento $AB$ ha un punto $B_k$ tale che $A B_k / AB = k / n$. Nel triangolo $A A_n B$ si ha anche $A A_k / A A_n = k / n$, quindi per l'inverso di Talete (@thm:smr-intercept-converse) la retta $A_k B_k$ è parallela ad $A_n B$. Per l'assioma delle parallele è la parallela per $A_k$ che abbiamo tracciato. Quindi questa parallela incontra $AB$ nel punto $B_k$ con $A B_k = \frac{k}{n} AB$. Ciascuna parte $B_{k-1} B_k$ ha allora lunghezza $\frac1n AB$, con $B_0 = A$ e $B_n = B$.
:::

Le parallele della @fig:cns-divide tagliano passi uguali sulla semiretta, quindi per il @thm:pgm-equal-intercepts tagliano passi uguali anche su $AB$. Questo fornisce una seconda dimostrazione, senza il teorema di Talete.

## Prodotti e quozienti

Il teorema di Talete moltiplica e divide. La sua costruzione fondamentale ha un nome proprio.

::: proposition prop:cns-fourth (La quarta proporzionale)
Siano $a$, $b$ e $c$ delle lunghezze. Traccia due semirette, come nella @fig:cns-arithmetic (a), da un punto $O$ che non giacciano sulla stessa retta. Sulla prima semiretta segna $A$ e $B$ con $OA = a$ e $OB = b$. Sulla seconda semiretta segna $C$ con $OC = c$. La parallela ad $AC$ per $B$ incontra la seconda semiretta in un punto $X$, e
$$ OX = \frac{bc}{a} . $$
La lunghezza $OX$ è la **quarta proporzionale** di $a$, $b$ e $c$, perché $a : b = c : OX$.
:::

::: figure fig:cns-arithmetic {fig=s16-cns-arithmetic width=0.85}
(a) La parallela ad $AC$ per $B$ determina $OX = bc / a$. (b) Su una semicirconferenza di diametro $a + 1$, la perpendicolare in $H$ ha lunghezza $\sqrt a$.
:::

::: proof
Se $b = a$, allora $B = A$ e $X = C$, quindi $OX = c = bc / a$. Se $b > a$, il triangolo $OBX$ ha il punto $A$ sul lato $OB$ e il punto $C$ sul lato $OX$, con $AC$ parallelo a $BX$ (@fig:cns-arithmetic (a)). Per il @thm:smr-intercept, $OA / OB = OC / OX$, quindi $a / b = c / OX$ e $OX = bc / a$. Se $b < a$, lo stesso teorema nel triangolo $OAC$, con la parallela $BX$, dà $OB / OA = OX / OC$, e di nuovo $OX = bc / a$.
:::

Con $a = 1$ la costruzione dà il prodotto $bc$. Con $c = 1$ dà il quoziente $b / a$. Quindi i prodotti e i quozienti di lunghezze costruibili sono costruibili.

## Radici quadrate

::: proposition prop:cns-root (La radice quadrata di una lunghezza)
Sia $a$ una lunghezza. Su una retta, segna $A$, $H$ e $B$ con $H$ compreso tra $A$ e $B$, $AH = a$ e $HB = 1$. Traccia la circonferenza di diametro $AB$, e la perpendicolare ad $AB$ in $H$. La perpendicolare incontra la circonferenza in un punto $C$, e
$$ HC = \sqrt a . $$
:::

::: proof
Il punto medio di $AB$ si costruisce con la @prop:cns-perp-bisector, ed è il centro della circonferenza. Il punto $H$ è compreso tra $A$ e $B$, quindi è interno alla circonferenza per il @lem:cir-inside. Quindi la perpendicolare in $H$ è una retta per un punto interno alla circonferenza, e essa incontra la circonferenza in due punti (@prop:cir-line-distance). Sia $C$ uno di essi (@fig:cns-arithmetic (b)). Per il @cor:cir-semicircle (a), $\angle ACB = 90^\circ$, e $CH$ è l'altezza del triangolo rettangolo $ABC$ relativa all'ipotenusa. Per il @thm:pyt-altitude, $HC^2 = AH \cdot HB = a \cdot 1 = a$. Quindi $HC = \sqrt a$.
:::

La stessa figura con $AH = a$ e $HB = b$ dà $HC = \sqrt{ab}$, la media geometrica di $a$ e $b$ (@exr:cns-mean).

## Che cosa danno le operazioni

Le quattro proposizioni insieme danno il risultato principale di questa sezione.

::: theorem thm:cns-field (Le lunghezze costruibili)
Parti dal numero 1 e forma una catena finita di numeri. Ciascun nuovo numero della catena è la somma, la differenza, il prodotto o il quoziente di due numeri che lo precedono, oppure la radice quadrata di un numero che lo precede. Se ogni numero della catena è positivo, allora ogni numero della catena è una lunghezza costruibile.
:::

::: proof
Segui la catena in ordine. Il primo numero, 1, è l'unità. Ciascun numero successivo è ottenuto da lunghezze già costruite, con una delle costruzioni sopra. Una somma o una differenza si ottiene copiando segmenti, un prodotto o un quoziente con la @prop:cns-fourth, e una radice quadrata con la @prop:cns-root. Quindi dopo un numero finito di costruzioni si ha un segmento per ogni numero della catena.
:::

La condizione che ogni numero della catena sia positivo non è una vera limitazione. Una catena come $1 - 2 + 5$ si può riorganizzare come $(1 + 5) - 2$, e nello stesso modo ogni catena si può modificare in modo che usi solo numeri positivi e dia lo stesso risultato positivo. Diciamo quindi in breve: ogni numero positivo ottenuto da 1 con le quattro operazioni e le radici quadrate è una lunghezza costruibile.

::: example ex:cns-golden (Il rapporto aureo)
Il numero $\varphi = \frac{1 + \sqrt5}{2}$ è una lunghezza costruibile. Infatti, $5 = 1 + 1 + 1 + 1 + 1$, poi $\sqrt5$, poi $1 + \sqrt5$, poi il quoziente per 2. Un modo più breve: un triangolo rettangolo con i cateti 1 e 2 ha l'ipotenusa $\sqrt5$, per il teorema di Pitagora. Prolunga l'ipotenusa di 1 e divide a metà il risultato. Il numero $\varphi$ è il rapporto tra la diagonale e il lato di un pentagono regolare (@exr:cns-pentagon), e con esso il pentagono regolare si può costruire.
:::

Altri esempi: $\sqrt3$, $\sqrt{2 + \sqrt3}$, $\frac{3}{7}$ e $\sqrt[4]{2} = \sqrt{\sqrt2}$ sono lunghezze costruibili. Ogni lunghezza è costruibile? La risposta è no, e il motivo è un inverso del @thm:cns-field.

::: remark rem:cns-only-these (Solo queste lunghezze)
L'inverso del @thm:cns-field è anch'esso vero: ogni lunghezza costruibile si ottiene da 1 con le cinque operazioni. Ecco l'idea. Introduce coordinate nel piano, con $O = (0, 0)$ e $I = (1, 0)$. Una retta per due punti ha equazione $px + qy = s$, e una circonferenza ha equazione $(x - u)^2 + (y - v)^2 = t^2$, con numeri $p, q, s, u, v, t$ calcolati dalle coordinate dei punti precedenti con le quattro operazioni e le radici quadrate. Un nuovo punto risolve due di queste equazioni contemporaneamente. Due rette determinano un punto con le quattro operazioni. Una retta e una circonferenza, oppure due circonferenze, danno un'equazione di secondo grado, e le sue soluzioni richiedono una sola radice quadrata in più. Quindi le coordinate di ogni nuovo punto, e le sue distanze, sono costruite da 1 con le cinque operazioni. Il Capitolo 12 introduce le coordinate nel piano, e un volume successivo (A5, Capitolo 3) scrive questa dimostrazione per esteso.
:::

::: check chk:cns-lengths
1. Quali costruzioni danno $\frac{2}{3}$ a partire dall'unità?
2. Nella @prop:cns-root, prendi $AH = 9$ e $HB = 1$. Quanto è lungo $HC$?
3. $\sqrt{1 + \sqrt{2}}$ è una lunghezza costruibile? $\sqrt{\pi}$ si ottiene da 1 con le cinque operazioni?
:::
