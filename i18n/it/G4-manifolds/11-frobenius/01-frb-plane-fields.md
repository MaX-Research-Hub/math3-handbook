---
title: Campi di piani nello spazio
source: content/G4-manifolds/11-frobenius/01-frb-plane-fields.md
source_hash: "eb6c4d30"
translator: agent
reviewed_by: ""
---

In ogni punto $(x, y, z)$ di $\mathbb{R}^3$ prendi il piano dei vettori $v$ con $dz(v) = 0$, il piano orizzontale. Questi piani si incastrano tra loro: la superficie $z = c$ per il punto li ha come piani tangenti. Ora prendi il piano dei vettori $v$ con $(dz - y \, dx)(v) = 0$. Contiene $\partial/\partial y$ e $\partial/\partial x + y \, \partial/\partial z$. Lungo l'asse $x$ è orizzontale, e lungo una retta parallela all'asse $y$ ruota, con pendenza $y$ nella direzione di $x$. La @fig:frb-contact mostra tutte e due le rette. Questa sezione si chiede quali campi di piani si incastrino in superfici.

::: figure fig:frb-contact (Piani di contatto) {fig=g4-frb-contact width=1.0}
I piani $\ker(dz - y \, dx)$. (a) Lungo l'asse $x$, dove $y = 0$, tutti i piani sono orizzontali. (b) Lungo la retta $x = 0$, $z = 0$, parallela all'asse $y$, il piano in $(0, y, 0)$ contiene $\partial/\partial y$ e ha pendenza $y$ nella direzione di $x$. Ruota attorno alla retta al crescere di $y$, e non è mai verticale.
:::

## Distribuzioni

::: definition def:frb-distribution (Distribuzione)
Sia $M$ una varietà liscia di dimensione $n$, e sia $1 \le k \le n$. Una **distribuzione su una varietà** $M$, di rango $k$, è una scelta di un sottospazio lineare $\mathcal{D}_p \subseteq T_pM$ di dimensione $k$ in ogni $p \in M$, liscia nel senso seguente. Ogni punto di $M$ ha un intorno $U$ con campi vettoriali lisci $X_1, \dots, X_k$ su $U$ che sono una base di $\mathcal{D}_q$ in ogni $q \in U$. Questi campi formano un riferimento locale di $\mathcal{D}$. Un campo vettoriale $X$ su un insieme aperto $U$ appartiene a $\mathcal{D}$ quando $X_q \in \mathcal{D}_q$ per ogni $q \in U$.
:::

::: lean def:frb-distribution
:::

L'unione degli spazi $\mathcal{D}_p$ è un sottofibrato di $TM$ di rango $k$, come nella @sec:vbd-constructions, e ogni sottofibrato di $TM$ nasce così. Una distribuzione di rango $1$ è un campo di rette, e una di rango $2$ è un campo di piani. La parola non ha nulla a che fare con le distribuzioni dell'analisi.

Gli esempi di questo capitolo vengono da campi vettoriali e da $1$-forme. Un campo vettoriale $X$ senza zeri genera una distribuzione di rango $1$. Sia $\theta$ una $1$-forma su $M$ senza zeri. Allora $\ker\theta$ è una distribuzione di rango $n - 1$. Per vederlo, scrivi $\theta = a_1 dx^1 + \dots + a_n dx^n$ in una carta in $p$. Qualche $a_i(p) \ne 0$, diciamo $a_n(p)$, e allora $a_n \ne 0$ in un intorno di $p$. I campi
$$ X_i = \frac{\partial}{\partial x^i} - \frac{a_i}{a_n} \frac{\partial}{\partial x^n} , \qquad 1 \le i \le n - 1 , $$ {#eq:frb-kernel-frame}
sono indipendenti, poiché le loro prime $n - 1$ componenti sono quelle di $\partial/\partial x^i$, e $\theta(X_i) = 0$. Quindi formano un riferimento locale di $\ker\theta$. Lo stesso argomento mostra che il nucleo comune di $m$ $1$-forme indipendenti è una distribuzione di rango $n - m$. Intorno a ogni punto un minore $m \times m$ della loro matrice dei coefficienti è invertibile, e la regola di Cramer dà un riferimento come sopra.

::: example ex:frb-four-fields (Quattro campi di piani)
1. Su $\mathbb{R}^3$, $\ker dz$ ha il riferimento globale $\partial/\partial x$, $\partial/\partial y$.
2. Su $\mathbb{R}^3$, $\ker(dz - y \, dx)$ ha il riferimento globale dato dall'@eq:frb-kernel-frame,
$$ X = \frac{\partial}{\partial x} + y \frac{\partial}{\partial z} , \qquad Y = \frac{\partial}{\partial y} . $$ {#eq:frb-contact-frame}
3. Su $\mathbb{R}^3 \setminus \{0\}$, il piano $\mathcal{D}_p = p^\perp$ è il nucleo di $x \, dx + y \, dy + z \, dz$, ed è il piano tangente alla sfera centrata in $0$ per $p$. Intorno a ogni punto due dei campi di rotazione $L_x$, $L_y$, $L_z$ della @prop:vff-rotation-brackets sono indipendenti, e formano un riferimento locale.
4. Su $S^3$, sia $\mathcal{H}_q$ lo spazio generato da $X_2(q)$ e $X_3(q)$ dell'@eq:vbd-s3-frame. È il piano di $T_qS^3$ ortogonale al campo di Hopf $X_1$, cioè alla circonferenza dell'applicazione di Hopf che passa per $q$.
:::

## Rette e piani

Un campo di rette si incastra sempre in curve. Supponi che $\mathcal{D}$ abbia rango $1$ e che vicino a $p$ sia $X$ un riferimento locale. Per il teorema della scatola di flusso (@thm:vff-flow-box) esiste una carta in $p$ in cui $X = \partial/\partial x^1$. Le rette $x^2, \dots, x^n$ costanti sono allora curve le cui rette tangenti sono $\mathcal{D}$.

Un campo di piani può non incastrarsi in superfici. Supponi che una superficie $S$ per $0$ abbia i piani $\ker(dz - y \, dx)$ come piani tangenti. Questi piani non contengono $\partial/\partial z$, quindi la proiezione $(x, y, z) \mapsto (x, y)$ è iniettiva su ogni piano tangente di $S$. Per il teorema della funzione inversa, $S$ è il grafico di una funzione liscia $z = u(x, y)$ vicino a $0$. I suoi piani tangenti sono i nuclei di $dz - u_x dx - u_y dy$, quindi $u_x = y$ e $u_y = 0$. Allora $u_{xy} = 1$ e $u_{yx} = 0$, in contraddizione con la simmetria delle derivate seconde. Quindi nessuna superficie è tangente a questi piani, nemmeno vicino a un punto.

Le curve tangenti ai piani mostrano la stessa impossibilità. Vai da $0$ lungo l'asse $x$ fino a $(a, 0, 0)$, e poi lungo $\partial/\partial y$ fino a $(a, b, 0)$. Tutte e due le curve sono tangenti ai piani, poiché $dz = y \, dx = 0$ sulla prima e $dz = 0$ sulla seconda. Ora vai prima a $(0, b, 0)$ e poi lungo $X$. Lungo questa curva $y = b$ e $dz = b \, dx$, quindi termina in $(a, b, ab)$. Una superficie per $0$ tangente ai piani conterrebbe tutte e due le curve. I due punti terminali stanno sopra lo stesso punto $(a, b)$ e differiscono in altezza di $ab$, l'area del rettangolo.

::: check chk:frb-plane-fields
1. Dai un riferimento globale di $\ker(dz - x \, dy)$ su $\mathbb{R}^3$.
2. Dimostra che $\partial/\partial z$ non appartiene a $\ker(dz - y \, dx)$ in nessun punto. Quali vettori verticali vi appartengono?
3. Dimostra che $X_2(q)$ e $X_3(q)$ dell'@eq:vbd-s3-frame sono ortogonali a $X_1(q)$ e a $q$.
:::
