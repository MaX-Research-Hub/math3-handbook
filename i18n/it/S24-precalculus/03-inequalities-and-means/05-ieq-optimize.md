---
title: "Massimi e minimi senza grafici"
source: content/S24-precalculus/03-inequalities-and-means/05-ieq-optimize.md
source_hash: "23c89bfe"
translator: agent
reviewed_by: ""
---

In S15 abbiamo trovato la massima area da recintare completando il quadrato, e nei capitoli successivi di questo libro troveremo i valori massimi e minimi con le pendenze. La disuguaglianza tra le medie offre un terzo metodo, spesso il più breve. Si applica quando una quantità è una somma i cui termini hanno prodotto costante, oppure un prodotto i cui fattori hanno somma costante.

## Somma fissa, prodotto fisso

::: proposition prop:ieq-fixed (Somma fissa e prodotto fisso)
Siano $a \ge 0$ e $b \ge 0$.

1. Se $a + b = s$, allora $ab \le \frac{s^2}{4}$, con uguaglianza esattamente quando $a = b = \frac{s}{2}$.
2. Se $ab = p$, allora $a + b \ge 2\sqrt{p}$, con uguaglianza esattamente quando $a = b = \sqrt{p}$.
:::

::: proof
Entrambe le parti sono il @thm:ieq-mean. Nella prima, $\sqrt{ab} \le \frac{s}{2}$, ed elevando al quadrato si ottiene $ab \le \frac{s^2}{4}$. Nella seconda, $\frac{a + b}{2} \ge \sqrt{p}$. In entrambi i casi l'uguaglianza vale esattamente quando $a = b$.
:::

Questo risponde alla domanda iniziale. Un rettangolo di perimetro 20 ha lati $a$ e $b$ con $a + b = 10$, quindi la sua area è al massimo $\frac{10^2}{4} = 25$, e solo il quadrato di lato 5 la raggiunge. Nessuna tabella potrebbe dimostrarlo, ma una sola riga di algebra sì.

::: example ex:ieq-area-36 (Un problema di riferimento)
Un rettangolo ha area 36. I suoi lati $a$ e $b$ soddisfano $ab = 36$, quindi per la @prop:ieq-fixed si ha $a + b \ge 2\sqrt{36} = 12$, e il perimetro $2(a + b)$ è almeno 24. Vale 24 solo per il quadrato di lato 6.
:::

La @fig:ieq-fixed-area mostra questo esempio. I vertici opposti dei rettangoli di area 36 stanno sulla curva $xy = 36$, e il loro perimetro $2\left(x + \frac{36}{x}\right)$ ha una valle con punto più basso nel quadrato.

::: figure fig:ieq-fixed-area {fig=s24-ieq-fixed-area width=0.95}
Rettangoli di area 36. A sinistra: i rettangoli 4 per 9, 6 per 6 e 9 per 4, con i vertici opposti sulla curva $xy = 36$. A destra: il perimetro $P = 2\left(x + \frac{36}{x}\right)$ in funzione del lato $x$. È minimo, 24, nel quadrato.
:::

Lo stesso ragionamento mostra che $x + \frac{1}{x} \ge 2$ per ogni $x > 0$, con uguaglianza solo per $x = 1$. I termini $x$ e $\frac{1}{x}$ hanno prodotto costante 1. Questa è la disuguaglianza che la @sec:nfo-sums-products ha dimostrato con un calcolo.

## Spezzare un termine

La disuguaglianza tra le medie dà una limitazione inferiore per una somma solo quando il prodotto dei termini è costante. A volte bisogna prima spezzare un termine, perché il prodotto diventi costante.

::: example ex:ieq-split (Spezzare un termine)
Trova il valore minimo di $x^2 + \frac{2}{x}$ per $x > 0$. I due termini hanno prodotto $2x$, che non è costante. Spezza il secondo termine in due metà uguali:
$$ x^2 + \frac{2}{x} = x^2 + \frac{1}{x} + \frac{1}{x} \ge 3\sqrt[3]{x^2 \cdot \frac{1}{x} \cdot \frac{1}{x}} = 3, $$
per il @thm:ieq-mean-three. L'uguaglianza richiede $x^2 = \frac{1}{x}$, cioè $x = 1$, e allora il valore è $1 + 2 = 3$. Quindi il valore minimo è 3, per $x = 1$.
:::

::: pitfall pit:ieq-not-constant (La limitazione deve essere costante)
Per $x^2 + \frac{2}{x}$, la disuguaglianza a due termini dà $x^2 + \frac{2}{x} \ge 2\sqrt{2x}$. Questo è vero, ma il secondo membro cambia con $x$, quindi non è una limitazione inferiore valida per tutti gli $x$ insieme. Una limitazione inferiore deve essere un numero fisso. Un secondo controllo: il valore deve essere raggiunto. Se l'uguaglianza è impossibile, quel numero non è il valore minimo.
:::

## La scatola aperta

Un foglio quadrato di cartone di lato 12 cm diventa una scatola aperta: si ritaglia un quadrato di lato $x$ da ogni angolo e si ripiegano verso l'alto le quattro linguette, come nella @fig:ieq-box. Il fondo è un quadrato di lato $12 - 2x$, e l'altezza è $x$, quindi il volume è
$$ V = x(12 - 2x)^2, \qquad 0 < x < 6. $$

::: figure fig:ieq-box {fig=s24-ieq-box width=0.95}
Una scatola aperta da un foglio di lato 12. A sinistra: il foglio con un quadrato di lato $x = 2$ ritagliato da ogni angolo, con le linee di piega tratteggiate. A destra: il volume $V = x(12 - 2x)^2$ in funzione del lato ritagliato $x$. È massimo, 128, per $x = 2$.
:::

::: example ex:ieq-box (La scatola più grande)
I tre fattori $x$, $12 - 2x$ e $12 - 2x$ non hanno somma costante: la loro somma è $24 - 3x$. Ma i fattori $4x$, $12 - 2x$ e $12 - 2x$ hanno somma 24 per ogni $x$. Per il @thm:ieq-mean-three,
$$ 4x(12 - 2x)^2 \le \left(\frac{4x + (12 - 2x) + (12 - 2x)}{3}\right)^3 = 8^3 = 512. $$
Quindi $V = \frac{1}{4} \cdot 4x(12 - 2x)^2 \le 128$. L'uguaglianza richiede $4x = 12 - 2x$, cioè $x = 2$. La scatola più grande ha altezza 2 cm, il fondo di 8 cm per 8 cm, e il volume di 128 cm$^3$.
:::

Il fattore 4 è stato scelto perché i termini in $x$ si cancellino nella somma: $4x - 2x - 2x = 0$. Trovare un fattore così è l'arte di questo metodo.

## La lattina più economica

Una lattina è un cilindro chiuso di raggio $r$ e altezza $h$, e deve contenere 1 litro, cioè $\pi r^2 h = 1000$ cm$^3$. L'area del metallo è quella dei due fondi più la superficie laterale:
$$ S = 2\pi r^2 + 2\pi r h = 2\pi r^2 + \frac{2000}{r}, $$
poiché $h = \frac{1000}{\pi r^2}$. Quale raggio richiede meno metallo?

::: example ex:ieq-can (Il minor impiego di metallo)
I due termini $2\pi r^2$ e $\frac{2000}{r}$ non hanno prodotto costante. Spezza il secondo:
$$ S = 2\pi r^2 + \frac{1000}{r} + \frac{1000}{r} \ge 3\sqrt[3]{2\pi r^2 \cdot \frac{1000}{r} \cdot \frac{1000}{r}} = 3\sqrt[3]{2\pi \cdot 10^6} \approx 553.6. $$
L'uguaglianza richiede $2\pi r^2 = \frac{1000}{r}$, cioè $r^3 = \frac{1000}{2\pi}$ e $r \approx 5.42$ cm. Allora $h = \frac{1000}{\pi r^2} = 2r \approx 10.84$ cm. La lattina che usa meno metallo è alta quanto è larga.
:::

La @fig:ieq-can mostra l'area $S$ in funzione del raggio, insieme alle sue due parti. Una lattina stretta spreca metallo nella superficie laterale, e una lattina piatta lo spreca nei fondi. Le lattine vere sono spesso più alte di così, perché il metallo dei fondi è più spesso e anche le saldature costano metallo.

::: figure fig:ieq-can {fig=s24-ieq-can width=0.85}
L'area superficiale $S = 2\pi r^2 + \frac{2000}{r}$ di una lattina da 1 litro in funzione del raggio $r$ (linea piena), con i fondi $2\pi r^2$ e la superficie laterale $\frac{2000}{r}$ (tratteggiati). L'area minima è circa 553.6 cm$^2$, per $r \approx 5.42$ cm.
:::

::: check chk:ieq-optimize
1. Due numeri non negativi hanno somma 14. Qual è il valore massimo del loro prodotto?
2. Trova il valore minimo di $4x + \frac{9}{x}$ per $x > 0$, e il valore di $x$ per cui si raggiunge.
3. Un campo rettangolare di area 800 m$^2$ confina con un fiume, e la recinzione corre solo lungo gli altri tre lati. Qual è la recinzione più corta?
4. Trova il valore minimo di $x + \frac{4}{x^2}$ per $x > 0$.
:::
