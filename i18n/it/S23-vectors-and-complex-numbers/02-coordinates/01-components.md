---
title: Componenti
source: content/S23-vectors-and-complex-numbers/02-coordinates/01-components.md
source_hash: "8baec5dd"
translator: agent
reviewed_by: ""
---

Fissiamo un sistema di coordinate nel piano: un'origine $O$, un asse $x$ e un asse $y$ perpendicolari tra loro, e la stessa unità di lunghezza su entrambi gli assi. Due vettori ora hanno un ruolo speciale. Sia $\mathbf{e}_1$ il vettore che sposta ogni punto di un'unità nella direzione dell'asse $x$. Sia $\mathbf{e}_2$ il vettore che sposta ogni punto di un'unità nella direzione dell'asse $y$. Entrambi hanno modulo 1 e non sono paralleli.

Per il @thm:two-directions del Capitolo 1, ogni vettore $\mathbf{v}$ del piano è una combinazione di $\mathbf{e}_1$ e $\mathbf{e}_2$ in un modo unico:
$$ \mathbf{v} = a\,\mathbf{e}_1 + b\,\mathbf{e}_2. $$ {#eq:coord-split}
Quindi i due numeri $a$ e $b$ determinano il vettore, e il vettore determina i due numeri.

::: definition def:coord-components (Componenti)
Sia $\mathbf{v} = a\,\mathbf{e}_1 + b\,\mathbf{e}_2$. I numeri $a$ e $b$ sono le **componenti** di $\mathbf{v}$: $a$ è la prima componente e $b$ è la seconda componente. Scriviamo
$$ \mathbf{v} = \begin{bmatrix} a \\ b \end{bmatrix}. $$
:::

::: lean def:coord-components
:::

Un vettore scritto in questo modo è una colonna di due numeri. In una riga di testo una colonna occupa troppo spazio, quindi scriviamo anche $\mathbf{v} = (a, b)$. Entrambe le forme rappresentano lo stesso vettore. La colonna è la forma che si usa in A1, *Algebra lineare*, ed è la forma per i calcoli lunghi.

Per leggere le componenti di una freccia su una griglia, conta i passi. Vai dall'inizio della freccia alla sua fine: la prima componente è il numero di passi verso destra, e la seconda è il numero di passi verso l'alto. Un passo verso sinistra o verso il basso conta come $-1$. Nella @fig:coord-components il vettore $\mathbf{v}$ fa 4 passi a destra e 3 in alto, quindi $\mathbf{v} = 4\mathbf{e}_1 + 3\mathbf{e}_2 = (4, 3)$.

::: figure fig:coord-components {fig=s23-coord-components width=0.9}
Le componenti in tre passi. (a) Il vettore $\mathbf{v}$ e i due versori $\mathbf{e}_1$ e $\mathbf{e}_2$. (b) Quattro copie di $\mathbf{e}_1$, una in coda all'altra, formano $4\mathbf{e}_1$. (c) Poi tre copie di $\mathbf{e}_2$ formano $3\mathbf{e}_2$, e $4\mathbf{e}_1 + 3\mathbf{e}_2 = \mathbf{v}$.
:::

In particolare $\mathbf{e}_1 = (1, 0)$, $\mathbf{e}_2 = (0, 1)$ e il [[zero-vector>|vettore nullo]] è $\mathbf{0} = (0, 0)$.

::: remark rem:coord-ij
Molti libri di scuola e di fisica scrivono $\mathbf{i}$ e $\mathbf{j}$ per $\mathbf{e}_1$ e $\mathbf{e}_2$. Questo libro riserva la lettera $i$ per il numero il cui quadrato è $-1$, dal Capitolo 6 in poi. I nomi $\mathbf{e}_1$ e $\mathbf{e}_2$ si estendono anche facilmente: nello spazio c'è un terzo vettore $\mathbf{e}_3$, e in A1, *Algebra lineare*, ce ne sono tanti quanti servono.
:::

## Vettori uguali

Poiché la decomposizione @eq:coord-split è unica, un vettore ha una sola coppia di componenti. Questo dà un criterio per l'uguaglianza di vettori che non ha bisogno di un disegno.

::: proposition prop:coord-equal (Vettori uguali hanno componenti uguali)
Siano $\mathbf{u} = (u_1, u_2)$ e $\mathbf{v} = (v_1, v_2)$. Allora $\mathbf{u} = \mathbf{v}$ esattamente quando $u_1 = v_1$ e $u_2 = v_2$.
:::

::: proof
Se le componenti sono uguali, allora $\mathbf{u} = u_1\mathbf{e}_1 + u_2\mathbf{e}_2 = v_1\mathbf{e}_1 + v_2\mathbf{e}_2 = \mathbf{v}$. Se $\mathbf{u} = \mathbf{v}$, allora $u_1\mathbf{e}_1 + u_2\mathbf{e}_2$ e $v_1\mathbf{e}_1 + v_2\mathbf{e}_2$ sono due decomposizioni dello stesso vettore. Per l'unicità nel @thm:two-directions, $u_1 = v_1$ e $u_2 = v_2$.
:::

::: lean prop:coord-equal
:::

Quindi un'equazione vettoriale nel piano equivale a due equazioni numeriche. Per questo i vettori fanno risparmiare lavoro: una riga di vettori ne vale due di numeri.

## Somme e multipli in componenti

Il robot della pagina iniziale sommava i suoi ordini numero per numero. La prossima proposizione dice che questo è sempre corretto.

::: proposition prop:coord-rules (Regole per le componenti)
Siano $\mathbf{u} = (u_1, u_2)$ e $\mathbf{v} = (v_1, v_2)$, e sia $t$ un numero. Allora
$$ \begin{bmatrix} u_1 \\ u_2 \end{bmatrix} + \begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = \begin{bmatrix} u_1 + v_1 \\ u_2 + v_2 \end{bmatrix}, \qquad t\begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = \begin{bmatrix} t v_1 \\ t v_2 \end{bmatrix}. $$ {#eq:coord-rules}
:::

::: proof
Usiamo le regole dell'addizione e dei multipli del Capitolo 1 (@thm:addition-rules e la @prop:multiple-rules). Ci permettono di riordinare i termini e di raggrupparli:
$$ \mathbf{u} + \mathbf{v} = (u_1\mathbf{e}_1 + u_2\mathbf{e}_2) + (v_1\mathbf{e}_1 + v_2\mathbf{e}_2) = (u_1 + v_1)\mathbf{e}_1 + (u_2 + v_2)\mathbf{e}_2. $$
Quindi le componenti di $\mathbf{u} + \mathbf{v}$ sono $u_1 + v_1$ e $u_2 + v_2$. Allo stesso modo $t\mathbf{v} = t(v_1\mathbf{e}_1 + v_2\mathbf{e}_2) = (t v_1)\mathbf{e}_1 + (t v_2)\mathbf{e}_2$.
:::

::: lean prop:coord-rules
:::

La @fig:coord-sum mostra la prima regola su una griglia. I passi verso destra di $\mathbf{u}$ e di $\mathbf{v}$ insieme danno i passi verso destra di $\mathbf{u} + \mathbf{v}$, e lo stesso vale per i passi verso l'alto.

::: figure fig:coord-sum {fig=s23-coord-sum width=0.6}
La somma $(4, 1) + (1, 3) = (5, 4)$ su una griglia. I passi verso destra si sommano, $4 + 1 = 5$, e i passi verso l'alto si sommano, $1 + 3 = 4$.
:::

Dalle due regole ricaviamo il vettore opposto e la differenza: $-\mathbf{v} = (-1)\mathbf{v} = (-v_1, -v_2)$ e $\mathbf{u} - \mathbf{v} = (u_1 - v_1, u_2 - v_2)$.

::: example ex:coord-combination
Siano $\mathbf{u} = (2, -1)$ e $\mathbf{v} = (-3, 4)$. Allora
$$ 2\mathbf{u} - 3\mathbf{v} = \begin{bmatrix} 4 \\ -2 \end{bmatrix} - \begin{bmatrix} -9 \\ 12 \end{bmatrix} = \begin{bmatrix} 13 \\ -14 \end{bmatrix}. $$
Scrivi i vettori come colonne e mantieni i segni nelle parentesi. Quasi tutti gli errori in queste somme sono errori di segno.
:::

## Scrivere un vettore per mezzo di altri due

Nel Capitolo 1, il @thm:two-directions ha detto che con due vettori non paralleli si ottiene ogni vettore del piano. Non ha detto come trovare i numeri. Con le componenti, li troviamo risolvendo due equazioni.

::: example ex:coord-decompose
Scrivi $\mathbf{w} = (7, 0)$ come combinazione di $\mathbf{u} = (1, 2)$ e $\mathbf{v} = (3, -1)$.

Cerchiamo i numeri $a$ e $b$ tali che $a\mathbf{u} + b\mathbf{v} = \mathbf{w}$. Per la @prop:coord-rules e la @prop:coord-equal questa equazione vettoriale è la coppia di equazioni
$$ a + 3b = 7, \qquad 2a - b = 0. $$
La seconda equazione dà $b = 2a$. Allora la prima dà $a + 6a = 7$, quindi $a = 1$ e $b = 2$. Verifica: $(1, 2) + 2(3, -1) = (1 + 6, 2 - 2) = (7, 0)$. La @fig:coord-decompose mostra il risultato come un percorso sulla griglia.
:::

::: figure fig:coord-decompose {fig=s23-coord-decompose width=0.6}
Il vettore $\mathbf{w} = (7, 0)$ come $\mathbf{u} + 2\mathbf{v}$, con $\mathbf{u} = (1, 2)$ e $\mathbf{v} = (3, -1)$: una freccia di $\mathbf{u}$, poi due frecce di $\mathbf{v}$, una in coda all'altra.
:::

La coppia di equazioni nell'@ex:coord-decompose è un [[linear-system>|sistema di due equazioni lineari]]. In A1, *Algebra lineare*, la stessa domanda, con più vettori e più componenti, porta al metodo di eliminazione.

::: pitfall pit:coord-order (L'ordine delle componenti)
Il vettore $(4, 3)$ non è il vettore $(3, 4)$. La prima componente è sempre quella di $\mathbf{e}_1$, lungo l'asse $x$, e la seconda a $\mathbf{e}_2$. Leggi i passi di una freccia in questo ordine: prima a destra o a sinistra, poi in alto o in basso.
:::

::: check chk:coord-components
1. Leggi le componenti della freccia dal punto della griglia $(1, 5)$ al punto della griglia $(4, 2)$.
2. Siano $\mathbf{u} = (3, -2)$ e $\mathbf{v} = (-1, 5)$. Calcola $\mathbf{u} + 2\mathbf{v}$ e $3\mathbf{u} - \mathbf{v}$.
3. Trova $x$ e $y$ tali che $(x + 1, 4) = (3, 2y)$.
:::
