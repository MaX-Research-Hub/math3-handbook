---
title: Funzioni non negative
source: content/N6-measure/05-lebesgue-integral/02-lint-nonnegative.md
source_hash: "e344eaa4"
translator: agent
reviewed_by: ""
---

Una funzione come $f(x) = x$ su $[0, 1]$ assume infiniti valori, quindi non è semplice. Ma molte funzioni semplici stanno sotto $f$, e i loro integrali sono minorazioni dell'area sotto $f$. Nella @fig:lint-sup tre di queste funzioni salgono fino a riempire l'area. L'integrale di $f$ è la migliore di queste minorazioni.

::: figure fig:lint-sup {fig=n6-lint-sup width=0.8}
La funzione $f(x) = 1 + \sin(3x)/2 + x/4$ su $[0, 3]$ e le scale $\varphi_1 \le \varphi_2 \le \varphi_3$ del @thm:mfn-simple-approx sotto il suo grafico, disegnate più scure al crescere di $n$. Ogni scala riempie una parte maggiore dell'area sotto $f$. I loro integrali sono circa $2.77$, $4.07$ e $4.27$, e l'area sotto $f$ è circa $4.44$.
:::

## La definizione

::: definition def:lint-nonnegative (Integrale di una funzione non negativa)
Sia $f : X \to [0, \infty]$ misurabile su uno spazio di misura $(X, \mathcal{A}, \mu)$. L'**integrale rispetto a μ** di $f$ è
$$ \int f \, d\mu = \sup \Big\{ \int \varphi \, d\mu : \varphi \text{ semplice}, \ 0 \le \varphi \le f \Big\} \in [0, \infty] . $$
:::

Scriviamo anche $\int_X f \, d\mu$ oppure $\int f(x) \, d\mu(x)$, e per la misura di Lebesgue $\int f \, dm$ oppure $\int f(x) \, dx$. Se $f$ è semplice, l'estremo superiore è raggiunto in $\varphi = f$, per la parte 3 della @prop:lint-well-defined, quindi le due definizioni coincidono. Da ciò seguono subito due regole. Se $0 \le f \le g$, allora ogni funzione semplice $\varphi \le f$ sta anche sotto $g$, quindi $\int f \, d\mu \le \int g \, d\mu$. Per una costante $c > 0$, le funzioni semplici sotto $cf$ sono le funzioni $c\varphi$ con $\varphi \le f$, quindi $\int cf \, d\mu = c \int f \, d\mu$.

La definizione non è facile da usare così com'è: l'estremo superiore si prende su una famiglia molto grande. Il teorema seguente dice che una sola successione basta.

## Il lemma principale

::: theorem thm:lint-simple-increasing (Funzioni semplici crescenti raggiungono l'integrale)
Siano $\varphi_1 \le \varphi_2 \le \dots$ funzioni semplici con $\varphi_n \ge 0$, e sia $\varphi_n(x) \to f(x)$ per ogni $x \in X$. Allora
$$ \int \varphi_n \, d\mu \uparrow \int f \, d\mu . $$
:::

::: proof
La funzione $f$ è misurabile per il @thm:mfn-limits. Gli integrali $\int \varphi_n$ crescono e sono al più $\int f$, quindi hanno un limite $L \le \int f$.

Per l'altra disuguaglianza, fissa una funzione semplice $\psi$ con $0 \le \psi \le f$ e un numero $t \in (0, 1)$. Sia $E_n = \{x : \varphi_n(x) \ge t \psi(x)\}$. Questi insiemi sono misurabili e crescono con $n$, poiché le $\varphi_n$ crescono. La loro unione è $X$. Infatti, se $\psi(x) = 0$ allora $x \in E_1$. Se $\psi(x) > 0$ allora $t \psi(x) < \psi(x) \le f(x)$, e $\varphi_n(x) \to f(x)$, quindi $\varphi_n(x) \ge t \psi(x)$ per $n$ abbastanza grande.

Poiché $\varphi_n \ge t \psi \mathbf{1}_{E_n}$, le parti 2 e 3 della @prop:lint-well-defined danno
$$ \int \varphi_n \, d\mu \ge t \int \psi \mathbf{1}_{E_n} \, d\mu = t \, \nu(E_n) , $$
dove $\nu(E) = \int \psi \mathbf{1}_E \, d\mu$ è la misura della @sec:lint-simple. Per la continuità di $\nu$ (@thm:salg-continuity), $\nu(E_n) \to \nu(X) = \int \psi \, d\mu$. Quindi $L \ge t \int \psi \, d\mu$. Fai tendere $t$ a $1$, e poi prendi l'estremo superiore su $\psi$: $L \ge \int f \, d\mu$.
:::

Il numero $t < 1$ è essenziale. Con $t = 1$ gli insiemi $\{\varphi_n \ge \psi\}$ possono non riempire $X$: per $\varphi_n = (1 - \frac1n) \mathbf{1}_{[0, 1]}$ e $\psi = \mathbf{1}_{[0, 1]}$ ciascuno di questi insiemi esclude $[0, 1]$.

Con le scale del @thm:mfn-simple-approx il teorema dà una ricetta. Per $f(x) = x$ su $[0, 1]$ la scala $\varphi_n$ ha valore $k 2^{-n}$ su $[k 2^{-n}, (k + 1) 2^{-n})$ per $0 \le k < 2^n$, quindi
$$ \int \varphi_n \, dm = \sum_{k=0}^{2^n - 1} \frac{k}{2^n} \cdot \frac{1}{2^n} = \frac{(2^n - 1) 2^n}{2 \cdot 4^n} = \frac{1 - 2^{-n}}{2} \to \frac12 . $$
Quindi $\int_{[0, 1]} x \, dx = \frac12$, come in N1, e le somme vi si avvicinano dal basso, come dice il teorema.

## Additività

L'estremo superiore nella @def:lint-nonnegative non mostra subito che l'integrale di una somma è la somma degli integrali. Il lemma principale lo fa.

::: theorem thm:lint-additive (Additività)
Siano $f, g : X \to [0, \infty]$ misurabili. Allora $\int (f + g) \, d\mu = \int f \, d\mu + \int g \, d\mu$.
:::

::: proof
Siano $\varphi_n$ e $\psi_n$ le scale di $f$ e $g$ del @thm:mfn-simple-approx. Le funzioni semplici $\varphi_n + \psi_n$ crescono e tendono a $f + g$ in ogni punto. Per il @thm:lint-simple-increasing applicato tre volte e per la parte 2 della @prop:lint-well-defined,
$$ \int (f + g) \, d\mu = \lim_n \int (\varphi_n + \psi_n) \, d\mu = \lim_n \int \varphi_n \, d\mu + \lim_n \int \psi_n \, d\mu = \int f \, d\mu + \int g \, d\mu . $$
:::

Per induzione, l'integrale di una somma finita di funzioni misurabili non negative è la somma dei loro integrali. Il Capitolo 6 passa dalle somme finite alle serie e dalle scale a ogni successione crescente. È il teorema della convergenza monotona, la cui dimostrazione parte dal @thm:lint-simple-increasing.

::: check chk:lint-nonnegative
1. Calcola $\int \varphi_n \, dm$ per le scale di $f(x) = 2x$ su $[0, 1]$, e il limite.
2. Sia $f \ge 0$ misurabile con $\int f \, d\mu = 0$, e sia $g$ misurabile con $0 \le g \le f$. Trova $\int g \, d\mu$.
3. Sia $\varphi_n = \mathbf{1}_{[0, n]}$ su $\mathbb{R}$. Che cosa dice il @thm:lint-simple-increasing su $\int \mathbf{1}_{[0, \infty)} \, dm$?
:::
