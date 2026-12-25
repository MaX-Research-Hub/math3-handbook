---
title: Note
source: content/F2-logic/10-peano-arithmetic/notes.md
source_hash: "8b05e0b5"
translator: agent
reviewed_by: ""
---

## Storia

R. Dedekind caratterizzò i numeri naturali con la proprietà di induzione nel 1888 e dimostrò che due sistemi qualsiasi con questa proprietà sono isomorfi [@dedekind1888]. G. Peano espose assiomi per i numeri naturali in una notazione formale nel 1889 [@peano1889]. Entrambi usarono l'induzione per tutti i sottoinsiemi. T. Skolem costruì un modello degli enunciati veri dell'aritmetica che non è isomorfo a $\mathbb{N}$ [@skolem1934]. La teoria debole $\mathsf{Q}$ porta il nome di R. M. Robinson. M. Presburger dimostrò la completezza e la decidibilità della teoria dell'addizione con l'eliminazione dei quantificatori [@presburger1929]. R. Goodstein introdusse le sue successioni e dimostrò con gli ordinali che ciascuna di esse raggiunge $0$ [@goodstein1944]. L. Kirby e J. Paris dimostrarono che $\mathsf{PA}$ non dimostra questo fatto [@kirby1982] e J. Paris e L. Harrington trovarono il teorema di Ramsey rafforzato che $\mathsf{PA}$ non dimostra [@paris1977]. Il teorema di Tennenbaum e il tipo d'ordine dei modelli non standard numerabili sono trattati nel libro di R. Kaye [@kaye1991].

## Dove porta questo capitolo

Il Capitolo 11 codifica formule e dimostrazioni con numeri. Enuncia che ogni funzione calcolabile è definita in $\mathfrak{N}$ da una formula $\Sigma_1$ e usa il fatto, visto nella @sec:pa-proves, che $\mathsf{Q}$ dimostra ogni enunciato $\Sigma_1$ vero. Da qui arriva ai teoremi d'incompletezza di Gödel, che danno enunciati che $\mathsf{PA}$ non decide. F3, *Teoria degli insiemi*, costruisce gli ordinali minori di $\varepsilon_0$ e dimostra con essi il punto 1 del @thm:pa-goodstein. F5, *Calcolabilità*, definisce le funzioni calcolabili della @sec:pa-independent. F8, *Teoria dei modelli*, studia più in dettaglio i modelli di $\mathsf{PA}$. F13, *Teoria della dimostrazione*, misura la forza di $\mathsf{PA}$ con l'ordinale $\varepsilon_0$, e questo spiega i risultati sulle successioni di Goodstein.

## Altri libri

R. Kaye, *Models of Peano Arithmetic* [@kaye1991], è il testo di riferimento sui modelli non standard: tratta l'overspill, il tipo d'ordine, il teorema di Tennenbaum e il teorema di Paris-Harrington. H. Enderton, *A Mathematical Introduction to Logic* [@enderton2001], studia le teorie dei numeri naturali con successore, con ordine, con addizione e con moltiplicazione, in ordine di forza. H.-D. Ebbinghaus, J. Flum e W. Thomas, *Mathematical Logic* [@ebbinghaus2021], e D. van Dalen, *Logic and Structure* [@vandalen2013], trattano i modelli non standard dell'aritmetica e i limiti degli assiomi del primo ordine per $\mathbb{N}$.
