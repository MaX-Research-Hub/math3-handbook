---
title: Una nota per gli insegnanti
source: content/S23-vectors-and-complex-numbers/00-front/03-s23-for-teachers.md
source_hash: "8ff6980c"
translator: agent
reviewed_by: ""
---

Questo libro è destinato agli studenti degli ultimi due anni di scuola. Presuppone la trigonometria di S19 e le successioni e l'induzione di S20, e prepara S24, *Precalcolo*, e i primi corsi universitari di algebra lineare, geometria e analisi. Gli studenti leggono il testo in autonomia. Le dimostrazioni sono complete e gli esercizi vanno dall'applicazione diretta ai problemi più difficili.

## Che cosa insegna il libro

Il libro sviluppa due idee. Un vettore è una grandezza con un modulo e una direzione, che si somma mettendo le frecce una in coda all'altra. Un numero complesso è un punto del piano, che si somma come un vettore e in più si moltiplica. I Capitoli da 1 a 5 costruiscono i vettori a partire dai moti del piano, e poi introducono le componenti, il prodotto scalare e le equazioni di rette e piani. I Capitoli da 6 a 11 costruiscono i numeri complessi a partire dall'equazione $i^2 = -1$, li collocano nel piano e mostrano che un prodotto ruota e dilata. La formula di De Moivre e le radici dell'unità seguono da questa rappresentazione.

Due risultati contano più degli altri. Il primo è la formula $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$ del Capitolo 3. La formula collega l'algebra delle componenti alla geometria di lunghezze e angoli, e il libro la dimostra a partire dal teorema del coseno. Il secondo è la regola del Capitolo 8 secondo cui i moduli si moltiplicano e gli argomenti si sommano. Il libro la dimostra a partire dalle formule di addizione di S19. Il Capitolo 11 enuncia il teorema fondamentale dell'algebra e mostra con le figure il ragionamento dell'avvolgimento. La sua dimostrazione completa richiede fatti sulle funzioni continue che verranno dimostrati nei volumi successivi, e il testo indica dove entrano in gioco.

## Quattro difficoltà abituali

### Un vettore confuso con un punto

Gli studenti scrivono $A = (1, 2)$ e $\overrightarrow{AB} = (3, -4)$, e poi sommano punti come se fossero vettori, oppure dicono che un vettore «parte da $A$». Il libro tiene distinte le due nozioni: un punto ha una posizione, e un vettore è un moto che si può eseguire da qualsiasi punto. Il vettore posizione $\overrightarrow{OA}$ lega un punto a un vettore, e il libro nomina sempre l'origine $O$. Chiedi agli studenti di dire, per ogni simbolo, se è un punto o un vettore.

### Il prodotto scalare preso per un vettore

Il prodotto scalare di due vettori è un numero. Gli studenti che lo incontrano dopo la somma e il multiplo scalare dei vettori scrivono spesso $\mathbf{u} \cdot \mathbf{v} = (u_1 v_1, u_2 v_2)$, oppure calcolano $(\mathbf{u} \cdot \mathbf{v})\,\mathbf{w}$ e $\mathbf{u}\,(\mathbf{v} \cdot \mathbf{w})$ come se fossero uguali. Il Capitolo 3 parte dal lavoro in fisica, dove il risultato è un numero senza direzione. Un'abitudine utile è dire ad alta voce il tipo di ogni espressione: vettore, oppure numero.

### $\sqrt{-4} \cdot \sqrt{-9}$ calcolato come $\sqrt{36}$

La regola $\sqrt{a}\sqrt{b} = \sqrt{ab}$ è vera per $a, b \ge 0$ e falsa per i numeri negativi: $\sqrt{-4} \cdot \sqrt{-9} = 2i \cdot 3i = -6$. Gli studenti che hanno imparato la regola come una legge dell'algebra la applicano ovunque. Il Capitolo 6 definisce $\sqrt{-a}$ come $i\sqrt{a}$ per $a > 0$ e contiene un riquadro «Attenzione» su questo errore. Chiedi agli studenti di scrivere prima ogni radice quadrata di un numero negativo come multiplo di $i$.

### L'intervallo dell'argomento

L'argomento principale in questo libro sta in $(-\pi, \pi]$, come in Mathlib e nella maggior parte delle calcolatrici. Alcuni libri di testo usano $[0, 2\pi)$, e gli studenti che hanno imparato l'altro intervallo daranno risposte diverse. Un secondo errore è prendere l'angolo $\arctan\frac{b}{a}$ nel quadrante sbagliato: l'argomento di $-1 - i$ è $-\frac{3\pi}{4}$, non $\frac{\pi}{4}$. Un terzo è credere che $\arg(zw) = \arg z + \arg w$ valga sempre per gli argomenti principali. Il Capitolo 8 contiene un riquadro «Attenzione» ed esercizi su tutti e tre i punti. Chiedi agli studenti di disegnare il punto prima di nominarne l'argomento.

## Come usare il libro in un corso

- Le due metà possono essere insegnate in qualsiasi ordine, oppure in parallelo, perché il Capitolo 6 non usa i Capitoli da 1 a 5. Il Capitolo 7 ha bisogno di entrambe le metà.
- Il Capitolo 5 sullo spazio e il Capitolo 11 sul teorema fondamentale possono essere abbreviati in un corso breve. La verifica di tappa ha una sola domanda per ciascuno.
- Gli esercizi a quattro stelle e i progetti «Parliamone» sono adatti agli studenti più forti e ai gruppi di matematica. Molti di essi provengono da Coxeter e Greitzer [@coxeter1967] e da Andreescu e Andrica [@andreescu2005].
- I riquadri «In Lean» danno il nome di ogni teorema nella libreria Lean del libro. Gli studenti che sanno programmare possono leggere gli enunciati, senza dover leggere le dimostrazioni.

## Le fonti

L'approccio ai vettori tramite le coordinate segue Gelfand, Glagoleva e Kirillov [@gelfand1990]. Il trattamento dei numeri complessi, e molti dei problemi, segue Andreescu e Andrica [@andreescu2005]. Rusczyk [@rusczyk2009] tratta gli stessi argomenti per studenti forti, con più problemi. Stillwell [@stillwell2010] e Crowe [@crowe1967] raccontano la storia: come i numeri complessi nacquero dalle equazioni di terzo grado, e come da questi, nel XIX secolo, nacquero i vettori.
