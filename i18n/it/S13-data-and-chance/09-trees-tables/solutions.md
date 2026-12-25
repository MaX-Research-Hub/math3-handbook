---
title: Soluzioni
source: content/S13-data-and-chance/09-trees-tables/solutions.md
source_hash: "3c853afb"
translator: agent
reviewed_by: ""
---

::: answer chk:tre-table
1. Le celle sono TT, TC, CT e CC. Una testa e una croce è TC o CT, quindi la probabilità è $\tfrac{2}{4} = \tfrac{1}{2}$.
2. Le celle C5 e C6, quindi $\tfrac{2}{12} = \tfrac{1}{6}$.
3. Le coppie (4, 6), (5, 5) e (6, 4), quindi $\tfrac{3}{36} = \tfrac{1}{12}$. Per la @prop:tre-mirror la somma $14 - 10 = 4$ ha la stessa probabilità.
4. La tabella ha 9 celle, e 3 di esse, (1, 1), (2, 2) e (3, 3), hanno numeri uguali. La probabilità è $\tfrac{3}{9} = \tfrac{1}{3}$.
:::

::: answer chk:tre-tree
1. I percorsi sono FF, FM, MF e MM. Una femmina e un maschio è FM o MF, quindi la probabilità è $\tfrac{1}{2}$.
2. 4 rami iniziali e 3 rami dopo ciascuno: 12 percorsi.
3. La A è la prima lettera in 3 percorsi e la seconda in altri 3, quindi la probabilità è $\tfrac{6}{12} = \tfrac{1}{2}$.
4. Chiama i gettoni R, $\text{B}_1$, $\text{B}_2$ e $\text{B}_3$. Con reinserimento ci sono 16 percorsi, e 9 hanno due gettoni bianchi: $\tfrac{9}{16}$. Senza reinserimento ci sono 12 percorsi, e $3 \times 2 = 6$ hanno due gettoni bianchi: $\tfrac{6}{12} = \tfrac{1}{2}$.
:::

::: answer chk:tre-product
1. $4 \times 3 = 12$ scelte.
2. $\tfrac{1}{2} \times \tfrac{1}{6} = \tfrac{1}{12}$.
3. $0.3 \times 0.3 = 0.09$.
4. $\tfrac{2}{5} \times \tfrac{2}{5} = \tfrac{4}{25}$.
:::

::: answer chk:tre-three
1. $2 \times 6 \times 4 = 48$ esiti.
2. Al massimo una testa significa 0 o 1 testa: $\tfrac{1}{8} + \tfrac{3}{8} = \tfrac{1}{2}$.
3. L'albero dei tre figli ha 8 percorsi, e uno solo è FFF, quindi la probabilità è $\tfrac{1}{8}$.
4. Circa $\tfrac{3}{8} \times 800 = 300$ lanci.
:::

::: solution exr:tre-two-coins
Le celle sono TT, TC, CT e CC. $P(\text{due teste}) = \tfrac{1}{4}$. Almeno una croce è «non due teste», quindi la sua probabilità è $1 - \tfrac{1}{4} = \tfrac{3}{4}$.
:::

::: solution exr:tre-coin-spinner
La tabella ha 2 righe e 4 colonne, quindi 8 celle: da T1 a T4 e da C1 a C4. $P(\text{C3}) = \tfrac{1}{8}$. Una testa e un numero pari è T2 o T4, quindi la sua probabilità è $\tfrac{2}{8} = \tfrac{1}{4}$.
:::

::: solution exr:tre-dice-same
Le 6 coppie da (1, 1) a (6, 6) mostrano lo stesso numero, quindi la probabilità è $\tfrac{6}{36} = \tfrac{1}{6}$. La somma 10 si ottiene con (4, 6), (5, 5) e (6, 4), quindi la sua probabilità è $\tfrac{3}{36} = \tfrac{1}{12}$.
:::

::: solution exr:tre-children
L'albero ha i percorsi FF, FM, MF e MM. $P(\text{due maschi}) = \tfrac{1}{4}$, e $P(\text{almeno una femmina}) = 1 - \tfrac{1}{4} = \tfrac{3}{4}$.
:::

::: solution exr:tre-lunch
Per la @prop:tre-three, $3 \times 4 \times 2 = 24$ pranzi.
:::

::: solution exr:tre-pin-code
$10 \times 10 \times 10 = 1000$ codici di tre cifre, e $10 \times 10 \times 10 \times 10 = 10\,000$ codici di quattro cifre. Un solo tentativo apre la serratura con probabilità $\tfrac{1}{10\,000}$.
:::

::: solution exr:tre-head-six
$P(\text{testa, poi 6}) = \tfrac{1}{2} \times \tfrac{1}{6} = \tfrac{1}{12}$. $P(\text{croce, poi non 6}) = \tfrac{1}{2} \times \tfrac{5}{6} = \tfrac{5}{12}$.
:::

::: solution exr:tre-mirror
La somma 4 si ottiene con (1, 3), (2, 2) e (3, 1). Capovolte diventano (6, 4), (5, 5) e (4, 6). Queste sono le tre coppie con somma $14 - 4 = 10$.
:::

::: solution exr:tre-spinner-sum
Le righe della tabella contengono le somme 2, 3, 4, 5; poi 3, 4, 5, 6; poi 4, 5, 6, 7. Tra le 12 celle, 2 e 7 compaiono una volta, 3 e 6 due volte, e 4 e 5 tre volte. Le somme più probabili sono 4 e 5, ciascuna con probabilità $\tfrac{3}{12} = \tfrac{1}{4}$.
:::

::: solution exr:tre-bag-without
Per il @thm:tre-product ci sono $5 \times 4 = 20$ esiti. Due rossi: $3 \times 2 = 6$ esiti, quindi $\tfrac{6}{20} = \tfrac{3}{10}$. Due blu: $2 \times 1 = 2$ esiti, quindi $\tfrac{2}{20} = \tfrac{1}{10}$. Uno di ciascun colore: $1 - \tfrac{6}{20} - \tfrac{2}{20} = \tfrac{12}{20} = \tfrac{3}{5}$.
:::

::: solution exr:tre-bag-with
Ci sono $5 \times 5 = 25$ esiti. Due rossi: $\tfrac{9}{25}$. Due blu: $\tfrac{4}{25}$. Uno di ciascun colore: $1 - \tfrac{13}{25} = \tfrac{12}{25}$. Con reinserimento, due rossi ($\tfrac{9}{25} = 0.36 > 0.3$) e due blu ($0.16 > 0.1$) sono più probabili, e uno di ciascun colore ($0.48 < 0.6$) è meno probabile.
:::

::: solution exr:tre-three-children
Gli 8 percorsi sono equiprobabili. Esattamente due femmine: FFM, FMF e MFF, quindi $\tfrac{3}{8}$. Almeno un maschio è «non tre femmine», quindi $1 - \tfrac{1}{8} = \tfrac{7}{8}$.
:::

::: solution exr:tre-dice-max
Il numero maggiore è al massimo 5 quando entrambi i dadi mostrano da 1 a 5, in $5 \times 5 = 25$ coppie. Quindi è 6 in $36 - 25 = 11$ coppie, con probabilità $\tfrac{11}{36}$. È 1, 2 o 3 quando entrambi i dadi mostrano da 1 a 3, in $3 \times 3 = 9$ coppie, quindi la probabilità è $\tfrac{9}{36} = \tfrac{1}{4}$.
:::

::: solution exr:tre-two-of-three
Si hanno esattamente due gol con GGE, GEG o EGG. A ognuno corrispondono $7 \times 7 \times 3 = 147$ dei 1000 blocchi di tre cifre. Quindi la probabilità è $\tfrac{3 \times 147}{1000} = 0.441$.
:::

::: solution exr:tre-check-dice
Con dadi equilibrati, ci si aspetta circa $\tfrac{6}{36} \times 180 = 30$ somme di 7 e $\tfrac{1}{36} \times 180 = 5$ somme di 12. Le 33 somme di 7 sono in buon accordo con 30. Ma 15 somme di 12 sono il triplo della previsione, una frequenza relativa di circa 0.083 contro 0.028. La verifica dà un motivo per dubitare che i dadi siano equilibrati, e Mai dovrebbe lanciarli ancora molte volte per controllare.
:::

::: solution exr:tre-plates
$26 \times 26 \times 10 \times 10 \times 10 = 676 \times 1000 = 676\,000$ targhe.
:::

::: solution exr:tre-at-least-six
Nessun 6 si verifica in $5 \times 5 = 25$ delle 36 coppie. Quindi $P(\text{almeno un 6}) = 1 - \tfrac{25}{36} = \tfrac{11}{36}$. Nella tabella, la riga con 6 al primo lancio ha 6 celle e la colonna con 6 al secondo lancio ne ha altre 6. Leo ha contato $6 + 6 = 12$ celle, ma la cella (6, 6) è in entrambe, quindi sono solo 11.
:::

::: hint exr:tre-four-rolls
Conta gli esiti di quattro lanci senza 6, e usa l'evento contrario.
:::

::: solution exr:tre-four-rolls
Per la regola del prodotto con quattro fasi, quattro lanci hanno $6 \times 6 \times 6 \times 6 = 1296$ esiti equiprobabili. Nessun 6 si verifica in $5 \times 5 \times 5 \times 5 = 625$ di essi. Quindi $P(\text{almeno un 6}) = \tfrac{1296 - 625}{1296} = \tfrac{671}{1296}$. La metà di 1296 è 648 e $671 > 648$, quindi la probabilità è più di $\tfrac{1}{2}$.
:::

::: hint exr:tre-n-coins
Aggiungi una moneta alla volta, e usa il @thm:tre-product a ogni passo.
:::

::: solution exr:tre-n-coins
1. Una moneta ha 2 esiti. Quando $k$ monete hanno $2^k$ esiti, la moneta successiva aggiunge 2 risultati a ciascuno di essi, quindi per il @thm:tre-product $k + 1$ monete hanno $2^k \times 2 = 2^{k + 1}$ esiti. Passo dopo passo, $n$ monete hanno $2^n$ esiti. Gli esiti sono equiprobabili e solo uno non ha teste, quindi $P(\text{nessuna testa}) = \tfrac{1}{2^n}$.
2. $P(\text{almeno una testa}) = 1 - \tfrac{1}{2^n}$. È più di 0.99 esattamente quando $\tfrac{1}{2^n} < \tfrac{1}{100}$, cioè quando $2^n > 100$. Poiché $2^6 = 64$ e $2^7 = 128$, il più piccolo $n$ è 7.
:::

::: hint exr:tre-without-less
Trova entrambe le probabilità con la regola del prodotto. Poi confronta $\tfrac{r - 1}{n - 1}$ con $\tfrac{r}{n}$ eliminando i denominatori.
:::

::: solution exr:tre-without-less
Con reinserimento ci sono $n \times n$ coppie, e $r \times r$ hanno due gettoni rossi, quindi la probabilità è $\tfrac{r}{n} \times \tfrac{r}{n}$. Senza reinserimento ci sono $n \times (n - 1)$ coppie, e $r \times (r - 1)$ hanno due gettoni rossi, quindi la probabilità è $\tfrac{r}{n} \times \tfrac{r - 1}{n - 1}$.

Tutte e due hanno il fattore positivo $\tfrac{r}{n}$, quindi confrontiamo $\tfrac{r - 1}{n - 1}$ con $\tfrac{r}{n}$. Moltiplica entrambi per il numero positivo $n \times (n - 1)$. Il primo dà $n \times (r - 1) = n \times r - n$, e il secondo dà $r \times (n - 1) = n \times r - r$. Poiché $r < n$, si ha $n \times r - n < n \times r - r$. Quindi $\tfrac{r - 1}{n - 1} < \tfrac{r}{n}$, e due gettoni rossi sono meno probabili senza reinserimento.
:::
