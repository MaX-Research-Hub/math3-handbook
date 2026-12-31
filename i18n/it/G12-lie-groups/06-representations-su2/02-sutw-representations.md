---
title: Rappresentazioni e caratteri
source: content/G12-lie-groups/06-representations-su2/02-sutw-representations.md
source_hash: "3054fb76"
translator: agent
reviewed_by: ""
---

In questo capitolo $dg$ è la misura di Haar di un gruppo compatto $G$ con massa totale $1$ (@thm:lhaa-haar). Gli spazi vettoriali sono complessi se non diciamo altro, e un prodotto scalare è lineare nel secondo argomento.

::: definition def:sutw-representation (Rappresentazione continua)
Sia $G$ un gruppo di Lie e $V$ uno spazio vettoriale reale o complesso di dimensione finita. Una **rappresentazione continua** di $G$ su $V$ è un omomorfismo continuo da $G$ a $GL(V)$. Scrivi $gv$ per l'immagine di $v \in V$ con $g \in G$.

Se $V$ è uno spazio di Hilbert di dimensione infinita, allora ogni $g$ deve agire con un'applicazione lineare limitata, con $(gh)v = g(hv)$ e $ev = v$. L'applicazione $g \mapsto gv$ da $G$ a $V$ deve essere continua per ogni $v \in V$.
:::

::: lean def:sutw-representation
:::

In dimensione finita la condizione per ogni $v$ equivale alla prima: applicatela ai vettori di una base. In questo capitolo ogni rappresentazione ha dimensione finita, tranne gli spazi di funzioni nelle Sezioni 6.6 e 6.7.

Un'applicazione lineare $A \colon V \to W$ tra due rappresentazioni è una [$G$-applicazione]{.idx} se $A(gv) = g(Av)$ per ogni $g$ e $v$. Le rappresentazioni sono isomorfe se esiste una $G$-applicazione biiettiva. Gli sottospazi invarianti e le rappresentazioni irriducibili sono definiti nella @sec:lhaa-averaging. Se $G$ è compatto, allora $V$ ammette un prodotto scalare invariante (@thm:lhaa-averaging), e $V$ è una somma diretta di rappresentazioni irriducibili (@cor:lhaa-complete-reducibility).

Da $V$ e $W$ costruiamo nuove rappresentazioni. Su $V \oplus W$ il gruppo agisce in tutte e due le parti. Sul [[tensor-product|prodotto tensoriale]] e sullo [[dual-space|spazio duale]] agisce con $g(v \otimes w) = gv \otimes gw$ e $(g\varphi)(v) = \varphi(g^{-1}v)$, e sulle applicazioni lineari $A \colon V \to W$ con $gAg^{-1}$. L'inverso rende la seconda regola un omomorfismo. La [[symmetric-power|potenza simmetrica]] $\operatorname{Sym}^2 V$ e la [[exterior-power|potenza esterna]] $\Lambda^2 V$ sono le immagini delle due proiezioni $\frac12(1 \pm s)$ di $V \otimes V$, dove $s(v \otimes w) = w \otimes v$. Allo stesso modo $\operatorname{Sym}^n V$ è la parte di $V^{\otimes n}$ fissata da tutte le permutazioni. Poiché $s$ è una $G$-applicazione, $V \otimes V = \operatorname{Sym}^2 V \oplus \Lambda^2 V$ come rappresentazione.

::: proposition prop:sutw-schur (Lemma di Schur)
Siano $V$ e $W$ rappresentazioni complesse irriducibili di $G$ di dimensione finita.

1. Una $G$-applicazione $A \colon V \to W$ è $0$ oppure biiettiva.
2. Una $G$-applicazione $A \colon V \to V$ è $c \cdot 1$ con un numero $c \in \mathbb{C}$.
:::

::: proof
Il nucleo e l'immagine di $A$ sono invarianti. Se $A \ne 0$, allora il nucleo è $0$ e l'immagine è $W$. Nella parte 2 sia $c$ un autovalore di $A$. Allora $A - c \cdot 1$ è una $G$-applicazione non biiettiva, quindi è $0$ per la parte 1.
:::

::: lean prop:sutw-schur
:::

Questo è il [[schur-lemma|lemma di Schur]] per gruppi. Se $V = V_1 \oplus \dots \oplus V_r$ con $V_i$ irriducibili, e $W$ è irriducibile, allora le $G$-applicazioni $W \to V$ formano uno spazio la cui dimensione è il numero dei $V_i$ isomorfi a $W$. Quindi questo numero dipende solo da $V$. Lo chiamiamo la moltiplicità di $W$ in $V$.

::: lemma lem:sutw-orthogonal (Parti ortogonali) {lean="none: this library has not stated it yet"}
Siano $U$ e $W$ sottospazi irriducibili di una rappresentazione $V$ con un prodotto scalare invariante, dove $V$ può essere uno spazio di Hilbert e $U$, $W$ hanno dimensione finita. Se $U$ e $W$ non sono isomorfe, allora $U \perp W$.
:::

::: proof
La proiezione ortogonale su $W$ è una $G$-applicazione, perché $W$ e $W^\perp$ sono invarianti. La sua restrizione $U \to W$ è $0$ per la @prop:sutw-schur.
:::

::: definition def:sutw-character (Carattere)
Sia $V$ una rappresentazione continua complessa di $G$ di dimensione finita. Il **carattere di una rappresentazione continua** $V$ è la funzione $\chi_V \colon G \to \mathbb{C}$ per cui $\chi_V(g)$ è la traccia di $g$ su $V$.
:::

::: lean def:sutw-character
:::

Il carattere è continuo, $\chi_V(e) = \dim V$, e $\chi_V(hgh^{-1}) = \chi_V(g)$. Una funzione con quest'ultima proprietà è detta [funzione di classe]{.idx}. Rappresentazioni isomorfe hanno lo stesso carattere. Dalle tracce delle matrici a blocchi si ottiene
$$ \chi_{V \oplus W} = \chi_V + \chi_W , \qquad \chi_{V \otimes W} = \chi_V\chi_W , \qquad \chi_{V^*}(g) = \chi_V(g^{-1}) . $$ {#eq:sutw-character-rules}

Sia $G$ compatto. In una base ortonormale rispetto a un prodotto scalare invariante ogni $g$ è una matrice unitaria, quindi è diagonalizzabile, con autovalori $\lambda_1, \dots, \lambda_n$ di valore assoluto $1$. Quindi $\chi_{V^*} = \overline{\chi_V}$. Gli autovalori di $g$ sono $\lambda_i\lambda_j$ con $i \le j$ su $\operatorname{Sym}^2 V$, e con $i < j$ su $\Lambda^2 V$. Quindi
$$ \chi_{\operatorname{Sym}^2 V}(g) = \tfrac12\big( \chi_V(g)^2 + \chi_V(g^2) \big) , \qquad \chi_{\Lambda^2 V}(g) = \tfrac12\big( \chi_V(g)^2 - \chi_V(g^2) \big) . $$ {#eq:sutw-squares}

::: example ex:sutw-circle (La circonferenza)
Sia $G = U(1)$ il gruppo della circonferenza. Se $V$ è irriducibile, allora ogni $g$ è esso stesso una $G$-applicazione, perché $G$ è abeliano. Quindi $g$ agisce come uno scalare, e $\dim V = 1$. Gli omomorfismi continui $U(1) \to \mathbb{C}^\times$ sono $e^{it} \mapsto e^{ikt}$ con $k \in \mathbb{Z}$: un gruppo a un parametro $t \mapsto e^{ct}$ ha periodo $2\pi$ esattamente se $c \in i\mathbb{Z}$.
:::

::: pitfall pit:sutw-real (Spazi reali)
La parte 2 della @prop:sutw-schur è falsa per spazi vettoriali reali. Le rotazioni del piano agiscono su $\mathbb{R}^2$, e questa rappresentazione è irriducibile. Ma ogni rotazione commuta con tutte le altre. Sulla [[complexification|complessificazione]] $\mathbb{C}^2$ esse hanno gli autovettori comuni $(1, \pm i)$, quindi $\mathbb{C}^2$ si spezza.
:::

::: check chk:sutw-representations
1. Sia $SO(3)$ che agisce su $V = \mathbb{C}^3$. Quanto vale $\chi_V$ nella rotazione di angolo $\theta$, e quanto vale $\chi_{V \otimes V}$?
2. Dimostra che $A \mapsto gAg^{-1}$ sulle applicazioni lineari $V \to W$ è isomorfo a $V^* \otimes W$.
3. Sia $V$ irriducibile. Quante $G$-applicazioni $V \oplus V \to V \oplus V$ esistono: qual è la dimensione dello spazio?
:::
