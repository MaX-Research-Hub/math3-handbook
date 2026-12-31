---
title: Il teorema come pushout
source: content/G5-algebraic-topology/03-van-kampen/07-svk-link-f6.md
source_hash: "e4ab066a"
translator: agent
reviewed_by: ""
---

F6 ha promesso che il gruppo fondamentale trasforma un'unione di insiemi aperti in un pushout di gruppi. Questa sezione enuncia il teorema in quel linguaggio e mostra dove si ferma. Il resto del volume non dipende da esso.

## Gruppi fondamentali di un pushout {#sec:svk-pushout-link link=F6}

F6 ha formulato questa promessa nell'@ex:lim-pushouts. Sia $X = U \cup V$ con $U$ e $V$ aperti, e sia $x_0 \in U \cap V$. Il quadrato delle inclusioni, con $U \cap V$ in un angolo e $X$ nell'angolo opposto, è un quadrato pushout nella categoria degli spazi nel senso della @def:lim-pullback. Una coppia di applicazioni $U \to Z$ e $V \to Z$ che coincidono su $U \cap V$ si incolla in un'unica applicazione $X \to Z$ per il lemma di incollaggio per insiemi aperti (@thm:tmap-pasting), e l'applicazione incollata è l'unica con queste restrizioni. Il funtore $\pi_1$ manda il quadrato in un quadrato di gruppi, che commuta poiché $\pi_1$ rispetta la composizione. La parte 2 del @thm:svk-van-kampen dice che $\pi_1(X, x_0)$ è il prodotto amalgamato $\pi_1(U) \ast_{\pi_1(U \cap V)} \pi_1(V)$. Per la proprietà universale dopo la @def:svk-amalgam, questo prodotto amalgamato è il pushout di gruppi dell'@ex:lim-pushouts. Quindi il teorema dice che $\pi_1$ conserva questi pushout, quando $U$, $V$ e $U \cap V$ sono connessi per archi.

## I gruppoidi {#sec:svk-groupoid-link link=F6}

Per la circonferenza unitaria coperta da due archi aperti, il pushout dei gruppi è banale, quindi $\pi_1$ non conserva tutti i pushout di spazi (@exr:svk-arcs-circle). La risposta di Brown [@brown1967] è di considerare più di un punto base. Sia $A$ un insieme di punti di $X$. Il gruppoide fondamentale $\pi_1(X, A)$ è la categoria i cui oggetti sono i punti di $A$. I suoi morfismi da $a$ a $b$ sono le classi di cammini da $a$ a $b$ a meno di omotopia con estremi fissi, composti per giustapposizione di cammini. Ogni morfismo ha un inverso, il cammino inverso, quindi è un gruppoide nel senso della @def:cat-groupoid. Il gruppo dei morfismi da $a$ a se stesso è $\pi_1(X, a)$.

Il teorema di Brown, che enunciamo senza dimostrare, è il seguente. Sia $X = U \cup V$ con $U$ e $V$ aperti, e supponi che $A$ incontri ogni componente per archi di $U$, $V$ e $U \cap V$. Allora il quadrato dei gruppoidi $\pi_1(U \cap V, A)$, $\pi_1(U, A)$, $\pi_1(V, A)$ e $\pi_1(X, A)$ è un pushout nella categoria dei gruppoidi. Quando $U \cap V$ è connesso per archi e $A = \{ x_0 \}$, si riduce al @thm:svk-van-kampen.

Per la circonferenza unitaria, sia $A = \{ p, q \}$ con un punto in ogni componente di $U \cap V$. In $\pi_1(U, A)$ c'è esattamente un morfismo $a$ da $p$ a $q$, la classe del cammino attraverso $U$, poiché $U$ è contraibile. Allo stesso modo $\pi_1(V, A)$ ha esattamente un morfismo $b$ da $p$ a $q$. Il gruppoide $\pi_1(U \cap V, A)$ ha solo le identità, poiché $p$ e $q$ stanno in componenti diverse. Il pushout è il gruppoide libero generato dai due archi $a$ e $b$ da $p$ a $q$. Il suo gruppo in $p$ consiste nelle parole $(a b^{-1})^n$, nell'ordine dei cammini, ed è il gruppo ciclico infinito generato da $a b^{-1}$, il laccio che esce attraverso $U$ e rientra attraverso $V$. Quindi il teorema di Brown dà $\pi_1(S^1) \cong \mathbb{Z}$ a partire da due archi, il caso che il @thm:svk-van-kampen non può trattare.
