---
title: Applicazioni lineari
source: content/A1-linear-algebra/06-linear-maps/index.md
source_hash: "b65b289e"
translator: agent
reviewed_by: ""
---

Disegna una faccia su carta quadrettata e applica una matrice a ogni punto della carta. I quadrati diventano parallelogrammi, tutti della stessa forma, e la faccia si dilata e si inclina con loro. La @fig:linear-maps-opening mostra il risultato. Le linee della griglia restano dritte, le linee parallele restano parallele, e l'origine resta dov'era. Il Capitolo 3 ha mostrato che una matrice agisce così perché conserva le somme e i multipli. Questo capitolo parte da quelle due regole e studia ogni applicazione che le conserva, tra due spazi vettoriali qualsiasi.

::: figure fig:linear-maps-opening {fig=a1-linear-maps-opening width=0.95}
Una faccia prima e dopo l'applicazione lineare con la matrice $A = \begin{bmatrix} 1.25 & 0.5 \\ -0.25 & 1 \end{bmatrix}$. (a) La faccia sulla griglia quadrata. (b) La sua immagine. Ogni quadrato unitario va in una copia del parallelogramma sulle colonne $(1.25, -0.25)$ e $(0.5, 1)$ di $A$, le linee della griglia restano dritte e parallele, e l'origine non si muove.
:::

Le applicazioni di questo capitolo sono le applicazioni lineari. Le matrici le rappresentano, così come la derivazione dei polinomi, l'integrale da 0 a $x$, lo spostamento di una successione e la trasposizione di una matrice. Ogni applicazione lineare ha due sottospazi: il nucleo, formato dai vettori che manda in zero, e l'immagine, formata dai vettori che raggiunge. Il teorema del rango lega le loro dimensioni. Una scelta di basi trasforma ogni applicazione lineare tra spazi di dimensione finita in una matrice, e un cambio delle basi trasforma la matrice in una matrice simile. Alla fine, un trucco con una coordinata in più trasforma i movimenti della grafica al computer in prodotti di matrici, anche i movimenti che non sono lineari.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un'applicazione tra spazi vettoriali è lineare, e fare esempi su spazi di polinomi, matrici e successioni;
- trovare il nucleo e l'immagine di un'applicazione lineare, e stabilire dal nucleo se l'applicazione è iniettiva;
- enunciare e dimostrare il teorema del rango, e usarlo per stabilire se un'applicazione può essere iniettiva o suriettiva;
- scrivere la matrice di un'applicazione lineare in basi date, colonna per colonna, e trovare la matrice di una composizione;
- cambiare la base di uno spazio e calcolare la nuova matrice $P^{-1}AP$ di un operatore;
- riconoscere quali spazi sono isomorfi, e usare il teorema della matrice invertibile con le sue sette condizioni equivalenti;
- scrivere traslazioni, rotazioni attorno a un punto e la proiezione prospettica di una telecamera come matrici in coordinate omogenee.

## Prerequisiti

Ti servono le [[matrix|matrici]] del Capitolo 3 come applicazioni, con il [[matrix-product|prodotto]] come composizione e l'[[inverse-matrix|inversa]]. Dal Capitolo 4 ti servono gli [[vector-space|spazi vettoriali]], soprattutto $\mathbb{R}^n$, gli spazi di polinomi $\mathcal{P}_n$ e gli spazi di matrici $\mathbb{R}^{m \times n}$, i [[subspace|sottospazi]], e lo [[column-space|spazio delle colonne]] e lo [[null-space|spazio nullo]] di una matrice. Dal Capitolo 5 ti servono le [[basis|basi]], la [[dimension|dimensione]] e i [[coordinate-vector|vettori di coordinate]]. Le parole iniettiva e suriettiva per [[function>|funzioni]] vengono dal volume complementare sulle dimostrazioni, e questo capitolo le richiama dove servono.
