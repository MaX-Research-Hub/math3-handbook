---
title: Tutti i modi
source: content/S1-numbers-to-100/04-make-ten/02-all-the-ways.md
source_hash: "1e1e0279"
translator: agent
reviewed_by: ""
---

Il numero 7 è 5 e 2. È anche 4 e 3, e 6 e 1. Un numero può dividersi in due parti in più di un modo. Come facciamo a essere sicuri di aver trovato tutti i modi?

Comincia con tutti i gettoni scuri. Poi, a ogni passo, gira un gettone, che diventa bianco. La @fig:split-six lo mostra con 6 gettoni. La parte scura diminuisce di uno a ogni passo, e la parte bianca aumenta di uno. Il tutto resta 6.

::: figure fig:split-six {fig=s1-split-six width=0.48}
Sei gettoni: ogni riga ha un gettone bianco in più della riga sopra. A destra, le due parti di ogni riga.
:::

Le righe vanno da «6 e 0» a «0 e 6». La parte scura prende ogni numero da 6 a 0, una volta sola. Quindi nessun modo viene saltato e nessun modo viene trovato due volte. Ci sono 7 modi per 6.

Guarda le righe «4 e 2» e «2 e 4». Gli stessi due numeri formano 6, nell'altro ordine. Quando sai che 4 e 2 formano 6, sai anche che 2 e 4 formano 6.

::: example ex:ways-for-four (Tutti i modi per 4)
Comincia con 4 gettoni scuri e a ogni passo girane uno: 4 e 0, 3 e 1, 2 e 2, 1 e 3, 0 e 4. Ci sono 5 modi per 4.
:::

## Gioco: Scuoti e rovescia

Un gioco per uno o due giocatori. Ti servono 6 gettoni scuri da un lato e bianchi dall'altro, un bicchiere e un foglio. Le monete vanno bene: testa vale scuro e croce vale bianco.

1. Metti i gettoni nel bicchiere. Scuoti il bicchiere e rovescia i gettoni sul tavolo, come nella @fig:shake-spill.
2. Conta i gettoni scuri e i gettoni bianchi. Di' le parti: «4 e 2 formano 6».
3. Scrivi le due parti su un foglio. Se hai già quella coppia, metti un segno accanto.
4. Gioca finché non hai trovato tutti i 7 modi per 6. Quale modo esce più spesso?

::: figure fig:shake-spill {fig=s1-shake-spill width=0.74}
(a) Scuoti il bicchiere. (b) I gettoni sul tavolo: alcuni sono scuri, e alcuni sono bianchi.
:::

::: check chk:all-the-ways
1. Trova un modo per dividere 5 in due parti.
2. Quanti modi ci sono per dividere 6 in due parti, nella @fig:split-six?
3. 3 e 5 formano 8. Quanto fanno 5 e 3?
:::
