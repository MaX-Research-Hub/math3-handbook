---
title: Esercizi
source: content/F5-computability/11-turing-degrees/exercises.md
source_hash: "26e22e55"
translator: agent
reviewed_by: ""
---

::: exercise exr:tdeg-antisymmetric {level=1}
La relazione $\le_m$ è antisimmetrica sugli insiemi, cioè da $A \le_m B$ e $B \le_m A$ segue $A = B$?
:::

::: exercise exr:tdeg-k-join {level=1}
Dimostra che $K \oplus K \equiv_m K$ e che $K \oplus \overline{K}$ non è né r.e. né co-r.e.
:::

::: exercise exr:tdeg-finite-simple {level=1}
Un insieme finito è semplice? Un insieme decidibile con complementare infinito è semplice?
:::

::: exercise exr:tdeg-zero-degree {level=1}
Dimostra che $\emptyset$, $\mathbb{N}$ e i numeri pari appartengono tutti a $\mathbf{0}$, benché i loro m-gradi siano diversi.
:::

::: exercise exr:tdeg-m-not-one {level=2}
Dimostra che $\{ 0 \} \equiv_m \{ 0, 1 \}$ ma non $\{ 0, 1 \} \le_1 \{ 0 \}$. Quindi gli $1$-gradi dividono in più parti alcuni m-gradi.
:::

::: exercise exr:tdeg-diagonal-creative {level=2}
Dimostra che $\{ e : \varphi_e(e) = 0 \}$ è creativo.
:::

::: exercise exr:tdeg-productive {level=2}
Dimostra che $\overline{K}$, $E = \{ e : W_e = \emptyset \}$ e $\mathrm{Tot}$ sono produttivi, usando la @prop:tdeg-k-creative.
:::

::: exercise exr:tdeg-join-lub {level=2}
Dimostra che $\deg(A \oplus B)$ è l'estremo superiore di $\deg(A)$ e $\deg(B)$ tra i gradi di Turing.
:::

::: exercise exr:tdeg-simple-intersection {level=2}
Siano $S_1$ e $S_2$ semplici. Dimostra che $S_1 \cap S_2$ è semplice.
:::

::: exercise exr:tdeg-above-uncountable {level=2}
Dimostra che sopra ogni grado $\mathbf{a}$ c'è una quantità più che numerabile di gradi.
:::

::: exercise exr:tdeg-injury-bound {level=3}
Dimostra che nell'@alg:tdeg-friedberg-muchnik il requisito $R_i$ agisce al massimo $2^i$ volte.
:::

::: exercise exr:tdeg-independent {level=3}
Costruisci insiemi $A_0, A_1, A_2, \dots \le_T \emptyset'$ con $A_i \not\le_T A_j$ per ogni $i \ne j$. Usa estensioni finite con una stringa per ogni insieme.
:::

::: exercise exr:tdeg-relative {level=3}
Dimostra che per ogni insieme $C$ esistono insiemi $A, B$ tali che $C \le_T A$, $C \le_T B$, $A, B \le_T C'$, $A \not\le_T B$ e $B \not\le_T A$.
:::

::: exercise exr:tdeg-effective-inseparable {level=3}
Siano $A = \{ e : \varphi_e(e) = 0 \}$ e $B = \{ e : \varphi_e(e) = 1 \}$. Trova una funzione calcolabile totale $q$ tale che $q(a, b) \notin W_a \cup W_b$ ogni volta che $A \subseteq W_a$, $B \subseteq W_b$ e $W_a \cap W_b = \emptyset$. Deducine di nuovo il @thm:cenum-inseparable.
:::

::: exercise exr:tdeg-post1944 {level=4 source=post1944}
Leggi l'articolo di Post. Egli chiama *ipersemplice* un insieme r.e. $S$ con complementare infinito se non esiste una successione calcolabile di insiemi finiti a due a due disgiunti $D_0, D_1, \dots$ che incontrino tutti $\overline{S}$. Qui un programma sull'ingresso $n$ restituisce la lista di $D_n$. Dimostra che un insieme ipersemplice è semplice. Quali riduzioni di $K$ a un insieme ipersemplice ha escluso Post?
:::

::: exercise exr:tdeg-friedberg1957 {level=4 source=friedberg1957}
Leggi la nota di Friedberg. Confronta la sua costruzione con l'@alg:tdeg-friedberg-muchnik: come sceglie i testimoni e come protegge un calcolo?
:::

::: exercise exr:tdeg-compute {level=2 compute=true}
Usa il pacchetto Go `examples/F5/priority`.

1. Esegui `FriedbergMuchnik(First(50), 300)`. Conta le azioni, trova l'ultima e verifica che nessun requisito sia danneggiato. Spiega perché.
2. Esegila di nuovo con `Wait` davanti a `First(49)`. Quali requisiti sono danneggiati e quante volte?
:::

::: exercise exr:tdeg-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che due funzioni ricorsive parziali $f, g \colon \mathbb{N} \rightharpoonup \mathbb{N}$ sono Turing-equivalenti, `f ≡ᵀ g`, usando `partrec_iff_forall_turingReducible`. Che cosa si può dire sul `TuringDegree` di una funzione ricorsiva parziale?
:::

::: lean exr:tdeg-lean
:::
