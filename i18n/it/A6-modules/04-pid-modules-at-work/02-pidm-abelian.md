---
title: Gruppi abeliani da relazioni
source: content/A6-modules/04-pid-modules-at-work/02-pidm-abelian.md
source_hash: "175953b8"
translator: agent
reviewed_by: ""
---

## Dalle relazioni ai fattori invarianti

Un gruppo abeliano viene spesso dato per generatori e relazioni. Prendiamo i generatori $e_1, e_2$ e le relazioni
$$ 2e_1 + 2e_2 = 0, \qquad -2e_1 + 4e_2 = 0 . $$
Scriviamo ogni relazione come colonna di coefficienti. Il gruppo è $G = \mathbb{Z}^2 / A\mathbb{Z}^2$ con
$$ A = \begin{pmatrix} 2 & -2 \\ 2 & 4 \end{pmatrix} , $$
poiché gli elementi $a_1e_1 + a_2e_2$ che le relazioni impongono di essere $0$ sono le combinazioni a coefficienti interi delle colonne. Qui $\Delta_1 = 2$ e $\Delta_2 = \det A = 12$, quindi la forma normale di Smith è $\operatorname{diag}(2, 6)$ e $G \cong \mathbb{Z}/2 \oplus \mathbb{Z}/6$. La @fig:pidm-relations disegna il reticolo $A\mathbb{Z}^2$ dentro $\mathbb{Z}^2$.

::: figure fig:pidm-relations {fig=a6-pidm-relations width=0.9}
A sinistra: il reticolo $\mathbb{Z}^2$, con i punti di $A\mathbb{Z}^2$ generati dalle relazioni $(2, 2)$ e $(-2, 4)$ contrassegnati. La cella generata dalle due relazioni è colorata, e i suoi $12$ punti, contando un vertice, sono gli elementi di $G = \mathbb{Z}^2 / A\mathbb{Z}^2$. A destra: gli stessi $12$ elementi come griglia di $2 \times 6$ caselle, il gruppo $\mathbb{Z}/2 \oplus \mathbb{Z}/6$ dato dalla forma normale di Smith.
:::

I passi per un gruppo qualsiasi abeliano finitamente generato sono questi.

1. Scegli i generatori $e_1, \dots, e_n$ e scrivi ogni relazione $\sum_i a_i e_i = 0$ come colonna $(a_1, \dots, a_n)$. Metti le $k$ colonne in una matrice $A$ di tipo $n \times k$.
2. Trova la forma normale di Smith $\operatorname{diag}(d_1, \dots, d_r, 0, \dots)$ di $A$, con $d_i > 0$.
3. Ricava $G \cong \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_r \oplus \mathbb{Z}^{n - r}$ dall'@eq:pidm-presented, ed elimina gli addendi con $d_i = 1$.

I $d_i$ rimanenti sono i fattori invarianti del @cor:snf-abelian-groups, e $n - r$ è il rango. Quando $A$ è quadrata con $\det A \neq 0$, il gruppo è finito di ordine $|\det A|$, come nella @prop:fab-index-det.

## I gruppi abeliani di ordine 360

Per il @cor:snf-abelian-groups, punto 3, un gruppo abeliano finito è una somma diretta di gruppi ciclici di ordine potenza di un primo, e questi ordini sono determinati dal gruppo. Quindi i gruppi abeliani di ordine $p^e$ corrispondono alle partizioni di $e$, e per $n = p_1^{e_1} \cdots p_s^{e_s}$ si sceglie una partizione per ogni primo.

::: proposition prop:pidm-count-360 (I gruppi abeliani di ordine 360) {lean="none: the count needs the classification of finite abelian groups with uniqueness and a count of partitions, a long argument that is not in Lean yet"}
Esistono esattamente sei gruppi abeliani di ordine $360 = 2^3 \cdot 3^2 \cdot 5$ a meno di isomorfismo. I loro fattori invarianti sono
$$ [360], \quad [3, 120], \quad [2, 180], \quad [6, 60], \quad [2, 2, 90], \quad [2, 6, 30] , $$
e il numero dei loro elementi di ordine $2$ e di ordine $3$ è, in questo ordine, $(1, 2)$, $(1, 8)$, $(3, 2)$, $(3, 8)$, $(7, 2)$ e $(7, 8)$. Quindi questi due numeri distinguono i sei gruppi.
:::

::: proof
L'esponente $3$ di $2$ ha le tre partizioni $3$, $2 + 1$ e $1 + 1 + 1$. L'esponente $2$ di $3$ ne ha due, $2$ e $1 + 1$, e l'esponente $1$ di $5$ ne ha una. Questo dà $3 \cdot 2 \cdot 1 = 6$ gruppi. Per i divisori elementari $2^2, 2, 3, 3, 5$, per esempio, il @thm:snf-elementary colloca la potenza maggiore di ogni primo nell'ultimo fattore invariante e le successive nel fattore precedente: $d_2 = 4 \cdot 3 \cdot 5 = 60$ e $d_1 = 2 \cdot 3 = 6$. Gli altri cinque elenchi si ottengono allo stesso modo.

In $\mathbb{Z}/d$ l'equazione $px = 0$, per un primo $p$, ha $\gcd(p, d)$ soluzioni: $x$ deve essere un multiplo di $d/\gcd(p, d)$. In $G = \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_t$ le soluzioni sono le tuple di soluzioni, quindi ce ne sono $p^m$, dove $m$ è il numero di $d_i$ divisibili per $p$. Gli elementi di ordine $p$ sono queste soluzioni diverse da $0$, quindi ce ne sono $p^m - 1$. Per $p = 2$ i sei elenchi hanno $m = 1, 1, 2, 2, 3, 3$, e per $p = 3$ hanno $m = 1, 2, 1, 2, 1, 2$.
:::

La @fig:pidm-groups-360 dispone i sei gruppi. Il numero $m$ nella dimostrazione è il numero di parti della partizione per $p$. Quindi il conteggio degli elementi di ordine primo vede solo il numero delle parti, e in generale non distingue i gruppi: $\mathbb{Z}/4 \oplus \mathbb{Z}/4$ e $\mathbb{Z}/2 \oplus \mathbb{Z}/8$ hanno entrambi $3$ elementi di ordine $2$. Le soluzioni di $4x = 0$ distinguono questi due gruppi: il primo ne ha $16$ e il secondo $8$.

::: figure fig:pidm-groups-360 {fig=a6-pidm-groups-360 width=0.95}
I sei gruppi abeliani di ordine $360$, nell'ordine della @prop:pidm-count-360. Ogni gruppo sceglie una partizione di $3$ per il primo $2$ e una partizione di $2$ per il primo $3$. Sono disegnati come colonne di caselle con la parte maggiore per prima, una riga per ogni primo. Il primo $5$ aggiunge una casella alla prima colonna. I fattori invarianti sono i prodotti lungo le colonne. I due numeri sotto ogni gruppo contano i suoi elementi di ordine $2$ e di ordine $3$.
:::

Il gruppo ciclico $\mathbb{Z}/360$ ha $\varphi(360) = 360 \cdot \tfrac{1}{2} \cdot \tfrac{2}{3} \cdot \tfrac{4}{5} = 96$ elementi di ordine $360$. Gli altri cinque gruppi non ne hanno, poiché in $\mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_t$ ogni elemento $x$ soddisfa $d_t x = 0$, e $d_t < 360$ quando $t \geq 2$.

::: check chk:pidm-abelian
1. Trova il gruppo con generatori $e_1, e_2, e_3$ e le relazioni $2e_1 = 0$, $4e_2 = 0$, $6e_3 = 0$, $e_1 + e_2 + e_3 = 0$.
2. Elenca i fattori invarianti dei gruppi abeliani di ordine $16$.
3. Quanti elementi di ordine $2$ ha $\mathbb{Z}/2 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}/30$, e quanti di ordine $5$?
:::
