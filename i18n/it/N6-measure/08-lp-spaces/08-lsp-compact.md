---
title: Insiemi compatti di $L^p$
source: content/N6-measure/08-lp-spaces/08-lsp-compact.md
source_hash: "bc5108e8"
translator: agent
reviewed_by: ""
---

In $\mathbb{R}^n$ un insieme è compatto quando è chiuso e limitato. In $L^p$ questo non è più vero, e due esempi mostrano i due modi in cui può non valere. I gradini $\mathbf{1}_{[k, k + 1]}$ su $\mathbb{R}$ hanno norma $1$, ma due gradini diversi distano almeno $2^{1/p}$, quindi nessuna sottosuccessione è una successione di Cauchy. La loro massa sfugge all'infinito. Le funzioni $w_k(x) = \sin(2 \pi k x)$ su $[0, 1]$, e $0$ altrove, restano in $[0, 1]$. Ma $\langle w_j, w_k \rangle = 0$ per $j \ne k$, quindi $\lVert w_j - w_k \rVert_2^2 = \lVert w_j \rVert_2^2 + \lVert w_k \rVert_2^2 = 1$, e di nuovo nessuna sottosuccessione converge. Queste funzioni oscillano sempre più rapidamente.

## Le condizioni uniformi

Una piccola traslazione cambia poco ciascuna funzione in $L^p$ (@prop:lsp-translation). Per le $w_k$ questo non avviene in modo uniforme. La @fig:lsp-translates rappresenta $\lVert \tau_h w_k - w_k \rVert_1$ in funzione di $h$.

::: figure fig:lsp-translates {fig=n6-lsp-translates width=0.85}
La distanza $\lVert \tau_h w_k - w_k \rVert_1$ in funzione di $h \in [0, \frac12]$, per $w_k(x) = \sin(2 \pi k x)$ su $[0, 1]$ e $k = 1, 2, 4$. Ogni curva parte da $0$ e raggiunge $\frac{4}{\pi} \approx 1.27$ in $h = \frac{1}{2k}$. Questo picco si avvicina a $h = 0$ al crescere di $k$. Quindi nessun $\delta$ rende piccola la distanza per tutti i $k$ insieme quando $|h| < \delta$.
:::

::: theorem thm:lsp-kolmogorov-riesz (Teorema di Kolmogorov-Riesz)
Sia $1 \le p < \infty$ e $\mathcal{F} \subseteq L^p(\mathbb{R}^n)$. Allora $\mathcal{F}$ è totalmente limitato, cioè la sua chiusura è compatta, esattamente quando

1. $\mathcal{F}$ è limitato: $\sup_{f \in \mathcal{F}} \lVert f \rVert_p < \infty$;
2. le traslazioni sono uniformemente vicine: $\sup_{f \in \mathcal{F}} \lVert \tau_h f - f \rVert_p \to 0$ per $h \to 0$;
3. le code sono uniformemente piccole: $\sup_{f \in \mathcal{F}} \int_{|x| > R} |f|^p \to 0$ per $R \to \infty$.
:::

Questo è il **teorema di Kolmogorov-Riesz**. Le due formulazioni della conclusione coincidono per il @cor:cpt-closed-totally-bounded, poiché $L^p$ è completo. I gradini non soddisfano la condizione 3 e le funzioni $w_k$ non soddisfano la condizione 2. Dimostriamo che le tre condizioni bastano. L'@exr:lsp-kr-converse dimostra che sono necessarie.

::: proof
Sia $\delta > 0$ e sia $C = \sup_{f \in \mathcal{F}} \lVert f \rVert_p$. Per la condizione 3 scegli $R$ tale che $\int_{|x| > R} |f|^p < \delta^p$ per ogni $f \in \mathcal{F}$, e sia $K$ la palla chiusa $|x| \le R$. Per la condizione 2 scegli $\varepsilon > 0$ tale che $\lVert \tau_h f - f \rVert_p < \delta$ per ogni $|h| \le \varepsilon$ e $f \in \mathcal{F}$. Sia $\varphi$ un mollificatore e $q$ il coniugato di $p$. Per l'@eq:lsp-mollify-bound si ha $\lVert f * \varphi_\varepsilon - f \rVert_p \le \delta$ per ogni $f \in \mathcal{F}$.

La dimostrazione della @prop:lsp-mollify dà, per ogni $f \in \mathcal{F}$ e $x$,
$$ |f * \varphi_\varepsilon(x)| \le C \lVert \varphi_\varepsilon \rVert_q , \qquad |f * \varphi_\varepsilon(x + h) - f * \varphi_\varepsilon(x)| \le \lVert \tau_h f - f \rVert_p \lVert \varphi_\varepsilon \rVert_q . $$
Per le condizioni 1 e 2, le funzioni $f * \varphi_\varepsilon$ su $K$ sono limitate ed equicontinue. Per il teorema di Arzelà-Ascoli (@thm:asc-arzela-ascoli) formano un insieme totalmente limitato di $C(K)$ con la norma del sup. Dunque esistono $f_1, \dots, f_N \in \mathcal{F}$ tali che per ogni $f \in \mathcal{F}$ esiste $i$ con $|f * \varphi_\varepsilon - f_i * \varphi_\varepsilon| < \delta \, m(K)^{-1/p}$ su $K$. Per questo $i$ si scompone $f - f_i$ nella sua parte fuori da $K$ e nella sua parte su $K$, e si scompone la parte su $K$ in tre pezzi:
$$ \lVert f - f_i \rVert_p \le \lVert (f - f_i) \mathbf{1}_{\mathbb{R}^n \setminus K} \rVert_p + \lVert f - f * \varphi_\varepsilon \rVert_p + \lVert (f * \varphi_\varepsilon - f_i * \varphi_\varepsilon) \mathbf{1}_K \rVert_p + \lVert f_i * \varphi_\varepsilon - f_i \rVert_p . $$
I quattro termini sono al più $2\delta$, $\delta$, $\delta$ e $\delta$. Dunque le palle di raggio $5 \delta$ centrate in $f_1, \dots, f_N$ ricoprono $\mathcal{F}$, e $\mathcal{F}$ è totalmente limitato.
:::

La dimostrazione approssima tutta la famiglia con funzioni lisce, che si controllano con il teorema di Arzelà-Ascoli. La stessa idea, con medie su cubi piccoli al posto di $\varphi_\varepsilon$, dà una dimostrazione che usa solo funzioni a gradini.

::: check chk:lsp-compact
1. Quali delle tre condizioni valgono per i gradini $\{\mathbf{1}_{[k, k + 1]} : k \ge 1\}$ in $L^1(\mathbb{R})$?
2. Calcola $\lVert \tau_h w_k - w_k \rVert_2$ per $h = \frac{1}{2k}$, trascurando i due pezzi alle estremità di lunghezza $\frac{1}{2k}$.
3. L'insieme $\{\mathbf{1}_{[0, t]} : 0 \le t \le 1\}$ è totalmente limitato in $L^1(\mathbb{R})$?
:::
