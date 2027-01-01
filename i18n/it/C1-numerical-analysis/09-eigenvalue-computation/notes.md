---
title: Note
source: content/C1-numerical-analysis/09-eigenvalue-computation/notes.md
source_hash: "b3e83ef7"
translator: agent
reviewed_by: ""
---

## Cenni storici

C. G. J. Jacobi calcolò gli autovalori di una matrice simmetrica nel 1846 a partire dalla teoria dei pianeti, con rotazioni piane [@jacobi1846], il primo metodo di questo capitolo in ordine cronologico. R. von Mises e H. Pollaczek-Geiringer descrissero il metodo delle potenze nel 1929, in un articolo su metodi pratici per le equazioni [@misespollaczek1929]. L'iterazione inversa e il quoziente di Rayleigh furono usati negli anni Quaranta e Cinquanta, e A. M. Ostrowski dimostrò la convergenza cubica dell'iterazione del quoziente di Rayleigh per matrici simmetriche in una serie di articoli iniziata nel 1957 [@ostrowski1957]. F. L. Bauer e C. T. Fike diedero la loro stima per gli autovalori di una matrice perturbata nel 1960 [@bauerfike1960].

A. S. Householder mostrò nel 1958 come le riflessioni triangolarizzano una matrice [@householder1958], e le stesse riflessioni riducono una matrice simmetrica a forma tridiagonale, dopodiché il conteggio di Sturm e la bisezione ne determinano gli autovalori. J. G. F. Francis in Inghilterra [@francis1961; @francis1962] e V. N. Kublanovskaya nell'Unione Sovietica [@kublanovskaya1962] trovarono in modo indipendente l'algoritmo QR intorno al 1960. Sostituì l'algoritmo LR di H. Rutishauser, che usava fattori triangolari e poteva fallire. Francis diede anche il doppio shift implicito. J. H. Wilkinson analizzò tutti questi metodi nel suo libro del 1965 [@wilkinson1965], e nel 1968 dimostrò che l'algoritmo QR con il suo shift converge sempre su una matrice tridiagonale simmetrica [@wilkinson1968].

I. J. Good introdusse la matrice colleague nel 1961 [@good1961], e G. H. Golub e J. H. Welsch calcolarono regole di Gauss con autovalori nel 1969 [@golub1969]. A. Edelman e H. Murakami mostrarono nel 1995 che gli zeri calcolati dalla matrice compagna sono stabili all'indietro rispetto ai coefficienti [@edelmanmurakami1995].

## Dove porta

Il volume C3, Algebra lineare numerica, tratta il problema degli autovalori in modo completo. Dimostra il passo QR implicito e presenta i metodi divida e vinci e altri metodi veloci per matrici tridiagonali simmetriche e la decomposizione ai valori singolari con il metodo di Golub e Kahan. I suoi metodi di Lanczos e Arnoldi trovano alcuni autovalori di una grande matrice sparsa a partire dagli spazi di Krylov del Capitolo 8. Il Capitolo 12 usa gli autovalori della matrice jacobiana per decidere se un sistema di equazioni differenziali è rigido.

## Altri libri

Parlett [@parlett1998] è il testo di riferimento sul problema simmetrico, con dimostrazioni complete dell'iterazione del quoziente di Rayleigh, del QR e della bisezione. Wilkinson [@wilkinson1965] resta la fonte per l'analisi dell'errore di tutti i metodi classici. Trefethen e Bau [@trefethenbau1997] danno un'esposizione breve e chiara nelle Lezioni dalla 24 alla 31, e Golub e Van Loan [@golubvanloan2013] presentano gli algoritmi con i relativi costi.
