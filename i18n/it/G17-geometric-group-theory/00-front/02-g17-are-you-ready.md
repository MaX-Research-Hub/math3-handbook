---
title: Sei pronto?
source: content/G17-geometric-group-theory/00-front/02-g17-are-you-ready.md
source_hash: "d2eb4e39"
translator: agent
reviewed_by: ""
---

Questo test controlla le abilità che questo libro prende da A3 Gruppi, G3 Curve e superfici, G5 Topologia algebrica e N7 Analisi funzionale. Ha 15 domande. Svolgile con una matita e senza calcolatore. La maggior parte delle persone ha bisogno di circa 60 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:g17-answers, e ogni risposta indica la sezione che insegna l'abilità.

Se le risposte giuste sono 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella relativa risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande 1, 2, 3, 7 e 10 sono necessarie per il Capitolo 1, e le domande 4, 5, 6, 8 e 11 per il Capitolo 2. Le domande 13 e 15 sono necessarie per il Capitolo 3, la domanda 9 per il Capitolo 6, e le domande 12 e 14 per il Capitolo 8.

## Gruppi

1. Sia $F$ il gruppo libero su $a$ e $b$. Trova la parola ridotta di $abb^{-1}a^{-1}bab^{-1}$. Questo elemento è uguale ad $a$? È coniugato ad $a$? Quante parole ridotte di lunghezza 3 esistono?
2. Sia $G$ il gruppo con presentazione $\langle a, t \mid tat^{-1} = a^2 \rangle$. Dimostra che esiste un omomorfismo da $G$ al gruppo delle applicazioni biiettive di $\mathbb{R}$ che manda $a$ in $x \mapsto x + 1$ e $t$ in $x \mapsto 2x$. $G$ è abeliano? $a$ ha ordine finito?
3. Sia $x = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}$ e $y = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{pmatrix}$, e sia $H$ il gruppo da essi generato. Calcola $z = xyx^{-1}y^{-1}$. Dimostra che $z$ commuta con $x$ e con $y$. Che cosa dice questo sulla serie centrale inferiore di $H$?

## Il piano iperbolico

4. Nel modello del semipiano con metrica $(dx^2 + dy^2)/y^2$, quali sono le geodetiche? Trova la distanza tra $i$ e $4i$.
5. Un poligono convesso con 8 lati nel piano iperbolico ha angolo $\pi/4$ in ogni vertice. Trova la sua area.
6. Dimostra che $z \mapsto z + 1$ è un'isometria del modello del semipiano. Dimostra che sposta alcuni punti di una distanza minore di ogni dato numero positivo. Esiste un punto che viene spostato della distanza minima?

## Il gruppo fondamentale e i rivestimenti

7. Sia $X$ un bouquet di due circonferenze. Disegna un rivestimento connesso di $X$ a due fogli. Qual è il suo gruppo fondamentale? Quanti generatori liberi ha un sottogruppo di indice 5 nel gruppo libero di rango 2?
8. Sia $a(x, y) = (x + 1, -y)$ e $b(x, y) = (x, y + 1)$ su $\mathbb{R}^2$, e sia $G$ il gruppo da essi generato. Calcola $aba^{-1}$. Quale superficie è $\mathbb{R}^2/G$, e qual è il suo gruppo fondamentale? Trova un sottogruppo di indice 2 in $G$ che sia una copia di $\mathbb{Z}^2$.
9. Uno spazio è incollato a partire da un anello e due circonferenze. Un bordo dell'anello si avvolge due volte attorno alla prima circonferenza, e l'altro bordo tre volte attorno alla seconda. Trova il suo gruppo fondamentale. Dimostra che questo gruppo non è abeliano.
10. Incolla un disco a una circonferenza mediante l'applicazione $z \mapsto z^3$. Qual è il gruppo fondamentale di questo spazio? Descrivi il suo rivestimento universale: quanti vertici, lati e dischi ha?
11. Qual è la caratteristica di Eulero della superficie orientabile chiusa di genere $g$? Un rivestimento connesso a 3 fogli della superficie di genere 2 è una superficie orientabile chiusa. Trova il suo genere.

## Spazi di Hilbert e operatori

12. Sia $U$ un operatore unitario su uno spazio di Hilbert $\mathcal{H}$, e sia $V$ l'insieme di tutti i $v$ tali che $Uv = v$. Dimostra che $V$ è un sottospazio chiuso, e che $U$ manda il complemento ortogonale di $V$ in se stesso.
13. Su $\ell^2(\mathbb{Z})$ sia $(Af)(n) = \tfrac{1}{2}(f(n - 1) + f(n + 1))$. Dimostra che $A$ è autoaggiunto e che la sua norma è 1. Esiste una funzione $f \ne 0$ in $\ell^2(\mathbb{Z})$ tale che $Af = f$?
14. Sia $C$ un sottoinsieme non vuoto, chiuso e convesso di uno spazio di Hilbert. Dimostra che esattamente un punto di $C$ ha norma minima. Sia $U$ un operatore unitario che manda $C$ in se stesso. Dimostra che $U$ fissa questo punto.
15. Sia $T$ un operatore autoaggiunto limitato su uno spazio di Hilbert con $\langle Tx, x \rangle \ge 0$ per ogni $x$, e sia $R$ la sua radice quadrata positiva. Dimostra che $Rx = 0$ esattamente quando $Tx = 0$. Dimostra che $\lVert Rx \rVert^2 = \langle Tx, x \rangle$.
