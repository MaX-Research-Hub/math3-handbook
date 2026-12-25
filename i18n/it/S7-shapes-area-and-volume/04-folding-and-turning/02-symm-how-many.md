---
title: Quanti assi?
source: content/S7-shapes-area-and-volume/04-folding-and-turning/02-symm-how-many.md
source_hash: "68cf03db"
translator: agent
reviewed_by: ""
---

Alcune figure non hanno nessun asse di simmetria, altre ne hanno uno, altre ancora ne hanno molti. In questa sezione conti gli assi di simmetria delle figure che conosci.

## Rettangoli, quadrati e triangoli

Ritaglia un [[rectangle|rettangolo]] di carta e piegalo. Una piega che porta uno sull'altro i due lati corti è un asse di simmetria. Una piega che porta uno sull'altro i due lati lunghi è un secondo asse. La @fig:symm-shapes-lines mostra questi due assi e gli assi di altre quattro figure.

::: figure fig:symm-shapes-lines {fig=s7-symm-shapes-lines width=1.0}
Gli assi di simmetria di un rettangolo, di un [[square|quadrato]], di un triangolo equilatero, di un triangolo isoscele e di un triangolo scaleno.
:::

Un quadrato ha i due assi del rettangolo e altri due: le pieghe da vertice a vertice. Un triangolo equilatero ha tre assi. Ognuno va da un vertice al punto medio del lato opposto. Un triangolo isoscele ha un solo asse, che passa per il vertice fra i due lati uguali. Un triangolo scaleno non ha nessun asse di simmetria. I suoi tre lati hanno tre lunghezze diverse, quindi nessuna piega può far coincidere un lato con un lato della stessa lunghezza.

::: pitfall pit:symm-diagonal (La diagonale di un rettangolo)
Lan dice: «La linea da vertice a vertice taglia il rettangolo in due triangoli uguali. Quindi è un asse di simmetria.» Piega il rettangolo lungo questa linea e guarda la @fig:symm-rect-diagonal. Il vertice B finisce su $B'$, fuori dal rettangolo. I due triangoli sono uguali, per grandezza e per forma, ma la piega non li fa combaciare. Quindi la linea non è un asse di simmetria. Un rettangolo che non è un quadrato ha solo due assi di simmetria.
:::

::: figure fig:symm-rect-diagonal {fig=s7-symm-rect-diagonal width=0.45}
Piega il rettangolo ABCD lungo AC. Il vertice B finisce su $B'$, sopra il lato DC, quindi le due metà non combaciano.
:::

C'è un secondo modo per capirlo. Per la @prop:symm-point-image, B e la sua immagine sono uniti da un segmento perpendicolare alla piega. Se B finisse su D, il segmento BD dovrebbe essere perpendicolare ad AC. In un rettangolo che non è un quadrato, BD non è perpendicolare ad AC, quindi B non può finire su D.

## Poligoni regolari

Nel Capitolo 3 hai conosciuto i poligoni regolari. Tutti i loro lati hanno la stessa lunghezza e tutti i loro angoli sono uguali. Guarda la @fig:symm-regular. Il pentagono regolare ha 5 assi di simmetria. L'esagono regolare ne ha 6. Il quadrato, che è un poligono regolare con 4 lati, ne ha 4. Il triangolo equilatero ne ha 3. C'è una regola?

::: figure fig:symm-regular {fig=s7-symm-regular width=1.0}
(a) Un pentagono regolare: 5 assi. (b) Un esagono regolare: 6 assi. (c) Un [[circle|cerchio]]: ogni retta per il centro è un asse di simmetria.
:::

::: proposition prop:symm-regular (Assi di un poligono regolare)
Un poligono regolare con $n$ lati ha esattamente $n$ assi di simmetria.
:::

::: proof (Perché funziona)
Prima troviamo $n$ assi. Quando $n$ è dispari, come per il pentagono, ogni asse va da un vertice al punto medio del lato opposto. Ci sono $n$ vertici, quindi ci sono $n$ assi. Quando $n$ è pari, come per l'esagono, metà degli assi unisce due vertici opposti e metà unisce i punti medi di due lati opposti. Quindi si hanno $n \div 2 + n \div 2 = n$ assi.

Ora dimostriamo che non ce ne sono altri. Scegli un vertice e chiamalo A. Una piega che fa combaciare la figura porta ogni vertice su un vertice. Quindi porta A su uno degli $n$ vertici. Se A finisce su un altro vertice B, la piega taglia AB a metà ad angolo retto, per la @prop:symm-point-image. Se A resta dov'è, i suoi due vicini si scambiano il posto. Non possono restare al loro posto, perché allora la piega sarebbe lungo un lato e tutta la figura starebbe da una parte della piega. Quindi la piega taglia a metà, ad angolo retto, il segmento che unisce i due vicini. In entrambi i casi, ogni vertice su cui A può finire dà al massimo una piega. Ci sono $n$ vertici, quindi ci sono al massimo $n$ pieghe.
:::

Un cerchio non è un poligono, perché non ha lati e non ha vertici. Ma tutti i punti del suo bordo hanno la stessa distanza dal centro. Piega a metà un disco di carta, bordo su bordo. La piega passa sempre per il centro ed è sempre un asse di simmetria. Quindi un cerchio ha più assi di simmetria di quanti se ne possano contare.

## Lettere

Alcune lettere maiuscole sono simmetriche, se le scriviamo in stampatello semplice. Nella @fig:symm-letters, A, T e M hanno un asse di simmetria verticale. E ha un asse orizzontale. H e X hanno entrambi. N, Z e F non hanno nessun asse di simmetria.

::: figure fig:symm-letters {fig=s7-symm-letters width=1.0}
Lettere maiuscole e i loro assi di simmetria. N, Z e F non ne hanno nessuno.
:::

::: example ex:symm-words (Parole con un asse)
La parola OTTO ha un asse di simmetria verticale, che passa in mezzo alle due T. Ogni lettera della metà sinistra ha la sua immagine simmetrica nella metà destra. La parola DICE ha un asse orizzontale che attraversa tutte le lettere, perché D, I, C ed E hanno ciascuna un asse orizzontale. Prova a trovare altre parole con un asse di simmetria.
:::

::: check chk:symm-count
1. Quanti assi di simmetria ha un ottagono regolare? Descrivi dove si trovano.
2. Un rombo che non è un quadrato ha due assi di simmetria. Dove si trovano?
3. Quali lettere del tuo nome hanno un asse di simmetria? Disegnale.
:::
