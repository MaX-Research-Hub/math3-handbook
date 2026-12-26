---
title: Modi di convergenza
source: content/N6-measure/08-lp-spaces/05-lsp-modes.md
source_hash: "153b09a9"
translator: agent
reviewed_by: ""
---

Una successione di funzioni può convergere in ogni punto, quasi ovunque, uniformemente, oppure in $L^p$. La convergenza in $L^p$ dice che $|f_n - f|$ è piccola sulla maggior parte dello spazio, ma lascia libero un piccolo insieme cattivo, che può spostarsi. L'esempio seguente mostra fino a che punto si può arrivare.

## La macchina da scrivere

Taglia $[0, 1]$ in $2$ metà, poi in $4$ quarti, poi in $8$ ottavi, e così via, ed elenca i pezzi in quest'ordine: $[0, \frac12], [\frac12, 1], [0, \frac14], [\frac14, \frac12], \dots$. Sia $f_n$ l'indicatrice del pezzo numero $n$. La @fig:lsp-typewriter mostra i primi pezzi.

::: figure fig:lsp-typewriter {fig=n6-lsp-typewriter width=0.85}
La successione della macchina da scrivere: le indicatrici $f_1, \dots, f_{14}$ dei pezzi delle metà, dei quarti e degli ottavi di $[0, 1]$, una riga per ogni $n$. I pezzi percorrono $[0, 1]$ più e più volte e diventano sempre più corti. Il punto $x = 0.3$ (linea tratteggiata) appartiene a un pezzo di ogni passaggio.
:::

Il pezzo numero $n$ ha lunghezza $2^{-k}$, dove $2^k \le n + 1 < 2^{k+1}$. Quindi $\lVert f_n \rVert_p = 2^{-k/p} \to 0$ per ogni $p < \infty$. Ma ogni $x \in [0, 1]$ appartiene a un pezzo di ogni passaggio, e ogni passaggio dal secondo in poi ha anche un pezzo che non contiene $x$. Quindi $f_n(x) = 1$ e $f_n(x) = 0$ valgono entrambe per infiniti $n$, e $f_n(x)$ non converge per alcun $x$. I primi pezzi $[0, 2^{-k}]$ dei passaggi danno una sottosuccessione che tende a $0$ in ogni $x \ne 0$, come dice il @thm:lsp-riesz-fischer.

## La convergenza in misura

La macchina da scrivere ha una proprietà più debole della convergenza in $L^p$: l'insieme dove $f_n$ è lontano da $0$ ha misura piccola.

::: definition def:lsp-in-measure (Convergenza in misura)
Siano $f_n$ e $f$ funzioni finite quasi ovunque. La successione $(f_n)$ **converge in misura** a $f$ se, per ogni $\varepsilon > 0$,
$$ \mu \{ |f_n - f| > \varepsilon \} \to 0 \quad (n \to \infty) . $$
:::

::: proposition prop:lsp-modes (Modi di convergenza)
Siano $f_n$ e $f$ funzioni finite quasi ovunque.

1. Se $\lVert f_n - f \rVert_p \to 0$ per un certo $p$ con $1 \le p < \infty$, allora $f_n \to f$ in misura.
2. Se $\mu(X) < \infty$ e $f_n \to f$ quasi ovunque, allora $f_n \to f$ in misura.
3. Se $f_n \to f$ quasi ovunque e $|f_n| \le g$ per una $g \in L^p$, con $p < \infty$, allora $\lVert f_n - f \rVert_p \to 0$.
:::

::: proof
1. Per la disuguaglianza di Markov applicata a $|f_n - f|^p$, $\mu\{|f_n - f| > \varepsilon\} \le \varepsilon^{-p} \lVert f_n - f \rVert_p^p \to 0$.
2. Fissa $\varepsilon > 0$. Dove $f_n \to f$, l'indicatrice di $\{|f_n - f| > \varepsilon\}$ è $0$ per $n$ abbastanza grande. Quindi queste indicatrici tendono a $0$ quasi ovunque e sono al più $1$. Per il @cor:mct-bounded i loro integrali tendono a $0$.
3. Allora $|f| \le g$ quasi ovunque, e $|f_n - f|^p \le 2^p g^p$. Applica il teorema della convergenza dominata.
:::

Il viceversa della parte 2 non vale (la macchina da scrivere). Si può però recuperare una sottosuccessione.

::: proposition prop:lsp-riesz-subsequence (Teorema della sottosuccessione di Riesz)
Se $f_n \to f$ in misura, allora una sottosuccessione di $(f_n)$ converge a $f$ quasi ovunque.
:::

::: proof
Scegli $n_1 < n_2 < \cdots$ tale che l'insieme $A_k = \{|f_{n_k} - f| > 2^{-k}\}$ abbia $\mu(A_k) < 2^{-k}$. Poiché $\sum_k \mu(A_k) < \infty$, il lemma di Borel-Cantelli (@prop:mct-borel-cantelli) dice che quasi ogni $x$ appartiene solo a un numero finito di $A_k$. Per un $x$ di questo tipo in cui anche $f$ è finita, $|f_{n_k}(x) - f(x)| \le 2^{-k}$ per tutti i $k$ abbastanza grandi.
:::

## Il diagramma dei modi di convergenza

La @fig:lsp-modes raccoglie le implicazioni. La convergenza uniforme dà la convergenza in ogni punto, e se $\mu(X) < \infty$ dà anche la convergenza in $L^p$, poiché $\lVert f_n - f \rVert_p \le \mu(X)^{1/p} \sup |f_n - f|$. Le tre successioni del Capitolo 6 che perdono la massa mostrano che le altre frecce non ci sono. I picchi $n \mathbf{1}_{(0, 1/n)}$ convergono a $0$ quasi ovunque e in misura, ma $\lVert f_n \rVert_1 = 1$. Gli altopiani $\frac1n \mathbf{1}_{[0, n]}$ convergono a $0$ uniformemente, ma $\lVert f_n \rVert_1 = 1$. I gradini $\mathbf{1}_{[n, n + 1]}$ su $\mathbb{R}$ convergono a $0$ in ogni punto, ma $m\{f_n > \frac12\} = 1$, quindi non convergono in misura. La macchina da scrivere converge in $L^p$ e in misura, ma non converge in alcun punto.

::: figure fig:lsp-modes {fig=n6-lsp-modes width=0.95}
I modi di convergenza. Una freccia piena è un'implicazione, con la sua condizione. Ogni freccia barrata è un'implicazione falsa, e la sua etichetta indica un controesempio: i picchi $n \mathbf{1}_{(0, 1/n)}$, gli altopiani $\frac1n \mathbf{1}_{[0, n]}$, i gradini $\mathbf{1}_{[n, n + 1]}$ su $\mathbb{R}$, e la macchina da scrivere.
:::

::: check chk:lsp-modes
1. Sia $f_n = \mathbf{1}_{[0, 1/n]}$ su $[0, 1]$. Vale $f_n \to 0$ quasi ovunque, in misura, in $L^1$, in $L^\infty$?
2. Calcola $m\{n \mathbf{1}_{(0, 1/n)} > \varepsilon\}$ per $0 < \varepsilon < n$.
3. Quale ipotesi della parte 2 della @prop:lsp-modes non vale per i gradini $\mathbf{1}_{[n, n + 1]}$ su $\mathbb{R}$?
:::
