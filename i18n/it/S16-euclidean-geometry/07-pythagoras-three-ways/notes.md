---
title: Note
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/notes.md
source_hash: "47654c72"
translator: agent
reviewed_by: ""
---

## Storia

La relazione $a^2 + b^2 = c^2$ è molto più antica di Pitagora. Una tavoletta d'argilla della città di Larsa, nell'Iraq meridionale, oggi nota come Plimpton 322 e scritta intorno al 1800 a.C., elenca quindici righe di numeri che appartengono a triangoli rettangoli [@robson2002]. La sua prima riga dà i numeri 119 e 169, e $119^2 + 120^2 = 169^2$. Altre tavolette babilonesi antiche trovano la diagonale di un quadrato a partire dal lato, e un lato di un rettangolo a partire dall'altro lato e dalla diagonale [@oconnor2000py]. Non sappiamo se gli scribi avessero una dimostrazione. Le tavolette mostrano regole ed esercizi svolti, non ragionamenti.

Pitagora visse sull'isola di Samo e nell'Italia meridionale nel VI secolo a.C. [@oconnor1999pt]. Scrittori greci successivi gli attribuiscono il teorema, e Proclo racconta che sacrificò un bue quando lo scoprì [@heath1908]. Di Pitagora non ci è pervenuto nulla di scritto, e nessuno sa quale dimostrazione avesse, se ne aveva una. La prima dimostrazione che abbiamo è quella di Euclide, Proposizione 47 del Libro I degli *Elementi*, scritta intorno al 300 a.C. La Proposizione 48, ultima del Libro I, è l'inverso [@heath1908]. Euclide dà una seconda dimostrazione nel Libro VI, Proposizione 31, con figure simili. È vicina alla nostra dimostrazione nella @sec:pyt-similar, e mostra che figure simili qualsiasi sui tre lati, non solo i quadrati, soddisfano la stessa relazione.

I testi cinesi chiamano il teorema la regola del *gougu* [@oconnor2003nc]. Una figura con quattro triangoli in un quadrato, simile alla @fig:pyt-garfield (b), appare nei commentari al *Zhoubi suanjing* [@oconnor2003tc; @joyce1996i47]. In India, Bhaskara II, nel XII secolo, avrebbe disegnato la figura dell'@exr:pyt-bhaskara con la sola parola «Guarda» come dimostrazione. Loomis riporta il racconto, appunto come un racconto [@loomis1940].

James A. Garfield pubblicò la sua dimostrazione sul *New England Journal of Education* nel 1876, mentre era membro del Congresso. La seconda edizione del libro *The Pythagorean Proposition* di Elisha S. Loomis, del 1940, raccoglie 370 dimostrazioni del teorema, ordinate per metodo [@loomis1940]. Molte altre sono state trovate successivamente.

## Dove porta questo capitolo

Il Capitolo 8 usa il teorema per corde e tangenti di una circonferenza, e il Capitolo 10 torna sulle dimostrazioni con le aree di questo capitolo e dà loro una base solida. Il Capitolo 12 usa la formula della distanza @eq:pyt-distance per dimostrazioni con le coordinate. Con essa, la condizione perché due rette siano perpendicolari diventa una condizione sui loro coefficienti angolari.

In S19 le formule del @thm:pyt-acute-obtuse diventano il teorema del coseno $c^2 = a^2 + b^2 - 2ab\cos C$, che vale per ogni triangolo e contiene il teorema di Pitagora come caso $\cos 90^\circ = 0$. In S23 la lunghezza di un vettore $(x_1, x_2, \ldots, x_n)$ in uno spazio di qualsiasi dimensione è definita da $\sqrt{x_1^2 + x_2^2 + \cdots + x_n^2}$, sul modello della @prop:pyt-box. Nella teoria dei numeri, il problema delle soluzioni in numeri interi di $x^n + y^n = z^n$ per $n \ge 3$ è l'ultimo teorema di Fermat. Andrew Wiles dimostrò nel 1994 che non esistono soluzioni [@wiles1995].

## Altri libri

Kiselev [@kiselev2006] dimostra il teorema con triangoli simili, come nella @sec:pyt-similar. Jacobs [@jacobs2003] ha molte applicazioni ed esercizi con le coordinate. Hadamard [@hadamard2008] presenta insieme le relazioni del @thm:pyt-altitude e del @thm:pyt-acute-obtuse, con esercizi più difficili sulle lunghezze in un triangolo.
