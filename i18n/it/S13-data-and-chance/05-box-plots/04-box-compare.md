---
title: Confronto tra due gruppi
source: content/S13-data-and-chance/05-box-plots/04-box-compare.md
source_hash: "099f8c1f"
translator: agent
reviewed_by: ""
---

Ora possiamo rispondere alla domanda sui salti in lungo delle due classi. Troviamo la sintesi a cinque numeri di ciascuna classe e disegniamo i due diagrammi a scatola sulla stessa scala, uno sopra l'altro, come nella @fig:box-compare.

::: figure fig:box-compare {fig=s13-box-compare width=1}
I salti delle classi 7A e 7B come diagrammi a scatola sulla stessa scala. La mediana di 7A, 152 cm, è a destra di tutta la scatola di 7B.
:::

## Diagrammi a scatola affiancati

::: definition def:box-parallel (Diagrammi a scatola paralleli) {lean="none: a school picture of the box plots of several groups above one scale"}
I **diagrammi a scatola paralleli** sono i diagrammi a scatola di due o più gruppi, disegnati uno sopra l'altro sulla stessa scala.
:::

Con una sola scala per tutti i gruppi, l'occhio può confrontare le posizioni e le lunghezze delle parti. Per confrontare due gruppi, guarda quattro aspetti e scrivi ciascuno come una frase sui dati:

- il centro: quale mediana è maggiore, e di quanto;
- la dispersione: quale gruppo ha lo scarto interquartile e il campo di variazione maggiori;
- la sovrapposizione: quanta parte di una scatola sta in corrispondenza dell'altra;
- i valori anomali: un gruppo ha valori lontani dagli altri?

::: example ex:box-jumps (Quale classe salta più lontano?)
Confronta i salti delle classi 7A e 7B.

Passo 1. La sintesi a cinque numeri di 7A è 128, 142, 152, 163, 182, e quella di 7B è 118, 132, 140, 148, 160, in centimetri.

Passo 2. Il centro. La mediana di 7A è $152 - 140 = 12$ cm maggiore della mediana di 7B. Un alunno tipico di 7A salta più lontano di un alunno tipico di 7B.

Passo 3. La dispersione. Lo scarto interquartile di 7A è $163 - 142 = 21$ cm, e quello di 7B è $148 - 132 = 16$ cm. I campi di variazione sono 54 cm e 42 cm. I salti di 7A sono più dispersi.

Passo 4. La sovrapposizione e i valori anomali. Le scatole si sovrappongono da 142 a 148 cm. La mediana di 7A è maggiore di tutta la scatola di 7B. Le soglie di 7A sono 110.5 e 194.5, e quelle di 7B sono 108 e 172, quindi non ci sono valori anomali.

Passo 5. A parole: nel complesso, la classe 7A salta più lontano della classe 7B, e i suoi salti variano di più. Ma i gruppi si sovrappongono, e i salti migliori di 7B superano molti salti di 7A.
:::

La mediana di 7A, 152, è maggiore del quartile superiore di 7B, 148. Questo dice di più di «7A è un po' migliore».

::: proposition prop:box-median-above (Una mediana oltre l'altra scatola)
Due gruppi hanno dati quantitativi. Se la mediana del primo gruppo è maggiore del quartile superiore $Q_3$ del secondo gruppo, allora almeno metà dei valori del primo gruppo è maggiore di questo $Q_3$.
:::

::: proof
Sia il primo gruppo con $n$ valori in ordine. Quando $n$ è dispari, la mediana è il valore al posto centrale $\dfrac{n + 1}{2}$. I valori da questo posto fino alla fine sono maggiori o uguali alla mediana, e sono $\dfrac{n + 1}{2}$, più della metà. Quando $n$ è pari, la mediana è la media dei valori ai posti $\dfrac{n}{2}$ e $\dfrac{n}{2} + 1$. I valori dal posto $\dfrac{n}{2} + 1$ fino alla fine sono maggiori o uguali alla mediana, e sono $\dfrac{n}{2}$, metà dei valori. In entrambi i casi, almeno metà dei valori è maggiore o uguale alla mediana. La mediana è maggiore di $Q_3$ del secondo gruppo, quindi anche questi valori sono maggiori di quel $Q_3$.
:::

Per i salti, almeno metà di 7A, 8 alunni o più, ha saltato più di 148 cm. Infatti lo hanno fatto 9 alunni di 7A. Nella classe 7B ci sono riusciti solo in 3, circa un quarto della classe, come indica il quartile superiore.

::: example ex:box-not-same-scale (Un controesempio: due scale)
Kim disegna il diagramma a scatola di 7A sopra una scala da 120 a 190, e il diagramma a scatola di 7B sotto di esso sopra una scala da 110 a 170. Disegna le due scale larghe uguali sulla pagina. Ora le due scatole sembrano nella stessa posizione, anche se le mediane differiscono di 12 cm. Questi non sono diagrammi a scatola paralleli, perché le scale non sono uguali. I diagrammi a scatola si possono confrontare a occhio solo sulla stessa scala.
:::

::: pitfall pit:box-every (Una mediana maggiore non significa che tutti sono migliori)
Sam dice: «La mediana di 7A è maggiore, quindi ogni alunno di 7A salta più lontano di ogni alunno di 7B». Questo è sbagliato. I diagrammi a scatola confrontano i gruppi, non i singoli alunni. L'alunno migliore di 7B ha saltato 160 cm, più di quanto hanno saltato 10 alunni di 7A. Scrivi «nel complesso» o «un alunno tipico», e di' quanto i gruppi si sovrappongono.
:::

::: check chk:box-compare
1. Il gruppo P ha la sintesi a cinque numeri 10, 14, 18, 21, 25, e il gruppo Q ha 8, 15, 22, 26, 31. Quale gruppo ha la mediana maggiore? Quale ha lo scarto interquartile maggiore?
2. Per i gruppi della domanda 1, che cosa dice la @prop:box-median-above?
3. Perché i diagrammi a scatola paralleli devono usare la stessa scala?
4. Due gruppi hanno la stessa mediana, ma scarti interquartili diversi. Scrivi una frase per confrontarli.
:::
