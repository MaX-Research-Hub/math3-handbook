---
title: "Dimezzamento e decadimento"
source: content/S18-exponentials-and-logarithms/01-doubling/03-dbl-halving.md
source_hash: "8c022892"
translator: agent
reviewed_by: ""
---

Taglia a metà un quadrato di carta, poi taglia a metà una delle due parti, e continua così. I pezzi hanno aree $\frac12, \frac14, \frac18, \dots$ del quadrato. Ogni taglio moltiplica l'area per $\frac12$. Un fattore compreso tra 0 e 1 fa diminuire una quantità, e la regola della @sec:dbl-growth-factor resta valida.

## Fattore di decadimento

::: definition def:dbl-decay (Decadimento per un fattore fisso)
Una quantità con valori $Q_0, Q_1, Q_2, \dots$ decade del fattore fisso $b$, con $0 < b < 1$, quando $Q_{n+1} = b \cdot Q_n$ per ogni $n$. Il numero $b$ è il **fattore di decadimento**. I valori sono $Q_n = a \cdot b^n$, dove $a = Q_0$ è il valore iniziale, e si dice che la quantità mostra un **decadimento esponenziale**.
:::

La dimostrazione della formula $Q_n = a \cdot b^n$ è identica a quella della @prop:dbl-formula, parola per parola: non usa $b > 1$. Allo stesso modo, una diminuzione del $p$ % a ogni passo dà il fattore di decadimento $1 - \frac{p}{100}$, il moltiplicatore di una [[percent-decrease|diminuzione percentuale]].

La @fig:dbl-halving mostra il quadrato dimezzato. Mostra anche la somma dei raddoppi della @sec:dbl-chessboard in una nuova forma: $\frac12 + \frac14 + \dots + \frac{1}{2^n} = 1 - \frac{1}{2^n}$. L'@exr:dbl-half-sum chiede una dimostrazione.

::: figure fig:dbl-halving {fig=s18-dbl-halving width=0.6}
Un quadrato di lato 1 tagliato a metà più volte. I pezzi hanno aree $\frac12, \frac14, \frac18, \frac{1}{16}, \frac{1}{32}$ e $\frac{1}{64}$. Il pezzo che resta dopo sei tagli ha anch'esso area $\frac{1}{64}$, quindi i sei pezzi riempiono tutto il quadrato tranne $\frac{1}{64}$.
:::

::: example ex:dbl-medicine
Un paziente assume 200 mg di un medicinale. Ogni ora il corpo elimina il 30% del medicinale presente. Quanto ne resta dopo 1, 2 e 5 ore?

Il fattore di decadimento è $b = 1 - 0.3 = 0.7$, quindi dopo $n$ ore restano $200 \cdot 0.7^n$ mg. Dopo 1 ora sono 140 mg, dopo 2 ore 98 mg, e dopo 5 ore $200 \cdot 0.7^5 = 200 \cdot 0.16807 \approx 33.6$ mg. La @fig:dbl-medicine mostra le quantità.
:::

::: figure fig:dbl-medicine {fig=s18-dbl-medicine width=0.8}
Il medicinale dell'@ex:dbl-medicine: $200 \cdot 0.7^n$ mg dopo $n$ ore, per $n = 0, 1, \dots, 8$. I punti si avvicinano sempre più all'asse del tempo, ma non lo raggiungono mai. La linea tratteggiata è il livello di 20 mg, che la quantità attraversa tra 6 e 7 ore.
:::

## Mai zero, ma sotto qualsiasi livello

Una quantità che decade per un fattore fisso non raggiunge mai 0. Se $a > 0$ e $b > 0$, allora $a \cdot b^n$ è un prodotto di numeri positivi, quindi è positivo. Ma può restare sempre sopra un certo livello, per esempio sopra l'1% del valore iniziale? Per il dimezzamento, la risposta è no.

::: proposition prop:dbl-halving-small (Il dimezzamento scende sotto qualsiasi livello)
Per ogni numero intero $n \ge 0$ si ha $2^n \ge n + 1$, e quindi $\left(\frac12\right)^n \le \frac{1}{n + 1}$. Per ogni numero positivo $\varepsilon$, esiste un passo $n$ tale che $\left(\frac12\right)^n < \varepsilon$.
:::

::: proof
Per la @prop:dbl-sum, $2^n = 1 + \left(1 + 2 + \dots + 2^{n-1}\right)$ per $n \ge 1$. Ciascuno degli $n$ termini tra parentesi è maggiore o uguale a 1, quindi $2^n \ge 1 + n$. Per $n = 0$ entrambi i membri valgono 1. Passando ai reciproci di numeri positivi la disuguaglianza cambia verso, quindi $\left(\frac12\right)^n = \frac{1}{2^n} \le \frac{1}{n + 1}$.

Ora sia $\varepsilon > 0$. Scegliamo un numero intero $n$ con $n + 1 > \frac{1}{\varepsilon}$. Allora $\frac{1}{n + 1} < \varepsilon$, quindi $\left(\frac12\right)^n < \varepsilon$.
:::

Il limite $\frac{1}{n + 1}$ è debole, ma basta per la dimostrazione. I valori veri diminuiscono molto più rapidamente: $\left(\frac12\right)^{10} = \frac{1}{1024}$, mentre il limite dà solo $\frac{1}{11}$. La @sec:dbl-linear dimostra lo stesso fatto per ogni fattore di decadimento compreso tra 0 e 1.

::: pitfall pit:dbl-down-up (Giù del 20%, poi su del 20%)
Un prezzo di 100 diminuisce del 20% e poi aumenta del 20%. È di nuovo 100? No. I fattori sono $0.8$ e $1.2$, quindi il prezzo è $100 \cdot 0.8 \cdot 1.2 = 96$. L'aumento del 20% si calcola sul prezzo più basso, 80. Per annullare un fattore di decadimento $b$, si moltiplica per $\frac{1}{b}$: qui $\frac{1}{0.8} = 1.25$, un aumento del 25%.
:::

::: check chk:dbl-halving
1. Un'auto perde il 15% del suo valore ogni anno. Il valore attuale è 12 000. Scrivi il suo valore dopo $n$ anni.
2. La riga 81, 54, 36, 24 è un decadimento per un fattore fisso? Indica la regola.
3. Dopo quanti dimezzamenti una quantità è minore di $\frac{1}{1000}$ del valore iniziale?
4. Un prezzo diminuisce del 50%. Di che percentuale deve aumentare per tornare al valore iniziale?
:::
