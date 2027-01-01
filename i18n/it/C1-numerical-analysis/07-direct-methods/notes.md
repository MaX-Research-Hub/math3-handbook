---
title: Note
source: content/C1-numerical-analysis/07-direct-methods/notes.md
source_hash: "dde8b344"
translator: agent
reviewed_by: ""
---

## Cenni storici

L'eliminazione è molto più antica delle matrici, e Gauss la utilizzò nel suo lavoro sui minimi quadrati; la storia è narrata nelle note al Capitolo 9 di Higham [@higham2002]. La questione di questo capitolo, cioè cosa l'eliminazione fa con gli errori di arrotondamento, è nata con i primi computer elettronici. Nel 1947 J. von Neumann e H. H. Goldstine [@vonneumanngoldstine1947] pubblicarono una lunga analisi degli errori nell'inversione di matrici definite positive, in cui il numero di condizionamento appare nel senso moderno. Nel 1948 A. M. Turing [@turing1948] scrisse l'eliminazione come fattorizzazione di una matrice in fattori triangolari e ne studiò gli errori. Queste analisi limitavano direttamente l'errore del risultato, e le loro stime erano troppo pessimistiche per sistemi di grandi dimensioni.

J. H. Wilkinson cambiò questa visione. Il suo articolo del 1961 [@wilkinson1961] diede l'analisi dell'errore all'indietro per l'eliminazione, con il fattore di crescita, il limite $2^{n - 1}$ per il pivoting parziale e il limite molto più piccolo per il pivoting completo. Il suo libro del 1963 [@wilkinson1963] fece dell'analisi all'indietro il metodo standard. C. B. Moler [@moler1967] analizzò il raffinamento iterativo nel 1967. Le ricorrenze per i sistemi tridiagonali portano il nome del fisico L. H. Thomas.

L'eliminazione per matrici sparse nacque nella programmazione lineare e nelle reti elettriche. H. M. Markowitz [@markowitz1957] scelse i pivot per ridurre il riempimento nel 1957, S. Parter [@parter1961] descrisse l'eliminazione sul grafo di una matrice nel 1961, e W. F. Tinney e J. W. Walker [@tinneywalker1967] usarono l'ordine a grado minimo nel 1967. Per i minimi quadrati, G. Golub [@golub1965b] propose la fattorizzazione QR di Householder nel 1965, e P. Läuchli [@lauchli1961] aveva già mostrato nel 1961 come le equazioni normali perdano informazione sulla matrice.

## Dove porta

Il Capitolo 8 risolve i sistemi sparsi per cui il riempimento della @sec:dls-sparse è troppo grande, con metodi che moltiplicano solo per $A$. Il Capitolo 9 calcola gli autovalori con la fattorizzazione QR, e il Capitolo 12 risolve un sistema lineare con la matrice jacobiana a ogni passo di un metodo implicito, spesso un sistema a banda. Il volume C3, *Algebra lineare numerica*, dà il trattamento completo: algoritmi a blocchi, stima del condizionamento, analisi degli errori della QR e della SVD, e risolutori diretti per matrici sparse con dissezione annidata.

## Altri libri

Higham [@higham2002] è il riferimento per gli errori di arrotondamento di ogni algoritmo in questo capitolo, con le dimostrazioni dei limiti che noi solo citiamo. Trefethen e Bau [@trefethenbau1997] trattano LU, Cholesky, minimi quadrati e stabilità in brevi lezioni. Golub e Van Loan [@golubvanloan2013] danno gli algoritmi nelle loro forme a blocchi, con sistemi a banda, sparsi e strutturati. Björck [@bjorck1996] è il riferimento standard sui minimi quadrati.
