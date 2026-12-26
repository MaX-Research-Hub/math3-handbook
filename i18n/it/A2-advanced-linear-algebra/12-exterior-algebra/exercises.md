---
title: Esercizi
source: content/A2-advanced-linear-algebra/12-exterior-algebra/exercises.md
source_hash: "d41f7959"
translator: agent
reviewed_by: ""
---

::: exercise exr:wedge-compute {level=1}
Lavora in $\Lambda F^4$ con la base $e_S$.

1. Scrivi $(e_1 + e_2) \wedge (e_3 - e_4)$ nella base di $\Lambda^2 F^4$.
2. Scrivi $(e_1 + 2e_3) \wedge (e_2 + e_3) \wedge (e_1 - e_4)$ nella base di $\Lambda^3 F^4$.
3. Trova $(e_1 + e_2) \wedge (e_1 \wedge e_2 + e_3 \wedge e_4)$.
:::

::: exercise exr:wedge-alternating-check {level=1}
Quali di queste applicazioni sono multilineari, e quali di quelle multilineari sono alternanti? Per un'applicazione che non è alternante, indica degli argomenti che lo mostrano.

1. $(u, v) \mapsto u_1 v_2 - u_2 v_1$ su $F^2 \times F^2$.
2. $(u, v) \mapsto u_1 v_2 + u_2 v_1$ su $F^2 \times F^2$, con $F = \mathbb{R}$.
3. $(A, B) \mapsto AB - BA$ su coppie di matrici $n \times n$.
4. $(u, v, w) \mapsto u \times (v \times w)$ su $(\mathbb{R}^3)^3$.
5. $(p, q) \mapsto p\, q' - p'\, q$ su coppie di polinomi a coefficienti reali, dove $p'$ è la derivata.
:::

::: exercise exr:wedge-dims {level=1}
Sia $\dim V = 6$.

1. Trova $\dim \Lambda^k V$ per $k = 0, \dots, 6$, e $\dim \Lambda V$. Per quale $k$ lo spazio $\Lambda^k V$ ha dimensione massima?
2. Trova $\dim S^2 V$ e $\dim S^3 V$.
3. Verifica che $\dim V \otimes V = \dim S^2 V + \dim \Lambda^2 V$.
:::

::: exercise exr:wedge-independence-test {level=1}
In $\mathbb{R}^4$ siano $v_1 = (1, 0, 1, 0)$ e $v_2 = (0, 1, 0, 1)$.

1. Calcola $\omega = v_1 \wedge v_2$.
2. Usa il @cor:wedge-span per stabilire se $(1, 1, 1, 1)$ e $(1, 1, 0, 0)$ appartengono al sottospazio generato da $v_1$ e $v_2$.
:::

::: exercise exr:wedge-cauchy-binet-compute {level=1}
Sia $A = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \end{bmatrix}$ e $B = \begin{bmatrix} 2 & 1 \\ 0 & 1 \\ 1 & 3 \end{bmatrix}$. Calcola $\det(AB)$ direttamente e mediante l'@eq:wedge-cauchy-binet. Che cosa dà la formula per $\det(BA)$?
:::

::: exercise exr:wedge-planes-meet {level=2}
Siano $U$ e $W$ sottospazi di $V$ di dimensioni rispettivamente $k$ ed $l$, e siano $\omega_U$ e $\omega_W$ i prodotti esterni di basi di $U$ e di $W$.

1. Dimostra che $U \cap W = 0$ se e solo se $\omega_U \wedge \omega_W \ne 0$.
2. In $F^4$, stabilisci se il piano $U$ generato da $e_1 + e_2$ e $e_3 + e_4$ interseca il piano generato da $e_1 + e_3$ e $e_2 + e_4$ in un vettore non nullo, e lo stesso per il piano generato da $e_1$ ed $e_3$.
3. Dimostra che i piani in $F^4$ che intersecano $U$ in un vettore non nullo hanno coordinate di Plücker che soddisfano un'equazione lineare, e trova tale equazione.
:::

::: exercise exr:wedge-lagrange {level=2}
1. Dimostra l'identità di Lagrange @eq:wedge-lagrange per $u, v \in \mathbb{R}^n$ sviluppando entrambi i membri.
2. Deduci la disuguaglianza di Cauchy-Schwarz $|\langle u, v \rangle| \le |u|\, |v|$, con uguaglianza se e solo se $u$ e $v$ sono dipendenti.
3. Per $n = 3$, deduci $|u \times v|^2 = |u|^2 |v|^2 - \langle u, v \rangle^2$.
:::

::: exercise exr:wedge-hodge-r4 {level=2}
Sia $V = \mathbb{R}^4$ con il prodotto scalare standard e l'orientazione standard.

1. Trova $\star e_S$ per i sei insiemi $S$ con due elementi.
2. Dimostra che $\star \star = \mathrm{id}$ su $\Lambda^2 \mathbb{R}^4$, e trova basi dei due autospazi di $\star$, relativi agli autovalori $1$ e $-1$.
3. Dimostra che $\omega \wedge \omega = \langle \omega, \star \omega \rangle \, \mathrm{vol}$ per $\omega \in \Lambda^2 \mathbb{R}^4$. Deduci che un $\omega$ non nullo con $\star \omega = \omega$ non è decomponibile.
:::

::: exercise exr:wedge-symmetric-construction {level=2}
Sia $B_k$ il sottospazio di $V^{\otimes k}$ generato dalle differenze di due tensori puri che differiscono per lo scambio di due fattori.

1. Dimostra che $V^{\otimes k} / B_k$, con $v_1 \cdots v_k$ la classe di $v_1 \otimes \dots \otimes v_k$, è una potenza simmetrica di $V$.
2. Per $V = F^2$ e $k = 2$, trova una base di $B_2$ e verifica che $\dim V^{\otimes 2} / B_2 = 3$.
:::

::: exercise exr:wedge-plucker-proof {level=2}
Completa la dimostrazione del @thm:wedge-decomposable. Estendi i coefficienti ponendo $p_{ji} = -p_{ij}$ e $p_{ii} = 0$, e poni $R(a, b, c, d) = p_{ab}\, p_{cd} - p_{ac}\, p_{bd} + p_{ad}\, p_{bc}$.

1. Per $\omega = u \wedge v$, mostra che i dodici termini di $R(a, b, c, d)$ si annullano a coppie.
2. Mostra che $R$ cambia per il segno della permutazione quando si permutano i suoi quattro indici.
3. Supponi valide tutte le relazioni, $p_{ab} = 1$, e siano $u$ e $v$ come nella dimostrazione. Mostra che $u \wedge v = \omega$.
4. Mostra che il coefficiente di $e_a \wedge e_b \wedge e_c \wedge e_d$ in $\omega \wedge \omega$ è $2 R(a, b, c, d)$ per $a < b < c < d$.
:::

::: exercise exr:wedge-inner-proof {level=2}
Scrivi la dimostrazione della @prop:wedge-inner. Mostra che la forma $B$ è simmetrica, che $B(e_S, e_T)$ vale 1 per $S = T$ e 0 altrimenti, e concludi che $B$ è definita positiva.
:::

::: exercise exr:wedge-hodge-unique {level=2}
Sia $\gamma \in \Lambda^{n-k} V$ con $\alpha \wedge \gamma = 0$ per ogni $\alpha \in \Lambda^k V$. Dimostra che $\gamma = 0$, e deduci la parte di unicità della @prop:wedge-hodge-exists.
:::

::: exercise exr:wedge-lean-finrank {level=2 lean=true}
In Mathlib la potenza esterna è `⋀[R]^n M`, e `exteriorPower.finrank_eq` afferma che la sua `finrank` è `(finrank R M).choose n`.

1. Enuncia e dimostra in Lean che `Module.finrank ℚ (⋀[ℚ]^2 (Fin 4 → ℚ)) = 6`.
2. Quale parte del @thm:wedge-basis viene controllata così?
:::

::: lean exr:wedge-lean-finrank
:::

::: exercise exr:wedge-lean-dependent {level=2 lean=true}
In Mathlib un'applicazione alternante dei vettori $v : \iota \to M$ è un termine di `M [⋀^ι]→ₗ[R] N`. Trova il lemma `AlternatingMap.map_linearDependent` e usalo per dimostrare: se `f : M [⋀^Fin 3]→ₗ[ℚ] N` e `¬ LinearIndependent ℚ v`, allora `f v = 0`. Quale parte della @prop:wedge-alternating-rules è questa?
:::

::: lean exr:wedge-lean-dependent
:::

::: exercise exr:wedge-go-volume {level=2 compute=true}
Usa il pacchetto `examples/A2/exterior`.

1. Scrivi un test che estrae tre vettori casuali di $\mathbb{R}^5$ e confronta `Norm(WedgeVectors(u, v, w))` con `GramVolume(u, v, w)`. Quanto è grande la differenza per elementi di modulo 1, e per elementi di modulo $10^6$?
2. Estrai due vettori casuali di $\mathbb{R}^4$ e valuta `PluckerRelation` sulle loro coordinate di Plücker. Dovrebbe dare 0; quanto si discosta da 0?
:::

::: exercise exr:wedge-n-minus-one {level=3}
Sia $\dim V = n$. Dimostra che ogni elemento di $\Lambda^{n-1} V$ è decomponibile. (Per $n = 3$ ciò afferma che ogni 2-vettore nello spazio è il prodotto esterno di due vettori, quindi rappresenta un parallelogramma.) Suggerimento: per $\omega \in \Lambda^{n-1} V$ sia $\varphi_\omega$ il funzionale lineare definito da $v \wedge \omega = \varphi_\omega(v)\, e_1 \wedge \dots \wedge e_n$. Mostra che l'applicazione $\omega \mapsto \varphi_\omega$ è un isomorfismo $\Lambda^{n-1} V \to V^*$.
:::

::: exercise exr:wedge-charpoly {level=3}
Sia $A$ una matrice $n \times n$.

1. Mostra che gli elementi diagonali di $C_k(A)$ sono i minori principali $\det A[S, S]$, quindi $\operatorname{tr} C_k(A)$ è la loro somma.
2. Dimostra che $\det(tI - A) = \sum_{k=0}^{n} (-1)^k \operatorname{tr} C_k(A) \; t^{n-k}$, con $C_0(A) = [1]$.
3. Se $A$ è triangolare con diagonale $\lambda_1, \dots, \lambda_n$, mostra che $\operatorname{tr} C_k(A)$ è la somma dei prodotti $\lambda_{s_1} \cdots \lambda_{s_k}$ sugli insiemi $S$ con $k$ elementi.
:::

::: exercise exr:wedge-compound-det {level=3}
Sia $A$ una matrice complessa $n \times n$ e $1 \le k \le n$. Dimostra che $\det C_k(A) = (\det A)^{\binom{n-1}{k-1}}$. Verifica il risultato sulla @fig:wedge-compound. Suggerimento: per il @thm:inv-triangularization, $A = P T P^{-1}$ con $T$ triangolare superiore, e $C_k$ rispetta i prodotti. Mostra che $C_k(T)$ è triangolare superiore quando gli insiemi $S$ sono in ordine lessicografico.
:::

::: exercise exr:wedge-forms-r3 {level=4 source=flanders1963}
Una forma differenziale di grado $k$ su $\mathbb{R}^3$ è un campo $\omega(x) = \sum_S f_S(x)\, dx_S$ di elementi di $\Lambda^k (\mathbb{R}^3)^*$ i cui coefficienti sono funzioni lisce, e la derivata esterna è $d\omega = \sum_S \sum_i \partial_i f_S \, dx_i \wedge dx_S$. Leggi i primi capitoli del libro di Flanders e mostra che:

1. Con la corrispondenza $f\, dx_1 + g\, dx_2 + h\, dx_3 \leftrightarrow (f, g, h)$ e la stella di Hodge, $d$ sulle forme di grado 0, 1 e 2 diventa rispettivamente il gradiente, il rotore (curl) e la divergenza.
2. $d(d\omega) = 0$ per ogni forma, e ciò dà $\operatorname{curl} \operatorname{grad} = 0$ e $\operatorname{div} \operatorname{curl} = 0$.
:::

## Parliamone

- Spiega a un amico perché $u \wedge v$ in $\mathbb{R}^3$ contiene la stessa informazione del prodotto vettoriale $u \times v$, e perché solo il prodotto esterno ha senso in $\mathbb{R}^4$. Usa la @fig:wedge-hodge e il @pit:wedge-cross-only-3.
- A1 ha definito il determinante con tre regole e ha dimostrato la regola del prodotto con le matrici elementari. Questo capitolo lo ha definito mediante l'azione su $\Lambda^n V$. Rifletti su quale definizione insegneresti per prima e cosa rende facile ciascuna.
- Piccolo progetto: costruisci un modello cartaceo di un parallelogramma nello spazio e delle sue tre ombre, come nella @fig:wedge-projections, e verifica con un righello che $|u \wedge v|^2 = \sum_{i<j} p_{ij}^2$.
