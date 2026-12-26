---
title: Il traguardo
source: content/N8-fourier-analysis/08-tempered-distributions/05-tdis-milestone.md
source_hash: "34ff5fa3"
translator: agent
reviewed_by: ""
---

Nel Capitolo 5 la trasformata manda $L^1(\mathbb{R}^n)$ nelle funzioni continue, e la sua inversa richiede un'ipotesi aggiuntiva. Nel Capitolo 6 è un operatore unitario, ma solo su $L^2(\mathbb{R}^n)$. Su $\mathcal{S}'(\mathbb{R}^n)$ non serve nessuna delle due restrizioni. Il teorema seguente è il traguardo di questo volume. Per $T \in \mathcal{S}'(\mathbb{R}^n)$ sia $\check T$ il funzionale $\check T(\varphi) = T(\check \varphi)$. Poiché $\check \varphi(x) = \hat \varphi(-x)$, è temperata per l'@eq:tdis-hat-bound. Per una funzione in $L^1(\mathbb{R}^n)$ è la trasformata inversa della @def:ftr-inverse, per la formula di moltiplicazione.

::: theorem thm:tdis-isomorphism (La trasformata di Fourier su $\mathcal{S}'$)
1. L'applicazione $T \mapsto \hat T$ è una biiezione lineare di $\mathcal{S}'(\mathbb{R}^n)$ su se stesso, con inversa $T \mapsto \check T$.
2. Entrambe le applicazioni sono continue rispetto alla topologia debole\* di $\mathcal{S}'(\mathbb{R}^n)$. Quindi la trasformata di Fourier è un omeomorfismo di $\mathcal{S}'(\mathbb{R}^n)$ con questa topologia.
3. Se $T$ è una funzione in $L^1(\mathbb{R}^n)$, allora $\hat T$ è la funzione $\hat T(\xi) = \int T(x) e^{-2\pi i x \cdot \xi} \, dx$.
:::

::: lean thm:tdis-isomorphism
:::

::: theorem thm:tdis-l2-restriction (La restrizione a $L^2$)
Sia $T \in \mathcal{S}'(\mathbb{R}^n)$. Allora $T \in L^2(\mathbb{R}^n)$ se e solo se $\hat T \in L^2(\mathbb{R}^n)$. La restrizione di $T \mapsto \hat T$ a $L^2(\mathbb{R}^n)$ è l'operatore unitario $\mathcal{F}$ del @thm:plch-plancherel, e $\langle \hat T, \hat S \rangle = \langle T, S \rangle$ per $T, S \in L^2(\mathbb{R}^n)$.
:::

::: lean thm:tdis-l2-restriction
:::

La dimostrazione di entrambi i teoremi ha cinque passi.

::: proof
Passo 1: la trasformata resta nello spazio. La maggiorazione dell'@eq:tdis-hat-bound è la continuità di $\varphi \mapsto \hat \varphi$ su $\mathcal{S}(\mathbb{R}^n)$, dal @thm:ftr-schwartz-invariant. Quindi $\hat T$ e $\check T$ sono temperate per ogni $T \in \mathcal{S}'(\mathbb{R}^n)$. Entrambe le applicazioni sono lineari in $T$ per le loro formule.

Passo 2: la nuova trasformata estende la vecchia. Per $f \in L^1(\mathbb{R}^n)$ questa è la formula di moltiplicazione (@thm:ftr-multiplication), come nella parte 1 della @prop:tdis-agreement. Questo dimostra la parte 3.

Passo 3: l'inversa. Per la formula di inversione di Fourier su $\mathcal{S}(\mathbb{R}^n)$ (@thm:ftr-inversion), la trasformata di $\check \varphi$ e la trasformata inversa di $\hat \varphi$ sono entrambe $\varphi$. Scrivi $U = \hat T$ e $W = \check T$. Allora
$$ \check U(\varphi) = U(\check \varphi) = T(\hat{\check \varphi}) = T(\varphi) , \qquad \hat W(\varphi) = W(\hat \varphi) = T(\check{\hat \varphi}) = T(\varphi) . $$
Quindi ciascuna applicazione è l'inversa dell'altra, ed entrambe sono biiezioni. Questo dimostra la parte 1.

Passo 4: continuità debole\*. La topologia è quella dell'@eq:tdis-weak-star, definita come in N7 per il duale di uno spazio normato. Per $\varphi_1, \dots, \varphi_r \in \mathcal{S}(\mathbb{R}^n)$ e $\varepsilon > 0$, la condizione $|\hat S(\varphi_i) - \hat T(\varphi_i)| < \varepsilon$ è la condizione $|S(\hat \varphi_i) - T(\hat \varphi_i)| < \varepsilon$. Quindi $S \mapsto \hat S$ manda $V(T; \hat \varphi_1, \dots, \hat \varphi_r; \varepsilon)$ in $V(\hat T; \varphi_1, \dots, \varphi_r; \varepsilon)$, ed è continua in ogni $T$. Lo stesso ragionamento con $\check \varphi_i$ dà la continuità dell'inversa. Questo dimostra la parte 2.

Passo 5: la restrizione a $L^2$. Per la parte 2 della @prop:tdis-agreement, $\hat T = \mathcal{F} T$ per $T \in L^2(\mathbb{R}^n)$. Per il teorema di Plancherel (@thm:plch-plancherel), $\mathcal{F}$ è un operatore unitario di $L^2(\mathbb{R}^n)$ su se stesso. Quindi $\hat T \in L^2$ e i prodotti scalari coincidono. Viceversa, sia $\hat T \in L^2(\mathbb{R}^n)$. Poiché $\mathcal{F}$ è suriettiva, $\hat T = \mathcal{F} f = \hat f$ per qualche $f \in L^2(\mathbb{R}^n)$. Per la parte 1 la trasformata è iniettiva su $\mathcal{S}'(\mathbb{R}^n)$, quindi $T = f$.
:::

La @fig:tdis-milestone mostra i quattro spazi. La trasformata manda tre di questi spazi in se stessi, e manda $L^1(\mathbb{R}^n)$ in $C_0$.

::: figure fig:tdis-milestone {fig=n8-tdis-milestone width=0.9}
La trasformata sui quattro spazi. Una linea grigia unisce uno spazio a uno più grande, che sta sopra. Qui $C_0$ è lo spazio delle funzioni continue con limite $0$ all'infinito. La freccia in $L^1$ è iniettiva ma non suriettiva su $C_0$. Le altre tre frecce sono biiezioni.
:::

## Come leggere il teorema

La dimostrazione è breve perché il lavoro è già stato fatto su $\mathcal{S}(\mathbb{R}^n)$. La continuità nel passo 4 è un'affermazione sugli insiemi aperti, quindi vale per le reti e non solo per le successioni. Per le successioni dice che $T_k \to T$ in $\mathcal{S}'(\mathbb{R}^n)$ se e solo se $\hat T_k \to \hat T$. Abbiamo usato questo fatto nella dimostrazione della @prop:tdis-principal-value.

L'inversa ha il segno opposto nell'esponente, quindi $\hat{\hat T}$ è la riflessione di $T$, il funzionale $\varphi \mapsto T(\tilde \varphi)$. La trasformata applicata quattro volte è l'identità, come su $L^2$. Una $T$ pari con $\hat T = U$ ha $\hat U = T$.

Se due distribuzioni temperate hanno la stessa trasformata, sono uguali. Quindi un'equazione in $T$ si può risolvere rispetto a $\hat T$ e poi riportare a $T$ con la trasformata inversa, come fanno le Sezioni 8.6 e 8.8. Lì non puoi eliminare l'ipotesi che $T$ sia temperata. Su $\mathbb{R}$, la funzione $e^x$ risolve $T' = T$, mentre una soluzione temperata soddisfa $(2\pi i \xi - 1) \hat T = 0$, quindi $\hat T = 0$ e $T = 0$.

::: check chk:tdis-milestone
1. Sia $T \in \mathcal{S}'(\mathbb{R}^n)$ dispari, cioè $T(\tilde \varphi) = -T(\varphi)$. Dimostra che $\hat{\hat T} = -T$.
2. Quale passo della dimostrazione non funziona se $\mathcal{S}(\mathbb{R}^n)$ è sostituito da $C_c^\infty(\mathbb{R}^n)$?
3. Trova una $T \in \mathcal{S}'(\mathbb{R})$ per cui né $T$ né $\hat T$ sono funzioni.
:::
