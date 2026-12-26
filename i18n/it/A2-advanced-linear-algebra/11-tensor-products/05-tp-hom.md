---
title: Le applicazioni come tensori
source: content/A2-advanced-linear-algebra/11-tensor-products/05-tp-hom.md
source_hash: "9b52c847"
translator: agent
reviewed_by: ""
---

Il prodotto esterno $w a^{\mathsf T}$ di una colonna $w$ e una riga $a^{\mathsf T}$ è l'applicazione lineare $v \mapsto (a^{\mathsf T} v) w$, e la riga è un funzionale lineare. Questa sezione mostra che ogni applicazione lineare è una somma di prodotti di questo tipo e interpreta la traccia e la composizione come operazioni sui tensori.

## Applicazioni lineari da tensori

Siano $V$ e $W$ spazi vettoriali su $F$, e sia $V^{*}$ lo spazio duale di $V$ (@def:dual-space). Per $\alpha \in V^{*}$ e $w \in W$, l'applicazione $v \mapsto \alpha(v) w$ è lineare da $V$ a $W$, e la sua immagine è la retta per $w$ quando $\alpha \ne 0$ e $w \ne 0$. Essa dipende bilinearmente dalla coppia $(\alpha, w)$. Per la proprietà universale esiste una sola applicazione lineare
$$ \Phi : V^{*} \otimes W \to \operatorname{Hom}(V, W), \qquad \Phi(\alpha \otimes w)(v) = \alpha(v)\, w. $$ {#eq:tp-hom-map}

::: theorem thm:tp-hom (Le applicazioni lineari sono tensori)
Se $V$ e $W$ sono a dimensione finita, l'applicazione $\Phi$ dell'@eq:tp-hom-map è un isomorfismo $V^{*} \otimes W \cong \operatorname{Hom}(V, W)$.
:::

::: proof
Siano $e_1, \dots, e_n$ una base di $V$ con base duale $\varepsilon_1, \dots, \varepsilon_n$ (@thm:dual-basis), e $f_1, \dots, f_m$ una base di $W$. Per il @thm:tp-basis i tensori $\varepsilon_j \otimes f_i$ formano una base di $V^{*} \otimes W$. L'applicazione $\Phi(\varepsilon_j \otimes f_i)$ manda $e_j$ in $f_i$ e gli altri $e_k$ in 0, quindi la sua matrice è la matrice $E_{ij}$ con un solo 1 in posizione $(i, j)$. Queste $mn$ matrici formano una base delle matrici di dimensione $m \times n$, quindi le applicazioni $\Phi(\varepsilon_j \otimes f_i)$ formano una base di $\operatorname{Hom}(V, W)$. Un'applicazione lineare che manda una base in una base è un isomorfismo.
:::

::: lean thm:tp-hom
:::

La dimostrazione dice anche come tornare indietro. Un'applicazione $T$ con matrice $[a_{ij}]$ nelle due basi è
$$ T = \Phi\Bigl(\sum_{i, j} a_{ij}\, \varepsilon_j \otimes f_i\Bigr). $$ {#eq:tp-hom-coordinates}

Il teorema non vale in dimensione infinita. L'applicazione $\Phi$ è ancora iniettiva, ma una somma finita $\sum_k \alpha_k \otimes w_k$ dà un'applicazione la cui immagine è contenuta nel sottospazio generato dai $w_k$, cioè un'applicazione di rango finito. L'applicazione identità di $F[x]$ ha rango infinito, quindi non appartiene all'immagine di $\Phi$.

Il rango di un tensore in $V^{*} \otimes W$ acquista ora un significato per le applicazioni. Un tensore $\sum_{k=1}^{r} \alpha_k \otimes w_k$ determina un'applicazione la cui immagine è contenuta nel sottospazio generato da $w_1, \dots, w_r$. Per la @prop:tp-rank-matrix e l'@eq:tp-hom-coordinates, il rango tensoriale di $\Phi^{-1}(T)$ è il rango della matrice di $T$, cioè il [[rank-of-map|rango]] di $T$. Quindi un'applicazione di rango $r$ è una somma di $r$ applicazioni di rango 1,
$$ T v = \alpha_1(v) w_1 + \dots + \alpha_r(v) w_r, $$
e non è possibile usare meno termini. Per le matrici reali la decomposizione ai valori singolari $A = \sum_k \sigma_k u_k v_k^{\mathsf T}$ di A1 (@thm:svd) è una somma di questo tipo, con $u_k$ e $v_k$ ortonormali.

## Contrazione

Un tensore in $V^{*} \otimes V$ ha un posto per un funzionale lineare e un posto per un vettore, e il funzionale può assorbire il vettore. L'applicazione bilineare $(\alpha, v) \mapsto \alpha(v)$ dà un'applicazione lineare su $V^{*} \otimes V$.

::: definition def:tp-contraction (Contrazione)
La **contrazione tensoriale** di $V^{*} \otimes V$ è l'applicazione lineare $c : V^{*} \otimes V \to F$ con $c(\alpha \otimes v) = \alpha(v)$. Più in generale, in un prodotto tensoriale di più fattori che contiene $V^{*}$ e $V$, la contrazione di questi due fattori applica $c$ a essi e non cambia gli altri fattori.
:::

::: lean def:tp-contraction
:::

Su un operatore $T$ di $V$, letto come tensore tramite il @thm:tp-hom, la contrazione dà un numero familiare.

::: proposition prop:tp-trace-contraction (La traccia è una contrazione)
Sia $V$ a dimensione finita e sia $T \in \operatorname{End}(V)$. Allora $\operatorname{tr} T = c(\Phi^{-1}(T))$.
:::

::: proof
Scegliamo una base $e_1, \dots, e_n$ di $V$ e sia $[a_{ij}]$ la matrice di $T$. Per l'@eq:tp-hom-coordinates con $f_i = e_i$ si ha $\Phi^{-1}(T) = \sum_{i, j} a_{ij}\, \varepsilon_j \otimes e_i$, e
$$ c\Bigl(\sum_{i, j} a_{ij}\, \varepsilon_j \otimes e_i\Bigr) = \sum_{i, j} a_{ij}\, \varepsilon_j(e_i) = \sum_i a_{ii} = \operatorname{tr} T. $$
:::

::: lean prop:tp-trace-contraction
:::

La contrazione $c$ e l'applicazione $\Phi$ sono definite senza basi, quindi questo dà la traccia di un operatore senza alcuna scelta di base. In A1 quella indipendenza richiedeva la regola $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ (@prop:similar-trace).

Anche la composizione di applicazioni è una contrazione. Prendiamo $\alpha \otimes w \in V^{*} \otimes W$ e $\gamma \otimes u \in W^{*} \otimes U$. Allora
$$ \Phi(\gamma \otimes u) \circ \Phi(\alpha \otimes w) \colon v \mapsto \gamma(\alpha(v) w)\, u = \gamma(w)\, \alpha(v)\, u, $$
quindi la composta è $\Phi(\gamma(w)\, \alpha \otimes u)$. Il funzionale lineare $\gamma$ della seconda applicazione ha assorbito il vettore $w$ della prima. Per linearità, la composizione è la contrazione dei fattori centrali $W$ e $W^{*}$ in $V^{*} \otimes W \otimes W^{*} \otimes U$.

In coordinate, una contrazione è una somma su un indice ripetuto: $\operatorname{tr} A = \sum_i a_{ii}$ e $(AB)_{ik} = \sum_j a_{ij} b_{jk}$. La @fig:tp-contraction mostra le stesse operazioni in forma grafica, come si disegnano in fisica quantistica e nell'apprendimento automatico. Un tensore è una scatola con un filo per ogni posto, e una contrazione unisce due fili.

::: figure fig:tp-contraction {fig=a2-tp-contraction width=1}
Tensori come scatole e fili. (a) Un'applicazione $T : V \to W$ come tensore in $V^{*} \otimes W$, con un filo $V$ in ingresso e un filo $W$ in uscita. (b) La composta $ST$: il filo $W$ di $T$ entra in $S$, e così si contrae il posto $W$ di $T$ con il posto $W^{*}$ di $S$. (c) La traccia di $T \in \operatorname{End}(V)$: il filo in uscita è unito al filo in ingresso, non resta nessun filo libero e il risultato è un numero.
:::

La parte (c) della figura dà una dimostrazione di $\operatorname{tr}(ST) = \operatorname{tr}(TS)$ per $S : W \to V$ e $T : V \to W$: entrambi sono il circuito chiuso attraverso le due scatole, letto da punti di partenza diversi. L'@exr:tp-trace-cyclic chiede la stessa dimostrazione in simboli.

::: check chk:tp-hom
1. Quale matrice è $\Phi(\varepsilon_1 \otimes e_2 + \varepsilon_2 \otimes e_2)$ per $V = W = F^2$ con la base canonica?
2. Calcola $c\bigl((\varepsilon_1 + 2\varepsilon_2) \otimes (3e_1 - e_2)\bigr)$.
3. Qual è il rango del tensore $\Phi^{-1}(I_n)$ in $V^{*} \otimes V$ per $V = F^n$?
:::
