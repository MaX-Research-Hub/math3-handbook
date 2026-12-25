---
title: Note
source: content/F3-set-theory/02-relations-naturals/notes.md
source_hash: "a5419ede"
translator: agent
reviewed_by: ""
---

## Storia

Il saggio di Dedekind del 1888 [@dedekind1888] costruiva i numeri naturali a partire da insiemi e funzioni. Una catena per una funzione $\varphi$ è un insieme $K$ tale che $\varphi[K] \subseteq K$ (§37), e la catena di un insieme $A$ è l'intersezione delle catene che contengono $A$ (§44). Un sistema che chiama *einfach unendlich* è la catena di un elemento rispetto a una funzione iniettiva che non assume quell'elemento come valore (§71). Questo è un sistema di Peano, e la definizione di $\omega$ nella @def:zrel-omega ha la stessa forma. Dedekind dimostrò il teorema di definizione per induzione (§126), che è il @thm:zrel-recursion, e dimostrò che due sistemi di questo tipo sono isomorfi (§132). Per ottenere un sistema infinito, usò la totalità di tutte le cose che possono essere oggetto del suo pensiero (§66), un argomento che gli assiomi del Capitolo 1 sostituiscono (@exr:zrel-dedekind-chains). I suoi tagli dei razionali, del suo saggio del 1872 [@dedekind1872], sono i tagli della Sezione 2.7.

L'assioma dell'infinito di Zermelo del 1908 [@zermelo1908] chiedeva l'esistenza di un insieme che contenesse l'insieme vuoto e contenesse $\{a\}$ per ogni suo elemento $a$. Quindi i suoi numeri naturali erano $\emptyset$, $\{\emptyset\}$, $\{\{\emptyset\}\}$ e così via. Il successore $x \cup \{x\}$ di questo capitolo è quello di von Neumann, e il Capitolo 3 racconta la storia dei suoi ordinali.

Il libro di Hausdorff del 1914 [@hausdorff1914] definiva la coppia ordinata di $a$ e $b$ con l'aiuto di altri due oggetti $1$ e $2$, diversi tra loro e da $a$ e $b$. L'articolo di Kuratowski del 1921 sugli ordini [@kuratowski1921] descrive un ordine su un insieme mediante una famiglia di suoi sottoinsiemi, nella linea di Hessenberg e Hartogs. Prende la coppia ordinata con primo elemento $a$ come la classe degli insiemi $\{a, b\}$ e $\{a\}$, che è la coppia della @def:zrel-kuratowski-pair. In una nota a piè di pagina la confronta con la definizione di Hausdorff, che trova meno comoda. L'@exr:zrel-kuratowski-order segue la sua idea.

## Dove porta questo capitolo

Il Capitolo 3 definisce gli ordinali come insiemi transitivi ben ordinati da $\in$. I naturali della Sezione 2.4 sono gli ordinali finiti, e $\omega$ è il primo infinito. Il Capitolo 4 estende l'induzione e la ricorsione da $\omega$ a tutti gli ordinali e a tutte le relazioni ben fondate, con le approssimazioni della @fig:zrel-recursion-approx. Il Capitolo 5 definisce l'aritmetica degli ordinali per ricorsione transfinita, con le regole della Sezione 2.6 come caso finito. Il Capitolo 7 dimostra che il prodotto di insiemi non vuoti è non vuoto solo con l'assioma della scelta. Il Capitolo 11 ritorna a `ZFSet.funs` e `Ordinal.toZFSet` in Lean.

## Altri libri

*Elements of Set Theory* di H. Enderton [@enderton1977] costruisce coppie, relazioni, funzioni, $\omega$ e i sistemi numerici nei Capitoli da 3 a 5, in maggior dettaglio rispetto a questo capitolo. *Naive Set Theory* di P. Halmos [@halmos1960] tratta coppie, relazioni, funzioni e numeri naturali in sezioni brevi, in stile informale. Il saggio di Dedekind [@dedekind1888] è breve, e la sua traduzione inglese è libera.
