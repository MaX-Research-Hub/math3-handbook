---
title: Lati e angoli
source: content/S12-geometry-and-transformations/03-ruler-and-compass/03-ruc-sides-and-angles.md
source_hash: "6d080fe7"
translator: agent
reviewed_by: ""
---

Tre lati fissano un triangolo. Ma spesso un problema dà anche degli angoli. In questa sezione copi un angolo e poi costruisci triangoli a partire da lati e angoli.

## Copiare un angolo

Hai un angolo con vertice $O$ e una semiretta che parte da un punto $P$. Vuoi un angolo della stessa ampiezza in $P$, con la semiretta come uno dei lati. La @fig:ruc-copy-angle mostra la costruzione.

::: figure fig:ruc-copy-angle {fig=s12-ruc-copy-angle width=0.85}
(a) Un arco con centro in O taglia i lati dell'angolo dato in A e B. (b) Lo stesso arco con centro in P taglia la semiretta in A'. Un arco con centro in A' e raggio AB taglia il primo arco in B'. La semiretta da P per B' dà la copia.
:::

::: example ex:ruc-copy-angle (Copiare un angolo)
Passo 1. Disegna un arco con centro $O$ che taglia entrambi i lati dell'angolo dato. Chiama i punti d'intersezione $A$ e $B$.

Passo 2. Mantieni la stessa apertura. Disegna lo stesso arco con centro $P$, in modo che tagli la semiretta. Chiama il punto d'intersezione $A'$.

Passo 3. Apri il compasso alla lunghezza $AB$. Metti la punta in $A'$ e taglia l'arco del Passo 2. Chiama il punto d'intersezione $B'$.

Passo 4. Disegna la semiretta da $P$ per $B'$. L'angolo $A'PB'$ è la copia.
:::

Perché funziona? Guarda i due triangoli $OAB$ e $PA'B'$. I lati $OA$, $OB$, $PA'$ e $PB'$ hanno tutti il raggio del primo arco. I lati $AB$ e $A'B'$ hanno la lunghezza del Passo 3. Quindi i due triangoli hanno gli stessi tre lati.

Nella @sec:ruc-three-sides hai visto che tre lati fissano un triangolo. Il Capitolo 5 dimostra che due triangoli con gli stessi tre lati hanno anche gli stessi angoli (@thm:cng-sss). Quindi l'angolo in $P$ è uguale all'angolo in $O$. Per ora, controlla la tua copia con un goniometro.

::: proposition prop:ruc-copy-angle (La copia ha la stessa ampiezza)
Nella costruzione dell'@ex:ruc-copy-angle, l'angolo $A'PB'$ è uguale all'angolo $AOB$.
:::

## Due lati e l'angolo compreso

Supponi di conoscere due lati di un triangolo e l'angolo in cui si incontrano. Per esempio, $AB = 5$ cm, $AC = 4$ cm e l'angolo in $A$ è $50^\circ$. L'angolo in $A$ è compreso tra i due lati dati. La @fig:ruc-sas-asa (a) mostra il triangolo.

::: figure fig:ruc-sas-asa {fig=s12-ruc-sas-asa width=0.95}
(a) Due lati di 5 cm e 4 cm con l'angolo di 50 gradi compreso tra loro. (b) Un lato di 6 cm con gli angoli di 40 e 70 gradi ai suoi estremi. In ogni caso c'è un solo triangolo.
:::

::: example ex:ruc-sas (Due lati e l'angolo compreso)
Passo 1. Disegna $AB = 5$ cm.

Passo 2. Costruisci un angolo di $50^\circ$ in $A$ con $AB$ come uno dei lati. Copia un angolo dato come nell'@ex:ruc-copy-angle, oppure usa un goniometro se l'angolo è dato come numero.

Passo 3. Sul nuovo lato, riporta la lunghezza 4 cm a partire da $A$. Chiama l'estremo $C$.

Passo 4. Disegna $BC$.
:::

Ogni passo ha un solo risultato, a parte il fatto che puoi disegnare l'angolo da una parte o dall'altra di $AB$. Quindi c'è un solo triangolo, a meno di una simmetria assiale. Il terzo lato $BC$ risulta di circa 3.9 cm.

## Un lato e due angoli

Ora supponi di conoscere un lato e gli angoli ai suoi due estremi. Per esempio, $AB = 6$ cm, l'angolo in $A$ è $40^\circ$ e l'angolo in $B$ è $70^\circ$. Disegna $AB$. Copia l'angolo di $40^\circ$ in $A$ e l'angolo di $70^\circ$ in $B$, entrambi dalla stessa parte di $AB$. I due nuovi lati si incontrano in $C$, come nella @fig:ruc-sas-asa (b).

I lati si incontrano solo se i due angoli insieme sono minori di $180^\circ$. Per il Capitolo 2 il terzo angolo è $180^\circ - 40^\circ - 70^\circ = 70^\circ$. Se i due angoli dati hanno per somma $180^\circ$ o più, i lati non si incontrano da quella parte e non esiste alcun triangolo.

::: example ex:ruc-asa (Un lato e due angoli)
Costruisci un triangolo con $AB = 6$ cm, un angolo di $40^\circ$ in $A$ e un angolo di $70^\circ$ in $B$. Misura $AC$.

I lati si incontrano in $C$. Gli angoli in $B$ e in $C$ sono entrambi $70^\circ$, e una riga dà $AC = 6$ cm, la lunghezza di $AB$. Il Capitolo 5 dimostra che due angoli uguali danno sempre due lati uguali (@thm:cng-base-angles-converse).
:::

## Due lati e un angolo non compreso

L'ultimo caso sembra simile al caso dei due lati e dell'angolo compreso, ma si comporta in modo diverso. Supponiamo che l'angolo in $A$ sia $30^\circ$, $AB = 6$ cm e $BC$ abbia una lunghezza data. L'angolo in $A$ non è compreso tra i lati $AB$ e $BC$.

Disegna l'angolo di $30^\circ$ in $A$ e riporta $AB = 6$ cm su uno dei lati. Il punto $C$ deve stare sull'altro lato e la sua distanza da $B$ deve essere la lunghezza data. Quindi $C$ è un punto d'intersezione dell'altro lato con una circonferenza di centro $B$. La @fig:ruc-ssa mostra che cosa può accadere.

::: figure fig:ruc-ssa {fig=s12-ruc-ssa width=0.95}
L'angolo in A è 30 gradi e AB = 6 cm. (a) Quando BC = 4 cm, la circonferenza di centro B taglia il lato due volte, in C e C'. (b) Quando BC = 3 cm, tocca il lato una volta, e l'angolo in C è retto. (c) Quando BC = 2 cm, non raggiunge il lato.
:::

- Se $BC = 4$ cm, la circonferenza taglia il lato due volte. I triangoli $ABC$ e $ABC'$ hanno entrambi l'angolo $30^\circ$ in $A$, $AB = 6$ cm e un terzo lato di 4 cm. Ma hanno forme diverse: l'angolo in $C$ è ottuso, mentre l'angolo in $C'$ è acuto.
- Se $BC = 3$ cm, la circonferenza tocca il lato una volta e l'angolo in $C$ è retto. C'è un solo triangolo.
- Se $BC = 2$ cm, la circonferenza non raggiunge il lato. Non esiste alcun triangolo.
- Se $BC$ è 6 cm o più, la circonferenza taglia il lato una volta, oltre il piede della perpendicolare. L'altra intersezione con la retta è in $A$ o dietro $A$, quindi non è un vertice di un triangolo. C'è un solo triangolo.

::: pitfall pit:ruc-ssa (Due lati e un altro angolo non fissano un triangolo)
Uno studente dice: «Conosco due lati e un angolo, quindi conosco il triangolo.» Questo è vero solo quando l'angolo è compreso tra i due lati. Quando l'angolo è opposto a uno dei lati dati, possono esserci due triangoli, un triangolo o nessuno. Disegna sempre la circonferenza e conta i punti d'intersezione sul lato.
:::

La tabella riassume i quattro casi di questo capitolo.

| Parti date | Quanti triangoli |
| --- | --- |
| tre lati | uno, se il più lungo è minore della somma degli altri; altrimenti nessuno |
| due lati e l'angolo compreso | uno |
| un lato e gli angoli ai suoi estremi | uno, se la somma dei due angoli è minore di $180^\circ$; altrimenti nessuno |
| due lati e un angolo non compreso | due, uno o nessuno |

Qui «uno» significa una sola forma e una sola grandezza. Puoi comunque disegnarlo da una parte o dall'altra del primo segmento.

::: check chk:ruc-sides-angles
1. Nella copia di un angolo, quali due triangoli hanno gli stessi tre lati?
2. Puoi costruire un triangolo con un lato di 5 cm e angoli di $100^\circ$ e $85^\circ$ ai suoi estremi? Perché?
3. L'angolo in $A$ è $30^\circ$ e $AB = 6$ cm. Quanti triangoli $ABC$ hanno $BC = 5$ cm?
:::
