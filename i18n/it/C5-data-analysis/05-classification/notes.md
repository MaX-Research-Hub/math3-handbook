---
title: Note
source: content/C5-data-analysis/05-classification/notes.md
source_hash: "e05c5203"
translator: agent
reviewed_by: ""
---

## Storia

R. A. Fisher introdusse il discriminante lineare nel 1936, su quattro misure di fiori di iris, come la direzione che separa meglio due specie rispetto alla dispersione interna [@fisher1936]. D. R. Cox propose il modello logistico per una risposta binaria nel 1958 e lo stimò per massima verosimiglianza [@cox1958]. J. A. Nelder e R. W. M. Wedderburn lo collocarono tra i modelli lineari generalizzati nel 1972, tutti stimati con un unico algoritmo di minimi quadrati a pesi ricalcolati in modo iterativo [@nelder1972]. A. Albert e J. A. Anderson descrissero la separazione completa e quasi completa e dimostrarono il @thm:clf-logistic-existence nel 1984 [@albert1984].

E. Fix e J. L. Hodges proposero le regole dei primi vicini in una relazione per l'aeronautica militare statunitense nel 1951. Dimostrarono che la regola k-NN è coerente quando $k$ cresce con $n$ e $k / n$ tende a 0 [@fix1951]. T. Cover e P. Hart dimostrarono il limite della @prop:clf-cover-hart nel 1967 [@cover1967]. Le curve ROC nascono dal radar e dal rilevamento del segnale negli anni cinquanta. J. A. Hanley e B. J. McNeil mostrarono ai lettori medici nel 1982 che l'area sotto la curva è la probabilità di un ordinamento corretto di una coppia, con un errore standard [@hanley1982]. W. N. Street, W. H. Wolberg e O. L. Mangasarian misurarono i nuclei cellulari dei tumori da immagini digitali [@street1993].

## Dove porta

Il capitolo successivo sceglie la penalizzazione $\lambda$ e il numero $k$ per validazione incrociata. Il Capitolo 11 di questo volume costruisce confini curvi con i kernel e la macchina a vettori di supporto. Il volume C12 Matematica dell'apprendimento automatico maggiora l'errore di prova di un classificatore con il suo errore di addestramento e la dimensione della sua classe di regole. Le sue reti neurali terminano con la funzione softmax della @def:clf-softmax.

## Altri libri

T. Hastie, R. Tibshirani e J. Friedman [@hastie2009] trattano l'analisi discriminante, la regressione logistica e i primi vicini fianco a fianco, con molti insiemi di dati. C. M. Bishop [@bishop2006] dà la visione probabilistica della classificazione, con modelli generativi e discriminativi. L. Devroye, L. Györfi e G. Lugosi [@devroye1996] dimostrano la teoria: l'errore di Bayes, la consistenza delle regole dei primi vicini e stime sull'errore di ogni regola.
