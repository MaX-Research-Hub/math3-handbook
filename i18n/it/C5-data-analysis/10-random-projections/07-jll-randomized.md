---
title: SVD randomizzata e primi vicini
source: content/C5-data-analysis/10-random-projections/07-jll-randomized.md
source_hash: "44dd0e4c"
translator: agent
reviewed_by: ""
---

Le proiezioni casuali sono alla base della SVD randomizzata di C3 e delle ricerche rapide di primi vicini. Un collegamento con le martingale chiude la sezione.

## La ricerca dell'immagine come proiezione casuale

In questa sezione, come in C3, $A$ è una matrice $m \times n$, $k$ è il rango voluto e $p$ è il sovracampionamento. Le righe 1 e 2 dell'@alg:svdc-randomized estraggono una matrice $\Omega$ di tipo $n \times \ell$ con elementi normali standard indipendenti, dove $\ell = k + p$, e prendono una base ortonormale $Q$ delle colonne di $A \Omega$. La riga $i$ di $A\Omega$ è $a_i^{\mathsf T} \Omega = (\Omega^{\mathsf T} a_i)^{\mathsf T}$, dove $a_i^{\mathsf T}$ è la riga $i$ di $A$. Quindi le righe di $A \Omega$ sono le righe di $A$ dopo una proiezione casuale gaussiana in $\mathbb{R}^\ell$, senza il fattore $1/\sqrt{\ell}$.

Perché i dati proiettati conservano la parte principale di $A$? Sia $A = U \Sigma V^{\mathsf T}$ una SVD, e $V_1$ contenga i primi $k$ vettori singolari destri e $V_2$ gli altri. Allora
$$ A \Omega = U_1 \Sigma_1 \Omega_1 + U_2 \Sigma_2 \Omega_2 , \qquad \Omega_1 = V_1^{\mathsf T} \Omega , \quad \Omega_2 = V_2^{\mathsf T} \Omega . $$
La matrice $\Omega_1$ di tipo $k \times \ell$ è gaussiana, come $GU$ nella @sec:jll-subspace. Il primo termine genera i $k$ primi vettori singolari sinistri, e il secondo lo perturba poco quando il valore singolare minimo di $\Omega_1$ non è piccolo. Per il teorema di Gordon, il suo valore atteso è almeno $\sqrt{\ell} - \sqrt{k}$, che è positivo quando $p > 0$. N. Halko, P. Martinsson e J. Tropp trasformano ciò nella stima @eq:svdc-hmt della @prop:svdc-randomized [@halko2011].

La @fig:jll-randomized verifica la stima sulle bitmap centrate, una matrice $1797 \times 1024$, con $k = 10$. L'errore minimo di rango 10 è $343.4$ per il @thm:eym-mirsky-approximation.

::: figure fig:jll-randomized {fig=c5-jll-randomized width=1}
La ricerca randomizzata dell'immagine, di C3, sulle bitmap centrate, per $k = 10$ e $p$ da 0 a 20, con 20 matrici gaussiane $\Omega$ (seme 15). Un punto è l'errore $\lVert A - QQ^{\mathsf T} A \rVert_F$ rapportato all'errore minimo 343.4, e la linea continua è la media dei 20 rapporti. La curva tratteggiata è la stima $(1 + k/(p - 1))^{1/2}$ della @prop:svdc-randomized.
:::

Per $p = 10$ il rapporto medio è 1.109, contro la stima 1.453. I punti delle 20 estrazioni stanno vicino alla loro media.

## Primi vicini

La classificazione per primi vicini, nel Capitolo 5, confronta un punto con tutti i punti memorizzati. Una proiezione casuale fa costare ogni confronto $k$ invece di $d$, e il vicino che trova è quasi il più vicino. Sia $x_j$ il punto più vicino a $x_i$, e sia $x_{j'}$ il punto la cui immagine è più vicina a $f(x_i)$. Allora
$$ (1 - \varepsilon) \lVert x_i - x_{j'} \rVert^2 \le \lVert f(x_i) - f(x_{j'}) \rVert^2 \le \lVert f(x_i) - f(x_j) \rVert^2 \le (1 + \varepsilon) \lVert x_i - x_j \rVert^2 . $$
Quindi $\lVert x_i - x_{j'} \rVert^2 \le \frac{1 + \varepsilon}{1 - \varepsilon} \lVert x_i - x_j \rVert^2$. Questa è di nuovo la catena del @thm:jll-sketch. P. Indyk e R. Motwani hanno costruito la loro ricerca di primi vicini approssimati su questa idea [@indyk1998].

La stima riguarda le distanze, non i ranghi. L'@alg:jll-knn-recall misura la quota dei 10 primi vicini proiettati che sono tra i 10 veri più vicini, e in caso di parità decide la distanza al quadrato vera.

::: algorithm alg:jll-knn-recall (Richiamo dei primi vicini)
1. per $i = 1, \dots, n$: $\tau_i \leftarrow$ il 10° più piccolo di $\lVert x_i - x_j \rVert^2$ per $j \ne i$
2. proietta i punti in $z_1, \dots, z_n$
3. $h \leftarrow 0$
4. per $i = 1, \dots, n$:
5. | $N_i \leftarrow$ i 10 indici $j \ne i$ con i $\lVert z_i - z_j \rVert^2$ più piccoli
6. | $h \leftarrow h +$ il numero di $j \in N_i$ con $\lVert x_i - x_j \rVert^2 \le \tau_i$
7. restituisci il richiamo $h / (10 n)$
:::

La funzione `Recall` di `examples/C5/sketch/pairs.go` segue questi passi. La @fig:jll-neighbours mostra il richiamo sulle bitmap.

::: figure fig:jll-neighbours {fig=c5-jll-neighbours width=1}
Il richiamo dei 10 primi vicini delle bitmap in funzione di $k$. La linea continua usa i punteggi sulle prime $k$ direzioni principali, e la linea tratteggiata le prime $k$ righe della matrice gaussiana della @fig:jll-distortion.
:::

L'applicazione gaussiana ritrova le quote 0.504, 0.732 e 0.827 dei vicini per $k = 40$, 160 e 400, e i punteggi principali ritrovano le quote 0.859, 0.941 e 0.988. Anche per $k = 400$ la distorsione è 0.347, spesso maggiore delle differenze relative tra le distanze dei 10 primi vicini.

## Collegamento: martingale a passi limitati {#sec:jll-link-p3 link=P3}

Ogni stima di coda di questo capitolo si fonda sull'indipendenza. P3 Teoria della probabilità dimostra una stima in cui i termini non devono essere indipendenti. Le sezioni successive di questo volume non dipendono da questa.

Sia $M_0, M_1, \dots, M_n$ una martingala: ogni passo $D_i = M_i - M_{i-1}$ ha media condizionata 0, noti $M_0, \dots, M_{i-1}$. Sia $\lvert D_i \rvert \le c_i$. La disuguaglianza di Azuma e Hoeffding dice che
$$ P(\lvert M_n - M_0 \rvert \ge s) \le 2 \exp\Big( -\frac{s^2}{2 \sum_i c_i^2} \Big) . $$
La dimostrazione è quella del @thm:jll-subgaussian-sum, un passo alla volta. Noto il passato, il lemma di Hoeffding maggiora la funzione generatrice dei momenti condizionata di $D_i$ con $e^{c_i^2 t^2/2}$, e le medie condizionate prendono il posto della regola del prodotto.

::: check chk:jll-randomized
1. Perché le righe di $A\Omega$ sono una proiezione casuale delle righe di $A$?
2. Nella stima per i primi vicini, quale passo usa il fatto che $x_{j'}$ è il punto più vicino nello spazio proiettato?
3. Perché l'@alg:jll-knn-recall conta un vicino dalla sua distanza al quadrato vera e non dal suo indice?
:::
