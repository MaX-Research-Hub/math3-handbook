---
title: "Distorsioni nei campioni"
source: content/S22-statistics/01-studies-experiments/03-sty-bias.md
source_hash: "45192941"
translator: agent
reviewed_by: ""
---

Il sondaggio del Literary Digest ebbe un campione enorme e un errore enorme. Un campione più grande riduce l'errore casuale di una statistica, come ha mostrato S13 e come dimostrerà il Capitolo 8. Ma non fa nulla contro un errore che deriva dal modo in cui si sceglie il campione o da chi risponde. Un errore così è una distorsione. In questa sezione diamo un nome a tre tipi di distorsione e ne misuriamo uno in modo esatto.

## Distorsione da selezione

::: definition def:sty-selection-bias (Distorsione da selezione)
Un'indagine ha una **distorsione da selezione** quando il suo metodo di scelta del campione, o la sua lista di campionamento, esclude o favorisce sistematicamente una parte della popolazione.
:::

Un campione facile da raggiungere ha spesso una distorsione da selezione. Un giornalista che interroga gli acquirenti in un mercato a mezzogiorno in un giorno feriale esclude le persone al lavoro. Un sito web che chiede ai suoi lettori di votare riceve le risposte di chi legge il sito e ci tiene abbastanza da cliccare. Un campione così si sceglie da sé, e le persone con opinioni forti rispondono più spesso.

Il Literary Digest costruì la sua lista di 10 milioni di nomi principalmente da elenchi telefonici e liste di proprietari di automobili [@lusinchi2012]. Nel 1936 molti elettori poveri non avevano né il telefono né l'automobile. Per molto tempo questa lista è stata indicata come la causa del fallimento. Studi successivi hanno trovato una seconda causa, e alcuni la ritengono quella principale [@squire1988; @lusinchi2012].

## Distorsione da mancata risposta

Dei 10 milioni di persone che ricevettero una scheda, solo circa il 24% la rispedì [@lusinchi2012]. Le persone che rispondono a un'indagine possono essere diverse da quelle che non rispondono.

::: definition def:sty-nonresponse (Distorsione da mancata risposta)
Il **tasso di risposta** di un'indagine è la frazione delle persone scelte che rispondono. Un'indagine ha una **distorsione da mancata risposta** quando le persone che rispondono sono diverse, riguardo a ciò che si vuole sapere, da quelle scelte che non rispondono.
:::

L'entità di questa distorsione deriva da una media ponderata. Supponiamo che un gruppo abbia tasso di risposta $r$, con $0 < r < 1$. Sia $p_R$ la proporzione di persone con una data caratteristica tra chi risponde, e $p_N$ la proporzione tra chi non risponde. Sia $p$ la proporzione nell'intero gruppo.

::: proposition prop:sty-nonresponse (L'identità della mancata risposta)
Con queste notazioni,
$$ p = r\, p_R + (1 - r)\, p_N \quad\text{e}\quad p_R - p = (1 - r)(p_R - p_N) . $$ {#eq:sty-nonresponse}
:::

::: proof
Sia il gruppo composto da $m$ membri. Allora ne rispondono $rm$, e $p_R \cdot rm$ di questi hanno la caratteristica. Degli $(1 - r)m$ che non rispondono, $p_N (1 - r) m$ hanno la caratteristica. Quindi il gruppo ha $r p_R m + (1 - r) p_N m$ membri con la caratteristica, e dividendo per $m$ si ottiene la prima equazione. Per la seconda, scriviamo $p_R = r p_R + (1 - r) p_R$ e sottraiamo la prima equazione:
$$ p_R - p = (1 - r) p_R - (1 - r) p_N = (1 - r)(p_R - p_N) . $$
:::

La statistica che l'indagine riporta è $p_R$, perché vede solo chi risponde. La seconda equazione dice che il suo errore è il prodotto di due numeri: la frazione $1 - r$ di chi non risponde, e la differenza $p_R - p_N$ tra i due tipi di persone. La dimensione del campione non compare affatto.

::: corollary cor:sty-bounds (Che cosa consente di concludere)
Se si conoscono solo $r$ e $p_R$, allora la proporzione $p$ nell'intero gruppo può essere qualsiasi numero da $r p_R$ a $r p_R + 1 - r$.
:::

::: proof
L'incognita $p_N$ può essere qualsiasi proporzione da 0 a 1. Per l'@eq:sty-nonresponse, $p = r p_R + (1 - r) p_N$ è minima per $p_N = 0$ e massima per $p_N = 1$, e assume ogni valore tra i due.
:::

::: example ex:sty-digest (Il tasso di risposta del 1936)
Supponiamo che il 41% di chi rispedì la scheda fosse per Roosevelt, e usiamo il tasso di risposta $r = 0.24$. Allora il corollario consente qualsiasi valore di $p$ per la lista di 10 milioni, da $0.24 \cdot 0.41 \approx 0.10$ a $0.10 + 0.76 = 0.86$. La @fig:sty-nonresponse mostra questa fascia. Se le persone della lista avessero votato come l'intera nazione, con $p = 0.61$, allora per l'@eq:sty-nonresponse
$$ p_N = \frac{0.61 - 0.24 \cdot 0.41}{0.76} \approx 0.67 . $$
Quindi una differenza di 26 punti percentuali tra chi rispose e chi non rispose spiegherebbe tutto l'errore. Questo mostra che cosa è possibile, non che cosa accadde davvero.
:::

La differenza tra due percentuali si misura in **punti percentuali**. Sopra, $67\% - 41\% = 26$ punti percentuali. Misurato come variazione percentuale, l'aumento dal 41% al 67% è circa il 63%. La @sec:mis-percent mostra come si confondono questi due numeri.

::: figure fig:sty-nonresponse {fig=s22-sty-nonresponse width=0.85}
I valori possibili della proporzione $p$ in un gruppo quando il tasso di risposta è $r$ e il 41% di chi risponde dice sì. Con $r = 0.24$ la fascia va da circa 0.10 a 0.86. Si chiude solo per $r = 1$.
:::

::: pitfall pit:sty-large-sample (Un campione più grande non guarisce la distorsione)
Un campione distorto più grande riduce solo l'errore casuale. La distorsione resta, perché deriva dal metodo. Un piccolo campione casuale semplice con un alto tasso di risposta è meglio di un enorme campione di volontari. Il Literary Digest ebbe 2.4 milioni di risposte; un sondaggio ben progettato su qualche migliaio di persone avrebbe dato un risultato migliore.
:::

## Come è formulata la domanda

Una terza fonte di distorsione è la domanda stessa. Le persone rispondono alla domanda che sentono, e piccole variazioni nelle parole cambiano le risposte. Una domanda suggestiva propone la risposta, per esempio chiamando un attraversamento «pericoloso» prima di chiedere se l'attraversamento abbia bisogno di un semaforo. Una domanda può anche chiedere due cose insieme, come meno tasse e scuole migliori. Alcune persone danno la risposta che fa più bella figura invece di quella vera.

::: example ex:sty-wording (Due formulazioni)
Un consiglio comunale divide a caso il suo campione in due metà e pone loro due versioni della stessa domanda. I dati sono inventati. Alla domanda «Il comune dovrebbe spendere di più per la biblioteca?» il 62% risponde sì. Alla domanda «Il comune dovrebbe aumentare le tasse per spendere di più per la biblioteca?» il 38% risponde sì. Entrambe le domande riguardano lo stesso progetto, ma la seconda ne nomina il costo. Nessun numero è «l'» opinione del comune. Una relazione dovrebbe riportare le parole esatte della domanda insieme al numero.
:::

Una buona indagine prova prima le sue domande su un gruppo ristretto, usa parole neutrali e pone una cosa alla volta. Riporta anche la sua lista di campionamento, il suo metodo di scelta, il suo tasso di risposta e le sue domande, così che un lettore possa giudicare la distorsione.

::: check chk:sty-bias
1. Un'indagine sceglie 2000 persone a caso e 600 di loro rispondono. Tra chi risponde, il 70% sostiene un progetto. Tra quali due numeri può trovarsi la proporzione di sostenitori tra tutte le 2000 persone?
2. Nella stessa indagine, supponi che il 40% di chi non risponde sostenga il progetto. Trova la vera proporzione $p$ e l'errore $p_R - p$.
3. Una stazione radio chiede agli ascoltatori di chiamare e dire se il limite di velocità dovrebbe essere ridotto. Quali tipi di distorsione può avere questa indagine?
:::
