---
title: Selezioni con ripetizione
source: content/D1-discrete-mathematics/02-permutations-combinations/03-selections-with-repetition.md
source_hash: "190ac2a7"
translator: agent
reviewed_by: ""
---

Un negozio vende ciambelle di 4 tipi, in quantità abbondante per ogni tipo, e noi ne compriamo 6. Due scatole contano uguali quando contengono lo stesso numero di ciambelle di ogni tipo, quindi l'ordine non conta e un tipo può comparire più volte. Questa è una selezione con ripetizione, e il conteggio non è $\binom{4}{6} = 0$ né $4^6$.

## Multinsiemi

::: definition def:multiset-selection (Selezione con ripetizione)
Sia $A$ un insieme finito e $k \ge 0$. Un $k$-**multinsieme** su $A$, o una selezione di $k$ elementi di $A$ con ripetizione, è una funzione $m \colon A \to \{0, 1, 2, \dots\}$ con $\sum_{a \in A} m(a) = k$. Il numero $m(a)$ è la moltiplicità di $a$.
:::

::: lean def:multiset-selection
:::

Una scatola di ciambelle è un 6-multinsieme sull'insieme dei 4 tipi: $m(a)$ è il numero di ciambelle di tipo $a$. Scrivi un multinsieme con i suoi elementi in ordine crescente e ripetuti, come in $\{1, 1, 3, 4, 4, 4\}$, il che significa $m(1) = 2$, $m(2) = 0$, $m(3) = 1$ e $m(4) = 3$. Se $A = [n]$, i $k$-multinsiemi su $A$ corrispondono alle soluzioni di
$$ x_1 + x_2 + \cdots + x_n = k $$ {#eq:sel-solutions}
in interi $x_i \ge 0$, con $x_i = m(i)$. Quindi un unico conteggio risponde a entrambe le domande.

## Stelle e barre

Disegna la scatola $\{1, 1, 3, 4, 4, 4\}$ come una fila di 6 stelle, una per ogni ciambella, con 3 barre che separano i tipi:
$$ \star \star \mid \; \mid \star \mid \star \star \star $$
Le stelle prima della prima barra sono di tipo 1, quelle tra la prima e la seconda barra sono di tipo 2, e così via. Il tipo 2 non ha ciambelle, quindi due barre stanno una accanto all'altra. La @fig:stars-bars mostra altre scatole.

::: figure fig:stars-bars {fig=d1-stars-bars width=0.9}
Tre scatole di 6 ciambelle di 4 tipi, come file di 6 stelle e 3 barre. Le posizioni delle 3 barre tra le 9 posizioni determinano la scatola, quindi ci sono $\binom{9}{3} = 84$ scatole.
:::

::: theorem thm:stars-and-bars (Stelle e barre)
Siano $n \ge 1$ e $k \ge 0$. Il numero dei $k$-multinsiemi su un insieme di $n$ elementi, e il numero delle soluzioni dell'@eq:sel-solutions in interi non negativi, è
$$ \binom{n + k - 1}{k} = \binom{n + k - 1}{n - 1} . $$
:::

::: proof
Sia $(x_1, \dots, x_n)$ una soluzione dell'@eq:sel-solutions. Associamole la parola di lunghezza $n + k - 1$ su $\{\star, \mid\}$ che ha $x_1$ stelle, una barra, $x_2$ stelle, una barra, e così via, terminando con $x_n$ stelle. La parola ha $k$ stelle e $n - 1$ barre. Viceversa, ogni parola con $k$ stelle e $n - 1$ barre proviene da esattamente una soluzione. In essa, $x_1$ è il numero di stelle prima della prima barra, $x_i$ il numero tra la barra $i - 1$ e la barra $i$, e $x_n$ il numero dopo l'ultima barra. Quindi l'applicazione è una biiezione. Una parola con $n - 1$ barre tra $n + k - 1$ posizioni è determinata dal sottoinsieme di $(n-1)$ posizioni che contengono le barre, quindi il @thm:count-combinations dà $\binom{n + k - 1}{n - 1}$ parole. Le due forme della risposta sono uguali per la regola del complementare $\binom{N}{j} = \binom{N}{N - j}$ dell'@ex:sel-complement-subsets.
:::

::: lean thm:stars-and-bars
:::

Per le ciambelle, $n = 4$ e $k = 6$, quindi ci sono $\binom{9}{3} = 84$ scatole. La dimostrazione è una dimostrazione biiettiva nel senso del Capitolo 1: l'insieme difficile (le scatole) e l'insieme facile (le parole con 3 barre) sono in biiezione.

::: example ex:sel-dice (Tre dadi)
Lancia tre dadi dello stesso colore e registra il risultato come un multinsieme di facce, in modo che 1, 3, 3 e 3, 1, 3 siano lo stesso risultato. Allora ci sono $\binom{6 + 3 - 1}{3} = \binom{8}{3} = 56$ risultati. Con tre dadi di colori diversi ci sono $6^3 = 216$ risultati, poiché allora l'ordine conta.
:::

I 216 risultati dei dadi colorati non si distribuiscono uniformemente sui 56 risultati dei dadi monocolori. Il risultato 1, 1, 1 proviene da un solo lancio colorato, mentre 1, 2, 3 ne proviene da 6. Quindi non possiamo ottenere 56 dividendo 216 per $3!$, e $216 / 6 = 36$ è sbagliato. La divisione funziona solo quando ogni classe ha la stessa dimensione, che è l'ipotesi della regola della divisione nella Sezione 5.

## Soluzioni positive e vincoli dal basso

::: corollary cor:sel-positive (Soluzioni positive)
Sia $1 \le n \le k$. Il numero delle soluzioni dell'@eq:sel-solutions in interi $x_i \ge 1$ è $\binom{k - 1}{n - 1}$.
:::

::: proof
Poni $y_i = x_i - 1$. Allora $x_i \ge 1$ esattamente quando $y_i \ge 0$, e l'equazione diventa $y_1 + \cdots + y_n = k - n$. L'applicazione $(x_i) \mapsto (y_i)$ è una biiezione tra i due insiemi di soluzioni, con inversa $y_i \mapsto y_i + 1$. Per il @thm:stars-and-bars ci sono $\binom{n + (k - n) - 1}{n - 1} = \binom{k - 1}{n - 1}$ soluzioni.
:::

::: lean cor:sel-positive
:::

La stessa sostituzione funziona per qualsiasi vincolo dal basso. Esiste una seconda dimostrazione del corollario: in una fila di $k$ stelle ci sono $k - 1$ spazi, e una soluzione positiva colloca $n - 1$ barre in spazi diversi. I vincoli dall'alto sono più difficili. L'@exr:sel-nonneg-solutions elimina le soluzioni che violano un vincolo dall'alto passando al complementare, e il Capitolo 5 tratta molti vincoli dall'alto insieme.

::: example ex:sel-candy (Dividere dei dolcetti)
Dividi 10 dolcetti identici tra 4 bambini. Senza condizioni ci sono $\binom{13}{3} = 286$ modi. Se ogni bambino riceve almeno un dolcetto, ci sono $\binom{9}{3} = 84$ modi. Se ogni bambino riceve almeno 2, poni $y_i = x_i - 2$, quindi $y_1 + \cdots + y_4 = 2$, che ha $\binom{5}{3} = 10$ soluzioni.
:::

::: pitfall pit:sel-identical-or-not (Identici o diversi)
Prima di contare, stabilisci quali oggetti sono identici e quali sono diversi. Dividere 10 dolcetti identici tra 4 bambini dà 286 modi. Dividere 10 giocattoli diversi tra 4 bambini dà $4^{10} = 1\,048\,576$ modi, poiché ogni giocattolo sceglie il suo bambino. I bambini sono diversi in entrambi i problemi. La Sezione 6 elenca tutti i casi.
:::

::: check chk:sel-repetition
1. In quanti modi puoi scegliere 5 monete da un gran mucchio di monete da 1, 2, 5 e 10 centesimi?
2. Quante soluzioni ha $x_1 + x_2 + x_3 = 7$ in interi positivi?
3. Scrivi la scatola con 2 ciambelle di tipo 2 e 4 di tipo 3 (tra i tipi da 1 a 4) come stelle e barre.
:::
