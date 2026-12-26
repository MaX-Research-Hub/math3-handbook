---
title: Somme di due quadrati in T1
source: content/A4-rings/04-factorization-domains/08-ufd-t1.md
source_hash: "c66142f2"
translator: agent
reviewed_by: ""
---

## Somme di due quadrati in T1 {#sec:ufd-t1-link link=T1}

Questa sezione collega il capitolo a T1, e il resto del libro non ne dipende. T1, Capitolo 6 dimostra due volte il teorema dei due quadrati. La sua prima dimostrazione (@thm:sqs-two-squares-prime) usa il lemma di Thue e il principio delle caselle, e non esce mai da $\mathbb{Z}$. La sua seconda dimostrazione lavora con i [[gaussian-integer|interi gaussiani]] come numeri: esegue la divisione con resto, applica l'algoritmo di Euclide e dimostra a mano il lemma di Euclide per i [[gaussian-prime|primi gaussiani]]. Poi elenca i primi gaussiani (@thm:sqs-gaussian-primes).

In T1 un primo gaussiano è un elemento non nullo e non invertibile i cui unici divisori sono elementi invertibili e associati, quindi è un elemento irriducibile nel linguaggio della @def:ufd-irreducible. T1 deve dimostrare il lemma di Euclide per questi numeri prima di poter scomporre in modo unico. Qui lo stesso passo è un teorema generale: in un dominio a ideali principali ogni elemento irriducibile è primo (@prop:ufd-pid-irreducible-maximal), e l'algoritmo di Euclide serve solo per mostrare che $\mathbb{Z}[i]$ è un dominio a ideali principali.

Le due dimostrazioni dell'elenco dei primi gaussiani differiscono in un punto. T1 mostra che un primo $q \equiv 3 \pmod 4$ resta primo perché $q$ non è una somma di due quadrati. Questo capitolo lo mostra con gli ideali: $\mathbb{Z}[i]/(q) \cong \mathbb{F}_q[x]/(x^2 + 1)$ è un campo, poiché $x^2 + 1$ non ha radici modulo $q$ (@prop:ufd-gaussian-mod-p). Il quoziente ha $q^2$ elementi, il campo $\mathbb{F}_{q^2}$. Per un primo $p \equiv 1 \pmod 4$ il quoziente è $\mathbb{F}_p \times \mathbb{F}_p$, per il teorema cinese dei resti del Capitolo 7, e per $p = 2$ contiene un elemento nilpotente, come nell'@ex:rquo-f2-not-field. Queste tre specie di quoziente sono le tre specie di primo della @fig:ufd-split-inert. Lo stesso schema vale in ogni anello di interi algebrici, e T2 lo sviluppa.
