---
title: La radice quadrata
source: content/S12-geometry-and-transformations/07-squares-and-roots/02-sqr-roots.md
source_hash: "0c638df4"
translator: agent
reviewed_by: ""
---

Il lato di un quadrato di area 49 è 7, perché $7^2 = 49$. Anche il numero $-7$ ha quadrato 49, ma un lato non può essere negativo. Quindi, tra i due numeri con quadrato 49, scegliamo quello che non è negativo.

::: definition def:sqr-root (Radice quadrata)
Sia $a \ge 0$. La **radice quadrata** di $a$ è il numero che è 0 o positivo e il cui quadrato è $a$. Lo scriviamo $\sqrt{a}$. Quindi $\sqrt{a} \ge 0$ e $\left(\sqrt{a}\right)^2 = a$.
:::

Il segno $\sqrt{\phantom{a}}$ è il segno di radice, e $\sqrt{a}$ si legge «radice quadrata di $a$» o «radice di $a$». Quindi $\sqrt{49} = 7$, $\sqrt{1} = 1$ e $\sqrt{0} = 0$. Per ogni risposta, controlla due cose: la risposta non è negativa e il suo quadrato è il numero sotto il segno.

::: example ex:sqr-roots (Radici quadrate di frazioni e decimali)
$\sqrt{\frac{9}{16}} = \frac{3}{4}$, perché $\frac{3}{4} \ge 0$ e $\left(\frac{3}{4}\right)^2 = \frac{9}{16}$. Allo stesso modo $\sqrt{0.25} = 0.5$, $\sqrt{1.44} = 1.2$, $\sqrt{400} = 20$ e $\sqrt{0.0009} = 0.03$.
:::

Se vuoi il numero negativo con quadrato 49, scrivi $-\sqrt{49} = -7$. Il segno $\sqrt{\phantom{a}}$ da solo non dà mai un numero negativo.

::: pitfall pit:sqr-plus-minus (La radice di 9 non è «più o meno 3»)
L'equazione $x^2 = 9$ ha due soluzioni, $3$ e $-3$. Ma $\sqrt{9}$ è un solo numero, $3$. Quando scrivi $\sqrt{9} = -3$, il membro di sinistra è 0 o positivo e quello di destra è negativo, quindi l'enunciato è falso.
:::

E $\sqrt{-4}$? Per la @prop:sqr-square-nonneg, nessun numero ha quadrato negativo. Quindi $\sqrt{a}$ non ha significato per $a < 0$ tra i numeri di questo libro.

## Esiste una sola radice

La definizione dice «il numero», non «un numero». Questa è un'affermazione: per ogni $a \ge 0$ esiste un numero che è 0 o positivo con quadrato $a$, e ce n'è solo uno. Dobbiamo dimostrarla.

::: theorem thm:sqr-one-root (Una sola radice quadrata)
Per ogni numero $a \ge 0$, esiste esattamente un numero $x \ge 0$ con $x^2 = a$.
:::

::: proof
Primo, esiste al massimo un numero così. Prendiamo due numeri diversi $x \ge 0$ e $y \ge 0$, e chiamiamo $x$ il più piccolo. Allora $0 \le x < y$ e per la @prop:sqr-order, $x^2 < y^2$. Quindi $x^2$ e $y^2$ non sono uguali e non possono essere entrambi $a$.

Secondo, esiste almeno un numero così. Disegna un quadrato di area $a$. Il suo lato è una lunghezza, quindi è un numero $x \ge 0$, e $x^2 = a$.
:::

La seconda parte della dimostrazione usa un fatto di geometria: esiste un quadrato di qualsiasi area e il suo lato ha una lunghezza. La @fig:sqr-exists mostra lo stesso fatto con il grafico di $y = x^2$. Quando $x$ passa da 0 a 8, la curva sale senza interruzioni da 0 a 64. Quindi la curva attraversa in qualche punto la retta di altezza 40. La prima parte della dimostrazione dice che la attraversa una sola volta. Un libro successivo dimostra che è «senza interruzioni» dalle proprietà della retta dei numeri.

::: figure fig:sqr-exists {fig=s12-sqr-exists width=0.6}
La curva $y = x^2$ per $x \ge 0$ sale senza interruzioni. Incontra la retta $y = 40$ in un punto. Quel punto sta sopra $\sqrt{40}$, un numero tra 6 e 7.
:::

La dimostrazione non dice che $\sqrt{a}$ sia un numero intero o una frazione. Spesso non è nessuna delle due. Il Capitolo 8 dimostra che $\sqrt{2}$ non è una frazione (@thm:irr-root-two).

## Elevare al quadrato ed estrarre la radice

Elevare al quadrato ed estrarre la radice si annullano a vicenda, ma solo per numeri che sono 0 o positivi. La @fig:sqr-machine mostra due macchine in fila. In (a), 7 entra nella macchina che eleva al quadrato e ne esce 49. La macchina delle radici prende 49 e restituisce 7. In (b), $-7$ entra e ne esce 49, ma la macchina delle radici dà 7, non $-7$.

::: figure fig:sqr-machine {fig=s12-sqr-machine width=0.95}
La prima macchina eleva al quadrato e la seconda estrae la radice quadrata. (a) Entra 7 e torna 7. (b) Entra $-7$ ed esce 7, non $-7$.
:::

Quindi $\left(\sqrt{a}\right)^2 = a$ per ogni $a \ge 0$, e $\sqrt{x^2} = x$ per ogni $x \ge 0$. Per un $x$ negativo, la radice di $x^2$ è l'opposto di $x$. Il valore assoluto unisce i due casi in una sola formula.

::: proposition prop:sqr-root-abs (La radice di un quadrato)
Per ogni numero $x$, $\sqrt{x^2} = |x|$.
:::

::: proof
Il numero $|x|$ è 0 o positivo. Il suo quadrato è $x^2$. Per $x \ge 0$ è vero perché $|x| = x$. Per $x < 0$ è vero perché $|x| = -x$ e $(-x)^2 = x^2$. Quindi $|x|$ è un numero che è 0 o positivo con quadrato $x^2$. Per il @thm:sqr-one-root, esiste un solo numero così, ed è $\sqrt{x^2}$. Quindi $\sqrt{x^2} = |x|$.
:::

La dimostrazione mostra come usare il @thm:sqr-one-root. Per dimostrare che $\sqrt{a} = b$, mostra che $b \ge 0$ e $b^2 = a$. Allora $b$ deve essere la radice. La @fig:sqr-abs mostra il grafico di $y = \sqrt{x^2}$. È la V di $y = |x|$, e coincide con la retta $y = x$ solo a destra di 0.

::: figure fig:sqr-abs {fig=s12-sqr-abs width=0.55}
Il grafico di $y = \sqrt{x^2}$ è il grafico di $y = |x|$. Per $x = -3$ il valore è 3. La retta tratteggiata $y = x$ sta sotto a sinistra di 0.
:::

::: pitfall pit:sqr-root-square (La radice di x al quadrato non è sempre x)
La formula $\sqrt{x^2} = x$ è falsa per $x$ negativo. Per $x = -5$, il membro di sinistra è $\sqrt{25} = 5$ e quello di destra è $-5$. Scrivi $\sqrt{x^2} = |x|$, oppure scrivi $\sqrt{x^2} = x$ solo quando sai già che $x \ge 0$.
:::

::: check chk:sqr-roots
1. Calcola $\sqrt{81}$, $\sqrt{\frac{4}{25}}$, $\sqrt{0.36}$ e $\sqrt{900}$.
2. Calcola $\sqrt{(-8)^2}$ e $\left(\sqrt{8}\right)^2$.
3. Un studente dice che $\sqrt{16} = -4$, perché $(-4)^2 = 16$. Che cosa c'è di sbagliato?
4. $\sqrt{-9}$ ha un significato? Spiega.
:::
