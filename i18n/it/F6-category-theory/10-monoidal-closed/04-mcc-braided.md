---
title: Intrecci e simmetria
source: content/F6-category-theory/10-monoidal-closed/04-mcc-braided.md
source_hash: "946651fc"
translator: agent
reviewed_by: ""
---

Questa sezione aggiunge a una categoria monoidale un isomorfismo naturale $A \otimes B \to B \otimes A$. L'isomorfismo deve soddisfare due esagoni. Gli spazi vettoriali graduati hanno un secondo intreccio, e i gruppi delle trecce danno intrecci il cui quadrato non è l'identità.

## La definizione

::: definition def:mcc-braided (Categoria monoidale intrecciata e simmetrica)
Una **categoria monoidale intrecciata** è una categoria monoidale $\mathcal{C}$ con un isomorfismo naturale $\sigma_{A, B} \colon A \otimes B \to B \otimes A$, l'**intreccio**, tale che per tutti gli oggetti $A$, $B$ e $C$ i due esagoni commutano:
$$ \alpha_{B, C, A} \circ \sigma_{A, B \otimes C} \circ \alpha_{A, B, C} = (1_B \otimes \sigma_{A, C}) \circ \alpha_{B, A, C} \circ (\sigma_{A, B} \otimes 1_C) , $$ {#eq:mcc-hexagon}
$$ \alpha^{-1}_{C, A, B} \circ \sigma_{A \otimes B, C} \circ \alpha^{-1}_{A, B, C} = (\sigma_{A, C} \otimes 1_B) \circ \alpha^{-1}_{A, C, B} \circ (1_A \otimes \sigma_{B, C}) . $$
È una **categoria monoidale simmetrica** quando inoltre $\sigma_{B, A} \circ \sigma_{A, B} = 1_{A \otimes B}$ per tutti $A$ e $B$.
:::

::: lean def:mcc-braided
:::

Il primo esagono confronta due modi di spostare $A$ verso destra: oltre $B \otimes C$ in un solo passo oppure oltre $B$ e poi oltre $C$ (@fig:mcc-hexagon). Il secondo fa lo stesso per $C$ che si muove verso sinistra. In una categoria monoidale simmetrica il secondo esagono segue dal primo, poiché $\sigma_{A, B}$ è l'inverso di $\sigma_{B, A}$. Se omettiamo gli associatori, come consente il teorema di coerenza, gli esagoni si scrivono
$$ \sigma_{A, B \otimes C} = (1_B \otimes \sigma_{A, C}) \circ (\sigma_{A, B} \otimes 1_C) , \qquad \sigma_{A \otimes B, C} = (\sigma_{A, C} \otimes 1_B) \circ (1_A \otimes \sigma_{B, C}) . $$

Seguono quattro esempi.

1. *Prodotti.* In una categoria con prodotti finiti, lo scambio $\sigma = \langle \pi_2, \pi_1 \rangle \colon A \times B \to B \times A$ è una simmetria. Entrambi i membri dell'@eq:mcc-hexagon sono morfismi $(A \times B) \times C \to B \times (C \times A)$ le cui componenti sono le proiezioni su $B$, $C$ e $A$, quindi sono uguali, e $\sigma \circ \sigma$ ha le componenti dell'identità. Quindi $\mathsf{Set}$, $\mathsf{Top}$ e $\mathsf{Cat}$ sono categorie monoidali simmetriche.
2. *Spazi vettoriali.* In $(\mathsf{Vect}_K, \otimes, K)$ lo scambio $v \otimes w \mapsto w \otimes v$ è una simmetria, come si verifica sui tensori puri.
3. *Un monoide commutativo.* Nella categoria monoidale discreta di un monoide $M$, un intreccio è l'identità $1_{m n} \colon m n \to n m$. Esiste esattamente quando $M$ è commutativo, e allora è una simmetria.
4. *Spazi vettoriali graduati.* La regola dei segni della @prop:mcc-graded-symmetric dà una simmetria che non è lo scambio.

Gli endofuntori di $\mathsf{Set}$ non hanno intreccio, poiché $F \circ G$ e $G \circ F$ non sono necessariamente isomorfi (@sec:mcc-opening).

::: figure fig:mcc-hexagon {fig=f6-mcc-hexagon width=0.95}
Il primo esagono di un intreccio, e i segni della regola dei segni sugli spazi vettoriali graduati. A sinistra: i due cammini da $(A \otimes B) \otimes C$ a $B \otimes (C \otimes A)$, scrivendo $A B$ per $A \otimes B$, sono uguali. Il cammino superiore sposta $A$ oltre $B \otimes C$ in un solo passo, e quello inferiore sposta $A$ oltre $B$ e poi oltre $C$. A destra: per vettori omogenei $a$, $b$ e $c$ di gradi $|a|$, $|b|$ e $|c|$, il cammino superiore moltiplica $a \otimes b \otimes c$ per $(-1)^{|a| (|b| + |c|)}$ e quello inferiore per $(-1)^{|a| |b|} (-1)^{|a| |c|}$. La tabella elenca entrambi i segni per le otto scelte dei gradi. Il programma verifica entrambi gli esagoni e $\sigma \circ \sigma = 1$ come matrici di permutazione segnate su tutte le terne di spazi graduati di dimensione al massimo $2$.
:::

## Spazi vettoriali graduati

Uno spazio vettoriale graduato è uno spazio vettoriale $V$ con una decomposizione $V = V_0 \oplus V_1$. I vettori di $V_0$ sono pari e quelli di $V_1$ sono dispari. Un vettore in $V_0$ o in $V_1$ è omogeneo, e il suo grado $|v|$ è $0$ oppure $1$. Un morfismo di spazi graduati è un'applicazione lineare $f$ con $f(V_0) \subseteq W_0$ e $f(V_1) \subseteq W_1$. Il prodotto tensoriale $V \otimes W$ è graduato da
$$ (V \otimes W)_0 = (V_0 \otimes W_0) \oplus (V_1 \otimes W_1) , \qquad (V \otimes W)_1 = (V_0 \otimes W_1) \oplus (V_1 \otimes W_0) , $$
così che $|v \otimes w| = |v| + |w|$ modulo $2$. Il campo $K$ è graduato con $K_1 = 0$. L'associatore e gli unitori di $\mathsf{Vect}_K$ conservano i gradi, quindi gli spazi vettoriali graduati formano una categoria monoidale.

::: proposition prop:mcc-graded-symmetric (La regola dei segni) {lean="none: this library has not stated the hexagon identities yet"}
Sia $K$ un campo. Sugli spazi vettoriali graduati su $K$, le applicazioni lineari
$$ \sigma_{V, W}(v \otimes w) = (-1)^{|v| |w|} \, w \otimes v $$
per $v$ e $w$ omogenei formano una simmetria. Se la caratteristica di $K$ non è $2$, questa simmetria non è lo scambio.
:::

::: proof
Su $V_i \otimes W_j$ l'applicazione $\sigma$ è $(-1)^{i j}$ volte lo scambio, quindi è lineare, conserva il grado ed è un isomorfismo. Per i morfismi $f$ e $g$, $\sigma((f \otimes g)(v \otimes w)) = (-1)^{|f(v)| |g(w)|} g(w) \otimes f(v)$, e $|f(v)| = |v|$ e $|g(w)| = |w|$ quando questi vettori non sono $0$. Quindi $\sigma$ è naturale. Nell'@eq:mcc-hexagon, gli associatori mandano tensori puri in tensori puri con gli stessi fattori. Su $(a \otimes b) \otimes c$ con fattori omogenei, il membro di sinistra dà il segno $(-1)^{|a| (|b| + |c|)}$, poiché $|b \otimes c| = |b| + |c|$. Il membro di destra dà $(-1)^{|a| |b|} (-1)^{|a| |c|}$, lo stesso segno. Il secondo esagono dà $(-1)^{(|a| + |b|) |c|}$ su entrambi i membri nello stesso modo. Infine $\sigma \circ \sigma$ moltiplica $v \otimes w$ per $(-1)^{2 |v| |w|} = 1$. Per un vettore dispari $v \ne 0$, $\sigma(v \otimes v) = -v \otimes v$, che non è $v \otimes v$ quando $2 \ne 0$ in $K$.
:::

Il funtore dimenticante dagli spazi graduati a $\mathsf{Vect}_K$ è monoidale forte, con identità come $\varphi$ e $\varphi_0$. Non manda la regola dei segni nello scambio. Lo scambio è anche una simmetria degli spazi graduati, quindi una categoria monoidale ha due simmetrie diverse.

## Intrecci come matrici

Il pacchetto `monoidal` memorizza uno spazio graduato mediante la lista dei gradi dei suoi vettori di base. La funzione `Braid` costruisce la matrice di $\sigma_{U, V}$: manda $e_i \otimes f_k$, nella posizione $i n + k$, in $\pm f_k \otimes e_i$, nella posizione $k m + i$, con segno $-1$ quando entrambi i vettori sono dispari.

```go file=examples/F6/monoidal/monoidal.go region=swap
m, n := u.Dim(), v.Dim()
perm := make([]int, m*n)
sign := make([]int64, m*n)
for i := 0; i < m; i++ {
    for k := 0; k < n; k++ {
        perm[i*n+k] = k*m + i // e_i ⊗ f_k goes to f_k ⊗ e_i
        sign[i*n+k] = 1
        if u[i] == 1 && v[k] == 1 { // two odd vectors pass each other
            sign[i*n+k] = -1
        }
    }
}
```

Poiché gli associatori sono matrici identità, la funzione `Hexagons` verifica le due forme brevi degli esagoni qui sopra con l'@alg:mcc-kronecker, su tutte le terne di spazi graduati di dimensione al massimo $2$.

## Trecce

Un intreccio non è necessariamente una simmetria. Su $n$ fili, il gruppo delle trecce $B_n$ ha generatori $s_1, \dots, s_{n - 1}$, dove $s_i$ fa passare il filo $i$ sopra il filo $i + 1$, e le relazioni $s_i s_{i + 1} s_i = s_{i + 1} s_i s_{i + 1}$ e $s_i s_j = s_j s_i$ per $|i - j| \ge 2$. Le trecce formano una categoria monoidale intrecciata stretta con i numeri naturali come oggetti, il gruppo $B_n$ come morfismi $n \to n$, e nessun morfismo tra numeri diversi. Il prodotto mette due trecce affiancate, e $\sigma_{1, 1} = s_1$. Qui $s_1 \circ s_1$ non è l'identità, poiché $B_2$ è ciclico infinito. In una categoria monoidale intrecciata qualsiasi, $B_n$ agisce su $A \otimes \cdots \otimes A$ con $n$ fattori, e in una simmetrica l'azione si fattorizza attraverso il gruppo simmetrico $S_n$.

::: check chk:mcc-braided
1. Verifica il primo esagono in $(\mathsf{Set}, \times, 1)$ sull'elemento $((a, b), c)$.
2. Negli spazi graduati, sia $u$ pari e $v$ e $w$ dispari. Calcola $\sigma(u \otimes v)$, $\sigma(v \otimes w)$ e $\sigma(v \otimes (u \otimes w))$.
3. In $(\mathsf{Set}, \times, 1)$, dimostra che $\sigma_{1, A} = \rho_A^{-1} \circ \lambda_A$.
:::
