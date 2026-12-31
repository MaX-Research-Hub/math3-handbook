---
title: Il fibrato tangente
source: content/G4-manifolds/02-tangent-spaces/05-tgt-tangent-bundle.md
source_hash: "553e1fde"
translator: agent
reviewed_by: ""
---

Ogni punto di $M$ ha il suo spazio tangente. Un campo vettoriale, oggetto del Capitolo 5, sceglie un vettore tangente in ogni punto, e noi vogliamo dire quando lo fa in modo liscio. Per questo raduniamo tutti gli spazi tangenti in un'unica varietà, il fibrato tangente.

## L'insieme e le sue carte

::: definition def:tgt-tangent-bundle (Fibrato tangente)
Il **fibrato tangente** di una varietà liscia $M$ è l'unione disgiunta dei suoi spazi tangenti,
$$ TM = \bigsqcup_{p \in M} T_pM = \{ (p, v) : p \in M , \ v \in T_pM \} , $$
con la proiezione $\pi \colon TM \to M$, $\pi(p, v) = p$. La fibra $\pi^{-1}(p)$ è lo spazio tangente $T_pM$.
:::

::: lean def:tgt-tangent-bundle
:::

Spesso scriviamo $v$ al posto di $(p, v)$ quando $p$ è chiaro. Una carta dà coordinate sulla parte di $TM$ che sta sopra di essa. Sia $(U, \varphi) = (x^i)$ una carta liscia di $M$. Ogni $v \in T_pM$ con $p \in U$ ha le componenti $v^i = v(x^i)$ dell'@eq:tgt-components. Definisciamo
$$ \tilde{\varphi} \colon \pi^{-1}(U) \to \varphi(U) \times \mathbb{R}^n , \qquad \tilde{\varphi}\Big( p, \sum_{i=1}^n v^i \frac{\partial}{\partial x^i}\Big|_p \Big) = \big( x^1(p), \dots, x^n(p), v^1, \dots, v^n \big) . $$ {#eq:tgt-natural-chart}
Questa è la carta naturale di $TM$ associata alla carta $(U, \varphi)$. È una biiezione, poiché i vettori tangenti coordinati formano una base di ogni $T_pM$.

::: theorem thm:tgt-tangent-bundle (Il fibrato tangente è una varietà)
Sia $M$ una varietà liscia di dimensione $n$. Allora $TM$ ha una sola topologia e una sola struttura liscia in cui le carte naturali @eq:tgt-natural-chart sono carte lisce. Con esse $TM$ è una varietà liscia di dimensione $2n$, e $\pi \colon TM \to M$ è liscia.
:::

::: proof
Verifichiamo le condizioni del lemma sulle carte (@thm:smf-chart-lemma) per le carte naturali di tutte le carte lisce di $M$.

1. Ogni $\tilde{\varphi}$ è iniettiva, con immagine aperta $\varphi(U) \times \mathbb{R}^n$ in $\mathbb{R}^{2n}$.
2. Per due carte, $\tilde{\varphi}\big( \pi^{-1}(U) \cap \pi^{-1}(V) \big) = \varphi(U \cap V) \times \mathbb{R}^n$, che è aperto.
3. Sia $\tau = \psi \circ \varphi^{-1}$ l'applicazione di transizione tra due carte $(x^i)$ e $(\tilde{x}^j)$. Per l'@eq:tgt-change-components le componenti si trasformano con la matrice jacobiana di $\tau$, quindi
$$ \tilde{\psi} \circ \tilde{\varphi}^{-1}(\mathbf{x}, \mathbf{v}) = \big( \tau(\mathbf{x}), \, D\tau(\mathbf{x}) \mathbf{v} \big) . $$ {#eq:tgt-bundle-transition}
Gli elementi di $D\tau(\mathbf{x})$ sono lisci in $\mathbf{x}$, quindi questa applicazione è liscia.
4. $M$ è coperta da un numero numerabile di domini di carta, poiché è a base numerabile, e le loro controimmagini coprono $TM$.
5. Siano $\xi \ne \eta$ in $TM$. Se $\pi(\xi) = \pi(\eta)$, un solo dominio di carta li contiene tutti e due. Altrimenti, $M$ è di Hausdorff, quindi $\pi(\xi)$ e $\pi(\eta)$ appartengono a domini di carta disgiunti $U$ e $V$, e allora $\pi^{-1}(U)$ e $\pi^{-1}(V)$ sono disgiunti.

Quindi $TM$ è una varietà topologica di dimensione $2n$, e le carte naturali formano un atlante liscio. Nella carta naturale e in $\varphi$, il rappresentante locale di $\pi$ è $(\mathbf{x}, \mathbf{v}) \mapsto \mathbf{x}$, che è liscio.
:::

::: lean thm:tgt-tangent-bundle
:::

L'applicazione di transizione @eq:tgt-bundle-transition è lineare su ogni fibra. Sposta il punto base con $\tau$ e il vettore con la matrice $D\tau(\mathbf{x})$. Questo è lo schema di un fibrato vettoriale, che il Capitolo 6 definisce in generale.

Per un insieme aperto $U \subseteq \mathbb{R}^n$, la carta identità dà una carta naturale, e $TU = U \times \mathbb{R}^n$. Un punto di $TU$ è un punto base con una freccia in esso.

## Circonferenza e sfera

::: example ex:tgt-circle-bundle (Il fibrato tangente della circonferenza)
$TS^1$ è diffeomorfo al cilindro $S^1 \times \mathbb{R}$. Per $p = (\cos\theta, \sin\theta)$, sia $\partial_\theta|_p$ la velocità in $0$ della curva $t \mapsto (\cos(\theta + t), \sin(\theta + t))$. Non dipende dalla scelta di $\theta$. In una carta angolare, l'inversa di $\theta \mapsto (\cos\theta, \sin\theta)$ su un intervallo aperto di lunghezza minore di $2\pi$, questo vettore è il vettore tangente coordinato $\partial/\partial\theta$. Definiamo
$$ F \colon S^1 \times \mathbb{R} \to TS^1 , \qquad F(p, t) = \big( p, \, t \, \partial_\theta|_p \big) . $$
In una carta angolare su $S^1$ e nella sua carta naturale su $TS^1$, il rappresentante locale di $F$ è $(\theta, t) \mapsto (\theta, t)$. Quindi $F$ e la sua inversa sono lisce, e $F$ è un diffeomorfismo.
:::

La @fig:tgt-tangent-bundle mostra la figura. Le rette tangenti alla circonferenza nel piano si incontrano tra loro. In $TS^1$ sono disgiunte, e raddrizzando ognuna in verticale nel suo punto si ottengono le generatrici di un cilindro.

::: figure fig:tgt-tangent-bundle {fig=g4-tgt-tangent-bundle width=1.0}
Il fibrato tangente della circonferenza. (a) La circonferenza nel piano con le sue rette tangenti in dodici punti, ognuna segnata con il vettore $\partial_\theta$; le rette si incontrano nel piano. (b) Le stesse rette messe in verticale, come fibre di $TS^1 = S^1 \times \mathbb{R}$. I punti di ogni fibra portano i vettori $t \, \partial_\theta$, all'altezza $t$, e un campo vettoriale è disegnato come una curva sul cilindro.
:::

Per $S^2$ non esiste una figura di prodotto analoga. Per la @prop:tgt-level-set, $TS^2$ è l'insieme delle coppie $(\mathbf{p}, \mathbf{v}) \in \mathbb{R}^3 \times \mathbb{R}^3$ con $\lVert \mathbf{p} \rVert = 1$ e $\mathbf{p} \cdot \mathbf{v} = 0$, una varietà di dimensione $4$ in $\mathbb{R}^6$. Un diffeomorfismo $S^2 \times \mathbb{R}^2 \to TS^2$ lineare sulle fibre darebbe due campi vettoriali su $S^2$ indipendenti in ogni punto. Il Capitolo 10 dimostra che ogni campo vettoriale su $S^2$ si annulla da qualche parte, quindi un'applicazione così non esiste. Il fibrato tangente di $S^2$ è attorcigliato, quello di $S^1$ no.

## Il differenziale globale

I differenziali di un'applicazione liscia nei vari punti si uniscono in un'unica applicazione.

::: proposition prop:tgt-global-differential (Il differenziale globale)
Sia $F \colon M \to N$ liscia. L'applicazione $dF \colon TM \to TN$, $dF(p, v) = \big( F(p), dF_p(v) \big)$, è liscia, e $d(G \circ F) = dG \circ dF$ per ogni $G \colon N \to P$ liscia.
:::

::: proof
In carte naturali, per l'@eq:tgt-differential-coordinates, il rappresentante locale di $dF$ è
$$ (\mathbf{x}, \mathbf{v}) \mapsto \big( \hat{F}(\mathbf{x}), \, D\hat{F}(\mathbf{x}) \mathbf{v} \big) , $$
che è liscio, poiché gli elementi di $D\hat{F}(\mathbf{x})$ sono lisci. La regola di composizione è il @thm:tgt-chain-rule in ogni punto.
:::

::: lean prop:tgt-global-differential
:::

Ad esempio, il differenziale dell'inclusione $\iota \colon S^2 \to \mathbb{R}^3$ è l'applicazione $TS^2 \to T\mathbb{R}^3 = \mathbb{R}^3 \times \mathbb{R}^3$ che manda $(\mathbf{p}, v)$ in $(\mathbf{p}, d\iota_{\mathbf{p}}(v))$. La sua immagine è l'insieme delle coppie descritto sopra, ed è questo il senso in cui $TS^2$ è un insieme di $\mathbb{R}^6$. Il differenziale di una rotazione $A$ di $S^2$ è $(\mathbf{p}, \mathbf{v}) \mapsto (A\mathbf{p}, A\mathbf{v})$.

Il fibrato tangente di una varietà di dimensione $n$ ha dimensione $2n$, e possiamo disegnarlo solo per $n = 1$. Per $n = 2$ disegniamo un piano in ogni punto, come nella @fig:tgt-opening, e ricordiamo che i piani non si incontrano in $TM$.

::: check chk:tgt-tangent-bundle
1. Scrivi l'applicazione di transizione @eq:tgt-bundle-transition di $T\mathbb{R}^2$ tra la carta cartesiana e la carta polare, nel punto con $r = 2$, $\theta = 0$.
2. La sezione nulla $p \mapsto (p, 0)$ è un'applicazione liscia $M \to TM$? Usa una carta naturale.
3. Qual è la dimensione di $T(TM)$?
:::
