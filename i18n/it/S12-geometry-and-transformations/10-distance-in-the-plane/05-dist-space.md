---
title: Distanze in un parallelepipedo
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/05-dist-space.md
source_hash: "b69c7a65"
translator: agent
reviewed_by: ""
---

Le stanze, le scatole e le custodie che ci circondano non sono piatte. In questa sezione il teorema di Pitagora passa dal piano allo spazio, in due passi.

## La diagonale del solido

Un [[cuboid|parallelepipedo rettangolo]] ha 8 vertici. Due vertici che non stanno sulla stessa faccia sono vertici opposti. Una **diagonale del solido** di un parallelepipedo è il segmento che unisce due vertici opposti. Passa per l'interno del solido. Un parallelepipedo ha quattro diagonali del solido. Nell'@exr:pyth-box del Capitolo 9 hai già trovato la lunghezza di una di queste diagonali, per un solo parallelepipedo. Ora lo facciamo per ogni parallelepipedo. La @fig:dist-box mostra un parallelepipedo con gli spigoli $a$, $b$ e $c$.

::: figure fig:dist-box {fig=s12-dist-box width=0.5}
Un parallelepipedo con gli spigoli $a$, $b$ e $c$. La diagonale $AE$ della base e lo spigolo verticale $EG$ formano un angolo retto in $E$. La diagonale del solido $AG$ è l'ipotenusa del triangolo $AEG$.
:::

::: theorem thm:dist-space-diagonal (La diagonale del solido di un parallelepipedo)
Un parallelepipedo con gli spigoli $a$, $b$ e $c$ ha la diagonale del solido
$$
d = \sqrt{a^2 + b^2 + c^2} .
$$
:::

::: proof
Il parallelepipedo ha la base $a$ per $b$ e l'altezza $c$. Passo 1: la base è un rettangolo, e $AE$ è la sua diagonale. La diagonale divide la base in due triangoli rettangoli con cateti $a$ e $b$, quindi $AE^2 = a^2 + b^2$ per il @thm:pyth-theorem.

Passo 2: lo spigolo $EG$ è verticale, quindi è perpendicolare a ogni retta della base passante per $E$, anche ad $AE$. Quindi il triangolo $AEG$ ha un angolo retto in $E$, con cateti $AE$ ed $EG = c$. Di nuovo per il @thm:pyth-theorem,
$$
AG^2 = AE^2 + c^2 = a^2 + b^2 + c^2 .
$$
Quindi $AG = \sqrt{a^2 + b^2 + c^2}$. Le altre tre diagonali del solido hanno la stessa lunghezza, per gli stessi passi.
:::

::: example ex:dist-pencil (La matita più lunga)
Una custodia è lunga 8 cm, larga 4 cm e alta 1 cm. Quanto può essere lunga una matita sottile, se deve stare nella custodia?

Soluzione. Il segmento più lungo nel parallelepipedo è una diagonale del solido. La sua lunghezza è
$$
\sqrt{8^2 + 4^2 + 1^2} = \sqrt{64 + 16 + 1} = \sqrt{81} = 9 \text{ cm}.
$$
Una matita sottile lunga fino a 9 cm ci sta. La diagonale della base è solo $\sqrt{80} \approx 8.94$ cm, quindi la matita deve essere inclinata.
:::

::: example ex:dist-room (Una corda in una stanza)
Una stanza è lunga 5 m, larga 4 m e alta 2.5 m. Una corda va dritta da un vertice del pavimento al vertice opposto del soffitto. Quanto è lunga la corda?

Soluzione. La corda è una diagonale del solido, quindi la sua lunghezza è
$$
\sqrt{5^2 + 4^2 + 2.5^2} = \sqrt{25 + 16 + 6.25} = \sqrt{47.25} \approx 6.87 \text{ m}.
$$
:::

Un cubo di spigolo $s$ ha la diagonale del solido $\sqrt{s^2 + s^2 + s^2} = \sqrt{3s^2} = s\sqrt{3}$. Per esempio, un cubo di spigolo 10 cm ha la diagonale del solido $10\sqrt{3} \approx 17.3$ cm.

::: pitfall pit:dist-face-diagonal (Una diagonale di faccia non è una diagonale del solido)
Uno studente trova la diagonale di un parallelepipedo di 8 cm per 4 cm per 1 cm come $\sqrt{8^2 + 4^2} \approx 8.94$ cm. Questa è la diagonale di una faccia. Usa due spigoli. La diagonale del solido usa tutti e tre gli spigoli, ed è più lunga.
:::

## Punti con tre coordinate

Per indicare la posizione di un punto nello spazio, usiamo tre assi per l'origine $O$, perpendicolari tra loro a due a due. Un punto ha tre coordinate $(x, y, z)$: le prime due danno la posizione sul pavimento, e la terza dà l'altezza. La @fig:dist-space mostra il punto $P(2, 3, 6)$ come vertice di un parallelepipedo con spigoli 2, 3 e 6 lungo gli assi.

::: figure fig:dist-space {fig=s12-dist-space width=0.4}
Gli assi $x$, $y$ e $z$ lungo tre spigoli di un parallelepipedo. Il vertice $P$ ha coordinate $(2, 3, 6)$, e la diagonale del solido $OP$ ha lunghezza 7.
:::

Il segmento $OP$ è una diagonale del solido di questo parallelepipedo, quindi il @thm:dist-space-diagonal dà
$$
OP = \sqrt{2^2 + 3^2 + 6^2} = \sqrt{4 + 9 + 36} = \sqrt{49} = 7 .
$$
 Allo stesso modo, il punto $P(x, y, z)$ ha distanza $\sqrt{x^2 + y^2 + z^2}$ dall'origine. Questa è la @prop:dist-origin con un quadrato in più. La distanza tra due punti nello spazio ha tre quadrati: sottrai le coordinate a coppie, eleva al quadrato, somma e prendi la radice quadrata.

::: check chk:dist-space
1. Trova la diagonale del solido di un parallelepipedo con spigoli 2 cm, 6 cm e 9 cm.
2. Trova la diagonale del solido di un cubo di spigolo 4 cm. Dai una risposta esatta.
3. Trova la distanza dall'origine del punto $(2, -10, 11)$.
:::
