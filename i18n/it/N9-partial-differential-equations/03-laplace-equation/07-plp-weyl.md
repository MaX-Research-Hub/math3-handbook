---
title: Il lemma di Weyl
source: content/N9-partial-differential-equations/03-laplace-equation/07-plp-weyl.md
source_hash: "36ac00fc"
translator: agent
reviewed_by: ""
---

## Un'equazione senza derivate di $u$

Sia $C_c^\infty(U)$ l'insieme delle funzioni $\varphi$ su $U$ che hanno derivate continue di ogni ordine e sono nulle fuori da un compatto di $U$. Sia $u$ di classe $C^2$ su $U$. Due integrazioni per parti in ogni variabile spostano le derivate:
$$ \int_U \Delta u \, \varphi \, dx = \int_U u \, \Delta \varphi \, dx \qquad \text{per ogni } \varphi \in C_c^\infty(U) . $$ {#eq:plp-parts}
Non ci sono termini di bordo, perché $\varphi$ è nulla in un intorno di $\partial U$. (Prolunga con il valore $0$ a $\mathbb{R}^n$ il prodotto $\varphi u$ e gli altri prodotti, e integra lungo le rette.) Quindi una funzione armonica $u$ soddisfa $\int_U u \, \Delta\varphi \, dx = 0$ per ogni $\varphi$.

Il secondo membro non richiede derivate di $u$. Ha senso per ogni [[locally-integrable-function|funzione localmente integrabile]] $u$. Una funzione con salti o punti angolosi potrebbe soddisfare l'identità? Per altre equazioni questo accade. Per l'equazione delle onde $u_{tt} = u_{xx}$ la funzione $F(x - t)$ soddisfa l'identità corrispondente per ogni $F$ localmente integrabile. Per l'equazione di Laplace non esistono soluzioni di questo tipo.

::: theorem thm:plp-weyl (Lemma di Weyl per il laplaciano) {lean="none: Mathlib has no Weyl lemma for weakly harmonic functions or distributions"}
Sia $u$ localmente integrabile sull'aperto $U \subseteq \mathbb{R}^n$ e sia
$$ \int_U u \, \Delta \varphi \, dx = 0 \qquad \text{per ogni } \varphi \in C_c^\infty(U) . $$ {#eq:plp-weyl}
Allora esiste un'unica funzione armonica $v$ su $U$ tale che $u = v$ q.o..
:::

::: proof
Il piano prevede quattro passi. Tronca $u$ e regolarizzala con un mollificatore. Mostra che le funzioni lisce così ottenute sono armoniche su un insieme più piccolo. Mostra che convergono uniformemente. Poi incolla i limiti.

*Passo 1.* Sia $V$ aperto con chiusura compatta $\bar V \subset U$. Scegli $\delta > 0$ tale che il compatto $W = \{ x : \operatorname{dist}(x, \bar V) \le \delta \}$ sia contenuto in $U$. Poni $g = u$ su $W$ e $g = 0$ altrove. Allora $g \in L^1(\mathbb{R}^n)$, perché $u$ è integrabile sul compatto $W$. Sia $\varphi$ un [[mollifier|mollificatore]]. Per la @prop:lsp-mollify, $g_\varepsilon = g * \varphi_\varepsilon$ converge a $g$ in $L^1(\mathbb{R}^n)$ per $\varepsilon \to 0$. Come si legge dopo quella proposizione nella @sec:lsp-convolution, $g_\varepsilon$ ha derivate continue di ogni ordine, e le derivate ricadono su $\varphi_\varepsilon$.

*Passo 2.* Sia $x \in V$ e $0 < \varepsilon < \delta$. La funzione $\psi(y) = \varphi_\varepsilon(x - y)$ è $0$ per $|x - y| \ge \varepsilon$. Quindi è $0$ fuori da un sottoinsieme compatto di $W$, e $\psi \in C_c^\infty(U)$. Su $W$ vale $g = u$. Le derivate seconde rispetto a $x$ e rispetto a $y$ coincidono per una funzione di $x - y$. Perciò
$$ \Delta g_\varepsilon(x) = \int g(y) \, \Delta_x \varphi_\varepsilon(x - y) \, dy = \int_U u(y) \, \Delta \psi(y) \, dy = 0 . $$ {#eq:plp-weyl-mollified}
Quindi $g_\varepsilon$ è armonica su $V$ per ogni $\varepsilon < \delta$.

*Passo 3.* Sia $K \subset V$ compatto e sia $r > 0$ tale che $\bar B(x, r) \subseteq V$ per ogni $x \in K$. Per $x \in K$ e $\varepsilon, \eta < \delta$, la proprietà del valor medio per $g_\varepsilon - g_\eta$ dà
$$ |g_\varepsilon(x) - g_\eta(x)| \le \frac{1}{\omega_n r^n} \int_{B(x, r)} |g_\varepsilon - g_\eta| \, dy \le \frac{1}{\omega_n r^n} \, \lVert g_\varepsilon - g_\eta \rVert_1 . $$ {#eq:plp-l1-to-sup}
Il secondo membro non dipende da $x$ e tende a $0$ per $\varepsilon, \eta \to 0$. Quindi per $\varepsilon = \frac1k$, con $k \to \infty$, le funzioni convergono uniformemente su ogni compatto di $V$. Per la @prop:plp-limits il limite $v_V$ è armonico su $V$. Su un compatto $K \subset V$ le funzioni convergono anche a $g = u$ in $L^1(K)$. Perciò $\int_K |u - v_V| \, dx = 0$, e $u = v_V$ quasi ovunque su $K$. Poiché $V$ è un'unione numerabile di compatti, $u = v_V$ quasi ovunque su $V$.

*Passo 4.* Poni $V_j = \{ x \in U : |x| < j, \ \operatorname{dist}(x, \mathbb{R}^n \setminus U) > \frac1j \}$, senza la seconda condizione se $U = \mathbb{R}^n$. Questi insiemi sono aperti e crescono fino a $U$, e le loro chiusure sono sottoinsiemi compatti di $U$. Sia $v_j$ la funzione armonica del passo 3 relativa a $V_j$. Su $V_j$ sia $v_j$ sia $v_{j+1}$ sono uguali a $u$ quasi ovunque. Sono continue, e due funzioni continue che differiscono in un punto differiscono su una palla, che ha misura positiva. Quindi $v_{j+1} = v_j$ su $V_j$. Allora $v(x) = v_j(x)$ per $x \in V_j$ definisce una funzione armonica $v$ su $U$, e $u = v$ quasi ovunque, poiché un'unione numerabile di insiemi di misura nulla ha misura nulla. Lo stesso ragionamento sulle funzioni continue mostra che $v$ è unica.
:::

Questo è il **lemma di Weyl per il laplaciano**. Weyl lo usò per risolvere problemi al contorno con la proiezione ortogonale [@weyl1940]. Lì prima si trova una funzione in uno spazio di funzioni integrabili e poi si dimostra che è regolare. Il Capitolo 7 segue questo percorso per le autofunzioni del laplaciano.

Il cuore della dimostrazione è l'@eq:plp-l1-to-sup: per le funzioni armoniche, la convergenza degli integrali implica la convergenza uniforme. Qui il mollificatore può anche non essere radiale. Con un mollificatore radiale l'@eq:plp-mollified dice di più. Una funzione armonica non cambia per niente quando viene regolarizzata, come mostra la @fig:plp-mollify.

::: figure fig:plp-mollify {fig=n9-plp-mollify width=0.95}
Copie regolarizzate con un mollificatore radiale di raggio $\varepsilon = 0.4$ nel piano, sulla retta $x_2 = 0$. (a) Per la funzione armonica $e^{x_1} \cos x_2$ la copia (punti) cade sul grafico. (b) Per $|x_1|$ la copia (linea tratteggiata) differisce dal grafico per $|x_1| < \varepsilon$.
:::

::: example ex:plp-weyl-kink (L'identità vede un punto angoloso)
Sia $u(x) = |x_1|$ su $\mathbb{R}^n$. È armonica per $x_1 \ne 0$. L'@eq:plp-weyl è vera? Per $\varphi \in C_c^\infty(\mathbb{R}^n)$ i termini $|x_1| \, \partial_j^2 \varphi$ con $j \ge 2$ hanno integrale $0$, integrando prima rispetto a $x_j$. Per $j = 1$, due integrazioni per parti su $x_1 > 0$ e su $x_1 < 0$ danno
$$ \int_{-\infty}^\infty |x_1| \, \partial_1^2 \varphi \, dx_1 = 2 \varphi(0, x_2, \dots, x_n) . $$
Quindi $\int u \, \Delta\varphi \, dx = 2 \int_{\mathbb{R}^{n-1}} \varphi(0, x') \, dx'$, che non è $0$ per ogni $\varphi$. Il punto angoloso si comporta come uno strato di carica sul piano $x_1 = 0$.
:::

::: check chk:plp-weyl
1. Sia $u = 1$ per $x_1$ razionale e $u = x_2$ altrimenti, su $\mathbb{R}^2$. L'@eq:plp-weyl vale? Qual è $v$?
2. Funzioni armoniche $u_k$ su $U$ convergono a $u$ in $L^1(K)$ per ogni compatto $K \subset U$. Dimostra che $u$ è armonica dopo una modifica su un insieme di misura nulla.
3. Perché nel passo 1 non si può prendere $V = U$?
:::
