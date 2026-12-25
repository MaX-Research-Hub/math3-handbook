---
title: Un triangolo da tre lati
source: content/S12-geometry-and-transformations/03-ruler-and-compass/02-ruc-three-sides.md
source_hash: "9bd39628"
translator: agent
reviewed_by: ""
---

I giardinieri dell'inizio del capitolo hanno costruito un triangolo con tre lunghezze. Su carta fai lo stesso con il compasso al posto delle corde, e scopri quali tre lunghezze non formano nessun triangolo.

## Tre lati, tre passi

Supponi di voler un triangolo con lati di 6 cm, 5 cm e 4 cm. La @fig:ruc-sss-steps mostra i passi.

::: figure fig:ruc-sss-steps {fig=s12-ruc-sss-steps width=0.95}
(a) Disegna il lato AB di 6 cm. (b) Disegna un arco con centro in A e raggio 5 cm. (c) Disegna un arco con centro in B e raggio 4 cm. Gli archi si incontrano in C. Unisci C ad A e a B.
:::

::: example ex:ruc-sss (Un triangolo con lati di 6 cm, 5 cm e 4 cm)
Passo 1. Disegna una retta, segna un punto $A$ su di essa e riporta la lunghezza 6 cm da $A$ lungo la retta. Chiama l'estremo $B$.

Passo 2. Apri il compasso a 5 cm. Metti la punta su $A$ e disegna un arco sopra la retta.

Passo 3. Apri il compasso a 4 cm. Metti la punta su $B$ e disegna un arco che taglia il primo arco. Chiama l'incrocio $C$.

Passo 4. Disegna i segmenti $AC$ e $BC$.

Perché funziona: $C$ sta sulla circonferenza di centro $A$ e raggio 5 cm, quindi $AC = 5$ cm. Sta anche sulla circonferenza di centro $B$ e raggio 4 cm, quindi $BC = 4$ cm. E $AB = 6$ cm dallo Passo 1.
:::

Misura gli angoli del tuo triangolo con un goniometro. Dovresti trovare circa $83^\circ$, $56^\circ$ e $41^\circ$, e i tre hanno somma $180^\circ$, come dimostra il Capitolo 2 per ogni triangolo.

Le due circonferenze si incontrano due volte: una sopra la retta $AB$ e una sotto. La @fig:ruc-two-triangles mostra entrambi gli incroci, $C$ e $C'$.

::: figure fig:ruc-two-triangles {fig=s12-ruc-two-triangles width=0.55}
Gli archi si incontrano in C sopra AB e in C' sotto AB. I triangoli ABC e ABC' hanno gli stessi tre lati. Se pieghi la carta lungo AB, uno cade sull'altro.
:::

Se pieghi la carta lungo la retta $AB$, il punto $C'$ cade su $C$, e i due triangoli si sovrappongono. Quindi il secondo incrocio dà lo stesso triangolo in una nuova posizione. Il Capitolo 4 chiama questa piega una simmetria assiale, e il Capitolo 5 dimostra che due triangoli con gli stessi tre lati hanno sempre anche gli stessi angoli. Quindi tre lunghezze fissano la forma e le dimensioni di un triangolo.

## La prima costruzione di Euclide

Il matematico greco Euclide scrisse gli *Elementi* circa 2300 anni fa. La sua prima costruzione dà un triangolo con tre lati uguali su un segmento dato [@joyce1996c]. La @fig:ruc-equilateral la mostra.

::: figure fig:ruc-equilateral {fig=s12-ruc-equilateral width=0.6}
La circonferenza di centro A passante per B e la circonferenza di centro B passante per A si incontrano in C. I tre lati AB, BC e CA hanno la stessa lunghezza, il raggio di entrambe le circonferenze.
:::

::: proposition prop:ruc-equilateral (Un triangolo equilatero su un segmento)
Sia $AB$ un segmento. Disegna la circonferenza di centro $A$ passante per $B$ e la circonferenza di centro $B$ passante per $A$, e sia $C$ un punto in cui si incontrano. Allora il triangolo $ABC$ è equilatero.
:::

::: proof
Il punto $C$ sta sulla circonferenza di centro $A$ e raggio $AB$. Quindi $AC = AB$. Il punto $C$ sta anche sulla circonferenza di centro $B$ e raggio $BA$. Quindi $BC = BA$. Perciò $AC$, $BC$ e $AB$ hanno tutti la lunghezza $AB$, e il triangolo $ABC$ è equilatero.
:::

La dimostrazione usa solo il significato di circonferenza, due volte. Con la @prop:ruc-equilateral ottieni un angolo di $60^\circ$ senza goniometro, perché ogni angolo di un triangolo equilatero misura $60^\circ$. Il Capitolo 2 lo dimostra, e la @sec:ruc-perpendiculars lo usa.

## Quando non c'è nessun triangolo

Ora prova con le lunghezze 2 cm, 3 cm e 6 cm. Disegna $AB = 6$ cm, un arco con centro in $A$ e raggio 2 cm, e un arco con centro in $B$ e raggio 3 cm. Gli archi non si incontrano mai, come nella @fig:ruc-no-triangle (a). I due lati corti insieme misurano 5 cm e non bastano a coprire 6 cm.

::: figure fig:ruc-no-triangle {fig=s12-ruc-no-triangle width=0.9}
(a) Con AB = 6 cm e raggi di 2 cm e 3 cm, le circonferenze non si incontrano. (b) Con AB = 7 cm e raggi di 3 cm e 4 cm, le circonferenze si toccano in un punto T del segmento AB.
:::

Poi prova con 3 cm, 4 cm e 7 cm. Le circonferenze di centro $A$ e $B$ si toccano in un punto $T$, e $T$ sta sul segmento $AB$, come nella @fig:ruc-no-triangle (b). I tre punti $A$, $T$ e $B$ stanno su una retta. È un segmento di 7 cm con un punto dentro, non un triangolo.

Queste due prove suggeriscono una regola: la strada diritta è più corta di una deviazione. Prendiamo il prossimo fatto come fatto fondamentale della geometria, senza dimostrazione, come fanno molti libri di scuola.

::: proposition prop:ruc-shortest-path (Il cammino più breve, un fatto fondamentale)
Fra tutti i cammini da un punto $A$ a un punto $B$, il segmento $AB$ è il più breve. Ogni altro cammino, come un cammino per un punto che non sta sul segmento $AB$, è più lungo.
:::

::: theorem thm:ruc-triangle-inequality (La disuguaglianza triangolare)
In ogni triangolo $ABC$,
$$AB < AC + CB, \qquad AC < AB + BC, \qquad BC < BA + AC.$$
Ogni lato è più corto della somma degli altri due lati.
:::

::: proof
Dimostriamo $AB < AC + CB$. Le altre due disuguaglianze si dimostrano nello stesso modo, con le lettere in ordine diverso. Vai da $A$ a $C$ lungo una retta, e poi da $C$ a $B$. Questo è un cammino da $A$ a $B$ di lunghezza $AC + CB$. Il punto $C$ è un vertice del triangolo, quindi non sta sul segmento $AB$. Per la @prop:ruc-shortest-path, il cammino per $C$ è più lungo di $AB$. Quindi $AB < AC + CB$.
:::

L'enunciato del @thm:ruc-triangle-inequality è la **disuguaglianza triangolare**.

Quando provi tre lunghezze, non devi controllare tutte e tre le disuguaglianze. Basta controllare la più lunga.

::: proposition prop:ruc-longest-test (Il criterio del lato più lungo)
Siano $a$, $b$ e $c$ tre lunghezze, e sia $c$ la più lunga. Se $c < a + b$, allora vale anche $a < b + c$ e $b < a + c$.
:::

::: proof
Poiché $c$ è la lunghezza più lunga, $a \le c$, e $c < b + c$ perché $b$ è maggiore di $0$. Quindi $a < b + c$. Allo stesso modo, $b \le c < a + c$.
:::

Anche Euclide costruì un triangolo con tre lunghezze, nel suo Libro I, Proposizione 22, e chiese la stessa condizione [@joyce1996c]. Perché la costruzione funzioni, le due circonferenze devono incontrarsi. Euclide lo ricavò dalla figura, senza dirlo. Noi lo prendiamo come secondo fatto fondamentale.

::: proposition prop:ruc-circles-cross (Quando due circonferenze si incontrano, un fatto fondamentale)
Prendiamo due circonferenze di raggi $r$ e $s$, e sia $d$ la distanza tra i loro centri. Se $d < r + s$, e $d$ è maggiore della differenza tra $r$ e $s$, allora le circonferenze si incontrano in due punti, uno per parte rispetto alla retta dei centri.
:::

Con questo fatto, il criterio del lato più lungo ci dice esattamente quando esiste un triangolo.

::: proposition prop:ruc-sss-exists (Tre lunghezze che formano un triangolo)
Siano $a$, $b$ e $c$ tre lunghezze, e sia $c$ la più lunga. Esiste un triangolo con questi tre lati se $c < a + b$, e non esiste nessun triangolo di questo tipo se $c \ge a + b$.
:::

Se $c \ge a + b$, un triangolo con questi lati violerebbe il @thm:ruc-triangle-inequality, quindi non esiste. Se $c < a + b$, disegna $AB = c$ e le circonferenze di centro $A$ e $B$ con raggi $b$ e $a$. La distanza $c$ tra i centri è minore di $a + b$. È anche maggiore della differenza tra $a$ e $b$, perché $c$ è la lunghezza più lunga. Quindi le circonferenze si incontrano per la @prop:ruc-circles-cross, e la costruzione dell'@ex:ruc-sss funziona.

::: example ex:ruc-test-lengths (Quali lunghezze formano un triangolo?)
Prova le lunghezze 4 cm, 7 cm e 10 cm. La più lunga è 10 cm, e $4 + 7 = 11$. Poiché $10 < 11$, esiste un triangolo.

Prova 4 cm, 6 cm e 10 cm. La più lunga è 10 cm, e $4 + 6 = 10$. Poiché 10 non è minore di 10, non esiste nessun triangolo. Le circonferenze si toccano sul segmento, come nella @fig:ruc-no-triangle (b).
:::

::: pitfall pit:ruc-any-three (Non tutte le terne di lunghezze formano un triangolo)
Uno studente dice che tre bastoncini qualsiasi formano un triangolo, se li spingi con abbastanza forza. I bastoncini di 5 cm, 2 cm e 1 cm mostrano l'errore. I due bastoncini corti insieme arrivano solo a 3 cm, e il vuoto di 2 cm resta aperto. Quindi i giardinieri dell'inizio del capitolo non possono fare un'aiuola con lati di 5 m, 2 m e 1 m.
:::

::: check chk:ruc-three-sides
1. Quali di queste formano un triangolo: 3, 5 e 7 cm; 2, 4 e 6 cm; 1, 1 e 1 cm?
2. Un triangolo ha due lati di 5 cm e 8 cm. Il terzo lato può essere 2 cm? Può essere 12 cm?
3. Nella @prop:ruc-equilateral, perché $AC = AB$?
:::
