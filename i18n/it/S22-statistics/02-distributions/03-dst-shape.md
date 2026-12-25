---
title: "La forma di una distribuzione"
source: content/S22-statistics/02-distributions/03-dst-shape.md
source_hash: "85e3e598"
translator: agent
reviewed_by: ""
---

Un istogramma mostra una forma, e noi la descriviamo a parole. In S13 abbiamo chiamato dati [[symmetric-data|simmetrici]] quando il loro grafico è l'immagine simmetrica di sé stesso, e [[skewed-data|asimmetrici]] quando hanno una coda lunga su un lato (@def:dph-symmetric). Abbiamo incontrato anche il [[outlier|valore anomalo]], un valore lontano dagli altri. Le forme dei dati reali sono raramente esatte, quindi queste parole descrivono l'andamento generale e non ogni singola barra.

## Picchi e code

La prima cosa da notare in un istogramma è il numero dei suoi picchi. Un picco è una barra, o un gruppo di barre, più alta delle vicine da tutte e due le parti.

::: definition def:dst-peaks (Unimodale e bimodale)
Una distribuzione è **unimodale** quando il suo istogramma ha un solo picco evidente, e **bimodale** quando ne ha due evidenti con un avvallamento in mezzo.
:::

La parola «evidente» conta. Un istogramma con classi strette presenta molti piccoli alti e bassi dovuti al caso. Contiamo solo i picchi che restano quando cambiamo un po' le classi. La @fig:dst-shapes mostra tre forme comuni. I dati sull'ozono della sezione precedente sono unimodali e asimmetrici a destra. Le attese del geyser sono bimodali.

::: figure fig:dst-shapes {fig=s22-dst-shapes width=1}
Tre forme, con dati inventati. (a) Unimodale e simmetrica. (b) Unimodale e asimmetrica a destra, con una coda lunga a destra. (c) Bimodale.
:::

Quando descriviamo una distribuzione, indichiamo quattro cose. Primo, il centro: un valore tipico. Secondo, la dispersione: quanto i valori si allontanano dal centro. Terzo, la forma: i picchi, la simmetria o l'asimmetria, e le code. Quarto, i valori anomali e gli eventuali vuoti. Questo capitolo tratta il centro, e il Capitolo 3 tratta la dispersione.

## Due picchi spesso sono due gruppi

Un istogramma bimodale spesso significa che la lista mescola due gruppi, ciascuno con la propria distribuzione unimodale. Per il geyser, la durata dell'eruzione prima di ogni attesa è stata anch'essa registrata [@azzalini1990]. Dividiamo le 298 attese che seguono un'eruzione in base alla durata di quell'eruzione. Dopo 104 eruzioni più brevi di 3 minuti, l'attesa media era di 55.6 minuti. Dopo le altre 194 eruzioni, era di 81.2 minuti. La @fig:dst-mixture mostra che ciascun gruppo dà luogo a uno dei due picchi.

::: figure fig:dst-mixture {fig=s22-dst-mixture width=1}
Le 298 attese del geyser che seguono un'eruzione, suddivise in base alla durata di quell'eruzione [@azzalini1990]. Ogni barra è divisa nella parte relativa alle attese dopo un'eruzione breve (chiara) e nella parte dopo un'eruzione lunga (scura).
:::

Il grafico è una somma: ogni barra della lista complessiva è la somma delle barre dei due gruppi. La proposizione seguente dice come si combinano gli istogrammi dei gruppi.

::: proposition prop:dst-mixture (L'istogramma di due gruppi)
Una lista è divisa in un gruppo $A$ con la quota $a$ dei membri e un gruppo $B$ con la quota $1 - a$. Usiamo le stesse classi per $A$, $B$ e la lista complessiva, sempre su scala di densità. Allora per ogni classe, l'altezza $h$ della lista complessiva, e le altezze $h_A$ e $h_B$ dei gruppi, soddisfano
$$ h = a\, h_A + (1 - a)\, h_B . $$
:::

::: proof
La lista ha $n$ membri, quindi $A$ ha $an$ membri e $B$ ha $(1 - a)n$. Prendiamo una classe di ampiezza $w$, che contiene $f_A$ membri di $A$ e $f_B$ membri di $B$. Allora $h_A = \frac{f_A}{an\,w}$ e $h_B = \frac{f_B}{(1 - a)n\,w}$. La lista complessiva ha $f_A + f_B$ membri nella classe, quindi
$$ h = \frac{f_A + f_B}{n\,w} = a \cdot \frac{f_A}{an\,w} + (1 - a) \cdot \frac{f_B}{(1 - a)n\,w} = a\, h_A + (1 - a)\, h_B . $$
:::

Nella @fig:dst-mixture la parte chiara di ogni barra è $a h_A$, e la parte scura è $(1 - a) h_B$. Quando i due gruppi hanno centri ben distanti, la somma ha due picchi. Quando i loro centri sono vicini, i picchi si fondono in uno solo, e l'istogramma da solo non può mostrare che ci sono due gruppi.

::: pitfall pit:dst-one-number (Un solo numero per una lista bimodale)
Per una lista bimodale, nessun singolo numero è tipico. La media delle attese, 72.3 minuti, cade in una classe che contiene meno attese delle classi alla sua destra. Riporta i due gruppi, o i due picchi, e di' che cosa li separa, se lo sai.
:::

## Asimmetria e valori anomali

Molte variabili hanno un limite inferiore e nessun limite superiore: redditi, tempi di attesa, il numero di abitanti delle città, la quantità di un gas nell'aria. Le loro distribuzioni sono spesso asimmetriche a destra. La maggior parte dei valori è piccola, e pochi sono molto più grandi. Una coda lunga non è la stessa cosa di un valore anomalo. Una coda è una parte sottile ma continua della distribuzione. Un valore anomalo sta staccato dal resto, con un vuoto in mezzo. Prima di chiamare anomalo un valore, dovremmo controllarlo. Potrebbe essere un errore nei dati, oppure un membro reale che differisce dagli altri in modo importante.

::: check chk:dst-shape
1. Descrivi la forma della distribuzione delle età di tutte le persone in una scuola primaria, alunni e insegnanti insieme.
2. Nella @prop:dst-mixture, prendi $a = 0.25$, $h_A = 2$ e $h_B = 6$ per cento per unità per una classe. Trova $h$.
3. Indica una variabile la cui distribuzione è probabilmente asimmetrica a sinistra.
:::
