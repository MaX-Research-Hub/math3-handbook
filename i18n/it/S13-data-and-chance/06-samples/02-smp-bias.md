---
title: Campioni distorti
source: content/S13-data-and-chance/06-samples/02-smp-bias.md
source_hash: "f948d255"
translator: agent
reviewed_by: ""
---

Anche Leo vuole sapere quanto leggono gli alunni di prima media. A pranzo va in biblioteca, chiede ai 10 alunni di prima media che trova lì e ottiene una media di 134.5 minuti a settimana. Più tardi Mai chiede a tutti i 60 alunni di prima media, e la loro media è di 70 minuti. La @fig:smp-bias mostra che cosa è andato storto.

::: figure fig:smp-bias {fig=s13-smp-bias width=1}
I tempi di lettura dei 60 alunni di prima media. I punti pieni sono i 10 alunni in biblioteca. La loro media, 134.5 minuti, è ben sopra la media di tutti i 60 alunni, 70 minuti.
:::

Gli alunni che passano la pausa pranzo in biblioteca leggono più della maggior parte degli alunni. Scegliendo così, Leo ha trovato soprattutto lettori appassionati, così la sua risposta era troppo alta.

## Un modo di scegliere che avvantaggia alcuni membri

::: definition def:smp-biased (Campione distorto) {lean="none: the school word for a sample whose way of choosing favours some members of the population, so that its results tend to be too high or too low"}
Un campione è un **campione distorto** quando il modo in cui viene scelto avvantaggia alcuni membri della popolazione rispetto ad altri, così che i suoi risultati tendono a essere troppo alti o troppo bassi.
:::

La distorsione è una proprietà del modo di scegliere. Alcuni modi che spesso danno campioni distorti sono:

- chiedere alle persone facili da raggiungere, come gli amici o gli alunni di un unico posto;
- lasciare che sia la gente a decidere se rispondere, come in un sondaggio su un sito web, perché rispondono soprattutto le persone a cui importa di più;
- chiedere in un posto o in un momento legato alla domanda, come chiedere chi va in bicicletta accanto alla rastrelliera delle biciclette.

Perché un campione preso da una sola parte della popolazione è così ingannevole? La proposizione seguente mostra come la media di una popolazione si costruisce dalle medie delle sue parti.

::: proposition prop:smp-parts (La media di una popolazione fatta di due parti)
Una popolazione è fatta di due parti, con $N_1$ e $N_2$ membri. Alcuni dati hanno media $m_1$ nella prima parte e media $m_2$ nella seconda parte. Allora la media dell'intera popolazione è
$$
m = \frac{N_1 \times m_1 + N_2 \times m_2}{N_1 + N_2},
$$
e $m$ sta tra il minore e il maggiore tra $m_1$ e $m_2$.
:::

::: proof
La somma dei valori della prima parte è $N_1 \times m_1$, e la somma della seconda parte è $N_2 \times m_2$. L'intera popolazione ha $N_1 + N_2$ membri, quindi la sua media è la somma totale divisa per $N_1 + N_2$, che è la formula. Supponiamo che $m_1 \leq m_2$. Allora $N_1 \times m_1 + N_2 \times m_2$ è almeno $N_1 \times m_1 + N_2 \times m_1 = (N_1 + N_2) \times m_1$, e al massimo $(N_1 + N_2) \times m_2$. Dividendo per $N_1 + N_2$ si ottiene $m_1 \leq m \leq m_2$.
:::

Quindi un campione preso da una sola parte può solo stimare la media di quella parte. In prima media, i 10 alunni in biblioteca hanno media 134.5 minuti. Gli altri 50 alunni hanno media 57.1 minuti, perché $(10 \times 134.5 + 50 \times 57.1) \div 60 = 4200 \div 60 = 70$. Il campione di Leo veniva solo dalla prima parte, e la media della popolazione è ben più bassa.

::: example ex:smp-find-bias (Trovare la distorsione)
Per ogni indagine, di' se il campione è distorto e se la sua risposta è probabilmente troppo alta o troppo bassa.

Passo 1. Sam vuole sapere quanti alunni vengono a scuola in bicicletta, e chiede agli alunni davanti alla rastrelliera delle biciclette. Il campione è distorto: lì tutti hanno una bicicletta. La risposta è troppo alta.

Passo 2. Una rivista per corridori chiede ai suoi lettori quante ore a settimana fanno sport. Il campione è distorto: i lettori sono corridori. La risposta è troppo alta per tutta la città.

Passo 3. Minh vuole sapere quanta paghetta ricevono gli alunni della sua classe, e chiede ai suoi quattro migliori amici. Il campione è distorto se i suoi amici non sono come la classe. Non possiamo dire in che direzione, ma della risposta non possiamo fidarci.
:::

::: example ex:smp-not-biased (Un controesempio: piccolo, ma non distorto)
Kim scrive i nomi dei 60 alunni di prima media su carte uguali, le mescola in una scatola e pesca 5 carte senza guardare. Il suo campione è piccolo, e la sua media può essere lontana da 70. Ma non è distorto: il modo in cui ha scelto dà a ogni alunno la stessa possibilità. Piccolo e distorto sono difetti diversi. Un campione piccolo può sbagliare per caso, in qualsiasi direzione. Un campione distorto sbaglia sempre nella stessa direzione.
:::

::: pitfall pit:smp-bigger-biased (Un campione distorto più grande è ancora distorto)
Leo pensa che 10 alunni fossero troppo pochi, e la settimana seguente chiede a 25 alunni in biblioteca. La sua nuova media è ancora troppo alta. Chiedere a più persone nello stesso modo aggiunge soltanto altre persone dello stesso tipo. Un campione più grande non può correggere un modo distorto di scegliere.
:::

::: check chk:smp-bias
1. Per scoprire come gli alunni vanno a scuola, Ben chiede agli alunni che aspettano alla fermata dell'autobus. Il campione è distorto? In che direzione?
2. Un sito web chiede ai suoi lettori: «Ti piace questo sito web?» Perché il campione di risposte è distorto?
3. Una scuola ha 20 alunni in un club di scacchi, che dormono in media 8 ore a notte, e altri 30 alunni, che dormono in media 9 ore. Calcola la media di tutti i 50 alunni.
4. Perché a Leo non serve chiedere a più alunni in biblioteca?
:::
