---
title: Note
source: content/S18-exponentials-and-logarithms/10-half-lives/notes.md
source_hash: "d2175005"
translator: agent
reviewed_by: ""
---

## Storia

I mercanti conoscevano i tempi di raddoppio ben prima dei logaritmi. La *Summa de arithmetica* di Luca Pacioli, stampata a Venezia nel 1494, dice al lettore di dividere 72 per il tasso di interesse per trovare gli anni in cui una somma raddoppia [@vacca1915]. Pacioli non ne dà il motivo. Il motivo è $100 \ln 2 \approx 69.3$, un numero che fu trovato più di un secolo dopo. Nel 1798 Thomas Malthus scrisse che una popolazione libera di crescere raddoppia in circa 25 anni, mentre il suo cibo cresce solo a passi uguali [@malthus1798].

I tempi di dimezzamento arrivarono con la radioattività. Nel 1900 Ernest Rutherford scoprì che un gas radioattivo del torio perdeva metà della sua attività in circa un minuto [@rutherford1900]. L'attività decresce secondo una legge esponenziale, quindi ogni minuto successivo dimezza il resto [@rutherford1905]. Nel 1902 lui e Frederick Soddy spiegarono la radioattività come una trasformazione chimica nella quale si formano nuove specie di materia [@rutherford1902].

Willard Libby e il suo gruppo mostrarono nel 1949 che il carbonio-14 può datare il legno di età nota, come il legno delle tombe dei re egizi [@arnold1949]. Libby ricevette il Premio Nobel per la Chimica nel 1960. Il suo valore del tempo di dimezzamento era di 5568 anni. Nel 1962 una conferenza a Cambridge diede il valore migliore di 5730 anni [@godwin1962]. La @fig:hlf-timeline mostra le date principali.

::: figure fig:hlf-timeline {fig=s18-hlf-timeline width=0.95}
Dalla regola del 72 alla datazione con il carbonio-14: la *Summa* di Pacioli (1494), Malthus sulla popolazione (1798), il tempo di dimezzamento del gas di torio di Rutherford (1900), le prime datazioni con il carbonio-14 (1949) e il tempo di dimezzamento di 5730 anni del carbonio-14 (1962).
:::

## Dove porta questo capitolo

Il Capitolo 11 mette entrambi gli assi su una scala logaritmica e misura il suono, l'acidità e i terremoti. In N1, *Analisi*, il modello esponenziale nasce dall'equazione $Q' = kQ$: la velocità di variazione è proporzionale alla quantità. Le sue soluzioni sono $Q(t) = Q(0)\,e^{kt}$, e il tempo di raddoppio e il tempo di dimezzamento sono $\frac{\ln 2}{|k|}$. N1 dimostra anche $e^x \ge 1 + x$, che abbiamo dato per buono nell'@rem:hlf-tangent. In S20, *Successioni e serie*, le dosi della @prop:hlf-doses e dell'@exr:hlf-any-interval diventano serie geometriche, e il loro limite $\frac{D}{1 - q}$ è la somma di una serie infinita. Simmons [@simmons1981] e Axler [@axler2012] propongono altri problemi, e Maor [@maor1994] racconta la storia di $e$.
