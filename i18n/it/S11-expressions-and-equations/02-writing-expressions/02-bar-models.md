---
title: Schemi a barre
source: content/S11-expressions-and-equations/02-writing-expressions/02-bar-models.md
source_hash: "3bdcec40"
translator: agent
reviewed_by: ""
---

Ana ha alcune biglie. Ben ne ha il triplo e Cara ne ha 5 in più di Ana. Quante biglie hanno insieme i tre amici? Chiama $n$ il numero di Ana. Puoi disegnare ogni numero come una barra, come nella @fig:wri-bar-parts.

::: figure fig:wri-bar-parts {fig=s11-wri-bar-parts width=0.7}
Ana ha $n$ biglie, Ben ne ha $3n$ e Cara ne ha $n + 5$. La barra di Ben è fatta di tre copie della barra di Ana. La barra di Cara è la barra di Ana più un pezzo di lunghezza 5. Insieme le barre contengono cinque copie di $n$ e il pezzo 5.
:::

Conta i pezzi nel disegno. Ci sono cinque barre di lunghezza $n$ e un pezzo di lunghezza 5. Quindi gli amici insieme hanno $5n + 5$ biglie. Se Ana ha 6 biglie, insieme ne hanno $5 \cdot 6 + 5 = 35$. Controlla con i dati del problema: $6 + 18 + 11 = 35$.

## Barre per i numeri

::: definition def:wri-bar-model (Schema a barre) {lean="none: a school picture for numbers; Lean states the expressions that the picture gives"}
Uno **schema a barre** è un disegno in cui ogni numero di un problema è una barra, un rettangolo allungato. La barra di un numero più grande è più lunga, e numeri uguali hanno barre uguali. Una somma è una fila di barre una dopo l'altra. Uno schema a barre si chiama anche **diagramma a nastro**.
:::

Uno schema a barre non ha bisogno di lunghezze esatte. Ha bisogno delle parti giuste: le copie della stessa barra devono sembrare uguali, e la barra di un numero più grande deve essere più lunga.

::: example ex:wri-bar-steps (Come disegnare uno schema a barre)
Leo ha $n$ carte. Mia ne ha 7 meno di Leo. Scrivi quante carte hanno insieme.

Passo 1. Disegna una barra per il numero che chiami $n$. Qui è la barra di Leo.

Passo 2. Disegna ogni altro numero a partire dalla prima barra. La barra di Mia è la barra di Leo senza un pezzo di 7, come nella @fig:wri-bar-compare. Mia ha $n - 7$ carte.

Passo 3. Metti insieme le barre e leggi l'espressione. Insieme hanno $n + (n - 7)$ carte, cioè $2n - 7$.

Passo 4. Verifica con un numero. Se Leo ha 15 carte, Mia ne ha $15 - 7 = 8$, e insieme hanno $23$. L'espressione dà $2 \cdot 15 - 7 = 23$.
:::

::: figure fig:wri-bar-compare {fig=s11-wri-bar-compare width=0.6}
Leo ha $n$ carte. La barra di Mia è la barra di Leo senza un pezzo di 7, quindi Mia ha $n - 7$ carte. Il pezzo tratteggiato mostra ciò che Mia non ha.
:::

## Un problema dall'Egitto

Molto prima di usare le lettere, le persone scrivevano a parole problemi con numeri incogniti. Il Problema 24 del papiro di Rhind, un rotolo egizio, dice: «Una quantità più un quarto di quella quantità fa 15. Qual è la quantità?» [@oconnor2000c]. Uno schema a barre trasforma queste parole in un disegno, come nella @fig:wri-rhind.

::: figure fig:wri-rhind {fig=s11-wri-rhind width=0.6}
Il Problema 24 del papiro di Rhind come schema a barre. La quantità $x$ è fatta di quattro parti uguali, e un quarto di $x$ è un'altra parte della stessa lunghezza. Le cinque parti fanno $15$.
:::

::: example ex:wri-rhind (Il Problema 24 con una barra)
Passo 1. L'espressione. Chiama la quantità $x$. Le parole dicono $x + \frac{x}{4}$, e questo fa 15.

Passo 2. La barra. Dividi la barra di $x$ in quattro parti uguali. Un quarto di $x$ è un'altra parte. Allora tutta la fila ha cinque parti uguali.

Passo 3. Una parte. Cinque parti fanno 15, quindi una parte è $15 \div 5 = 3$.

Passo 4. La quantità. La quantità $x$ è fatta di quattro parti, cioè $4 \cdot 3 = 12$. Verifica: $12 + \frac{12}{4} = 12 + 3 = 15$.
:::

## Una storia che non si adatta a una barra

La temperatura a mezzogiorno è di $t$ gradi. Di notte è più bassa di 10 gradi. L'espressione è $t - 10$. Se $t = 4$, la temperatura notturna è $4 - 10 = -6$ gradi. Una barra non può mostrare questo, perché una barra per $-6$ dovrebbe avere una lunghezza negativa. Gli schemi a barre funzionano per quantità come biglie, carte e lunghezze. Per i numeri sotto zero, usa una retta dei numeri come nella @fig:wri-less-than.

::: pitfall pit:wri-bar-copies (Una barra per il triplo di un numero)
Alcuni disegnano $3n$ come una barra lunga di qualsiasi lunghezza. Allora il disegno non ti aiuta a contare. Disegna $3n$ come tre copie della barra di $n$, una accanto all'altra, come la barra di Ben nella @fig:wri-bar-parts. Allo stesso modo, una barra per $n - 7$ deve essere più corta della barra di $n$, e una barra per $n + 5$ deve essere più lunga.
:::

::: check chk:wri-bars
1. Sara ha $s$ euro. Tim ne ha il doppio di Sara e Uma ne ha 4 meno di Sara. Disegna le barre e scrivi quanti euro hanno insieme i tre amici.
2. Nella @fig:wri-bar-compare, Leo ha 20 carte. Quante carte ha Mia?
3. Usa uno schema a barre: un numero e un terzo di esso fanno 20. Trova il numero.
:::
