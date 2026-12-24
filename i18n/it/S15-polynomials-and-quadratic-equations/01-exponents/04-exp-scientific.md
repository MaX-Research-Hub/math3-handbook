---
title: Potenze di dieci e notazione scientifica
source: content/S15-polynomials-and-quadratic-equations/01-exponents/04-exp-scientific.md
source_hash: "cf47d7aa"
translator: agent
reviewed_by: ""
---

La distanza dalla Terra al Sole è circa 150 000 000 000 m. Un globulo rosso è largo circa 0.000 007 m. Numeri come questi sono difficili da leggere ed è facile perdere uno zero. Con le potenze di dieci li scriviamo come $1.5 \times 10^{11}$ m e $7 \times 10^{-6}$ m. L'esponente dice subito quanto è grande il numero.

## Potenze di dieci

Per la @def:exp-power, $10^n$ con $n \ge 1$ è 1 seguito da $n$ zeri. Per la @def:exp-zero e la @def:exp-negative, $10^0 = 1$ e $10^{-n} = \frac{1}{10^n}$, che è un decimale con $n$ cifre decimali: $10^{-1} = 0.1$, $10^{-2} = 0.01$ e $10^{-3} = 0.001$. Quindi la cifra 1 di $10^{-n}$ sta nella $n$-esima posizione dopo la virgola.

Per moltiplicare un decimale per $10^n$, sposta la virgola di $n$ posizioni verso destra. Per moltiplicare per $10^{-n}$, che equivale a dividere per $10^n$, spostala di $n$ posizioni verso sinistra. Per esempio, $3.7 \times 10^4 = 37\,000$ e $3.7 \times 10^{-4} = 0.000\,37$.

La @fig:exp-scale mostra lunghezze che vanno dalla dimensione di una molecola alla distanza dal Sole, su un'unica retta. Ogni passo lungo la retta moltiplica la lunghezza per 100.

::: figure fig:exp-scale {fig=s15-exp-scale width=1}
Lunghezze in metri, su una scala in cui ogni passo moltiplica per $10^2 = 100$. Una molecola d'acqua è larga circa $3 \times 10^{-10}$ m. Un globulo rosso è largo circa $7 \times 10^{-6}$ m. Un granello di sabbia misura circa $10^{-3}$ m, una persona $1.7$ m, un ponte lungo $10^{3}$ m, la Terra $1.3 \times 10^{7}$ m di diametro, e la distanza dal Sole è $1.5 \times 10^{11}$ m.
:::

## Notazione scientifica

::: definition def:exp-scientific (Notazione scientifica)
Un numero positivo è scritto in **notazione scientifica** quando ha la forma
$$ a \times 10^n, $$
dove $1 \le a < 10$ e $n$ è un numero intero.
:::

Ogni numero positivo ha esattamente una forma di questo tipo. Per trovarla, sposta la virgola finché alla sua sinistra c'è esattamente una cifra diversa da 0. Il numero ottenuto è $a$. Le posizioni di cui si sposta la virgola danno $n$: se si sposta verso sinistra $n$ è positivo, se si sposta verso destra $n$ è negativo. La @fig:exp-sci-line mostra dove si trova $a \times 10^n$: tra $10^n$ e $10^{n+1}$.

::: figure fig:exp-sci-line {fig=s15-exp-sci-line width=0.95}
I numeri da $10^4$ a $10^5$ su una retta dei numeri. Il numero $3.2 \times 10^4 = 32\,000$ sta tra $10^4$ e $10^5$, a $3.2$ dei dieci passi uguali di $10^4$. Ogni numero $a \times 10^4$ con $1 \le a < 10$ sta in questa parte della retta.
:::

::: example ex:exp-write-sci
(a) $150\,000\,000\,000 = 1.5 \times 10^{11}$: la virgola si sposta di 11 posizioni verso sinistra.

(b) $0.000\,007 = 7 \times 10^{-6}$: la virgola si sposta di 6 posizioni verso destra.

(c) $40.3 = 4.03 \times 10^1$ e $8 = 8 \times 10^0$.

(d) $0.052 = 5.2 \times 10^{-2}$.
:::

::: example ex:exp-not-sci
L'espressione $15 \times 10^{10}$ ha lo stesso valore di $1.5 \times 10^{11}$, ma non è in notazione scientifica, perché $15 \ge 10$. Anche $0.7 \times 10^{-5}$ non lo è, perché $0.7 < 1$. In notazione scientifica è $7 \times 10^{-6}$.
:::

::: proposition prop:exp-sci-unique (La notazione scientifica è unica)
Ogni numero positivo $x$ ha esattamente una forma $x = a \times 10^n$ con $1 \le a < 10$ e $n$ numero intero.
:::

::: proof
Dimostriamo che una forma di questo tipo è al massimo una. Supponi che $x = a \times 10^n = b \times 10^m$, con $1 \le a, b < 10$, e supponi $n < m$. Allora $m - n \ge 1$, e per il @thm:exp-laws-integers si ha $a = b \times 10^{m-n} \ge 1 \times 10 = 10$. Questo è falso, perché $a < 10$. Allo stesso modo è falso che $m < n$. Quindi $m = n$, e allora $a = b$. Che ce ne sia almeno una lo abbiamo visto sopra: spostiamo la virgola di $x$ finché alla sua sinistra c'è una sola cifra diversa da 0.
:::

## Calcoli con la notazione scientifica

Per moltiplicare o dividere numeri in notazione scientifica, trattiamo separatamente i numeri $a$ e le potenze di dieci, grazie alla proprietà commutativa e alle [[laws-of-exponents|proprietà delle potenze]]. Alla fine rimettiamo il risultato in notazione scientifica.

::: example ex:exp-sci-product
La luce viaggia a circa $3 \times 10^8$ m/s. Quanto tempo impiega ad arrivare dal Sole alla Terra, che dista $1.5 \times 10^{11}$ m?
$$ \frac{1.5 \times 10^{11}}{3 \times 10^8} = \frac{1.5}{3} \times 10^{11 - 8} = 0.5 \times 10^3 = 500. $$
Quindi la luce impiega circa 500 s, un po' più di 8 minuti. In notazione scientifica, $500 = 5 \times 10^2$.
:::

::: example ex:exp-sci-cells
Il sangue di un adulto contiene circa $2.5 \times 10^{13}$ globuli rossi. Ciascuno è largo circa $7 \times 10^{-6}$ m. Se li metti in fila, uno accanto all'altro, quanto è lunga la fila?
$$ \left(2.5 \times 10^{13}\right) \times \left(7 \times 10^{-6}\right) = (2.5 \times 7) \times 10^{13 - 6} = 17.5 \times 10^7 = 1.75 \times 10^8 \text{ m}. $$
Cioè $175\,000$ km, più di quattro volte la circonferenza della Terra.
:::

::: example ex:exp-sci-sum
Per sommare numeri in notazione scientifica, prima scrivili con la stessa potenza di dieci:
$$ 3.2 \times 10^5 + 4 \times 10^4 = 3.2 \times 10^5 + 0.4 \times 10^5 = 3.6 \times 10^5. $$
Le proprietà delle potenze non servono per le somme. Serve la proprietà distributiva.
:::

::: pitfall pit:exp-sci-add-exponents (Somma di numeri in notazione scientifica)
$2 \times 10^3 + 3 \times 10^3$ è $5 \times 10^3$, non $5 \times 10^6$. Gli esponenti si sommano solo in un prodotto: $\left(2 \times 10^3\right) \times \left(3 \times 10^3\right) = 6 \times 10^6$.
:::

Anche una calcolatrice mostra i numeri grandi e quelli piccoli vicino a 0 in notazione scientifica, spesso come 1.5E11. La E significa «per dieci elevato a». Non leggere 1.5E11 come $1.5^{11}$, che vale circa 86.5.

## Arrotondamento

I numeri misurati non sono esatti. Quando scriviamo la distanza dal Sole come $1.5 \times 10^{11}$ m, diciamo che la distanza è più vicina a $150\,000\,000\,000$ m che a $140\,000\,000\,000$ m o $160\,000\,000\,000$ m. Le cifre di $a$ sono le cifre di cui ci fidiamo. In un prodotto di numeri misurati, tieni tante cifre quante ne ha il fattore meno preciso, e arrotonda alla fine. Nell'@ex:exp-sci-cells i fattori hanno due cifre e una cifra, quindi al posto di $1.75 \times 10^8$ m è meglio rispondere «circa $2 \times 10^8$ m».

::: check chk:exp-scientific
1. Scrivi in notazione scientifica: $93\,000\,000$, $0.000\,48$ e $602$.
2. Scrivi come decimale: $4.1 \times 10^{-3}$ e $7.25 \times 10^{5}$.
3. Calcola e scrivi in notazione scientifica: $\left(4 \times 10^{6}\right) \times \left(5 \times 10^{-9}\right)$ e $\frac{9 \times 10^{4}}{3 \times 10^{7}}$.
4. Qual è maggiore, $3 \times 10^{-4}$ o $9 \times 10^{-5}$?
:::
