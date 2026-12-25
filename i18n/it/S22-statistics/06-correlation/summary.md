---
title: Riepilogo
source: content/S22-statistics/06-correlation/summary.md
source_hash: "9e4b92c9"
translator: agent
reviewed_by: ""
---

1. Un grafico a dispersione delle coppie $(x_i, y_i)$ mostra la direzione, la forma e l'intensità di un'associazione. In un'associazione positiva, valori grandi di $x$ corrispondono a valori grandi di $y$. In un'associazione negativa, valori grandi di $x$ corrispondono a valori piccoli di $y$.
2. Il coefficiente di correlazione è la media dei prodotti dei punteggi z, $r = \frac{1}{n} \sum z_{x,i} z_{y,i}$. Una seconda formula è $r = \frac{\frac{1}{n} \sum x_i y_i - \bar{x}\bar{y}}{\sigma_x \sigma_y}$. Il numero $r$ non ha unità di misura.
3. Vale sempre $-1 \le r \le 1$. Si ha $r = 1$ esattamente quando i punti stanno su una retta crescente, e $r = -1$ esattamente quando stanno su una retta decrescente.
4. Un cambio di unità non modifica $r$, tranne quando il fattore è negativo, nel qual caso ne cambia il segno. Scambiare $x$ e $y$ non modifica $r$. Il valore di $r$ non è la pendenza della nuvola di punti.
5. Il numero $r$ misura solo la vicinanza a una retta. Punti su una curva possono avere $r = 0$, e grafici di forme diverse possono avere lo stesso $r$. Guarda prima il grafico.
6. Un punto influente cambia molto $r$. Riporta $r$ con il punto e senza, e non togliere mai un punto senza un motivo.
7. Una correlazione ecologica, di medie di gruppi, è spesso più forte della correlazione tra persone, e può avere il segno opposto.
8. Una correlazione non dimostra una causa. Può derivare da una causa in entrambe le direzioni, da una variabile confondente o dal caso. Un esperimento controllato randomizzato può dimostrare una causa.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $r$ | il coefficiente di correlazione di una lista di coppie | @sec:crr-coefficient |
| $\sigma_x$ | la deviazione standard dei valori $x$ delle coppie | @sec:crr-association |
