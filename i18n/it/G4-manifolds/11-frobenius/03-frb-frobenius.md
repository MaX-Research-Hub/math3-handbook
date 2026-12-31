---
title: Il teorema di Frobenius
source: content/G4-manifolds/11-frobenius/03-frb-frobenius.md
source_hash: "2fde2346"
translator: agent
reviewed_by: ""
---

Il campo di piani $du = yu \, dx + xu \, dy$ su $\mathbb{R}^3$ sembra curvo, ma è un campo piatto travestito. Poni $w = u e^{-xy}$. Allora
$$ dw = e^{-xy} \big( du - yu \, dx - xu \, dy \big) , $$
quindi i piani sono $\ker dw$, e nella carta $(x, y, w)$ sono i piani orizzontali. Le loro superfici integrali sono $u = c \, e^{xy}$. La @fig:frb-flat-chart mostra le superfici prima e dopo il cambio di carta. Questa sezione dimostra che ogni distribuzione involutiva ha carte come questa.

::: figure fig:frb-flat-chart {fig=g4-frb-flat-chart width=1.0}
Una carta piatta. (a) Le superfici integrali $u = c \, e^{xy}$ dei piani $du = yu \, dx + xu \, dy$ sul quadrato $\lvert x \rvert, \lvert y \rvert \le 1$, per cinque valori di $c$. (b) Le stesse superfici nella carta $(x, y, w)$ con $w = u e^{-xy}$, dove diventano i piani paralleli $w = c$.
:::

::: definition def:frb-flat-chart (Carta piatta)
Sia $\mathcal{D}$ una distribuzione di rango $k$ su $M$. Una carta $(U, (x^i))$ è piatta per $\mathcal{D}$ quando $\mathcal{D}_q$ è generata da $\partial/\partial x^1, \dots, \partial/\partial x^k$ in $q$, per ogni $q \in U$.
:::

::: lean def:frb-flat-chart
:::

In una carta piatta le sezioni $x^{k+1} = c^{k+1}, \dots, x^n = c^n$ sono varietà integrali. Quindi una distribuzione che ha una carta piatta in ogni punto è integrabile. Su $\mathbb{R}^3 \setminus \{0\}$ gli angoli sferici e il raggio, in questo ordine, danno carte piatte per i piani $p^\perp$ lontano dall'asse $z$, e dopo una rotazione anche vicino a quest'asse.

::: theorem thm:frb-frobenius (Il teorema di Frobenius) {lean="none: Mathlib has no Frobenius theorem"}
Per una distribuzione $\mathcal{D}$ di rango $k$ su $M$ sono equivalenti:

1. $\mathcal{D}$ è involutiva.
2. $\mathcal{D}$ è integrabile.
3. Ogni punto di $M$ ha una carta piatta per $\mathcal{D}$.
:::

L'enunciato è il **teorema di Frobenius**. Una carta piatta dà varietà integrali, quindi 3 implica 2, e 2 implica 1 per il @thm:frb-integrable-involutive. Il lavoro consiste nel passare dale parentesi alle carte. La dimostrazione procede per induzione su $k$, e il caso $k = 1$ è il teorema della scatola di flusso. Nel passo induttivo raddrizziamo un campo di $\mathcal{D}$, mostriamo che $\mathcal{D}$ non varia lungo il suo flusso e passiamo a una distribuzione di rango $k - 1$ su una sezione.

::: proof
Dimostriamo che 1 implica 3 per induzione su $k$. La questione è locale, quindi sia $M$ un insieme aperto di $\mathbb{R}^n$ e $p = 0$. Per $k = 1$, per un riferimento locale $X$ di $\mathcal{D}$ si ha $X_0 \ne 0$, e il @thm:vff-flow-box dà una carta in cui $X = \partial/\partial x^1$. Quella carta è piatta.

Sia $k \ge 2$ e supponi il risultato per il rango $k - 1$. Prendi un riferimento locale $X_1, \dots, X_k$ di $\mathcal{D}$ vicino a $0$. Per il @thm:vff-flow-box esiste una carta $(y^i)$ in $0$, con $y(0) = 0$, in cui $X_1 = \partial/\partial y^1$. Sostituisci $X_j$ con $X_j - (X_j y^1) X_1$ per $j \ge 2$. I nuovi campi formano ancora un riferimento locale, e ora $X_j y^1 = 0$: la componente di $X_j$ lungo $\partial/\partial y^1$ è $0$ per $j \ge 2$. Restringi la carta a un cubo $U = (-\varepsilon, \varepsilon)^n$ nelle coordinate $y$.

Passo 1: $\mathcal{D}$ non varia lungo $y^1$. Nella carta $X_1$ è costante, quindi $[X_1, X_j] = \partial X_j / \partial y^1$, la derivata di ogni componente. La sua componente lungo $\partial/\partial y^1$ è $\partial(X_j y^1)/\partial y^1 = 0$. Poiché $\mathcal{D}$ è involutiva, $[X_1, X_j] = \sum_l c_j^l X_l$ con coefficienti lisci $c_j^l$, e applicando i due membri a $y^1$ si ottiene $c_j^1 = 0$. Quindi per $j \ge 2$
$$ \frac{\partial X_j}{\partial y^1} = \sum_{l \ge 2} c_j^l X_l . $$ {#eq:frb-frame-ode}
Fissato $u = (y^2, \dots, y^n)$, sia $W(t)$ la matrice $n \times (k-1)$ con colonne $X_2, \dots, X_k$ in $(t, u)$. Allora l'@eq:frb-frame-ode dice $W' = W C$, dove $C(t)$ è la matrice $(c_j^l)$. Sia $\Phi$ la soluzione di $\Phi' = \Phi C$ con $\Phi(0) = I$. Allora $\Phi(t)$ è invertibile: $(\det\Phi)' = \operatorname{tr} C \det\Phi$ e $\det\Phi(0) = 1$, quindi $\det\Phi(t)$ è l'esponenziale dell'integrale di $\operatorname{tr} C$, che non è $0$. Inoltre $W(0)\Phi(t)$ soddisfa la stessa equazione lineare di $W$ con lo stesso valore in $t = 0$. Quindi $W(t) = W(0)\Phi(t)$, e le colonne di $W(t)$ generano lo stesso spazio di quelle di $W(0)$.

Passo 2: una distribuzione su una sezione. Sia $V = (-\varepsilon, \varepsilon)^{n-1}$, con coordinate $u$. Per il Passo 1 lo spazio generato $\mathcal{E}_u$ da $X_2, \dots, X_k$ in $(t, u)$ non dipende da $t$. Sta nello spazio generato da $\partial/\partial y^2, \dots, \partial/\partial y^n$, quindi è una distribuzione di rango $k - 1$ su $V$, con riferimento locale $X_2(0, u), \dots, X_k(0, u)$. È involutiva. I campi $Y$, $Z$ in $\mathcal{E}$ su $V$ si prolungano a $U$ in modo da non dipendere da $y^1$, e allora appartengono a $\mathcal{D}$. Il loro parentesi in $U$ è l'estensione del loro parentesi in $V$. Sta in $\mathcal{D}$ e non ha componente lungo $\partial/\partial y^1$, quindi appartiene allo spazio generato da $X_2, \dots, X_k$, che è $\mathcal{E}$.

Passo 3: la carta. Per l'ipotesi sul rango $k - 1$, esiste una carta $(z^2, \dots, z^n)$ di $V$ in $0$ che è piatta per $\mathcal{E}$. Poni $x = (y^1, z^2(u), \dots, z^n(u))$. La sua matrice jacobiana rispetto a $y$ è a blocchi diagonali con blocchi $1$ e $\partial z / \partial u$, quindi $x$ è una carta in $0$. La sua inversa è $(x^1, x') \mapsto (x^1, z^{-1}(x'))$. Quindi $\partial/\partial x^1 = \partial/\partial y^1 = X_1$, e per $j \ge 2$ il campo $\partial/\partial x^j$ è il prolungamento di $\partial/\partial z^j$ che non dipende da $y^1$. Quindi $\partial/\partial x^1, \dots, \partial/\partial x^k$ generano $X_1$ insieme a $\mathcal{E}$, cioè $\mathcal{D}$. La carta $x$ è piatta.
:::

## I campi che commutano sono campi coordinati

I campi coordinati commutano e sono indipendenti. Nella Sezione 5.7 abbiamo promesso l'enunciato inverso.

::: theorem thm:frb-commuting-frame (Riferimenti che commutano) {lean="none: the proof needs the theorem on commuting flows, which this library has not stated yet"}
Siano $X_1, \dots, X_k$ campi lisci vicino a $p \in M$ con $[X_i, X_j] = 0$ per ogni $i, j$, indipendenti in $p$. Esiste una carta $(x^i)$ in $p$ con $X_i = \partial/\partial x^i$ per $i \le k$.
:::

::: proof
Vicino a $p$ i campi restano indipendenti, quindi generano una distribuzione $\mathcal{D}$ di rango $k$. È involutiva, poiché tutti le parentesi sono $0$. Per il @thm:frb-frobenius esiste una carta piatta $(y^i)$ in $p$ con $y(p) = 0$. In essa ogni $X_i$ non ha componenti lungo $\partial/\partial y^a$ per $a > k$, quindi il suo flusso mantiene costanti $y^{k+1}, \dots, y^n$.

Sia $\theta^i$ il flusso di $X_i$. Per $t \in \mathbb{R}^k$ piccolo e $u \in \mathbb{R}^{n-k}$ poni
$$ \psi(t, u) = \theta^1_{t_1} \circ \theta^2_{t_2} \circ \dots \circ \theta^k_{t_k} \big( y^{-1}(0, u) \big) . $$
Per il @thm:vff-commuting-flows, nella forma locale dell'@exr:vff-commuting-local, i flussi commutano vicino a $p$. Quindi possiamo portare $\theta^i_{t_i}$ all'inizio, e allora $\partial\psi/\partial t_i = X_i \circ \psi$. Nell'origine $\partial\psi/\partial t_i = (X_i)_p$, e $\partial\psi/\partial u^a = \partial/\partial y^{k+a}|_p$. I primi $k$ vettori generano $\mathcal{D}_p$, lo spazio generato da $\partial/\partial y^1, \dots, \partial/\partial y^k$ in $p$. Quindi tutti e $n$ i vettori formano una base, e $\psi$ è un diffeomorfismo vicino a $0$ per il teorema della funzione inversa. La sua inversa $x = \psi^{-1}$ è una carta con $x^i = t_i$ per $i \le k$, e $\partial/\partial x^i = d\psi(\partial/\partial t_i) = X_i$.
:::

Per l'applicazione $\psi$ la carta piatta non serve: qualsiasi sezione per $p$ trasversale a $\mathcal{D}_p$ andrebbe bene. Con la carta piatta però si vede di più: $\psi$ trasforma ogni piano $u = \text{const}$ in una sezione della carta piatta. Per $k = 1$ la dimostrazione è quella del teorema della scatola di flusso.

Il teorema ha anche una versione con le forme. Vicino a un punto, scrivi una distribuzione di rango $k$ come nucleo comune di $1$-forme indipendenti $\theta^{k+1}, \dots, \theta^n$. Allora $\mathcal{D}$ è involutiva se e solo se
$$ d\theta^a = \sum_{b > k} \beta^a_b \wedge \theta^b \qquad \text{per }  a > k , $$ {#eq:frb-differential-ideal}
per opportune $1$-forme $\beta^a_b$. In parole, l'ideale di forme generato dalle $\theta^a$ è chiuso rispetto a $d$. Enunciamo questo risultato senza dimostrazione. Per una sola forma è la @prop:frb-form-criterion, mentre l'@exr:frb-two-forms tratta il caso di due forme. Cartan costruì la sua teoria dei sistemi differenziali esterni su questa versione [@cartan1945].

::: check chk:frb-frobenius
1. Trova una carta piatta per $\ker(dz - 2x \, dx)$ su $\mathbb{R}^3$.
2. Su $\{x > 0\} \subseteq \mathbb{R}^3$ siano $X = \partial/\partial x$ e $Y = x \, \partial/\partial y$. Dimostra che generano una distribuzione involutiva, ma che non sono i primi due campi coordinati di nessuna carta. Trova un riferimento che commuta per la stessa distribuzione.
3. Su $\mathbb{R}^2 \setminus \{0\}$ dimostra che $X_1 = x \, \partial/\partial x + y \, \partial/\partial y$ e $X_2 = -y \, \partial/\partial x + x \, \partial/\partial y$ commutano, e trova una carta vicino a $(1, 0)$ con $X_i = \partial/\partial x^i$.
:::
