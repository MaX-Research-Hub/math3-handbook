---
title: La costruzione
source: content/A6-modules/05-tensor-modules/02-tnsm-construction.md
source_hash: "6ecfe6ca"
translator: agent
reviewed_by: ""
---

## Il gruppo libero e le relazioni

Sia $R$ un anello, $M$ un $R$-modulo destro e $N$ un $R$-modulo sinistro. Come in A2, imponiamo le regole di un'applicazione bilanciata sulle somme formali di coppie.

Sia $F$ il [[free-abelian-group|gruppo abeliano libero]] sull'insieme $M \times N$, cioè il $\mathbb{Z}$-modulo libero (@def:modh-free), con elementi della base $[m, n]$. In $F$, $[m + m', n]$ e $[m, n] + [m', n]$ sono elementi diversi.

Sia $K$ il sottogruppo di $F$ generato da tutti gli elementi
$$ [m + m', n] - [m, n] - [m', n], \qquad [m, n + n'] - [m, n] - [m, n'], \qquad [mr, n] - [m, rn] $$ {#eq:tnsm-relations}
per $m, m' \in M$, $n, n' \in N$ e $r \in R$. Queste sono le tre regole della @def:tnsm-balanced-map, come elementi che devono diventare $0$.

::: definition def:tnsm-tensor-product (Prodotto tensoriale di moduli)
Sia $R$ un anello, $M$ un $R$-modulo destro e $N$ un $R$-modulo sinistro. Il **prodotto tensoriale di moduli** $M$ e $N$ su $R$ è il gruppo abeliano
$$ M \otimes_R N = F / K, $$
dove $F$ è il gruppo abeliano libero su $M \times N$ e $K$ è il sottogruppo generato dagli elementi @eq:tnsm-relations. La classe di $[m, n]$ si scrive $m \otimes n$, e l'applicazione $\otimes : M \times N \to M \otimes_R N$, $(m, n) \mapsto m \otimes n$, è l'applicazione tensoriale.
:::

::: lean def:tnsm-tensor-product
:::

Spesso scriviamo $M \otimes N$. Gli elementi $m \otimes n$ sono i [[pure-tensor|tensori puri]], come in A2 (@def:tp-pure-tensor), e generano $M \otimes_R N$. In $M \otimes_R N$,
$$ (m + m') \otimes n = m \otimes n + m' \otimes n, \qquad m \otimes (n + n') = m \otimes n + m \otimes n', \qquad mr \otimes n = m \otimes rn . $$
Quindi l'applicazione tensoriale è bilanciata, e come dopo la @def:tnsm-balanced-map, $0 \otimes n = m \otimes 0 = 0$ e $(km) \otimes n = k(m \otimes n) = m \otimes (kn)$ per ogni intero $k$. Poiché $-(m \otimes n) = (-m) \otimes n$, ogni elemento è una somma finita $\sum_i m_i \otimes n_i$.

::: example ex:tnsm-z2-z2 (Il gruppo $\mathbb{Z}/2 \otimes_{\mathbb{Z}} \mathbb{Z}/2$)
Qui $F \cong \mathbb{Z}^4$ ha la base degli elementi $[a, b]$ con $a, b \in \{0, 1\}$, e su $\mathbb{Z}$ il terzo tipo di relazione segue dai primi due (caso 3 dell'@ex:tnsm-balanced). La relazione $[0 + 0, b] - [0, b] - [0, b] = -[0, b]$ mette $[0, b]$ in $K$, e allo stesso modo $[1, 0] \in K$. Allora $[1 + 1, 1] - [1, 1] - [1, 1] = [0, 1] - 2[1, 1]$ mette $2[1, 1]$ in $K$. Questi quattro generano un sottogruppo $L \subseteq K$ di indice $2$. Modulo $L$, ogni $[a, b]$ è $ab\,[1, 1]$, quindi ogni relazione del primo o del secondo tipo è un multiplo pari di $[1, 1]$, poiché $(a + a') \bmod 2 - a - a'$ e $(b + b') \bmod 2 - b - b'$ sono pari. Così $K = L$ e $\mathbb{Z}/2 \otimes \mathbb{Z}/2 = \{0, 1 \otimes 1\} \cong \mathbb{Z}/2$ (@fig:tnsm-construction).
:::

::: figure fig:tnsm-construction {fig=a6-tnsm-construction width=0.95}
La costruzione per $\mathbb{Z}/2 \otimes \mathbb{Z}/2$. A sinistra: i quattro elementi della base $[a, b]$ del gruppo libero $F = \mathbb{Z}^4$; i tre vuoti stanno in $K$. Al centro: tre relazioni che mettono $[0, b]$, $[a, 0]$ e $2[1, 1]$ in $K$. A destra: il quoziente $F/K$ ha i due elementi $0$ e $1 \otimes 1$.
:::

Un tensore puro può essere $0$ con entrambi i fattori non nulli: in $\mathbb{Z}/2 \otimes \mathbb{Z}/3$, $1 \otimes 1 = 3 \otimes 1 = 1 \otimes 3 = 1 \otimes 0 = 0$. Per dimostrare che un tensore non è $0$, serve il teorema seguente.

## La proprietà universale

::: theorem thm:tnsm-universal (La proprietà universale del prodotto tensoriale)
Sia $R$ un anello, $M$ un $R$-modulo destro e $N$ un $R$-modulo sinistro.

1. Per ogni gruppo abeliano $A$ e ogni applicazione bilanciata $\beta : M \times N \to A$, esiste esattamente un omomorfismo di gruppi $\tilde\beta : M \otimes_R N \to A$ tale che
$$ \tilde\beta(m \otimes n) = \beta(m, n) \qquad \text{per ogni } m \in M, \ n \in N . $$ {#eq:tnsm-universal}
2. Sia $T$ un gruppo abeliano dotato di un'applicazione bilanciata $\tau : M \times N \to T$ che gode della proprietà nel punto 1. Allora l'omomorfismo $\varphi : M \otimes_R N \to T$ con $\varphi(m \otimes n) = \tau(m, n)$ è un isomorfismo.
:::

::: proof
1. Esistenza. Poiché $F$ è libero, esiste un omomorfismo $\Phi : F \to A$ con $\Phi([m, n]) = \beta(m, n)$ (@thm:modh-free-universal). Le regole da 1 a 3 della @def:tnsm-balanced-map dicono che $\Phi$ si annulla su $K$, quindi $\Phi$ induce $\tilde\beta$ con l'@eq:tnsm-universal (@thm:modh-isomorphism-theorems, su $\mathbb{Z}$). Unicità. I tensori puri generano $M \otimes_R N$, e l'@eq:tnsm-universal determina $\tilde\beta$ su di essi.

2. Il punto 1 dà $\varphi$, e la proprietà di $T$ dà $\psi : T \to M \otimes_R N$ con $\psi(\tau(m, n)) = m \otimes n$. Allora $\psi\varphi$ fissa ogni $m \otimes n$, quindi $\psi\varphi = \mathrm{id}$ per l'unicità nel punto 1. Nello stesso modo, $\varphi\psi = \mathrm{id}$.
:::

::: lean thm:tnsm-universal
:::

Il punto 2 ha la stessa dimostrazione del @thm:tp-universal. Per esempio, l'applicazione bilanciata $(a, b) \mapsto ab$ da $\mathbb{Z}/2 \times \mathbb{Z}/2$ a $\mathbb{Z}/2$ manda $(1, 1)$ in $1$, quindi $1 \otimes 1 \neq 0$, come abbiamo trovato nell'@ex:tnsm-z2-z2.

## Su un anello commutativo

Quando $R$ è commutativo, ogni $R$-modulo è anche un modulo destro con $mr = rm$.

::: proposition prop:tnsm-commutative (Il prodotto tensoriale su un anello commutativo)
Sia $R$ un anello commutativo e siano $M$ e $N$ due $R$-moduli.

1. $M \otimes_R N$ è un $R$-modulo con $r(m \otimes n) = (rm) \otimes n = m \otimes (rn)$.
2. L'applicazione tensoriale è $R$-bilineare. Per ogni $R$-modulo $P$ e ogni applicazione bilineare $\beta : M \times N \to P$, l'omomorfismo $\tilde\beta$ del @thm:tnsm-universal è $R$-lineare.
:::

::: proof
1. Fissiamo $r \in R$ e poniamo $\beta_r(m, n) = (rm) \otimes n$. È additiva in ogni variabile, e per $s \in R$,
$$ \beta_r(ms, n) = (rs)m \otimes n = (sr)m \otimes n = (rm)s \otimes n = (rm) \otimes sn = \beta_r(m, sn), $$
usando $rs = sr$. Quindi il @thm:tnsm-universal dà $\lambda_r$ con $\lambda_r(m \otimes n) = (rm) \otimes n$, e poniamo $rx = \lambda_r(x)$. Le regole del modulo valgono per i tensori puri, ed entrambi i membri sono additivi in $x$, quindi valgono per ogni $x$. Infine $(rm) \otimes n = mr \otimes n = m \otimes rn$.
2. Per il punto 1 l'applicazione tensoriale è bilineare. Se $\beta$ è bilineare, allora $\tilde\beta(r(m \otimes n)) = \beta(rm, n) = r\tilde\beta(m \otimes n)$, ed entrambi i membri di $\tilde\beta(rx) = r\tilde\beta(x)$ sono additivi in $x$.
:::

::: lean prop:tnsm-commutative
:::

Quindi su un campo, $M \otimes_R N$ è il prodotto tensoriale di A2 (@def:tp-tensor-product).

## I bimoduli danno moduli

Un'azione aggiuntiva su $M$ a sinistra, o su $N$ a destra, rende $M \otimes_R N$ un modulo.

::: proposition prop:tnsm-bimodule (I bimoduli danno moduli)
Siano $R$, $S$ e $T$ anelli, sia $M$ un $(S, R)$-bimodulo (@def:lmod-bimodule) e sia $N$ un $R$-modulo sinistro.

1. $M \otimes_R N$ è un $S$-modulo sinistro con $s(m \otimes n) = (sm) \otimes n$.
2. Se $N$ è un $(R, T)$-bimodulo, allora $M \otimes_R N$ è un $T$-modulo destro con $(m \otimes n)t = m \otimes (nt)$, e con il punto 1 è un $(S, T)$-bimodulo.
:::

::: proof
1. Fissiamo $s \in S$ e poniamo $\beta_s(m, n) = (sm) \otimes n$. È additiva in ogni variabile, e la legge del bimodulo $(sm)r = s(mr)$ dà
$$ \beta_s(mr, n) = (s(mr)) \otimes n = ((sm)r) \otimes n = (sm) \otimes rn = \beta_s(m, rn). $$
Quindi il @thm:tnsm-universal dà $\lambda_s$ con $\lambda_s(m \otimes n) = (sm) \otimes n$, e le regole del modulo seguono come nella dimostrazione della @prop:tnsm-commutative.
2. Nello stesso modo, $(m, n) \mapsto m \otimes (nt)$ è bilanciata e dà un'azione a destra di $T$. Sui tensori puri, $(s(m \otimes n))t = (sm) \otimes (nt) = s((m \otimes n)t)$, quindi $(sx)t = s(xt)$ ovunque.
:::

::: lean prop:tnsm-bimodule
:::

Ogni anello $R$ è un $(R, R)$-bimodulo tramite la moltiplicazione su entrambi i lati.

::: proposition prop:tnsm-unit (Prodotto tensoriale con l'anello)
Sia $R$ un anello e $N$ un $R$-modulo sinistro. L'applicazione $r \otimes n \mapsto rn$ è un isomorfismo di $R$-moduli sinistri $R \otimes_R N \cong N$, con inversa $n \mapsto 1 \otimes n$. Nello stesso modo, $M \otimes_R R \cong M$ per un $R$-modulo destro $M$.
:::

::: proof
L'applicazione bilanciata $(r, n) \mapsto rn$ (caso 1 dell'@ex:tnsm-balanced) dà $\varphi$ con $\varphi(r \otimes n) = rn$. È $R$-lineare (@prop:tnsm-bimodule), poiché $\varphi(s(r \otimes n)) = (sr)n = s\varphi(r \otimes n)$. Con $\psi(n) = 1 \otimes n$, $\varphi\psi(n) = n$ e $\psi\varphi(r \otimes n) = 1 \otimes rn = r \otimes n$. Quindi $\psi\varphi$ è l'identità sui tensori puri, e dunque ovunque. Il caso $M \otimes_R R$ è analogo.
:::

::: lean prop:tnsm-unit
:::

::: check chk:tnsm-construction
1. Nel gruppo libero $F$ per $\mathbb{Z}/2 \otimes \mathbb{Z}/2$, scrivi $[1, 0]$ come combinazione intera dei generatori di $K$.
2. Dimostra dalle relazioni @eq:tnsm-relations che $(-m) \otimes (-n) = m \otimes n$.
3. Dimostra che ogni tensore puro in $\mathbb{Z}/3 \otimes \mathbb{Z}/5$ è $0$.
4. Sotto l'isomorfismo $\mathbb{Z} \otimes_{\mathbb{Z}} \mathbb{Z}/6 \cong \mathbb{Z}/6$ della @prop:tnsm-unit, trova l'immagine di $4 \otimes 5$.
:::
