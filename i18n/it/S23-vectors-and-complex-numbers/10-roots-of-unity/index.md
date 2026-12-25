---
title: Radici dell'unità e poligoni regolari
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/index.md
source_hash: "b7c4b6a1"
translator: agent
reviewed_by: ""
---

Nei numeri reali l'equazione $x^6 = 1$ ha due soluzioni, $1$ e $-1$. Nei numeri complessi ne ha sei. Si trovano sulla circonferenza goniometrica a intervalli uguali e sono i vertici di un esagono regolare (@fig:unity-opening).

::: figure fig:unity-opening {fig=s23-unity-opening width=0.5}
Le sei soluzioni di $z^6 = 1$. Ciascuna è la precedente ruotata di $60^\circ$ attorno a $0$, e insieme formano i vertici di un esagono regolare. Solo $1$ e $-1$ sono reali.
:::

Il Capitolo 9 ha dato una formula per le potenze di un numero complesso in forma trigonometrica. Questo capitolo la usa al contrario, per risolvere $z^n = w$. Le soluzioni di $z^n = 1$ sono le radici $n$-esime dell'unità. Sono i vertici di un poligono regolare di $n$ lati e sono tutte potenze di un numero $\omega$. Le domande sui poligoni regolari diventano così calcoli con $\omega$, e alcuni calcoli con $\omega$ danno valori esatti come $\cos 72^\circ$.

## Obiettivi

Dopo questo capitolo saprai:

1. trovare tutte le soluzioni di $z^n = 1$ e disegnarle come vertici di un poligono regolare;
2. trovare tutte le radici $n$-esime di un numero complesso dalla sua forma trigonometrica, e le radici quadrate di $a + bi$ dalle sue parti reale e immaginaria;
3. risolvere equazioni di secondo grado con coefficienti complessi;
4. calcolare somme e prodotti di radici dell'unità e stabilire quali radici dell'unità sono primitive;
5. calcolare i vertici di un poligono regolare a partire dal centro e da un vertice, e verificare se un triangolo è equilatero.

## Che cosa ti serve

Ti servono i Capitoli 6-9: il [[modulus|modulo]] e l'[[argument|argomento]] di un numero complesso, la [[polar-form|forma trigonometrica]] $r(\cos\theta + i\sin\theta)$, la moltiplicazione come rotazione e dilatazione, e la [[de-moivre-formula|formula di De Moivre]] $(\cos\theta + i\sin\theta)^n = \cos n\theta + i\sin n\theta$. Dai volumi precedenti ti servono la formula risolutiva dell'equazione di secondo grado, la somma e il prodotto delle radici di un'equazione di secondo grado, e la somma di una progressione geometrica.

::: note {for=teachers}
La Sezione 1 risolve $z^n = 1$ con la formula di De Moivre e introduce $\omega$. La Sezione 2 porta lo stesso poligono alle radici $n$-esime di un numero qualsiasi e tratta anche le radici quadrate nella forma $a + bi$ e la formula risolutiva in $\mathbb{C}$. La Sezione 3 dimostra che le radici dell'unità hanno somma 0 e lo usa per calcolare $\cos 72^\circ$. La Sezione 4 trasforma i poligoni regolari in algebra. La difficoltà più comune è contare. Gli studenti estraggono la radice reale da entrambi i membri e perdono soluzioni (@pit:uni-real-root). Oppure elencano $k = 0, 1, \dots, n$ e ottengono due volte lo stesso punto (@pit:uni-count). Chiedi alla classe di disegnare ogni risposta come poligono: un conteggio sbagliato si vede subito. Il Capitolo 11 richiede la scomposizione di un polinomio in fattori $z - c$, e l'@exr:uni-z4-real la prepara.
:::
