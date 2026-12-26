---
title: Note
source: content/A6-modules/04-pid-modules-at-work/notes.md
source_hash: "f8848a35"
translator: agent
reviewed_by: ""
---

## Storia

Hermite ridusse una matrice a coefficienti interi a una forma triangolare mediante operazioni unimodulari sulle righe nel 1851, in un articolo sulla riduzione delle forme quadratiche [@hermite1851]. Smith trovò la forma diagonale dieci anni dopo, in uno studio su sistemi di equazioni lineari e congruenze a coefficienti interi, e diede i fattori invarianti come quozienti di massimi comuni divisori di minori [@smith1861]. Frobenius dimostrò lo stesso teorema per matrici di polinomi nel 1879 e lo usò per decidere quando due matrici sono simili [@frobenius1879], cioè con il metodo della @sec:pidm-canonical. Kaplansky chiese nel 1949 su quali anelli ogni matrice ammette una forma diagonale di questo tipo [@kaplansky1949]; i domini a ideali principali sono tra questi, ma non sono tutti.

Baer dimostrò nel 1937 che il gruppo di tutte le successioni di interi non è libero [@baer1937]. Specker trovò nel 1950 che i suoi sottogruppi numerabili sono liberi e che i suoi omomorfismi in $\mathbb{Z}$ vedono solo un numero finito di termini [@specker1950].

Il gruppo critico nasce dalla fisica. Nel 1990 Dhar studiò un modello del mucchio di sabbia, in cui un posto con troppi grani li rovescia sui suoi vicini [@dhar1990]. Dimostrò la proprietà abeliana, trovò la prova del fuoco della @def:pidm-recurrent e mostrò che le configurazioni ricorrenti formano un gruppo il cui ordine è il determinante del laplaciano ridotto. Biggs nel 1999 diede al gruppo il nome, lo studiò con la forma normale di Smith e lo calcolò per le ruote dell'@exr:pidm-compute [@biggs1999].

## Dove porta questo capitolo

Il Capitolo 5 calcola i prodotti tensoriali di gruppi abeliani a partire dai loro fattori invarianti. A7 dimostra il @thm:proj-steinitz per ogni dominio di Dedekinde completa così il quadro della @sec:pidm-beyond, e T2 lo usa per gli anelli degli interi. D3 dimostra il teorema di Kirchhoff sugli alberi, che l'ultima sezione di questo capitolo collega al gruppo critico.

In Mathlib [@mathlib2026], `Module.Basis.SmithNormalForm` e `Submodule.smithNormalForm` forniscono una base di un modulo libero su un dominio a ideali principali adattata a un sottomodulo, il contenuto del @thm:snf-smith. `ZMod.chineseRemainder` è l'isomorfismo di anelli dell'@exr:pidm-lean, e `Matrix.aeval_self_charpoly` è il teorema di Cayley-Hamilton. La forma normale di Hermite e il gruppo critico di un grafo non sono ancora in Mathlib.

## Altri libri

[@dummitfoote2004, Capitolo 12] dimostra il teorema di struttura e ne deduce le forme razionale e di Jordan, con molte matrici svolte. [@godsil2001, Capitolo 14] tratta il gioco dei gettoni, gli stati ricorrenti e il gruppo critico di un grafo.
