---
title: Il progetto PFR
source: content/F4-formal-mathematics/10-large-projects/04-blue-pfr.md
source_hash: "15674fdc"
translator: agent
reviewed_by: ""
---

Il Liquid Tensor Experiment richiese un anno e mezzo. Tre anni dopo, una nuova dimostrazione di una congettura famosa fu verificata in tre settimane, prima che l'articolo fosse inviato a una rivista.

## La congettura

Sia $A$ un insieme finito di vettori in $\mathbb{F}_2^n$, i vettori di lunghezza $n$ sul campo con due elementi. L'insieme somma $A + A$ è l'insieme di tutte le somme $a + b$ con $a, b \in A$. Se $A$ è un sottospazio, allora $A + A = A$. Freiman e Ruzsa chiesero il viceversa: se $A + A$ è piccolo, allora $A$ è vicino a un sottospazio? Katalin Marton congetturò una forma forte, ora chiamata congettura polinomiale di Freiman-Ruzsa, o PFR. Se $\lvert A + A \rvert \le K \lvert A \rvert$, allora $A$ è coperto da al più $2K^{12}$ traslazioni di un sottospazio con al più $\lvert A \rvert$ elementi. L'esponente 12 non è il punto: il punto è che il limite è una potenza di $K$.

Il 9 novembre 2023 Tim Gowers, Ben Green, Freddie Manners e Terence Tao pubblicarono una dimostrazione [@gowers2025]. Era breve, 33 pagine, e usava l'entropia delle variabili aleatorie al posto delle cardinalità degli insiemi.

## Tre settimane

Il 12 novembre Tao avviò un progetto Lean con un blueprint della dimostrazione [@pfr2023]. Yaël Dillies lo aiutò a configurarlo. Tao scrisse il blueprint nello stile dell'articolo, ma con ogni passo come lemma con un'etichetta e `\uses`. Descrisse il progetto sul suo blog il 18 novembre [@tao2023]. Più di 20 persone presero dei nodi e conversarono nella chat Zulip di Lean. Il 5 dicembre il grafo delle dipendenze era verde: ogni nodo era dimostrato e il teorema principale aveva una dimostrazione senza `sorry`.

La @fig:blue-pfr-nodes mostra il lavoro giorno per giorno. Due cose spiccano. Primo, il blueprint non era completo prima che il lavoro iniziasse: crebbe di 41 nodi nelle prime due settimane, man mano che i passi dell'articolo erano suddivisi in più lemmi. Secondo, il lavoro fu veloce all'inizio e lento alla fine. Metà dei 94 nodi finali fu dimostrata in nove giorni, ma gli ultimi cinque richiesero una settimana.

::: figure fig:blue-pfr-nodes {fig=f4-blue-pfr-nodes width=1.0}
I nodi del blueprint PFR per giorno, dal 15 novembre al 5 dicembre 2023: tutti i nodi (tratteggiata) e i nodi dimostrati (continua). Il blueprint crebbe da 53 a 94 nodi mentre il lavoro procedeva. I dati provengono dalle marcature `\leanok` nella cronologia del repository, alla fine di ogni giorno in UTC.
:::

## Come fu suddiviso il lavoro

La dimostrazione PFR richiedeva una teoria che Mathlib non aveva: l'entropia delle variabili aleatorie con un numero finito di valori. Il blueprint iniziò con questa teoria. I suoi primi nodi definirono l'entropia, l'entropia condizionale e l'informazione mutua, e dimostrarono le loro leggi fondamentali. Il secondo livello definì la distanza di Ruzsa tra due variabili aleatorie e ne dimostrò le leggi. La dimostrazione dell'articolo stava sopra. Ogni livello poteva iniziare appena gli enunciati del livello inferiore erano in Lean, poiché le dimostrazioni potevano attendere dietro `sorry`.

Il programma della Sezione 10.2 può leggere il grafo finale, con i suoi 94 nodi e 191 archi. Il suo cammino più lungo ha 17 nodi. Con un nodo al giorno per ogni lavoratore, a 8 lavoratori servono 17 giorni, a 4 ne servono 24 e a 2 ne servono 47. Il progetto reale ebbe più persone, ma i suoi nodi differivano molto per dimensione e il suo grafo cambiò mentre lavoravano.

La dimostrazione formale trovò anche un errore. Un enunciato nella prima versione dell'articolo aveva un segno sbagliato, e la seconda versione dell'articolo ringrazia la formalizzazione per questo. L'errore era piccolo e la dimostrazione era corretta. Ma è il tipo di svista che un revisore può non notare e un verificatore di dimostrazioni non può.

::: check chk:blue-pfr
1. Qual è il contenuto di PFR quando $A$ è un sottospazio?
2. Perché il lavoro sulla distanza di Ruzsa poté iniziare prima che tutte le leggi dell'entropia fossero dimostrate?
3. Perché 17 giorni è un limite inferiore per il piano del progetto, con qualsiasi numero di lavoratori?
:::
