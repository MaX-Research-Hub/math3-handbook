---
title: La stessa miscela
source: content/S9-ratio-and-rate/02-equal-ratios/01-same-mix.md
source_hash: "7dd0d69b"
translator: agent
reviewed_by: ""
---

A Mai piace l'aranciata fatta con 2 tazze di sciroppo per ogni 3 tazze d'acqua. Oggi ha degli amici in casa, quindi le serve una brocca più grande. Ci mette 4 tazze di sciroppo e 6 tazze d'acqua. La nuova brocca ha lo stesso sapore del suo bicchiere abituale? Anche Leo prepara una brocca. Aggiunge 2 tazze a ogni termine e ci mette 4 tazze di sciroppo e 5 tazze d'acqua. La sua brocca ha lo stesso sapore?

## Caselle tagliate e gruppi ripetuti

Disegna la miscela abituale di Mai come barre: 2 caselle di sciroppo e 3 caselle d'acqua, con 1 tazza in ogni casella. Ora taglia ogni casella in 2 parti uguali, come nella @fig:eqr-same-mix. Ogni pezzo contiene mezza tazza. La barra dello sciroppo ha 4 pezzi e la barra dell'acqua ne ha 6. Nella bevanda non è cambiato niente: abbiamo solo disegnato altre linee sulle barre. Quindi 4 mezze tazze di sciroppo con 6 mezze tazze d'acqua sono la stessa miscela di $2 : 3$.

::: figure fig:eqr-same-mix {fig=s9-eqr-same-mix width=0.85}
(a) La miscela $2 : 3$ come barre. (b) Le stesse barre con ogni casella tagliata in due. Ora ci sono 4 pezzi di sciroppo e 6 pezzi d'acqua, quindi $4 : 6$ è la stessa miscela di $2 : 3$.
:::

La brocca grande di Mai ha 4 tazze piene di succo e 6 tazze piene d'acqua. Sono 2 gruppi di $2 : 3$, come nella @prop:rat-groups. Ogni gruppo ha lo stesso sapore del suo bicchiere abituale, e due gruppi versati insieme hanno lo stesso sapore. Quindi i rapporti $2 : 3$ e $4 : 6$ descrivono la stessa miscela. Diciamo che sono equivalenti.

::: definition def:eqr-equivalent (Rapporti equivalenti) {lean="none: school language for a ratio as a scaled pair; the proposition below gives the rule"}
Due rapporti $a : b$ e $c : d$ sono **rapporti equivalenti** quando si ottiene $c : d$ moltiplicando entrambi i termini di $a : b$ per lo stesso numero. Diciamo anche che $a : b$ è equivalente a $c : d$, e scriviamo $a : b = c : d$.
:::

Il numero per cui moltiplichi è il fattore di scala. Può essere un numero intero, una frazione o un decimale, ma deve essere maggiore di 0. Per $2 : 3$ e $4 : 6$ il fattore di scala è 2. Per $4 : 6$ e $2 : 3$ il fattore di scala è $\tfrac{1}{2}$, perché $4 \times \tfrac{1}{2} = 2$ e $6 \times \tfrac{1}{2} = 3$. Moltiplicare per $\tfrac{1}{2}$ è lo stesso che dividere per 2.

::: example ex:eqr-equivalent (Rapporti equivalenti a 2 : 3)
Moltiplica entrambi i termini di $2 : 3$ per 2, 3, 5 e 10:
$$2 : 3 = 4 : 6 = 6 : 9 = 10 : 15 = 20 : 30.$$
Moltiplica entrambi i termini per $1.5$: $2 \times 1.5 = 3$ e $3 \times 1.5 = 4.5$, quindi $2 : 3 = 3 : 4.5$. Tutti questi rapporti descrivono la stessa miscela. Sei tazze di sciroppo con 9 tazze d'acqua hanno lo stesso sapore del bicchiere di Mai.
:::

::: proposition prop:eqr-same-mix (Moltiplicare o dividere entrambi i termini)
Se moltiplichi entrambi i termini di un rapporto per lo stesso numero, maggiore di 0, ottieni un rapporto equivalente. Se dividi entrambi i termini per lo stesso numero, maggiore di 0, ottieni comunque un rapporto equivalente.
:::

::: proof
Disegniamo il rapporto $a : b$ come $a$ caselle della prima quantità e $b$ caselle della seconda, con la stessa quantità in ogni casella. Per moltiplicare per un numero intero $n$, prendiamo $n$ gruppi delle barre. Ogni gruppo è la stessa miscela, quindi tutti i gruppi insieme sono la stessa miscela, e hanno $n \times a$ e $n \times b$ caselle. Ora sia $m$ un numero intero, e tagliamo ogni casella di $a : b$ in $m$ pezzi uguali. Le barre non cambiano, e hanno $m \times a$ pezzi della prima quantità e $m \times b$ pezzi della seconda. Quindi $a : b$ e $m \times a : m \times b$ sono la stessa miscela. Ora leggiamo questo fatto da destra a sinistra. Dividere entrambi i termini di un rapporto per $m$ dà un rapporto le cui barre, tagliate in $m$ pezzi per casella, sono le barre del primo rapporto. Quindi anche dividendo la miscela resta la stessa. Moltiplicare per una frazione $\tfrac{n}{m}$ vuol dire moltiplicare per $n$ e poi dividere per $m$, e ogni passo mantiene la stessa miscela.
:::

La dimostrazione spiega perché la regola funziona. Un rapporto descrive come le due quantità riempiono le stesse caselle. Tagliare le caselle o aggiungere gruppi interi non cambia quanto c'è di ciascuna quantità per ogni parte dell'altra.

## Aggiungere la stessa quantità cambia la miscela

Ora guarda la brocca di Leo. È partito da $2 : 3$ e ha aggiunto 2 tazze a ogni termine per ottenere $4 : 5$. Nel bicchiere di Mai, lo sciroppo è 2 delle 5 tazze, quindi è i $\tfrac{2}{5}$ della bevanda. Nella brocca di Leo, lo sciroppo è 4 delle 9 tazze, quindi è i $\tfrac{4}{9}$ della bevanda. La @fig:eqr-add-same mostra le due bevande come strisce della stessa lunghezza.

::: figure fig:eqr-add-same {fig=s9-eqr-add-same width=0.85}
Quanto sciroppo c'è in ogni bevanda. (a) La miscela $2 : 3$: lo sciroppo è i $\tfrac{2}{5}$ della bevanda. (b) La miscela $4 : 5$: lo sciroppo è i $\tfrac{4}{9}$ della bevanda, cioè di più. La linea tratteggiata indica $\tfrac{2}{5}$.
:::

Con il denominatore comune 45, $\tfrac{2}{5} = \tfrac{18}{45}$ e $\tfrac{4}{9} = \tfrac{20}{45}$. Quindi l'aranciata di Leo è più concentrata di quella di Mai. Aggiungere la stessa quantità a entrambi i termini non dà un rapporto equivalente.

::: example ex:eqr-not-equivalent (Un controesempio)
$3 : 4$ è equivalente a $5 : 6$? Da 3 a 5 aggiungi 2, e da 4 a 6 aggiungi 2. Ma per ottenere 5 da 3 devi moltiplicare per $\tfrac{5}{3}$, e $4 \times \tfrac{5}{3} = \tfrac{20}{3}$, che non è 6. Nessun singolo numero porta entrambi i termini di $3 : 4$ a $5 : 6$. Quindi i rapporti non sono equivalenti.
:::

Per confrontare due rapporti, trova il numero che porta da un primo termine all'altro. Poi controlla se lo stesso numero porta anche da un secondo termine all'altro.

::: example ex:eqr-test (Verificare due rapporti)
Una miscela di vernice ha 6 litri di bianco per ogni 4 litri di blu. La miscela $15 : 10$ ha lo stesso colore?

Passo 1. Trova il fattore di scala dei primi termini. $15 \div 6 = 2.5$.

Passo 2. Applicalo al secondo termine. $4 \times 2.5 = 10$.

Passo 3. Confronta. Il risultato è il secondo termine di $15 : 10$, quindi i rapporti sono equivalenti e le due miscele hanno lo stesso colore.
:::

::: pitfall pit:eqr-add-same (Non aggiungere lo stesso numero a entrambi i termini)
Le miscele $1 : 2$ e $11 : 12$ differiscono di 10 in ogni termine. Ma con 1 tazza di sciroppo e 2 tazze d'acqua lo sciroppo è solo un terzo della bevanda, mentre con 11 tazze di sciroppo e 12 tazze d'acqua è quasi la metà. I rapporti equivalenti si ottengono moltiplicando o dividendo entrambi i termini per lo stesso numero. Non si ottengono mai aggiungendo lo stesso numero. È l'errore del @pit:rat-add-same in una nuova forma.
:::

::: check chk:eqr-same-mix
1. Scrivi tre rapporti equivalenti a $3 : 5$.
2. $4 : 10$ è equivalente a $6 : 15$? Indica il fattore di scala, oppure mostra che non esiste.
3. Leo dice: «$5 : 8$ è equivalente a $7 : 10$, perché ho aggiunto 2 a ogni termine.» Ha ragione? Spiega.
4. Una ricetta usa 3 uova per ogni 2 tazze di farina. Con 4.5 uova per ogni 3 tazze di farina la ricetta è la stessa?
:::
