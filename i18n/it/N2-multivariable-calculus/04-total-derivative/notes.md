---
title: Note
source: content/N2-multivariable-calculus/04-total-derivative/notes.md
source_hash: "97c3b0da"
translator: agent
reviewed_by: ""
---

## Storia

Le derivate parziali entrarono in uso nel XVIII secolo, nel lavoro di Eulero, Clairaut e d'Alembert sulla meccanica e sulle equazioni delle corde vibranti. Per lungo tempo non ebbero un simbolo proprio. La $\partial$ tonda per una derivata parziale, come in $\partial f / \partial x$, divenne standard dopo che Jacobi la usò nel suo articolo del 1841 sui determinanti delle derivate parziali di $n$ funzioni di $n$ variabili [@jacobi1841]. Questi determinanti sono ora chiamati determinanti jacobiani, e le matrici della @def:jacobian-matrix portano il suo nome.

Nel XIX secolo la definizione di differenziabilità in più variabili non era ancora fissata, e molti testi costruivano il differenziale a partire dalle derivate parziali. In un articolo del 1912, Fréchet usò la funzione $\sqrt{|xy|}$ per mostrare che ciò non basta [@frechet1912]. Questa funzione è continua, e le sue due derivate parziali nell'origine sono 0, ma non ha derivata totale in quel punto. La definizione della @def:total-derivative, con un'applicazione lineare e un resto piccolo rispetto a $\lVert \mathbf{h} \rVert$, si trova nei manuali di Stolz [@stolz1893] e Pierpont [@pierpont1905]. Fréchet la ritrovò in due note del 1911, e dapprima credette che fosse nuova [@frechet1911]. Nel suo articolo del 1912 scrisse che W. H. Young fu il primo a mostrarne tutti i vantaggi, nel suo libro del 1910 e in alcuni articoli [@young1910]. Fréchet estese poi la definizione a funzioni su spazi di funzioni, ed è per questo che la derivata totale è spesso chiamata derivata di Fréchet.

## Dove porta

Il Capitolo 5 dimostra la regola della catena per la derivata totale, $D(\mathbf{g} \circ \mathbf{f})(\mathbf{a}) = D\mathbf{g}(\mathbf{f}(\mathbf{a})) \circ D\mathbf{f}(\mathbf{a})$, e la disuguaglianza del valor medio. Il Capitolo 6 prende le derivate delle derivate parziali, e le derivate seconde danno il teorema di Taylor in più variabili. Il Capitolo 7 usa il gradiente per trovare massimi e minimi di funzioni, e nel Capitolo 9 i moltiplicatori di Lagrange confrontano il gradiente di una funzione con il gradiente di un vincolo. Il Capitolo 8 dimostra i teoremi della funzione inversa e delle funzioni implicite, dove la derivata è un'applicazione lineare invertibile. Il Capitolo 11 cambia variabili negli integrali con il determinante jacobiano, come suggerisce l'area della @fig:tot-jacobian-grid.

## Altri libri

[@spivak1965, Capitolo 2] definisce la derivata come un'applicazione lineare, ne dimostra l'unicità e il @thm:c1-implies-differentiable, e dà altri esempi. [@rudin1976, Capitolo 9] tratta lo stesso materiale per applicazioni tra spazi normati. In Mathlib la derivata totale è `fderiv`, con l'enunciato `HasFDerivAt`, la derivata direzionale è `lineDeriv`, il gradiente è `gradient`, e un'applicazione di classe $C^1$ soddisfa `ContDiff ℝ 1` [@mathlib2026].
