---
title: "La disuguaglianza tra le medie"
source: content/S24-precalculus/03-inequalities-and-means/04-ieq-am-gm.md
source_hash: "ddea8c2b"
translator: agent
reviewed_by: ""
---

Due numeri hanno due medie naturali. La media $\frac{a + b}{2}$, detta anche media aritmetica, è il numero che dà la stessa somma quando sostituisce entrambi: $\frac{a + b}{2} + \frac{a + b}{2} = a + b$. La [[geometric-mean|media geometrica]] $\sqrt{ab}$ dà lo stesso prodotto: $\sqrt{ab} \cdot \sqrt{ab} = ab$. Per 4 e 9 la media è 6.5 e la media geometrica è 6. S15 ha dimostrato con la @prop:mm-mean che la media aritmetica non è mai la più piccola delle due. Questa sezione dà a questo fatto un nome, due figure e una versione per più numeri.

## Due numeri

::: theorem thm:ieq-mean (La disuguaglianza tra le medie per due numeri)
Sia $a \ge 0$ e $b \ge 0$. Allora
$$ \sqrt{ab} \le \frac{a + b}{2}, $$
e l'uguaglianza vale esattamente quando $a = b$.
:::

::: proof
La differenza tra i due membri è un quadrato:
$$ \frac{a + b}{2} - \sqrt{ab} = \frac{a - 2\sqrt{a}\sqrt{b} + b}{2} = \frac{\left(\sqrt{a} - \sqrt{b}\right)^2}{2} \ge 0. $$
È 0 esattamente quando $\sqrt{a} = \sqrt{b}$, cioè quando $a = b$.
:::

Chiamiamo questa la **disuguaglianza tra le medie**. Molti libri la chiamano disuguaglianza AM-GM, per media aritmetica e media geometrica. Due altre forme sono spesso più comode. Moltiplica per 2: $a + b \ge 2\sqrt{ab}$. Oppure eleva al quadrato entrambi i membri e moltiplica per 4: $(a + b)^2 \ge 4ab$, che vale per tutti i reali $a$ e $b$, poiché $(a + b)^2 - 4ab = (a - b)^2$.

## Due figure

I Greci videro la disuguaglianza tra le medie in una circonferenza. Disegna un segmento $AB$ di lunghezza $a + b$ e segna su di esso il punto $P$ con $AP = a$ e $PB = b$. Disegna la semicirconferenza di diametro $AB$ e la perpendicolare ad $AB$ in $P$, che incontra la semicirconferenza in $C$. La @fig:ieq-semicircle mostra la costruzione.

::: figure fig:ieq-semicircle {fig=s24-ieq-semicircle width=0.8}
Una semicirconferenza con diametro $AB$ di lunghezza $a + b$, qui con $a = 4$ e $b = 1$. La perpendicolare in $P$ ha altezza $PC = \sqrt{ab} = 2$, e il raggio ha lunghezza $\frac{a + b}{2} = 2.5$. Una semicorda non è mai più lunga del raggio.
:::

::: proposition prop:ieq-semicircle (L'altezza nella semicirconferenza)
Nella semicirconferenza della @fig:ieq-semicircle, l'altezza $PC$ è $\sqrt{ab}$.
:::

::: proof
L'angolo $ACB$ è un angolo retto, perché è un angolo alla circonferenza che insiste su un diametro. Nel triangolo rettangolo $ACB$ il segmento $CP$ è l'altezza relativa all'ipotenusa, quindi i triangoli $APC$ e $CPB$ sono simili. Entrambi hanno un angolo retto in $P$, e l'angolo $PAC$ è uguale all'angolo $PCB$, poiché ciascuno vale $90^\circ$ meno l'angolo $PCA$. Quindi $\frac{AP}{PC} = \frac{PC}{PB}$, cioè $PC^2 = ab$.
:::

Il raggio della semicirconferenza è $\frac{a + b}{2}$. L'altezza $PC$ è una semicorda, quindi è al massimo uguale al raggio, ed è uguale al raggio solo quando $P$ è il centro, cioè quando $a = b$. Questa è la disuguaglianza tra le medie, letta su una circonferenza.

Una seconda figura usa le aree. Disponi quattro rettangoli di lati $a$ e $b$ attorno a un quadrato, come nella @fig:ieq-four-rectangles. Formano un quadrato di lato $a + b$ e lasciano un buco di lato $a - b$ (per $a \ge b$). Quindi
$$ (a + b)^2 = 4ab + (a - b)^2 \ge 4ab, $$
con uguaglianza esattamente quando il buco sparisce, cioè quando $a = b$.

::: figure fig:ieq-four-rectangles {fig=s24-ieq-four-rectangles width=0.45}
Quattro rettangoli $a$ per $b$ attorno a un buco quadrato di lato $a - b$, dentro un quadrato di lato $a + b$. Le aree danno $(a + b)^2 = 4ab + (a - b)^2$.
:::

## Tre e quattro numeri

La media aritmetica e la media geometrica di $n$ numeri sono
$$ \frac{a_1 + a_2 + \cdots + a_n}{n} \qquad \text{e} \qquad \sqrt[n]{a_1 a_2 \cdots a_n}. $$
La disuguaglianza tra le medie vale per qualsiasi numero di termini. La dimostriamo per quattro numeri e poi per tre. Il trucco per tre, dovuto a Cauchy, funziona per ogni $n$.

::: proposition prop:ieq-mean-four (Quattro numeri)
Siano $a$, $b$, $c$ e $d$ numeri non negativi. Allora
$$ \sqrt[4]{abcd} \le \frac{a + b + c + d}{4}, $$
con uguaglianza esattamente quando $a = b = c = d$.
:::

::: proof
Usiamo tre volte il @thm:ieq-mean: su $a$ e $b$, su $c$ e $d$, e poi sulle due medie.
$$ \frac{a + b + c + d}{4} = \frac{1}{2}\left(\frac{a + b}{2} + \frac{c + d}{2}\right) \ge \frac{1}{2}\left(\sqrt{ab} + \sqrt{cd}\right) \ge \sqrt{\sqrt{ab}\sqrt{cd}} = \sqrt[4]{abcd}. $$
L'uguaglianza nell'ultimo passo richiede $\sqrt{ab} = \sqrt{cd}$, e l'uguaglianza nel primo passo richiede $a = b$ e $c = d$. Insieme danno $a = b = c = d$.
:::

::: theorem thm:ieq-mean-three (La disuguaglianza tra le medie per tre numeri)
Siano $a$, $b$ e $c$ numeri non negativi. Allora
$$ \sqrt[3]{abc} \le \frac{a + b + c}{3}, $$
con uguaglianza esattamente quando $a = b = c$.
:::

::: proof
Sia $m = \frac{a + b + c}{3}$. Se $m = 0$, allora $a = b = c = 0$, e i due membri sono 0. Sia $m > 0$. Applichiamo la @prop:ieq-mean-four ai quattro numeri $a$, $b$, $c$ e $m$. La loro media è
$$ \frac{a + b + c + m}{4} = \frac{3m + m}{4} = m, $$
quindi $\sqrt[4]{abcm} \le m$. Eleviamo entrambi i membri alla quarta potenza: $abcm \le m^4$. Dividiamo per $m > 0$: $abc \le m^3$, e prendiamo la radice cubica. L'uguaglianza vale esattamente quando $a = b = c = m$, cioè quando $a = b = c$.
:::

Gli stessi due passi dimostrano la disuguaglianza tra le medie per ogni numero $n$ di termini. Il primo passo la dimostra per $n = 2, 4, 8, 16, \ldots$, dividendo ogni volta in due metà. Il secondo la dimostra per i numeri intermedi aggiungendo copie della media, come nella dimostrazione del @thm:ieq-mean-three. L'@exr:ieq-cauchy-five chiede il caso $n = 5$.

::: example ex:ieq-cube (Una scatola e un cubo)
Una scatola ha spigoli $a$, $b$ e $c$ di somma 30 cm. Per il @thm:ieq-mean-three, il volume $abc$ è al massimo $\left(\frac{30}{3}\right)^3 = 1000$ cm$^3$, e solo il cubo di spigolo 10 cm lo raggiunge.
:::

## Una catena di quattro medie

Oltre alla media aritmetica e alla media geometrica, in pratica compaiono altre due medie di numeri positivi $a$ e $b$. La media armonica $\frac{2ab}{a + b}$ è la media giusta per le velocità, come mostra l'esempio seguente. La media quadratica $\sqrt{\frac{a^2 + b^2}{2}}$ è la media per i quadrati.

::: proposition prop:ieq-four-means (Quattro medie)
Per numeri positivi $a$ e $b$,
$$ \frac{2ab}{a + b} \le \sqrt{ab} \le \frac{a + b}{2} \le \sqrt{\frac{a^2 + b^2}{2}}, $$
e ciascuna uguaglianza vale esattamente quando $a = b$.
:::

::: proof
La disuguaglianza centrale è il @thm:ieq-mean. Per quella di sinistra, moltiplichiamo quella centrale per $\frac{2\sqrt{ab}}{a + b} > 0$: $\frac{2ab}{a + b} \le \sqrt{ab}$. Per quella di destra, entrambi i membri sono positivi, quindi per la @prop:ieq-squares confrontiamo i quadrati:
$$ \frac{a^2 + b^2}{2} - \frac{(a + b)^2}{4} = \frac{2a^2 + 2b^2 - a^2 - 2ab - b^2}{4} = \frac{(a - b)^2}{4} \ge 0. $$
Ogni differenza è 0 esattamente quando $a = b$.
:::

::: example ex:ieq-round-trip (La velocità media di un viaggio di andata e ritorno)
Un'auto percorre 120 km fino a una città a 60 km/h e torna a 40 km/h. Il viaggio di andata dura 2 ore, quello di ritorno 3 ore. Quindi 240 km richiedono 5 ore, e la velocità media è 48 km/h, non 50. In generale, per le velocità $u$ e $v$ su un percorso $s$ all'andata e al ritorno, la velocità media è
$$ \frac{2s}{\frac{s}{u} + \frac{s}{v}} = \frac{2uv}{u + v}, $$
cioè la media armonica. Per la @prop:ieq-four-means questa media è minore di $\frac{u + v}{2}$, tranne quando $u = v$. La parte lenta del viaggio dura di più, quindi pesa di più.
:::

::: pitfall pit:ieq-mean-negative (Solo per numeri non negativi)
La disuguaglianza tra le medie richiede numeri non negativi. Per $a = b = -1$ la media geometrica $\sqrt{1} = 1$ è maggiore della media aritmetica $-1$. Allo stesso modo, $x + \frac{1}{x} \ge 2$ vale per $x > 0$, ma non vale per $x = -1$, dove la somma è $-2$. Controlla i segni prima di usare la disuguaglianza.
:::

::: check chk:ieq-am-gm
1. Trova la media aritmetica e la media geometrica di 2 e 18, e di 3, 9 e 27.
2. Dimostra che $a^2 + b^2 \ge 2ab$ per tutti i reali $a$ e $b$.
3. Una ciclista sale una collina a 10 km/h e scende sulla stessa strada a 30 km/h. Qual è la sua velocità media?
4. Tre numeri non negativi hanno somma 12. Qual è il valore massimo possibile del loro prodotto?
:::
