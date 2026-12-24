---
title: "L'esponente $\\frac{1}{n}$"
source: content/S18-exponentials-and-logarithms/02-fractional-exponents/03-rtx-unit-fractions.md
source_hash: "3c33f841"
translator: agent
reviewed_by: ""
---

In S15 l'esponente contava i fattori: $2^3 = 2 \cdot 2 \cdot 2$. Poi le proprietà delle potenze hanno dato un significato a $2^0$ e $2^{-3}$, dove non si conta nulla. Abbiamo scelto $2^0 = 1$ e $2^{-3} = \frac{1}{8}$ perché nessuna altra scelta mantiene vere le proprietà delle potenze. Ora facciamo lo stesso per l'esponente $\frac{1}{2}$.

## Che cosa richiedono le proprietà delle potenze

Supponiamo che il numero $2^{1/2}$ abbia un significato e che la proprietà $\left(a^m\right)^n = a^{mn}$ valga anche per lui. Allora

$$\left(2^{1/2}\right)^2 = 2^{\frac{1}{2} \cdot 2} = 2^1 = 2.$$

Quindi $2^{1/2}$ deve essere un numero il cui quadrato sia 2: $\sqrt{2}$ oppure $-\sqrt{2}$. Le potenze $2^n$ di S15 sono tutte positive, quindi prendiamo quella positiva, $2^{1/2} = \sqrt{2}$. Allo stesso modo, $\left(2^{1/3}\right)^3 = 2$ impone $2^{1/3} = \sqrt[3]{2}$, lo spigolo del serbatoio all'inizio del capitolo.

La proprietà $a^m \cdot a^n = a^{m+n}$ dà la stessa risposta: $2^{1/2} \cdot 2^{1/2} = 2^{1/2 + 1/2} = 2^1$. La @fig:rtx-side-edge mostra il significato in un disegno. La potenza $a^{1/2}$ è il lato di un quadrato di area $a$, e $a^{1/3}$ è lo spigolo di un cubo di volume $a$.

::: figure fig:rtx-side-edge {fig=s18-rtx-side-edge width=0.85}
(a) Un quadrato di area 5 ha lato $5^{1/2} = \sqrt{5} \approx 2.24$. (b) Un cubo di volume 5 ha spigolo $5^{1/3} = \sqrt[3]{5} \approx 1.71$.
:::

::: definition def:rtx-unit-fraction (L'esponente $\frac{1}{n}$)
Sia $a > 0$ e sia $n \ge 2$ un numero intero. Allora $a^{1/n} = \sqrt[n]{a}$.
:::

Quindi $81^{1/4} = 3$, $1000^{1/3} = 10$, $\left(\frac{1}{32}\right)^{1/5} = \frac{1}{2}$ e $7^{1/2} = \sqrt{7}$. Per la definizione, $a^{1/n}$ è positivo e $\left(a^{1/n}\right)^n = a$.

Chiediamo $a > 0$, anche quando $n$ è dispari e $\sqrt[n]{a}$ ha senso per $a$ negativo. La Sezione 4 mostra che cosa non va con una base negativa. Per un numero negativo manteniamo il segno di radice, come in $\sqrt[3]{-8}$. Per la base 0 scriviamo $\sqrt[n]{0} = 0$ quando ci serve.

## Passi di un quarto

Prendiamo la base 16 e gli esponenti $0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$. Ora $16^0 = 1$ e $16^1 = 16$. Poi, $16^{1/4} = \sqrt[4]{16} = 2$ e $16^{1/2} = 4$. Se la proprietà $a^m \cdot a^n = a^{m+n}$ deve restare vera, allora $16^{3/4} = 16^{1/2} \cdot 16^{1/4} = 8$. La Sezione 4 definisce $16^{3/4}$ e dà lo stesso valore. Quindi i valori sono $1, 2, 4, 8, 16$. Ogni passo di $\frac{1}{4}$ nell'esponente moltiplica il valore per lo stesso fattore 2, come mostra la @fig:rtx-quarters.

::: figure fig:rtx-quarters {fig=s18-rtx-quarters width=0.9}
In alto, gli esponenti $0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$ a passi uguali. In basso, le potenze di 16 a questi esponenti. Aggiungere $\frac{1}{4}$ all'esponente moltiplica la potenza per $16^{1/4} = 2$.
:::

Questa è l'idea principale del capitolo. Passi uguali nell'esponente danno fattori uguali nel valore. Il Capitolo 4 costruisce le funzioni esponenziali su questa idea.

## Radici di un numero maggiore di 1

::: proposition prop:rtx-roots-to-one (Le radici di un numero maggiore di 1)
Sia $a > 1$ e sia $n \ge 1$ un numero intero. Allora $a^{1/(n+1)} < a^{1/n}$, e tutte queste radici sono maggiori di 1. (Per $n = 1$ leggiamo $a^{1/1}$ come $a$.)
:::

::: proof
Sia $x = a^{1/n}$ e $y = a^{1/(n+1)}$. Allora $x > 1$: altrimenti $0 < x \le 1$, e allora $a = x^n \le 1$ per la @prop:rtx-power-order, il che è falso. Allo stesso modo $y > 1$. Supponiamo che $y \ge x$. Allora $y^{n+1} \ge x^{n+1}$ per la @prop:rtx-power-order, e $x^{n+1} = x \cdot x^n > x^n$ perché $x > 1$. Quindi $a = y^{n+1} > x^n = a$, il che è impossibile. Quindi $y < x$.
:::

Quindi $2 > \sqrt{2} > \sqrt[3]{2} > \sqrt[4]{2} > \ldots > 1$. La @fig:rtx-roots-of-two mostra le prime dodici radici di 2. Si avvicinano sempre più a 1. Per esempio, $2^{1/12} \approx 1.0595$ e $2^{1/100} \approx 1.0070$.

::: figure fig:rtx-roots-of-two {fig=s18-rtx-roots-of-two width=0.8}
Le radici $2^{1/n}$ per $n = 1, 2, \ldots, 12$. Ciascuna è più piccola della precedente, e tutte sono maggiori di 1.
:::

## Dodici passi uguali in musica

La radice $2^{1/12}$ si trova su ogni pianoforte. Quando una corda vibra a velocità doppia, la sua nota suona un'ottava più acuta. Un pianoforte divide ogni ottava in 12 passi, i semitoni, e nell'accordatura usuale ogni passo moltiplica la frequenza per lo stesso fattore $f$. Dodici passi formano un'ottava, quindi $f^{12} = 2$ e $f = 2^{1/12} \approx 1.0595$.

::: example ex:rtx-piano
Il La sopra il Do centrale di un pianoforte ha frequenza 440 hertz. Trova le frequenze del La un'ottava più in alto e della nota 7 passi sopra il primo La.

Un'ottava più in alto, la frequenza è $440 \cdot 2 = 880$ hertz. Sette semitoni la moltiplicano per $\left(2^{1/12}\right)^7 = 2^{7/12} \approx 1.4983$. Quindi la nota ha circa $440 \cdot 1.4983 \approx 659.3$ hertz. Il fattore è vicino a $\frac{3}{2}$, e due note con questo rapporto suonano bene insieme.
:::

La @fig:rtx-semitones mostra i dodici passi di un'ottava. Le frequenze crescono per fattori uguali, non per quantità uguali.

::: figure fig:rtx-semitones {fig=s18-rtx-semitones width=0.95}
Le frequenze delle 13 note dal La a 440 hertz al La a 880 hertz. Ciascuna barra è $2^{1/12}$ volte più alta della barra precedente, quindi le barre crescono per fattori uguali. La linea tratteggiata unisce la prima e l'ultima barra. Tutte le barre intermedie stanno sotto questa linea.
:::

::: check chk:rtx-unit-fractions
1. Calcola $49^{1/2}$, $125^{1/3}$, $\left(\frac{16}{81}\right)^{1/4}$ e $0.00001^{1/5}$.
2. Spiega con le proprietà delle potenze perché $10^{1/2}$ deve essere $\sqrt{10}$.
3. Qual è maggiore, $3^{1/3}$ o $3^{1/4}$? Spiega perché.
4. Usa $2^{1/12} \approx 1.0595$ per trovare la frequenza della nota un semitono sopra il La a 440 hertz.
:::
