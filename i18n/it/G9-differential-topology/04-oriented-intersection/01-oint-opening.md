---
title: Segni che si cancellano
source: content/G9-differential-topology/04-oriented-intersection/01-oint-opening.md
source_hash: "3dc97071"
translator: agent
reviewed_by: ""
---

Una parità dimentica gran parte di un numero. Il numero di intersezioni della @fig:oint-opening è $2$ a sinistra e $3$ a destra, e il Capitolo 3 conserva solo «pari» e «dispari». Questa sezione mostra su esempi piccoli che cosa aggiunge un segno.

## Una retta e una curva

Sia $X$ una curva chiusa nel piano che percorre i punti $(x(t), y(t))$, e sia $Z$ la retta $x = 0$. Supponi che $x'(t) \neq 0$ in ogni intersezione. Dai a un'intersezione il segno $+1$ se $x$ cresce lì e $-1$ se $x$ decresce. Tra due intersezioni che si susseguono lungo $X$ la funzione $x$ mantiene il suo segno, quindi le due intersezioni hanno segni diversi. La curva si chiude, così i segni $+1$ e $-1$ compaiono lo stesso numero di volte. La somma è $0$ per ogni curva chiusa nel piano.

Sul toro $\mathbb{R}^2/\mathbb{Z}^2$ sia $Z$ il meridiano $x = 0$. Segui una curva chiusa e lascia che $x$ cresca oltre $1$ al posto di un salto. Un'intersezione con segno $+1$ porta ora $x$ oltre l'intero successivo, e un'intersezione con segno $-1$ lo riporta indietro. Così la somma dei segni è il numero di giri della curva nella direzione di $x$. Può essere qualunque intero, e una deformazione non lo cambia. La parità del Capitolo 3 è solo il suo resto modulo $2$: non può vedere la differenza tra una curva con due giri e una senza giri.

## Tre interi della stessa specie

*Un campo vettoriale.* Prendi il campo del piano $v(z) = z^2$, con numeri complessi per i punti e per le frecce. Quando $z$ percorre una volta la circonferenza unitaria, la freccia $v(z)$ compie due giri. Ora cambia il campo in $v(z) = z^2 - \varepsilon$ con un piccolo $\varepsilon > 0$. Sulla circonferenza unitaria questa è una piccola variazione, e le frecce compiono ancora due giri. L'unico zero è diventato i due zeri $\pm \sqrt{\varepsilon}$, e vicino a ognuno di essi le frecce compiono un giro. Per il campo $v(x, y) = (x^2 - \varepsilon, y)$ le frecce sulla circonferenza unitaria non compiono un giro completo. Ci sono di nuovo due zeri, e i loro giri sono $+1$ e $-1$. Per $\varepsilon < 0$ questo campo non ha alcuno zero.

*Un'applicazione.* L'applicazione $z \mapsto z^2$ della circonferenza unitaria ricopre ogni punto due volte, e tutte e due le volte in verso positivo. Un'applicazione che va avanti, indietro e di nuovo avanti ricopre alcuni punti tre volte. Se una copertura in verso negativo conta $-1$, la somma è la stessa per tutti i punti. Questo è il grado dell'applicazione.

*Una coppia di curve.* Due curve chiuse nello spazio in generale non si incontrano. Ma una di esse limita un disco, forse con intersezioni con se stessa, e l'altra curva attraversa questo disco. Conta i passaggi con i segni. La Sezione 4.8 dimostra che la somma non dipende dal disco, e che è un integrale sulle due curve.

In tutti e tre i casi un'equazione ha un numero finito di soluzioni, ognuna con un segno. Quando i dati si muovono, le soluzioni appaiono e scompaiono a coppie con segni opposti. Così la somma resta. Le prossime due sezioni rendono questo preciso per ogni varietà.

## Che cosa costano i segni

I segni richiedono orientazioni. Nel piano abbiamo detto «da sinistra a destra», e questo richiede una direzione di $Z$ e un'orientazione del piano. Fai girare un'intersezione una volta lungo l'asse centrale di un nastro di Möbius, e sinistra e destra si scambiano. Così lì abbiamo solo la parità. Un intero della stessa specie riappare in un caso: in uno zero di un campo vettoriale su $M$, il punto e la freccia vivono nello stesso spazio tangente $T_pM$. Un cambio di orientazione cambia tutti e due, e il segno resta. Ecco perché il @thm:oint-poincare-hopf qui sotto vale per ogni varietà chiusa, orientata o meno.

::: check chk:oint-opening
1. Una curva chiusa nel piano privato dell'origine incontra l'asse $x$ positivo cinque volte, quattro volte verso l'alto e una volta verso il basso. Quante volte aggira l'origine?
2. La parità del Capitolo 3 può distinguere i campi $z^2$ e $(x^2, y)$ vicino a $0$? Può farlo il numero di giri?
3. Il campo $z^2 - \varepsilon$ ha due zeri per ogni piccolo $\varepsilon \neq 0$, positivo o negativo. Il campo $(x^2 - \varepsilon, y)$ non ne ha alcuno per $\varepsilon < 0$. Perché questo non è in contraddizione con un conteggio che non cambia?
:::
