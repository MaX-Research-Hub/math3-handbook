---
title: Riepilogo
source: content/F7-type-theory/09-inductive-constructions/summary.md
source_hash: "09a43da9"
translator: agent
reviewed_by: ""
---

- Il calcolo delle costruzioni induttive è il calcolo delle costruzioni con i sort $\mathrm{Sort}\,u$, un ambiente globale di definizioni e dichiarazioni induttive, e passi δ e passi ι (@fig:cic-opening, @fig:cic-family). Coq e Lean ne sono due versioni.
- Il giudizio $\mathcal{E}; \Gamma \vdash t : A$ ha un ambiente e un contesto (@def:cic-environment). Un tipo Π ha livello $\mathrm{imax}(u, v)$, quindi `Prop` è impredicativo, e la conversione è generata da β, δ, ι ed η (@def:cic-judgement, @fig:cic-conversion).
- Una dichiarazione è ammissibile quando è tipata, uniforme nei parametri, strettamente positiva e sta nel suo universo (@def:cic-inductive). I tipi mutui sono un'unica famiglia su un indice (@prop:cic-mutual), e i tipi annidati sono tipi mutui (@def:cic-nested, @thm:cic-nested-reduction, @fig:cic-nested).
- Coq controlla i punti fissi con la condizione di guardia (@def:cic-guard, @fig:cic-guard), mentre Lean conosce solo i ricursori. Ciascuno dei due si può scrivere con l'altro (@prop:cic-recursor-guard).
- La riduzione è confluente (@thm:cic-confluence) e conserva il tipo (@thm:cic-subject-reduction), e i tipi sono unici a meno di conversione (@prop:cic-unique-type). La normalizzazione di Werner (@thm:cic-sn) rende decidibile la verifica dei tipi (@thm:cic-decidable).
- Il kernel in Go inferisce i tipi, riduce alla forma normale debole di testa e verifica la conversione con riduzione δ pigra (@alg:cic-kernel, @alg:cic-whnf, @alg:cic-defeq, @fig:cic-kernel). Accetta $n + 0 = n$ per conversione, rifiuta $0 + n = n$ (@prop:cic-nat-add, @fig:cic-trace), ed è corretto (@prop:cic-kernel-sound).
- In Lean, l'uguaglianza definizionale non è transitiva (@prop:cic-transitivity, @fig:cic-transitivity), e c'è un termine tipato senza forma normale (@prop:cic-abel-coquand).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{E}$ | un ambiente globale di assiomi, definizioni e dichiarazioni induttive | @sec:cic-rules |
| $\mathcal{E}; \Gamma \vdash t : A$ | $t$ ha tipo $A$ nell'ambiente $\mathcal{E}$ con il contesto $\Gamma$ | @sec:cic-rules |
| $\mathrm{Sort}\,u$ | il sort di livello $u$, con $\mathrm{Prop} = \mathrm{Sort}\,0$ e $\mathrm{Type}\,u = \mathrm{Sort}\,(u+1)$ | @sec:cic-rules |
| $\mathrm{imax}(u, v)$ | il livello di un tipo Π: 0 se $v = 0$, e $\max(u, v)$ altrimenti | @sec:cic-rules |
| $c \to_\delta t$ | il passo δ che sviluppa la definizione $c := t$ | @sec:cic-rules |
