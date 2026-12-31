---
title: Complessi di catene
source: content/G5-algebraic-topology/06-singular-homology/02-shom-chain-complex.md
source_hash: "b87ad68f"
translator: agent
reviewed_by: ""
---

Il toro della @sec:shom-examples ha dato una successione di gruppi abeliani liberi, uno per ogni dimensione, e un'applicazione di bordo da ognuno a quello inferiore. Due bordi di seguito danno zero. Questa sezione studia successioni di questo tipo come algebra, a prescindere da qualsiasi spazio. La loro omologia è un quoziente di un nucleo per un'immagine e, per gruppi liberi di tipo finito, si legge dalle forme normali di Smith di matrici a coefficienti interi.

## Complessi e loro omologia

::: definition def:shom-chain-complex (Complesso di catene)
Un **complesso di catene di gruppi abeliani** $C$ è una famiglia di gruppi abeliani $C_n$, uno per ogni $n \in \mathbb{Z}$, con omomorfismi $\partial_n \colon C_n \to C_{n-1}$ tali che
$$ \partial_{n-1} \circ \partial_n = 0 \qquad \text{per ogni } n . $$ {#eq:shom-dd-zero}
L'applicazione $\partial_n$ è l'**omomorfismo di bordo** di grado $n$. Gli elementi di $Z_n(C) = \ker \partial_n$ sono gli $n$-cicli, e gli elementi di $B_n(C) = \operatorname{im} \partial_{n+1}$ sono gli $n$-bordi. Il **gruppo di omologia** di grado $n$ è il quoziente
$$ H_n(C) = Z_n(C) / B_n(C) . $$
:::

La condizione @eq:shom-dd-zero dice che $B_n(C) \subseteq Z_n(C)$, quindi il quoziente è definito. Due cicli nella stessa classe sono omologhi: differiscono per un bordo. Spesso omettiamo l'indice e scriviamo $\partial \partial = 0$. In tutti i nostri esempi $C_n = 0$ per $n < 0$, e negli esempi finiti anche per $n$ grande. Scriviamo un complesso di questo tipo come una fila di applicazioni da sinistra a destra,
$$ \cdots \to C_2 \xrightarrow{\partial_2} C_1 \xrightarrow{\partial_1} C_0 \to 0 . $$

Un complesso è esatto in $C_n$ quando $\ker \partial_n = \operatorname{im} \partial_{n+1}$, nel senso della @def:quo-exact-sequence. Quindi $H_n(C) = 0$ dice che $C$ è esatto in $C_n$, e l'omologia misura quanto il complesso è lontano dall'esattezza.

Per esempio, sia $C_1 = C_0 = \mathbb{Z}$ con $\partial_1$ la moltiplicazione per $2$, e siano tutti gli altri gruppi $0$. Allora $Z_1 = \ker \partial_1 = 0$, $Z_0 = \mathbb{Z}$ e $B_0 = 2 \mathbb{Z}$. Quindi $H_1(C) = 0$ e $H_0(C) = \mathbb{Z}/2$. Un complesso libero può avere omologia con torsione, e questo accade per $\mathbb{R}P^2$ nella @sec:shom-simplicial.

## Applicazioni di catene

::: definition def:shom-chain-map (Applicazione di catene)
Siano $C$ e $D$ complessi di catene. Una **applicazione di catene** $f \colon C \to D$ è una famiglia di omomorfismi $f_n \colon C_n \to D_n$ tale che
$$ \partial_n \circ f_n = f_{n-1} \circ \partial_n \qquad \text{per ogni } n . $$
:::

Il quadrato di applicazioni da $C_n$ a $D_{n-1}$ commuta: possiamo applicare $f$ e poi il bordo di $D$, oppure il bordo di $C$ e poi $f$. L'identità è un'applicazione di catene, e lo è anche la composizione di applicazioni di catene.

::: proposition prop:shom-chain-map-homology (Le applicazioni di catene agiscono sull'omologia)
Un'applicazione di catene $f \colon C \to D$ manda cicli in cicli e bordi in bordi. Induce quindi omomorfismi
$$ f_* \colon H_n(C) \to H_n(D) , \qquad f_*[z] = [f_n(z)] . $$
Per le applicazioni di catene $f \colon C \to D$ e $g \colon D \to E$ vale $(g \circ f)_* = g_* \circ f_*$, e l'identità di $C$ induce l'identità di $H_n(C)$.
:::

::: proof
Se $\partial z = 0$, allora $\partial f(z) = f(\partial z) = 0$. Se $z = \partial c$, allora $f(z) = f(\partial c) = \partial f(c)$. Quindi $f_n$ manda $Z_n(C)$ in $Z_n(D)$ e $B_n(C)$ in $B_n(D)$, e induce un omomorfismo tra i quozienti. Tutte e due le formule per le composizioni valgono sui rappresentanti: $(g \circ f)_*[z] = [g(f(z))] = g_* f_* [z]$.
:::

## Omotopie di catene

Due applicazioni di catene possono indurre la stessa applicazione sull'omologia senza essere uguali. La ragione algebrica è un'omotopia di catene. La Sezione 6.5 ne costruisce una da ogni omotopia di applicazioni tra spazi.

::: definition def:shom-chain-homotopy (Omotopia di catene)
Siano $f, g \colon C \to D$ applicazioni di catene. Un'**omotopia di catene** da $f$ a $g$ è una famiglia di omomorfismi $s_n \colon C_n \to D_{n+1}$ tale che
$$ \partial_{n+1} \circ s_n + s_{n-1} \circ \partial_n = g_n - f_n \qquad \text{per ogni } n . $$ {#eq:shom-chain-homotopy}
Quando esiste un'omotopia di questo tipo, $f$ e $g$ si dicono omotope come applicazioni di catene.
:::

Le applicazioni $s_n$ alzano di un grado, quindi non sono un'applicazione di catene. Ognuno dei due termini dell'@eq:shom-chain-homotopy è una composizione $C_n \to D_n$.

::: proposition prop:shom-chain-homotopy (Applicazioni di catene omotope coincidono sull'omologia)
Se $f, g \colon C \to D$ sono omotope come applicazioni di catene, allora $f_* = g_* \colon H_n(C) \to H_n(D)$ per ogni $n$.
:::

::: proof
Sia $z$ un $n$-ciclo. Allora $\partial z = 0$, quindi l'@eq:shom-chain-homotopy dà $g(z) - f(z) = \partial s(z) + s(\partial z) = \partial s(z)$. Questo è un bordo, quindi $[g(z)] = [f(z)]$.
:::

L'omotopia di catene è una relazione di equivalenza sulle applicazioni di catene da $C$ a $D$. Un'applicazione di catene $f \colon C \to D$ è un'equivalenza omotopica di catene se esiste un'applicazione di catene $g \colon D \to C$ con due proprietà. L'applicazione $g \circ f$ è omotopa come applicazione di catene all'identità di $C$, e $f \circ g$ è omotopa come applicazione di catene all'identità di $D$. Allora $g_* f_*$ e $f_* g_*$ sono identità, per la @prop:shom-chain-map-homology e la @prop:shom-chain-homotopy. Quindi $f_*$ è un isomorfismo in ogni grado.

Per esempio, prendi $C$ con $C_1 = C_0 = \mathbb{Z}$ con $\partial_1 = 1$. L'applicazione nulla $C \to C$ e l'identità di $C$ sono omotope come applicazioni di catene con $s_0 = 1 \colon C_0 \to C_1$ e $s_1 = 0$. Infatti in grado $0$ ottieni $\partial_1 s_0 = 1$, e in grado $1$ ottieni $s_0 \partial_1 = 1$. Quindi $H_n(C) = 0$ per ogni $n$, cosa che si può vedere anche direttamente a mano.

## Omologia da matrici

Sia $C$ un complesso con $C_n = \mathbb{Z}^{c_n}$, con $c_n = 0$ per $n < 0$ e per $n > N$. Allora ogni $\partial_n$ è la moltiplicazione per una matrice a coefficienti interi $D_n$ con $c_{n-1}$ righe e $c_n$ colonne. Il suo rango $r_n$ è il rango su $\mathbb{Q}$. Per il @thm:fab-smith esistono matrici unimodulari $U$ e $V$ tali che $U D_n V$ sia in forma di Smith, con gli elementi diagonali $d_1 \mid d_2 \mid \cdots \mid d_{r_n}$ positivi, e zeri dopo di essi. Questi $d_i$ sono i fattori invarianti di $D_n$, e $U D_n V$ ha lo stesso rango $r_n$ di $D_n$. A4 dimostra la stessa forma per matrici su ogni dominio a ideali principali (@thm:snf-smith). Questa era la promessa di A4: la forma normale di Smith calcola l'omologia.

::: theorem thm:shom-snf-homology (Omologia con la forma normale di Smith) {lean="none: Mathlib has the Smith normal form, but not the homology of a chain complex of free groups by it"}
Sia $C$ un complesso di catene con $C_n = \mathbb{Z}^{c_n}$, e sia $\partial_n$ di rango $r_n$. Siano $d_1, \ldots, d_{r_{n+1}}$ i fattori invarianti positivi di $\partial_{n+1}$. Allora
$$ H_n(C) \cong \mathbb{Z}^{c_n - r_n - r_{n+1}} \oplus \mathbb{Z}/d_1 \oplus \cdots \oplus \mathbb{Z}/d_{r_{n+1}} . $$ {#eq:shom-snf-homology}
:::

I fattori $\mathbb{Z}/1 = 0$ scompaiono, quindi la torsione di $H_n(C)$ proviene dai fattori invarianti di $\partial_{n+1}$ maggiori di $1$.

::: proof
Sia $U D_{n+1} V$ in forma di Smith, con $U$ e $V$ unimodulari. Le colonne di $U^{-1}$ formano una base $e_1, \ldots, e_{c_n}$ di $\mathbb{Z}^{c_n}$. Le colonne di $D_{n+1} V$ sono $d_1 e_1, \ldots, d_r e_r$ seguite da zeri, dove $r = r_{n+1}$. Generano $B_n = \operatorname{im} \partial_{n+1}$, poiché $V$ è invertibile. Quindi $B_n$ ha per base $d_1 e_1, \ldots, d_r e_r$.

I vettori $e_1, \ldots, e_r$ sono cicli. Infatti $d_i e_i$ è un bordo, quindi un ciclo, quindi $d_i \, \partial_n(e_i) = 0$, e $\partial_n(e_i) = 0$ poiché $\mathbb{Z}^{c_{n-1}}$ non ha torsione. Sia $A$ lo spazio generato da $e_1, \ldots, e_r$ e $W = Z_n \cap \langle e_{r+1}, \ldots, e_{c_n} \rangle$. Ogni ciclo $z$ è della forma $a + w$ con $a \in A$ e $w$ nello spazio generato dagli altri vettori della base, e $w = z - a$ è un ciclo. Quindi $Z_n = A \oplus W$.

Il gruppo $Z_n$ è il nucleo di $D_n$. Per il @thm:fab-subgroup-free è libero. Il suo rango è la dimensione $c_n - r_n$ del nucleo di $D_n$ su $\mathbb{Q}$. Infatti una base di $Z_n$ resta linearmente indipendente su $\mathbb{Q}$. Genera anche quel nucleo su $\mathbb{Q}$: un vettore razionale nel nucleo, moltiplicato per un denominatore comune delle sue componenti, sta in $Z_n$. Quindi $W$ è libero di rango $c_n - r_n - r$. Ora $B_n \subseteq A$, e
$$ H_n = \frac{A \oplus W}{B_n} \cong \frac{A}{B_n} \oplus W \cong \mathbb{Z}/d_1 \oplus \cdots \oplus \mathbb{Z}/d_r \oplus \mathbb{Z}^{c_n - r_n - r} . $$
:::

Per l'esempio $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ qui sopra, $c_1 = c_0 = 1$, $r_1 = 1$ e il fattore invariante di $\partial_1$ è $2$. Il teorema dà $H_0 \cong \mathbb{Z}^{1 - 0 - 1} \oplus \mathbb{Z}/2$ e $H_1 \cong \mathbb{Z}^{1 - 1 - 0} = 0$, come prima.

La dimostrazione dà qualcosa in più dei gruppi. I vettori $e_i$ con $d_i > 1$ sono cicli le cui classi generano la torsione, e una base di $W$ dà cicli le cui classi formano una base della parte libera. Un calcolatore li trova a partire da $U$ e $V$.

## L'algoritmo

Il calcolo ha due passi: la forma normale di Smith di ogni matrice di bordo, e il conteggio del @thm:shom-snf-homology. La dimostrazione del @thm:fab-smith è il primo passo, scritto come operazioni sulle righe e sulle colonne.

::: algorithm alg:shom-snf (Forma normale di Smith di una matrice a coefficienti interi)
1. In ingresso: una matrice a coefficienti interi $A$ con $m$ righe e $n$ colonne; poni $t = 0$
2. se il blocco $A[t..m, t..n]$ è nullo, restituisci gli elementi $a_{00}, \ldots, a_{t-1, t-1}$ e il rango $t$
3. porta un elemento del blocco con il minor valore assoluto non nullo nella posizione $(t, t)$, con uno scambio di due righe e uno scambio di due colonne
4. per ogni riga $i > t$, sottrai $q$ volte la riga $t$ dalla riga $i$, con $q = \lfloor a_{it} / a_{tt} \rfloor$. Fai lo stesso per le colonne $j > t$. Se resta un elemento non nullo nella riga $t$ o nella colonna $t$, torna al passo 3
5. se un elemento $a_{ij}$ con $i, j > t$ non è divisibile per $a_{tt}$, somma la riga $i$ alla riga $t$ e torna al passo 4
6. se $a_{tt} < 0$, moltiplica la riga $t$ per $-1$; poni $t = t + 1$ e torna al passo 2
:::

Ogni ritorno al passo 3 abbassa il minimo valore assoluto nel blocco, quindi le ripetizioni finiscono. Le operazioni sono invertibili su $\mathbb{Z}$, quindi conservano i fattori invarianti. Il risultato ha $a_{00} \mid a_{11} \mid \cdots$, poiché il passo 5 fa sì che $a_{tt}$ divida tutti gli elementi successivi.

::: algorithm alg:shom-homology (Omologia da matrici di bordo)
1. In ingresso: i ranghi $c_0, \ldots, c_N$ e le matrici di bordo $D_1, \ldots, D_N$, con $D_n$ di dimensione $c_{n-1} \times c_n$
2. per ogni $n$ da $1$ a $N$, trova i fattori invarianti di $D_n$ con @alg:shom-snf, e sia $r_n$ il loro numero; poni $r_0 = r_{N+1} = 0$
3. per ogni $n$ da $0$ a $N$, poni $b_n = c_n - r_n - r_{n+1}$
4. sia $T_n$ l'elenco dei fattori invarianti di $D_{n+1}$ maggiori di $1$
5. restituisci $H_n \cong \mathbb{Z}^{b_n} \oplus \bigoplus_{d \in T_n} \mathbb{Z}/d$ per ogni $n$
:::

Le funzioni `SNF` e `Homology` di `examples/G5/homology/homology.go` seguono i due algoritmi. Gli elementi delle matrici di un complesso sono $0$ e $\pm 1$, ma gli elementi intermedi dell'@alg:shom-snf possono crescere. Il programma lavora con interi `math/big`, quindi i numeri non possono uscire dai limiti.

::: example ex:shom-triangle (Il bordo di un triangolo)
Sia $C_1 = \mathbb{Z}^3$ con la base $[0, 1]$, $[0, 2]$, $[1, 2]$, e $C_0 = \mathbb{Z}^3$ con la base $0$, $1$, $2$. Poni $\partial [i, j] = j - i$. Allora
$$ D_1 = \begin{pmatrix} -1 & -1 & 0 \\ 1 & 0 & -1 \\ 0 & 1 & 1 \end{pmatrix} . $$
La terza colonna è la seconda meno la prima, e le prime due sono indipendenti, quindi $r_1 = 2$. L'@alg:shom-snf riduce $D_1$ a $\operatorname{diag}(1, 1, 0)$. Con $r_0 = r_2 = 0$ ottieni $H_0 \cong \mathbb{Z}^{3 - 0 - 2} = \mathbb{Z}$ e $H_1 \cong \mathbb{Z}^{3 - 2 - 0} = \mathbb{Z}$. Il ciclo $[0, 1] - [0, 2] + [1, 2]$ genera $H_1$: percorre una volta il triangolo.
:::

::: check chk:shom-chain-complex
1. Sia $C_2 = \mathbb{Z}$, $C_1 = \mathbb{Z}^2$ e $C_0 = \mathbb{Z}$, con $\partial_2(x) = (3x, 0)$ e $\partial_1(x, y) = 0$. Trova $H_0$, $H_1$ e $H_2$.
2. Dimostra che un'applicazione di catene $f \colon C \to D$ con $f_n = 0$ per ogni $n$ induce l'applicazione nulla, e che è omotopa come applicazione di catene a $f' = 0$ con $s = 0$.
3. Un complesso ha $c_0 = 4$, $c_1 = 6$, $c_2 = 4$, $r_1 = 3$ e $r_2 = 3$, con tutti i fattori invarianti uguali a $1$. Trova la sua omologia.
:::
