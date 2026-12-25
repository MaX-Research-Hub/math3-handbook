---
title: "Disegnare un grafico a partire dalle sue parti"
source: content/S24-precalculus/12-ready-for-calculus/01-rfc-sketch.md
source_hash: "c36f85d4"
translator: agent
reviewed_by: ""
---

Un programma di grafica mostra una finestra di una curva, ma non può dirci perché la curva ha quella forma. Uno schizzo fatto a mano mette insieme pochi fatti che sappiamo dimostrare e una tabella. In questa sezione disegniamo $y = x^2 e^{-x}$ e l'ellisse $\frac{x^2}{9} + \frac{y^2}{4} = 1$.

## Un piano per lo schizzo

Per disegnare il grafico di $y = f(x)$, con $f$ costruita a partire dalle dodici funzioni del Capitolo 1, poniti cinque domande.

1. *Dominio.* Dov'è definita $f$? Usa le tre condizioni della @sec:nfo-domain-hunt: nessun denominatore nullo, nessun numero negativo sotto una radice di indice pari, nessun logaritmo di un numero non positivo.
2. *Zeri e segno.* Dove $f(x) = 0$, e dove $f$ è positiva o negativa? Risponde un [[sign-chart|diagramma dei segni]] dei fattori.
3. *Simmetria.* $f$ è pari o dispari? Allora basta metà del lavoro.
4. *Estremi.* Che cosa succede molto a sinistra e molto a destra, e nei punti esclusi dal dominio? La scala di crescita del Capitolo 8 stabilisce quale fattore vince.
5. *Tabella.* Calcola alcuni valori, più fitti dove le prime quattro risposte lasciano dubbi, e unisci i punti con una curva liscia.

Le prime quattro domande danno la cornice del grafico, e la tabella la riempie.

## Il comportamento agli estremi e la scala di crescita

La scala del Capitolo 8 dice che $\frac{n^k}{b^n} \to 0$ per ogni intero $k \ge 1$ e ogni $b > 1$. Per uno schizzo ci serve lo stesso con un numero reale $x$ che cresce. Diciamo che $f(x)$ *tende a $L$ al crescere di $x$* se per ogni tolleranza $\varepsilon > 0$ esiste un numero $X$ tale che $|f(x) - L| < \varepsilon$ per ogni $x > X$. È la definizione della @sec:sql-tends con un reale $x$ al posto dell'indice $n$, e N1 la studia in modo completo.

::: proposition prop:rfc-ends (Le potenze perdono contro $e$ elevato a $x$)
Per ogni numero intero $k \ge 1$, $x^k e^{-x}$ tende a 0 al crescere di $x$.
:::

::: proof
Sia $x \ge 1$ e sia $n$ il numero intero tale che $n \le x < n + 1$. Allora $x^k < (n + 1)^k$ e $e^{-x} \le e^{-n}$, quindi
$$ 0 < x^k e^{-x} < (n + 1)^k e^{-n} = e \cdot \frac{(n + 1)^k}{e^{n+1}}. $$
Per la @prop:sql-ladder con $b = e$, la successione $\frac{m^k}{e^m}$ tende a 0. Quindi, dato $\varepsilon$, esiste un $N$ tale che $e \cdot \frac{m^k}{e^m} < \varepsilon$ per ogni $m \ge N$. Se $x > N$, allora $n + 1 > N$, e quindi $x^k e^{-x} < \varepsilon$.
:::

A sinistra, per $x \le -1$, si ha $x^2 e^{-x} \ge e^{|x|}$, che supera ogni livello, per il @thm:gsq-size.

## Due disuguaglianze dalla tangente di $e$ elevato a $x$

L'analisi trova il punto più alto di una gobba con le pendenze. Qui lo troviamo con una disuguaglianza. In S18, la @fig:enum-above ha mostrato che il grafico di $e^x$ sta sopra la sua retta tangente $y = 1 + x$ nel punto $(0, 1)$, e la @prop:enum-above l'ha dimostrato nei punti $\pm\frac1k$. Ora lo dimostriamo per ogni $x$.

::: lemma lem:rfc-exp-line (Il grafico sopra la sua tangente)
Per ogni numero reale $x$, $e^x \ge 1 + x$, con uguaglianza solo per $x = 0$.
:::

::: proof
Per $x \le -1$, il secondo membro è al massimo 0 e il primo è positivo. Sia $x > -1$. Per ogni intero $n \ge 1$, il numero $r = \frac{x}{n}$ è maggiore di $-1$, quindi la disuguaglianza di Bernoulli (@prop:dbl-bernoulli) dà
$$ \left(1 + \frac{x}{n}\right)^n \ge 1 + n \cdot \frac{x}{n} = 1 + x. $$
Al crescere di $n$, il primo membro tende a $e^x$, l'interesse composto continuo della @def:enum-continuous con tasso $x$. S18 l'ha dimostrato per $x > 0$, e N1 lo dimostra per ogni $x$. Se tutti i numeri di una successione sono almeno $1 + x$, anche il loro limite è almeno $1 + x$, quindi $e^x \ge 1 + x$. Per $x \ne 0$ con $x > -2$, applichiamo il risultato a $\frac{x}{2}$, dove entrambi i membri sono positivi, ed eleviamo al quadrato: $e^x \ge \left(1 + \frac{x}{2}\right)^2 = 1 + x + \frac{x^2}{4} > 1 + x$. Per $x \le -2$ la disuguaglianza è stretta per quanto detto all'inizio.
:::

::: lemma lem:rfc-log-bounds (Stime per il logaritmo)
Per ogni $x > -1$,
$$ \frac{x}{1 + x} \le \ln(1 + x) \le x, $$
con uguaglianza solo per $x = 0$.
:::

::: proof
Poniamo $y = \ln(1 + x)$, quindi $e^y = 1 + x$. Il @lem:rfc-exp-line dà $1 + x \ge 1 + y$, che è la disuguaglianza di destra. Con $-y$ al posto di $x$ lo stesso lemma dà $\frac{1}{1 + x} = e^{-y} \ge 1 - y$, quindi $y \ge 1 - \frac{1}{1 + x} = \frac{x}{1 + x}$. In entrambi i passi l'uguaglianza richiede $y = 0$, cioè $x = 0$.
:::

## Il grafico di x al quadrato per e alla meno x

::: example ex:rfc-milestone (Il grafico da saper fare)
Disegna $f(x) = x^2 e^{-x}$.

*Dominio.* Tutta la retta reale.

*Zeri e segno.* Poiché $e^{-x} > 0$, $f(0) = 0$ e $f(x) > 0$ per ogni $x \ne 0$. Il grafico tocca l'asse $x$ nell'origine e altrove sta sopra l'asse.

*Simmetria.* $f(-1) = e$ e $f(1) = \frac1e$, quindi $f$ non è né pari né dispari.

*Estremi.* Per la @prop:rfc-ends, l'asse $x$ è un asintoto orizzontale a destra. A sinistra $f(x)$ supera ogni livello.

*Tabella.* A destra il grafico parte da 0, sale e poi torna giù verso 0, quindi ha un punto più alto. La tabella lo trova vicino a $x = 2$.

| $x$ | $-1$ | $-0.5$ | 0 | 0.5 | 1 | 1.5 | 2 | 2.5 | 3 | 4 | 6 | 8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $f(x)$ | 2.718 | 0.412 | 0 | 0.152 | 0.368 | 0.502 | 0.541 | 0.513 | 0.448 | 0.293 | 0.089 | 0.021 |

La @fig:rfc-pieces mostra la cornice e lo schizzo finito.
:::

::: figure fig:rfc-pieces {fig=s24-rfc-pieces width=1}
(a) La cornice dello schizzo di $y = x^2 e^{-x}$: uno zero nell'origine, nessun punto sotto l'asse, una salita ripida a sinistra e una lenta discesa verso l'asse a destra. (b) La tabella dei valori, unita da una curva liscia, con il punto più alto a destra in $(2, 0.541)$.
:::

La tabella fa pensare a una gobba con la cima in $x = 2$, ma una tabella non può escludere un punto più alto in $x = 1.97$. I due lemmi risolvono la questione.

::: proposition prop:rfc-hump (Giù, su, giù)
La funzione $f(x) = x^2 e^{-x}$ decresce per $x \le 0$, cresce per $0 \le x \le 2$ e decresce per $x \ge 2$. Quindi per $x \ge 0$ il suo valore massimo è $f(2) = \frac{4}{e^2} = 0.541\ldots$
:::

::: proof
Per $s < t \le 0$, si ha sia $t^2 < s^2$ sia $e^{-t} < e^{-s}$, quindi $f(t) < f(s)$.

Ora sia $0 < s < t$, e confrontiamo $f(t)$ con $f(s)$ tramite
$$ \ln\frac{f(t)}{f(s)} = 2\ln\frac{t}{s} - (t - s). $$
Poniamo $u = \frac{t - s}{s} > 0$, così che $\frac{t}{s} = 1 + u$ e $\frac{u}{1 + u} = \frac{t - s}{t}$. Per il @lem:rfc-log-bounds, con disuguaglianze strette poiché $u \ne 0$,
$$ \frac{t - s}{t} < \ln\frac{t}{s} < \frac{t - s}{s}. $$
Se $t \le 2$, la disuguaglianza di sinistra dà $2\ln\frac{t}{s} > \frac{2}{t}(t - s) \ge t - s$, quindi $f(t) > f(s)$. Se $s \ge 2$, la disuguaglianza di destra dà $2\ln\frac{t}{s} < \frac{2}{s}(t - s) \le t - s$, quindi $f(t) < f(s)$. Il caso $s = 0$ vale perché $f(0) = 0 < f(t)$.
:::

Quindi il grafico scende dall'alto a sinistra, tocca l'asse nel suo punto più basso $(0, 0)$, sale fino a $(2, 0.541)$ e ridiscende verso l'asse. N1 trova questi punti con le pendenze: in cima a una gobba liscia la pendenza è 0.

## L'ellisse

L'ellisse del Capitolo 4 non è il grafico di una funzione, ma le stesse domande funzionano.

::: example ex:rfc-ellipse (L'ellisse dalle sue parti)
Disegna $\frac{x^2}{9} + \frac{y^2}{4} = 1$.

*Dove può stare la curva.* Poiché $\frac{y^2}{4} \ge 0$, ogni punto soddisfa $\frac{x^2}{9} \le 1$, quindi $|x| \le 3$. Allo stesso modo $|y| \le 2$.

*Zeri.* $y = 0$ dà $x = \pm 3$, e $x = 0$ dà $y = \pm 2$: i quattro vertici.

*Simmetria.* L'equazione non cambia quando $x$ è sostituito da $-x$, o $y$ da $-y$. Quindi basta il quarto di piano con $x \ge 0$, $y \ge 0$.

*Tabella.* In quel quarto, $y = \frac23\sqrt{9 - x^2}$:

| $x$ | 0 | 1 | 2 | 2.5 | 3 |
|---|---|---|---|---|---|
| $y$ | 2 | 1.886 | 1.491 | 1.106 | 0 |

I valori diminuiscono piano all'inizio e in fretta vicino a $x = 3$, dove la curva diventa verticale. I fuochi sono in $(\pm c, 0)$ con $c^2 = 9 - 4 = 5$, quindi $c = \sqrt5 = 2.236$. La @fig:rfc-ellipse mostra il risultato.
:::

::: figure fig:rfc-ellipse {fig=s24-rfc-ellipse width=0.65}
L'ellisse $\frac{x^2}{9} + \frac{y^2}{4} = 1$ nella sua cornice. I punti scuri vengono dalla tabella, i punti chiari sono i loro simmetrici rispetto agli assi, e le croci segnano i fuochi $(\pm\sqrt5, 0)$.
:::

::: pitfall pit:rfc-window (Una finestra o una tabella possono nascondere la forma)
In una finestra con $-10 \le x, y \le 10$, il grafico di $x^2 e^{-x}$ è un muro vicino all'asse $y$ e una linea piatta a destra: la gobba è troppo bassa per vederla. Anche una tabella con i soli valori interi può ingannare: $\sin(\pi x)$ vale 0 a ogni intero, ma vale 1 in $x = \frac12$. Trova prima la cornice, poi scegli la finestra e la tabella adatte.
:::

::: check chk:rfc-sketch
1. Trova il dominio, gli zeri e il segno di $f(x) = x e^{-x}$, e di' che cosa succede a entrambi gli estremi.
2. $g(x) = x^2 e^{-x^2}$ è pari, dispari o nessuna delle due? Che cosa fa risparmiare questo in uno schizzo?
3. Qual è maggiore per $x = 30$: $x^5$ o $e^x$? Quale vince al crescere di $x$?
4. Disegna $\frac{x^2}{16} + y^2 = 1$: trova la sua cornice, i suoi vertici e i suoi fuochi.
:::
