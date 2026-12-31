---
title: Il teorema di Gromov
source: content/G17-geometric-group-theory/03-growth/08-grow-gromov.md
source_hash: "3a8199ee"
translator: agent
reviewed_by: ""
---

Ora uniamo le parti. Il teorema ha un verso che conosciamo già e uno per cui servono le quattro sezioni precedenti.

::: theorem thm:grow-gromov (Teorema di Gromov)
Un gruppo finitamente generato ha crescita polinomiale esattamente quando è virtualmente nilpotente.
:::

Questo è il **teorema di Gromov sulla crescita polinomiale** [@gromov1981b]. La nostra dimostrazione segue Kleiner [@kleiner2010]. Il ragionamento elementare per le matrici nella Sezione 3.7 segue Shalom e Tao [@shalomtao2010]. La dimostrazione ha tre passi, e la @fig:grow-steps li mostra.

1. Il gruppo agisce per applicazioni ortogonali su uno spazio $V$ di dimensione finita diversa da $0$. I suoi elementi sono le funzioni armoniche lipschitziane, a meno di costanti.
2. Un sottogruppo di indice finito si proietta su tutto $\mathbb{Z}$.
3. Il nucleo di questa applicazione ha un grado di crescita minore. Quindi è virtualmente nilpotente per induzione, e il teorema di Milnor e Wolf conclude la dimostrazione.

::: figure fig:grow-steps {fig=g17-grow-steps width=1.0}
La dimostrazione del @thm:grow-gromov. La riga in alto contiene i risultati che usiamo, quella in basso ciò che sappiamo di $G$ dopo ogni passo. La freccia che torna indietro è l'induzione sul grado $d$.
:::

Ci servono due lemmi. Il primo dice che il nucleo perde un grado.

::: lemma lem:grow-kernel (La crescita di un nucleo)
Sia $b_G(n) \leq Cn^d$ per ogni $n \geq 1$, e sia $\pi \colon G \to \mathbb{Z}$ suriettiva. Allora il nucleo $K$ è finitamente generato, $d \geq 1$, ed esiste $C'$ con $b_K(n) \leq C' n^{d-1}$ per ogni $n \geq 1$.
:::

::: proof
Per il @lem:grow-milnor $K$ ha un insieme finito di generatori simmetrico $T$. Scegli $t$ con $\pi(t) = 1$, e poni $S = T \cup \{ t, t^{-1} \}$ per $G$. Questo cambia solo $C$. Gli elementi $kt^i$ con $k \in B_K(n)$ e $0 \leq i \leq n$ sono distinti, e la loro lunghezza è al più $2n$. Quindi $(n + 1) \, b_K(n) \leq b_G(2n) \leq 2^d C n^d$. Poiché $b_K(n) \geq 1$, ciò richiede $d \geq 1$, e dà la stima con $C' = 2^d C$.
:::

::: lemma lem:grow-invariant-product (Un prodotto scalare invariante)
Un gruppo $G$ agisca per applicazioni lineari su uno spazio vettoriale reale $V$ di dimensione finita, e sia $\|\cdot\|$ una norma su $V$ con $\|gv\| = \|v\|$ per ogni $g \in G$. Allora $V$ ammette un prodotto scalare invariante per $G$.
:::

::: proof
Sia $\mathcal{Q}$ l'insieme delle forme bilineari simmetriche semidefinite positive $q$ su $V$ con $q(v, v) \leq \|v\|^2$ per ogni $v$. È compatto e convesso, e contiene una forma definita positiva, poiché tutte le norme su $V$ sono equivalenti. $G$ agisce su $\mathcal{Q}$ con $(gq)(v, w) = q(g^{-1}v, g^{-1}w)$. Fissa una base di $V$, e sia $\det q$ il determinante della matrice di $q$. L'applicazione $g$ lascia invariante la palla unitaria della norma, quindi ne lascia invariante il volume, e $\det g = \pm 1$. Quindi $\det(gq) = \det q$.

Sia $q$ una forma in $\mathcal{Q}$ con il determinante massimo. Allora $\det q > 0$, quindi $q$ è definita positiva. Di forme così ce n'è una sola. Infatti sia $q' \neq q$ un'altra. In una base ortonormale per $q$ e ortogonale per $q'$, la matrice di $q'$ abbia elementi diagonali $\lambda_i$. Il prodotto dei $\lambda_i$ è $1$, e non sono tutti uguali a $1$. Quindi
$$ \det \frac{q + q'}{2} = \det q \cdot \prod_i \frac{1 + \lambda_i}{2} > \det q \cdot \prod_i \sqrt{\lambda_i} = \det q , $$
ma $\frac12(q + q') \in \mathcal{Q}$. Questa è una contraddizione. La forma $gq$ ha lo stesso determinante di $q$, quindi $gq = q$ per ogni $g \in G$.
:::

In parole: tra tutti gli ellissoidi che contengono la palla unitaria della norma ce n'è uno di volume minimo, ed è unico.

::: proof {of=thm:grow-gromov}
Un gruppo finitamente generato virtualmente nilpotente ha crescita polinomiale, per il @thm:grow-nilpotent e la @prop:grow-invariant. Per l'altro verso, sia $b_G(n) \leq Cn^d$ per ogni $n \geq 1$. Possiamo prendere $d$ più grande, quindi sia $d \geq 0$ un intero. Usiamo l'induzione su $d$ e affermiamo: ogni gruppo finitamente generato la cui funzione di crescita è al più una costante per $n^d$ è virtualmente nilpotente.

Per $d = 0$ la funzione $b_G$ è limitata, quindi $G$ è finito, e il sottogruppo banale ha indice finito. Sia $d \geq 1$, e l'affermazione valga per $d - 1$. Possiamo supporre che $G$ sia infinito.

*Passo 1: l'azione.* Sia $\mathcal{H}$ lo spazio delle funzioni armoniche lipschitziane su $G$. Per il @thm:grow-kleiner ha dimensione finita. Un gruppo di crescita polinomiale ha crescita subesponenziale, quindi per il @thm:grow-harmonic-exists esiste $F \in \mathcal{H}$ non costante. Sia $V$ il quoziente di $\mathcal{H}$ per le funzioni costanti. Allora $V \neq 0$. Se $\operatorname{Lip}(f) = 0$, allora $f$ è costante, quindi $\operatorname{Lip}$ è una norma su $V$. L'azione $(g \cdot f)(x) = f(g^{-1}x)$ di $G$ è lineare e la lascia invariante. Per il @lem:grow-invariant-product $G$ lascia invariante un prodotto scalare su $V$. In una base ortonormale otteniamo un omomorfismo $\Phi$ da $G$ alle matrici ortogonali con $\dim V$ righe, che sono unitarie.

*Passo 2: un'applicazione suriettiva su $\mathbb{Z}$.* Cerchiamo un sottogruppo $G'$ di indice finito in $G$ con un omomorfismo suriettivo su $\mathbb{Z}$.

Supponi prima che $\Phi(G)$ sia infinito. È un quoziente di $G$, quindi ha crescita polinomiale. Per il @thm:grow-unitary ha un sottogruppo abeliano $Q$ di indice finito. $Q$ è finitamente generato e infinito, quindi si proietta su tutto $\mathbb{Z}$ per il @thm:fab-structure. Sia $G' = \Phi^{-1}(Q)$.

Ora supponi che $\Phi(G)$ sia finito. Allora il nucleo $G'$ di $\Phi$ ha indice finito. Per $g \in G'$ le funzioni $F$ e $g^{-1} \cdot F$ differiscono per una costante. Quindi esiste un numero $c(g)$ tale che
$$ F(gx) - F(x) = c(g) \qquad \text{per ogni } x \in G . $$ {#eq:grow-cocycle}
Da $F(ghx) - F(x) = (F(ghx) - F(hx)) + (F(hx) - F(x))$ si vede che $c \colon G' \to \mathbb{R}$ è un omomorfismo. Supponi che $c = 0$. Allora $F$ è costante su ogni classe laterale $G'x$. Le classi sono in numero finito, quindi $F$ assume un numero finito di valori, e per il @lem:grow-maximum $F$ è costante. Ma non lo è. Quindi $c(G')$ è un sottogruppo finitamente generato di $\mathbb{R}$ diverso da $0$. Non ha elementi di ordine finito tranne $0$, quindi è isomorfo a $\mathbb{Z}^r$ con $r \geq 1$ (@cor:fab-torsion-free), e si proietta su tutto $\mathbb{Z}$.

*Passo 3: il nucleo.* Per la @prop:grow-invariant $G'$ ha crescita polinomiale con lo stesso $d$ e un'altra costante. Sia $K$ il nucleo di $G' \to \mathbb{Z}$, e sia $t \in G'$ con immagine $1$. Per il @lem:grow-kernel $K$ è finitamente generato e $b_K(n) \leq C'n^{d-1}$. Per l'affermazione per $d - 1$, il gruppo $K$ ha un sottogruppo nilpotente di qualche indice finito $m$. Come nel Passo 2 della dimostrazione del @thm:grow-milnor-wolf, sia $N$ l'intersezione di tutti i sottogruppi di indice $m$ in $K$. È nilpotente, $tNt^{-1} = N$, e $N\langle t \rangle$ ha indice finito in $G'$, quindi anche in $G$.

Il gruppo $N \langle t \rangle$ è finitamente generato ed è risolubile, poiché $N$ è risolubile e il quoziente per $N$ è ciclico (@thm:solv-closure). Ha crescita polinomiale, quindi per il @thm:grow-milnor-wolf è virtualmente nilpotente. Un sottogruppo nilpotente di indice finito in esso ha indice finito in $G$. Questo dimostra l'affermazione per $d$.
:::

Ogni ipotesi ha il suo ruolo. Che $G$ sia infinito dà la funzione $F$. La crescita subesponenziale basta per $F$ e per il lemma di Milnor. La potenza $n^d$ è necessaria per la dimensione finita, per il gruppo unitario e per l'induzione.

La dimostrazione non è costruttiva: non trova il sottogruppo nilpotente né una maggiorazione per il suo indice. Ma dà più di quanto afferma. Per l'@eq:grow-bass il grado di un gruppo virtualmente nilpotente è un intero. Quindi un gruppo con $b(n) \leq Cn^{2.5}$ ha $b(n) \leq C'n^2$.

## Rigidità

::: corollary cor:grow-rigidity (Gruppi come i gruppi nilpotenti)
Siano $G$ e $H$ gruppi finitamente generati quasi-isometrici. Se $H$ è virtualmente nilpotente, allora $G$ è virtualmente nilpotente.
:::

::: proof
$H$ ha crescita polinomiale. Per la @prop:grow-invariant $b_G \lesssim b_H$, quindi $G$ ha crescita polinomiale. Usa il @thm:grow-gromov.
:::

Quindi una proprietà algebrica è visibile da lontano. Il corollario non afferma che $G$ e $H$ sono commensurabili.

::: example ex:grow-rigid-plane (Gruppi che sembrano $\mathbb{Z}^k$ per $k$ piccolo)
Sia $G$ quasi-isometrico a $\mathbb{Z}^k$ con $k \leq 3$. Allora $G$ ha un sottogruppo nilpotente $N$ di indice finito con $\sum i r_i = k$ per l'@eq:grow-bass. Per l'@eq:grow-commutators i commutatori dei generatori di $N/\gamma_2$ generano $\gamma_2/\gamma_3$. Se $r_1 \leq 1$, allora al più un generatore ha ordine infinito, e $\gamma_2/\gamma_3$ è finito. Quindi $r_2 \geq 1$ richiede $r_1 \geq 2$ e $k \geq 4$. Quindi $r_2 = 0$, e di nuovo per l'@eq:grow-commutators tutti i quozienti successivi sono finiti. Quindi $\gamma_2$ è finito e $r_1 = k$.

Il gruppo $N$ agisce sul gruppo finito $\gamma_2$ per coniugazione, e il nucleo $M$ di questa azione ha indice finito. I commutatori di $M$ stanno in $\gamma_2$ e commutano con $M$, quindi $[u^m, v] = [u, v]^m = 1$ per $m = |\gamma_2|$ e $u, v \in M$. Allora il centro di $M$ contiene tutti gli $u^m$. Contiene anche i commutatori di $M$. Quindi il quoziente di $M$ per il suo centro è abeliano e finitamente generato, e $u^m = 1$ in esso per ogni $u$. Quindi è finito, e $G$ è virtualmente $\mathbb{Z}^k$.
:::

::: check chk:grow-gromov
1. Quale $V$, quale $\Phi$ e quale $c$ dà la dimostrazione per $G = \mathbb{Z}^2$?
2. Quale passo fallisce per primo per il gruppo libero $F_2$?
3. Sia $b_G(n) \leq Cn^d$ con $d < 1$. Che cosa dice il @lem:grow-kernel per $G$?
:::
