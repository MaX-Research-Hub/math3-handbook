---
title: L'argomento
source: content/S23-vectors-and-complex-numbers/08-polar-form/01-argument.md
source_hash: "c95c06cf"
translator: agent
reviewed_by: ""
---

Un punto del piano ha due coordinate. Possiamo individuarlo anche con la sua distanza dall'origine e la sua direzione vista dall'origine. Per un numero complesso $z = a + bi$ la distanza da $0$ è il [[modulus|modulo]] $|z| = \sqrt{a^2 + b^2}$ del Capitolo 7. In questa sezione misuriamo la direzione.

Misuriamo un angolo a partire dall'asse reale positivo, in senso antiorario, in radianti. Un angolo negativo ruota in senso orario. L'angolo $\theta$ dà il punto $\cos\theta + i\sin\theta$ sulla circonferenza goniometrica. Quando $z \ne 0$, il numero $z/|z|$ ha modulo $1$, quindi appartiene anche lui alla circonferenza goniometrica. È il punto in cui la semiretta da $0$ per $z$ incontra la circonferenza.

::: definition def:polar-argument (Argomento)
Sia $z = a + bi$ un numero complesso con $z \ne 0$. Un **argomento** di $z$ è un numero reale $\theta$ tale che
$$ \cos\theta = \frac{a}{|z|} \quad\text{e}\quad \sin\theta = \frac{b}{|z|}. $$
:::

::: lean def:polar-argument
:::

Quindi $\theta$ è un argomento di $z$ quando la semiretta da $0$ con angolo $\theta$ passa per $z$. Ogni $z \ne 0$ ha un argomento, perché $z/|z|$ è un punto della circonferenza goniometrica, e ogni punto della circonferenza goniometrica è $\cos\theta + i\sin\theta$ per un opportuno angolo $\theta$. Il numero $0$ non ha argomento: non ha direzione.

L'argomento non è unico. Il seno e il coseno non cambiano quando si aggiunge $2\pi$ all'angolo, quindi con $\theta$ anche i numeri $\theta + 2\pi$, $\theta - 2\pi$, $\theta + 4\pi$, e così via, sono argomenti (@fig:polar-argument). Viceversa, due angoli con lo stesso seno e lo stesso coseno danno lo stesso punto della circonferenza goniometrica, quindi differiscono di un numero intero di giri completi. Gli argomenti di $z$ sono esattamente i numeri $\theta + 2\pi k$, dove $k$ è un intero.

::: figure fig:polar-argument {fig=s23-polar-argument width=0.95}
Tre argomenti di $z = -1 + \sqrt{3}\,i$. (a) La rotazione di $2\pi/3$. (b) Un giro completo in più, $2\pi/3 + 2\pi$. (c) La rotazione oraria $-4\pi/3$. Tutte e tre le rotazioni terminano sulla stessa semiretta.
:::

## L'argomento principale

Per avere un solo numero per ogni $z$, scegliamo un argomento.

::: definition def:polar-principal-argument (Argomento principale)
Sia $z \ne 0$. L'**argomento principale** di $z$, scritto $\arg z$, è l'argomento $\theta$ di $z$ con $-\pi < \theta \le \pi$.
:::

::: lean def:polar-principal-argument
:::

Di argomenti così ce n'è esattamente uno. Gli argomenti di $z$ distano $2\pi$ l'uno dall'altro, e l'intervallo $(-\pi, \pi]$ ha lunghezza $2\pi$ e contiene solo uno dei suoi due estremi. Il semipiano superiore dà gli argomenti principali da $0$ a $\pi$, e il semipiano inferiore dà quelli tra $-\pi$ e $0$. Sull'asse reale negativo l'argomento principale è $\pi$, non $-\pi$.

::: example ex:polar-four-quadrants
I quattro numeri sugli assi hanno $\arg 1 = 0$, $\arg i = \pi/2$, $\arg(-1) = \pi$ e $\arg(-i) = -\pi/2$.

I quattro numeri $\pm 2 \pm 2i$ hanno modulo $2\sqrt{2}$ e ciascuno sta su una diagonale degli assi (@fig:polar-quadrants). Quindi $\arg(2 + 2i) = \pi/4$ e $\arg(-2 + 2i) = 3\pi/4$. Nel semipiano inferiore si ruota in senso orario: $\arg(-2 - 2i) = -3\pi/4$ e $\arg(2 - 2i) = -\pi/4$.
:::

::: figure fig:polar-quadrants {fig=s23-polar-quadrants width=0.55}
Gli argomenti principali di $\pm 2 \pm 2i$. Sopra l'asse reale sono positivi, sotto sono negativi. Sull'asse reale negativo, disegnato in colore, l'argomento principale è $\pi$.
:::

## Calcolo dell'argomento principale

Per $z = a + bi$ con $a \ne 0$, un argomento $\theta$ soddisfa $\tan\theta = \sin\theta / \cos\theta = b/a$. L'arcotangente dà un angolo con questa tangente, compreso tra $-\pi/2$ e $\pi/2$. È l'angolo giusto solo quando $z$ si trova a destra dell'asse immaginario.

::: proposition prop:polar-arg-formula (L'argomento principale dall'arcotangente)
Sia $z = a + bi$ con $z \ne 0$. Allora
$$ \arg z = \begin{cases} \arctan(b/a) & \text{se } a > 0, \\ \arctan(b/a) + \pi & \text{se } a < 0 \text{ e } b \ge 0, \\ \arctan(b/a) - \pi & \text{se } a < 0 \text{ e } b < 0, \\ \pi/2 & \text{se } a = 0 \text{ e } b > 0, \\ -\pi/2 & \text{se } a = 0 \text{ e } b < 0. \end{cases} $$ {#eq:polar-arg-formula}
:::

::: lean prop:polar-arg-formula
:::

Idea della dimostrazione: prima il caso $a > 0$, con l'identità $1 + \tan^2\theta = 1/\cos^2\theta$; poi ricaviamo il caso $a < 0$ da $-z$, che si trova a destra.

::: proof
Sia $a > 0$ e $\theta = \arctan(b/a)$. Allora $-\pi/2 < \theta < \pi/2$, quindi $\cos\theta > 0$, e
$$ \cos\theta = \frac{1}{\sqrt{1 + \tan^2\theta}} = \frac{1}{\sqrt{1 + b^2/a^2}} = \frac{a}{\sqrt{a^2 + b^2}} = \frac{a}{|z|}. $$
Inoltre $\sin\theta = \tan\theta\cos\theta = (b/a)(a/|z|) = b/|z|$. Quindi $\theta$ è un argomento di $z$ e appartiene a $(-\pi, \pi]$.

Sia $a < 0$. Il numero $-z = -a - bi$ ha parte reale positiva $-a$, e $(-b)/(-a) = b/a$. Per il primo caso, $\theta = \arctan(b/a)$ è un argomento di $-z$. Poiché $\cos(\theta \pm \pi) = -\cos\theta$ e $\sin(\theta \pm \pi) = -\sin\theta$, sia $\theta + \pi$ sia $\theta - \pi$ sono argomenti di $z$. Se $b \ge 0$, allora $b/a \le 0$, quindi $-\pi/2 < \theta \le 0$ e $\theta + \pi$ appartiene a $(\pi/2, \pi]$. Se $b < 0$, allora $b/a > 0$, quindi $0 < \theta < \pi/2$ e $\theta - \pi$ appartiene a $(-\pi, -\pi/2)$.

Sia $a = 0$. Allora $z = bi$, e $\cos\theta = 0$ con $\sin\theta = b/|b|$ dà $\theta = \pi/2$ per $b > 0$ e $\theta = -\pi/2$ per $b < 0$.
:::

::: example ex:polar-arg-compute
Per $z = -3 + 4i$ si ha $a < 0$ e $b \ge 0$, quindi $\arg z = \arctan(-4/3) + \pi \approx -0.927 + 3.142 = 2.214$, circa $126.9^\circ$. Per $z = -3 - 4i$ si ha $a < 0$ e $b < 0$, quindi $\arg z = \arctan(4/3) - \pi \approx 0.927 - 3.142 = -2.214$.
:::

::: pitfall pit:polar-arg-range (L'intervallo dell'argomento)
Tre errori nascono dall'intervallo $(-\pi, \pi]$.

1. Alcuni libri e calcolatrici usano l'intervallo $[0, 2\pi)$. Lì $\arg(-i) = 3\pi/2$, mentre in questo libro $\arg(-i) = -\pi/2$. Entrambi gli angoli danno la stessa semiretta. Di' sempre quale intervallo usi.
2. L'arcotangente dà solo angoli tra $-\pi/2$ e $\pi/2$. Per $-1 - i$ si ha $b/a = 1$ e $\arctan 1 = \pi/4$, ma $-1 - i$ sta nel terzo quadrante, e $\arg(-1 - i) = -3\pi/4$ (@fig:polar-arctan). Trova prima il quadrante, poi usa l'@eq:polar-arg-formula.
3. La somma $\arg z + \arg w$ può uscire dall'intervallo. Allora non è $\arg(zw)$, benché sia un argomento di $zw$. I'@rem:polar-arg-product nella Sezione 3 dà un esempio e la regola corretta.
:::

::: figure fig:polar-arctan {fig=s23-polar-arctan width=0.5}
I numeri $1 + i$ e $-1 - i$ stanno su una retta per $0$, quindi $b/a = 1$ per entrambi. L'arcotangente dà $\pi/4$ per entrambi, ma $\arg(-1 - i) = -3\pi/4$.
:::

::: check chk:polar-argument
1. Calcola $\arg(3i)$, $\arg(-5)$ e $\arg(1 - i)$.
2. Calcola $\arg(-1 + \sqrt{3}\,i)$.
3. Un amico scrive $\arg(-2) = -\pi$. È corretto?
4. Indica tre argomenti diversi di $i$.
:::
