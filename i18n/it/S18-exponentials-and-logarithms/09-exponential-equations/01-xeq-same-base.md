---
title: "La stessa base da entrambe le parti"
source: content/S18-exponentials-and-logarithms/09-exponential-equations/01-xeq-same-base.md
source_hash: "96a98d37"
translator: agent
reviewed_by: ""
---

Alcune equazioni esponenziali non richiedono uno strumento nuovo. L'equazione $2^x = 32$ ha soluzione $x = 5$, perché $32 = 2^5$. In questa sezione trasformiamo questa idea in un metodo e dimostriamo che fornisce tutte le soluzioni.

## Equazioni esponenziali

::: definition def:xeq-equation (Equazione esponenziale)
Un'**equazione esponenziale** è un'equazione in cui l'incognita compare in un esponente, come in $2^x = 32$, $3 \cdot 2^x = 50$ oppure $4^x - 6 \cdot 2^x + 8 = 0$.
:::

L'equazione $x^2 = 9$ non è un'equazione esponenziale: lì l'incognita è la base. La differenza conta. L'equazione $x^2 = 9$ ha due soluzioni, $3$ e $-3$. L'equazione $2^x = 8$ ne ha solo una, perché la funzione $x \mapsto 2^x$ è iniettiva.

## Confrontare gli esponenti

::: proposition prop:xeq-compare (Potenze uguali della stessa base)
Sia $b > 0$ con $b \ne 1$. Per tutti i numeri reali $s$ e $t$,
$$ b^s = b^t \quad \text{esattamente quando} \quad s = t. $$
:::

::: proof
Se $s = t$, allora $b^s = b^t$. Viceversa, per $b > 1$ la funzione $x \mapsto b^x$ è iniettiva per il @thm:expf-shape, quindi da $b^s = b^t$ segue $s = t$. Per $0 < b < 1$ si ha $\frac{1}{b} > 1$ e $b^x = \left(\frac{1}{b}\right)^{-x}$. Quindi da $b^s = b^t$ segue $\left(\frac{1}{b}\right)^{-s} = \left(\frac{1}{b}\right)^{-t}$, poi $-s = -t$, e quindi $s = t$.
:::

La base 1 è esclusa per un buon motivo: $1^s = 1^t$ per tutti gli $s$ e tutti gli $t$. Il metodo è questo: scrivi entrambi i membri come potenze di una stessa base $b \ne 1$, poi uguaglia gli esponenti. Ogni passo produce un'equazione equivalente, così non si perde nessuna soluzione e non se ne aggiunge nessuna.

::: example ex:xeq-four-eight
Risolvi $4^{x + 1} = 8^x$.

Sia 4 sia 8 sono potenze di 2: $4 = 2^2$ e $8 = 2^3$. Per la proprietà della potenza di potenza,
$$ 4^{x + 1} = \left(2^2\right)^{x + 1} = 2^{2x + 2} \qquad \text{e} \qquad 8^x = \left(2^3\right)^x = 2^{3x}. $$
Quindi l'equazione diventa $2^{2x + 2} = 2^{3x}$. Per la @prop:xeq-compare è equivalente a $2x + 2 = 3x$, quindi $x = 2$. Verifica: $4^3 = 64$ e $8^2 = 64$. La @fig:xeq-four-eight mostra le due curve.
:::

::: figure fig:xeq-four-eight {fig=s18-xeq-four-eight width=0.65}
Le curve $y = 4^{x + 1}$ e $y = 8^x$ si incontrano in un punto, $(2, 64)$. A sinistra di questo punto la prima curva è più alta, a destra la seconda.
:::

::: example ex:xeq-roots
Risolvi (a) $9^x = \frac{1}{27}$ e (b) $25^x = 5\sqrt{5}$.

(a) $9^x = 3^{2x}$ e $\frac{1}{27} = 3^{-3}$. Quindi $2x = -3$ e $x = -\frac{3}{2}$.

(b) $25^x = 5^{2x}$ e $5\sqrt{5} = 5^1 \cdot 5^{1/2} = 5^{3/2}$, con un [[rational-exponent|esponente razionale]] del Capitolo 2. Quindi $2x = \frac{3}{2}$ e $x = \frac{3}{4}$.
:::

::: example ex:xeq-quadratic-exponent
Risolvi $2^{x^2 - 3x} = \frac{1}{4}$.

Scrivi $\frac{1}{4} = 2^{-2}$. Allora $x^2 - 3x = -2$, quindi $x^2 - 3x + 2 = (x - 1)(x - 2) = 0$. Le soluzioni sono $x = 1$ e $x = 2$. Qui l'equazione esponenziale ha due soluzioni, perché l'esponente $x^2 - 3x$ assume il valore $-2$ due volte. La @fig:xeq-quadratic-exponent lo mostra.
:::

::: figure fig:xeq-quadratic-exponent {fig=s18-xeq-quadratic-exponent width=0.65}
La curva $y = 2^{x^2 - 3x}$ e la retta $y = \frac{1}{4}$. Si incontrano in $x = 1$ e $x = 2$. Il punto più basso della curva è in $x = \frac{3}{2}$, con altezza $2^{-9/4} \approx 0.21$.
:::

::: pitfall pit:xeq-different-bases (Esponenti di basi diverse)
Lan risolve $4^{x + 1} = 8^x$ così: «I due membri sono uguali, quindi gli esponenti sono uguali: $x + 1 = x$. Questo è falso, quindi l'equazione non ha soluzione.» Ma la @prop:xeq-compare richiede la stessa base da entrambe le parti. Le basi 4 e 8 sono diverse, e $4^3 = 8^2$ mostra che esponenti diversi possono dare potenze uguali. Scrivi prima entrambi i membri con base 2, come nell'@ex:xeq-four-eight.
:::

## Prodotti e somme di potenze

Le proprietà delle potenze spesso portano un'equazione alla forma $b^s = b^t$.

::: example ex:xeq-product
Risolvi $2^x \cdot 4^{x - 1} = 32$.

Il membro di sinistra è $2^x \cdot 2^{2x - 2} = 2^{3x - 2}$, per la proprietà del prodotto. Il membro di destra è $2^5$. Quindi $3x - 2 = 5$ e $x = \frac{7}{3}$.
:::

::: example ex:xeq-common-factor
Risolvi $3^{x + 2} + 3^x = 90$.

Qui a sinistra c'è una somma di potenze, e la proprietà del prodotto non si applica a una somma. Ma $3^{x + 2} = 9 \cdot 3^x$, quindi il membro di sinistra è $9 \cdot 3^x + 3^x = 10 \cdot 3^x$. L'equazione diventa $10 \cdot 3^x = 90$, quindi $3^x = 9 = 3^2$ e $x = 2$.
:::

Non tutte le equazioni si risolvono così. L'equazione $2^x = 5$ chiede l'esponente che trasforma 2 in 5, e nessuna semplice potenza di 2 è uguale a 5. Per il @thm:expf-range esiste esattamente una soluzione, compresa tra 2 e 3. La sezione successiva le dà un nome.

::: check chk:xeq-same-base
1. Risolvi $5^{2x - 1} = 125$ e $\left(\frac{1}{2}\right)^x = 16$.
2. Risolvi $27^x = 9^{x + 2}$.
3. Risolvi $3^{x^2} = 81$.
4. Risolvi $2^{x + 3} - 2^x = 56$.
:::
