---
title: Cambiamenti lineari di variabili
source: content/N2-multivariable-calculus/11-change-of-variables/01-cov-linear.md
source_hash: "afa27af4"
translator: agent
reviewed_by: ""
---

A1 ha mostrato che una matrice quadrata $A$ moltiplica i volumi per $|\det A|$ (@thm:det-volume). Lì la dimostrazione era esatta per le scatole, e per gli altri insiemi dava un ragionamento con griglie di cubetti piccoli, lasciando l'ultimo passaggio a un volume successivo. Con l'integrale del Capitolo 10 possiamo rendere esatto quel passaggio per ogni insieme di Jordan misurabile. Poi passiamo dai volumi agli integrali: un cambiamento lineare di variabili moltiplica un integrale per $|\det A|$.

## Immagini di insiemi sottili

La prima domanda è se $A(D)$ abbia un volume. Il suo bordo deve avere contenuto nullo. Il lemma successivo mostra che le applicazioni che non dilatano troppo le distanze lasciano sottili gli insiemi di contenuto nullo.

::: lemma lem:cov-lipschitz-content-zero (Immagini di insiemi di contenuto nullo) {lean="none: the proof needs a cover of a set of content zero by small cubes, and it is long"}
1. Sia $Z \subseteq \mathbb{R}^n$ di contenuto nullo e sia $\mathbf{g} \colon Z \to \mathbb{R}^n$ tale che $\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ per ogni $\mathbf{x}, \mathbf{y}$ in $Z$. Allora $\mathbf{g}(Z)$ ha contenuto nullo.
2. Sia $U \subseteq \mathbb{R}^n$ aperto, sia $\mathbf{g} \colon U \to \mathbb{R}^n$ di classe $C^1$ e sia $Z$ un insieme di contenuto nullo la cui chiusura è un compatto di $U$. Allora $\mathbf{g}(Z)$ ha contenuto nullo.
:::

La condizione nel punto 1 è una [[lipschitz-condition|condizione di Lipschitz]] con costante $L$, come in N1 (@def:lipschitz), ora per un'applicazione tra spazi della stessa dimensione.

::: proof
1. Sia $\varepsilon > 0$ e copriamo $Z$ con scatole $B_1, \dots, B_k$ di volume totale minore di $\varepsilon$. Prima sostituiamo le scatole con dei cubi. Sia $s > 0$ piccolo e tagliamo $\mathbb{R}^n$ con una griglia di cubi chiusi di lato $s$. Una scatola di lati $h_1, \dots, h_n$ incontra al massimo $(h_1/s + 2) \cdots (h_n/s + 2)$ cubi della griglia, di volume totale al massimo $(h_1 + 2s) \cdots (h_n + 2s)$. Quando $s \to 0$ questo tende a $h_1 \cdots h_n$. Quindi per $s$ abbastanza piccolo, i cubi della griglia che incontrano le scatole $B_j$ coprono $Z$ e hanno volume totale minore di $2\varepsilon$. Siano $C_1, \dots, C_m$ questi cubi, in modo che $m s^n < 2\varepsilon$.

Due punti di un cubo $C_i$ hanno distanza al massimo $\sqrt{n} \, s$, la lunghezza della sua diagonale. Fissiamo un punto $\mathbf{z}_i$ di $Z \cap C_i$ quando questo insieme non è vuoto. Ogni punto di $\mathbf{g}(Z \cap C_i)$ ha distanza al massimo $L \sqrt{n} \, s$ da $\mathbf{g}(\mathbf{z}_i)$, quindi appartiene al cubo di centro $\mathbf{g}(\mathbf{z}_i)$ e lato $2L\sqrt{n} \, s$. Questi $m$ cubi coprono $\mathbf{g}(Z)$, e il loro volume totale è
$$ m \, (2 L \sqrt{n})^n s^n < (2 L \sqrt{n})^n \cdot 2\varepsilon . $$
La costante $(2L\sqrt{n})^n$ non dipende da $\varepsilon$, quindi $\mathbf{g}(Z)$ ha contenuto nullo.

2. Sia $K$ la chiusura di $Z$. Ogni punto di $K$ è il centro di un cubo chiuso contenuto in $U$, poiché $U$ è aperto. Gli interni di questi cubi coprono il compatto $K$, quindi un numero finito di essi lo copre: siano gli interni di $Q_1, \dots, Q_k$. Le derivate parziali di $\mathbf{g}$ sono continue sul compatto $Q_j$, quindi la norma operatore di $D\mathbf{g}$ (@def:operator-norm) vi è limitata da un numero $M_j$. Un cubo è convesso, quindi la disuguaglianza del valor medio (@thm:mean-value-inequality) dà $\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le M_j \lVert \mathbf{x} - \mathbf{y} \rVert$ per $\mathbf{x}, \mathbf{y}$ in $Q_j$. Per il punto 1 ogni insieme $\mathbf{g}(Z \cap Q_j)$ ha contenuto nullo, e $\mathbf{g}(Z)$ è la loro unione.
:::

Un'applicazione lineare soddisfa la condizione del punto 1 con $L = \lVert A \rVert$, la norma operatore, perché $\lVert A\mathbf{x} - A\mathbf{y} \rVert \le \lVert A \rVert \lVert \mathbf{x} - \mathbf{y} \rVert$. Una matrice invertibile è una biiezione continua di $\mathbb{R}^n$ con inversa continua, quindi manda punti interni in punti interni e punti di bordo in punti di bordo: $\partial \big( A(D) \big) = A(\partial D)$. Perciò l'immagine di un insieme di Jordan misurabile tramite una matrice invertibile è di Jordan misurabile.

## Volumi

::: theorem thm:linear-change-volume (Cambiamento lineare di variabili)
Sia $A$ una matrice invertibile $n \times n$ e sia $D \subseteq \mathbb{R}^n$ di Jordan misurabile. Allora $A(D)$ è di Jordan misurabile e
$$ v\big( A(D) \big) = |\det A| \, v(D) . $$ {#eq:cov-linear-volume}
Se $f$ è limitata e continua su $A(D)$, allora
$$ \int_{A(D)} f = |\det A| \int_D f \circ A . $$ {#eq:cov-linear-integral}
:::

::: lean thm:linear-change-volume
:::

La @fig:cov-det-volume mostra la figura nel piano. La griglia di quadrati unitari va in una griglia di parallelogrammi uguali, e ciascuno di essi ha area $|\det A|$. Un insieme formato da molti quadratini piccoli va in un insieme formato da tanti parallelogrammi piccoli.

::: figure fig:cov-det-volume {fig=n2-det-volume width=0.85}
La matrice $A = \begin{bmatrix} 2 & 1 \\ 0.5 & 1.5 \end{bmatrix}$ con $\det A = 2.5$. (a) Il quadrato unitario, ombreggiato, e una griglia di quadrati di lato $\frac14$. (b) Le loro immagini. Il quadrato unitario va nel parallelogramma sulle colonne $A\mathbf{e}_1 = (2, 0.5)$ e $A\mathbf{e}_2 = (1, 1.5)$, di area 2.5, e ogni quadratino piccolo va in un parallelogramma piccolo di area $2.5/16$.
:::

::: proof
Abbiamo visto che $A(D)$ è di Jordan misurabile. La dimostrazione della formula del volume ha tre passaggi.

*Passo 1: una matrice elementare e una scatola.* Sia $E$ una matrice elementare e $Q = [a_1, b_1] \times \dots \times [a_n, b_n]$ una scatola. Se $E$ scambia due coordinate, $E(Q)$ è una scatola con gli stessi lati in un altro ordine. Se $E$ moltiplica la coordinata $i$ per $c \ne 0$, $E(Q)$ è una scatola il cui lato $i$ è lungo $|c|$ volte tanto. In entrambi i casi $v(E(Q)) = |\det E| \, v(Q)$. Sia $E$ il taglio che aggiunge $c x_j$ alla coordinata $i$, con $j \ne i$, in modo che $\det E = 1$. Un punto $\mathbf{y}$ appartiene a $E(Q)$ quando le sue coordinate diverse da $i$ stanno nei rispettivi intervalli e
$$ a_i + c \, y_j \le y_i \le b_i + c \, y_j . $$
Scriviamo $\mathbf{y} = (\mathbf{y}', y_i)$, dove $\mathbf{y}'$ elenca le altre coordinate, e sia $Q'$ la scatola degli altri lati. Fissiamo $\mathbf{y}'$. I valori di $y_i$ con $\mathbf{y}$ in $E(Q)$ formano un intervallo di lunghezza $b_i - a_i$ quando $\mathbf{y}'$ sta in $Q'$, e nessun valore quando non ci sta. Il teorema di Fubini (@thm:fubini-box) per la funzione che vale 1 su $E(Q)$ e 0 altrove, che è integrabile su una scatola grande perché $E(Q)$ è di Jordan misurabile, dà
$$ v\big( E(Q) \big) = \int_{Q'} (b_i - a_i) \, d\mathbf{y}' = v(Q) . $$
La @fig:cov-shear mostra questo per $n = 2$: il taglio trasla ogni fetta orizzontale lungo se stessa e non ne cambia la lunghezza.

*Passo 2: una matrice elementare e un insieme di Jordan misurabile.* Sia $Q$ una scatola che contiene $D$ e sia $P$ una partizione di $Q$. Sia $S_1$ l'unione delle sottoscatole di $P$ contenute in $D$, e $S_2$ l'unione delle sottoscatole che incontrano $D$. Allora $S_1 \subseteq D \subseteq S_2$, quindi $E(S_1) \subseteq E(D) \subseteq E(S_2)$. Due sottoscatole si incontrano in un insieme di contenuto nullo, e lo stesso vale per le loro immagini, per il @lem:cov-lipschitz-content-zero. Quindi la @prop:volume-additive e il passo 1 danno
$$ |\det E| \sum_{R \subseteq D} v(R) \le v\big( E(D) \big) \le |\det E| \sum_{R \cap D \ne \emptyset} v(R) . $$
Sia $\mathbf{1}_D$ la funzione che vale 1 su $D$ e 0 su $Q \setminus D$. La somma a sinistra è la somma inferiore $L(\mathbf{1}_D, P)$, poiché $m_R(\mathbf{1}_D) = 1$ esattamente quando $R$ sta in $D$. La somma a destra è la somma superiore $U(\mathbf{1}_D, P)$, poiché $M_R(\mathbf{1}_D) = 1$ esattamente quando $R$ incontra $D$. La funzione $\mathbf{1}_D$ è integrabile con integrale $v(D)$ (@prop:mult-continuous-region), quindi per la @prop:mult-riemann-criterion esistono partizioni per cui entrambe le somme sono vicine a $v(D)$ quanto si vuole. Perciò $v(E(D)) = |\det E| \, v(D)$.

*Passo 3: una matrice invertibile qualsiasi.* Scriviamo $A = E_1 E_2 \cdots E_k$ come prodotto di matrici elementari, come in A1. Allora $A(D) = E_1(E_2(\cdots E_k(D)))$, ogni passaggio manda un insieme di Jordan misurabile in un insieme di Jordan misurabile, e ogni passaggio moltiplica il volume per $|\det E_j|$. Il prodotto di questi numeri è $|\det A|$, perché il determinante di un prodotto è il prodotto dei determinanti.

Per l'integrale, sia $g = f \circ A$, che è limitata e continua su $D$. Siano $Q$ e $P$ come nel passo 2, sia $g_D$ la funzione che vale $g$ su $D$ e 0 su $Q \setminus D$, e sia $f_{A(D)}$ la funzione che vale $f$ su $A(D)$ e 0 altrove. I valori di $f_{A(D)}$ su $A(R)$ sono i valori di $g_D$ su $R$, quindi stanno tra $m_R(g_D)$ e $M_R(g_D)$. Gli insiemi $A(R)$ sono di Jordan misurabile, coprono $A(Q)$, e due di essi si incontrano in un insieme di contenuto nullo. La funzione $f_{A(D)}$ è integrabile su ogni $A(R)$, perché su una scatola grande la funzione che vale $f_{A(D)}$ su $A(R)$ e 0 altrove è continua tranne che sull'insieme $\partial A(D) \cup \partial A(R)$ di contenuto nullo (@thm:mult-integrable-content-zero). Quindi per la @prop:volume-additive e la formula del volume,
$$ |\det A| \, L(g_D, P) \le \sum_R \int_{A(R)} f_{A(D)} = \int_{A(D)} f \le |\det A| \, U(g_D, P) . $$
Qui abbiamo usato anche che l'integrale di $f_{A(D)}$ su $A(Q)$ è l'integrale di $f$ su $A(D)$, poiché $f_{A(D)}$ è 0 fuori da $A(D)$. La funzione $g_D$ è integrabile su $Q$ per la @prop:mult-continuous-region, quindi con $P$ opportune entrambe le limitazioni sono vicine a $|\det A| \int_Q g_D = |\det A| \int_D g$ quanto si vuole.
:::

::: figure fig:cov-shear {fig=n2-shear width=0.85}
Un taglio conserva l'area. (a) Un rettangolo tagliato in fette orizzontali. (b) La sua immagine tramite $(x, y) \mapsto (x + 0.8 y, \, y)$. Ogni fetta scivola lungo se stessa di $0.8 y$ e conserva la sua lunghezza, quindi per il teorema di Fubini il parallelogramma e il rettangolo hanno la stessa area.
:::

Se $A$ non è invertibile, allora $A(D)$ sta in un sottospazio $W$ di dimensione minore. Una matrice invertibile $B$ manda $W$ nell'iperpiano $x_n = 0$, e una parte limitata di questo iperpiano sta in una scatola sottile, quindi ha contenuto nullo. Per il @lem:cov-lipschitz-content-zero applicato a $B^{-1}$, l'insieme $A(D)$ ha contenuto nullo, e l'@eq:cov-linear-volume vale con entrambi i membri uguali a 0.

## Esempi

::: example ex:cov-ellipse (L'area di un'ellisse)
Siano $a, b > 0$. L'ellisse $E = \{ (x, y) : x^2/a^2 + y^2/b^2 \le 1 \}$ è l'immagine del disco unitario $D$ tramite la matrice $A = \begin{bmatrix} a & 0 \\ 0 & b \end{bmatrix}$: il punto $(u, v)$ va in $(au, bv)$, e $u^2 + v^2 \le 1$ esattamente quando $(au)^2/a^2 + (bv)^2/b^2 \le 1$. Il disco unitario ha area $\pi$, quindi per l'@eq:cov-linear-volume l'ellisse ha area $ab\pi$. Lo stesso ragionamento con una matrice diagonale $3 \times 3$ dà il volume $\frac43 \pi abc$ dell'ellissoide di semiassi $a$, $b$ e $c$, una volta noto il volume $\frac43 \pi$ della palla unitaria, che la @sec:cov-spherical calcola.
:::

In pratica spesso conosciamo le nuove variabili come funzioni delle vecchie, $\mathbf{u} = B\mathbf{x}$. Allora $\mathbf{x} = A\mathbf{u}$ con $A = B^{-1}$, e $|\det A| = 1/|\det B|$.

::: example ex:cov-parallelogram (Un parallelogramma)
Sia $T$ il parallelogramma delimitato dalle rette $x + y = 0$, $x + y = 1$, $x - 2y = 0$ e $x - 2y = 3$. Calcoliamo $\iint_T (x + y)^2 \, dA$. Le nuove variabili $u = x + y$ e $v = x - 2y$ mandano $T$ nel rettangolo $R = [0, 1] \times [0, 3]$. In forma matriciale $\mathbf{u} = B\mathbf{x}$ con
$$ B = \begin{bmatrix} 1 & 1 \\ 1 & -2 \end{bmatrix}, \qquad \det B = -3 , $$
quindi $T = A(R)$ con $A = B^{-1}$ e $|\det A| = \frac13$. L'integrando è $u^2$ nelle nuove variabili. Per l'@eq:cov-linear-integral,
$$ \iint_T (x + y)^2 \, dA = \frac13 \iint_R u^2 \, du \, dv = \frac13 \cdot \frac13 \cdot 3 = \frac13 . $$
Nelle variabili originali, $T$ non è di nessuno dei tipi del Capitolo 10 in modo semplice, e l'integrale richiede tre pezzi.
:::

::: pitfall pit:cov-inverse-factor
Il fattore nell'@eq:cov-linear-integral appartiene all'applicazione dalle nuove variabili alle vecchie, $\mathbf{x} = A\mathbf{u}$. Quando il cambiamento è dato come $\mathbf{u} = B\mathbf{x}$, il fattore è $1/|\det B|$, non $|\det B|$. Una verifica: la nuova regione $R$ nell'@ex:cov-parallelogram ha area 3, e $T$ ha area $v(T) = \frac13 \cdot 3 = 1$. Con il fattore sbagliato, $v(T)$ sarebbe 9.
:::

::: check chk:cov-linear
1. Trova l'area del parallelogramma $\{ (x, y) : 0 \le x - y \le 2, \ 0 \le x + 3y \le 4 \}$.
2. La matrice $A$ ruota il piano di un angolo $\alpha$, e $D$ è un disco di centro l'origine. Dimostra che $\iint_D f(A\mathbf{u}) \, d\mathbf{u} = \iint_D f \, dA$ per ogni $f$ continua su $D$.
:::
