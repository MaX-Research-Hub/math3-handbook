---
title: Il duale di $L^p$ per $1 < p < \infty$
source: content/N7-functional-analysis/06-lp-duals-reflexivity/02-refl-lp-dual.md
source_hash: "86496214"
translator: agent
reviewed_by: ""
---

N3 ha dimostrato che $L^1[a, b]$ è completo (@thm:leb-l1-complete), e N6 ha esteso il risultato agli spazi $L^p(\mu)$. Questa sezione trova i loro duali. N6 ha trattato un caso nell'@exr:lsp-riesz-dual: per $1 < p \le 2$ su $[0, 1]$, i funzionali vengono da $L^2$ tramite il teorema di Riesz-Fréchet, come nell'articolo di Riesz del 1910 [@riesz1910]. Qui usiamo il teorema di Radon-Nikodym, per ogni $p$ e per ogni misura.

::: theorem thm:refl-lp-dual (Il duale di $L^p$)
Sia $\mu$ una misura e sia $1 < p < \infty$. Per ogni $\varphi \in L^p(\mu)^*$ esiste un unico $g \in L^q(\mu)$ tale che $\varphi = \varphi_g$, e $\lVert g \rVert_q = \lVert \varphi \rVert$. Quindi l'applicazione $g \mapsto \varphi_g$ è un isomorfismo isometrico di $L^q(\mu)$ su $L^p(\mu)^*$.
:::

::: lean thm:refl-lp-dual
:::

L'idea è valutare $\varphi$ sulle funzioni indicatrici. La funzione d'insieme $\nu(A) = \varphi(\mathbf{1}_A)$ è una misura con segno, e la sua densità rispetto a $\mu$ è la funzione $g$. L'@ex:refl-volterra-density segue questi passi per un funzionale.

::: proof
Per la @prop:refl-holder-norm, l'applicazione $g \mapsto \varphi_g$ conserva le norme, quindi $g$ è unico se esiste. Troviamo $g$ in tre passi.

*Passo 1: $\mu$ è finita.* Allora $\mathbf{1}_A \in L^p$ per ogni $A \in \mathcal{A}$, e poniamo $\nu(A) = \varphi(\mathbf{1}_A)$. Poiché $\varphi$ è lineare, $\nu$ è finitamente additiva e $\nu(\varnothing) = 0$. Sia $A$ l'unione degli insiemi disgiunti $A_1, A_2, \ldots$, e sia $B_n = A_1 \cup \dots \cup A_n$. Allora
$$ \lVert \mathbf{1}_A - \mathbf{1}_{B_n} \rVert_p = \mu(A \setminus B_n)^{1/p} \to 0 , $$
poiché $p < \infty$. Quindi $\nu(B_n) \to \nu(A)$. Gli insiemi $A_k$ hanno unione $A$ in ogni ordine, quindi la serie $\sum_k \nu(A_k)$ converge a $\nu(A)$ in ogni ordine. Una serie di numeri reali che converge in ogni ordine converge assolutamente, per il teorema di riordinamento di Riemann. Quindi $\nu$ è una misura con segno. Se $\mu(A) = 0$, allora $\mathbf{1}_A = 0$ in $L^p$, quindi $\nu(A) = 0$, e $\nu \ll \mu$. Per il @thm:radn-radon-nikodym esiste una funzione integrabile $g$ tale che $\varphi(\mathbf{1}_A) = \int_A g \, d\mu$ per ogni $A$. Per linearità, $\varphi(s) = \int s g \, d\mu$ per ogni funzione semplice $s$.

Sia $f$ limitata e misurabile. Esistono funzioni semplici $s_k$ con $|s_k| \le |f|$ che convergono a $f$ uniformemente. Poiché $\mu$ è finita, $s_k \to f$ in $L^p$, quindi $\varphi(s_k) \to \varphi(f)$. Inoltre $\int s_k g \to \int f g$ per la convergenza dominata, con la funzione dominante $\lVert f \rVert_\infty |g|$. Quindi $\varphi(f) = \int f g \, d\mu$ per ogni $f$ limitata.

Ora mostriamo che $g \in L^q$. Sia $E_n = \{ |g| \le n \}$ e $f_n = |g|^{q - 1} \operatorname{sgn} g \, \mathbf{1}_{E_n}$, una funzione limitata. Poiché $(q - 1) p = q$,
$$ \int_{E_n} |g|^q \, d\mu = \varphi(f_n) \le \lVert \varphi \rVert \lVert f_n \rVert_p = \lVert \varphi \rVert \Big( \int_{E_n} |g|^q \, d\mu \Big)^{1/p} . $$
L'integrale a sinistra è finito. Dividiamo per la sua potenza $1/p$ e otteniamo $\big( \int_{E_n} |g|^q \big)^{1/q} \le \lVert \varphi \rVert$. Per la convergenza monotona, $\lVert g \rVert_q \le \lVert \varphi \rVert$. I funzionali $\varphi$ e $\varphi_g$ sono limitati e coincidono sulle funzioni semplici. Queste sono dense in $L^p$ per il @thm:lsp-dense, quindi $\varphi = \varphi_g$.

*Passo 2: $\mu$ è σ-finita.* Sia $\Omega_1 \subseteq \Omega_2 \subseteq \cdots$ una successione di insiemi di misura finita con unione $\Omega$. Le funzioni di $L^p$ che si annullano fuori da $\Omega_n$ formano una copia di $L^p(\Omega_n)$. Il passo 1 dà una $g_n$ su $\Omega_n$ tale che $\varphi(f) = \int f g_n$ per queste $f$, e $\lVert g_n \rVert_q \le \lVert \varphi \rVert$. Per l'unicità, $g_{n + 1} = g_n$ quasi ovunque su $\Omega_n$. Quindi esiste un'unica $g$ con $g = g_n$ su ogni $\Omega_n$, e $\lVert g \rVert_q \le \lVert \varphi \rVert$ per la convergenza monotona. Per $f \in L^p$, $f \mathbf{1}_{\Omega_n} \to f$ in $L^p$ per la convergenza dominata. Quindi $\varphi(f) = \lim \int_{\Omega_n} f g = \int f g$.

*Passo 3: $\mu$ è arbitraria.* Chiamiamo un insieme $E \in \mathcal{A}$ σ-finito se è un'unione numerabile di insiemi di misura finita. Per un $E$ di questo tipo, il passo 2 dà una funzione $g_E$ su $E$ tale che $\varphi(f) = \int f g_E$ per ogni $f$ che si annulla fuori da $E$. Se $E \subseteq F$, allora $g_F = g_E$ quasi ovunque su $E$. Sia $s \le \lVert \varphi \rVert^q$ l'estremo superiore di $\lVert g_E \rVert_q^q$ al variare degli insiemi σ-finiti $E$. Scegli $E_n$ con $\lVert g_{E_n} \rVert_q^q \to s$ e sia $E$ l'unione degli $E_n$. Allora $E$ è σ-finito e $\lVert g_E \rVert_q^q = s$, poiché $E$ contiene ogni $E_n$. Sia $g = g_E$ su $E$ e $g = 0$ fuori da $E$.

Per un $F \supseteq E$ σ-finito, si ha $\lVert g_F \rVert_q^q = s + \int_{F \setminus E} |g_F|^q \le s$, quindi $g_F = 0$ quasi ovunque su $F \setminus E$. Ora sia $f \in L^p$. Ogni insieme $\{ |f| > 1/k \}$ ha misura finita, poiché $\mu\{|f| > 1/k\} \le k^p \lVert f \rVert_p^p$. Quindi $F = E \cup \{ f \ne 0 \}$ è σ-finito, e $\varphi(f) = \int f g_F = \int f g$.
:::

La dimostrazione usa $p < \infty$ per l'additività numerabile di $\nu$. Per $p = \infty$, $\lVert \mathbf{1}_A - \mathbf{1}_{B_n} \rVert_\infty = 1$ ogni volta che $\mu(A \setminus B_n) > 0$, quindi $\nu$ può non essere numerabilmente additiva, e la Sezione 6.3 mostra che il teorema non vale. Il passo 3 usa di nuovo $p < \infty$, nella disuguaglianza $\mu\{ |f| > 1/k \} \le k^p \lVert f \rVert_p^p$. L'@exr:refl-lp-dual-convex dà una seconda dimostrazione, per convessità uniforme e senza il teorema di Radon-Nikodym. Per la misura di conteggio su $\mathbb{N}$ il teorema è il @thm:bop-dual-ellp.

## Un funzionale e la sua densità

::: example ex:refl-volterra-density (La densità di un integrale iterato)
Sia $1 < p < \infty$ e sia
$$ \varphi(f) = \int_0^1 \Big( \int_0^t f(s) \, ds \Big) dt \qquad (f \in L^p[0, 1]) . $$
Poiché $\big| \int_0^t f \big| \le \lVert f \rVert_1 \le \lVert f \rVert_p$, $\varphi$ è limitato. La dimostrazione del @thm:refl-lp-dual valuta $\varphi$ sulle funzioni indicatrici. Per $A = [0, x]$,
$$ F(x) = \nu([0, x]) = \int_0^1 \min(t, x) \, dt = x - \tfrac12 x^2 . $$
Per il @thm:ldiff-ftc la densità è $g = F'$, quindi $g(s) = 1 - s$. Il teorema di Fubini conferma che $\varphi(f) = \int_0^1 f(s) (1 - s) \, ds$, poiché il punto $s$ appartiene a $[0, t]$ per $t \in [s, 1]$. Per la @prop:refl-holder-norm,
$$ \lVert \varphi \rVert = \lVert 1 - s \rVert_q = (q + 1)^{-1/q} . $$
Per $p = 2$ si ottiene $3^{-1/2} \approx 0.577$.
:::

La @fig:refl-density mostra la funzione $F$ e i rapporti incrementali di $F$ sugli intervalli di lunghezza $\frac14$ e $\frac18$. Su $[a, a + h]$ il rapporto è $1 - a - \frac{h}{2}$, il valore di $g$ nel punto medio. Le funzioni a gradini approssimano $g$ al diminuire di $h$.

::: figure fig:refl-density {fig=n7-refl-density width=0.95}
A sinistra: $F(x) = \nu([0, x]) = x - \frac12 x^2$ per il funzionale dell'@ex:refl-volterra-density, con le corde sui quattro intervalli di lunghezza $\frac14$. A destra: la densità $g(s) = 1 - s$, e le pendenze delle corde sugli intervalli di lunghezza $\frac14$ e $\frac18$, come funzioni a gradini.
:::

::: check chk:refl-lp-dual
1. Sia $\varphi(f) = \int_0^{1/2} f - 2 \int_{1/2}^1 f$ su $L^3[0, 1]$. Trova la funzione $g$ del @thm:refl-lp-dual e la norma di $\varphi$.
2. Nel passo 1, dove si usa che $\mu$ è finita?
3. Sia $\varphi(f) = \int_0^{1/2} \big( \int_0^t f(s) \, ds \big) dt$ su $L^3[0, 1]$. Trova la densità $g$ di $\varphi$, come nell'@ex:refl-volterra-density, e $\lVert \varphi \rVert$.
:::
