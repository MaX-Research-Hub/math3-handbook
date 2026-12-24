---
title: Note
source: content/S15-polynomials-and-quadratic-equations/01-exponents/notes.md
source_hash: "f5da1379"
translator: agent
reviewed_by: ""
---

## Storia

I numeri grandi sono antichi. In un breve lavoro intitolato *Il numerario* , noto come *Arenario*, Archimede (circa 287-212 a.C.) si chiese quanti granelli di sabbia servissero per riempire tutto l'universo come lo immaginavano i Greci. Le parole greche per i numeri si fermavano a una miriade di miriadi, $10^8$. A partire da questo numero Archimede costruì unità più grandi: prese $10^8$ come nuova unità, poi $10^8$ di queste unità, e così via. La sua stima era un numero minore di quello che oggi scriviamo $10^{63}$. Nel suo sistema enunciò anche a parole la proprietà del prodotto $10^m \cdot 10^n = 10^{m+n}$ [@heath1921v1].

La notazione $a^n$ è molto più recente. Per lungo tempo gli autori usarono parole o abbreviazioni per il quadrato e il cubo dell'incognita. René Descartes scrisse $a^3$, $a^4$ e $a^5$ nella sua *Géométrie* del 1637, ma continuò a scrivere $aa$ per $a^2$, come fecero molti altri autori per un altro secolo [@cajori1928]. Gli esponenti zero e negativi compaiono prima di questa notazione. Nel 1484 il francese Nicolas Chuquet diede le potenze dell'incognita con esponenti zero e negativi. Nel 1544 il tedesco Michael Stifel scrisse in fila le potenze di 2 con gli esponenti $-3, -2, -1, 0, 1, 2, 3$, come nella @fig:exp-ladder. La nostra notazione $a^{-n}$ e la regola $a^{-n} = \frac{1}{a^n}$ diventarono comuni grazie a John Wallis e da Isaac Newton nella seconda metà del Seicento [@cajori1928].

L'idea della @sec:exp-zero-negative, scegliere un nuovo significato perché le vecchie proprietà continuino a valere, ritorna in tutta la matematica. Si chiama a volte principio di permanenza. L'hai già visto in S10, dove la regola $(-1)(-1) = 1$ era l'unica scelta che conserva la proprietà distributiva. Lo ritroverai in S18, dove $2^{1/2}$ riceve il significato $\sqrt{2}$.

## Dove porta

Nel Capitolo 2 calcoliamo con le radici quadrate, e nel Capitolo 3 le potenze $x^n$ di una lettera diventano i mattoni dei polinomi. Il grado di un polinomio è l'esponente più grande che compare, e la proprietà del prodotto $x^m x^n = x^{m+n}$ è il motivo per cui i gradi si sommano quando moltiplichiamo i polinomi.

In S18 l'esponente diventa un numero reale qualsiasi. Il libro dà prima un significato a $a^{1/n}$ e $a^{m/n}$ per $a > 0$, ancora una volta conservando la proprietà $\left(a^m\right)^n = a^{mn}$. Poi l'esponente diventa la variabile, e la funzione $x \mapsto 2^x$ descrive una crescita che raddoppia a intervalli di tempo uguali, come gli strati di un foglio piegato. I logaritmi annullano le potenze: il logaritmo di $10^n$ in base 10 è $n$, il numero che la @fig:exp-scale mostra sulla sua scala.

## Altri libri

Gelfand e Shen [@gelfand1993] trattano le potenze in poche pagine con molti problemi brevi; i loro problemi sulle ultime cifre delle potenze sono un ottimo complemento agli esercizi di questo capitolo. Rusczyk [@rusczyk2007] ha un lungo capitolo sulle potenze con problemi da gara più difficili. Jacobs [@jacobs1979] presenta le proprietà con molti esempi dalla scienza e dalla finanza. Il libro giapponese per la terza media [@kodaira1992b] usa le potenze dentro i calcoli con i polinomi, come fa il Capitolo 3.
