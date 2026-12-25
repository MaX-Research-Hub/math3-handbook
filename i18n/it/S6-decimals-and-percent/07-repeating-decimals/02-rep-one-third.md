---
title: Un terzo non finisce
source: content/S6-decimals-and-percent/07-repeating-decimals/02-rep-one-third.md
source_hash: "7deff4e6"
translator: agent
reviewed_by: ""
---

Riguarda la divisione in colonna di Ben nella @fig:rep-opening. Nel primo passo, 1 unità vale 10 decimi, e 10 decimi divisi per 3 danno 3 decimi ciascuno, con 1 decimo di resto. 1 decimo vale 10 centesimi. Divisi per 3, danno 3 centesimi ciascuno, con 1 centesimo di resto. Ogni passo comincia con 10 e finisce con un resto di 1.

## Dividi un quadrato da cento

Una figura mostra la stessa cosa. Taglia un intero in 100 centesimi e dividili in 3 parti. Guarda la @fig:rep-hundred-third.

::: figure fig:rep-hundred-third {fig=s6-rep-hundred-third width=0.4}
Un quadrato da cento diviso tra 3. Ogni parte riceve 33 centesimi: una parte è colorata, una è tratteggiata e una è bianca. Un centesimo, in grigio, avanza.
:::

Ogni parte vale 0.33 più una frazione del centesimo grigio. Se tagliamo il centesimo grigio in 10 millesimi, ogni parte riceve 3 millesimi in più, e 1 millesimo avanza. La parte vale allora 0.333 più una frazione di millesimo. Avanza sempre un pezzetto, quindi la divisione non finisce mai.

::: proposition prop:rep-third (Un terzo non finisce)
Nessun decimale che finisce è uguale a $\frac{1}{3}$.
:::

::: proof (Perché funziona)
Un decimale che finisce è una frazione con denominatore 10, 100, 1000 e così via. Supponi che $\frac{1}{3} = \frac{N}{1000}$ per un numero naturale $N$. Allora $3 \times N = 1000$. Ma $1000 = 999 + 1$, e $999 = 3 \times 333$. Quindi 1000 diviso per 3 lascia un resto di 1, e nessun numero naturale $N$ dà $3 \times N = 1000$. Lo stesso ragionamento vale per 10, 100 e ogni potenza di dieci più grande: ciascuna è un numero formato solo da cifre 9, più 1.
:::

## Ingrandisci sulla linea dei numeri

Dove si trova $\frac{1}{3}$ sulla linea dei numeri? È tra 0.3 e 0.4. Ingrandisci quella parte e tagliala in centesimi. Guarda la @fig:rep-third-zoom.

::: figure fig:rep-third-zoom {fig=s6-rep-third-zoom width=1}
Tre linee dei numeri. Ciascuna linea è l'ingrandimento di un decimo della linea sopra. Su ogni linea, $\frac{1}{3}$ è un terzo del tratto tra due tacche, e mai su una tacca.
:::

Sulla seconda linea, $\frac{1}{3}$ è tra 0.33 e 0.34. Sulla terza linea, è tra 0.333 e 0.334. Ogni ingrandimento aggiunge un'altra cifra 3, e $\frac{1}{3}$ non è mai su una tacca. Quindi scriviamo
$$\frac{1}{3} = 0.333\ldots$$
I tre punti vogliono dire «le cifre vanno avanti allo stesso modo per sempre».

## La barra

Un decimale le cui cifre vanno avanti per sempre, con un blocco di cifre che si ripete sempre, è un **decimale periodico**. Il blocco che si ripete si chiama anche periodo. Per scriverlo in forma breve, ci mettiamo sopra una barra:
$$\frac{1}{3} = 0.\overline{3}, \qquad 0.454545\ldots = 0.\overline{45}, \qquad 0.1666\ldots = 0.1\overline{6}.$$
In $0.\overline{45}$ il blocco è 45. In $0.1\overline{6}$ la cifra 1 compare una volta sola, e poi il 6 si ripete.

::: example ex:rep-two-thirds (Due terzi)
Trova $\frac{2}{3}$ con una divisione in colonna. Scrivi 2 come 2.000. 20 decimi divisi per 3 danno 6 decimi, resto 2 decimi. 20 centesimi divisi per 3 danno 6 centesimi, resto 2 centesimi. Il resto è sempre 2, quindi la cifra è sempre 6. Quindi $\frac{2}{3} = 0.666\ldots = 0.\overline{6}$.
:::

::: pitfall pit:rep-not-three-tenths (0.3 non è un terzo)
Alcuni scrivono $\frac{1}{3} = 0.3$. Ma $0.3 = \frac{3}{10}$, e $3 \times 0.3 = 0.9$, non 1. Nella prima linea della @fig:rep-third-zoom, 0.3 è una tacca a sinistra di $\frac{1}{3}$. Anche 0.33 e 0.333 sono un po' meno di $\frac{1}{3}$. Solo $0.\overline{3}$, con tutte le sue cifre, è uguale a $\frac{1}{3}$.
:::

::: check chk:rep-third
1. Trova $\frac{1}{9}$ con una divisione in colonna. Scrivilo con una barra.
2. Metti in ordine dal più piccolo: $0.34$, $\frac{1}{3}$, $0.3$, $0.333$.
3. Scrivi $0.\overline{8}$ e $0.\overline{27}$ con sei cifre dopo la virgola.
:::
