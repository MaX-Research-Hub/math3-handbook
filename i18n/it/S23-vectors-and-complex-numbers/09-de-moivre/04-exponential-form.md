---
title: La forma esponenziale
source: content/S23-vectors-and-complex-numbers/09-de-moivre/04-exponential-form.md
source_hash: "63968da1"
translator: agent
reviewed_by: ""
---

Il numero $\cos\theta + i\sin\theta$ ricorre in ogni formula di questo capitolo. Le sue regole assomigliano alle regole delle potenze: il prodotto somma gli angoli e la $n$-ésima potenza moltiplica l'angolo per $n$. Per una base reale $a > 0$ valgono le stesse regole $a^x a^y = a^{x + y}$ e $(a^x)^n = a^{nx}$. Questo suggerisce di scrivere $\cos\theta + i\sin\theta$ come una potenza con esponente $i\theta$.

## La definizione

::: definition def:moivre-exp-i-theta (Il numero $e^{i\theta}$)
Per un numero reale $\theta$, poniamo
$$ e^{i\theta} = \cos\theta + i\sin\theta. $$ {#eq:moivre-euler}
Un numero complesso non nullo scritto come $z = re^{i\theta}$ con $r > 0$ e $\theta$ reale è in **forma esponenziale**.
:::

::: lean def:moivre-exp-i-theta
:::

La forma esponenziale è la forma trigonometrica con un nome più breve. Quindi $r = |z|$ e $\theta$ è un argomento di $z$. Il numero $e^{i\theta}$ è il punto della circonferenza goniometrica con angolo $\theta$ (@fig:moivre-unit-circle-exp). Qui l'@eq:moivre-euler è una definizione. Non abbiamo calcolato $e$ elevato a $i\theta$, poiché non abbiamo ancora un significato per una potenza con esponente complesso. I motivi di questa scelta sono alla fine della sezione.

::: figure fig:moivre-unit-circle-exp {fig=s23-moivre-unit-circle-exp width=0.55}
Il punto $e^{i\theta}$ sulla circonferenza goniometrica, con i cateti $\cos\theta$ e $\sin\theta$, per $\theta = 55^\circ$. La sua immagine simmetrica rispetto all'asse reale è $e^{-i\theta}$.
:::

Alcuni valori: $e^{i \cdot 0} = 1$, $e^{i\pi/2} = i$, $e^{i\pi} = -1$ e $e^{2\pi i} = 1$. L'equazione $e^{i\pi} + 1 = 0$ contiene i cinque numeri $0$, $1$, $i$, $\pi$ ed $e$.

## Regole della forma esponenziale

::: proposition prop:moivre-exp-rules (Regole per $e^{i\theta}$)
Per numeri reali $\alpha$, $\beta$, $\theta$ e ogni intero $n$:

1. $e^{i\alpha} e^{i\beta} = e^{i(\alpha + \beta)}$;
2. $|e^{i\theta}| = 1$ e $\dfrac{1}{e^{i\theta}} = e^{-i\theta} = \overline{e^{i\theta}}$;
3. $(e^{i\theta})^n = e^{in\theta}$;
4. $e^{i\alpha} = e^{i\beta}$ esattamente quando $\alpha - \beta = 2\pi k$ per un intero $k$.
:::

::: proof
La regola 1 è il @thm:polar-product per due numeri di modulo $1$. Per la regola 2, $|e^{i\theta}|^2 = \cos^2\theta + \sin^2\theta = 1$, e $e^{-i\theta} = \cos\theta - i\sin\theta$ è il coniugato. Per la regola 1, $e^{i\theta} e^{-i\theta} = e^{0} = 1$. La regola 3 è il @thm:moivre-formula. La regola 4 è la @prop:polar-equal per due numeri di modulo $1$.
:::

::: lean prop:moivre-exp-rules
:::

Con queste regole si calcola in forma esponenziale come con le potenze dei numeri reali:
$$ re^{i\alpha} \cdot se^{i\beta} = rs\, e^{i(\alpha + \beta)}, \qquad \frac{re^{i\alpha}}{se^{i\beta}} = \frac{r}{s} e^{i(\alpha - \beta)}, \qquad (re^{i\theta})^n = r^n e^{in\theta}. $$

::: example ex:moivre-exp-compute
Abbiamo $1 + i = \sqrt{2}e^{i\pi/4}$, quindi $(1 + i)^{20} = 2^{10} e^{5\pi i} = 1024 e^{i\pi} = -1024$, come all'inizio del capitolo. Inoltre $-2 + 2i = 2\sqrt{2}\, e^{3\pi i/4}$ e $2e^{i\pi/3} \cdot 3e^{i\pi/6} = 6e^{i\pi/2} = 6i$.
:::

Se sommiamo e sottraiamo $e^{i\theta}$ ed $e^{-i\theta}$, otteniamo la @prop:moivre-z-plus-inverse per $n = 1$ in una nuova forma:
$$ \cos\theta = \frac{e^{i\theta} + e^{-i\theta}}{2}, \qquad \sin\theta = \frac{e^{i\theta} - e^{-i\theta}}{2i}. $$ {#eq:moivre-cos-sin-exp}

::: pitfall pit:moivre-exp-equal (Potenze uguali, angoli diversi)
Da $e^{i\alpha} = e^{i\beta}$ non si può concludere che $\alpha = \beta$. Per esempio, $e^{0} = e^{2\pi i} = 1$. Per i numeri reali, $e^x = e^y$ dà $x = y$, ma questo è falso per $e^{i\theta}$. La regola 4 della @prop:moivre-exp-rules dà la conclusione corretta: $\alpha = \beta + 2\pi k$ per un intero $k$. Scrivi sempre $2\pi k$ quando risolvi un'equazione come $e^{3i\theta} = e^{i\pi/2}$.
:::

## Perché la lettera $e$

La definizione dell'@eq:moivre-euler è coerente con due proprietà della funzione reale $e^{x}$.

::: remark rem:moivre-euler-limit (Un limite)
Per $x$ reale, $(1 + x/n)^n$ si avvicina a $e^x$ al crescere di $n$. Proviamo a fare lo stesso con $x = i\theta$. Il numero $1 + i\theta/n$ ha modulo $\sqrt{1 + \theta^2/n^2}$, che è vicino a $1$, e un argomento vicino a $\theta/n$. Per il @thm:moivre-formula, $(1 + i\theta/n)^n$ ha modulo vicino a $1$ e argomento vicino a $\theta$. Quindi si avvicina a $\cos\theta + i\sin\theta$ (@fig:moivre-euler-limit).
:::

::: figure fig:moivre-euler-limit {fig=s23-moivre-euler-limit width=0.95}
Le potenze di $w = 1 + i\pi/n$, collegate in ordine da $1$ a $w^n$. (a) $n = 4$. (b) $n = 16$. (c) $n = 64$. Al crescere di $n$, $w^n$ si avvicina a $-1 = e^{i\pi}$ e il percorso si avvicina alla semicirconferenza superiore.
:::

::: remark rem:moivre-derivative (Una derivata)
Per $k$ reale, la funzione $e^{kt}$ ha derivata $ke^{kt}$. Ora poniamo $f(t) = e^{it} = \cos t + i\sin t$ e calcoliamo la derivata della parte reale e di quella immaginaria:
$$ f'(t) = -\sin t + i\cos t = i(\cos t + i\sin t) = ie^{it}. $$
Quindi la regola vale anche con $k = i$. Come moto, $e^{it}$ si muove lungo la circonferenza goniometrica e la sua velocità $ie^{it}$ è la posizione ruotata di un angolo retto (@fig:moivre-velocity).
:::

::: figure fig:moivre-velocity {fig=s23-moivre-velocity width=0.5}
Il punto $e^{it}$ si muove lungo la circonferenza goniometrica con velocità $ie^{it}$. La velocità è la posizione ruotata di un quarto di giro, quindi è tangente alla circonferenza e ha modulo $1$.
:::

I testi universitari definiscono $e^{w}$ per ogni numero complesso $w$ mediante una serie di potenze e poi dimostrano l'@eq:moivre-euler come teorema. Mathlib fa lo stesso. Il suo teorema `Complex.exp_mul_I` dice $e^{x i} = \cos x + i\sin x$.

::: check chk:moivre-exp
1. Scrivi $-3i$ e $1 - \sqrt{3}i$ in forma esponenziale.
2. Calcola $\left(e^{i\pi/12}\right)^{8}$ in forma algebrica.
3. Trova tutti i reali $\theta$ tali che $e^{3i\theta} = i$.
:::
