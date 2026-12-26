---
title: Note
source: content/A4-rings/05-polynomial-rings/notes.md
source_hash: "90af5874"
translator: agent
reviewed_by: ""
---

## Storia

I polinomi a coefficienti interi e le loro congruenze riempiono la Sezione 2 delle *Disquisitiones Arithmeticae* di Gauss [@gauss1801]. Nell'articolo 42 egli dimostra che se due polinomi monici a coefficienti razionali non sono entrambi interi, allora il loro prodotto non è intero. Questa è la forma del lemma di Gauss nell'@exr:pring-gauss-art42. Nell'articolo 43 egli dimostra che una congruenza di grado $m$ modulo un primo ha al più $m$ radici, e attribuisce questo teorema a Lagrange. La dimostrazione è quella del @thm:pring-roots, scritta con le congruenze.

La forma moderna del lemma, con il contenuto valido su un dominio a fattorizzazione unica qualsiasi, è arrivata con gli anelli astratti del XX secolo. Il teorema che $R[x]$ è un dominio a fattorizzazione unica quando $R$ lo è, e quindi la fattorizzazione unica in $\mathbb{Z}[x_1, \dots, x_n]$ e $F[x_1, \dots, x_n]$, è ormai standard nei libri di testo [@dummitfoote2004, Sezione 9.3].

## Dove porta questo capitolo

Il Capitolo 6 usa il lemma di Gauss per controllare l'irriducibilità di polinomi su $\mathbb{Z}$: mediante riduzione modulo un primo e mediante il criterio di Eisenstein, la cui dimostrazione è la riduzione della @sec:pring-gauss-lemma. Il Capitolo 11 dimostra il teorema della base di Hilbert: ogni ideale di $F[x_1, \dots, x_n]$ è finitamente generato, anche se può non essere principale. A5 aggiunge le radici di polinomi irriducibili su $\mathbb{Q}$, e grazie al lemma di Gauss può lavorare con coefficienti interi e ridurli modulo un primo.

L'anello $F[x_1, \dots, x_n]$ è il punto di partenza della geometria algebrica. I suoi ideali primi, come $(x^2 + y^2 - 1)$ nell'@ex:pring-circle, descrivono curve e superfici, e i suoi ideali massimali $(x - a, y - b)$ descrivono punti.

## Altri libri

[@dummitfoote2004, Capitolo 9] tratta gli stessi argomenti. La Sezione 9.1 tratta gli anelli di polinomi e la Sezione 9.2 gli anelli su un campo. La Sezione 9.3 dimostra il lemma di Gauss e il teorema sul dominio a fattorizzazione unica, e la Sezione 9.4 dà criteri di irriducibilità. Dimostra il lemma nello stesso modo, per riduzione modulo un primo.
