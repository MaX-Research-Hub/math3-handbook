---
title: Riepilogo
source: content/F2-logic/06-first-order-deduction/summary.md
source_hash: "a18f400f"
translator: agent
reviewed_by: ""
---

- La regola ${\forall}\mathrm{E}$ deriva $\varphi[t/x]$ da $\forall x \, \varphi$, e ${\forall}\mathrm{I}$ deriva $\forall x \, \varphi$ da $\varphi$ (@def:fnd-forall-rules). I termini devono essere sostituibili.
- La condizione sulla variabile propria di ${\forall}\mathrm{I}$ afferma che $x$ non è libera in un'ipotesi aperta della premessa (@def:fnd-eigenvariable). È la forma formale di «sia $x$ arbitrario», e senza di essa le regole derivano enunciati falsi (@fig:fnd-faulty-forall).
- La regola ${\exists}\mathrm{I}$ deriva $\exists x \, \varphi$ da un'istanza $\varphi[t/x]$. La regola ${\exists}\mathrm{E}$ deriva $\psi$ da $\exists x \, \varphi$ e da una derivazione di $\psi$ da $\varphi$, con $x$ non libera in $\psi$ né in un'altra ipotesi aperta (@def:fnd-exists-rules). È la forma di «sia $x$ tale che».
- Le regole per l'uguaglianza sono $t = t$ e la sostituzione di $t$ con $u$ da $t = u$ (@def:fnd-equality-rules). Simmetria, transitività e congruenza ne conseguono (@prop:fnd-equality-derived).
- Le derivazioni del primo ordine usano queste regole e quelle del Capitolo 3 (@def:fnd-derivable). Esse derivano le leggi di negazione dei quantificatori (@prop:fnd-quantifier-negation), lo scambio $\exists x \, \forall y \, \varphi \vdash \forall y \, \exists x \, \varphi$ (@prop:fnd-exchange), la formula del bevitore (@prop:fnd-drinker) e fatti sui gruppi a partire dai loro assiomi (@prop:fnd-group-identity).
- Correttezza: se $\Gamma \vdash \varphi$, allora $\Gamma \models \varphi$ (@thm:fnd-soundness). I casi di ${\forall}\mathrm{I}$ e ${\exists}\mathrm{E}$ usano il lemma di coincidenza, ed è lì che serve la condizione sulla variabile propria. Un contromodello dimostra che non esiste alcuna derivazione (@cor:fnd-countermodel).
- Una teoria è un insieme di enunciati, ed è coerente quando non deriva $\bot$ (@def:fnd-consistent-theory). Una teoria che ammette un modello è coerente (@cor:fnd-consistent-if-model). Il teorema di deduzione vale per gli enunciati (@thm:fnd-deduction).
- Un verificatore controlla le condizioni sulla variabile propria nella stessa visita delle regole, con una pila delle condizioni in vigore (@alg:fnd-eigenvariable). Il suo costo cresce con il numero di passi su quantificatori lungo un cammino (@prop:fnd-check).
