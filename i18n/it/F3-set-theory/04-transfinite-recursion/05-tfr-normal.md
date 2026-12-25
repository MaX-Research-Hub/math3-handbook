---
title: Funzioni normali e punti fissi
source: content/F3-set-theory/04-transfinite-recursion/05-tfr-normal.md
source_hash: "9df2aa53"
translator: agent
reviewed_by: ""
---

Molte funzioni sugli ordinali definite per ricorsione hanno due proprietà: sono strettamente crescenti e in un limite prendono l'estremo superiore dei valori precedenti. Tali funzioni hanno punti fissi, e i punti fissi tornano spesso nel resto del libro. I numeri $\varepsilon$ del Capitolo 5 sono i punti fissi di $\alpha \mapsto \omega^\alpha$ e nel Capitolo 9 i punti fissi di una funzione normale formano club.

## Funzioni normali

::: definition def:tfr-normal (Funzione normale)
Una funzione di classe $f$ dagli ordinali agli ordinali è una **funzione normale** se
1. è strettamente crescente: $\alpha < \beta$ implica $f(\alpha) < f(\beta)$;
2. è continua: $f(\lambda) = \sup_{\beta < \lambda} f(\beta)$ per ogni ordinale limite $\lambda$.
:::

::: lean def:tfr-normal
:::

La parola «continua» ha una sua ragione: nella topologia d'ordine sugli ordinali, la condizione 2 è la continuità nel senso abituale. La @fig:tfr-normal disegna un modello di una funzione normale sulla retta reale: un grafico crescente senza salti, sulla diagonale o al di sopra di essa.

::: figure fig:tfr-normal {fig=f3-tfr-normal width=0.6}
Un modello di una funzione normale $f$, disegnato sulla retta reale. Il suo grafico, in colore, cresce e non ha salti. Per l'@ex:tfr-increasing sta sulla diagonale $y = \alpha$ o al di sopra di essa. Tocca la diagonale nei punti fissi, dove $f(\beta) = \beta$.
:::

::: example ex:tfr-normal-examples (Normale o non normale)
1. Per ogni ordinale $\gamma$, l'applicazione $\alpha \mapsto \gamma + \alpha$ dell'@ex:tfr-ordinal-sum è normale. È continua per la regola del limite. È strettamente crescente per la @prop:tfr-induction-three in $\beta$. L'enunciato $\gamma + \alpha < \gamma + \beta$ per ogni $\alpha < \beta$ vale in $0$. Passa a $\beta + 1$, poiché $\gamma + \beta < (\gamma + \beta) + 1$, e passa a un limite $\lambda$, poiché ogni $\alpha < \lambda$ ha $\alpha + 1 < \lambda$ e $\gamma + \alpha < \gamma + (\alpha + 1) \le \gamma + \lambda$.
2. L'applicazione successore $\alpha \mapsto \alpha + 1$ è strettamente crescente ma non è normale. Nel limite $\omega$, $\sup_{n < \omega} (n + 1) = \omega$, mentre il valore in $\omega$ è $\omega + 1$.
3. L'identità $\alpha \mapsto \alpha$ è normale, e ogni ordinale è un punto fisso.
:::

Per l'@ex:tfr-increasing, una funzione normale $f$ ha $\alpha \le f(\alpha)$ per ogni $\alpha$. Un punto fisso è un ordinale $\beta$ con $f(\beta) = \beta$, dove il grafico incontra la diagonale.

## Il teorema del punto fisso

::: theorem thm:tfr-fixed-point (Punti fissi delle funzioni normali)
Sia $f$ una funzione normale e $\alpha$ un ordinale.
1. L'ordinale $\beta = \sup_{n < \omega} f^n(\alpha)$ è un punto fisso di $f$, ed è il punto fisso minimo $\ge \alpha$.
2. L'estremo superiore di un insieme non vuoto di punti fissi di $f$ è un punto fisso.

Quindi i punti fissi di $f$ formano una classe senza maggiorante, e sono chiusi per estremi superiori di insiemi.
:::

::: lean thm:tfr-fixed-point
:::

Ecco l'idea della dimostrazione del punto 1, e la @fig:tfr-fixed-point-chain la disegna. Le iterate $\alpha \le f(\alpha) \le f^2(\alpha) \le \dots$ crescono, per l'@ex:tfr-increasing. Se due di esse sono uguali, diciamo $f^{n+1}(\alpha) = f^n(\alpha)$, allora $f^n(\alpha)$ è un punto fisso, e la successione si ferma lì. Se non è così, le iterate crescono strettamente, e il loro estremo superiore $\beta$ è un limite. La continuità dà allora
$$ f(\beta) = \sup_{\gamma < \beta} f(\gamma) = \sup_{n < \omega} f(f^n(\alpha)) = \sup_{n < \omega} f^{n+1}(\alpha) = \beta . $$
L'uguaglianza centrale vale perché ogni $\gamma < \beta$ sta sotto qualche $f^n(\alpha)$. Nell'@exr:tfr-fixed-point-proof controllerai i dettagli, dimostrerai che $\beta$ è il minimo punto fisso maggiore o uguale ad $\alpha$ e dimostrerai il punto 2.

::: figure fig:tfr-fixed-point-chain {fig=f3-tfr-fixed-point-chain width=0.62}
Le iterate $\alpha$, $f(\alpha)$, $f(f(\alpha))$ e così via, disegnate come una scala tra il grafico di $f$ e la diagonale, in un modello sulla retta reale. Le iterate crescono e si accumulano verso il loro estremo superiore $\beta$, dove il grafico incontra la diagonale: $f(\beta) = \beta$.
:::

Il punto 2 del teorema richiede l'estremo superiore di un insieme di punti fissi. I punti fissi non formano un insieme: per il punto 1 ce n'è uno sopra ogni ordinale, quindi per la @prop:wo-bounded formano una classe propria.

## Il primo punto fisso di $\alpha \mapsto \omega + \alpha$

Sia $f(\alpha) = \omega + \alpha$, una funzione normale per l'@ex:tfr-normal-examples. Il suo punto fisso minimo è $\beta = \sup_n f^n(0)$, per il @thm:tfr-fixed-point. Le iterate sono
$$ 0 , \quad \omega , \quad \omega + \omega = \omega \cdot 2 , \quad \omega + \omega \cdot 2 = \omega \cdot 3 , \quad \dots $$
Qui $\omega \cdot k$ è il tipo d'ordine di $k$ copie di $\omega$, una dopo l'altra, come nel Capitolo 3, e $\omega + \omega \cdot k = \omega \cdot (k + 1)$ è una copia in più davanti. Quindi $\beta = \sup_k \omega \cdot k$. Nel disegno nel piano della @fig:wo-lex-plane, $\omega \cdot k$ è l'insieme dei punti delle prime $k$ righe, e l'estremo superiore è tutto $\omega \times \omega$ nel suo ordine lessicografico, l'ordinale $\omega^2$.

Quindi il più piccolo ordinale con $\omega + \beta = \beta$ è $\beta = \omega^2$. Nessun ordinale minore è un punto fisso. Sia $\gamma < \omega^2$, e sia $k$ il più piccolo numero con $\gamma < \omega \cdot (k + 1)$. Allora $\omega \cdot k \le \gamma$, e poiché $f$ è crescente, $f(\gamma) \ge f(\omega \cdot k) = \omega \cdot (k + 1) > \gamma$. Con l'aritmetica del Capitolo 5 puoi mostrare che i punti fissi di $f$ sono esattamente gli ordinali $\beta \ge \omega^2$.

::: check chk:tfr-normal
1. $\alpha \mapsto \alpha + 2$ è normale? Lo è l'applicazione con $f(\alpha) = \alpha$ per $\alpha < \omega$ e $f(\alpha) = \alpha + 1$ per $\alpha \ge \omega$?
2. Per $f(\alpha) = \omega + \alpha$, calcola le iterate $f^n(1)$ per $n \le 3$. Qual è il loro estremo superiore?
3. Perché $\beta = \sup_n f^n(\alpha)$ è un ordinale limite quando le iterate crescono strettamente?
:::
