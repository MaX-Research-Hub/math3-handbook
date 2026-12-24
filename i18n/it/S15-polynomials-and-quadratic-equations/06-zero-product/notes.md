---
title: Note
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/notes.md
source_hash: "c01f3bea"
translator: agent
reviewed_by: ""
---

## Storia

I problemi sui rettangoli che conducono a equazioni di secondo grado hanno quasi 4000 anni: il periodo babilonese antico andò dal 1900 circa al 1600 a.C. [@oconnor2000py]. Una tavoletta d'argilla di quel periodo chiede i lati di un rettangolo di area 60, dove il lato lungo è 7 in più del lato corto [@oconnor2000z]. Nella nostra notazione questo è $x(x + 7) = 60$. Lo scriba prende la metà di 7, la eleva al quadrato, aggiunge 60, estrae la radice quadrata e sottrae di nuovo la metà di 7, e così trova il lato corto 5 [@oconnor2000z]. Questa è una ricetta che funziona per ogni problema di questo tipo, e il Capitolo 7 spiega perché funziona. Lo scriba dà solo la risposta positiva, perché un lato è positivo. Nell'@exr:zp-babylonian segui i passaggi dello scriba.

Muḥammad ibn Mūsā al-Khwārizmī scrisse il suo libro su *al-jabr* e *al-muqabala* a Baghdad all'inizio del IX secolo. Scrisse tutto a parole. Chiamò l'incognita «radice» e ordinò le equazioni in sei forme tipo, come «quadrati uguali a radici» e «radici uguali a numeri» [@oconnor1999a].

Il metodo di questo capitolo richiede due idee arrivate molto dopo: portare tutti i termini da una parte, in modo che dall'altra ci sia 0, e vedere il polinomio come un prodotto. Thomas Harriot, in Inghilterra intorno al 1600, usò entrambe. Scrisse equazioni con 0 da una parte e vide che l'equazione di terzo grado con radici $a$, $b$ e $c$ è $(x - a)(x - b)(x - c) = 0$ [@oconnor2000b]. Il suo libro di algebra, *Artis Analyticae Praxis*, uscì nel 1631, dieci anni dopo la sua morte, e i suoi curatori non compresero appieno il suo lavoro [@oconnor2000b].

::: note {for=history}
Lo sapevi? Harriot viene spesso indicato come la prima persona a usare i simboli $<$ e $>$. MacTutor dice che fu il curatore del suo libro a introdurli [@oconnor2000b].
:::

## Dove porta

La legge di annullamento del prodotto è una proprietà dei numeri reali e non è vera in ogni sistema di numeri. Su un orologio di 12 ore, sommiamo e moltiplichiamo le ore e teniamo solo il resto della divisione per 12. Su questo orologio $3 \cdot 4 = 12$, che è uguale a 0, ma né 3 né 4 è 0. Quindi sull'orologio il metodo di questo capitolo non funziona, e un'equazione di secondo grado può avere più di due radici (@exr:zp-clock). I volumi successivi chiamano un sistema di numeri con la legge di annullamento del prodotto un dominio d'integrità.

La scomposizione è un metodo rapido, ma molte equazioni di secondo grado non si scompongono con i numeri interi. Il Capitolo 7 completa il quadrato, e il Capitolo 8 trasforma questo procedimento in una formula che risolve ogni equazione di secondo grado. Il Capitolo 9 disegna la parabola $y = ax^2 + bx + c$, i cui punti d'incontro con l'asse $x$ sono le radici. Il Capitolo 11 parte dalla @prop:zp-given-roots e trova la somma e il prodotto delle radici. In S17 si mostra che un polinomio di grado $n$ ha al massimo $n$ radici, con lo stesso tipo di dimostrazione della @prop:zp-at-most-two.

Nella libreria Lean di questo libro, la legge di annullamento del prodotto per i numeri reali è la regola `mul_eq_zero` di Mathlib, che dice che $ab = 0$ esattamente quando $a = 0$ oppure $b = 0$.

## Altri libri

Gelfand e Shen [@gelfand1993] risolvono equazioni di secondo grado scomponendo e hanno molti problemi brevi che richiedono attenzione a ogni passaggio. Rusczyk [@rusczyk2007] offre molti altri problemi come quelli della Sezione 4, al livello delle gare di matematica. Jacobs [@jacobs1979] è lento e chiaro, con molte figure ed esercizi. Kodaira [@kodaira1992b] mostra come nelle scuole giapponesi si insegna lo stesso metodo in terza media.
