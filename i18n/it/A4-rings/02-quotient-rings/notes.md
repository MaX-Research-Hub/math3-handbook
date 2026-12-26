---
title: Note
source: content/A4-rings/02-quotient-rings/notes.md
source_hash: "da7a5903"
translator: agent
reviewed_by: ""
---

## Storia

Il calcolo modulo un polinomio è più antico del concetto di anello. Cauchy descrisse i numeri complessi nel 1847 come polinomi a coefficienti reali calcolati modulo $x^2 + 1$, cioè come nell'@ex:rquo-complex. Kronecker rese generale il metodo nel 1887 [@kronecker1887]. Sostituì i numeri algebrici con classi di polinomi modulo sistemi di moduli, come un primo insieme a un polinomio. In questo modo poteva calcolare con le radici di un polinomio senza prima dimostrare che esiste un campo delle radici. Il @thm:rquo-adjoin-root è la sua costruzione in linguaggio moderno, e l'@exr:rquo-kronecker segue la sua impostazione.

Steinitz costruì la teoria astratta dei campi nel 1910 [@steinitz1910]. Usò l'aggiunzione di una radice per rendere ogni campo parte di un campo in cui ogni polinomio si spezza. Emmy Noether diede alla teoria degli ideali e ai teoremi di isomorfismo la loro forma generale negli anni Venti, e il suo articolo del 1927 [@noether1927] li enuncia per i moduli. Gli ideali primi e massimali provengono dalla teoria degli ideali degli anelli dei numeri interi algebrici, che Dedekind iniziò.

Krull dimostrò nel 1929 che ogni ideale proprio di un anello commutativo con identità è contenuto in un ideale massimale [@krull1929]. Usò il teorema del buon ordinamento. Il lemma di Zorn del 1935 [@zorn1935] diede la dimostrazione breve della @prop:rquo-maximal-exists, che oggi è quella abituale.

## Dove porta questo capitolo

Il Capitolo 3 studia i domini e costruisce il campo delle frazioni di un dominio. Il Capitolo 4 si chiede quando ogni ideale è principale, come in $\mathbb{Z}$ e $F[x]$, e usa gli ideali massimali per scomporre in primi. Il Capitolo 6 dà criteri per i polinomi irriducibili, così che $F[x]/(f)$ sia un campo. Il Capitolo 7 spezza un quoziente $R/(IJ)$ in un prodotto quando $I$ e $J$ sono coprimi. Il Capitolo 11 studia gli anelli in cui ogni catena di ideali si arresta, e torna al legame tra punti e ideali massimali.

A5 parte dal @thm:rquo-adjoin-root. Aggiunge radici una alla volta per costruire il campo di spezzamento di un polinomio, e costruisce un campo finito con $p^n$ elementi per ogni potenza di un primo. L'algebra commutativa tratta l'insieme degli ideali primi di un anello come uno spazio, e la @fig:rquo-spec-z ne è una prima immagine.

## Altri libri

[@dummitfoote2004, Capitolo 7] definisce gli anelli quoziente, dimostra i teoremi di isomorfismo per gli anelli e studia gli ideali primi e massimali con molti esempi. Il suo Capitolo 13 costruisce $F[x]/(f)$ come campo con una radice di $f$. [@dummitfoote2004, Capitolo 9] studia gli anelli di polinomi e dà gli ideali primi di $\mathbb{Z}[x]$.
