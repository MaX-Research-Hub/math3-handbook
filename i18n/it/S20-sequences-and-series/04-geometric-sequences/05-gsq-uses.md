---
title: "Carta, musica e denaro"
source: content/S20-sequences-and-series/04-geometric-sequences/05-gsq-uses.md
source_hash: "fb64e9ea"
translator: agent
reviewed_by: ""
---

Le progressioni geometriche appaiono ogni volta che ogni passo moltiplica per lo stesso numero. Ecco tre esempi.

## Formati della carta

Piega un foglio A4 a metà, dividendo il lato lungo, e ottieni un A5. Piegalo di nuovo a metà, e ottieni un A6. Tutti i fogli della serie A hanno la stessa forma, e solo una forma di rettangolo lo permette.

::: proposition prop:gsq-paper (Metà foglio con la stessa forma)
Un rettangolo ha il lato corto $w$ e il lato lungo $l$. Lo tagliamo a metà dividendo il lato lungo. Le due metà hanno la stessa forma del rettangolo intero esattamente quando $\frac{l}{w} = \sqrt2$.
:::

::: proof
Ogni metà ha lati $w$ e $\frac{l}{2}$. Se $\frac{l}{2} > w$, il lato lungo della metà è $\frac{l}{2}$, e il suo rapporto $\frac{l/2}{w} = \frac{l}{2w}$ è minore di $\frac{l}{w}$. Quindi le forme differiscono. Altrimenti il lato lungo della metà è $w$, e le forme coincidono esattamente quando $\frac{w}{l/2} = \frac{l}{w}$, cioè quando $l^2 = 2w^2$. Ciò significa $\frac{l}{w} = \sqrt2$. In questo caso $\frac{l}{2} = \frac{w}{\sqrt2} < w$, come abbiamo supposto.
:::

Nella serie A, il foglio A0 ha area $1 \text{ m}^2$ e lati in rapporto $\sqrt2$ [@kuhn2025]. Ogni formato successivo è la metà del precedente, come mostra la @fig:gsq-paper.

::: figure fig:gsq-paper {fig=s20-gsq-paper width=0.5}
Un foglio A0 tagliato in A1, A2, A3, A4, A5 e A6. Ogni taglio divide a metà il lato lungo, e ogni pezzo ha la stessa forma dell'A0.
:::

::: example ex:gsq-paper (I lati dell'A4)
Calcola i lati di A0 e A4.

Per A0, $w \cdot l = 1$ e $l = \sqrt2 \, w$, quindi $\sqrt2 \, w^2 = 1$ e $w = 2^{-1/4} \approx 0.841$ m, $l = 2^{1/4} \approx 1.189$ m. Il lato lungo di ogni formato è il lato corto del formato precedente, quindi i lati corti di A0, A1, A2, $\dots$ formano una progressione geometrica di ragione $\frac{1}{\sqrt2}$. Quattro passi dopo, il lato corto di A4 è $2^{-1/4} \cdot \left(\frac{1}{\sqrt2}\right)^4 = 2^{-9/4} \approx 0.2102$ m e il lato lungo è $2^{-7/4} \approx 0.2973$ m. In millimetri interi, A0 è 841 per 1189 e A4 è 210 per 297, le misure dello standard [@kuhn2025].
:::

## Una scala a passi uguali

Una nota che suona un'ottava più acuta di un'altra ha frequenza doppia. Una scala a passi uguali divide l'ottava in 12 passi, i semitoni, e ogni passo moltiplica la frequenza per lo stesso fattore $r$. Dodici passi raddoppiano la frequenza, quindi $r^{12} = 2$ e
$$ r = 2^{1/12} \approx 1.0595. $$
Le 13 frequenze da una nota $f$ alla sua ottava $2f$ formano una progressione geometrica: nel linguaggio della @prop:gsq-insert, le note intermedie sono le 11 medie geometriche di $f$ e $2f$.

::: example ex:gsq-scale (Tredici note)
Supponiamo che una corda suoni a 220 Hz. Trova le frequenze delle 13 note da questa alla sua ottava, e confronta l'8ª nota con $\frac32 \cdot 220$.

La nota $k$ passi più acuta ha frequenza $220 \cdot 2^{k/12}$ Hz, per $k = 0, 1, \dots, 12$: 220, 233.1, 246.9, e così via fino a 440. L'8ª nota, 7 passi più acuta, ha $220 \cdot 2^{7/12} \approx 329.6$ Hz. Il rapporto $\frac32$ darebbe 330 Hz. I due valori sono vicini, ma non uguali, perché $2^{7/12}$ non è una frazione: $2^{7/12} = \frac{p}{q}$ darebbe $2^7 q^{12} = p^{12}$, e questo è falso. Il numero di fattori 2 in $p^{12}$ è un multiplo di 12, mentre in $2^7 q^{12}$ è un multiplo di 12 aumentato di 7.
:::

La @fig:gsq-scale mostra le 13 frequenze. Gli intervalli crescono, perché ciascuno è una percentuale fissa di un numero maggiore.

::: figure fig:gsq-scale {fig=s20-gsq-scale width=0.85}
Le 13 frequenze $220 \cdot 2^{k/12}$ da $k = 0$ a 12, come punti su una retta da 200 Hz a 450 Hz. Gli intervalli crescono da 13.1 Hz a 24.7 Hz. Il segno a 330 Hz è $\frac32 \cdot 220$, poco a destra del punto per $k = 7$.
:::

## Risparmi: interesse semplice e interesse composto

Lan e Minh depositano ciascuno 1000 in un conto di risparmio al 5% annuo. Lan ottiene [[simple-interest|interesse semplice]]: ogni anno si aggiunge il 5% dei 1000 iniziali, cioè 50. Minh ottiene [[compound-interest|interesse composto]]: ogni anno si aggiunge il 5% di quanto c'è nel conto, quindi l'importo viene moltiplicato per 1.05.

Dopo $n$ anni Lan ha $L_n = 1000 + 50n$ e Minh ha $M_n = 1000 \cdot 1.05^n$. Gli importi di Lan formano una progressione aritmetica di ragione 50, e quelli di Minh una progressione geometrica di ragione 1.05. La tabella e la @fig:gsq-interest li confrontano.

| anni | 0 | 10 | 20 | 30 |
|---|---|---|---|---|
| Lan | 1000 | 1500 | 2000 | 2500 |
| Minh | 1000 | 1628.89 | 2653.30 | 4321.94 |

::: figure fig:gsq-interest {fig=s20-gsq-interest width=0.62}
Gli importi di Lan (punti vuoti, interesse semplice) e di Minh (punti pieni, interesse composto) ogni 5 anni per 30 anni. I punti di Lan stanno su una retta. I punti di Minh si incurvano verso l'alto e si allontanano.
:::

Dopo un anno entrambi hanno 1050. Da lì Minh è sempre in vantaggio, per la @prop:dbl-bernoulli: $1.05^n \ge 1 + 0.05n$, quindi $M_n \ge L_n$. Il divario cresce: dopo 30 anni Minh ha 1821.94 in più di Lan. È la gara tra passi e fattori della @sec:gsq-ratio-sign, con denaro vero.

::: example ex:gsq-double (Quando il denaro raddoppia?)
Quanti anni servono a Minh per raddoppiare il denaro? E a Lan?

Minh ha bisogno che $1.05^n \ge 2$, cioè $n \ge \frac{\log 2}{\log 1.05} \approx 14.2$. Quindi Minh ha più di 2000 dopo 15 anni. Lan ha bisogno che $1000 + 50n \ge 2000$, cioè $n \ge 20$.
:::

::: check chk:gsq-uses
1. Qual è l'area di un foglio A3? Quanto misurano i suoi lati in millimetri interi?
2. Nella scala a passi uguali, quanti semitoni più acuta è la nota con frequenza circa $1.26$ volte quella di partenza? Usa $2^{1/3} \approx 1.26$.
3. Una città ha 50 000 abitanti, e il numero cresce del 2% ogni anno. Scrivi il numero dopo $n$ anni. È una progressione aritmetica o geometrica?
4. Nell'esempio di Lan e Minh, quanto ha ciascuno dopo 40 anni?
:::
