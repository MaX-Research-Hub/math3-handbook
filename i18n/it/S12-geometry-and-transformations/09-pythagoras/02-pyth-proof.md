---
title: La dimostrazione
source: content/S12-geometry-and-transformations/09-pythagoras/02-pyth-proof.md
source_hash: "cec0c940"
translator: agent
reviewed_by: ""
---

Ecco la regola che suggerisce la tabella della @sec:pyth-squares. La sua dimostrazione usa solo le aree, e la puoi fare con le forbici.

::: theorem thm:pyth-theorem (Teorema di Pitagora)
In un triangolo rettangolo con cateti $a$ e $b$ e ipotenusa $c$,
$$
a^2 + b^2 = c^2 .
$$
Il quadrato costruito sull'ipotenusa ha la stessa area dei due quadrati costruiti sui cateti messi insieme.
:::

L'enunciato del @thm:pyth-theorem è il **teorema di Pitagora**. Lo hai già incontrato con questo nome.

## Taglia e sposta

Ritaglia quattro copie del triangolo rettangolo su carta. Poi disegna due quadrati di lato $a + b$. Metti i quattro triangoli in ogni quadrato nei due modi della @fig:pyth-proof.

::: figure fig:pyth-proof {fig=s12-pyth-proof width=0.95}
Due quadrati di lato $a + b$ con gli stessi quattro triangoli rettangoli. (a) I triangoli stanno nei quattro angoli e lasciano una figura di lato $c$ in mezzo. (b) I triangoli formano due rettangoli di $a$ per $b$ e lasciano un quadrato di lato $a$ e un quadrato di lato $b$.
:::

In (a), ogni lato del quadrato grande è diviso in una parte $a$ e una parte $b$, nello stesso ordine quando fai il giro del quadrato. I quattro triangoli entrano esattamente nei quattro angoli, e le loro ipotenuse formano in mezzo una figura con quattro lati di lunghezza $c$. In (b), i triangoli formano due rettangoli in due angoli. Quello che resta è un quadrato di lato $a$ e un quadrato di lato $b$.

::: proof
I due quadrati grandi hanno la stessa area, $(a + b)^2$. Ognuno contiene gli stessi quattro triangoli. Togliamo i quattro triangoli da entrambi. In (a) resta la figura interna. In (b) restano i due quadrati con le aree $a^2$ e $b^2$. Aree uguali meno aree uguali danno aree uguali. Quindi la figura interna di (a) ha area $a^2 + b^2$.

La figura interna ha quattro lati di lunghezza $c$. Più avanti mostriamo che i suoi angoli sono retti. Allora è un quadrato di lato $c$, e la sua area è $c^2$. Quindi $a^2 + b^2 = c^2$.
:::

## La figura interna è un quadrato

Una figura con quattro lati uguali non è sempre un quadrato. Un rombo ha quattro lati uguali e nessun angolo retto. Quindi la dimostrazione deve mostrare che ogni angolo della figura interna è un angolo retto. Un disegno che sembra un quadrato non basta.

Chiamiamo gli angoli acuti del triangolo rettangolo $\alpha$ e $\beta$, con $\alpha$ opposto al cateto $a$ e $\beta$ opposto al cateto $b$. Per la somma degli angoli di un triangolo (@thm:asum-triangle-sum), $\alpha + \beta + 90^\circ = 180^\circ$. Quindi
$$
\alpha + \beta = 90^\circ .
$$
La @fig:pyth-corner mostra il vertice $P$ della figura interna sul lato inferiore del quadrato grande.

::: figure fig:pyth-corner {fig=s12-pyth-corner width=0.45}
Nel punto $P$ del lato inferiore, il triangolo di sinistra ha l'angolo $\beta$ e il triangolo di destra ha l'angolo $\alpha$. L'angolo della figura interna è fra i due.
:::

Il triangolo di sinistra ha in $P$ il suo angolo opposto al cateto $b$, quindi con $\beta$. Il triangolo di destra ha in $P$ il suo angolo opposto al cateto $a$, quindi con $\alpha$. I tre angoli in $P$ riempiono l'angolo piatto del lato inferiore. Quindi l'angolo della figura interna è
$$
180^\circ - (\alpha + \beta) = 180^\circ - 90^\circ = 90^\circ .
$$
Per gli altri tre angoli vale lo stesso ragionamento, ciascuno sul lato successivo del quadrato grande. Quindi tutti e quattro gli angoli sono retti, e la figura interna è un quadrato. Questo completa la dimostrazione.

::: note {for=teachers}
Un quarto di giro attorno al centro del quadrato grande porta ogni triangolo della @fig:pyth-proof (a) al successivo (Capitolo 4, @def:mov-turn). Questo spiega perché i pezzi combaciano. La dimostrazione qui sopra non ne ha bisogno: usa solo le lunghezze dei lati e la somma degli angoli.
:::

## La dimostrazione con l'algebra

La stessa dimostrazione si può scrivere solo con i numeri. In (a), il quadrato grande è il quadrato interno più quattro triangoli:
$$
(a + b)^2 = c^2 + 4 \cdot \tfrac{1}{2}ab = c^2 + 2ab .
$$
In (b), il quadrato grande è due quadrati e due rettangoli:
$$
(a + b)^2 = a^2 + b^2 + 2ab .
$$
I membri di sinistra sono uguali, quindi $c^2 + 2ab = a^2 + b^2 + 2ab$. Togliamo $2ab$ da entrambi i membri: $c^2 = a^2 + b^2$.

La seconda riga è una regola per il quadrato di un binomio, letta da un disegno. S15 la dimostra per tutti i numeri con l'algebra. Qui ce ne serve solo per le lunghezze, e il disegno (b) è la sua dimostrazione.

## Il parco

Ora possiamo rispondere alla domanda dell'inizio. I due tratti del sentiero e il percorso attraverso il prato formano un triangolo rettangolo con cateti 40 m e 30 m. Sia $d$ la lunghezza del percorso attraverso il prato, in metri. Per il @thm:pyth-theorem,
$$
d^2 = 40^2 + 30^2 = 1600 + 900 = 2500 .
$$
La lunghezza $d$ è 0 o positiva, quindi $d = \sqrt{2500} = 50$. Il percorso attraverso il prato è lungo 50 m, 20 m in meno del sentiero.

::: check chk:pyth-proof
1. Nella @fig:pyth-proof, prendi $a = 2$ e $b = 5$. Calcola l'area del quadrato grande, l'area dei quattro triangoli e l'area del quadrato interno.
2. Perché non basta dire che la figura interna ha quattro lati di lunghezza $c$?
3. Un rettangolo ha lati 12 cm e 5 cm. Quanto è lunga la sua diagonale?
:::
