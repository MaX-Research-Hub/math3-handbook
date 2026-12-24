---
title: Di nuovo le radici quadrate
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/01-surd-roots.md
source_hash: "b6748663"
translator: agent
reviewed_by: ""
---

Quale numero ha quadrato 49? Sia 7 sia $-7$, perché $7^2 = 49$ e $(-7)^2 = 49$. Una lunghezza non può essere negativa, quindi per il lato di un quadrato serve quello positivo. Il segno di radice quadrata sceglie questo numero.

::: remark rem:surd-sqrt (Che cosa significa $\sqrt{a}$)
Sia $a \ge 0$. La radice quadrata $\sqrt{a}$ è il numero che è 0 o positivo e il cui quadrato è $a$. Quindi $\sqrt{a} \ge 0$ e $\left(\sqrt{a}\right)^2 = a$. Nel Capitolo 7 di S12 si mostra che esiste esattamente un tale numero per ogni $a \ge 0$. Per $a < 0$ non esiste nessun numero così tra i numeri di questo libro, perché il quadrato di ogni numero è 0 o positivo (Capitolo 1).
:::

Quindi $\sqrt{49} = 7$, $\sqrt{0} = 0$, $\sqrt{\frac{9}{25}} = \frac{3}{5}$ e $\sqrt{0.01} = 0.1$. In ogni caso verifichiamo due cose: il numero non è negativo e il suo quadrato è il numero sotto il segno di radice. L'espressione $\sqrt{-4}$ non ha significato qui, perché nessun numero ha quadrato $-4$.

## Radicali

Alcune radici quadrate sono numeri interi o frazioni, come $\sqrt{49} = 7$. La maggior parte non lo è. Il lato $\sqrt{2}$ dei quadratini nella @fig:surd-opening non è una frazione (@thm:surd-root2 qui sotto). Le sue cifre decimali $1.41421356\ldots$ continuano all'infinito senza alcun blocco che si ripeta. Queste radici hanno un nome.

::: definition def:surd-surd (Radicale)
Un **radicale** è la radice quadrata $\sqrt{a}$ di un numero razionale $a \ge 0$ che non è a sua volta un numero razionale. In senso più ampio, chiamiamo radicale anche un'espressione come $3\sqrt{2}$ o $1 + \sqrt{5}$, quando è formata da queste radici e da numeri razionali.
:::

Quindi $\sqrt{2}$, $\sqrt{3}$, $\sqrt{50}$ e $\sqrt{\frac{1}{2}}$ sono radicali. Molti libri italiani chiamano radicale ogni espressione con il segno di radice, anche $\sqrt{4}$; qui la parola indica solo le radici irrazionali. Il segno $\sqrt{\phantom{a}}$ è il segno di radice, e il numero che vi sta sotto è il radicando.

::: example ex:surd-not-surd
Le radici $\sqrt{16} = 4$, $\sqrt{\frac{4}{9}} = \frac{2}{3}$ e $\sqrt{1.44} = 1.2$ non sono radicali, perché il loro valore è razionale. L'espressione $\sqrt{-3}$ non è nemmeno un radicale: non ha significato tra i nostri numeri.
:::

Come facciamo a sapere che $\sqrt{2}$ non è una frazione? La dimostrazione è nel Capitolo 8 di S12. La ripetiamo qui, perché la stessa idea mostra che molte altre radici sono radicali.

::: theorem thm:surd-root2 ($\sqrt{2}$ non è una frazione)
Non esiste alcuna frazione $\frac{p}{q}$ con $p$ e $q \ge 1$ numeri interi tale che $\left(\frac{p}{q}\right)^2 = 2$.
:::

::: proof
Supponi che esista una tale frazione. Possiamo semplificare i fattori comuni, quindi possiamo supporre che $\frac{p}{q}$ sia ridotta ai minimi termini: $p$ e $q$ non hanno un fattore comune maggiore di 1. Da $\frac{p^2}{q^2} = 2$ ricaviamo $p^2 = 2q^2$. Quindi $p^2$ è pari. Allora anche $p$ è pari, perché il quadrato di un numero dispari è dispari: $(2k + 1)^2 = 4k^2 + 4k + 1$. Scrivi $p = 2m$. Allora $4m^2 = 2q^2$, quindi $q^2 = 2m^2$ e $q^2$ è pari. Come prima, $q$ è pari. Ora $p$ e $q$ hanno il fattore comune 2, e questo è impossibile per una frazione ridotta ai minimi termini. Quindi la frazione non può esistere.
:::

La stessa dimostrazione, con 3 al posto di 2, mostra che $\sqrt{3}$ è un radicale (@exr:surd-root3). In generale, l'@exr:surd-whole-or-surd mostra che per un numero intero $n$ la radice $\sqrt{n}$ è o un numero intero o un radicale. Non è mai una frazione come $\frac{7}{2}$.

## Una spirale di radici

Il teorema di Pitagora (S12, Capitolo 9) dà un modo di disegnare ogni radice $\sqrt{n}$ come lunghezza. Parti da un triangolo rettangolo con i cateti di lunghezza 1. La sua ipotenusa è $\sqrt{1 + 1} = \sqrt{2}$. Su questo lato costruisci un secondo triangolo rettangolo, con l'altro cateto lungo 1. La sua ipotenusa è $\sqrt{2 + 1} = \sqrt{3}$. Continua in questo modo (@fig:surd-spiral).

::: figure fig:surd-spiral {fig=s15-surd-spiral width=0.7}
La spirale di Teodoro. Ogni triangolo ha un angolo retto e un lato esterno di lunghezza 1. Le ipotenuse, che partono dal centro, hanno lunghezze $\sqrt{2}, \sqrt{3}, \sqrt{4} = 2, \sqrt{5}, \ldots, \sqrt{17}$. Un altro triangolo si sovrapporrebbe al primo.
:::

A ogni passo il quadrato dell'ipotenusa cresce di $1^2 = 1$. Quindi dopo $n - 1$ triangoli l'ipotenusa è $\sqrt{n}$. Il matematico greco Teodoro dimostrò che $\sqrt{3}, \sqrt{5}, \ldots, \sqrt{17}$ non sono frazioni, e la spirale porta il suo nome (vedi le note).

## La radice di un quadrato

Quanto vale $\sqrt{a^2}$? Per $a = 5$ otteniamo $\sqrt{25} = 5$. Per $a = -5$ otteniamo ancora $\sqrt{(-5)^2} = \sqrt{25} = 5$, non $-5$. La risposta è il valore assoluto di $a$.

::: proposition prop:surd-sqrt-square (La radice di un quadrato)
Per ogni numero $a$, $\sqrt{a^2} = |a|$.
:::

::: proof
Il numero $|a|$ è 0 o positivo. Il suo quadrato è $|a|^2 = a^2$: per $a \ge 0$ è $a \cdot a$, e per $a < 0$ è $(-a)(-a) = a^2$. Quindi $|a|$ è il numero che è 0 o positivo e ha quadrato $a^2$. Per il @rem:surd-sqrt questo numero è $\sqrt{a^2}$.
:::

La @fig:surd-abs mostra i due casi sul grafico. Per $x \ge 0$ il grafico di $\sqrt{x^2}$ è la retta $y = x$, e per $x < 0$ è la retta $y = -x$.

::: figure fig:surd-abs {fig=s15-surd-abs width=0.6}
Il grafico di $y = \sqrt{x^2}$ è il grafico di $y = |x|$, una V con il vertice nell'origine. La retta tratteggiata $y = x$ coincide con il grafico solo per $x \ge 0$.
:::

::: pitfall pit:surd-sqrt-square ($\sqrt{a^2}$ è sempre $a$?)
No. È $a$ solo quando $a \ge 0$. Per $a = -3$ otteniamo $\sqrt{(-3)^2} = \sqrt{9} = 3 = -a$. Quindi «la radice annulla il quadrato» è vero solo per i numeri che sono 0 o positivi. Nell'altro ordine non ci sono problemi: $\left(\sqrt{a}\right)^2 = a$ per ogni $a \ge 0$.
:::

::: example ex:surd-root-square
(a) $\sqrt{(-7)^2} = |-7| = 7$.

(b) $\sqrt{x^2 - 6x + 9} = \sqrt{(x - 3)^2} = |x - 3|$. Verifichiamo il primo passaggio sviluppando: $(x - 3)^2 = x^2 - 6x + 9$. Per $x = 1$ il valore è $|1 - 3| = 2$, e infatti $\sqrt{1 - 6 + 9} = \sqrt{4} = 2$.

(c) $\sqrt{x^4} = \sqrt{\left(x^2\right)^2} = \left|x^2\right| = x^2$, perché $x^2 \ge 0$.
:::

## Numeri più grandi hanno radici più grandi

Da $4 < 9$ ci aspettiamo $\sqrt{4} < \sqrt{9}$, e infatti $2 < 3$. La @fig:surd-graph mostra il grafico di $y = \sqrt{x}$: cresce da sinistra a destra.

::: figure fig:surd-graph {fig=s15-surd-graph width=0.8}
Il grafico di $y = \sqrt{x}$ per $0 \le x \le 10$. Passa per $(1, 1)$, $(4, 2)$ e $(9, 3)$, e cresce ovunque. Le radici $\sqrt{2} \approx 1.41$ e $\sqrt{3} \approx 1.73$ stanno tra 1 e 2.
:::

::: proposition prop:surd-increasing (Le radici quadrate conservano l'ordine)
Sia $0 \le a < b$. Allora $\sqrt{a} < \sqrt{b}$.
:::

::: proof
Scrivi $x = \sqrt{a}$ e $y = \sqrt{b}$, quindi $x \ge 0$, $y \ge 0$, $x^2 = a$ e $y^2 = b$. Supponi che $y \le x$. Allora $y \cdot y \le x \cdot y \le x \cdot x$: il primo passaggio moltiplica $y \le x$ per $y \ge 0$, e il secondo per $x \ge 0$. Quindi $b = y^2 \le x^2 = a$. Questo è falso, perché $a < b$. Quindi $y \le x$ è impossibile, e $x < y$.
:::

La proposizione ci permette di collocare una radice tra due numeri interi. Poiché $36 < 40 < 49$, otteniamo $6 < \sqrt{40} < 7$. Per trovare la prima cifra decimale, proviamo $6.3^2 = 39.69$ e $6.4^2 = 40.96$. Quindi $6.3 < \sqrt{40} < 6.4$.

::: example ex:surd-compare
Qual è maggiore, $3\sqrt{5}$ o $5\sqrt{2}$? Entrambi sono positivi, quindi possiamo confrontare i loro quadrati, per il Capitolo 1 e la @prop:surd-increasing. Otteniamo $\left(3\sqrt{5}\right)^2 = 9 \cdot 5 = 45$ e $\left(5\sqrt{2}\right)^2 = 25 \cdot 2 = 50$. Poiché $45 < 50$, si ha $3\sqrt{5} < 5\sqrt{2}$.
:::

Il passaggio «confronta i quadrati» è sicuro solo per numeri che sono 0 o positivi. Per $-3$ e $2$ si ha $-3 < 2$, ma $(-3)^2 = 9 > 4 = 2^2$.

::: check chk:surd-roots
1. Calcola $\sqrt{121}$, $\sqrt{\frac{16}{49}}$, $\sqrt{0.09}$ e $\sqrt{(-11)^2}$.
2. Quali di questi sono radicali: $\sqrt{8}$, $\sqrt{\frac{25}{4}}$, $\sqrt{0.4}$, $\sqrt{0.04}$?
3. Tra quali due numeri interi sta $\sqrt{90}$?
4. Qual è maggiore, $2\sqrt{7}$ o $3\sqrt{3}$?
:::
