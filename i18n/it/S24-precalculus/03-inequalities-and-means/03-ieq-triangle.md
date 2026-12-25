---
title: "La disuguaglianza triangolare"
source: content/S24-precalculus/03-inequalities-and-means/03-ieq-triangle.md
source_hash: "71909704"
translator: agent
reviewed_by: ""
---

Fai 3 passi verso destra sulla retta dei numeri, poi altri 2. Ti trovi a 5 passi dal punto di partenza. Ora fai 3 passi verso destra e poi 5 verso sinistra. Hai fatto 8 passi, ma ti trovi a soli 2 passi dall'inizio. La distanza dal punto di partenza è al massimo pari al numero di passi fatti, ed è minore quando i passi vanno in direzioni opposte.

## La disuguaglianza

La @fig:ieq-triangle-steps rappresenta i due percorsi. Un passo $a$ seguito da un passo $b$ porta in $a + b$, quindi la distanza dal punto di partenza è $|a + b|$, mentre la lunghezza del percorso è $|a| + |b|$.

::: figure fig:ieq-triangle-steps {fig=s24-ieq-triangle-steps width=0.9}
Due percorsi con un passo $a$ seguito da un passo $b$. In alto: $a = 3$ e $b = 2$ vanno nella stessa direzione, e il percorso termina in $a + b = 5$, quindi $|a + b| = 5 = |a| + |b|$. In basso: $a = 3$ e $b = -5$ vanno in direzioni opposte, il secondo passo torna indietro, e il percorso termina in $-2$, quindi $|a + b| = 2 < |a| + |b| = 8$.
:::

::: theorem thm:ieq-triangle (La disuguaglianza triangolare per i valori assoluti)
Per tutti i numeri reali $a$ e $b$,
$$ |a + b| \le |a| + |b|. $$
L'uguaglianza vale esattamente quando $ab \ge 0$, cioè quando $a$ e $b$ non hanno segni opposti.
:::

::: proof
Per ogni numero $u$ si ha $-|u| \le u \le |u|$, poiché $|u|$ è $u$ oppure $-u$ e non è negativo. Quindi
$$ -|a| \le a \le |a|, \qquad -|b| \le b \le |b|. $$
Sommando le due catene (la terza regola della @prop:ieq-rules) si ottiene
$$ -\left(|a| + |b|\right) \le a + b \le |a| + |b|. $$
Per la @prop:ieq-abs-interval con $\le$ e $r = |a| + |b|$, ciò significa $|a + b| \le |a| + |b|$. (Se $|a| + |b| = 0$, allora $a = b = 0$ e i due membri sono 0.)

Per l'uguaglianza: nessuno dei due membri è negativo, quindi per la @prop:ieq-squares possiamo confrontare i loro quadrati:
$$ |a + b|^2 = a^2 + 2ab + b^2, \qquad \left(|a| + |b|\right)^2 = a^2 + 2|ab| + b^2. $$
Questi sono uguali esattamente quando $ab = |ab|$, cioè quando $ab \ge 0$.
:::

Questa è la **disuguaglianza triangolare per i valori assoluti**. Il nome deriva dalla geometria piana. S12 ha mostrato che ogni lato di un triangolo è più corto della somma degli altri due, la [[triangle-inequality|disuguaglianza triangolare]] per i lati, e la @sec:modulus di S23 ha mostrato lo stesso per i numeri complessi, $|z + w| \le |z| + |w|$. Sulla retta dei numeri il triangolo è appiattito: i suoi tre vertici sono 0, $a$ e $a + b$.

La disuguaglianza si estende a un numero maggiore di termini. Per tre numeri, $|a + b + c| \le |a + b| + |c| \le |a| + |b| + |c|$, applicando il teorema due volte, e nello stesso modo per un numero qualsiasi di termini.

## Due conseguenze

::: corollary cor:ieq-distances (Distanze passando per un terzo punto)
Per tutti i numeri reali $x$, $y$ e $z$,
$$ |x - z| \le |x - y| + |y - z|. $$
:::

::: proof
Applichiamo il @thm:ieq-triangle a $a = x - y$ e $b = y - z$, la cui somma è $x - z$.
:::

A parole: la distanza da $x$ a $z$ è al massimo pari alla distanza da $x$ a $y$ più la distanza da $y$ a $z$. Passare per $y$ non accorcia mai la strada.

::: corollary cor:ieq-reverse (La disuguaglianza triangolare inversa)
Per tutti i numeri reali $a$ e $b$,
$$ \big| |a| - |b| \big| \le |a - b|. $$
:::

::: proof
Scriviamo $a = (a - b) + b$. Per il @thm:ieq-triangle, $|a| \le |a - b| + |b|$, quindi $|a| - |b| \le |a - b|$. Scambiando $a$ e $b$ si ottiene $|b| - |a| \le |b - a| = |a - b|$. Quindi il numero $|a| - |b|$ e il suo opposto sono entrambi al massimo $|a - b|$, ed è questo l'enunciato.
:::

La forma inversa dà una limitazione inferiore. Se $|x| \le 1$, allora $|x^2 - 4| \ge 4 - |x|^2 \ge 4 - 1 = 3$. Una limitazione inferiore per il denominatore di una frazione ne dà una superiore per la frazione: per $|x| \le 1$,
$$ \left|\frac{1}{x^2 - 4}\right| \le \frac{1}{3}. $$

::: pitfall pit:ieq-minus (Il segno sbagliato)
Viene la tentazione di scrivere $|a - b| \le |a| - |b|$. Questo è falso: per $a = 1$ e $b = -1$ il primo membro è 2 e il secondo è 0. La limitazione superiore corretta è $|a - b| \le |a| + |b|$, dal @thm:ieq-triangle con $-b$ al posto di $b$. Un segno meno dentro le barre diventa un segno più fuori.
:::

## Quanto vicino è abbastanza vicino?

Supponiamo che $x$ sia vicino a 2. Quanto è vicino $x^2$ a 4? Questa domanda è il primo passo verso i limiti del Capitolo 8 e di N1.

::: example ex:ieq-bound-square (Una stima vicino a un punto)
Sia $|x - 2| < 0.1$. Fattorizza la differenza: $|x^2 - 4| = |x - 2|\,|x + 2|$. Il primo fattore è minore di 0.1. Per il secondo, scrivi $x + 2 = (x - 2) + 4$ e usa la disuguaglianza triangolare:
$$ |x + 2| \le |x - 2| + 4 < 0.1 + 4 = 4.1. $$
Quindi $|x^2 - 4| < 0.1 \cdot 4.1 = 0.41$. Quando $x$ dista da 2 meno di 0.1, il quadrato $x^2$ dista da 4 meno di 0.41.
:::

La @fig:ieq-window mostra questo come una finestra sul grafico. La stima è vicina alla realtà: per $x = 2.1$ il quadrato è $4.41$. Gli stessi passi funzionano per ogni distanza. Se $|x - 2| < d$ con $d \le 1$, allora $|x + 2| < 5$, e $|x^2 - 4| < 5d$. Perché $x^2$ disti da 4 meno di 0.001, basta che $x$ disti da 2 meno di 0.0002.

::: figure fig:ieq-window {fig=s24-ieq-window width=0.9}
A sinistra: il grafico di $y = x^2$, con una piccola finestra attorno al punto $(2, 4)$. A destra: la finestra ingrandita. Per $1.9 < x < 2.1$, i valori di $x^2$ sono compresi tra 3.61 e 4.41, dentro la fascia da 3.59 a 4.41 data dalla stima $|x^2 - 4| < 0.41$.
:::

::: example ex:ieq-bound-poly (Una stima su un intervallo)
Quanto grande può essere $|x^3 - 2x + 1|$ per $-2 \le x \le 2$? Per la disuguaglianza triangolare con tre termini,
$$ |x^3 - 2x + 1| \le |x|^3 + 2|x| + 1 \le 8 + 4 + 1 = 13. $$
La stima si ottiene in fretta, ma può superare il vero valore massimo. Qui il valore in $x = 2$ è 5 e il valore in $x = -2$ è $-3$. Una stima non deve essere la migliore possibile per essere utile.
:::

::: check chk:ieq-triangle
1. Trova numeri $a$ e $b$ con $|a + b| < |a| + |b|$, e numeri con $|a + b| = |a| + |b|$.
2. Sia $|x - 3| < 0.01$. Dimostra che $|x^2 - 9| < 0.0601$.
3. Dimostra che $|x| \le 2$ implica $|x^2 + x - 1| \le 7$.
4. Usa il @cor:ieq-reverse per dimostrare che $|x - 5| < 1$ implica $|x| > 4$.
:::
