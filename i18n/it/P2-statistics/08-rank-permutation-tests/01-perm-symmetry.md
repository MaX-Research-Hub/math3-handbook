---
title: Test basati sulla simmetria
source: content/P2-statistics/08-rank-permutation-tests/01-perm-symmetry.md
source_hash: "5b7e5f15"
translator: agent
reviewed_by: ""
---

I test dei Capitoli 5 e 6 calcolano i loro [[p-value|valore p]] a partire da un modello: una legge normale, una legge binomiale, un campione grande. Questo capitolo costruisce test il cui [[significance-level|livello]] vale per ogni legge continua. Serve una sola ipotesi, una simmetria dei dati sotto l'[[null-hypothesis|ipotesi nulla]], e questa sezione dice qual è questa simmetria e la sua prima conseguenza.

## Variabili interscambiabili

::: definition def:perm-exchangeable (Variabili interscambiabili)
Le variabili aleatorie $Z_1, \dots, Z_N$ sono **interscambiabili** quando, per ogni permutazione $\pi$ di $\{1, \dots, N\}$, il vettore $(Z_{\pi(1)}, \dots, Z_{\pi(N)})$ ha la stessa legge congiunta di $(Z_1, \dots, Z_N)$.
:::

::: lean def:perm-exchangeable
:::

Un [[iid-sample|campione i.i.d.]] è interscambiabile, poiché la sua legge congiunta è un prodotto di fattori uguali e un prodotto non cambia quando riordiniamo i suoi fattori. Il viceversa non vale. Estrai $N$ palline senza reinserimento da un'urna con $r$ palline rosse e $N - r$ bianche, e poni $Z_i = 1$ quando l'estrazione $i$ è rossa. Ogni ordine dei colori ha la stessa probabilità, quindi le $Z_i$ sono interscambiabili, ma $P(Z_2 = 1 \mid Z_1 = 1) = \frac{r - 1}{N - 1}$ differisce da $P(Z_2 = 1) = \frac{r}{N}$. Il numero di palline rosse nelle prime $m$ estrazioni ha la [[hypergeometric-distribution|legge ipergeometrica]] (@def:hypergeometric).

Per un vettore $z = (z_1, \dots, z_N)$ e una permutazione $\pi$, poni $z \circ \pi = (z_{\pi(1)}, \dots, z_{\pi(N)})$. Allora $Z$ è interscambiabile quando $Z \circ \pi$ ha la legge di $Z$ per ogni $\pi$.

## Ranghi

::: definition def:perm-rank (Rango)
Il **rango** di $z_i$ tra $z_1, \dots, z_N$ è $r_i = \#\{j : z_j \le z_i\}$. Quando i $z_i$ sono distinti, $r = (r_1, \dots, r_N)$ è una permutazione di $\{1, \dots, N\}$, e $z_i$ è l'$r_i$-esimo valore più piccolo. Una **statistica di rango** è una [[test-statistic|statistica di test]] che dipende dai dati solo attraverso i loro ranghi.
:::

::: lean def:perm-rank
:::

I ranghi di 4.1, 0.5, 2.7 sono 3, 1, 2. Quando alcuni valori sono uguali, a ognuno di essi diamo la media dei ranghi che occupano, il suo rango medio: i ranghi di 3, 1, 4, 1, 5 sono 3, 1.5, 4, 1.5, 5. Una statistica di rango non cambia quando applichiamo una funzione crescente a ogni valore, come un logaritmo o un cambio di unità.

::: theorem thm:perm-ranks-uniform (I ranghi sono uniformi)
Siano $Z_1, \dots, Z_N$ interscambiabili, con $P(Z_i = Z_j) = 0$ per $i \ne j$. Allora il vettore dei ranghi $R$ è uniforme sulle $N!$ permutazioni di $\{1, \dots, N\}$: $P(R = r) = \frac{1}{N!}$ per ogni permutazione $r$. Questo vale per un campione i.i.d. da una legge continua.
:::

::: proof
Con probabilità 1 i valori sono distinti, quindi $R$ è una permutazione. Riordinare i valori riordina i ranghi: il vettore dei ranghi di $Z \circ \sigma$ è $R \circ \sigma$. Fissa le permutazioni $r$ e $\sigma$. Poiché $Z \circ \sigma$ ha la legge di $Z$, il suo vettore dei ranghi ha la legge di $R$, e
$$ P(R = r) = P(R \circ \sigma = r) = P(R = r \circ \sigma^{-1}) . $$
Quando $\sigma$ percorre tutte le permutazioni, anche $r \circ \sigma^{-1}$ le percorre tutte. Quindi tutti gli $N!$ valori di $R$ hanno la stessa probabilità, che è $\frac{1}{N!}$.

Per un campione i.i.d. da una legge continua $F$, il campione è interscambiabile, e per $i \ne j$ l'indipendenza dà $P(Z_i = Z_j) = \int P(Z_j = x) \, dF(x) = 0$, poiché $F$ non ha masse puntuali.
:::

::: lean thm:perm-ranks-uniform
:::

Quindi ogni rango $R_i$ è uniforme su $\{1, \dots, N\}$, con media $\frac{N+1}{2}$ e varianza $\frac{N^2 - 1}{12}$. La legge di una statistica di rango sotto l'ipotesi è la stessa per ogni legge continua: è un conteggio su permutazioni. Per questo i test basati sui ranghi si dicono *a distribuzione libera*.

## La distribuzione di permutazione

L'interscambiabilità dice più dei ranghi. Dati i valori, ogni loro disposizione è ugualmente probabile.

::: definition def:perm-permutation-distribution (Distribuzione di permutazione)
Sia $T$ una statistica di un vettore di $N$ valori, e $z$ i dati. La **distribuzione di permutazione** di $T$ è la legge di $T(z \circ \Pi)$ per una permutazione $\Pi$ estratta uniformemente tra le $N!$ permutazioni, con $z$ fissato.
:::

::: lean def:perm-permutation-distribution
:::

La distribuzione di permutazione è una legge che possiamo calcolare dai dati, con un conteggio. Quando i dati sono interscambiabili sotto un'ipotesi, è la legge di $T$ dati i valori dei dati (la Sezione 5 dimostra ciò che serve per un test). Fisher fece di questa idea la base del disegno degli esperimenti: lo sperimentatore assegna i trattamenti in modo casuale, e l'assegnazione casuale crea la simmetria.

::: example ex:perm-tea (La signora che assaggia il tè)
Una signora dice di saper distinguere se in una tazza è stato versato prima il latte o il tè. Il test di Fisher le dà 8 tazze, 4 di ogni tipo, in ordine casuale, e lei deve scegliere le 4 tazze in cui il latte è stato versato prima [@fisher1935, Capitolo II], come nell'@ex:hyt-tea. Se non riesce a distinguere, la sua scelta è una delle $\binom{8}{4} = 70$ combinazioni di 4 tazze, e l'ordine casuale rende ogni combinazione ugualmente probabile di essere quella giusta. Il numero di tazze che indovina correttamente ha una legge ipergeometrica: $P(4) = \frac{1}{70} = 0.014$ e $P(3) = \frac{16}{70}$. Solo un risultato perfetto è una prova al livello 0.05.
:::

S22 presenta l'assegnazione casuale nel primo capitolo, come il motivo per cui un esperimento può mostrare una causa. Qui mostra il suo secondo uso: l'assegnazione casuale dà al test la sua legge, senza nessun modello della popolazione. Il resto del capitolo sfrutta la simmetria in tre modi. Le Sezioni 2 e 3 cambiano i segni, le Sezioni 4 e 6 permutano i ranghi e la Sezione 5 permuta i valori stessi.

::: check chk:perm-symmetry
1. Trova i ranghi di 2.5, 7.1, 0.3, 7.1, 4.0.
2. Per un campione i.i.d. di dimensione 5 da una legge continua, quanto vale $P(R_1 = 1, R_2 = 2)$?
3. Sono $Z_1 = X$ e $Z_2 = 2X$ interscambiabili per una variabile aleatoria $X$ non costante?
:::
