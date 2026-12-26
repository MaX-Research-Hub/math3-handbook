---
title: Orbite periodiche iperboliche
source: content/N10-dynamical-systems/02-hartman-grobman/06-hgr-periodic-orbits.md
source_hash: "833c73d5"
translator: agent
reviewed_by: ""
---

La @sec:orb-flows-maps ha trasformato un'orbita periodica di un flusso in un punto fisso della sua applicazione di Poincaré. Questa sezione definisce quando un'orbita di questo tipo è iperbolica, mette in relazione la definizione con i moltiplicatori di Floquet di N4 e applica il teorema di Hartman-Grobman all'applicazione di Poincaré.

## Punti periodici delle applicazioni

Sia $p$ un punto periodico di un'applicazione $f$ di periodo minimo $k$. La @sec:hgr-hyperbolic ha osservato che le derivate $Df^k(p_j)$ nei punti $p_j = f^j(p)$ del ciclo sono prodotti degli stessi fattori $Df(p_i)$ in ordini ciclici. I prodotti $XY$ e $YX$ di due matrici quadrate hanno lo stesso polinomio caratteristico, quindi queste derivate hanno tutte gli stessi autovalori, e l'iperbolicità è una proprietà dell'intero ciclo. I singoli fattori possono essere iperbolici in modi diversi, come mostra la prima domanda alla fine di questa sezione.

## Orbite periodiche dei flussi

Sia $\Gamma$ un'orbita periodica di periodo $T > 0$ di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$, passante per $\mathbf{p}$, con $\mathbf{f}$ di classe $C^1$. Per il @thm:dep-differentiable, $Y(t) = D\varphi_t(\mathbf{p})$ risolve l'equazione varionale
$$ Y' = D\mathbf{f}(\varphi_t(\mathbf{p})) \, Y , \qquad Y(0) = I , $$
un sistema lineare a coefficienti di periodo $T$. La sua matrice di monodromia (@def:lvar-monodromy) è $D\varphi_T(\mathbf{p})$. I moltiplicatori di Floquet di $\Gamma$ sono gli autovalori di questa matrice.

::: proposition prop:hgr-cycle-multipliers (Moltiplicatori di un'orbita periodica)
Con queste ipotesi, sia $P$ un'applicazione di Poincaré su una sezione $\Sigma$ passante per $\mathbf{p}$, come nel @thm:orb-poincare-map. Allora $D\varphi_T(\mathbf{p}) \, \mathbf{f}(\mathbf{p}) = \mathbf{f}(\mathbf{p})$, e
$$ \det \big( \mu I - D\varphi_T(\mathbf{p}) \big) = (\mu - 1) \det \big( \mu I - DP(\mathbf{p}) \big) . $$ {#eq:hgr-cycle-char}
Quindi i moltiplicatori di Floquet di $\Gamma$ sono $1$ insieme agli autovalori di $DP(\mathbf{p})$.
:::

::: proof
Deriva $\varphi_T(\varphi_t(\mathbf{p})) = \varphi_t(\mathbf{p})$ rispetto a $t$ in $t = 0$; la regola della catena dà $D\varphi_T(\mathbf{p}) \mathbf{f}(\mathbf{p}) = \mathbf{f}(\mathbf{p})$. Sia $W$ l'iperpiano $\{ \mathbf{w} : \mathbf{n} \cdot \mathbf{w} = 0 \}$ parallelo a $\Sigma$, in modo che $\mathbb{R}^n = \mathbb{R} \mathbf{f}(\mathbf{p}) \oplus W$. Per $\mathbf{w} \in W$ la derivata di $P(\mathbf{x}) = \varphi_{\tau(\mathbf{x})}(\mathbf{x})$ in $\mathbf{p}$ dà
$$ DP(\mathbf{p}) \mathbf{w} = D\varphi_T(\mathbf{p}) \mathbf{w} + \big( D\tau(\mathbf{p}) \mathbf{w} \big) \, \mathbf{f}(\mathbf{p}) . $$
Quindi $D\varphi_T(\mathbf{p}) \mathbf{w} = DP(\mathbf{p}) \mathbf{w} - (D\tau(\mathbf{p}) \mathbf{w}) \mathbf{f}(\mathbf{p})$, dove $DP(\mathbf{p}) \mathbf{w} \in W$. In una base formata da $\mathbf{f}(\mathbf{p})$ e da una base di $W$, la matrice di $D\varphi_T(\mathbf{p})$ è triangolare superiore a blocchi, con blocchi diagonali $1$ e $DP(\mathbf{p})$. Il suo polinomio caratteristico è il prodotto di quelli dei due blocchi.
:::

::: definition def:hgr-hyperbolic-cycle (Orbita periodica iperbolica)
Un'orbita periodica $\Gamma$ di un flusso di classe $C^1$ è un'**orbita periodica iperbolica** se nessuno dei suoi moltiplicatori di Floquet, tranne quello banale, sta sulla circonferenza unitaria. In modo equivalente, un punto $\mathbf{p}$ di $\Gamma$ è un punto fisso iperbolico di un'applicazione di Poincaré in $\mathbf{p}$.
:::

Il moltiplicatore banale $1$ appartiene alla direzione lungo l'orbita: un punto spostato lungo $\Gamma$ resta spostato della stessa quantità. Non si può mai eliminare, e per questo la definizione lo ignora. Per l'@eq:hgr-cycle-char la condizione non dipende dalla sezione, poiché il primo membro non dipende dalla sezione. Non dipende nemmeno dal punto $\mathbf{p}$ di $\Gamma$, poiché $D\varphi_T$ in due punti di $\Gamma$ sono matrici simili.

Nel piano c'è un solo moltiplicatore non banale, e l'@eq:hgr-cycle-char insieme all'@eq:lvar-det-m dà di nuovo l'@eq:pbt-multiplier: il prodotto dei due moltiplicatori è $\exp \int_0^T \operatorname{div} \mathbf{f}(\gamma(t)) \, dt$, e uno dei due è $1$. Un ciclo nel piano è iperbolico quando questo integrale non è $0$.

::: example ex:hgr-saddle-cycle (Un ciclo a sella nello spazio)
In coordinate cilindriche $(r, \theta, z)$ considera
$$ r' = 0.1 \, r (1 - r^2), \qquad \theta' = 1, \qquad z' = 0.1 \, z . $$ {#eq:hgr-saddle-cycle}
La circonferenza $r = 1$, $z = 0$ è un'orbita periodica di periodo $T = 2\pi$. Sulla sezione $\theta = 0$ l'applicazione di Poincaré è $P(r, z) = (R(r), \, e^{0.2\pi} z)$, dove $R$ è l'applicazione al tempo $2\pi$ di $r' = 0.1 r (1 - r^2)$. La derivata di $0.1 r(1 - r^2)$ in $r = 1$ è $-0.2$, quindi $R'(1) = e^{-0.4\pi} = 0.2846$. I moltiplicatori sono $1$, $0.2846$ ed $e^{0.2\pi} = 1.8745$, e il ciclo è iperbolico di tipo sella. Le soluzioni nel piano $z = 0$ tendono al ciclo, e quelle sul cilindro $r = 1$ ci tendono per $t \to -\infty$ (@fig:hgr-cycle).
:::

::: figure fig:hgr-cycle {fig=n10-hgr-cycle panels=2 width=1.0}
Il ciclo a sella dell'@eq:hgr-saddle-cycle. (a) Nello spazio: il ciclo (in colore), due soluzioni nel piano $z = 0$ che vi si avvicinano a spirale, e due soluzioni sul cilindro $r = 1$ che se ne allontanano. (b) L'applicazione di Poincaré sulla sezione $\theta = 0$, nelle coordinate $(r, z)$, con le orbite di $P$ vicino alla sua sella in $(1, 0)$. I moltiplicatori sono $0.2846$ e $1.8745$.
:::

Applicato a un'applicazione di Poincaré, il @thm:hgr-hartman-grobman descrive le soluzioni vicino a un'orbita periodica iperbolica. L'applicazione $P$ è coniugata vicino a $\mathbf{p}$ a $DP(\mathbf{p})$, quindi le intersezioni delle soluzioni vicine seguono lo schema di un'applicazione lineare. Quando tutti i moltiplicatori non banali stanno all'interno della circonferenza unitaria, ogni soluzione vicina tende a $\Gamma$. Quando alcuni stanno dentro e altri fuori, come nell'@ex:hgr-saddle-cycle, le soluzioni che tendono a $\Gamma$ formano un insieme di dimensione inferiore.

::: check chk:hgr-periodic-orbits
1. Un'applicazione del piano ha un $2$-ciclo $\{p_0, p_1\}$ con $Df(p_0) = \operatorname{diag}(2, \frac14)$ e $Df(p_1) = \operatorname{diag}(\frac13, 3)$. Il ciclo è iperbolico?
2. Modifica l'@eq:hgr-saddle-cycle ponendo $z' = -0.1 z$. Quali sono i moltiplicatori e che tipo di ciclo è?
3. Perché un'orbita periodica di un flusso ha sempre il moltiplicatore $1$, mentre un punto periodico di un'applicazione può non averlo?
:::
