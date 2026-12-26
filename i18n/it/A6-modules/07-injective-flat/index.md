---
title: Moduli iniettivi e piatti, e localizzazione
source: content/A6-modules/07-injective-flat/index.md
source_hash: "1c841dc8"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 ha studiato i moduli proiettivi $P$, per i quali $\operatorname{Hom}_R(P, -)$ è esatto. I Capitoli 5 e 6 hanno mostrato che $\operatorname{Hom}_R(-, N)$ e $- \otimes_R N$ perdono l'esattezza a un estremo. Questo capitolo studia i moduli che la conservano. Un modulo $E$ è iniettivo quando $\operatorname{Hom}_R(-, E)$ è esatto, e un modulo $N$ è piatto quando $- \otimes_R N$ è esatto. Su $\mathbb{Z}$, il gruppo $\mathbb{Q}$ è iniettivo e piatto, $\mathbb{Z}$ è piatto e non iniettivo, $\mathbb{Q}/\mathbb{Z}$ è iniettivo e non piatto, e $\mathbb{Z}/6$ non è né l'uno né l'altro. Il criterio di Baer riduce l'iniettività alle applicazioni dagli ideali. Su $\mathbb{Z}$ afferma che un gruppo è iniettivo esattamente quando ogni suo elemento è divisibile per ogni $n \geq 1$. Le localizzazioni $S^{-1}R$ sono piatte, e la localizzazione ci permette di studiare un modulo un primo alla volta. La @fig:injf-opening mostra la proprietà che definisce i moduli iniettivi.

::: figure fig:injf-opening {fig=a6-injf-opening width=0.95}
Estensione di applicazioni in un modulo. (a) $E$ è iniettivo quando, per ogni applicazione iniettiva $i: A \to B$, ogni applicazione $f: A \to E$ si estende a un'applicazione $g: B \to E$ con $gi = f$. (b) L'inclusione $2\mathbb{Z} \subset \mathbb{Z}$ e l'applicazione $f$ con $f(2) = 1$. In $\mathbb{Q}$, $f$ si estende con $g(1) = 1/2$. In $\mathbb{Z}$ non si estende, poiché nessun intero $g(1)$ soddisfa $2g(1) = 1$.
:::

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un modulo è iniettivo, mediante la proprietà di estensione, il criterio di Baer e, su un dominio a ideali principali, la divisibilità;
- calcolare in $\mathbb{Q}/\mathbb{Z}$ e nei gruppi di Prüfer $\mathbb{Z}(p^\infty)$, e immergere ogni modulo in un modulo iniettivo;
- stabilire se un modulo è piatto, e usare il fatto che su un dominio a ideali principali piatto significa privo di torsione;
- costruire la localizzazione $S^{-1}M$, calcolare le localizzazioni di un gruppo abeliano finito, e identificare $S^{-1}M$ con $S^{-1}R \otimes_R M$;
- dimostrare che un modulo è nullo, o che un'applicazione è iniettiva o suriettiva, con una verifica in ogni ideale massimale.

## Prerequisiti

Dal Capitolo 6 servono l'esattezza a sinistra di Hom e l'aggiunzione tensore-Hom (@thm:hadj-left-exact, @thm:hadj-adjunction). Dal Capitolo 5 servono il [[tensor-product-modules|prodotto tensoriale di moduli]] e le sue regole (@def:tnsm-tensor-product, @thm:tnsm-universal, @prop:tnsm-unit, @prop:tnsm-direct-sums, @thm:tnsm-right-exact). Dal Capitolo 3 servono i [[projective-module|moduli proiettivi]] (@def:proj-projective, @thm:proj-equivalent), e dal Capitolo 2 le [[short-exact-sequence|successioni esatte brevi]] (@ex:exsq-two). Da A4 servono gli [[multiplicative-set|insiemi moltiplicativi]] e gli [[ring-of-fractions|anelli di frazioni]] (@def:idom-multiplicative-set, @def:idom-ring-of-fractions, @prop:idom-local), gli [[torsion-element|elementi di torsione]] (@def:modh-torsion), gli [[maximal-ideal|ideali massimali]] (@prop:rquo-maximal-exists), gli addendi diretti (@prop:modh-summand), la @prop:snf-crt-split e il @cor:snf-torsion-free. Da A2 serve il [[zorns-lemma|lemma di Zorn]] (@thm:fld-zorn).
