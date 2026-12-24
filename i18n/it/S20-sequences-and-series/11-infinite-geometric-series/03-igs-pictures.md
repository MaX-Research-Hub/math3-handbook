---
title: "Gare e aree"
source: content/S20-sequences-and-series/11-infinite-geometric-series/03-igs-pictures.md
source_hash: "65df388b"
translator: agent
reviewed_by: ""
---

Una serie geometrica infinita può descrivere una gara o un'area. In questa sezione prima vengono le figure, e poi la serie le spiega.

## Achille e la tartaruga

Il Capitolo 10 ha raccontato la storia di Achille e la tartaruga di Zenone nella @sec:inf-zeno [@huggett2024]. Nell'@ex:inf-achilles gli inseguimenti richiedevano $1 + 0.1 + 0.01 + \dots$ secondi. Il @thm:igs-sum dà subito questo tempo: $\frac{1}{1 - 0.1} = \frac{10}{9}$ s. Gli stessi passi funzionano per ogni gara di questo tipo.

::: example ex:igs-race (Ogni gara di Achille)
Achille corre $v$ m ogni secondo, la tartaruga $w$ m ogni secondo con $0 < w < v$, e la tartaruga parte $d$ m avanti. Il primo inseguimento richiede $\frac{d}{v}$ s. In quel tempo la tartaruga percorre $\frac{dw}{v}$ m, quindi il secondo inseguimento richiede $\frac{d}{v} \cdot \frac{w}{v}$ s. Ogni inseguimento richiede $\frac{w}{v}$ del tempo del precedente. Quindi i tempi formano una serie geometrica con $a = \frac{d}{v}$ e $r = \frac{w}{v} < 1$, e il tempo totale è
$$ \frac{d/v}{1 - w/v} = \frac{d}{v - w} \text{ s}. $$
È il vantaggio iniziale diviso per la differenza delle velocità. L'algebra dà la stessa risposta: $vt = d + wt$ quando $t = \frac{d}{v - w}$. Per $v = 10$, $w = 1$ e $d = 10$ il tempo è $\frac{10}{9}$ s, come nell'@ex:inf-achilles.
:::

L'elenco infinito degli inseguimenti richiede un tempo finito, perché i tempi formano una serie geometrica con ragione minore di 1.

## Aree che si sommano

::: example ex:igs-triangle (Un terzo di un triangolo)
Dividi un triangolo in quattro triangoli uguali unendo i punti medi dei suoi lati. Colora di scuro quello in basso a sinistra, di grigio quello centrale e lascia bianco quello in basso a destra. Dividi di nuovo quello in alto nello stesso modo, e continua all'infinito (@fig:igs-triangle). Le parti scure hanno somma $\frac14 + \frac{1}{16} + \frac{1}{64} + \dots = \frac{1/4}{3/4} = \frac13$. La figura lo mostra senza la formula. A ogni passo i triangoli scuri, grigi e bianchi sono uguali. I triangoli in alto si riducono a un punto, quindi le parti scura, grigia e bianca sono uguali, e ciascuna è un terzo del totale.
:::

::: figure fig:igs-triangle {fig=s20-igs-triangle width=0.55}
Un triangolo diviso in quattro parti a ogni passo. A ogni passo un triangolino è scuro, uno è grigio, uno è bianco, e quello in alto viene diviso di nuovo. Le parti scure sono $\frac14 + \frac1{16} + \frac1{64} + \dots$ del totale.
:::

## L'area di una parabola

Archimede trovò l'area compresa tra una parabola e una corda. Nella *Quadratura della parabola* riempie l'area con triangoli (@fig:igs-parabola). Noi facciamo lo stesso per la parabola $y = x^2$.

::: figure fig:igs-parabola {fig=s20-igs-parabola width=0.9}
La parabola $y = x^2$ e la corda da $x = -1$ a $x = 1$. (a) Il primo triangolo ha il terzo vertice in $x = 0$, sotto il punto medio della corda. (b) Due nuovi triangoli riempiono i due pezzi che restano, ciascuno con il terzo vertice sotto il punto medio della propria corda. Le loro aree sono $1$ e $\frac18 + \frac18 = \frac14$.
:::

::: theorem thm:igs-parabola (Il segmento di una parabola)
Sia $p < q$, e sia $T$ il triangolo con vertici su $y = x^2$ in $x = p$, $x = \frac{p + q}{2}$ e $x = q$. Allora $T$ ha area $\frac{(q - p)^3}{8}$, e la regione compresa tra la corda da $(p, p^2)$ a $(q, q^2)$ e la parabola ha area $\frac43$ dell'area di $T$, cioè $\frac{(q - p)^3}{6}$.
:::

::: proof
Poniamo $w = q - p$ e $c = \frac{p + q}{2}$. La corda è la retta $y = (p + q)x - pq$, e la corda meno la parabola è $(x - p)(q - x)$. In $x = c$ vale $\frac{w^2}{4}$. Questo segmento verticale divide $T$ in due triangoli, le cui basi hanno somma $w$, quindi $T$ ha area $\frac12 \cdot \frac{w^2}{4} \cdot w = \frac{w^3}{8}$.

La regione è compresa tra la corda e la retta $y = 2cx - c^2$, che è parallela alla corda e tocca la parabola in $x = c$, perché $x^2 - (2cx - c^2) = (x - c)^2 \ge 0$. Quindi la regione è contenuta in un parallelogramma con lati verticali in $p$ e $q$, di area $w \cdot \frac{w^2}{4} = \frac{w^3}{4}$. È il doppio dell'area di $T$.

Ora riempiamo la regione un passo alla volta. Il passo 1 mette $T$. Il passo 2 mette un triangolo dello stesso tipo in ciascuno dei due pezzi rimasti, con larghezza $\frac{w}{2}$. Quindi ciascuno ha $\frac18$ dell'area di $T$, e i due insieme ne hanno $\frac14$. Ogni passo successivo fa lo stesso. Dopo $n$ passi i triangoli hanno area
$$ P_n = T\left(1 + \frac14 + \dots + \frac{1}{4^{n-1}}\right) = \frac43\,T\left(1 - \frac{1}{4^n}\right), $$
dove $T$ indica anche l'area di $T$. Restano $2^n$ pezzi, ciascuno di larghezza $\frac{w}{2^n}$, e per il parallelogramma ciascuno ha area minore o uguale a $\frac{1}{4}\left(\frac{w}{2^n}\right)^3$. Quindi la regione ha area $U$ con $P_n \le U \le P_n + \frac{2T}{4^n}$. I due estremi differiscono da $\frac43 T$ di $\frac{4T}{3 \cdot 4^n}$ o meno, e quindi anche $U$. Questo è vero per ogni $n$, e questi numeri diventano più piccoli di ogni numero positivo. Quindi $U = \frac43 T = \frac{w^3}{6}$.
:::

Nella @fig:igs-parabola la corda va da $x = -1$ a $x = 1$, quindi $T$ ha area 1 e la regione ha area $\frac43$. Archimede non sommò una serie infinita. La sua Proposizione 23 è un'identità finita: se le aree $A, B, C, \dots, Z$ sono ciascuna quattro volte la successiva, allora $A + B + C + \dots + Z + \frac13 Z = \frac43 A$. La sua Proposizione 24 mostra poi che l'area non può essere né maggiore né minore di $\frac43 A$, con due dimostrazioni per assurdo [@heath1897, pp. 249-252]. Il termine $\frac13 Z$ è lo scarto $\frac{ar^n}{1 - r}$ della @sec:igs-formula, per $r = \frac14$.

## Una curva di lunghezza infinita

::: example ex:igs-koch (Il fiocco di neve di Koch)
Parti da un triangolo equilatero di lato $s$ e area $A_0$. A ogni passo, dividi ogni lato in tre parti uguali e costruisci un triangolo equilatero verso l'esterno sulla parte centrale (@fig:igs-koch). Ogni lato diventa quattro lati, ciascuno lungo un terzo. Dopo $n$ passi ci sono $3 \cdot 4^n$ lati di lunghezza $\frac{s}{3^n}$, quindi il perimetro è $3s\left(\frac43\right)^n$. Per il @thm:gsq-size cresce oltre ogni limite.

Il passo $n$ aggiunge $3 \cdot 4^{n-1}$ triangolini, ciascuno di lato $\frac{s}{3^n}$ e quindi di area $\frac{A_0}{9^n}$. La nuova area del passo $n$ è $\frac{3 \cdot 4^{n-1}}{9^n} A_0 = \frac{A_0}{3}\left(\frac49\right)^{n-1}$. Tutti i passi aggiungono
$$ \frac{A_0}{3}\left(1 + \frac49 + \frac{16}{81} + \dots\right) = \frac{A_0}{3} \cdot \frac{9}{5} = \frac35 A_0. $$
Quindi il fiocco di neve ha area $\frac85 A_0$, ma il suo bordo non ha lunghezza finita.
:::

::: figure fig:igs-koch {fig=s20-igs-koch width=1}
Le prime quattro forme del fiocco di neve: il triangolo e le forme dopo uno, due e tre passi. I perimetri sono $3s$, $4s$, $\frac{16}{3}s$ e $\frac{64}{9}s$, e le aree sono $A_0$, $\frac43 A_0$, $\frac{40}{27}A_0$ e $\frac{376}{243}A_0$.
:::

::: check chk:igs-pictures
1. Nell'@ex:igs-race, poni $v = 10$, $w = 1$ e $d = 120$. Scrivi le distanze dei primi tre inseguimenti. Dove e quando Achille raggiunge la tartaruga?
2. Nel @thm:igs-parabola, trova l'area compresa tra $y = x^2$ e la corda da $x = 1$ a $x = 4$.
3. Verifica l'area $\frac{40}{27}A_0$ del fiocco di neve dopo due passi.
:::
