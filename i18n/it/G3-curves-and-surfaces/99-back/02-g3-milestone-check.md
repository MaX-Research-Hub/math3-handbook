---
title: Verifica intermedia
source: content/G3-curves-and-surfaces/99-back/02-g3-milestone-check.md
source_hash: "d63efe47"
translator: agent
reviewed_by: ""
---

Questa verifica controlla il traguardo del libro: il teorema di Gauss-Bonnet per una superficie compatta orientata, $\iint_S K\,dA = 2\pi\chi(S)$. Puoi usarla per determinare la curvatura totale di una superficie dalla sua forma e per ricavare la forma di una superficie dalla sua curvatura. La verifica controlla anche gli strumenti che portano al teorema. Contiene 15 domande divise in cinque gruppi, uno per ogni parte del libro e uno per il traguardo. Risolvile con carta e matita. Di solito servono circa 90 minuti. Le risposte stanno nella @sec:g3-milestone-answers, e ogni risposta indica le sezioni da rileggere.

## Curve

1. Trova la curvatura e la torsione della cubica sghemba $\boldsymbol{\gamma}(t) = (t, t^2, t^3)$ in $t = 1$.
2. Trova la curvatura orientata $\kappa_s(t)$ dell'ellisse $(3\cos t, \sin t)$ percorsa in senso antiorario. Trova il suo valore massimo e il suo valore minimo e i punti in cui la curvatura li prende. Quanto vale $\int \kappa_s\,ds$ lungo un giro completo e quale teorema lo dà senza calcolo?
3. Esiste una curva chiusa semplice nel piano di lunghezza $6$ che racchiude l'area $3$?

## Superfici e loro forme

4. Trova $E$, $F$ e $G$ per l'elicoide $\mathbf{x}(u, v) = (v\cos u, v\sin u, u)$. Trova l'area della parte con $0 \le u \le 2\pi$ e $0 \le v \le 1$.
5. Per la sella $z = xy$ nell'origine, trova l'operatore di forma, le curvature principali e le loro direzioni, $K$ e $H$. In quali direzioni la curvatura normale è $0$?
6. Sul toro $\mathbf{x}(u, v) = ((2 + \cos v)\cos u, (2 + \cos v)\sin u, \sin v)$, dove è $K$ positiva, negativa e $0$? Trova il valore massimo e il valore minimo di $K$ e le curvature principali sull'equatore esterno $v = 0$.

## Geometria intrinseca

7. Una superficie ha la prima forma fondamentale $E = 1$, $F = 0$, $G = \cosh^2 u$. Trova $K$. Un pezzo di essa è isometrico a un pezzo del piano?
8. Una geodetica della sfera unitaria lascia l'equatore verso il nord con un angolo di $30^\circ$ rispetto all'equatore. Usa la relazione di Clairaut per trovare la latitudine massima che raggiunge. Verifica la risposta con la circonferenza massima su cui sta la geodetica.
9. Sulla sfera unitaria, trova la lunghezza $C(\rho)$ della circonferenza geodetica di raggio $\rho$ centrata nel polo nord e l'area $A(\rho)$ del disco geodetico che racchiude. Verifica che $3(2\pi\rho - C(\rho))/(\pi\rho^3)$ tende a $K$ per $\rho \to 0$.
10. Un triangolo geodetico sulla sfera di raggio $2$ ha angoli $\pi/2$, $\pi/3$ e $\pi/3$. Trova la sua area.

## Superfici speciali

11. Per il catenoide $\mathbf{x}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$, trova $E$, $F$, $G$, $e$, $f$ e $g$. Dimostra che $H = 0$ e trova $K$ e la curvatura totale dell'intero catenoide. Quale parte della sfera copre la sua applicazione di Gauss?
12. Nel piano iperbolico $\mathbb{H}$, trova la lunghezza del segmento dell'asse $v$ da $(0, 1)$ a $(0, 2)$. Trova l'area di un triangolo geodetico in $\mathbb{H}$ con angoli $\pi/2$, $\pi/4$ e $\pi/6$.

## Il traguardo

13. Trova $\iint_S K\,dA$ per l'ellissoide $x^2 + y^2/4 + z^2/9 = 1$ senza calcolare $K$. Poi sia $S$ una superficie compatta in $\mathbb{R}^3$ diffeomorfa a un toro. Dimostra che $S$ ha un punto in cui $K > 0$ e un punto in cui $K < 0$.
14. Una superficie compatta, connessa e orientata $S$ ha una triangolazione in cui esattamente sei triangoli si incontrano in ogni vertice. Trova $\chi(S)$, il genere di $S$ e $\iint_S K\,dA$. E se esattamente cinque triangoli si incontrano in ogni vertice? Nomina una triangolazione per ogni caso.
15. Sia $S$ una superficie compatta, connessa e orientata di genere $2$. Trova $\iint_S K\,dA$. $S$ ha un campo vettoriale tangente senza zeri? Un campo vettoriale su $S$ ha zeri isolati e ognuno di essi ha indice $-1$. Quanti zeri ha? Una maglia triangolare chiusa ha la forma di $S$. Qual è la somma dei suoi difetti angolari?

## Da dove cominciare

Se rispondi bene ad almeno 12 domande, comprese quelle dalla 13 alla 15, hai raggiunto il traguardo e sei pronto per i volumi della @sec:g3-where-next. Se hai sbagliato una domanda, rileggi le sezioni indicate nella risposta e riprova la domanda. Se hai sbagliato due o più domande di uno stesso gruppo, rileggi i capitoli di quella parte, con i loro esercizi di livello 2.
