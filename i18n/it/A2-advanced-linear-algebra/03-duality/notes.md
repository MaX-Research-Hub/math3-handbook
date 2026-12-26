---
title: Note
source: content/A2-advanced-linear-algebra/03-duality/notes.md
source_hash: "58fe4b5c"
translator: agent
reviewed_by: ""
---

## Storia

La parte più antica di questo capitolo è la sua ultima sezione. Edward Waring pubblicò la formula di interpolazione @eq:dual-lagrange nel 1779 [@waring1779], come somma di prodotti sui valori nei nodi. Eulero la usò nel 1783 e Lagrange la diede di nuovo nelle sue lezioni del 1795, e per questo porta il suo nome. Newton e Cotes avevano trovato i pesi di regole come quella di Simpson intorno al 1700, integrando il polinomio interpolante. Gauss dimostrò nel 1814 che i nodi liberi raddoppiano il grado di esattezza, l'effetto dell'@exr:dual-gauss-two-point.

I funzionali lineari arrivarono dopo, dall'analisi. Intorno al 1900 Volterra, Hadamard e Fréchet studiarono funzioni il cui argomento è a sua volta una funzione, e Hadamard le chiamò funzionali. Frigyes Riesz dimostrò nel 1909 che i funzionali continui sulle funzioni continue su un intervallo sono integrali. Banach e la sua scuola fecero del duale di uno spazio normato uno strumento centrale negli anni Venti e Trenta. Per gli spazi di dimensione finita, lo spazio duale, la base duale e l'annullatore presero la forma attuale nei testi degli anni Quaranta e Cinquanta. Halmos costruì il suo libro sugli spazi di dimensione finita attorno a questi argomenti [@halmos1958], con l'obiettivo di preparare il lettore agli spazi di Hilbert. Il fatto che il doppio duale sia «naturale» mentre il duale non lo è fu uno degli esempi con cui Eilenberg e Mac Lane introdussero le trasformazioni naturali nel 1945.

## Dove porta questo capitolo

Il Capitolo 8 confronta $V^{*}$ con $V$ tramite un prodotto scalare. Lì ogni funzionale è $v \mapsto \langle v, u \rangle$ per un vettore $u$, e l'applicazione duale diventa l'aggiunta $T^{*}$. Il Capitolo 10 studia le forme bilineari, che sono applicazioni $V \to V^{*}$, e il Capitolo 11 costruisce i prodotti tensoriali, i cui elementi si accoppiano con i funzionali. Nell'analisi, il duale di uno spazio di funzioni contiene misure e distribuzioni, e il teorema di Hahn-Banach sostituisce l'estensione di una base usata in questo capitolo. L'analisi numerica usa la base duale delle valutazioni per l'interpolazione, la quadratura e i metodi a elementi finiti.

## Altri libri

[@roman2008, Capitolo 3] tratta lo spazio duale e l'annullatore in qualsiasi dimensione, con il risultato dell'@exr:dual-erdos-kaplansky. [@halmos1958, Capitolo 1] è un'esposizione classica degli spazi duali e degli annullatori in dimensione finita, e il suo Capitolo 2 aggiunge l'applicazione duale. [@axler2024, Capitolo 3] tratta la dualità nella sua Sezione 3F, con l'applicazione duale e il rango della trasposta. [@hoffmankunze1971, Capitolo 3] dà la stessa teoria con molti calcoli matriciali e la applica all'interpolazione di Lagrange. [@lang2002, Capitolo 6] usa la forma traccia dell'@exr:dual-trace-form-field per studiare le estensioni di campi.
