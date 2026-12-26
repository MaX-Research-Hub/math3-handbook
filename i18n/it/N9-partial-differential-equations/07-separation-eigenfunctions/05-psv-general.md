---
title: Un qualsiasi aperto limitato
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/05-psv-general.md
source_hash: "db79d1a7"
translator: agent
reviewed_by: ""
---

Per una piastra a forma di L, o per una piastra con un bordo irregolare, nessuna formula dà le autofunzioni. Dimostriamo ora che esistono per ogni aperto limitato $U \subset \mathbb{R}^n$, $U \ne \varnothing$, senza nessuna condizione sul bordo. Prima ci sono due domande. In quale spazio cerchiamo, e che cosa significa «$u = 0$ su $\partial U$» per un bordo irregolare?

## Lo spazio dell'energia

::: definition def:psv-energy (Spazio dell'energia)
Lo **spazio dell'energia** $V(U)$ è l'insieme di tutte le $u \in L^2(U)$ per cui esistono funzioni $v_j \in C_c^\infty(U)$ tali che $v_j \to u$ in $L^2(U)$ e ogni successione $\partial_i v_j$, con $1 \le i \le n$, converge in $L^2(U)$. I limiti formano il vettore $\nabla u$. Per $u, v \in V(U)$ poni $D(u, v) = \int_U \nabla u \cdot \nabla v \, dx$.
:::

::: lean def:psv-energy
:::

Il vettore $\nabla u$ non dipende dalla successione. Sia $F_i$ il limite di $\partial_i v_j$ e sia $\psi \in C_c^\infty(U)$. L'integrazione per parti per $v_j$ e il limite $j \to \infty$, reso lecito dalla disuguaglianza di Cauchy-Schwarz, danno
$$ \int_U F_i \, \psi \, dx = -\int_U u \, \partial_i \psi \, dx . $$ {#eq:psv-gradient}
Il secondo membro contiene solo $u$, e le funzioni test sono dense in $L^2(U)$ (@thm:lcvx-mollifier-density). Quindi $u$ determina $F_i$.

Le funzioni di $V(U)$ sono limiti di funzioni che si annullano vicino al bordo $\partial U$. Questo è il nostro significato del valore $0$ sul bordo. Non richiede di parlare del valore in un singolo punto del bordo. N11 studia questo spazio sotto il nome $H_0^1(U)$.

::: proposition prop:psv-poincare (Disuguaglianza di Poincaré per valori al bordo nulli) {lean="none: Mathlib has no Poincare inequality for functions with zero boundary values"}
Sia $U$ compreso tra due piani paralleli a distanza $d$. Allora
$$ \int_U u^2 \, dx \le \Big( \frac d\pi \Big)^2 D(u, u) \qquad \text{per ogni } u \in V(U) , $$ {#eq:psv-poincare}
e $V(U)$ con il prodotto scalare $D$ è uno spazio di Hilbert.
:::

Questa è la **disuguaglianza di Poincaré per valori al bordo nulli**, e l'@exr:psv-poincare chiede la dimostrazione. Una funzione che è $0$ sul bordo non può essere grande senza un gradiente grande.

::: definition def:psv-eigenvalue (Autovalore di Dirichlet)
Un numero $\lambda$ è un **autovalore di Dirichlet** di $U$ se esiste una funzione $u \in V(U)$, $u \ne 0$, tale che
$$ D(u, v) = \lambda \int_U u v \, dx \qquad \text{per ogni } v \in V(U) . $$ {#eq:psv-weak-eigen}
Una funzione $u$ di questo tipo è un'autofunzione relativa a $\lambda$.
:::

::: lean def:psv-eigenvalue
:::

La scelta $v = u$ dà $\lambda > 0$. Se $u$ e $v$ sono autofunzioni per $\lambda \ne \mu$, allora $\lambda \langle u, v \rangle = D(u, v) = \mu \langle u, v \rangle$, quindi sono ortogonali in $L^2(U)$.

::: proposition prop:psv-classical (Autofunzioni classiche) {lean="none: needs the Green identity on a bounded domain and elliptic regularity, which Mathlib does not have"}
Sia $u$ continua su $\overline U$ e di classe $C^2$ in $U$, con $u = 0$ su $\partial U$ e $\int_U |\nabla u|^2 \, dx < \infty$. Allora $u \in V(U)$, con il gradiente usuale. Se inoltre $-\Delta u = \lambda u$ in $U$ e $u \ne 0$, allora $u$ è un'autofunzione per l'autovalore di Dirichlet $\lambda$.
:::

::: proof
Prendi $\eta \in C^\infty(\mathbb{R})$ con $\eta(s) = 0$ per $|s| \le 1$ e $\eta(s) = s$ per $|s| \ge 2$, e poni $u_\varepsilon = \varepsilon \eta(u/\varepsilon)$. Questa funzione è $0$ fuori dal compatto $\{ |u| \ge \varepsilon \} \subset U$, e $u_\varepsilon \to u$ uniformemente. Il suo gradiente $\eta'(u/\varepsilon) \nabla u$ è al più $C |\nabla u|$ e tende a $\nabla u$ dove $u \ne 0$. In un punto con $u = 0$ e $\nabla u \ne 0$ l'insieme $\{ u = 0 \}$ è un grafico, che ha misura nulla. Quindi $\nabla u_\varepsilon \to \nabla u$ quasi ovunque, e in $L^2(U)$ per la convergenza dominata. Le regolarizzate di $u_\varepsilon$ sono funzioni test, e convergono a $u_\varepsilon$ uniformemente insieme ai loro gradienti. Quindi $u \in V(U)$.

Per $v \in C_c^\infty(U)$ l'integrazione per parti dà $D(u, v) = -\int_U \Delta u \, v \, dx = \lambda \langle u, v \rangle$. Entrambi i membri sono continui in $v$ rispetto alla norma di $V(U)$, quindi la relazione vale per ogni $v \in V(U)$.
:::

Quindi i prodotti della @prop:psv-rectangle con seni e quelli del @thm:psv-disc sono autofunzioni nel nuovo senso. Ciascuno dei due sistemi è completo, e un'autofunzione per un altro $\lambda$ sarebbe ortogonale a tutto il sistema. Perciò gli elenchi per il rettangolo e per il disco sono completi.

## Esistenza

::: theorem thm:psv-eigenfunctions (Autofunzioni di un aperto limitato) {lean="none: Mathlib has no Sobolev space H^1_0 of a bounded open set and no Rellich compactness theorem"}
Sia $U \subset \mathbb{R}^n$ limitato, aperto e non vuoto.

1. Gli autovalori di Dirichlet formano una successione $0 < \lambda_1 \le \lambda_2 \le \cdots$ con $\lambda_k \to \infty$, in cui ogni autovalore compare tante volte quanta è la dimensione, finita, del suo autospazio. Esistono autofunzioni $\varphi_k$ per $\lambda_k$ che formano un sistema ortonormale completo di $L^2(U)$.
2. A meno di una modifica su un insieme di misura nulla, ogni $\varphi_k$ è di classe $C^\infty$ in $U$, dove $-\Delta \varphi_k = \lambda_k \varphi_k$.
3. Sia $u = \sum c_k \varphi_k \in L^2(U)$. Allora $u \in V(U)$ se e solo se $\sum \lambda_k c_k^2 < \infty$. In tal caso $D(u, u) = \sum \lambda_k c_k^2$, e la serie converge a $u$ anche in $V(U)$.
:::

Il piano prevede quattro passi.

1. Risolviamo $-\Delta u = f$ in $V(U)$ con il teorema di Riesz-Fréchet. Questo dà un operatore $G$ con $u = Gf$.
2. Gli insiemi limitati di $V(U)$ hanno chiusura compatta in $L^2(U)$. Quindi $G$ è compatto, e il teorema spettrale dà la parte 1.
3. La funzione $e^{\sqrt\lambda s} u(x)$ è armonica in $U \times \mathbb{R}$ per il lemma di Weyl. Questo dà la parte 2.
4. Confrontiamo i due prodotti scalari per la parte 3.

::: proof
*Passo 1.* Sia $f \in L^2(U)$. Per l'@eq:psv-poincare l'applicazione $v \mapsto \langle f, v \rangle$ è un funzionale limitato sullo spazio di Hilbert $V(U)$. Quindi per il @thm:hilb-riesz-frechet esiste un unico $Gf \in V(U)$ tale che
$$ D(Gf, v) = \langle f, v \rangle \qquad \text{per ogni } v \in V(U) . $$ {#eq:psv-green-operator}
Ponendo $v = Gf$ ottieni $D(Gf, Gf) \le \lVert f \rVert \lVert Gf \rVert \le \frac d\pi \lVert f \rVert D(Gf, Gf)^{1/2}$. Quindi $G$ è limitato da $L^2(U)$ a $V(U)$. Poiché $\langle f, Gh \rangle = D(Gf, Gh)$, $G$ è autoaggiunto su $L^2(U)$. Se $Gf = 0$, allora $f$ è ortogonale a tutte le funzioni test, quindi $f = 0$.

*Passo 2.* Mostriamo che $\mathcal{F} = \{ v \in V(U) : D(v, v) \le 1 \}$ ha chiusura compatta in $L^2(U)$. Prolunga i suoi elementi con $0$ a tutto $\mathbb{R}^n$. Verifichiamo le tre condizioni del @thm:lsp-kolmogorov-riesz per $p = 2$.

- $\mathcal{F}$ è limitato in $L^2(\mathbb{R}^n)$, per l'@eq:psv-poincare.
- Per una funzione test $v$ e $h \in \mathbb{R}^n$, $v(x + h) - v(x) = \int_0^1 h \cdot \nabla v(x + th) \, dt$. La disuguaglianza di Cauchy-Schwarz e il teorema di Fubini danno $\int |v(x + h) - v(x)|^2 dx \le |h|^2 D(v, v)$. Per passaggio al limite questo vale per ogni $v \in V(U)$. Quindi le funzioni traslate sono uniformemente vicine a quelle di partenza.
- Le funzioni sono $0$ fuori da una palla che contiene $U$.

Quindi $G$ è compatto come operatore su $L^2(U)$. È iniettivo, e per il @thm:cst-spectral ha un sistema ortonormale completo di autovettori $\varphi_k$ con $G\varphi_k = \mu_k \varphi_k$. Lo spazio $L^2(U)$ ha dimensione infinita, quindi la successione è infinita, e $\mu_k \to 0$. Per l'@eq:psv-green-operator, $Gu = \mu u$ con $\mu \ne 0$ significa $D(u, v) = \frac1\mu \langle u, v \rangle$ per ogni $v$. Quindi gli autovalori di Dirichlet sono i numeri $\lambda_k = \frac{1}{\mu_k} > 0$, con gli stessi autospazi.

*Passo 3.* Sia $u$ un'autofunzione per $\lambda$, e poni $W(x, s) = e^{\sqrt\lambda s} u(x)$ su $U \times \mathbb{R}$. Verifichiamo la condizione del lemma di Weyl (@thm:plp-weyl). Sia $\psi \in C_c^\infty(U \times \mathbb{R})$. Per ogni $s$ la funzione $\psi(\cdot, s)$ è una funzione test su $U$. Per l'@eq:psv-gradient, con $\partial_i \psi$ al posto di $\psi$, e per l'@eq:psv-weak-eigen,
$$ \int_U u \, \Delta_x \psi \, dx = -D(u, \psi(\cdot, s)) = -\lambda \int_U u \, \psi \, dx . $$
Due integrazioni per parti in $s$ danno $\int_{\mathbb{R}} e^{\sqrt\lambda s} \psi_{ss} \, ds = \lambda \int_{\mathbb{R}} e^{\sqrt\lambda s} \psi \, ds$. Moltiplica la prima identità per $e^{\sqrt\lambda s}$ e integra rispetto a $s$. Moltiplica la seconda per $u(x)$ e integra rispetto a $x$. Per il teorema di Fubini la somma è
$$ \int_{U \times \mathbb{R}} W \, ( \Delta_x \psi + \psi_{ss} ) \, dx \, ds = 0 . $$
Quindi $W$ coincide quasi ovunque con una funzione armonica $w$ su $U \times \mathbb{R}$. Per il teorema di Fubini esiste $s_0$ tale che $w(x, s_0) = e^{\sqrt\lambda s_0} u(x)$ per quasi ogni $x$. Perciò $u$ coincide quasi ovunque con $\varphi(x) = e^{-\sqrt\lambda s_0} w(x, s_0)$, che è di classe $C^\infty$. Per ogni funzione test $\psi$ su $U$ ottieni $\int_U (\Delta\varphi + \lambda\varphi) \psi \, dx = 0$, quindi $-\Delta\varphi = \lambda\varphi$.

*Passo 4.* Per l'@eq:psv-weak-eigen, $D(\varphi_j, \varphi_k) = \lambda_j \langle \varphi_j, \varphi_k \rangle$. Quindi le funzioni $e_k = \lambda_k^{-1/2} \varphi_k$ sono ortonormali in $V(U)$. Se $D(u, \varphi_k) = 0$ per ogni $k$, allora $\langle u, \varphi_k \rangle = 0$ per ogni $k$ e $u = 0$. Quindi sono complete in $V(U)$. Per $u \in V(U)$ vale $D(u, e_k) = \sqrt{\lambda_k} \, c_k$, e l'identità di Parseval (@thm:hilb-parseval) dà $D(u, u) = \sum \lambda_k c_k^2$ con convergenza in $V(U)$. Viceversa, supponi $\sum \lambda_k c_k^2 < \infty$. Allora le somme parziali di $\sum c_k \varphi_k$ formano una successione di Cauchy in $V(U)$. Il limite in $V(U)$ coincide con il limite in $L^2(U)$, quindi è $u$.
:::

D'ora in poi $\varphi_k$ è la funzione liscia della parte 2. Non affermiamo che $\varphi_k$ sia continua fino a $\partial U$. Per un insieme con un angolo rientrante, come nella @fig:psv-general, si può dimostrare che lo è, ma vicino al vertice il gradiente di $\varphi_1$ non è limitato. Se un disco perde il suo centro, le $\varphi_k$ non cambiano, e in questo nuovo punto del bordo $\varphi_1$ non tende a $0$.

## Il primo autovalore

Per la parte 3, $D(u, u) = \sum \lambda_k c_k^2 \ge \lambda_1 \sum c_k^2 = \lambda_1 \lVert u \rVert^2$ per $u \in V(U)$. L'uguaglianza vale solo per le autofunzioni di $\lambda_1$ e per $u = 0$. Quindi $\frac{1}{\lambda_1}$ è la costante migliore nella disuguaglianza di Poincaré.

::: proposition prop:psv-first (La prima autofunzione) {lean="none: needs the Dirichlet eigenfunctions and the Harnack inequality, which Mathlib does not have"}
Sia inoltre $U$ connesso. Allora l'autovalore $\lambda_1$ è semplice, cioè $\lambda_1 < \lambda_2$, e $\varphi_1$ non ha zeri in $U$. Ogni autofunzione per un altro autovalore assume entrambi i segni.
:::

::: proof
*Il valore assoluto.* Sia $u \in V(U)$. Mostriamo che $|u| \in V(U)$ e $D(|u|, |u|) \le D(u, u)$. Prendi funzioni test $v_j \to u$ come nella @def:psv-energy e poni $w_j = \sqrt{v_j^2 + j^{-2}} - \frac1j$. Sono funzioni test, con $\big| w_j - |v_j| \big| \le \frac1j$ e $|\nabla w_j| \le |\nabla v_j|$. Quindi $w_j \to |u|$ in $L^2(U)$. Per ogni $K$, la parte 3 del @thm:psv-eigenfunctions dà
$$ \sum_{k \le K} \lambda_k \langle |u|, \varphi_k \rangle^2 = \lim_{j \to \infty} \sum_{k \le K} \lambda_k \langle w_j, \varphi_k \rangle^2 \le \lim_{j \to \infty} D(v_j, v_j) = D(u, u) . $$
Fai tendere $K \to \infty$ e usa di nuovo la parte 3.

*Il segno.* Sia $u$ un'autofunzione per $\lambda_1$. Allora $D(|u|, |u|) \le \lambda_1 \lVert u \rVert^2$, quindi vale l'uguaglianza e anche $|u|$ è un'autofunzione per $\lambda_1$. Per il Passo 3 sopra $e^{\sqrt{\lambda_1} s} |u(x)|$ è armonica in $U \times \mathbb{R}$. Questo insieme è connesso, e la funzione è $\ge 0$. Se fosse $0$ in un punto, avrebbe lì il suo minimo e sarebbe costante per il @thm:plp-strong-maximum, quindi $u = 0$, e questo è assurdo. Quindi $u$ non ha zeri, e ha segno costante perché $U$ è connesso.

*Il resto.* Due funzioni di segno costante non sono ortogonali. Quindi l'autospazio di $\lambda_1$ ha dimensione $1$. Un'autofunzione per $\lambda \ne \lambda_1$ è ortogonale a $\varphi_1$ e non è $0$, quindi assume entrambi i segni.
:::

::: figure fig:psv-general {fig=n9-psv-general width=0.8}
La prima autofunzione della regione a forma di L, il quadrato $(0, 2)^2$ privato del suo quarto in alto a destra, calcolata con il metodo della @sec:psv-computing con passo $\frac{1}{40}$. Le linee mostrano i livelli $0.1, 0.2, \dots, 0.9$ del massimo. La funzione non ha zeri all'interno, come dice la @prop:psv-first.
:::

::: check chk:psv-general
1. La costante $1$ appartiene a $L^2(U)$. Appartiene a $V(U)$?
2. Quale delle tre condizioni del Passo 2 vale ancora per $\{ v \in C_c^\infty(\mathbb{R}^n) : D(v, v) \le 1 \}$?
3. Sia $U$ l'unione di due dischi disgiunti di raggio $1$. Quali sono $\lambda_1$ e $\lambda_2$?
4. Quale proprietà di $e^{\sqrt\lambda s} u$ rende $U \times \mathbb{R}$ più utile di $U$?
:::
