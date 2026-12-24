---
title: "Numeri dispari e numeri pari"
source: content/S20-sequences-and-series/03-gauss-sum/04-gau-odd.md
source_hash: "8922fc4e"
translator: agent
reviewed_by: ""
---

In S8 hai sommato i numeri dispari con i punti: $1 + 3 = 4$, $1 + 3 + 5 = 9$, $1 + 3 + 5 + 7 = 16$. Le somme sembravano numeri quadrati. Ora possiamo dimostrare che lo sono sempre, perché i numeri dispari formano una progressione aritmetica con ragione 2.

## La somma dei numeri dispari

I numeri dispari sono $1, 3, 5, 7, \dots$, e l'$n$-esimo numero dispari è $1 + (n - 1) \cdot 2 = 2n - 1$.

::: proposition prop:gau-odd (La somma dei primi $n$ numeri dispari)
Per ogni numero intero $n \ge 1$,
$$ 1 + 3 + 5 + \dots + (2n - 1) = n^2. $$
:::

::: proof
La somma è una serie aritmetica con $n$ termini, primo termine 1 e ultimo termine $2n - 1$. Per il @thm:gau-sum vale $\frac{n\left(1 + (2n - 1)\right)}{2} = \frac{n \cdot 2n}{2} = n^2$.
:::

La @fig:gau-gnomons (a) mostra il motivo con un disegno. Partiamo da un quadrato. Ogni numero dispari successivo è una forma a L che avvolge il quadrato precedente. La forma a L attorno a un quadrato di lato $k$ ha $k$ quadrati in alto, $k$ quadrati al lato e 1 quadrato nell'angolo: in tutto $2k + 1$ quadrati. Quindi ogni forma a L trasforma un quadrato nel quadrato successivo.

::: figure fig:gau-gnomons {fig=s20-gau-gnomons width=1}
(a) Le forme a L di 1, 3, 5, 7 e 9 quadrati riempiono un quadrato di lato 5, quindi $1 + 3 + 5 + 7 + 9 = 25$. (b) Le forme a L di 2, 4, 6 e 8 quadrati riempiono un rettangolo di 4 per 5, quindi $2 + 4 + 6 + 8 = 20$.
:::

## La somma dei numeri pari

I numeri pari $2, 4, 6, \dots, 2n$ sono il doppio dei numeri $1, 2, 3, \dots, n$. Quindi la loro somma è il doppio di un numero triangolare.

::: proposition prop:gau-even (La somma dei primi $n$ numeri pari)
Per ogni numero intero $n \ge 1$,
$$ 2 + 4 + 6 + \dots + 2n = n(n + 1). $$
:::

::: proof
Raccogliamo il fattore 2: $2 + 4 + \dots + 2n = 2(1 + 2 + \dots + n) = 2 \cdot \frac{n(n + 1)}{2} = n(n + 1)$, per la @prop:gau-first-n.
:::

Nella @fig:gau-gnomons (b) le forme a L dei numeri pari costruiscono rettangoli invece di quadrati. Il rettangolo di $k$ per $k + 1$ quadrati si trasforma nel rettangolo di $k + 1$ per $k + 2$ quadrati quando si aggiungono $2(k + 1)$ quadrati.

Le due somme si incastrano. I primi $2n$ numeri interi sono i primi $n$ numeri dispari e i primi $n$ numeri pari, quindi $n^2 + n(n + 1) = T_{2n}$. Verifica: $n^2 + n^2 + n = 2n^2 + n = \frac{2n(2n + 1)}{2}$.

## Numeri dispari a blocchi

La somma di un blocco di numeri dispari consecutivi è una differenza di due quadrati. Per esempio, $21 + 23 + \dots + 39$ è la somma dei primi 20 numeri dispari meno la somma dei primi 10, poiché 21 è l'11° numero dispari e 39 è il 20°. Quindi vale $20^2 - 10^2 = 300$.

Ecco una sorpresa. Metti i primi numeri dispari in blocchi che crescono di un numero alla volta:
$$ \frac{1}{3} = \frac{1 + 3}{5 + 7} = \frac{1 + 3 + 5}{7 + 9 + 11} = \frac{1 + 3 + 5 + 7}{9 + 11 + 13 + 15}. $$
Ogni frazione vale $\frac13$: per esempio, $\frac{4}{12}$ e $\frac{9}{27}$.

::: proposition prop:gau-third (Sempre un terzo)
Per ogni numero intero $n \ge 1$, la somma dei primi $n$ numeri dispari è un terzo della somma degli $n$ numeri dispari successivi.
:::

::: proof
I primi $n$ numeri dispari danno $n^2$, per la @prop:gau-odd. I primi $2n$ numeri dispari danno $(2n)^2 = 4n^2$. Quindi gli $n$ numeri dispari successivi danno $4n^2 - n^2 = 3n^2$, che è 3 volte $n^2$.
:::

::: example ex:gau-falling (Una pietra che cade)
Una pietra cade da ferma e trascuriamo la resistenza dell'aria. Nel primo secondo cade circa 4.9 m. In ogni secondo successivo cade 9.8 m in più rispetto al secondo precedente. Quindi le distanze dei secondi sono 4.9 m, 14.7 m, 24.5 m, 34.3 m, e così via: 4.9 m per i numeri dispari 1, 3, 5, 7.

Dopo $n$ secondi la pietra è caduta di $4.9 \cdot \left(1 + 3 + \dots + (2n - 1)\right) = 4.9n^2$ metri, per la @prop:gau-odd. Dopo 3 secondi questa quantità vale $4.9 \cdot 9 = 44.1$ m. La @fig:gau-falling mostra i primi 4 secondi. Per la @prop:gau-third, nei secondi 3 e 4 la pietra percorre il triplo della distanza dei secondi 1 e 2.
:::

::: figure fig:gau-falling {fig=s20-gau-falling width=0.85}
Una pietra cade da ferma. I punti la mostrano nei tempi 0, 1, 2, 3 e 4 secondi. A destra ci sono le distanze di ogni secondo, 4.9 m per 1, 3, 5 e 7. A sinistra ci sono le distanze dal punto di partenza, 4.9 m per 1, 4, 9 e 16.
:::

::: check chk:gau-odd
1. Calcola la somma dei primi 30 numeri dispari e la somma dei primi 30 numeri pari.
2. Calcola $51 + 53 + \dots + 99$ come differenza di due quadrati.
3. Quanta distanza ha percorso la pietra dell'@ex:gau-falling dopo 5 secondi? Quanta ne percorre nel quinto secondo?
4. Disegna la forma a L che trasforma un quadrato di lato 6 in un quadrato di lato 7. Quanti quadrati ha?
:::
