---
title: Moduli liberi e proiettivi
source: content/A6-modules/03-projective-modules/index.md
source_hash: "f2cc349b"
translator: agent
reviewed_by: ""
---

Un'applicazione uscente da un modulo libero può mandare la base dove si vuole. Quindi se $p: M \to N$ è suriettiva e $f: F \to N$ è un'applicazione da un modulo libero, ogni vettore di base di $F$ ha una controimmagine tramite $p$, e scegliendone una per ciascuno si ottiene un'applicazione $g: F \to M$ con $pg = f$. Un modulo con questa proprietà di sollevamento si dice proiettivo. I moduli liberi sono proiettivi, e la @fig:proj-opening mostra un modulo che non lo è: l'identità di $\mathbb{Z}/2$ non si solleva attraverso $\mathbb{Z} \to \mathbb{Z}/2$.

::: figure fig:proj-opening {fig=a6-proj-opening width=0.95}
A sinistra: un modulo $P$ è proiettivo quando ogni applicazione $f: P \to N$ si solleva attraverso ogni suriezione $p: M \to N$, cioè esiste $g: P \to M$ con $pg = f$. A destra: $\mathbb{Z}/2$ non è proiettivo su $\mathbb{Z}$. L'identità di $\mathbb{Z}/2$ non ha sollevamento attraverso la riduzione $\mathbb{Z} \to \mathbb{Z}/2$, poiché ogni omomorfismo $\mathbb{Z}/2 \to \mathbb{Z}$ è $0$.
:::

I moduli proiettivi sono gli addendi diretti dei moduli liberi. Su un dominio a ideali principali quelli finitamente generati sono liberi, quindi A4 non aveva bisogno di essi. Su altri anelli ce ne sono molti di più. In questo capitolo li troviamo in quattro contesti. I primi due riguardano un prodotto di anelli come $\mathbb{Z}/6$ e l'anello delle matrici $M_2(k)$. Il terzo è l'anello $\mathbb{Z}[\sqrt{-5}]$, dove un ideale non principale è proiettivo. Il quarto è l'anello delle funzioni polinomiali sulla sfera. Lì i campi vettoriali tangenti danno un modulo che non è libero ma diventa libero aggiungendo una copia dell'anello. Le matrici idempotenti li descrivono tutti. L'ultima sezione usa i moduli liberi per risolvere un modulo, il che costituisce l'inizio dell'algebra omologica. Il pacchetto Go del capitolo verifica le matrici idempotenti su $\mathbb{Z}$, $\mathbb{Q}$ e $\mathbb{Z}[\sqrt{-5}]$, e calcola risoluzioni libere su $\mathbb{Z}$ e $k[x]$.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere una presentazione di un modulo e sollevare un'applicazione uscente da un modulo libero attraverso una suriezione;
- dimostrare che le quattro formulazioni della definizione di modulo proiettivo coincidono, e usare quella più adatta al problema;
- fornire moduli proiettivi non liberi su $\mathbb{Z}/6$, su $M_2(k)$ e su $\mathbb{Z}[\sqrt{-5}]$, e dimostrare che su un dominio a ideali principali i moduli proiettivi finitamente generati sono liberi;
- descrivere un modulo proiettivo finitamente generato mediante una matrice idempotente, e calcolare la sua traccia e il suo rango;
- dimostrare che il modulo dei campi vettoriali tangenti alla sfera è stabilmente libero, e spiegare perché non è libero;
- scrivere risoluzioni libere di $\mathbb{Z}/n$ su $\mathbb{Z}$, di $k$ su $k[x, y]$ e di $k$ su $k[x]/(x^2)$.

## Prerequisiti

Da A4, Capitolo 8 servono [[free-module|moduli liberi]], la proprietà universale della base (@thm:modh-free-universal), [[short-exact-sequence|successioni esatte brevi]] e il lemma di spezzamento (@thm:modh-split). Da A4, Capitolo 9 servono i sottomoduli dei moduli liberi su un dominio a ideali principali (@thm:snf-submodule-free) e la forma normale di Smith. Da A4, Capitoli 3, 4 e 7 servono la norma di $\mathbb{Z}[\sqrt{-5}]$ (@def:idom-norm), l'ideale $(2, 1 + \sqrt{-5})$ della @sec:ufd-failure, e il [[ring-chinese-remainder|teorema cinese dei resti]]. Dal Capitolo 1 servono gli idempotenti e gli addendi diretti (@thm:lmod-summands-idempotents) e il numero di base invariante, e dal Capitolo 2 il lemma di spezzamento su un anello qualsiasi e [[chain-complex|complessi di catene]]. Da A4, Capitoli 5 e 11 serve che $k[x, y]$ sia un dominio a fattorizzazione unica (@thm:pring-ufd) e gli anelli noetheriani (@def:noeth-noetherian-ring), e da A2 le potenze esterne (@thm:wedge-basis).
