---
title: Sei pronto?
source: content/G13-schemes/00-front/02-g13-are-you-ready.md
source_hash: "07462b4b"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro utilizza da A7 Algebra commutativa, F6 Teoria delle categorie e G7 Varietà algebriche, e da A6, un prerequisito di questi. Ha 15 domande. Svolgile con una matita e senza computer. La maggior parte delle persone impiega circa 45 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:g13-answers, e ogni risposta indica la sezione che insegna la competenza corrispondente.

Se rispondi bene a 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella relativa risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande 1, 12 e 13 servono dal Capitolo 1 in poi, le domande 2, 3 e 9 dal Capitolo 2 in poi, e le domande 10 e 11 dal Capitolo 4 in poi. La domanda 6 serve per il Capitolo 5, e le domande 5 e 14 per i Capitoli 6 e 7. Le domande 4 e 7 servono per il Capitolo 8, la domanda 8 per il Capitolo 9, la domanda 15 per il Capitolo 10, e la domanda 7 di nuovo per il Capitolo 11.

In tutte le domande $k$ è un campo, e tutti gli anelli sono commutativi.

## Anelli commutativi

1. Trova tutti gli ideali primi e tutti gli elementi nilpotenti di $\mathbb{Z}/12$. Poi fai lo stesso per $k[x]/(x^2)$.
2. Descrivi l'anello $\mathbb{Z}[i]/(p)$ per $p = 2$, $p = 3$ e $p = 5$. Quanti ideali primi ha in ogni caso?
3. Descrivi la localizzazione $\mathbb{Z}[1/6]$ di $\mathbb{Z}$ rispetto all'elemento 6, e i suoi ideali primi. Poi, siano $f$ e $g$ due elementi che generano l'ideale unità di un anello $A$, e sia $m$ un elemento di un $A$-modulo $M$. Supponi che $m$ vada in $0$ in $M_f$ e in $M_g$. Dimostra che $m = 0$.
4. Sia $A$ un anello locale con ideale massimale $\mathfrak{m}$, e sia $M$ un $A$-modulo di tipo finito. Le classi di $m_1, \dots, m_r$ generano $M/\mathfrak{m}M$. Dimostra che $m_1, \dots, m_r$ generano $M$. Perché il modulo $\mathbb{Q}$ su $\mathbb{Z}_{(p)}$ non contraddice questo fatto?
5. Sia $R$ l'anello delle frazioni con denominatore dispari. Dimostra che per ogni $x \neq 0$ in $\mathbb{Q}$, almeno uno tra $x$ e $1/x$ appartiene a $R$. Trova un intero $n$ tale che le tre componenti di $2^n(3/4, 5/6, 1)$ appartengano a $R$ e almeno una di esse sia un'unità di $R$.
6. Trova la chiusura integrale di $\mathbb{Z}[\sqrt{5}]$ nel suo campo delle frazioni.
7. La moltiplicazione per 2 è un'applicazione iniettiva $\mathbb{Z} \to \mathbb{Z}$. È ancora iniettiva dopo aver preso il prodotto tensoriale con $\mathbb{Z}/2$? E con $\mathbb{Q}$? Quali tra i $\mathbb{Z}$-moduli $\mathbb{Q}$, $\mathbb{Z}/2$ e $\mathbb{Z}[x]/(2x)$ sono piatti?
8. Sia $I$ l'ideale $(2, 1 + \sqrt{-5})$ di $\mathbb{Z}[\sqrt{-5}]$. Dimostra che $I^2 = (2)$ e che $I$ non è un ideale principale.

## Prodotti tensoriali, categorie e fasci

9. Calcola $\mathbb{Z}/4 \otimes_{\mathbb{Z}} \mathbb{Z}/6$, $k[x] \otimes_k k[y]$ e $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$.
10. Qual è il pullback di due applicazioni tra insiemi $X \to Z$ e $Y \to Z$? Qual è il pullback nella categoria opposta della categoria degli anelli commutativi?
11. Sia $F$ il funtore che manda un anello $A$ nell'insieme delle coppie $(a, b)$ in $A^2$ con $ab = 1$. Quale anello rappresenta $F$? Quali sono le trasformazioni naturali da $F$ al funtore che manda un anello nel suo insieme degli elementi?
12. Per un aperto $U$ di $\mathbb{R}$, sia $P(U)$ l'insieme delle funzioni continue limitate $U \to \mathbb{R}$. Il prefascio $P$ è un fascio? Qual è la sua fascificazione? Come si confrontano le spighe dei due?
13. Sia $f$ l'applicazione da uno spazio $X$ a un punto. Descrivi $f_\ast\mathcal{F}$ per un fascio $\mathcal{F}$ su $X$, e $f^{-1}G$ per un insieme $G$, visto come fascio sul punto.

## Varietà

14. Sia $k$ algebricamente chiuso, e sia $C$ la curva $xy = 1$ in $\mathbb{A}^2$. Dimostra che la proiezione $(x, y) \mapsto y$ manda $C$ su un insieme non chiuso in $\mathbb{A}^1$. Ora incorpora $\mathbb{A}^2$ in $\mathbb{P}^1 \times \mathbb{A}^1$, con $x$ coordinata su $\mathbb{P}^1$. Quale punto aggiunge la chiusura di $C$, e qual è l'immagine della chiusura?
15. Sia $k$ algebricamente chiuso. Trova i punti singolari della curva piana $y^2 = x^3 - x$. Tratta separatamente il caso di caratteristica 2.
