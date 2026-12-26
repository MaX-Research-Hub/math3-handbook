---
title: Note
source: content/A4-rings/01-rings-ideals/notes.md
source_hash: "dcf302e9"
translator: agent
reviewed_by: ""
---

## Storia

Gli assiomi di un anello arrivarono tardi, molto dopo gli esempi. Kleiner individua due radici della teoria degli anelli [@kleiner1998]. La radice commutativa è l'aritmetica degli interi algebrici, come $\mathbb{Z}[i]$, nel lavoro di Gauss, Kummer e Dedekind, insieme agli anelli di polinomi della geometria algebrica. Dedekind introdusse gli ideali nel 1871 per ripristinare la fattorizzazione unica negli anelli di interi algebrici. La radice non commutativa è lo studio dei numeri ipercomplessi, come i quaternioni e le matrici.

Hamilton trovò i quaternioni nel 1843, dopo anni di tentativi falliti di moltiplicare terne, e li pubblicò in una serie di articoli a partire dal 1844 [@hamilton1844]. Furono il primo sistema numerico in cui il prodotto non è commutativo. L'@exr:rng-hamilton segue le sue regole e mostra perché le terne non funzionano.

Wedderburn dimostrò nel 1905 che un anello a divisione finito è commutativo [@wedderburn1905]. La sua prima dimostrazione aveva una lacuna che autori successivi notarono, e seguirono diverse altre dimostrazioni. La dimostrazione di Witt del 1931 occupa una pagina [@witt1931]. Usa solo l'equazione delle classi e i polinomi ciclotomici, e l'@exr:rng-wedderburn la segue.

L'articolo di Emmy Noether del 1921 sugli ideali negli anelli [@noether1921] fece dell'anello astratto e dei suoi ideali il fulcro della disciplina. Noether sostituì i calcoli con interi algebrici e polinomi con condizioni sulle catene di ideali, che il Capitolo 11 studia. La parola «anello» deriva dal termine *Zahlring* di Hilbert, per un anello di interi algebrici.

## Dove porta questo capitolo

Il Capitolo 2 costruisce l'anello quoziente $R/I$ di un anello per un ideale e dimostra i teoremi di isomorfismo, così che ogni ideale diventa un nucleo. Definisce inoltre gli ideali primi e massimali, e usa il @thm:rng-field-ideals per mostrare che $R/M$ è un campo per un ideale massimale $M$. Il Capitolo 3 studia gli anelli senza divisori dello zero e i loro campi delle frazioni. I Capitoli da 4 a 6 studiano la scomposizione in anelli come $\mathbb{Z}[i]$ e $F[x]$. Il Capitolo 7 dimostra il teorema cinese dei resti per gli ideali, il che spiega l'isomorfismo $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$ e gli idempotenti di $\mathbb{Z}/n$. I Capitoli da 8 a 10 sostituiscono gli spazi vettoriali di A1 e A2 con i moduli su un anello.

## Altri libri

[@dummitfoote2004, Capitolo 7] tratta gli stessi argomenti: anelli, esempi come i quaternioni e gli anelli di gruppo, omomorfismi di anelli, ideali e anelli quoziente. Il libro ammette anelli senza $1$ e aggiunge l'identità come condizione quando ne ha bisogno.
