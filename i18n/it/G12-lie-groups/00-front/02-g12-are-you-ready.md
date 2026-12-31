---
title: Sei pronto?
source: content/G12-lie-groups/00-front/02-g12-are-you-ready.md
source_hash: "1139397f"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro utilizza da G4 Varietà, G5 Topologia algebrica, A9 Algebre di Lie, N6 Misura e N7 Analisi funzionale. Ha 16 domande. Svolgile con una matita e senza computer. La maggior parte delle persone impiega circa 70 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:g12-answers, e ogni risposta indica la sezione che insegna la competenza corrispondente.

Se ne ottieni 13 o più giuste, comincia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata dalla relativa risposta prima di arrivare al capitolo di questo libro che ne ha bisogno. Le domande 1, 2 e 5 e la forma di Killing della domanda 9 servono per il Capitolo 1, e la domanda 3 per il Capitolo 2. Le domande 4 e 8 servono per il Capitolo 3, e le domande 6 e 7 e le superfici della domanda 5 per il Capitolo 4. Le domande 13 e 14 servono per il Capitolo 5, il prodotto tensoriale della domanda 9 per il Capitolo 6, e le domande 15 e 16 per il Capitolo 7. Le domande 10 e 11 servono per il Capitolo 8, e la domanda 12 per il Capitolo 9.

## Varietà e gruppi di Lie

1. Descrivi le matrici dell'algebra di Lie di $SU(2)$ e trova la sua dimensione. Dimostra con un calcolo che $XY - YX$ appartiene ad essa quando $X$ e $Y$ vi appartengono. Qual è la dimensione di $SU(3)$?
2. Siano $H = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ e $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$. Calcola $e^{sH}e^{tN}$ e $e^{sH + tN}$ per $s \ne 0$. Sono uguali per $s = t = 1$? Quale parentesi spiegano la risposta?
3. Trova tutti gli omomorfismi lisci $F \colon U(1) \to U(1)$. Per ognuno di essi trova il numero di punti in $F^{-1}(z)$ e il grado di $F$.
4. Il gruppo $SU(3)$ agisce sulla sfera unitaria $S^5$ di $\mathbb{C}^3$. Quale sottogruppo fissa $e_3$? Dimostra che l'azione è transitiva. Che cosa afferma il teorema sugli spazi omogenei, e che cosa dice sulle dimensioni?
5. Su $\mathbb{R}^3$ siano $X = \partial_x - \frac{y}{2} \, \partial_z$, $Y = \partial_y + \frac{x}{2} \, \partial_z$ e $Z = \partial_z$. Calcola $[X, Y]$ e $[X, Z]$. Esiste una superficie per l'origine che sia tangente a $X$ e $Y$ in ogni suo punto? Esiste una superficie per l'origine tangente a $X$ e $Z$?

## Il gruppo fondamentale e i rivestimenti

6. Trova i gruppi fondamentali di $S^1 \times S^3$ e di $\mathbb{R}P^3$, e il rivestimento universale di ognuno. Quanti rivestimenti connessi a due fogli ha ognuno dei due spazi, a meno di isomorfismo?
7. Sia $p \colon S^3 \to \mathbb{R}P^3$ il rivestimento che identifica $x$ con $-x$. Esiste un'applicazione continua $f \colon \mathbb{R}P^3 \to S^3$ tale che $p \circ f$ sia l'identità? Ogni applicazione continua $S^2 \to \mathbb{R}P^3$ si solleva a $S^3$?
8. Sia $f \colon S^1 \times S^1 \to S^1$ l'applicazione $f(z, w) = z^2w^3$. Quale omomorfismo induce sui gruppi fondamentali? Questo omomorfismo è suriettivo, e qual è il suo nucleo?

## Algebre di Lie semisemplici

9. Siano $h, e, f$ la base usuale di $\mathfrak{sl}(2, \mathbb{C})$, con $[h, e] = 2e$, $[h, f] = -2f$ e $[e, f] = h$. Calcola $\kappa(h, h)$ e $\kappa(e, f)$ per la forma di Killing $\kappa$. Quale segno ha $\kappa$ sui multipli reali di $ih$, e quale su quelli di $e - f$? In che modo si scompone il prodotto tensoriale dei moduli irriducibili di dimensione 2 e 3?
10. Sia $\mathfrak{h}$ l'algebra delle matrici diagonali $\operatorname{diag}(a_1, a_2, a_3)$ di trace 0. Trova le radici di $\mathfrak{sl}(3, \mathbb{C})$ rispetto a $\mathfrak{h}$ e i loro spazi radicali. Quale elemento di $\mathfrak{h}$ è la coradice di $\alpha = a_1 - a_2$? Quale valore ha la radice $a_2 - a_3$ su di esso?
11. Come agisce la riflessione $s_\alpha$ della radice $\alpha = a_1 - a_2$ della domanda 10 su $\operatorname{diag}(a_1, a_2, a_3)$? Quale gruppo generano le riflessioni di tutte le radici? In quante camere le radici dividono il piano reale $a_1 + a_2 + a_3 = 0$, e quanti elementi del gruppo portano una camera assegnata in un'altra?
12. Il peso massimo $\lambda$ di un modulo irriducibile di $\mathfrak{sl}(3, \mathbb{C})$ ha valori $p$ e $q$ sulle coradici di $a_1 - a_2$ e $a_2 - a_3$. Trova la dimensione del modulo mediante la formula di Weyl. Calcola per $(p, q) = (1, 0)$, $(1, 1)$ e $(3, 0)$. Quale modulo è il secondo?

## Misure e operatori compatti

13. Per un insieme di Borel $A \subset (0, \infty)$ sia $\mu(A) = \int_A dx/x$. Dimostra che $\mu(cA) = \mu(A)$ per ogni $c > 0$. Quanto vale $\mu([a, b])$? Come si chiama questa misura?
14. Siano $f$ e $g$ funzioni continue a supporto compatto su $(0, \infty)$. Dimostra che
$$ \int_0^\infty \int_0^\infty f(xy) \, g(y) \, \frac{dx}{x} \, \frac{dy}{y} = \int_0^\infty f(x) \, \frac{dx}{x} \int_0^\infty g(y) \, \frac{dy}{y} , $$
e che l'ordine delle due integrali a sinistra non conta. Quale teorema usi?
15. Su $L^2(0, 2\pi)$ sia $(Kf)(s) = \frac{1}{2\pi}\int_0^{2\pi} (1 + 2\cos(s - t)) f(t) \, dt$. Perché $K$ è compatto e autoaggiunto? Trova tutti i suoi autovalori e le dimensioni degli autospazi per gli autovalori diversi da 0.
16. Sia $T$ un operatore compatto autoaggiunto su uno spazio di Hilbert e sia $E$ il suo autospazio per un autovalore $\lambda \ne 0$. Perché $E$ ha dimensione finita? Sia $S$ un operatore limitato con $ST = TS$. Dimostra che $S(E) \subseteq E$.
