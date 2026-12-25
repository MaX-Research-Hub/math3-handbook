---
title: Esponentazione
source: content/F3-set-theory/05-ordinal-arithmetic/03-oar-exponentiation.md
source_hash: "e9c8c86f"
translator: agent
reviewed_by: ""
---

Una potenza è un prodotto ripetuto, con un estremo superiore in ogni limite. Le potenze di $\omega$ sono le più importanti: le sezioni successive scrivono ogni ordinale come somma di potenze di $\omega$. Questa sezione definisce le potenze, assegna loro un tipo d'ordine e dimostra le loro leggi.

## La definizione

::: definition def:oar-exponentiation (Esponentazione tra ordinali)
Per ordinali $\alpha$ e $\beta$, la potenza $\alpha^\beta$ è definita per ricorsione su $\beta$:

1. $\alpha^0 = 1$;
2. $\alpha^{\beta + 1} = \alpha^\beta \cdot \alpha$;
3. per un ordinale limite $\lambda$, $\alpha^\lambda = \sup \{\alpha^\beta : \beta < \lambda\}$ se $\alpha > 0$, e $0^\lambda = 0$.

Questa operazione è l'**esponentazione tra ordinali**.
:::

::: lean def:oar-exponentiation
:::

Il caso $\alpha = 0$ è particolare nel punto 3. Con l'estremo superiore, $0^\omega$ sarebbe $\sup \{1, 0, 0, \dots\} = 1$, ma la definizione lo pone a $0$, così che $0^\beta = 0$ per ogni $\beta > 0$.

Per i numeri naturali questa è la potenza abituale. Il punto 3 riserva una prima sorpresa:

$$
2^\omega = \sup \{2^n : n < \omega\} = \omega .
$$

Lo stesso vale per ogni numero naturale $n \ge 2$: $n^\omega = \omega$. Le potenze di $\omega$ stesso crescono: $\omega^2 = \omega \cdot \omega$, $\omega^3 = \omega^2 \cdot \omega$ e $\omega^\omega = \sup \{\omega^n : n < \omega\}$. Il tipo di $\mathbb{N} \times \mathbb{N}$ nell'ordine lessicografico, che il Capitolo 3 ha chiamato $\omega^2$, è $\omega \cdot \omega$ per la @prop:oar-mul-type. Quindi anche quel nome è una vera equazione.

## Potenze come tipi d'ordine

Il tipo di una potenza è un insieme di funzioni. Siano $\alpha$ e $\beta$ ordinali. Una funzione $f : \beta \to \alpha$ ha *supporto finito* se $f(x) \ne 0$ solo per un numero finito di $x \in \beta$. Sia $F(\beta, \alpha)$ l'insieme di queste funzioni. Per $f \ne g$ in $F(\beta, \alpha)$, l'insieme $\{x : f(x) \ne g(x)\}$ è finito e non vuoto, quindi ha un elemento massimo $x$. Poni

$$
f < g \iff f(x) < g(x) \text{ nel più grande } x \text{ con } f(x) \ne g(x).
$$ {#eq:oar-finite-support}

Questo è un ordine lineare stretto. Confronta un numero scritto con cifre: la cifra della posizione più alta in cui due numeri differiscono decide qual è maggiore. Qui $\beta$ dà le posizioni e $\alpha$ le cifre.

::: proposition prop:oar-finite-support (Potenze come funzioni a supporto finito)
Per ordinali $\alpha$ e $\beta$, l'insieme $F(\beta, \alpha)$ con l'ordine dell'@eq:oar-finite-support è un buon ordinamento di tipo $\alpha^\beta$.
:::

::: proof
Un ordine lineare isomorfo a un ordinale è un buon ordinamento, quindi basta trovare il tipo. Per $\alpha = 0$, l'insieme $F(\beta, 0)$ ha un elemento, la funzione vuota, quando $\beta = 0$, e nessun elemento quando $\beta > 0$. Questo coincide con $0^0 = 1$ e $0^\beta = 0$. Sia $\alpha > 0$. Usiamo l'induzione su $\beta$.

1. L'insieme $F(0, \alpha)$ ha un elemento, e $\alpha^0 = 1$.
2. Una funzione $f \in F(\beta + 1, \alpha)$ è una coppia: il suo valore $f(\beta)$ e la sua restrizione a $\beta$. L'ordine dell'@eq:oar-finite-support confronta prima $f(\beta)$ e poi le restrizioni. Quindi $F(\beta + 1, \alpha)$ è isomorfo a $F(\beta, \alpha) \otimes \alpha$, di tipo $\alpha^\beta \cdot \alpha = \alpha^{\beta + 1}$ per la @prop:oar-mul-type.
3. Sia $\lambda$ un limite. Per $\gamma < \lambda$, sia $I_\gamma$ l'insieme delle $f \in F(\lambda, \alpha)$ con $f(x) = 0$ per ogni $x \ge \gamma$; la restrizione a $\gamma$ è un isomorfismo di $I_\gamma$ su $F(\gamma, \alpha)$. L'insieme $I_\gamma$ è un segmento iniziale. Infatti sia $g < f$ con $f \in I_\gamma$, e sia $x$ la posizione massima in cui differiscono. Allora $f(x) > g(x) \ge 0$, quindi $x < \gamma$, e sopra $x$ la funzione $g$ coincide con $f$, che è $0$ da $\gamma$ in poi. Ogni $f$ appartiene a qualche $I_\gamma$: il suo supporto è finito, quindi ha un elemento massimo $m$, e $m + 1 < \lambda$. Per il @lem:oar-union il tipo è $\sup \{\alpha^\gamma : \gamma < \lambda\} = \alpha^\lambda$.
:::

Per $\beta = n$ finito, una funzione in $F(n, \omega)$ è una lista $(k_0, \dots, k_{n - 1})$ di numeri naturali, confrontata a partire dall'ultima voce, a ritroso. Quindi $\omega^n$ è il tipo di $\mathbb{N}^n$ in questo ordine. La @fig:oar-finite-support disegna $\omega^3$. Per $\beta = \omega$, l'insieme $F(\omega, \omega)$ contiene le successioni di numeri naturali che sono $0$ da una certa posizione in poi, e il suo tipo è $\omega^\omega$.

::: figure fig:oar-finite-support {fig=f3-oar-finite-support width=0.95}
L'ordinale $\omega^3$ come liste $(k_0, k_1, k_2)$ di numeri naturali, confrontate prima per $k_2$, poi per $k_1$, poi per $k_0$. Ogni blocco contiene le liste con un dato valore di $k_2$; dentro un blocco, ogni riga contiene le liste con un dato valore di $k_1$; lungo una riga, $k_0$ cresce. Sono disegnati solo i primi valori.
:::

## Le leggi dell'esponentazione

::: proposition prop:oar-exp-laws (Leggi dell'esponentazione)
Per tutti gli ordinali $\alpha$, $\beta$ e $\gamma$:

1. $\alpha^1 = \alpha$, $1^\beta = 1$ e $0^\beta = 0$ per $\beta > 0$;
2. $\alpha^{\beta + \gamma} = \alpha^\beta \cdot \alpha^\gamma$;
3. $(\alpha^\beta)^\gamma = \alpha^{\beta \cdot \gamma}$;
4. se $\alpha > 1$ e $\beta < \gamma$, allora $\alpha^\beta < \alpha^\gamma$;
5. se $\alpha \le \alpha'$, allora $\alpha^\beta \le \alpha'^\beta$;
6. se $\alpha > 1$, allora $\beta \le \alpha^\beta$;
7. se $\alpha > 0$, allora $\alpha^{\sup S} = \sup \{\alpha^\beta : \beta \in S\}$ per un insieme non vuoto $S$ di ordinali.
:::

::: proof
Il punto 1 è una breve induzione su $\beta$. Per il punto 4, il punto 2 della definizione e il punto 4 della @prop:oar-mul-laws danno $\alpha^{\delta + 1} = \alpha^\delta \cdot \alpha > \alpha^\delta \cdot 1 = \alpha^\delta$. Ora dimostra che $\beta < \gamma$ implica $\alpha^\beta < \alpha^\gamma$ per induzione su $\gamma$. Se $\gamma = \delta + 1$, allora $\beta \le \delta$, e $\alpha^\beta \le \alpha^\delta < \alpha^{\delta + 1}$, per l'ipotesi quando $\beta < \delta$. Se $\gamma$ è un limite, allora $\beta + 1 < \gamma$, e $\alpha^\beta < \alpha^{\beta + 1} \le \alpha^\gamma$.

Il punto 7 segue dal punto 4 come il punto 7 della @prop:oar-add-laws segue dal suo punto 3; per $\alpha = 1$ entrambi i membri sono $1$. Il punto 6 è un'induzione su $\beta$: se $\beta \le \alpha^\beta$, allora $\beta < \alpha^{\beta + 1}$ per il punto 4, quindi $\beta + 1 \le \alpha^{\beta + 1}$; e per un limite $\lambda$, ogni $\xi < \lambda$ soddisfa $\xi \le \alpha^\xi \le \alpha^\lambda$, quindi $\lambda \le \alpha^\lambda$. Il punto 5 è un'induzione su $\beta$ che usa i punti 4 e 6 della @prop:oar-mul-laws.

Per il punto 2, fissiamo $\alpha > 0$ e $\beta$, e usiamo l'induzione su $\gamma$. Per $\gamma = 0$ entrambi i membri sono $\alpha^\beta$. Per il passo successorio,

$$
\alpha^{\beta + \gamma + 1} = \alpha^{\beta + \gamma} \cdot \alpha = \alpha^\beta \cdot \alpha^\gamma \cdot \alpha = \alpha^\beta \cdot \alpha^{\gamma + 1} ,
$$

per associatività della moltiplicazione. Per un limite $\lambda$, l'ordinale $\beta + \lambda$ è l'estremo superiore degli ordinali $\beta + \xi$ con $\xi < \lambda$, per il punto 7 della @prop:oar-add-laws. Quindi i punti 7 di questa proposizione e 8 della @prop:oar-mul-laws danno

$$
\alpha^{\beta + \lambda} = \sup_{\xi < \lambda} \alpha^{\beta + \xi} = \sup_{\xi < \lambda} \alpha^\beta \cdot \alpha^\xi = \alpha^\beta \cdot \sup_{\xi < \lambda} \alpha^\xi = \alpha^\beta \cdot \alpha^\lambda .
$$

Per $\alpha = 0$, entrambi i membri del punto 2 sono $0$ a meno che $\beta = \gamma = 0$, quando entrambi valgono $1$. Il punto 3 è un'induzione su $\gamma$ nello stesso modo, con il punto 2 nel passo successorio: $(\alpha^\beta)^{\gamma + 1} = \alpha^{\beta \cdot \gamma} \cdot \alpha^\beta = \alpha^{\beta \cdot \gamma + \beta} = \alpha^{\beta \cdot (\gamma + 1)}$.
:::

::: lean prop:oar-exp-laws
:::

Per i punti 4 e 7, l'applicazione $\beta \mapsto \alpha^\beta$ è una funzione normale per $\alpha > 1$. Una legge dei numeri naturali non vale: $(\alpha \cdot \beta)^\gamma$ può essere diverso da $\alpha^\gamma \cdot \beta^\gamma$. Infatti

$$
(\omega \cdot 2)^2 = \omega \cdot 2 \cdot \omega \cdot 2 = \omega \cdot (2 \cdot \omega) \cdot 2 = \omega \cdot \omega \cdot 2 = \omega^2 \cdot 2 ,
$$

mentre $\omega^2 \cdot 2^2 = \omega^2 \cdot 4$.

::: check chk:oar-exponentiation
1. Calcola $3^\omega$, $3^{\omega + 1}$ e $\omega^{1 + \omega}$.
2. Quale funzione in $F(3, \omega)$ rappresenta l'ordinale $\omega^2 \cdot 4 + \omega \cdot 7 + 1$?
3. $(\omega^\omega)^\omega$ è uguale a $\omega^{\omega^2}$ o a $\omega^{\omega^\omega}$?
:::
