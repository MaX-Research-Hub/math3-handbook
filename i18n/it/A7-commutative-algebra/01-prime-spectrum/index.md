---
title: Ideali primi e spettro
source: content/A7-commutative-algebra/01-prime-spectrum/index.md
source_hash: "42dd0801"
translator: agent
reviewed_by: ""
---

Un polinomio $f \in \mathbb{C}[x]$ è una funzione sulla retta $\mathbb{C}$, e il suo valore in $a$ è il resto della divisione di $f$ per $x - a$. Un intero $n$ ha un valore in ogni primo $p$ nello stesso modo, il resto $n \bmod p$ in $\mathbb{F}_p$. Così $12$ si annulla in $2$ e in $3$, e in nessun altro primo. Un polinomio in $\mathbb{Z}[x]$ ha valori di tutti e due i tipi. Su quali punti vive $\mathbb{Z}[x]$, e che forma hanno (@fig:prsp-opening)?

::: figure fig:prsp-opening {fig=a7-prsp-opening width=0.95}
Il disegno di Mumford di $\operatorname{Spec}\mathbb{Z}[x]$. Sopra ogni primo $p$ della riga inferiore sta la fibra $V(p)$, una copia della retta su $\mathbb{F}_p$. La curva $V(x^2 + 1)$ incontra la fibra sopra $5$ in due punti, le fibre sopra $3$ e $7$ in un punto ciascuna, e la fibra sopra $2$ in un punto in cui è tangente.
:::

La risposta di questo capitolo è lo spettro primo. I suoi punti sono gli ideali primi dell'anello, e ogni elemento dell'anello ha un valore in ogni punto, in un campo che dipende dal punto. Gli elementi che si annullano in ogni punto sono gli elementi nilpotenti. Gli insiemi di punti dove alcuni elementi si annullano sono gli insiemi chiusi di una topologia, la topologia di Zariski. Gli ideali radicali corrispondono agli insiemi chiusi, gli ideali primi corrispondono agli insiemi chiusi irriducibili, e i primi minimali corrispondono alle componenti irriducibili. Le catene più lunghe di insiemi chiusi irriducibili misurano la dimensione. Scopriamo che $\mathbb{Z}$ ha dimensione $1$ e $\mathbb{Z}[x]$ dimensione $2$, quindi la @fig:prsp-opening è una superficie.

## Obiettivi

Dopo questo capitolo saprai:

- elencare i primi di $\mathbb{Z}/n$, $k[x]$ e $\mathbb{Z}[x]$, e leggere gli elementi di un anello come funzioni sullo spettro;
- dimostrare che il nilradicale è l'intersezione degli ideali primi, e calcolare il radicale di un ideale;
- determinare gli insiemi chiusi e gli aperti principali di uno spettro, e dimostrare che è quasicompatto;
- passare dagli ideali radicali agli insiemi chiusi, dagli ideali primi agli insiemi chiusi irriducibili, e dai primi minimali alle componenti irriducibili;
- determinare i primi minimali di un ideale monomiale, e i punti chiusi di $\operatorname{Spec}\mathbb{Z}[x]$ su una curva;
- calcolare la dimensione di Krull e le altezze in anelli piccoli, e dimostrare che $\mathbb{Z}[x]$ ha dimensione $2$.

## Prerequisiti

Da A4 servono [[commutative-ring|anelli commutativi]], [[ideal|ideali]], [[nilpotent-element|elementi nilpotenti]], [[idempotent-element|elementi idempotenti]] e [[ring-homomorphism|omomorfismi di anelli]] (Capitolo 1). Servono [[quotient-ring|anelli quoziente]] con il teorema di corrispondenza, e [[prime-ideal|ideali primi]] e [[maximal-ideal|ideali massimali]] (Capitolo 2). Servono [[principal-ideal-domain|domini a ideali principali]] (Capitolo 4), [[multivariate-polynomial-ring|anelli di polinomi in più variabili]] e il [[gauss-lemma|lemma di Gauss]] (Capitolo 5). Servono [[product-ring|prodotti di anelli]] con il [[ring-chinese-remainder|teorema cinese dei resti]] (Capitolo 7), e [[noetherian-ring|anelli noetheriani]] con [[affine-variety|varietà affini]] (Capitolo 11). Da A2, Capitolo 1, serve il [[zorns-lemma|lemma di Zorn]].
