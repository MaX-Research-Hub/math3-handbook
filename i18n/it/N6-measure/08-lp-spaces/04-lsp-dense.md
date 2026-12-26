---
title: Classi dense
source: content/N6-measure/08-lp-spaces/04-lsp-dense.md
source_hash: "7a39f658"
translator: agent
reviewed_by: ""
---

La funzione $f(x) = x$ su $[0, 1]$ è vicina in $L^1$ alla funzione a gradini $s$ che vale $\frac{i}{n}$ su $[\frac{i}{n}, \frac{i + 1}{n})$. Su ogni pezzo, $f - s$ cresce da $0$ a $\frac1n$, quindi $\lVert f - s \rVert_1 = n \cdot \frac{1}{2n^2} = \frac{1}{2n}$. Questa sezione mostra che ogni funzione di $L^p(\mathbb{R}^n)$ con $p < \infty$ può essere approssimata in questo modo.

## Le classi dense

Una funzione a gradini su $\mathbb{R}^n$ è una somma finita $\sum_i c_i \mathbf{1}_{B_i}$ con $B_i$ scatole limitate. Una funzione ha supporto compatto quando vale $0$ fuori da un insieme limitato.

::: theorem thm:lsp-dense (Classi dense)
Sia $1 \le p < \infty$.

1. Le funzioni semplici $s$ con $\mu\{s \ne 0\} < \infty$ sono dense in $L^p(\mu)$.
2. Le funzioni a gradini sono dense in $L^p(\mathbb{R}^n)$, e lo sono anche le funzioni continue a supporto compatto.
:::

::: proof
1. Sia $f \in L^p$. Le scale a gradini di $f^+$ e $f^-$ (@thm:mfn-simple-approx) danno funzioni semplici $s_k \to f$ con $|s_k| \le |f|$. Ciascun valore non nullo $c$ di $|s_k|$ è assunto su un sottoinsieme di $\{|f| \ge c\}$, che ha misura finita per la disuguaglianza di Markov applicata a $|f|^p$. Poiché $|s_k - f|^p \le 2^p |f|^p$, il teorema della convergenza dominata dà $\lVert s_k - f \rVert_p \to 0$.
2. Per la parte 1 e la disuguaglianza di Minkowski, basta approssimare $\mathbf{1}_E$ con $m(E) < \infty$. Sia $\varepsilon > 0$. Per il @thm:omeas-regularity, che vale in $\mathbb{R}^n$ (@sec:omeas-rn), esiste un aperto $U \supseteq E$ con $m(U \setminus E) < \varepsilon$. L'insieme $U$ è unione di scatole aperte $B_1, B_2, \dots$ a vertici razionali. Per il @thm:salg-continuity esiste $K$ tale che $m(U \setminus V) < \varepsilon$ per $V = B_1 \cup \dots \cup B_K$. L'insieme $V$ si può spezzare in un numero finito di scatole disgiunte, come nella dimostrazione della @prop:omeas-box, quindi $\mathbf{1}_V$ è una funzione a gradini. Poiché $|\mathbf{1}_E - \mathbf{1}_V|$ è l'indicatrice di un sottoinsieme di $(U \setminus E) \cup (U \setminus V)$, si ottiene $\lVert \mathbf{1}_E - \mathbf{1}_V \rVert_p^p < 2 \varepsilon$.

Per una scatola $B$ e $\delta > 0$, la funzione $g(x) = \max\big(0, 1 - \delta^{-1} \operatorname{dist}(x, B)\big)$ è continua, ha supporto compatto e sta tra $\mathbf{1}_B$ e $\mathbf{1}_{B_\delta}$, dove $B_\delta$ è l'insieme dei punti a distanza al più $\delta$ da $B$. Quindi $\lVert g - \mathbf{1}_B \rVert_p^p \le m(B_\delta \setminus B)$, che tende a $0$ per $\delta \to 0$, poiché $B_\delta$ decresce verso la scatola chiusa, il cui bordo è un insieme di misura nulla.
:::

Per $p = \infty$ il teorema non vale. Una funzione a gradini $s$ vale $0$ fuori da un insieme limitato, quindi $\lVert 1 - s \rVert_\infty \ge 1$ per la funzione costante $1$ su $\mathbb{R}$.

## Lo spazio $L^1$ di N3

*Dimostrazione del @thm:leb-l1-complete.* Per prima cosa, lo spazio $L^1[a, b]$ di N3 è lo spazio $L^1$ rispetto alla misura di Lebesgue su $[a, b]$. Per la @sec:lint-riemann, ogni funzione integrabile secondo Lebesgue nel senso di N3 appartiene a $L^1[a, b]$ con lo stesso integrale. Viceversa, sia $f \in L^1[a, b]$. Estendi $f$ a $\mathbb{R}$ con il valore $0$ e restringi a $[a, b]$ le funzioni a gradini del @thm:lsp-dense. Con la dimostrazione del @thm:lsp-riesz-fischer si ottengono funzioni a gradini $t_k$ su $[a, b]$ con $\lVert t_{k+1} - t_k \rVert_1 \le 2^{-k}$ e $t_k \to f$ quasi ovunque. Poniamo
$$ u_k = t_1^+ + \sum_{j < k} (t_{j+1} - t_j)^+ , \qquad v_k = t_1^- + \sum_{j < k} (t_{j+1} - t_j)^- . $$
Sono funzioni a gradini che crescono al crescere di $k$, e i loro integrali sono al più $\int |t_1| + 1$. Quindi i loro limiti $u$ e $v$ sono funzioni superiori (@def:leb-upper-function), e $f = u - v$ quasi ovunque. Dunque $f$ è integrabile secondo Lebesgue nel senso di N3 (@def:leb-integrable).

I due spazi coincidono, quindi il @thm:lsp-riesz-fischer afferma che $L^1[a, b]$ è completo rispetto a $d_1(f, g) = \lVert f - g \rVert_1$, e il @thm:lsp-dense afferma che le funzioni a gradini su $[a, b]$ vi sono dense. Quindi $L^1[a, b]$ è un completamento delle funzioni a gradini (@def:cmpl-completion), come N3 ha affermato. $\square$

## La traslazione è continua

Per $h \in \mathbb{R}^n$, sia $\tau_h f$ la funzione $x \mapsto f(x + h)$. Per la @prop:lint-translation applicata a $|f|^p$, $\lVert \tau_h f \rVert_p = \lVert f \rVert_p$. Prendi $f = \mathbf{1}_{[0, 1]}$ su $\mathbb{R}$. Allora $\tau_h f = \mathbf{1}_{[-h, 1 - h]}$, e per $|h| \le 1$ i due intervalli differiscono per due pezzi di lunghezza $|h|$. Quindi
$$ \lVert \tau_h f - f \rVert_p = (2 |h|)^{1/p} \to 0 \quad (h \to 0), \qquad \lVert \tau_h f - f \rVert_\infty = 1 \quad (h \ne 0) . $$

::: proposition prop:lsp-translation (Continuità della traslazione)
Sia $1 \le p < \infty$ e $f \in L^p(\mathbb{R}^n)$. Allora $\lVert \tau_h f - f \rVert_p \to 0$ per $h \to 0$.
:::

::: proof
Sia $g$ continua e nulla fuori dalla palla $|x| \le R$. È uniformemente continua, quindi $\omega(\delta) = \sup \{ |g(x) - g(y)| : |x - y| \le \delta \} \to 0$ per $\delta \to 0$. Per $|h| \le 1$, la funzione $\tau_h g - g$ vale $0$ fuori dalla palla $B = \{|x| \le R + 1\}$, e $|\tau_h g - g| \le \omega(|h|)$. Quindi $\lVert \tau_h g - g \rVert_p \le \omega(|h|) \, m(B)^{1/p} \to 0$. Ora sia $\varepsilon > 0$ e scegli una $g$ di questo tipo con $\lVert f - g \rVert_p < \varepsilon$ (@thm:lsp-dense). Per la disuguaglianza di Minkowski,
$$ \lVert \tau_h f - f \rVert_p \le \lVert \tau_h (f - g) \rVert_p + \lVert \tau_h g - g \rVert_p + \lVert g - f \rVert_p < 2 \varepsilon + \lVert \tau_h g - g \rVert_p , $$
che è minore di $3 \varepsilon$ per $|h|$ abbastanza piccolo.
:::

::: check chk:lsp-dense
1. Per $f(x) = x$ su $[0, 1]$, quanti pezzi deve avere la funzione a gradini del primo capoverso perché $\lVert f - s \rVert_1 \le 0.01$?
2. Calcola $\lVert \tau_h f - f \rVert_1$ per $f = \mathbf{1}_{[0, 2]}$ e $|h| \le 2$.
3. Nella dimostrazione del @thm:leb-l1-complete, perché $u_k - v_k = t_k$?
:::
