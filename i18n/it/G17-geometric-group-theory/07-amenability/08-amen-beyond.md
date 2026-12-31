---
title: Oltre i sottogruppi liberi
source: content/G17-geometric-group-theory/07-amenability/08-amen-beyond.md
source_hash: "9878eaef"
translator: agent
reviewed_by: ""
---

Un sottogruppo libero di rango $2$ rende un gruppo non amenabile (@cor:amen-free-subgroup). È questa l'unica ragione? Nel 1957 Day osservò che non si sapeva [@day1957], e la domanda oggi si chiama problema di von Neumann e Day. I risultati di questa sezione sono enunciati senza dimostrazione, con le fonti.

## Gruppi lineari

Per i gruppi di matrici la risposta è sì.

::: theorem thm:amen-tits (L'alternativa di Tits, enunciato)
Sia $K$ un campo e sia $G$ un sottogruppo di $GL(n, K)$. Supponi che $G$ sia finitamente generato oppure che $K$ abbia caratteristica $0$. Allora vale esattamente una delle due condizioni seguenti:

1. $G$ ha un sottogruppo risolubile di indice finito;
2. $G$ contiene un gruppo libero di rango $2$.
:::

Tits dimostrò questo risultato nel 1972 [@tits1972]. Druţu e Kapovich danno una dimostrazione per i gruppi finitamente generati in [@drutukapovich2018, Teorema 15.3], e tolgono questa condizione per la caratteristica $0$ nel Theorem 15.23. I due casi si escludono a vicenda per il @cor:amen-solvable e il @cor:amen-free-subgroup. Quindi un gruppo come in questo teorema è amenabile esattamente nel caso 1. Qualche condizione serve. Sia $K$ un campo infinito di caratteristica $p$ in cui ogni elemento sta in un sottocampo finito. Allora $GL(2, K)$ è unione di gruppi finiti come nel @thm:amen-closure, quindi è amenabile. Ma non ha nessun sottogruppo risolubile di indice finito, poiché contiene i gruppi $SL(2, k)$ per campi finiti $k$ arbitrariamente grandi.

## Gruppi senza sottogruppi liberi

Per tutti i gruppi la risposta è no. I primi esempi arrivarono intorno al 1980.

- Olshanskii costruì gruppi infiniti in cui ogni sottogruppo proprio è ciclico, e dimostrò che alcuni di essi non sono amenabili [@olshanskii1980]. Un gruppo libero di rango $2$ ha sottogruppi propri non ciclici, quindi questi gruppi non ne contengono nessuno.
- Adian trattò i gruppi di Burnside liberi $B(m, n)$, i più grandi gruppi con $m$ generatori in cui $x^n = 1$ per ogni $x$. Non sono amenabili per $m \geq 2$ e $n \geq 665$ dispari [@adian1983]. Tutti gli elementi hanno ordine finito, quindi non c'è nessun sottogruppo libero.
- Monod trovò esempi che si possono descrivere in poche righe [@monod2013].

::: theorem thm:amen-monod (Monod, enunciato)
Sia $H$ il gruppo degli omeomorfismi di $\mathbb{R}$ formati da un numero finito di pezzi $x \mapsto \frac{px + q}{rx + s}$ con numeri reali $p, q, r, s$ e $ps - qr = 1$. Allora $H$ non è amenabile e non ha nessun sottogruppo libero di rango $2$.
:::

Per la @prop:amen-local anche qualche sottogruppo finitamente generato di $H$ non è amenabile. Per il @thm:amen-tits nessuno di questi gruppi è un gruppo di matrici su un campo di caratteristica $0$.

*Il gruppo di Thompson $F$.* Questo è il gruppo degli omeomorfismi crescenti di $[0, 1]$ con un numero finito di pezzi lineari, le cui pendenze sono potenze di $2$ e i cui punti di rottura sono frazioni $m/2^k$. È finitamente generato, non è elementare amenabile [@cannonfloydparry1996, Teorema 4.10], e non ha nessun sottogruppo libero di rango $2$ [@brinsquier1985]. Per più di quarant'anni non si è saputo se $F$ è amenabile, e affermazioni in tutti e due i sensi si sono rivelate sbagliate. Un preprint di OpenAI di settembre 2026 afferma che $F$ non è amenabile [@openai2026thompson]. Kim e Lodha [@kimlodha2026] e Juschenko [@juschenko2026] hanno scritto versioni più brevi dell'argomentazione. Nessuno di questi testi è ancora stato sottoposto a revisione, e noi non abbiamo controllato le dimostrazioni.

## Un gruppo libero che sposta poco i punti

La domanda ha risposta sì se chiediamo meno di un sottogruppo. Un sottogruppo $F_2$ di $G$ agisce sull'insieme $G$ con $x \mapsto xg^{-1}$. Questa azione è libera e ogni elemento sposta tutti i punti della stessa distanza limitata $|g|$. Whyte ha dimostrato che azioni di questo tipo esistono anche quando non c'è un sottogruppo [@whyte1999].

::: theorem thm:amen-whyte (Whyte, enunciato)
Sia $G$ un gruppo infinito finitamente generato con una metrica delle parole. Allora $G$ non è amenabile esattamente quando il gruppo libero $F_2$ ha un'azione libera sull'insieme $G$ tale che per ogni $w \in F_2$ le distanze $d(x, wx)$ con $x \in G$ sono limitate.
:::

Una direzione segue dai nostri teoremi. Supponi che $F_2$ agisca in questo modo. Scegli un punto $x_0$ in ogni orbita, così ogni punto dell'orbita è $wx_0$ per un'unica parola ridotta $w$. Definisci $\varphi(wx_0) = w'x_0$, dove $w'$ è $w$ privata della sua prima lettera, e $\varphi(x_0) = x_0$. Allora $w' = s^{-1}w$ per una lettera $s$, quindi $\varphi$ sposta ogni punto di una distanza limitata. L'applicazione $\varphi$ assume ogni valore almeno tre volte. Per il @thm:amen-two-to-one $G$ non è amenabile. L'altra direzione usa di nuovo il lemma delle nozze. Druţu e Kapovich enunciano il teorema per grafi in [@drutukapovich2018, Teorema 18.10]. La forma originale riguarda gli spazi metrici uniformemente discreti di geometria limitata. Uno spazio di questo tipo non è amenabile esattamente quando si può dividere in copie dell'albero di $F_2$, con una sola costante di distorsione per tutte le copie.

::: check chk:amen-beyond
1. Un gruppo amenabile può avere come sottogruppo uno dei gruppi di Adian?
2. Il gruppo $SL(2, \mathbb{Z})$ non è amenabile. Quale caso del @thm:amen-tits vale per il gruppo di tutte le matrici triangolari superiori in $GL(n, \mathbb{R})$?
3. Per $G = \mathbb{Z}$ dimostra direttamente che non esiste nessuna azione come nel @thm:amen-whyte.
:::
