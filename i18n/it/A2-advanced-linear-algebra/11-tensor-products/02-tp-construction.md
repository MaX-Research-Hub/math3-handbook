---
title: Il prodotto tensoriale
source: content/A2-advanced-linear-algebra/11-tensor-products/02-tp-construction.md
source_hash: "2375812c"
translator: agent
reviewed_by: ""
---

Il prodotto esterno della sezione precedente risolve il problema per $F^m$ e $F^n$, ma usa le coordinate. Ora enunciamo la proprietà che desideriamo, senza basi, e poi costruiamo uno spazio che la possieda.

::: definition def:tp-tensor-product (Prodotto tensoriale)
Siano $V$ e $W$ spazi vettoriali su $F$. Un **prodotto tensoriale** di $V$ e $W$ è uno spazio vettoriale $V \otimes W$ dotato di un'applicazione bilineare $V \times W \to V \otimes W$, scritta $(v, w) \mapsto v \otimes w$, con la seguente proprietà. Per ogni spazio vettoriale $U$ e ogni applicazione bilineare $\beta : V \times W \to U$ esiste esattamente un'applicazione lineare $\tilde\beta : V \otimes W \to U$ tale che
$$ \tilde\beta(v \otimes w) = \beta(v, w) \quad \text{per ogni } v \in V, \ w \in W. $$ {#eq:tp-universal}
Gli elementi di $V \otimes W$ si chiamano tensori.
:::

::: lean def:tp-tensor-product
:::

Questa è una proprietà universale, come per lo spazio quoziente nel Capitolo 2: lo spazio è descritto dalle applicazioni che partono da esso. L'applicazione bilineare $\otimes$ è l'applicazione bilineare più generale su $V \times W$, nel senso che ogni altra si fattorizza attraverso di essa.

::: theorem thm:tp-universal (Il prodotto tensoriale esiste ed è unico)
Siano $V$ e $W$ spazi vettoriali su $F$.

1. Esiste un prodotto tensoriale di $V$ e $W$.
2. Se $(T, \otimes)$ e $(T', \otimes')$ sono due prodotti tensoriali di $V$ e $W$, esiste esattamente un'applicazione lineare $\varphi : T \to T'$ tale che $\varphi(v \otimes w) = v \otimes' w$ per ogni $v$ e $w$, e $\varphi$ è un isomorfismo.
:::

::: proof
*Unicità.* La proprietà universale di $T$, applicata all'applicazione bilineare $\otimes'$, fornisce un'applicazione lineare $\varphi : T \to T'$ con $\varphi(v \otimes w) = v \otimes' w$, e la proprietà di $T'$ fornisce un'applicazione lineare $\psi$ nella direzione opposta. La composizione $\psi \circ \varphi$ e l'identità di $T$ mandano entrambe $v \otimes w$ in $v \otimes w$, quindi per l'unicità nella proprietà universale di $T$ sono uguali. L'@exr:tp-unique ti chiede di completare questo ragionamento.

*Esistenza.* Sia $E$ lo spazio vettoriale con un vettore di base $\delta_{(v, w)}$ per ogni coppia $(v, w) \in V \times W$. I suoi elementi sono le somme finite $\sum_k c_k \delta_{(v_k, w_k)}$, e due somme di questo tipo sono uguali solo quando hanno gli stessi coefficienti per ogni coppia. Sia $R$ il sottospazio di $E$ generato da tutti i vettori delle quattro forme
$$ \delta_{(v + v', w)} - \delta_{(v, w)} - \delta_{(v', w)}, \quad \delta_{(cv, w)} - c\,\delta_{(v, w)}, \quad \delta_{(v, w + w')} - \delta_{(v, w)} - \delta_{(v, w')}, \quad \delta_{(v, cw)} - c\,\delta_{(v, w)}. $$
Poniamo $T = E / R$ (@def:quo-quotient-space) e sia $v \otimes w$ la classe di $\delta_{(v, w)}$. L'applicazione $\otimes$ è bilineare perché $R$ contiene le quattro differenze: per esempio $(v + v') \otimes w - v \otimes w - v' \otimes w$ è la classe di un elemento di $R$, che è zero.

Sia $\beta : V \times W \to U$ bilineare. Per il @thm:fld-free-on-basis esiste esattamente un'applicazione lineare $L : E \to U$ con $L(\delta_{(v, w)}) = \beta(v, w)$. Poiché $\beta$ è bilineare, $L$ manda a zero ciascuno dei quattro tipi di generatori di $R$, quindi $L$ si annulla su $R$. Per la proprietà universale del quoziente (@thm:quo-universal) esiste un'applicazione lineare $\tilde\beta : T \to U$ con $\tilde\beta(v \otimes w) = L(\delta_{(v, w)}) = \beta(v, w)$. È l'unica: i vettori $\delta_{(v, w)}$ generano $E$, quindi le loro classi $v \otimes w$ generano $T$, e un'applicazione lineare è determinata dai suoi valori su un insieme generatore.
:::

::: lean thm:tp-universal
:::

Per la parte di unicità, possiamo parlare del prodotto tensoriale, e scriviamo $V \otimes W$ per uno qualsiasi degli spazi con tale proprietà. Lo spazio $E$ della dimostrazione è enorme: per $V = W = \mathbb{R}^2$ ha un vettore di base per ogni coppia di punti del piano. La costruzione si usa una sola volta, per sapere che lo spazio esiste. Da lì in poi usiamo solo la proprietà universale e la base del @thm:tp-basis.

Quando il campo è rilevante scriviamo $V \otimes_F W$. Questo accade nella @sec:tp-extension, dove $\mathbb{C}$ è uno spazio vettoriale su $\mathbb{R}$ e su $\mathbb{C}$, e i due prodotti tensoriali sono diversi.

## Tensori puri

::: definition def:tp-pure-tensor (Tensore puro)
Un tensore della forma $v \otimes w$ con $v \in V$ e $w \in W$ è un **tensore puro**. Altri libri lo chiamano tensore semplice o decomponibile.
:::

::: lean def:tp-pure-tensor
:::

Poiché $\otimes$ è bilineare, i tensori puri soddisfano le regole
$$ (v + v') \otimes w = v \otimes w + v' \otimes w, \qquad v \otimes (w + w') = v \otimes w + v \otimes w', \qquad (cv) \otimes w = c\,(v \otimes w) = v \otimes (cw), $$
e in particolare $0 \otimes w = v \otimes 0 = 0$. L'ultima parte della dimostrazione dell'esistenza mostra che i tensori puri generano $V \otimes W$. Poiché un multiplo di un tensore puro è puro, questo significa:

::: proposition prop:tp-sum-of-pure (Ogni tensore è una somma di tensori puri)
Ogni elemento di $V \otimes W$ è una somma finita $v_1 \otimes w_1 + \dots + v_r \otimes w_r$ di tensori puri.
:::

::: proof
I tensori puri generano $V \otimes W$, quindi ogni tensore è una combinazione $\sum_k c_k (v_k \otimes w_k)$, e $c_k(v_k \otimes w_k) = (c_k v_k) \otimes w_k$ è puro.
:::

::: lean prop:tp-sum-of-pure
:::

::: pitfall pit:tp-not-pure (Non ogni tensore è puro)
Una somma di tensori puri in generale non è pura. In $F^2 \otimes F^2$ il tensore $e_1 \otimes e_1 + e_2 \otimes e_2$ non è della forma $v \otimes w$; la @sec:tp-bases lo dimostra con il rango di una matrice. Alcune somme invece si riducono: $e_1 \otimes e_1 + e_1 \otimes e_2 = e_1 \otimes (e_1 + e_2)$. Inoltre un tensore può essere scritto in molti modi come somma di tensori puri, e nessuno di questi è preferibile agli altri.
:::

::: pitfall pit:tp-well-defined (Definire applicazioni tramite applicazioni bilineari)
«L'applicazione lineare con $v \otimes w \mapsto v$» non esiste come applicazione $V \otimes W \to V$ con $W \ne 0$: prendi $w \ne 0$, allora $(2v) \otimes w = v \otimes (2w)$, ma la formula dà $2v$ per il membro di sinistra e $v$ per quello di destra. Il modo sicuro è sempre lo stesso. Scrivi un'applicazione $\beta$ sulle coppie $(v, w)$, verifica che $\beta$ sia bilineare, e lascia che la proprietà universale fornisca l'applicazione lineare $\tilde\beta$ con $\tilde\beta(v \otimes w) = \beta(v, w)$.
:::

Ecco il modo sicuro all'opera sull'esempio più semplice.

::: example ex:tp-f-tensor-v (Un prodotto tensoriale con il campo)
Lo spazio $F \otimes V$ è isomorfo a $V$, tramite $c \otimes v \mapsto cv$. L'applicazione $(c, v) \mapsto cv$ da $F \times V$ a $V$ è bilineare, quindi esiste un'applicazione lineare $\mu : F \otimes V \to V$ con $\mu(c \otimes v) = cv$. Nella direzione opposta, $\nu(v) = 1 \otimes v$ è lineare, perché $\otimes$ è lineare nel secondo argomento. Allora $\mu(\nu(v)) = \mu(1 \otimes v) = v$, e $\nu(\mu(c \otimes v)) = 1 \otimes cv = c \otimes v$. Poiché i tensori puri generano $F \otimes V$, la composizione $\nu \circ \mu$ è l'identità, e $\mu$ è un isomorfismo con inversa $\nu$.
:::

::: check chk:tp-construction
1. Scrivi $(2e_1 + e_2) \otimes (e_1 - e_2)$ come combinazione dei quattro tensori $e_i \otimes e_j$ in $F^2 \otimes F^2$.
2. Il tensore $3e_1 \otimes e_2 + 6 e_2 \otimes e_2$ è puro? Se sì, scrivilo come $v \otimes w$.
3. Quale di queste definisce un'applicazione lineare su $V \otimes V$: «$v \otimes w \mapsto v + w$», «$v \otimes w \mapsto w \otimes v$»?
:::
