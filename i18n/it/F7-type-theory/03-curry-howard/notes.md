---
title: Note
source: content/F7-type-theory/03-curry-howard/notes.md
source_hash: "22497d54"
translator: agent
reviewed_by: ""
---

## Storia

L'intuizionismo di Brouwer chiedeva che una dimostrazione di un enunciato di esistenza fornisse un modo per trovare l'oggetto. Heyting scrisse le regole della logica intuizionistica nel 1930, e Kolmogorov lesse le formule come problemi e le loro dimostrazioni come soluzioni [@kolmogorov1932]; i punti della @def:cuho-bhk combinano le due letture. Gentzen introdusse la deduzione naturale nel 1935, con il sistema intuizionistico NJ e il sistema classico NK [@gentzen1935]. Vide che le regole per ogni connettivo vengono a coppie, introduzioni ed eliminazioni, e che un'eliminazione dopo un'introduzione può essere eliminata. Pubblicò però il teorema della forma normale solo per il suo calcolo dei sequenti. Prawitz dimostrò la normalizzazione per la deduzione naturale nel 1965, con le conversioni di commutazione per $\vee$ e $\exists$ e la proprietà della sottoformula [@prawitz1965].

Curry vide nel 1934 che i tipi dei combinatori sono gli assiomi della logica implicazionale [@curry1934]. Curry e Feys esposero la corrispondenza tra la teoria della funzionalità e la logica dell'implicazione nel loro libro del 1958 [@curry1958]. La nota di Howard del 1969, pubblicata nel 1980, la estese alla deduzione naturale con tutti i connettivi e mise in corrispondenza la normalizzazione delle dimostrazioni con la riduzione dei termini. Trattava anche i quantificatori dell'aritmetica con termini i cui tipi dipendono da termini [@howard1980]. Kripke diede i suoi modelli della logica intuizionistica nel 1965 [@kripke1965], e Statman dimostrò nel 1979 che la logica proposizionale intuizionistica è PSPACE-completa [@statman1979]. Griffin trovò nel 1990 che gli operatori di controllo dei linguaggi di programmazione hanno i tipi delle leggi classiche [@griffin1990]. Lambek mostrò che il λ-calcolo tipato con prodotti è il linguaggio interno delle categorie cartesiane chiuse, e il suo libro con Scott ne dà i dettagli [@lambek1986].

## Dove porta questo capitolo

Il Capitolo 4 dimostra il teorema di eliminazione del taglio per un calcolo dei sequenti della logica intuizionistica. Dà la proprietà della sottoformula in un altro modo, e un metodo decisionale che cerca dimostrazioni dalla conclusione verso l'alto. Il Capitolo 5 aggiunge quantificatori sui tipi. Per la corrispondenza, il suo Sistema F è la logica proposizionale del secondo ordine, in cui $\wedge$, $\vee$ e $\bot$ possono essere definiti a partire da $\to$ e $\forall$, e il Capitolo 6 ne dimostra la normalizzazione. Il Capitolo 7 aggiunge i tipi dipendenti $\Pi$ e $\Sigma$, che estendono la corrispondenza ai quantificatori della logica del primo ordine, come inizia a fare l'@exr:cuho-howard1980. Il Capitolo 8 aggiunge i tipi induttivi, i cui eliminatori sono dimostrazioni per induzione. Il Capitolo 12 ritorna a Lean, il cui kernel controlla i termini di prova di questo genere con gli assiomi classici della @sec:cuho-classical come costanti.

## Altri libri

[@sorensen2006] tratta questo capitolo e altro ancora, inclusa la corrispondenza per il Sistema F e i tipi dipendenti. [@girard1989, Capitolo 3] dà la corrispondenza in poche pagine, il Capitolo 4 dimostra la normalizzazione per gradi, e il Capitolo 10 tratta le somme e le conversioni di commutazione. [@vandalen2013] è un manuale di logica con capitoli sulla logica intuizionistica, la semantica di Kripke con la sua completezza, e la normalizzazione della deduzione naturale. [@lambek1986] sviluppa il lato categorico, di cui l'ultima sezione di questo capitolo dà un assaggio.
