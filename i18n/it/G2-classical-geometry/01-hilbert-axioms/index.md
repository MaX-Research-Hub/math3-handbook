---
title: Dagli assiomi di Euclide a quelli di Hilbert
source: content/G2-classical-geometry/01-hilbert-axioms/index.md
source_hash: "ca80f637"
translator: agent
reviewed_by: ""
---

La prima proposizione degli *Elementi* di Euclide costruisce un triangolo equilatero su un segmento $AB$. Traccia la circonferenza di centro $A$ passante per $B$ e la circonferenza di centro $B$ passante per $A$, e chiama $C$ il loro punto d'intersezione, come nella @fig:hax-opening. Allora sia $AC$ che $BC$ sono uguali ad $AB$. La dimostrazione usa un punto che nessun postulato di Euclide garantisce: nulla nella sua lista afferma che le due circonferenze si incontrino.

::: figure fig:hax-opening {fig=g2-hax-opening width=0.62}
Proposizione I.1 di Euclide. Le circonferenze di centro $A$ e $B$ passanti per l'altro centro si intersecano in $C$, e il triangolo $ABC$ è equilatero. Nel piano dei punti a coordinate razionali, con $A = (0, 0)$ e $B = (1, 0)$, il punto $C = (1/2, \sqrt{3}/2)$ manca, quindi le circonferenze non si incontrano. Il punto vuoto contrassegna questo punto.
:::

Questo capitolo ricostruisce i fondamenti. Esamina i postulati di Euclide, individua che cosa manca e li sostituisce con gli assiomi di David Hilbert. Hilbert raggruppa i suoi assiomi in cinque gruppi. Qui ne usiamo quattro: incidenza, ordine, congruenza e parallele. Il quinto gruppo, la continuità, entra in gioco nella @sec:hax-cartesian. Dopo ogni gruppo ci chiediamo quali enunciati seguono dagli assiomi finora introdotti, e rispondiamo con dei modelli. Un modello è una struttura in cui gli assiomi sono veri. Un modello finito con sette punti mostra che gli assiomi di incidenza non dicono nulla sulle parallele. Il piano con la distanza del taxi mostra che il criterio di congruenza LAL non segue dagli altri assiomi.

La parte centrale del capitolo è la geometria neutra, la geometria degli assiomi di Hilbert senza l'assioma delle parallele. In essa dimostriamo che la somma degli angoli di un triangolo è al massimo $180^\circ$, e che la forma di Playfair dell'assioma delle parallele vale esattamente quando la somma degli angoli è $180^\circ$. Il disco e la sfera dei capitoli successivi forniscono gli altri casi. Il capitolo si conclude con i piani affini finiti, che soddisfano gli assiomi di incidenza e l'assioma delle parallele, e con un programma che verifica gli assiomi per un elenco finito di rette.

## Obiettivi

Dopo questo capitolo sei in grado di:

- individuare nei ragionamenti di Euclide i fatti non enunciati dai suoi postulati;
- esporre gli assiomi di Hilbert di incidenza, ordine e congruenza, e stabilire se una data struttura li soddisfa;
- dimostrare che un enunciato è indipendente da un insieme di assiomi mediante due modelli;
- dimostrare i teoremi di separazione del piano e della traversa, e i criteri di congruenza ALA e LLL a partire da LAL;
- dimostrare il teorema di Saccheri-Legendre, e dimostrare che l'assioma di Playfair è equivalente alla somma degli angoli pari a $180^\circ$;
- mostrare che $\mathbb{R}^2$ è un modello degli assiomi di Hilbert, e che LAL non vale per la distanza del taxi;
- costruire il piano affine su un campo finito, e contare i punti e le rette di un piano affine finito.

## Prerequisiti

Dalla geometria della scuola ti servono i triangoli, gli angoli in gradi e i criteri di congruenza, come nel test della @sec:g2-are-you-ready. Da A1 ti servono il prodotto scalare e il teorema del coseno per i vettori, per la @sec:hax-cartesian. Da A3 o A1 ti servono i campi finiti: gli interi modulo un primo $p$ formano un campo $\mathbb{F}_p$, come nella domanda 9 del test. Useremo un [[field|campo]] con quattro elementi nella @sec:hax-finite-models, e lo costruiamo lì.
