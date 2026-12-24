---
title: Costi, ricavi e punto di pareggio
source: content/S14-linear-functions/10-cheaper-plan/03-mdl-profit.md
source_hash: "8b64c079"
translator: agent
reviewed_by: ""
---

Hoa fa braccialetti da vendere a una fiera scolastica. Gli utensili e le perline iniziali costano 120. Il filo e le perline per ogni braccialetto costano altri 3, e Hoa vende ogni braccialetto a 8. Quanti braccialetti deve vendere per cominciare a guadagnare?

## Costi e ricavi

Per $n$ braccialetti, il suo costo è $C = 3n + 120$ e il suo ricavo è $R = 8n$. Entrambi sono modelli lineari. Il costo ha la parte fissa 120 e il tasso 3. Il ricavo ha il valore iniziale 0 e il tasso 8. Hoa è in perdita finché il costo è maggiore del ricavo, e guadagna quando il ricavo è maggiore.

::: definition def:mdl-break-even (Punto di pareggio) {lean="none: the school name for the common point of the graph of a cost model and the graph of an income model"}
Il **punto di pareggio** di un modello di costo e un modello di ricavo è il punto in cui le loro rette si intersecano. La sua prima coordinata è il numero di articoli per cui il ricavo è uguale al costo, e la sua seconda coordinata è il loro valore comune.
:::

Quindi il punto di pareggio è la soluzione del sistema $y = 3n + 120$, $y = 8n$, come nel Capitolo 6. Il metodo di sostituzione, come nel Capitolo 7, dà $8n = 3n + 120$, quindi $5n = 120$ e $n = 24$. Il punto di pareggio è $(24, 192)$. La @fig:mdl-profit mostra le due rette.

::: figure fig:mdl-profit {fig=s14-mdl-profit width=0.65}
Il costo $C = 3n + 120$ e il ricavo $R = 8n$ per $n$ braccialetti. Si intersecano nel punto di pareggio $(24, 192)$. A sinistra la retta del costo è più alta, e la distanza tra le rette è una perdita. A destra la retta del ricavo è più alta, e la distanza è un guadagno.
:::

## Il modello del guadagno

Il guadagno è il ricavo meno il costo. Per Hoa è $P = 8n - (3n + 120) = 5n - 120$. Ogni braccialetto porta $8 - 3 = 5$ in più di quanto costa, ma prima bisogna recuperare il costo fisso 120.

::: proposition prop:mdl-profit (Il numero di pareggio)
Un venditore ha il costo fisso $F$, il costo $c$ per ogni articolo e il prezzo $p$ per ogni articolo, con $p > c$. Allora il guadagno per $n$ articoli è
$$P = (p - c)n - F.$$
Il guadagno è 0 per $n = \frac{F}{p - c}$, negativo per un numero minore di articoli e positivo per un numero maggiore.
:::

::: proof
Il ricavo è $pn$ e il costo è $cn + F$. Per la @prop:mdl-sum, il guadagno è $pn - (cn + F) = (p - c)n - F$. Il guadagno è 0 quando $(p - c)n = F$, cioè quando $n = \frac{F}{p - c}$, poiché $p - c \neq 0$. Applica il @thm:mdl-cheaper, dove il ricavo è il modello con il tasso maggiore $p$: il ricavo è minore del costo per un numero minore di articoli e maggiore del costo per un numero maggiore.
:::

Il numero $p - c$ è la somma che ogni articolo aggiunge al guadagno. Quindi il numero di pareggio è il costo fisso diviso per questa somma.

::: example ex:mdl-bracelets (I braccialetti di Hoa)
Qui $F = 120$, $c = 3$ e $p = 8$. Il numero di pareggio è $\frac{120}{8 - 3} = 24$. Se Hoa vende 30 braccialetti, il suo guadagno è $5 \times 30 - 120 = 30$. Se ne vende 20, il suo guadagno è $5 \times 20 - 120 = -20$, una perdita di 20.
:::

::: example ex:mdl-no-profit (Un controesempio: un prezzo troppo basso)
Bao vende braccialetti con gli stessi costi di Hoa, ma a 3 ciascuno. Ogni braccialetto rende esattamente quanto costa, quindi $p - c = 0$ e la proposizione non si applica. Il suo guadagno è $3n - (3n + 120) = -120$ per ogni $n$. La retta del ricavo $y = 3n$ è parallela alla retta del costo, e non si intersecano mai. Con un prezzo minore di 3 la perdita aumenterebbe addirittura a ogni braccialetto. Non esiste un punto di pareggio.
:::

## Articoli interi

Il numero di pareggio spesso non è un numero intero. Un venditore non può vendere una frazione di un articolo, quindi la risposta è il numero intero successivo.

::: example ex:mdl-juice (Il succo di frutta alla fiera)
Una classe vende bicchieri di succo di frutta. I tavoli e le caraffe costano 100, il succo per ogni bicchiere costa 2, e un bicchiere si vende a 5. Quanti bicchieri deve vendere la classe per guadagnare?

Passo 1. Il guadagno per $n$ bicchieri è $P = (5 - 2)n - 100 = 3n - 100$.

Passo 2. Il guadagno è 0 per $n = \frac{100}{3} = 33\tfrac{1}{3}$.

Passo 3. Il numero di bicchieri è un numero intero. Per $n = 33$ il guadagno è $99 - 100 = -1$, una perdita. Per $n = 34$ è $102 - 100 = 2$.

Quindi la classe deve vendere almeno 34 bicchieri.
:::

::: pitfall pit:mdl-round (Arrotondare per difetto)
Minh trova il numero di pareggio $33\tfrac{1}{3}$ e risponde 33 bicchieri. Ma con 33 bicchieri la classe perde ancora 1. Quando il numero di pareggio non è intero, arrotonda per eccesso: il guadagno è positivo solo dopo il numero di pareggio. Verifica la risposta e il numero intero che la precede.
:::

::: check chk:mdl-profit
1. Un negozio ha il costo fisso 200. Ogni articolo gli costa 6, e lo vende a 10 ciascuno. Trova il punto di pareggio.
2. Scrivi il modello del guadagno del negozio nella Domanda 1, e trova il guadagno per 80 articoli.
3. Un venditore ha il costo fisso 50, il costo 4 per ogni articolo, e il prezzo 7. Quanti articoli deve vendere per guadagnare?
4. Una sala concerti costa 3000 per l'affitto. Ogni biglietto si vende a 15, senza altri costi. La sala ha 150 posti. Il concerto può raggiungere il pareggio? Spiega perché.
:::
