---
title: Figure formate da rettangoli
source: content/S7-shapes-area-and-volume/06-area-of-rectangles/04-arect-composite.md
source_hash: "e6311766"
translator: agent
reviewed_by: ""
---

Molti pavimenti, giardini e muri non sono rettangoli. Però spesso possiamo dividerli in rettangoli. In questa sezione trovi le loro aree in due modi: sommando parti e togliendo una parte.

## Somma le parti

Una **figura composta** è una figura formata da figure più semplici, come rettangoli. La L della @fig:arect-composite è una figura composta. Tutti i suoi angoli sono retti. In S3 hai diviso una L in due rettangoli e hai sommato le loro aree. Qui lo facciamo con le lunghezze, non con quadratini che possiamo contare.

::: figure fig:arect-composite {fig=s7-arect-composite width=0.95}
Tre modi per trovare l'area della stessa L. (a) Taglio orizzontale. (b) Taglio verticale. (c) Togli l'angolo tratteggiato dal rettangolo grande.
:::

In (a), un taglio orizzontale crea un rettangolo di 9 m per 3 m in basso e un rettangolo di 4 m per 4 m in alto. Da dove vengono i 4 m della parte in alto? La L è alta 7 m e la parte in basso è alta 3 m, quindi la parte in alto è alta $7 - 3 = 4$ m. L'area è $9 \times 3 + 4 \times 4 = 27 + 16 = 43\ \text{m}^2$.

In (b), un taglio verticale crea un rettangolo di 4 m per 7 m e un rettangolo di 5 m per 3 m. I 5 m vengono da $9 - 4$. L'area è $28 + 15 = 43\ \text{m}^2$. I due tagli danno la stessa area, e deve essere così: la figura è la stessa.

## Togli una parte

In (c), non tagliamo la L. La vediamo come un rettangolo grande, di 9 m per 7 m, con un angolo tolto. L'angolo è largo $9 - 4 = 5$ m e alto $7 - 3 = 4$ m. Quindi l'area della L è $9 \times 7 - 5 \times 4 = 63 - 20 = 43\ \text{m}^2$. Ancora 43.

::: proposition prop:arect-take-away (Togli una parte)
Se una figura si ottiene togliendo una parte da una figura più grande, la sua area è l'area della figura più grande meno l'area della parte tolta.
:::

::: proof (Perché funziona)
Metti di nuovo la parte al suo posto. La figura e la parte non si sovrappongono e insieme formano la figura più grande. Quindi, per la regola di S3 sulla somma delle parti, l'area della figura più l'area della parte tolta fa l'area della figura più grande. Togli l'area della parte e ottieni la regola.
:::

Togliere è spesso più veloce che sommare. È il modo migliore quando la figura ha un buco dentro, come nell'esempio successivo.

::: example ex:arect-path (Un sentiero intorno a un prato)
Un prato è lungo 8 m e largo 5 m. Un sentiero largo 1 m gli gira tutto intorno, come nella @fig:arect-frame. Qual è l'area del sentiero? All'esterno il sentiero è lungo $8 + 1 + 1 = 10$ m e largo $5 + 1 + 1 = 7$ m. Il rettangolo grande è $10 \times 7 = 70\ \text{m}^2$ e il prato è $8 \times 5 = 40\ \text{m}^2$. Il sentiero è $70 - 40 = 30\ \text{m}^2$.
:::

::: figure fig:arect-frame {fig=s7-arect-frame width=0.5}
Un prato di 8 m per 5 m con un sentiero largo 1 m tutto intorno.
:::

::: pitfall pit:arect-path-corners (Non dimenticare gli angoli)
Ben trova il sentiero in un altro modo: due strisce lunghe di 8 m per 1 m e due strisce corte di 5 m per 1 m, che fanno $8 + 8 + 5 + 5 = 26\ \text{m}^2$. Ha dimenticato i quattro angoli del sentiero, ciascuno di 1 m per 1 m. Con loro, l'area è $26 + 4 = 30\ \text{m}^2$. Segna le parti sul disegno per essere sicuro che coprano tutto il sentiero, senza buchi e senza sovrapposizioni.
:::

## Lunghezze mancanti

Spesso una pianta indica solo alcune lunghezze, e da quelle trovi le altre. Guarda la @fig:arect-missing-lengths. Tutti gli angoli dell'aiuola sono retti.

::: figure fig:arect-missing-lengths {fig=s7-arect-missing-lengths width=0.5}
Un'aiuola a forma di U. Due delle sue lunghezze mancano.
:::

Il bordo in alto ha tre pezzi: 3 m, l'incavo e 3 m. Insieme sono lunghi quanto il bordo in basso, 10 m. Quindi l'incavo è largo $10 - 3 - 3 = 4$ m. Il lato destro è alto quanto il lato sinistro, 6 m, perché i pezzi in alto sono alla stessa altezza. Ora togli l'incavo dal rettangolo grande: l'area è $10 \times 6 - 4 \times 2 = 60 - 8 = 52\ \text{m}^2$.

::: example ex:arect-plan (La pianta di un appartamento)
La @fig:arect-plan è la pianta dell'appartamento di Ben. L'appartamento è lungo 10 m e largo 7 m, quindi il pavimento è $70\ \text{m}^2$. Le stanze sono: il soggiorno, $6 \times 4 = 24\ \text{m}^2$, la cucina, $4 \times 4 = 16\ \text{m}^2$, la camera da letto, $5 \times 3 = 15\ \text{m}^2$, il corridoio, $3 \times 3 = 9\ \text{m}^2$, e il bagno, $2 \times 3 = 6\ \text{m}^2$. Somma: $24 + 16 + 15 + 9 + 6 = 70\ \text{m}^2$. Le stanze insieme fanno il pavimento intero: è un buon controllo.
:::

::: figure fig:arect-plan {fig=s7-arect-plan width=0.55}
La pianta dell'appartamento di Ben, con cinque stanze.
:::

::: check chk:arect-composite
1. Dividi la L della @fig:arect-composite in tre parti: un quadrato di 4 m per 4 m, un rettangolo di 4 m per 3 m e un rettangolo di 5 m per 3 m. Trova di nuovo la sua area.
2. Una foto di 15 cm per 10 cm è in una cornice larga 2 cm tutto intorno. Trova l'area della cornice.
3. Nella @fig:arect-plan, nella camera da letto si mette una moquette nuova, che costa 20 euro al metro quadrato. Quanto costa in tutto?
:::
