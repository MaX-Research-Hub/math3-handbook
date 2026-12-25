---
title: Valore assoluto
source: content/S10-integers-and-rational-numbers/02-opposites-absolute-value/02-absolute-value.md
source_hash: "59be0c60"
translator: agent
reviewed_by: ""
---

Un uccello vola 12 m sopra il mare e un sub si trova 12 m sotto la superficie. Le loro quote sono $12$ m e $-12$ m. Ma se ti chiedi «quanto dista ciascuno dalla superficie?», la risposta è 12 m per entrambi. Un tassista che va 5 km a est o 5 km a ovest si fa pagare lo stesso. Spesso ci serve solo la distanza da 0, non la parte. Quale numero dà questa distanza?

## Distanza da 0

Una distanza non è mai negativa. Conta le unità tra due punti e non tiene conto della direzione. La distanza di un numero da 0 ha un nome suo.

::: definition def:opp-absolute-value (Valore assoluto) {lean="none: school language for the absolute value as a distance on the line; Lean has abs"}
Il **valore assoluto** di un numero è la sua distanza da 0 sulla retta dei numeri. Scriviamo il valore assoluto di un numero $a$ come $\lvert a \rvert$, con una barra verticale da ogni parte.
:::

La @fig:opp-distance mostra tre valori assoluti. Il numero $-5$ dista 5 unità da 0, quindi $\lvert -5 \rvert = 5$. Il numero $5$ dista anch'esso 5 unità da 0, quindi $\lvert 5 \rvert = 5$. Il numero $-2.5$ dista 2.5 unità da 0, quindi $\lvert -2.5 \rvert = 2.5$.

::: figure fig:opp-distance {fig=s10-opp-distance width=1}
Il valore assoluto come distanza da 0. I numeri $-5$ e $5$ distano entrambi 5 unità da 0, quindi $\lvert -5 \rvert = \lvert 5 \rvert = 5$. Il numero $-2.5$ dista 2.5 unità da 0, quindi $\lvert -2.5 \rvert = 2.5$.
:::

::: example ex:opp-abs (Valori assoluti)
1. $\lvert 7 \rvert = 7$ e $\lvert -7 \rvert = 7$.
2. $\lvert -0.3 \rvert = 0.3$.
3. $\lvert -\tfrac{5}{6} \rvert = \tfrac{5}{6}$.
4. $\lvert 0 \rvert = 0$, perché la distanza di 0 da sé stesso è 0.
5. Il sub a $-12$ m dista $\lvert -12 \rvert = 12$ m dalla superficie.
:::

::: example ex:opp-abs-non (Un controesempio)
È vero che $\lvert -5 \rvert = -5$? No. Una distanza non può essere negativa. Il numero $-5$ dista 5 unità da 0, quindi $\lvert -5 \rvert = 5$. Le barre non copiano il numero; chiedono la sua distanza da 0.
:::

## Regole del valore assoluto

Dal disegno della retta dei numeri si ricavano subito tre regole.

::: proposition prop:opp-abs-rules (Regole del valore assoluto)
1. Per ogni numero $a$, $\lvert a \rvert \ge 0$, e $\lvert a \rvert = 0$ solo quando $a = 0$.
2. Un numero e il suo opposto hanno lo stesso valore assoluto: $\lvert -a \rvert = \lvert a \rvert$.
3. Se $a$ è positivo o 0, allora $\lvert a \rvert = a$. Se $a$ è negativo, allora $\lvert a \rvert = -a$, cioè l'opposto di $a$.
:::

::: proof
1. Una distanza conta unità, quindi è 0 o più. L'unico punto che dista 0 da 0 è 0 stesso.
2. L'opposto $-a$ dista da 0 quanto $a$, per la definizione di opposto. Quindi i due valori assoluti sono uguali.
3. Un numero $a$ che è positivo o 0 si trova $a$ unità a destra di 0, quindi la sua distanza da 0 è $a$. Un numero negativo $a$ si trova a sinistra di 0. Il suo opposto $-a$ è positivo e ha la stessa distanza da 0, per la regola 2. Quindi $\lvert a \rvert = \lvert -a \rvert = -a$.
:::

La regola 3 sembra strana a prima vista: come può $\lvert a \rvert = -a$ essere positivo? Ricorda il riquadro «Attenzione» della @sec:opposites. Quando $a$ è negativo, $-a$ è positivo. Per esempio, se $a = -6$, allora $-a = 6$, e $\lvert -6 \rvert = 6$.

::: example ex:opp-abs-method (Lavorare con barre e trattini)
Calcola $-\lvert -9 \rvert$.

Passo 1. Lavora prima dentro le barre. Il numero $-9$ dista 9 unità da 0, quindi $\lvert -9 \rvert = 9$.

Passo 2. Occupati del trattino davanti alle barre. Significa «l'opposto di». L'opposto di $9$ è $-9$.

Passo 3. Scrivi la risposta. $-\lvert -9 \rvert = -9$. Le barre hanno reso il numero positivo, e poi il trattino lo ha reso di nuovo negativo.
:::

 Allo stesso modo, $\lvert -(-4) \rvert = \lvert 4 \rvert = 4$, e $-\lvert 4 \rvert = -4$. Fai prima quello che sta dentro, come con le parentesi.

::: pitfall pit:opp-remove-sign (Le barre non sono una gomma)
«Il valore assoluto toglie il meno» è un modo breve di dire la regola 3, ma porta a errori. Porta a scrivere $-\lvert -4 \rvert = 4$, che è sbagliato: il trattino fuori dalle barre non è dentro, quindi le barre non lo toccano. Pensa alla distanza: $\lvert -4 \rvert$ è 4, e il suo opposto è $-4$.
:::

::: check chk:opp-absolute-value
1. Calcola $\lvert -11 \rvert$, $\lvert 0.75 \rvert$, $\lvert -\tfrac{1}{8} \rvert$ e $\lvert 0 \rvert$.
2. Calcola $-\lvert -3 \rvert$ e $\lvert -(-3) \rvert$.
3. Un ascensore si trova al piano $-4$. Quanti piani dista dal piano 0?
4. Esiste un numero il cui valore assoluto sia $-2$? Spiega.
:::
