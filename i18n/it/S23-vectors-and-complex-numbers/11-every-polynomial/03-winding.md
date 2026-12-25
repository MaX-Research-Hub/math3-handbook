---
title: Perché è vero
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/03-winding.md
source_hash: "3dd0c346"
translator: agent
reviewed_by: ""
---

Questa sezione spiega perché ogni polinomio ha una radice, con un'idea usata in molti libri moderni: percorri una circonferenza e osserva dove il polinomio manda il tuo percorso. La spiegazione usa due fatti che dimostreremo nei volumi successivi, e diremo dove entrano in gioco.

## Circonferenze e loro immagini

Riprendiamo $p(z) = z^3 - z + 1$. Fai camminare $z$ una volta in senso antiorario lungo la circonferenza $|z| = r$. Il punto $w = p(z)$ si muove allora lungo una curva chiusa in un secondo piano, l'immagine della circonferenza. La @fig:fta-circles mostra tre circonferenze, e la @fig:fta-winding mostra le loro immagini.

::: figure fig:fta-circles {fig=s23-fta-circles width=0.5}
Le circonferenze $|z| = 0.5$, $|z| = 1$ e $|z| = 2$, e le tre radici di $z^3 - z + 1$. La circonferenza piccola non ha radici all'interno, quella media ne ha due, e quella grande ne ha tre.
:::

::: figure fig:fta-winding {fig=s23-fta-winding width=1.0}
Le immagini $p(z)$ delle tre circonferenze della @fig:fta-circles tramite $p(z) = z^3 - z + 1$, ogni pannello con la propria scala. Il punto sulla curva è l'inizio $p(r)$, e la freccia indica il verso. La curva gira attorno a $0$ zero volte in (a), due volte in (b) e tre volte in (c).
:::

Conta quante volte ogni curva gira attorno al punto $0$. L'immagine piccola in (a) resta vicino a $p(0) = 1$ e non gira attorno a $0$. L'immagine grande in (c) gira attorno a $0$ tre volte, come l'immagine di $z^3$. Tra i due casi il numero di giri cambia. Nella @fig:fta-circles la circonferenza $|z| = 1$ ha due radici all'interno, e la curva (b) gira attorno a $0$ due volte.

Il numero di giri attorno a $0$ è il [numero di avvolgimento]{.idx}. Per misurarlo, segui l'argomento di $w = p(z)$ lungo il cammino. Non saltare indietro di $2\pi$ quando l'[[argument|argomento]] supera $\pi$; lascialo crescere o decrescere in modo continuo. Alla fine del cammino $w$ torna al punto di partenza, quindi la variazione totale dell'argomento è un multiplo intero di $2\pi$. Il numero di avvolgimento è
$$ \frac{\text{variazione totale dell'argomento di } p(z)}{2\pi}. $$ {#eq:fta-winding}
È definito solo se la curva non passa per $0$, perché $0$ non ha argomento. Le figure di questa sezione sono fatte così: il computer somma le piccole variazioni dell'argomento tra 720 punti della curva.

Due casi non richiedono il computer. Se $w = z^n$ e $z = r(\cos t + i\sin t)$, allora per la formula di De Moivre $w = r^n(\cos nt + i\sin nt)$. Mentre $t$ va da $0$ a $2\pi$, l'argomento $nt$ di $w$ cresce di $2\pi n$. Quindi $z^n$ gira $n$ volte attorno a $0$, e lo stesso vale per $a_n z^n$ con $a_n \ne 0$. Se invece $w$ resta dentro un disco che non contiene $0$, l'argomento di $w$ non può fare un giro completo, e il numero di avvolgimento è $0$.

## Circonferenze piccole

Sia $p(z) = a_n z^n + \dots + a_1 z + a_0$ di grado $n \ge 1$. Se $a_0 = 0$, allora $p(0) = 0$ e $0$ è una radice. Supponiamo quindi $a_0 \ne 0$.

::: lemma lem:fta-small (Circonferenze piccole)
Sia $a_0 \ne 0$, sia $L = |a_1| + |a_2| + \dots + |a_n|$ e sia $0 < r \le 1$ con $r L < |a_0|$. Sulla circonferenza $|z| = r$ l'immagine $p(z)$ resta dentro il disco di centro $a_0$ e raggio $|a_0|$. Quindi il numero di avvolgimento dell'immagine è $0$.
:::

::: proof
Per $|z| = r \le 1$ si ha $|z^k| = r^k \le r$ per $k \ge 1$. Per la disuguaglianza triangolare dei numeri complessi,
$$ |p(z) - a_0| = |a_n z^n + \dots + a_1 z| \le |a_n|\,r + \dots + |a_1|\,r = rL < |a_0|. $$
Quindi $p(z)$ è dentro il disco. Il punto $0$ dista $|a_0|$ dal centro, quindi non è dentro il disco.
:::

::: lean lem:fta-small
:::

## Circonferenze grandi

Per una circonferenza grande, il termine $a_n z^n$ è più grande di tutti gli altri termini messi insieme.

::: lemma lem:fta-large (Circonferenze grandi)
Sia $M = |a_0| + |a_1| + \dots + |a_{n - 1}|$ e sia $R > 1$ con $R > \frac{M}{|a_n|}$. Allora sulla circonferenza $|z| = R$,
$$ |p(z) - a_n z^n| < |a_n z^n|, $$ {#eq:fta-leash}
e l'immagine $p(z)$ gira $n$ volte attorno a $0$.
:::

::: proof
Per $|z| = R > 1$ e $k \le n - 1$ si ha $|z^k| = R^k \le R^{n - 1}$. Quindi
$$ |p(z) - a_n z^n| \le |a_{n - 1}|\,R^{n - 1} + \dots + |a_0|\,R^{n - 1} = M R^{n - 1} < |a_n|\,R \cdot R^{n - 1} = |a_n z^n|. $$
Per il numero di avvolgimento, poniamo $u = a_n z^n$ e $w = p(z)$, e sia $q = \frac{w}{u}$. Per l'@eq:fta-leash si ha $|q - 1| < 1$, quindi $q$ resta nel disco di centro $1$ e raggio $1$. Questo disco non contiene $0$, quindi il numero di avvolgimento di $q$ è $0$. L'argomento di $w = u\,q$ è l'argomento di $u$ più l'argomento di $q$. Lungo il percorso il primo varia di $2\pi n$ e il secondo di $0$. Quindi $w$ gira $n$ volte attorno a $0$.
:::

::: lean lem:fta-large
:::

La @fig:fta-leash mostra il lemma per $z^3 - z + 1$ e $R = 2$. Immagina una persona che cammina tre volte attorno a un albero, sulla circonferenza di raggio $8$, con un cane al guinzaglio lungo al massimo $3$. Il cane resta nell'anello compreso tra i raggi $5$ e $11$. Non può scavalcare l'albero, quindi anche il cane gira tre volte attorno all'albero.

::: figure fig:fta-leash {fig=s23-fta-leash width=0.5}
Su $|z| = 2$, il punto $z^3$ percorre tre volte la circonferenza tratteggiata di raggio $8$. Il punto $p(z) = z^3 - z + 1$ resta alla distanza $|1 - z| \le 3$ da $z^3$, dentro l'anello colorato, quindi gira anche lui tre volte attorno a $0$.
:::

## Da zero a n

Supponiamo ora che $p$ abbia grado $n \ge 1$ e nessuna radice. Allora nessuna curva immagine passa per $0$, e il numero di avvolgimento $W(r)$ dell'immagine di $|z| = r$ è definito per ogni $r > 0$. Per il @lem:fta-small, $W(r) = 0$ per $r$ piccolo. Per il @lem:fta-large, $W(r) = n \ge 1$ per $r$ grande. Quindi in mezzo, da qualche parte, $W(r)$ cambia.

Ma il numero di avvolgimento non può cambiare finché la curva resta lontana da $0$. Una piccola variazione di $r$ sposta ogni punto della curva di poco. Se ogni punto si sposta di meno della propria distanza da $0$, allora il nuovo punto $w'$ e il vecchio punto $w$ soddisfano $|w' - w| < |w|$. È di nuovo il guinzaglio del @lem:fta-large, con $w$ al posto di $a_n z^n$, quindi le due curve hanno lo stesso numero di avvolgimento. Un numero intero che non può fare salti resta sempre lo stesso. La contraddizione mostra che $p$ ha una radice e dimostra il @thm:fta-fundamental.

La @fig:fta-jump mostra dove cambia il numero di giri per $z^3 - z + 1$. Per $r$ un po' più piccolo di $0.869$ la curva passa a destra di $0$. Per $r = 0.869$ passa per $0$: la circonferenza passa per le due radici che non sono reali. Per $r$ più grande la curva passa a sinistra di $0$, e il numero di avvolgimento è passato da $0$ a $2$.

::: figure fig:fta-jump {fig=s23-fta-jump width=1.0}
L'immagine di $|z| = r$ tramite $z^3 - z + 1$, in una piccola finestra attorno a $0$. (a) Per $r = 0.8$ il punto $0$ è fuori dai lacci della curva. (b) Per $r = 0.869$, il modulo delle due radici non reali, la curva passa per $0$. (c) Per $r = 0.95$ la curva gira due volte attorno a $0$.
:::

::: remark rem:fta-gaps (Che cosa resta ai volumi successivi)
Il ragionamento qui sopra ha due lacune. La prima: serve una scelta continua dell'argomento lungo una curva chiusa che eviti $0$, così che il numero di avvolgimento sia definito. La seconda: «ogni punto si sposta di meno della propria distanza da $0$» richiede che esista una distanza positiva minima dalla curva a $0$, la stessa per tutti i punti. Una funzione continua su una circonferenza con valori positivi ha un minimo positivo, ma per dimostrarlo serve la teoria dei limiti. Il minimo si dimostra in N3, *Analisi reale*; N2, *Analisi in più variabili*, e N5, *Analisi complessa*, definiscono con cura il numero di avvolgimento.
:::

Le figure dicono anche più del teorema. Nella @fig:fta-winding il numero di avvolgimento è il numero di radici interne alla circonferenza: $0$, $2$ e $3$. Questo vale per ogni polinomio e ogni circonferenza che non passa per una radice. È un caso del principio dell'argomento di N5, *Analisi complessa*.

::: check chk:fta-winding
1. Usa il @lem:fta-large per determinare un raggio $R$ tale che l'immagine di $|z| = R$ tramite $z^2 - 3z + 1$ giri due volte attorno a $0$.
2. Qual è il numero di avvolgimento dell'immagine di $|z| = 1$ tramite $p(z) = z^2 + 3$? Usa il @lem:fta-small.
3. L'immagine di $|z| = 2$ tramite un polinomio $p$ gira $4$ volte attorno a $0$, mentre l'immagine di $|z| = 1$ gira una volta. Quante radici di $p$ hanno modulo compreso tra $1$ e $2$?
:::
