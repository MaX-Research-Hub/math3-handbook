---
title: Dove andare avanti
source: content/A9-lie-algebras/99-back/02-a9-where-next.md
source_hash: "32217d1a"
translator: agent
reviewed_by: ""
---

Ora sai scrivere la tabella dei commutatori di una piccola algebra di Lie e trovare i suoi ideali, il suo centro e la sua serie derivata. Sai costruire ogni modulo irriducibile di $\mathfrak{sl}_2$ e decomporre un prodotto tensoriale di due di essi. Hai dimostrato i teoremi di Engel, Lie, Cartan e Weyl. Sai trovare le radici di $\mathfrak{sl}_n$, $\mathfrak{so}_n$ e $\mathfrak{sp}_{2n}$, disegnare un sistema di radici di rango 2 e calcolare il suo gruppo di Weyl. Hai dimostrato che i diagrammi di Dynkin connessi sono i nove tipi da $A_n$ a $G_2$. Sai calcolare nell'algebra inviluppante universale, costruire un modulo di Verma e calcolare un carattere con le formule di Freudenthal e Weyl. Queste competenze aprono diverse strade.

## G12 Gruppi di Lie

La Sezione 1.9 ha messo in relazione un gruppo di matrici con la sua algebra di Lie, lo spazio tangente nell'identità. G12 rende esatta questa relazione. Tratta l'applicazione esponenziale, i sottogruppi chiusi, la corrispondenza tra sottoalgebre di Lie e sottogruppi connessi, la misura di Haar e il teorema di Peter-Weyl. Un gruppo compatto connesso ha un toro massimale, e le sue radici e il suo gruppo di Weyl sono quelli dei Capitoli 6-8. La formula dei caratteri di Weyl del Capitolo 12 riappare come integrale sul gruppo, per la formula di integrazione di Weyl. I primi esempi sono $\mathrm{SU}(2)$ e $\mathrm{SO}(3)$, le cui algebre di Lie diventano entrambe $\mathfrak{sl}_2$ su $\mathbb{C}$. L'applicazione da $\mathrm{SU}(2)$ su $\mathrm{SO}(3)$ ha un nucleo di ordine 2, quindi i due gruppi sono diversi, e solo il primo ha i moduli $V(m)$ con $m$ dispari. Il suo traguardo è la classificazione dei gruppi di Lie compatti connessi tramite i loro dati di radici. Serve anche G4 Varietà.

## A11 Gruppi algebrici

I gruppi $\mathrm{GL}_n$, $\mathrm{SL}_n$ e i gruppi ortogonali e simplettici sono definiti da equazioni polinomiali, quindi esistono su ogni campo. A11 studia questi gruppi. Tratta i tori, i sottogruppi di Borel, la decomposizione di Bruhat e i gruppi riduttivi. I sistemi di radici del Capitolo 7 diventano dati di radici, che registrano anche il reticolo dei caratteri di un toro massimale. Il suo traguardo è che i gruppi riduttivi spezzati su un campo corrispondono biunivocamente ai dati di radici ridotti. Su un campo di caratteristica prima non tutti i moduli di questi gruppi sono semisemplici, e il teorema di Weyl del Capitolo 5 non vale. I caratteri dei loro moduli semplici non sono ancora noti per i primi piccoli. Servono anche A10 Algebra omologica e G7 Varietà algebriche.

## A19 Rappresentazioni di quiver

Un quiver è un grafo orientato, e una rappresentazione associa uno spazio vettoriale a ogni vertice e un'applicazione lineare a ogni freccia. Gabriel ha scoperto che un quiver connesso ha un numero finito di rappresentazioni indecomponibili esattamente quando il suo grafo è un diagramma di Dynkin di tipo A, D o E del Capitolo 9. Allora i vettori delle dimensioni delle rappresentazioni indecomponibili sono le radici positive del Capitolo 7. Per il quiver con due vertici e una freccia, le rappresentazioni indecomponibili hanno vettori delle dimensioni $(1, 0)$, $(0, 1)$ e $(1, 1)$. Queste sono le tre radici positive $\alpha_1$, $\alpha_2$ e $\alpha_1 + \alpha_2$ di $A_2$. A19 dimostra questo teorema con i funtori di riflessione, che riproducono le riflessioni semplici del Capitolo 8. Serve anche A10 Algebra omologica.

## A20 Algebre di Kac-Moody

Il teorema di Serre del Capitolo 9 costruisce un'algebra semisemplice dalla sua matrice di Cartan tramite generatori e relazioni. A20 conserva le relazioni ma elimina la condizione che la matrice sia definita positiva. Il risultato è un'algebra di Kac-Moody, di dimensione infinita, con radici reali e immaginarie e un gruppo di Weyl infinito. Le algebre affini non distorte tra queste sono costruite da estensioni centrali di algebre di cappi a valori in un'algebra di Lie semplice. La più piccola proviene da $\mathfrak{sl}_2 \otimes \mathbb{C}[t, t^{-1}]$, e la sua matrice di Cartan $\begin{pmatrix} 2 & -2 \\ -2 & 2 \end{pmatrix}$ ha determinante 0, quindi non compare nell'elenco del Capitolo 9. Il suo traguardo è la formula dei caratteri di Weyl-Kac, che estende il Capitolo 12, e le sue identità del denominatore sono le identità di Macdonald.

## C14 Meccanica quantistica

Le componenti $L_1, L_2, L_3$ del momento angolare soddisfano le regole di commutazione di $\mathfrak{so}_3$ della @sec:a9-algebras, a meno di un fattore $i\hbar$. Su $\mathbb{C}$ questa algebra è $\mathfrak{sl}_2$, e gli stati di momento angolare totale $j$ formano il modulo $V(2j)$ del Capitolo 2, di dimensione $2j + 1$. C14 usa questi moduli per il momento angolare e lo spin nei suoi Capitoli 5 e 7. Gli stati legati dell'atomo di idrogeno possiedono una simmetria nascosta di $\mathfrak{so}_4 = \mathfrak{sl}_2 \times \mathfrak{sl}_2$. Quindi il livello energetico $n$ è il modulo $V(n - 1) \otimes V(n - 1)$, di dimensione $n^2$. Per C14 servono anche N12 Spettri e C8 Meccanica classica.

## F25 Categorie tensoriali

Drinfeld e Jimbo hanno deformato l'algebra inviluppante universale del Capitolo 10 in un gruppo quantico $U_q(\mathfrak{g})$, con un parametro $q$. A una radice dell'unità i suoi moduli danno una categoria di fusione, i cui oggetti semplici sono etichettati da un insieme finito di pesi dominanti del Capitolo 11. F25 studia queste categorie e gli invarianti dei nodi che esse forniscono. Il suo traguardo è il teorema di Bruillard, Ng, Rowell e Wang secondo cui per ogni $n$ esiste solo un numero finito di categorie tensoriali modulari di rango $n$. Serve anche F14 Categorie monoidali.

## A28 Rango tensoriale

Il rango del tensore della moltiplicazione tra matrici determina la velocità con cui si possono moltiplicare due matrici. Lo spazio $\mathbb{C}^a \otimes \mathbb{C}^b \otimes \mathbb{C}^c$ è un modulo di $\mathfrak{gl}_a \times \mathfrak{gl}_b \times \mathfrak{gl}_c$, e lo è anche lo spazio dei polinomi su di esso. A28 scompone questi polinomi in moduli irriducibili secondo i loro pesi massimi, e trova tra loro delle equazioni che limitano inferiormente il rango di un tensore. Il suo traguardo è il teorema di Alexander e Hirschowitz sul rango di una forma generale. Servono anche G7 Varietà algebriche e D14 Complessità computazionale.

## A10 Algebra omologica

A10 non richiede questo libro, ma il suo Capitolo 7 costruisce la coomologia delle algebre di Lie. Per un'algebra semisemplice su $\mathbb{C}$ e un modulo di dimensione finita, i gruppi di coomologia primo e secondo sono nulli, per i lemmi di Whitehead. Il primo lemma dà una seconda dimostrazione del teorema di Weyl del Capitolo 5, e il secondo dà il teorema di Levi, che il Capitolo 5 enuncia senza dimostrazione.

## Dimostrazioni in Lean

Mathlib contiene le algebre di Lie di questo libro, i teoremi di Engel e di Lie, la forma di Killing, i sistemi di radici e il gruppo di Weyl. Non contiene il teorema di Weyl sulla completa riducibilità, né il teorema PBW, né la formula dei caratteri di Weyl. Ognuno di questi è un progetto per chi ha completato F1, il Capitolo 12 e questo libro.

## Accanto a questo libro

G4 Varietà costruisce i campi vettoriali invarianti a sinistra che la Sezione 1.9 utilizza. A8 Rappresentazioni dei gruppi finiti tratta i caratteri e il teorema di Maschke, i modelli delle Sezioni 5.8 e 12.10. D2 Combinatoria tratta i coefficienti binomiali gaussiani della Sezione 2.9, e la Sezione 2.9, insieme alla Sezione 2.4, dimostra con un modulo di $\mathfrak{sl}_2$, che essi crescono e poi decrescono.

## Libri

Humphreys, Introduction to Lie Algebras and Representation Theory, è il corso introduttivo standard, e gran parte di questo libro ne segue l'ordine [@humphreys1972]. Erdmann e Wildon, Introduction to Lie Algebras, arriva alla classificazione con molti esempi in bassa dimensione [@erdmannwildon2006]. Fulton e Harris, Representation Theory, calcola completamente i moduli di ogni algebra classica, con molte figure di pesi [@fultonharris1991]. Serre, Algèbres de Lie semi-simples complexes, è un corso breve che dalle algebre nilpotenti e risolubili arriva alla classificazione e, dalle relazioni di Serre, ai moduli irriducibili e alla formula di Weyl [@serre1966]. Bourbaki, Groupes et algèbres de Lie, Capitoli 4-6, è il riferimento per i sistemi di radici e i gruppi di Weyl [@bourbaki1968]. Le sue tabelle fissano la numerazione delle radici semplici di questo libro. Carter, Lie Algebras of Finite and Affine Type, e Kac, Infinite-Dimensional Lie Algebras, conducono da questo libro ad A20 [@carter2005; @kac1990].
