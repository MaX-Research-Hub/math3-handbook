---
title: La traccia di una matrice unitaria casuale
source: content/G12-lie-groups/09-weyl-formulas/01-wint-opening.md
source_hash: "19949c68"
translator: agent
reviewed_by: ""
---

Sia $g$ un elemento casuale di $U(n)$, scelto secondo la misura di Haar di massa totale $1$. La sua traccia è un numero complesso casuale. Consideriamo le medie
$$ M_k(n) = \int_{U(n)} |\operatorname{tr} g|^{2k} \, dg , \qquad k = 0, 1, 2, \dots $$ {#eq:wint-moments}

| | $k = 1$ | $k = 2$ | $k = 3$ | $k = 4$ | $k = 5$ | $k = 6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $M_k(1)$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $M_k(2)$ | $1$ | $2$ | $5$ | $14$ | $42$ | $132$ |
| $M_k(3)$ | $1$ | $2$ | $6$ | $23$ | $103$ | $513$ |
| $M_k(4)$ | $1$ | $2$ | $6$ | $24$ | $119$ | $694$ |

Questi valori sono esatti e la Sezione 9.9 li calcola. La seconda riga è formata dai numeri [di Catalan]{.idx} dell'@exr:sutw-catalan. In ogni colonna i numeri crescono verso $k!$ e ci arrivano per $n = k$.

## Perché numeri interi?

La traccia è il carattere della rappresentazione $\mathbb{C}^n$ di $U(n)$. I caratteri si moltiplicano quando si prendono prodotti tensori. Quindi $(\operatorname{tr} g)^k$ è il carattere di
$$ (\mathbb{C}^n)^{\otimes k} = \mathbb{C}^n \otimes \dots \otimes \mathbb{C}^n \quad (k \text{ fattori}) . $$
Supponi che questa rappresentazione contenga $m_V$ copie della rappresentazione irriducibile $V$. Per il @cor:pewe-characters la media del quadrato del modulo assoluto di un carattere è la somma dei quadrati delle sue molteplicità:
$$ M_k(n) = \sum_{V} m_V^2 . $$ {#eq:wint-squares}
Quindi $M_k(n)$ è un numero intero per ogni $k$ e ogni $n$.

Per $k = 2$ e $n \ge 2$ si ha $\mathbb{C}^n \otimes \mathbb{C}^n = S^2\mathbb{C}^n \oplus \Lambda^2\mathbb{C}^n$. Il valore $M_2(n) = 2 = 1^2 + 1^2$ dice che queste due parti sono irriducibili e distinte. Per $k = 3$ e $n \ge 3$ i tensori simmetrici e alternati sono due parti. Sul resto le permutazioni dei fattori agiscono per copie della loro rappresentazione irriducibile di dimensione $2$, quindi il resto è la somma di due metà uguali. Il valore $6 = 1^2 + 1^2 + 2^2$ dice che tutte e due le parti e la metà sono irriducibili e distinte. Per spiegare il numero $23$ per $k = 4$ e $n = 3$ bisogna conoscere tutte le parti.

## Gli autovalori non sono indipendenti

La traccia dipende solo dagli autovalori $e^{i\theta_1}, \dots, e^{i\theta_n}$ di $g$. Sono $n$ punti casuali indipendenti sulla circonferenza? Verifichiamolo per $n = 2$. Per punti indipendenti la media di $|e^{i\theta_1} + e^{i\theta_2}|^2 = 2 + 2\cos(\theta_1 - \theta_2)$ è $2$. Ma $M_1(2) = 1$. Quindi la risposta è no e $\cos(\theta_1 - \theta_2)$ ha media $-\frac12$. I due autovalori tendono a stare su lati opposti della circonferenza.

Il motivo sta nella forma del gruppo. Una matrice di $U(2)$ con due autovalori uguali è una matrice scalare. Queste matrici formano una circonferenza in un gruppo di dimensione $4$. Le matrici con due autovalori dati e distinti formano una sfera di dimensione $2$. Quindi poche matrici hanno autovalori vicini. La Sezione 9.2 calcola la densità.

## Cosa usiamo

In tutto il capitolo $G$ è un gruppo di Lie compatto e connesso e $T$ è un toro massimale con algebra di Lie $\mathfrak{t}$, gruppo di Weyl $W$ e radici $\Phi$. Gli integrali su $G$ e su $T$ usano le misure di Haar $dg$ e $dt$ di massa totale $1$. Per un peso $\lambda \in X^*(T)$ la funzione $e^\lambda$ su $T$ è data da
$$ e^\lambda(\exp H) = e^{\lambda(H)} , \qquad H \in \mathfrak{t} . $$
I pesi hanno valori reali su $i\mathfrak{t}$. Fissa una camera $C$ di $i\mathfrak{t}$ come nella Sezione 8.7. dà le radici positive $\Phi^+$ e la base $\{\alpha_1, \dots, \alpha_\ell\}$, e
$$ \rho = \tfrac12\sum_{\alpha \in \Phi^+} \alpha . $$ {#eq:wint-rho}
Per $U(n)$ e $SU(n)$ prendiamo sempre come radici positive le $\theta_j - \theta_k$ con $j < k$. Se $G$ è un toro, allora $\Phi$ è vuoto, $W$ è banale, $\rho = 0$ e un prodotto vuoto vale $1$. Tutti i risultati del capitolo valgono anche in questo caso.

::: check chk:wint-opening
1. Trova $M_k(1)$ senza una tabella.
2. Calcola $M_1(n)$ dall'@eq:wint-squares.
3. Sia $g$ un elemento casuale di $U(n)$. Qual è la media di $\operatorname{tr} g$ e qual è la media di $(\operatorname{tr} g)^2$? Usa la moltiplicazione per una matrice scalare.
:::
