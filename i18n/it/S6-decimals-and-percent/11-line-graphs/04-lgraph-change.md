---
title: Su, giù e ripido
source: content/S6-decimals-and-percent/11-line-graphs/04-lgraph-change.md
source_hash: "ab3a9779"
translator: agent
reviewed_by: ""
---

Un grafico a linee mostra una misura e anche come la misura cambia. Guarda i tratti di un grafico, da sinistra a destra:

- Un tratto che sale mostra che la misura aumenta.
- Un tratto piatto mostra che la misura resta la stessa.
- Un tratto che scende mostra che la misura diventa più piccola.

## La variazione tra due momenti

La variazione tra due momenti è la lettura successiva meno quella precedente. La pianta di fagiolo di Minh era alta 4 cm nella settimana 2 e 8.5 cm nella settimana 3. Quindi nella terza settimana è cresciuta di $8.5 - 4 = 4.5$ cm.

La @fig:lgraph-steep mostra la crescita di ogni settimana nel grafico di Minh. Sotto ogni tratto un gradino tratteggiato copre una settimana e poi sale della crescita di quella settimana.

::: figure fig:lgraph-steep {fig=s6-lgraph-steep width=0.9}
Il grafico a linee della pianta di fagiolo. Sotto ogni tratto un gradino tratteggiato mostra la crescita di quella settimana: 1.5; 2.5; 4.5; 3.5; 1.5 e 0.5 cm. Il tratto dalla settimana 2 alla settimana 3 è il più ripido e il suo gradino è il più alto.
:::

Il tratto dalla settimana 2 alla settimana 3 è il più ripido e la sua crescita, 4.5 cm, è la maggiore. Non è un caso.

::: proposition prop:lgraph-steep (Più ripido significa più variazione)
In un grafico a linee con tempi a distanza uguale e una scala a passi uguali, ogni tratto sale di quanto varia la misura in quel tempo. Quindi, tra i tratti che salgono, il più ripido mostra l'aumento maggiore, e un tratto piatto mostra che non c'è variazione.
:::

::: proof (Perché funziona)
Ogni tratto copre uno spazio dell'asse del tempo. Gli spazi sono uguali, quindi tutti i tratti hanno la stessa larghezza. Un tratto parte dall'altezza della lettura precedente e arriva all'altezza della lettura successiva. Su una scala a passi uguali, ogni passo della misura ha la stessa altezza. Quindi il tratto sale di (lettura successiva meno lettura precedente) passi, che è la variazione. Tra due tratti con la stessa larghezza, quello che sale di più è il più ripido. Nella @fig:lgraph-steep i gradini tratteggiati hanno tutti la stessa larghezza e le loro altezze sono le variazioni 1.5; 2.5; 4.5; 3.5; 1.5 e 0.5. Il gradino più alto, 4.5, è sotto il tratto più ripido.
:::

::: example ex:lgraph-temp-change (Una mattinata calda)
Nel grafico della temperatura di Lan, la lettura era 12 °C alle 6 e 26 °C alle 14. Quindi la temperatura è salita di $26 - 12 = 14$ gradi. Dalle 14 alle 18 è scesa da 26 °C a 18 °C, cioè di $26 - 18 = 8$ gradi.
:::

::: example ex:lgraph-fever-change (La febbre scende)
La temperatura di Kim era 38.8 °C alle 12 e 37.0 °C alle 18. È scesa di $38.8 - 37.0 = 1.8$ gradi. La sottrazione è quella del Capitolo 4: allinea le virgole.
:::

::: example ex:lgraph-fastest (La discesa più rapida)
Nel grafico di Lan due tratti scendono: dalle 14 alle 16 e dalle 16 alle 18. Il primo scende di $26 - 21 = 5$ gradi e il secondo di $21 - 18 = 3$ gradi. Il primo tratto è più ripido e la temperatura è scesa più in fretta dalle 14 alle 16.
:::

::: pitfall pit:lgraph-high-steep (Più alto non significa più ripido)
Ben dice che la pianta di Minh è cresciuta di più nella settimana 6, perché il punto della settimana 6 è il più alto. È vero che nella settimana 6 la pianta era più alta che mai. Ma in quella settimana è cresciuta solo di $14 - 13.5 = 0.5$ cm. La crescita si vede da quanto è ripido un tratto, non da quanto è alto un punto.
:::

::: pitfall pit:lgraph-unequal-times (Confronta tempi uguali)
La regola della @prop:lgraph-steep vale solo se i tempi sono a distanza uguale. Se un tratto copre una settimana e un altro ne copre due, non confrontarli a occhio. Calcola la variazione di ogni tratto e confronta le variazioni in tempi uguali.
:::

::: check chk:lgraph-change
1. Di quanti centimetri è cresciuta la pianta di Minh dalla settimana 0 alla settimana 6?
2. In quale settimana la pianta è cresciuta meno?
3. Dalle 8 alle 10, la temperatura di Kim è salita o è scesa? Di quanto?
:::
