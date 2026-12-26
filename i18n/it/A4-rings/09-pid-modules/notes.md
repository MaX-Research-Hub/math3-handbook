---
title: Note
source: content/A4-rings/09-pid-modules/notes.md
source_hash: "d4a92a72"
translator: agent
reviewed_by: ""
---

## Storia

Smith studiò sistemi di equazioni lineari e congruenze in interi [@smith1861]. Dimostrò che una matrice a coefficienti interi può essere ridotta a forma diagonale mediante trasformazioni unimodulari di righe e colonne, e che i massimi comuni divisori dei suoi minori di ogni ordine non cambiano. Questi sono i $\Delta_k$ della @prop:snf-minors, e la forma diagonale porta il suo nome.

Frobenius affrontò la stessa questione per matrici a coefficienti interi e a coefficienti polinomiali [@frobenius1879]. Dimostrò che due matrici sono equivalenti esattamente quando hanno gli stessi fattori invarianti, e utilizzò il caso polinomico per stabilire quando due matrici quadrate sono simili. È la strada del Capitolo 10.

Kaplansky chiese quali anelli commutativi consentano la riduzione diagonale di ogni matrice, e li chiamò anelli a divisori elementari [@kaplansky1949]. Un dominio a ideali principali lo è, per il @thm:snf-smith, e un dominio a divisori elementari è un dominio di Bézout, per l'@exr:snf-kaplansky1949. La dimostrazione di questo capitolo usa soltanto passi di Bézout e una misura di grandezza che decresce: per questo funziona su ogni dominio a ideali principali.

## Dove porta questo capitolo

Il Capitolo 10 applica il teorema di struttura a $R = F[x]$ e al modulo $V_A$, presentato da $xI - A$. I fattori invarianti danno la forma canonica razionale, e i divisori elementari danno la forma di Jordan di A2. Il Capitolo 11 sostituisce gli ideali principali con quelli finitamente generati, dove i sottomoduli di moduli finitamente generati sono ancora finitamente generati ma non necessariamente liberi. A6 studia i moduli sugli anelli di Dedekind, dove gli ideali non sono necessariamente principali e il teorema di struttura assume una nuova forma. T2 usa basi adattate per reticoli in campi numerici, come un ideale dentro l'anello dei suoi interi.

## Altri libri

[@dummitfoote2004, Capitolo 12] dimostra gli stessi teoremi. La Sezione 12.1 dà il teorema di struttura con la forma dei fattori invarianti e dei divisori elementari, tramite basi adattate. La Sezione 12.2 tratta la forma canonica razionale e la Sezione 12.3 la forma di Jordan, che sono l'oggetto del Capitolo 10.
