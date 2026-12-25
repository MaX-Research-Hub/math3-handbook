---
title: Note
source: content/F3-set-theory/03-well-orders-ordinals/notes.md
source_hash: "0e450efd"
translator: agent
reviewed_by: ""
---

## Storia

Georg Cantor introdusse i numeri transfiniti nel 1883, nella quinta parte della sua serie sugli insiemi di punti [@cantor1883]. Li raggiunse per mezzo di due principi di generazione: aggiungere un'unità a un numero già formato, e prendere il limite di una successione di numeri già formati. Nella stessa opera definì gli insiemi ben ordinati e trattò i suoi nuovi numeri come i numeri di tali insiemi. L'ultima esposizione della teoria di Cantor è la seconda parte dei suoi *Beiträge* del 1897 [@cantor1897]. Lì dimostrò il teorema di confronto, il Teorema N a pagina 215: due insiemi ben ordinati sono simili, oppure uno è simile a un segmento dell'altro. Quello stesso articolo contiene anche l'aritmetica degli ordinali e la forma normale del Capitolo 5.

Cesare Burali-Forti pubblicò il suo articolo sui numeri transfiniti nel 1897 [@buraliforti1897]. Lavorò con quello che chiamò classi perfettamente ordinate, e le scambiò per gli insiemi ben ordinati di Cantor, benché non siano la stessa cosa. Dal suo ragionamento concluse che i tipi d'ordine di tali classi non sono tutti confrontabili, il che contraddirebbe il teorema di Cantor. Non lo presentò come un paradosso. Moore e Garciadiego [@moore1981] ricostruiscono come autori successivi lessero il ragionamento come una contraddizione nella teoria degli insiemi, e come arrivò a portare il suo nome. Cantor diede un ragionamento dello stesso tipo in una lettera a Dedekind nel 1899. In quella lettera chiamò la totalità di tutti gli ordinali una molteplicità incoerente, che non si può prendere come un unico oggetto. Entrambi i testi sono tradotti nella raccolta di fonti di van Heijenoort [@vanheijenoort1967].

La definizione degli ordinali come insiemi è dovuta a John von Neumann, in un articolo del 1923 che scrisse all'età di 19 anni [@vonneumann1923]. Il suo principio era che ogni ordinale è l'insieme degli ordinali che lo precedono. Dimostrò che ogni insieme ben ordinato è simile a un unico ordinale, e il suo lavoro rese chiaro quanto la teoria degli ordinali dipenda dall'assioma di rimpiazzamento. La forma della definizione nella @def:wo-ordinal, un insieme transitivo ben ordinato da $\in$, è quella dei manuali successivi.

## Dove porta questo capitolo

Il Capitolo 4 dimostra proprietà di tutti gli ordinali per induzione transfinita, e definisce funzioni su di essi per ricorsione transfinita, con i tre casi della @prop:wo-three-kinds. Il Capitolo 5 usa la ricorsione per definire la somma, il prodotto e la potenza di ordinali, e trasforma i nomi $\omega + 1$, $\omega \cdot 2$, $\omega^2$, $\omega^\omega$ ed $\varepsilon_0$ di questo capitolo in vere uguaglianze. Il Capitolo 6 costruisce $\omega_1$ e gli altri ordinali iniziali in generale, per il teorema di Hartogs, e li usa come cardinali. Il Capitolo 7 dimostra il teorema di Zermelo secondo cui ogni insieme può essere ben ordinato, con l'assioma della scelta. Il Capitolo 10 costruisce la gerarchia cumulativa $V_\alpha$, uno stadio per ogni ordinale, e mostra che lo stadio $V_{\omega + \omega}$ soddisfa gli assiomi tranne il rimpiazzamento.

In F4 e in Lean, gli ordinali di Mathlib sono insiemi ben ordinati a meno di isomorfismo, come nella @sec:wo-lean, e l'induzione su di essi è uno strumento delle dimostrazioni quotidiane.

## Altri libri

*Elements of Set Theory* di H. Enderton [@enderton1977] tratta gli insiemi ben ordinati, il teorema di confronto e gli ordinali di von Neumann al livello di questo capitolo, con molti esercizi. *Introduction to Set Theory* di K. Hrbacek e T. Jech [@hrbacek1999] segue la stessa strada, dagli insiemi ben ordinati agli ordinali, e aggiunge altro sui tipi d'ordine numerabili. *Set Theory* di K. Kunen [@kunen2011] è più breve e va più in fretta, e parte dalla definizione di ordinale. *Set Theory* di T. Jech [@jech2003, Capitolo 2] è il riferimento standard, ed enuncia i risultati di questo capitolo in poche pagine.
