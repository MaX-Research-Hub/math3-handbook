---
title: Un bordo curvo
source: content/C5-data-analysis/11-kernel-methods/01-krn-opening.md
source_hash: "a2defecf"
translator: agent
reviewed_by: ""
---

Gli anelli della @fig:krn-opening sono dati simulati, generati con lo stesso programma e lo stesso seme degli anelli della @fig:kmc-rings nel Capitolo 7. Ogni anello ha 150 punti a raggio 1 oppure 3, con rumore normale di deviazione standard 0.1 sul raggio. Assegniamo l'etichetta $y_i = +1$ ai punti $x_i \in \mathbb{R}^2$ dell'anello interno e $y_i = -1$ a quelli dell'anello esterno. Una seconda estrazione di 300 punti con il seme 20261224 serve come dati di prova.

## Nessuna retta separa gli anelli

Un classificatore lineare predice l'etichetta di $x$ con il segno di $\langle w, x \rangle + \beta$. I punti dell'anello esterno stanno tutto attorno a quello interno, senza lacune angolari più ampie di 0.2. Perciò l'inviluppo convesso dell'anello esterno contiene il disco di raggio 2.69 centrato nell'origine, e con esso l'intero anello interno. Supponi che una retta abbia tutti i punti esterni da una parte. Quel semipiano è un insieme convesso, quindi contiene l'inviluppo convesso dell'anello esterno e con esso l'anello interno. Quindi nessuna retta separa gli anelli, e ogni classificatore lineare sbaglia molti punti. La macchina a vettori di supporto con margine morbido di C4 (@eq:ldual-soft-margin) con $C = 10$ commette 104 errori sui 300 punti di prova.

## Una terza coordinata

Manda ogni punto in un punto con tre coordinate,
$$ \varphi(x_1, x_2) = (x_1, \; x_2, \; x_1^2 + x_2^2) . $$ {#eq:krn-lift}
La terza coordinata è il quadrato della distanza dall'origine. Nei dati simulati essa vale al più 1.75 sull'anello interno e almeno 7.31 su quello esterno. Perciò il piano ad altezza 4 separa gli anelli sollevati: la funzione lineare $4 - z_3$ di $z = \varphi(x)$ è positiva sull'anello interno e negativa su quello esterno. Nel piano si scrive $4 - x_1^2 - x_2^2$, e il suo insieme degli zeri è la circonferenza di raggio 2 nella @fig:krn-opening.

Una mappa come $\varphi$, dai dati a uno spazio con prodotto scalare, si chiama **mappa delle caratteristiche**, e lo spazio è lo spazio delle caratteristiche. Un metodo lineare nello spazio delle caratteristiche è un metodo non lineare nel piano. Il prezzo è la dimensione. I monomi di grado al più 2 in $p$ variabili danno già $(p + 1)(p + 2)/2$ coordinate, e i monomi di grado al più $d$ danno $\binom{p + d}{d}$.

## Solo prodotti scalari

Il duale della macchina a vettori di supporto nella @prop:ldual-svm-dual usa i punti solo attraverso i loro prodotti scalari $\langle x_k, x_l \rangle$, e lo stesso vale per il suo classificatore, $\sum_k \lambda_k y_k \langle x_k, x \rangle + \beta$. Le componenti principali del Capitolo 3 si possono calcolare dalla matrice di Gram dei punti centrati (@prop:eym-gram-trick). Applica uno qualsiasi dei due metodi a $\varphi(x_1), \dots, \varphi(x_n)$ al posto dei punti, e il metodo ha bisogno solo dei numeri
$$ k(x, y) = \langle \varphi(x), \varphi(y) \rangle . $$
Per la mappa dell'@eq:krn-lift questo vale $k(x, y) = \langle x, y \rangle + \lVert x \rVert^2 \lVert y \rVert^2$, che costa circa quanto $\langle x, y \rangle$. Le coordinate di $\varphi$ non compaiono mai.

L'uso di una funzione $k$ al posto del prodotto scalare, così che un metodo lineare operi in uno spazio delle caratteristiche senza le sue coordinate, si chiama **trucco del kernel**. Il trucco consente uno spazio delle caratteristiche di dimensione alta o infinita, purché $k$ sia economica. Il kernel gaussiano $\exp(-\lVert x - y \rVert^2 / (2 \sigma^2))$ della @sec:krn-kernels è una funzione di questo tipo. Il suo spazio delle caratteristiche ha dimensione infinita, e la sua macchina a vettori di supporto non commette alcun errore sugli anelli di prova (@sec:krn-svm). La @sec:krn-kernels e la @sec:krn-rkhs stabiliscono quali funzioni $k$ sono prodotti scalari di una mappa delle caratteristiche, e la @sec:krn-representer mostra che anche un metodo in uno spazio di dimensione infinita ha bisogno solo di un numero finito di numeri.

::: check chk:krn-opening
1. Calcola $\varphi(x)$ per $x = (1, 2)$ e $y = (0, -1)$, e verifica che $\langle \varphi(x), \varphi(y) \rangle = \langle x, y \rangle + \lVert x \rVert^2 \lVert y \rVert^2$.
2. Quale circonferenza del piano è l'insieme degli zeri della funzione lineare $6 - z_3$ di $z = \varphi(x)$? Separa anch'essa gli anelli simulati?
3. Quanti sono i monomi di grado al più 3 in 10 variabili?
:::
