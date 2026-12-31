---
title: Una sfera girata al rovescio
source: content/G9-differential-topology/11-immersions-h-principle/01-hpri-opening.md
source_hash: "78396fc3"
translator: agent
reviewed_by: ""
---

Una curva chiusa nel piano può essere girata al rovescio, in modo che il suo lato sinistro diventi quello destro? Una sfera nello spazio? Questa sezione spiega che cosa significano queste domande e perché i primi tentativi non funzionano.

## Le regole del gioco

Una curva $c \colon \mathbb{R} \to \mathbb{R}^2$ di periodo $1$ è *regolare* se $c'(s) \neq 0$ per ogni $s$. La facciamo variare attraverso curve regolari $c_t$ che dipendono in modo liscio da $s$ e $t$. La curva può intersecarsi, ma la derivata rispetto a $s$ non è mai $0$. Questa regola esclude un angolo, ed esclude anche un laccio che si stringe a un punto.

Per una superficie la regola è la stessa in una dimensione in più. Facciamo variare la sfera $S^2 \subset \mathbb{R}^3$ attraverso applicazioni lisce $f_t \colon S^2 \to \mathbb{R}^3$. Due fogli possono attraversarsi, ma ogni differenziale $d(f_t)_x$ è iniettivo. In altre parole, ogni $f_t$ è un'[[immersion|immersione]]. Un punto $x$ in cui $d(f_t)_x$ non è iniettivo è una *piega* di $f_t$. In una piega la superficie non ha un piano tangente dato dall'applicazione.

Dipingiamo di rosso il lato esterno di $S^2$. Come si muove la vernice? Sia $(u, v)$ una base positiva di $T_xS^2$, il che significa $\det(x, u, v) > 0$. Per un'immersione $f$ il vettore
$$ \nu_f(x) = \frac{df_x(u) \times df_x(v)}{|df_x(u) \times df_x(v)|} $$ {#eq:hpri-normal}
non dipende dalla scelta della base positiva. È un versore normale della superficie in $f(x)$ e dipende in modo continuo da $f$ e dalle sue derivate prime. Per l'inclusione si ha $\nu(x) = x$. Quindi $\nu_f$ punta verso il lato rosso durante tutto il moto.

Per l'applicazione $f(x) = -x$ si ha $\nu_f(x) = (-u) \times (-v) / |u \times v| = x$. Questo vettore sta nel punto $-x$ e lì punta verso il centro della sfera. Quindi il lato rosso ora è dentro. *Girare la sfera al rovescio* significa passare da $x \mapsto x$ a $x \mapsto -x$ attraverso immersioni.

## Due tentativi

::: example ex:hpri-flat (Spingere le due metà l'una attraverso l'altra)
Prendi la circonferenza unitaria e schiaccia la direzione verticale:
$$ c_t(s) = \bigl( \cos 2\pi s, \ (1 - 2t) \sin 2\pi s \bigr), \qquad 0 \leq t \leq 1 . $$
La curva $c_1$ è la circonferenza con il verso opposto. Ma $c_{1/2}$ va e viene su un segmento, e $c_{1/2}'(s) = 0$ per $s = 0$ e $s = 1/2$. Il riquadro (a) della @fig:hpri-opening mostra una variante liscia. Le due parti si attraversano, ma restano due lacci, che dovrebbero stringersi in punti.

L'applicazione $f_t(x, y, z) = (x, y, (1 - 2t) z)$ fa lo stesso con la sfera. Termina con la riflessione $(x, y, -z)$, che ha anch'essa il lato rosso all'interno. Per $t = 1/2$ la sfera è piegata in un disco. In un punto dell'equatore il vettore verticale $(0, 0, 1)$ è tangente alla sfera e va in $\mathbf{0}$. Quindi tutto l'equatore è una piega. Il riquadro (b) mostra la variante liscia per la sfera: le due metà si sono attraversate e un laccio sottile avvolge l'equatore.

L'applicazione $f_t(x) = (1 - 2t) x$ è ancora peggio. Termina con $-x$, ma per $t = 1/2$ tutta la sfera è un punto.
:::

Per la circonferenza nessun altro tentativo è migliore. La tangente di una curva chiusa regolare compie un numero intero di giri completi, e questo numero non può saltare durante il moto. È $1$ per la circonferenza e $-1$ per la circonferenza con il verso opposto. La @sec:hpri-regular lo dimostra, e dimostra anche che questo numero è l'unica ostruzione.

Per la sfera esiste un numero analogo, ma non cambia con $x \mapsto -x$. Nel 1959 Smale dimostrò che tutte le immersioni di $S^2$ in $\mathbb{R}^3$ si possono deformare l'una nell'altra [@smale1959]. Quindi la sfera *può* essere girata al rovescio. La dimostrazione non diede nessuna immagine, e ci vollero anni per disegnarne le fasi.

## L'idea di questo capitolo

Guarda di nuovo $f_t(x) = (1 - 2t) x$. L'applicazione da sola non va bene per $t = 1/2$. Ma supponi di portare con ogni $x$ anche un piano, e un'applicazione lineare iniettiva $A_t(x) \colon T_xS^2 \to \mathbb{R}^3$ su quel piano. All'inizio $A_0(x)$ è l'inclusione e alla fine è $-1$. In mezzo possiamo ruotare $T_xS^2$ dell'angolo $\pi t$ attorno all'asse $x$. Questo è iniettivo a tutti i tempi. Quindi non c'è ostruzione se l'applicazione e i piani possono muoversi in modo indipendente. Chiamiamo una coppia di questo tipo un'immersione formale.

Bisogna poi rendere i piani tangenti alla superficie. Questo si ottiene con la *corrugazione*: si aggiungono alla superficie onde piccole e rapide, e le loro pendenze sono scelte in modo che la superficie segua in media i piani dati. Il risultato principale, il @thm:hpri-ample, dice che questo funziona sempre se l'insieme delle derivate ammesse ha una certa proprietà di convessità. Vale per le immersioni appena la dimensione del codominio è maggiore di quella del dominio.

Per le curve chiuse nel piano la dimensione del codominio è anch'essa maggiore. Quindi il teorema vale anche per loro, e il numero di rotazione dice esattamente quali immersioni formali si possono deformare l'una nell'altra.

::: pitfall pit:hpri-smooth-crease (Una famiglia liscia può avere una piega)
Nell'@ex:hpri-flat ogni $f_t$ è un'applicazione liscia e la famiglia è liscia in $t$. Che le applicazioni siano lisce non esclude una piega. La condizione riguarda il rango del differenziale, per ogni $x$ e ogni $t$.
:::

::: check chk:hpri-opening
1. Dimostra che il vettore dell'@eq:hpri-normal per la riflessione $f(x, y, z) = (x, y, -z)$ nel polo nord punta verso l'interno della sfera.
2. La curva $c_t(s) = (\cos 2\pi s, \sin 2\pi s) + t (\cos 4\pi s, \sin 4\pi s)$ è data per $0 \leq t \leq 1$. Per quali $t$ non è regolare?
3. Perché la regola «ogni $f_t$ è iniettiva» è troppo forte per la domanda di questo capitolo? Che cosa fa il lato esterno di una sfera incorporata durante un moto attraverso embedding?
:::
