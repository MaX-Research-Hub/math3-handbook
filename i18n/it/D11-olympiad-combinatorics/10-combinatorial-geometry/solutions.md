---
title: Soluzioni
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/solutions.md
source_hash: "9d1ba80d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cgeo-hull
1. I vertici sono $(0, 0)$, $(4, 0)$, $(4, 4)$ e $(0, 4)$. Il punto $(1, 2)$ appartiene al triangolo di vertici $(0, 0)$, $(0, 4)$, $(4, 4)$, e il punto $(3, 2)$ appartiene al triangolo di vertici $(0, 0)$, $(4, 0)$, $(4, 4)$.
2. Il punto $(2, 1)$ elimina $(1, 2)$, poiché $\operatorname{cross}((0, 0), (1, 2), (2, 1)) = -3$. Il punto $(3, 3)$ viene aggiunto dopo una svolta a sinistra. Poi $(4, 0)$ elimina $(3, 3)$ e dopo di esso $(2, 1)$, e la catena inferiore è $(0, 0)$, $(4, 0)$.
3. Tre vertici: sì, per un triangolo con due punti interni. Due vertici: no. L'inviluppo convesso di punti non allineati è un poligono, e ha almeno tre vertici.
:::

::: answer chk:cgeo-lines
1. $1 + \frac{5 \cdot 6}{2} = 16$ regioni, di cui $\binom{4}{2} = 6$ sono limitate.
2. Sei regioni, come spicchi di una torta, e nessuna di esse è limitata.
3. Due rette. Il colore cambia quattro volte lungo la circonferenza, e una retta incontra al massimo due dei quattro archi, quindi una retta non basta. La costruzione della @prop:cgeo-colombian con $n = 2$ usa due rette.
4. Allora un punto dell'altro colore può trovarsi all'interno della striscia, tra le due rette. Un punto così non è separato da $A$ e $B$ da nessuna delle due rette.
:::

::: answer chk:cgeo-rotating
1. $k = \lfloor 5/2 \rfloor = 2$. La retta passa per un punto, quindi $6 - 1 - 2 = 3$ punti si trovano alla sua destra.
2. Subito prima del cambio, la retta per $P$ ha altezza $\varepsilon t < 0$ in $x = t$, quindi $Q = (t, 0)$ sta sopra di essa, alla sua sinistra. Subito dopo il cambio, la retta per $Q$ di direzione $(1, -\varepsilon)$ ha altezza $-\varepsilon (0 - t) = \varepsilon t < 0$ in $x = 0$, quindi $P$ sta sopra di essa, anch'esso alla sua sinistra.
3. La passeggiata parte da 0, finisce in $-1$ e varia di uno a ogni passo. Quindi assume il valore $-1$ in qualche passo, ed esiste un primo passo in cui questo succede.
4. In una direzione speciale la retta può passare per due punti, in un cambio di perno. Allora il conteggio alla sua sinistra può non essere $k$, e il @lem:cgeo-parallel non si applica, poiché riguarda direzioni non speciali.
:::

::: answer chk:cgeo-triangulations
1. $10 - 3 = 7$ diagonali e $10 - 2 = 8$ triangoli.
2. Cinque: una per ogni vertice, da cui partono le due diagonali.
3. Colora $v_1$ con il primo colore, poi $v_2, v_3, v_4, v_5, v_6$ a turno con il secondo, terzo, secondo, terzo e secondo colore. Le classi hanno 1, 3 e 2 vertici. Una guardia in $v_1$ vede tutto l'esagono.
4. Archi $3, 3, 6$: sì, due archi dispari uguali. Archi $2, 2, 8$: no, non c'è alcun arco dispari, quindi nessun lato è buono. Archi $1, 5, 6$: no, i due lati buoni hanno lunghezze diverse.
:::

::: answer chk:cgeo-lattice
1. I cateti contengono 5 e 7 punti a coordinate intere, e il lato lungo da $(4, 0)$ a $(0, 6)$ ha $\gcd(4, 6) + 1 = 3$. I vertici sono contati due volte, quindi $B = 5 + 7 + 3 - 3 = 12$. L'area è 12, quindi $I = 12 - 6 + 1 = 7$.
2. No, poiché $\gcd(12, 18) = 6$. Il segmento contiene $6 + 1 = 7$ punti a coordinate intere: $(2k, 3k)$ per $k = 0, \dots, 6$.
3. I lati hanno vettori $(1, 2)$, $(-2, 1)$, $(-1, -2)$ e $(2, -1)$. Ciascuno ha lunghezza $\sqrt{5}$, quindi l'area è 5. Ciascun vettore ha coordinate coprime, quindi $B = 4$, e $I = 5 - 2 + 1 = 4$.
4. Gli estremi del segmento stanno sul bordo di $P$, quindi contano in $B$ e non in $I$. Solo gli altri $k - 2$ punti del segmento stanno all'interno di $P$.
:::

## Esercizi

::: solution exr:cgeo-corners-count
(a) I punti non sono tutti allineati. Un inviluppo convesso con al più due vertici sarebbe un punto o un segmento, e tutti i punti starebbero lì sopra. Quindi l'inviluppo convesso ha almeno tre vertici.

(b) Prendi $m$ vertici di un $m$-gono regolare, e colloca gli altri $8 - m$ punti vicino al centro, in posizione generale. Per $m = 8$ tutti e otto i punti sono vertici di un ottagono regolare. Per $m < 8$ i punti vicini al centro stanno in un triangolo di tre vertici, quindi per la @prop:cgeo-corner non sono vertici.
:::

::: solution exr:cgeo-chain-run
L'elenco ordinato è $(0, 0)$, $(1, 6)$, $(2, 3)$, $(3, 1)$, $(5, 4)$, $(6, 0)$. Nella catena inferiore $(2, 3)$ elimina $(1, 6)$, poi $(3, 1)$ elimina $(2, 3)$, e $(6, 0)$ elimina $(5, 4)$ e poi $(3, 1)$. La catena inferiore è $(0, 0)$, $(6, 0)$. Nella catena superiore, leggendo da destra a sinistra, $(5, 4)$ e poi $(3, 1)$ vengono aggiunti. Il punto $(2, 3)$ elimina $(3, 1)$, e $(1, 6)$ elimina $(2, 3)$. Infine, $(0, 0)$ viene aggiunto e tolto di nuovo. L'inviluppo convesso è $(0, 0)$, $(6, 0)$, $(5, 4)$, $(1, 6)$.
:::

::: solution exr:cgeo-regions-six
Per la @prop:lines-regions ci sono $1 + \frac{6 \cdot 7}{2} = 22$ regioni. Per la @prop:cgeo-bounded, $\binom{5}{2} = 10$ sono limitate e $2 \cdot 6 = 12$ sono illimitate. Sette rette danno $1 + 28 = 29$ regioni, che sono 7 in più. Di queste 29, $\binom{6}{2} = 15$ sono limitate e 14 illimitate, quindi 5 delle 7 nuove regioni sono limitate.
:::

::: solution exr:cgeo-pick-check
Tutti i lati stanno su linee della griglia, quindi ogni lato di lunghezza $\ell$ aggiunge $\ell$ punti sul bordo. I lati hanno lunghezze 5, 2, 3, 3, 2, 5, quindi $B = 20$. I punti interni sono $(1, 1)$, $(2, 1)$, $(3, 1)$, $(4, 1)$, $(1, 2)$, $(1, 3)$, $(1, 4)$, quindi $I = 7$. Allora $I + B/2 - 1 = 7 + 10 - 1 = 16$. Il poligono è un rettangolo $5 \times 2$ e un rettangolo $2 \times 3$ sopra di esso, con area $10 + 6 = 16$.
:::

::: solution exr:cgeo-visible-count
Per la @prop:cgeo-visible contiamo le coppie con $\gcd(a, b) = 1$. Per $a = 1, \dots, 6$ il numero di questi $b$ è $6, 3, 4, 3, 5, 2$, quindi 23 punti sono visibili. Con $a = 6$ i punti nascosti sono $(6, 2)$, nascosto da $(3, 1)$, poi $(6, 3)$, nascosto da $(2, 1)$, poi $(6, 4)$, nascosto da $(3, 2)$, e $(6, 6)$, nascosto da $(1, 1)$.
:::

::: solution exr:cgeo-comb-small
(a) Per il @thm:cgeo-art-gallery, $\lfloor 4/3 \rfloor = \lfloor 5/3 \rfloor = 1$ guardia basta. Nella dimostrazione, la guardia si trova in un vertice della classe di colore più piccola, e quel vertice appartiene a ogni triangolo.

(b) Prendi il pettine della @fig:cgeo-gallery con due denti: i vertici $(0, 0)$, $(4, 0)$, $(4, 3)$, $(3, 0.2)$, $(1, 0.2)$, $(0, 3)$. Un punto che vede la punta $(0, 3)$ sta nel dente sinistro o poco sotto di esso, e un punto che vede la punta $(4, 3)$ sta nel dente destro o poco sotto di esso. La base è così sottile che queste due parti non si incontrano, quindi una guardia non può vedere entrambe le punte.
:::

::: solution exr:cgeo-convex-count
Per la @prop:php-klein ciascuno dei $\binom{n}{5}$ insiemi di cinque punti contiene almeno un insieme di quattro punti in posizione convessa. Un insieme fisso di quattro punti appartiene a esattamente $n - 4$ insiemi di cinque, uno per ogni quinto punto. Quindi quando elenchiamo un insieme convesso di quattro punti per ogni insieme di cinque, ogni insieme convesso di quattro punti compare al massimo $n - 4$ volte. Perciò ce ne sono almeno $\binom{n}{5}/(n - 4)$.
:::

::: solution exr:cgeo-two-colour-regions
Assegna a ogni retta una direzione. Per una regione $R$, sia $c(R)$ il numero di rette che hanno $R$ alla loro sinistra; questo è ben definito, poiché una regione sta da un lato di ogni retta. Colora $R$ con il primo colore quando $c(R)$ è pari e con il secondo quando è dispari. Due regioni con un lato comune di lunghezza positiva stanno da parti diverse della retta che contiene tale lato. Stanno dalla stessa parte di ogni altra retta, poiché nessuna altra retta attraversa l'interno del lato comune. Quindi i loro valori di $c$ differiscono di uno, e i loro colori sono diversi.
:::

::: solution exr:cgeo-halving-count
Prendi un punto $q$, e una direzione non speciale. Siano $j$ i punti a sinistra della retta per $q$. Come nella dimostrazione del @lem:cgeo-turn, fai ruotare la direzione di $180°$. Il conteggio a sinistra passa da $j$ a $n - 1 - j$ a passi di uno. I due numeri $\frac{n-2}{2}$ e $\frac{n}{2}$ sono compresi tra $j$ e $n - 1 - j$, quindi a un certo momento il conteggio passa da uno all'altro. In quel momento la retta passa per $q$ e per un secondo punto $r$, e gli altri $n - 2$ punti si dividono in $\frac{n-2}{2}$ e $\frac{n-2}{2}$. Quindi la retta $qr$ è una retta dimezzante per $q$.

Ognuno degli $n$ punti sta su una retta dimezzante, e ogni retta dimezzante passa per esattamente due punti. Quindi ci sono almeno $n/2$ rette dimezzanti.
:::

::: solution exr:cgeo-windmill-hull
(a) All'inizio il conteggio a sinistra è 0, e per il @lem:cgeo-swap il conteggio resta 0 quando la retta passa per un solo punto.

(b) Ogni volta che la retta passa solo per il suo perno, tutti gli altri punti stanno strettamente alla sua destra, quindi il perno è un vertice. Viceversa, sia $q$ un vertice. Esiste una retta per $q$ con tutti gli altri punti strettamente da una parte; assegnale la direzione che li mette alla sua destra, e ruotala un poco in modo che la sua direzione non sia speciale. Come nella dimostrazione della @prop:cgeo-windmill, il mulino a vento raggiunge questa direzione una volta per ogni giro completo. In quel momento la retta ha conteggio 0 e questa direzione, quindi per l'unicità del @lem:cgeo-parallel è la retta per $q$, e $q$ è il perno.

(c) Un punto interno all'inviluppo convesso non è un vertice, quindi per la (b) non è mai un perno.
:::

::: solution exr:cgeo-angles
Prima dimostrazione. Supponi che al più due vertici abbiano angoli minori di $180°$. Gli altri $n - 2$ o più vertici hanno angoli di almeno $180°$, e gli angoli nei due vertici sono positivi. Quindi la somma è maggiore di $(n - 2) \cdot 180°$. Questo contraddice la somma degli angoli $(n - 2) \cdot 180°$ che segue dal @thm:cgeo-triangulation.

Seconda dimostrazione. L'inviluppo convesso dei vertici ha almeno tre vertici (@exr:cgeo-corners-count). Sia $c$ uno di essi, e sia $\ell$ una retta per $c$ con tutti gli altri vertici strettamente da una parte. Allora tutto il poligono sta da quella parte di $\ell$, e vicino a $c$ sta tra i suoi due lati in $c$. Quindi il suo angolo in $c$ è minore di $180°$.
:::

::: solution exr:cgeo-two-ears
Una triangolazione ha $n - 2$ triangoli, e ciascuno degli $n$ lati del poligono è lato di esattamente un triangolo. Un triangolo con tutti e tre i lati sul bordo sarebbe l'intero poligono, quindi per $n \ge 4$ ogni triangolo contiene al massimo due lati del poligono. Se al massimo un triangolo contenesse due lati, i triangoli conterrebbero al massimo $2 + (n - 3) = n - 1$ lati del poligono, meno di $n$. Quindi almeno due triangoli contengono due lati, e questi sono orecchi.
:::

::: solution exr:cgeo-pick-equilateral
Supponi che un triangolo a vertici interi sia equilatero di lato $s$. Il lato unisce due punti a coordinate intere, quindi $s^2 = a^2 + b^2$ per interi $a$, $b$, e $s^2$ è un intero positivo. Per l'@eq:cgeo-pick l'area $I + B/2 - 1$ è razionale. Ma l'area del triangolo equilatero è $\frac{\sqrt{3}}{4} s^2$, e $\sqrt{3}$ è irrazionale. È una contraddizione.
:::

::: solution exr:cgeo-isosceles-small
Numera i vertici $0, \dots, 7$.

(a) La somma degli archi è 8, e un triangolo iso-buono ha due archi dispari uguali. Quindi gli archi sono $1, 1, 6$ oppure $3, 3, 2$.

(b) Prendi il triangolo $0, 3, 6$ con archi $3, 3, 2$. Aggiungi le diagonali $0 2$ e $3 5$. I triangoli $0 1 2$, $3 4 5$ e $6 7 0$ hanno archi $1, 1, 6$. Con $0 3 6$ questo dà 4 triangoli iso-buoni, e la suddivisione usa le 5 diagonali $0 3$, $3 6$, $6 0$, $0 2$, $3 5$.

(c) Ritaglia i quattro triangoli $0 1 2$, $2 3 4$, $4 5 6$, $6 7 0$ con le diagonali $0 2$, $2 4$, $4 6$, $6 0$, e taglia il quadrato $0 2 4 6$ con la diagonale $0 4$. I quattro triangoli al bordo sono iso-buoni, e i due nel quadrato hanno archi $2, 2, 4$. Una ricerca al calcolatore su tutte le 132 suddivisioni dell'ottagono ne trova 36 con quattro triangoli iso-buoni e nessuna con più di quattro.
:::

::: solution exr:cgeo-pick-cases
(a) Ciascuno dei quattro lati del rettangolo contiene un vertice di $T$, poiché il rettangolo è il più piccolo. Tre vertici occupano quattro lati, quindi qualche vertice di $T$ sta su due lati. Questi due lati non sono opposti, poiché $T$ ha larghezza e altezza positive, quindi il vertice è un vertice del rettangolo.

(b) Sia $A$ un vertice di $T$ in un vertice del rettangolo. Ci sono tre casi.

- Gli altri due vertici $B$, $C$ stanno sui due lati del rettangolo che non contengono $A$, e nessuno dei due è un vertice del rettangolo. Allora il rettangolo è $T$ insieme a tre triangoli rettangoli, come nella @fig:cgeo-pick.
- Un secondo vertice $B$ di $T$ è un vertice adiacente del rettangolo, quindi $AB$ è un lato del rettangolo. Allora $C$ sta sul lato opposto, e il rettangolo è $T$ insieme ad al più due triangoli rettangoli.
- Un secondo vertice $B$ è il vertice opposto del rettangolo, quindi $AB$ è una diagonale. Allora $C$ sta all'interno del rettangolo o sul suo bordo, da una parte di $AB$. La metà del rettangolo dall'altra parte di $AB$ è un triangolo rettangolo. La metà dalla parte di $C$ è $T$ insieme a due triangoli rettangoli e al piccolo rettangolo che ha $C$ e un vertice del rettangolo grande come vertici opposti.

(c) I rettangoli e i triangoli rettangoli soddisfano la formula di Pick per i Passi 2 e 3. In ogni caso incolliamo i pezzi a $T$ uno alla volta, lungo segmenti tra punti a coordinate intere. Per il Passo 1, quando due dei tre poligoni soddisfano la formula, la soddisfa anche il terzo, quindi a ogni passo la formula passa dal poligono più grande a $T$ con meno pezzi. Alla fine essa vale per $T$.
:::

::: solution exr:cgeo-windmill-code
I conteggi 3 e 4 funzionano per ogni insieme. In una prova con 100 insiemi, i conteggi 2 e 5 hanno fallito per un solo insieme. I conteggi 1 e 6 hanno funzionato per circa un terzo degli insiemi, e i conteggi 0 e 7 non hanno funzionato per nessuno. Con 8 punti, $k = 3$ è il conteggio della @prop:cgeo-windmill. Per $k = 4$ la stessa dimostrazione funziona: nella dimostrazione del @lem:cgeo-turn il conteggio assume ogni valore tra $j$ e $7 - j$, e sia 3 sia 4 sono compresi tra questi due numeri. Quindi ogni punto $q$ ha una direzione con 4 punti a sinistra della retta per $q$, e il resto della dimostrazione non cambia. Lo stesso ragionamento mostra che un conteggio $k$ funziona per un insieme esattamente quando ogni punto ha una retta per esso con $k$ punti alla sua sinistra. Per $k \le 2$ o $k \ge 5$ un punto vicino al centro dell'insieme potrebbe non avere una retta così, e allora non è mai un perno. Per $k = 0$ e $k = 7$, l'@exr:cgeo-windmill-hull mostra che solo i vertici dell'inviluppo convesso sono perno, quindi questi conteggi funzionano solo quando tutti e 8 i punti sono vertici.
:::

::: solution exr:cgeo-hull-code
Un'esecuzione con seme 1 ha dato le medie 6.0, 12.3, 18.7, 23.7 e 30.9 vertici. Ogni volta che $n$ diventa dieci volte più grande si aggiungono circa 6 vertici, quindi la media cresce come un multiplo di $\ln n$. Il multiplo è vicino a $8/3$, poiché $\frac{8}{3} \ln 10 \approx 6.1$. La maggior parte dei punti sta all'interno dell'inviluppo convesso, e i vertici ne costituiscono una piccola frazione.
:::

::: hint exr:cgeo-chain-proof
Per la catena inferiore, usa l'induzione su $j$. Il punto letto per ultimo ha la $x$ più grande, quindi è un vertice della parte inferiore. Un punto $q$ della vecchia catena resta un vertice della parte inferiore esattamente quando il nuovo punto $r$ sta sopra la retta per $q$ e il suo punto successivo nella catena. Dimostra che i punti tolti dalla regola sono esattamente quelli che cessano di essere vertici, e che sono gli ultimi punti della catena. Per la catena superiore usa lo stesso ragionamento con la figura ruotata di $180°$.
:::

::: hint exr:cgeo-lattice-pentagon
Supponi che un pentagono a vertici interi convesso non abbia punti a coordinate intere interni, e prendine uno di area minima; le aree sono multipli di $\frac{1}{2}$ per l'@eq:cgeo-pick, quindi uno di area minima esiste. Per il principio dei cassetti due vertici hanno coordinate della stessa parità, quindi il loro punto medio $M$ è un punto a coordinate intere. Se i due vertici non sono adiacenti, $M$ sta all'interno del pentagono. Se sono adiacenti $A$ e $B$, sostituisci $A$ con $M$, e dimostra che il nuovo pentagono è convesso, ha area minore, e non ha punti a coordinate intere interni.
:::

::: hint exr:cgeo-circle-three
Prendi due vertici adiacenti $A$ e $B$ dell'inviluppo convesso, in modo che tutti gli altri punti stiano da una parte della retta $AB$. Per ogni altro punto $C$ considera l'angolo $ACB$. Dimostra che questi $2n + 1$ angoli sono distinti, e che $D$ sta all'interno della circonferenza per $A$, $B$, $C$ esattamente quando l'angolo $ADB$ è maggiore dell'angolo $ACB$. Prendi $C$ con l'angolo mediano.
:::

::: hint exr:cgeo-lines-triangles
Fissa una retta $\ell$. Tra i punti d'intersezione di due altre rette, prendi un punto $P$ più vicino a $\ell$. Le due rette per $P$ formano un triangolo con $\ell$. Dimostra che una retta che entrasse in questo triangolo creerebbe un punto d'intersezione più vicino a $\ell$. Per il conteggio, osserva che ogni triangolo ha tre lati.
:::
