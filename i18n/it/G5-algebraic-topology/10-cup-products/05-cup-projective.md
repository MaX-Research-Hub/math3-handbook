---
title: Spazi proiettivi
source: content/G5-algebraic-topology/10-cup-products/05-cup-projective.md
source_hash: "ec4a98c5"
translator: agent
reviewed_by: ""
---

Questa sezione mostra che ogni classe di uno spazio proiettivo è una potenza della classe di minimo grado.

::: theorem thm:cup-projective (Gli anelli degli spazi proiettivi) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Sia $n \ge 1$.

1. $H^*(\mathbb{R}P^n; \mathbb{Z}/2) \cong \mathbb{Z}/2[\alpha] / (\alpha^{n+1})$, con $\alpha$ di grado $1$.
2. $H^*(\mathbb{C}P^n) \cong \mathbb{Z}[\alpha] / (\alpha^{n+1})$, con $\alpha$ di grado $2$.

In tutti e due i casi l'inclusione di $\mathbb{R}P^{n-1}$ o $\mathbb{C}P^{n-1}$ manda $\alpha$ in $\alpha$.
:::

I gruppi sono noti: $H^k(\mathbb{C}P^n) \cong \mathbb{Z}$ per $k$ pari da $0$ a $2n$ e $0$ altrimenti (@prop:cell-cpn, @prop:coh-free-case), e $H^k(\mathbb{R}P^n; \mathbb{Z}/2) \cong \mathbb{Z}/2$ per $0 \le k \le n$ (@prop:coh-rpn). Il teorema dice che $\alpha^k$ genera $H^{2k}(\mathbb{C}P^n)$ per $k \le n$, e lo stesso vale per $\mathbb{R}P^n$ con grado $k$. Dimostriamo la parte 2. La parte 1 ha la stessa dimostrazione con coordinate reali e coefficienti in $\mathbb{Z}/2$, ed è l'@exr:cup-rpn-proof.

## Restrizione a uno spazio proiettivo minore

Per la @prop:cw-projective, $\mathbb{C}P^{n-1}$ è il $(2n-2)$-scheletro di $\mathbb{C}P^n$, e $\mathbb{C}P^n / \mathbb{C}P^{n-1} \cong S^{2n}$. La coppia è buona, quindi per la @prop:exc-good-pair-quotient e il @cor:coh-quasi-iso, $H^k(\mathbb{C}P^n, \mathbb{C}P^{n-1}) \cong \tilde{H}^k(S^{2n})$, che è $0$ per $k < 2 n$. La successione della coppia mostra allora che la restrizione $H^k(\mathbb{C}P^n) \to H^k(\mathbb{C}P^{n-1})$ è un isomorfismo per $k \le 2 n - 2$. Componendo queste applicazioni, la restrizione a $\mathbb{C}P^i$ è un isomorfismo nei gradi $k \le 2 i$.

Quindi per induzione su $n$ basta dimostrare quanto segue. Sia $n \ge 2$ e $1 \le i \le n - 1$, e siano $a \in H^{2i}(\mathbb{C}P^n)$ e $b \in H^{2n-2i}(\mathbb{C}P^n)$ generatori. Allora $a \smile b$ genera $H^{2n}(\mathbb{C}P^n)$. Infatti sia $\alpha \in H^2(\mathbb{C}P^n)$ una classe la cui restrizione è il generatore di $H^2(\mathbb{C}P^{n-1})$. La restrizione è un omomorfismo di anelli, quindi per l'ipotesi induttiva $\alpha^k$ genera $H^{2k}(\mathbb{C}P^n)$ per $k \le n - 1$. Allora $\alpha^n = \alpha \smile \alpha^{n-1}$ genera $H^{2n}$, e $\alpha^{n+1} = 0$, poiché $H^{2n+2}(\mathbb{C}P^n) = 0$. Il caso $n = 1$ è $\mathbb{C}P^1 = S^2$, dove $\alpha^2 \in H^4(S^2) = 0$.

## Un prodotto locale

Per coppie $(X, A)$ e $(Y, B)$ con $A$ aperto in $X$ e $B$ aperto in $Y$, il prodotto cross relativo di $a \in H^p(X, A; R)$ e $b \in H^q(Y, B; R)$ è $a \times b = p_1^* a \smile p_2^* b$. Sta in $H^{p+q}(X \times Y, A \times Y \cup X \times B; R)$, per l'@eq:cup-relative.

::: lemma lem:cup-local (Il prodotto cross locale) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Siano $p, q \ge 1$, e siano $a$ e $b$ generatori di $H^p(\mathbb{R}^p, \mathbb{R}^p \setminus 0) \cong \mathbb{Z}$ e $H^q(\mathbb{R}^q, \mathbb{R}^q \setminus 0) \cong \mathbb{Z}$. Allora $a \times b$ genera $H^{p+q}(\mathbb{R}^{p+q}, \mathbb{R}^{p+q} \setminus 0) \cong \mathbb{Z}$.
:::

::: proof
Sia $S^p = \mathbb{R}^p \cup \{ \infty \}$. L'insieme $S^p \setminus 0$ è contraibile, quindi $H^p(S^p, S^p \setminus 0) \to H^p(S^p)$ è un isomorfismo. L'escissione di $\infty$ dà un isomorfismo $H^p(S^p, S^p \setminus 0) \to H^p(\mathbb{R}^p, \mathbb{R}^p \setminus 0)$ (@thm:coh-cohomology-axioms). Quindi $a$ e $b$ vengono da classi $a''$ e $b''$ delle sfere, che vanno nei generatori $a'$ e $b'$ di $H^p(S^p)$ e $H^q(S^q)$.

Sia $Z = S^p \times S^q$ e $o = (0, 0)$. Allora $a'' \times b'' \in H^{p+q}(Z, Z \setminus o)$. La sua immagine in $H^{p+q}(Z)$ è $a' \times b'$, un generatore per il @thm:cup-kunneth. La sua restrizione a $(\mathbb{R}^{p+q}, \mathbb{R}^{p+q} \setminus 0)$ è $a \times b$, e questa restrizione è un isomorfismo per escissione dell'insieme chiuso $S^p \vee S^q = Z \setminus \mathbb{R}^{p+q}$.

Resta da vedere che $H^{p+q}(Z, Z \setminus o) \to H^{p+q}(Z)$ è un isomorfismo. Lo spazio $Z$ è $S^p \vee S^q$ con una $(p+q)$-cella, e $o$ sta in quella cella. Quindi $Z \setminus o$ si retrae per deformazione su $S^p \vee S^q$, come nella dimostrazione del @thm:svk-attach-cell. Per la @prop:cup-wedge, $H^{p+q}(S^p \vee S^q) = 0$, e $H^{p+q-1}(Z) \to H^{p+q-1}(S^p \vee S^q)$ è suriettiva, poiché $a' \times 1$ e $1 \times b'$ si restringono alle classi delle due sfere. La successione della coppia $(Z, Z \setminus o)$ dà la tesi.
:::

## La dimostrazione

Sia $X = \mathbb{C}P^n$, con i punti $[z_0 : \cdots : z_n]$, e sia $1 \le i \le n - 1$. Considera i sottospazi lineari
$$ P = \{ z_{i+1} = \cdots = z_n = 0 \} \cong \mathbb{C}P^i , \qquad Q = \{ z_0 = \cdots = z_{i-1} = 0 \} \cong \mathbb{C}P^{n-i} . $$
Si incontrano nel punto $x = [e_i]$, dove solo $z_i$ non è $0$. Sia $A = X \setminus Q$ e $B = X \setminus P$, che sono aperti, con $A \cup B = X \setminus x$. Moltiplicando alcune coordinate per $t \in [0, 1]$ ottieni tre retrazioni per deformazione:

1. $A$ si retrae su $\{ z_i = \cdots = z_n = 0 \} \cong \mathbb{C}P^{i-1}$, riducendo $z_i, \ldots, z_n$;
2. $B$ si retrae su $\{ z_0 = \cdots = z_i = 0 \} \cong \mathbb{C}P^{n-i-1}$, riducendo $z_0, \ldots, z_i$;
3. $X \setminus x$ si retrae su $\Pi = \{ z_i = 0 \} \cong \mathbb{C}P^{n-1}$, riducendo $z_i$.

Sia $U = \{ z_i \ne 0 \} = X \setminus \Pi$. La scelta $z_i = 1$ identifica $U$ con $\mathbb{C}^n = V \times W$, dove $V = \mathbb{C}^i$ ha le coordinate $z_0, \ldots, z_{i-1}$ e $W = \mathbb{C}^{n-i}$ ha le altre. Allora $U \cap A = (V \setminus 0) \times W$, $U \cap B = V \times (W \setminus 0)$ e $U \cap (A \cup B) = \mathbb{C}^n \setminus 0$. I prodotti cup relativi dell'@eq:cup-relative e la loro naturalità danno un diagramma commutativo
$$ \begin{array}{ccccc} H^{2i}(X) & \times & H^{2n-2i}(X) & \to & H^{2n}(X) \\ \uparrow & & \uparrow & & \uparrow \\ H^{2i}(X, A) & \times & H^{2n-2i}(X, B) & \to & H^{2n}(X, X \setminus x) \\ \downarrow & & \downarrow & & \downarrow \\ H^{2i}(U, U \cap A) & \times & H^{2n-2i}(U, U \cap B) & \to & H^{2n}(U, U \setminus x) \end{array} $$ {#eq:cup-projective-diagram}
con le restrizioni come applicazioni verticali. Mostriamo che tutte e sei le applicazioni verticali sono isomorfismi. Allora un prodotto di generatori nella riga superiore corrisponde a un prodotto di generatori nella riga inferiore, che genera per il @lem:cup-local, e la dimostrazione è completa.

*Applicazioni verso l'alto.* Per la successione della coppia $(X, A)$, l'applicazione $H^{2i}(X, A) \to H^{2i}(X)$ è un isomorfismo se $H^{2i-1}(A) = H^{2i}(A) = 0$. Questo vale poiché $A$ ha lo stesso tipo omotopico di $\mathbb{C}P^{i-1}$, di dimensione $2 i - 2$. Lo stesso ragionamento funziona per $B$ e per $X \setminus x$, con le retrazioni 2 e 3.

*Applicazioni verso il basso a destra.* L'insieme chiuso $\Pi$ è contenuto nell'aperto $X \setminus x$, quindi l'escissione di $\Pi$ dà un isomorfismo.

*Applicazioni verso il basso a sinistra.* Qui $\Pi$ non è contenuto in $A$, quindi confrontiamo passando per $P$. La restrizione dà le applicazioni
$$ H^{2i}(X, A) \to H^{2i}(U, U \cap A) \to H^{2i}(U \cap P, U \cap P \setminus x) , $$
la cui composizione è anche la composizione $H^{2i}(X, A) \to H^{2i}(P, P \setminus x) \to H^{2i}(U \cap P, U \cap P \setminus x)$. Nel secondo percorso la prima applicazione è un isomorfismo. Infatti $P \setminus x$ si retrae su una copia di $\mathbb{C}P^{i-1}$, quindi come per le applicazioni verso l'alto i due gruppi sono $H^{2i}(X)$ e $H^{2i}(P)$, e la restrizione a $P = \mathbb{C}P^i$ è un isomorfismo. La seconda applicazione è un'escissione di $P \cap \Pi$. Nel primo percorso la seconda applicazione è la restrizione da $(V \times W, (V \setminus 0) \times W)$ a $(V \times 0, (V \setminus 0) \times 0)$, un'equivalenza omotopica di coppie. Quindi la prima applicazione del primo percorso è un isomorfismo. L'applicazione per $B$ è la stessa con $Q$ al posto di $P$.

La riga inferiore dell'@eq:cup-projective-diagram è il prodotto cross relativo del @lem:cup-local, con $p = 2 i$ e $q = 2 n - 2 i$, riportato indietro lungo le proiezioni di $V \times W$. Queste proiezioni sono equivalenze omotopiche di coppie, quindi mandano generatori in generatori.

## Conseguenze

L'anello è più fine dei gruppi. Lo spazio $S^2 \vee S^4$ ha gli stessi gruppi di $\mathbb{C}P^2$, ma per la @prop:cup-wedge il quadrato di ogni classe di grado $2$ viene da $H^4(S^2) = 0$. In $\mathbb{C}P^2$ il quadrato $\alpha^2$ genera $H^4$, quindi i due spazi non sono omotopicamente equivalenti.

Su $\mathbb{Z}/2$, $\alpha^k \ne 0$ per $k \le n$, quindi $\alpha^n$ è il generatore di $H^n(\mathbb{R}P^n; \mathbb{Z}/2)$. È il fatto che usa la Sezione 10.6. Un'applicazione $f \colon \mathbb{R}P^m \to \mathbb{R}P^n$ con $f^* \alpha = \alpha$ deve avere $m \le n$: altrimenti $\alpha^{n+1} = 0$ nell'anello di $\mathbb{R}P^n$, ma $f^* \alpha^{n+1} = \alpha^{n+1} \ne 0$ nell'anello di $\mathbb{R}P^m$.

::: check chk:cup-projective
1. Usa il @thm:cup-projective per trovare tutti i $k$ con $\alpha^k \ne 0$ in $H^*(\mathbb{R}P^5; \mathbb{Z}/2)$, e gli interi $k$ con $H^k(\mathbb{C}P^3) \ne 0$.
2. Nella dimostrazione, per $n = 2$ e $i = 1$, identifica i sottospazi $P$, $Q$ e $\Pi$ e il punto $x$.
3. Dimostra che ogni applicazione $\mathbb{C}P^2 \to \mathbb{C}P^2$ manda $\alpha$ in $d \alpha$ per un intero $d$, e $\alpha^2$ in $d^2 \alpha^2$.
:::
