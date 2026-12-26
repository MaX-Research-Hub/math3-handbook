---
title: Sei pronto?
source: content/G1-topology/00-front/02-g1-are-you-ready.md
source_hash: "60b877a6"
translator: agent
reviewed_by: ""
---

Questo test controlla le competenze di N3, *Analisi reale*, e di F3, *Teoria degli insiemi*, che il libro usa. Ha 15 domande. Rispondi con una matita e senza calcolatore. Di solito servono circa 50 minuti. Le risposte stanno alla fine del libro, nella @sec:g1-answers, e ogni risposta indica la sezione di N3 o F3 che insegna la competenza. Nelle domande, $\mathbb{R}$ e $\mathbb{R}^2$ hanno le loro metriche usuali.

Se ne ottieni 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata dalla risposta prima di arrivare al capitolo di questo libro che ne ha bisogno. Le domande da 1 a 6 servono a partire dal Capitolo 1. Le domande da 7 a 10 servono per i Capitoli 4 e 5, e le domande 11 e 12 per il Capitolo 11. Le domande da 13 a 15 servono per i Capitoli 5, 6, 8 e 9.

## Insiemi aperti e chiusi

1. Quali tra gli insiemi $[0, 1)$, $(0, 1)$, $\mathbb{Z}$, $\mathbb{Q}$ e $\{1/n : n \ge 1\} \cup \{0\}$ sono aperti in $\mathbb{R}$, e quali sono chiusi? Poi dimostra che in uno spazio metrico, un'unione di insiemi aperti è aperta e l'intersezione di due insiemi aperti è aperta.
2. Sia $A = \{(x, y) : x^2 + y^2 < 1\} \cup \{(2, 0)\}$ in $\mathbb{R}^2$. Trova la chiusura, l'interno e il bordo di $A$. Quale punto di $A$ è isolato?
3. Dimostra che un sottoinsieme $F$ di uno spazio metrico è chiuso se e solo se il limite di ogni successione convergente di punti di $F$ appartiene a $F$.
4. Nel sottospazio $[0, 2]$ di $\mathbb{R}$, l'insieme $[0, 1)$ è aperto? È aperto in $\mathbb{R}$? Spiega come gli insiemi aperti di un sottospazio $Y$ di uno spazio metrico $X$ vengono dagli insiemi aperti di $X$.

## Continuità

5. Dimostra che un'applicazione $f \colon X \to Y$ tra spazi metrici è continua se e solo se $f^{-1}(V)$ è aperto in $X$ per ogni insieme aperto $V$ di $Y$. Poi sia $g \colon [0, 2\pi) \to \mathbb{R}^2$ con $g(t) = (\cos t, \sin t)$. Dimostra che $g$ è una biiezione continua sulla circonferenza unitaria, e che la sua inversa non è continua nel punto $(1, 0)$.
6. Su $\mathbb{R}^2$ definisci $d_1(p, q) = |p_1 - q_1| + |p_2 - q_2|$ e $d_\infty(p, q) = \max(|p_1 - q_1|, |p_2 - q_2|)$. Dimostra che $d_\infty \le d_1 \le 2 d_\infty$, e deducine che le due metriche hanno gli stessi insiemi aperti.

## Compattezza e connessione

7. Quali tra gli insiemi $[0, 1] \cap \mathbb{Q}$, la circonferenza unitaria di $\mathbb{R}^2$, $\{1/n : n \ge 1\} \cup \{0\}$ e $[0, \infty)$ sono compatti? Dai un ricoprimento aperto di $(0, 1]$ che non ha un sottoricoprimento finito.
8. Dimostra che un'applicazione continua $f \colon K \to \mathbb{R}$ su uno spazio metrico compatto $K$ raggiunge un valore massimo.
9. Dimostra che $\mathbb{R} \setminus \{0\}$ non è connesso. Usa il fatto che $[0, 1]$ è connesso per dimostrare il teorema dei valori intermedi per un'applicazione continua $f \colon [0, 1] \to \mathbb{R}$.
10. Sia $S = \{(x, \sin(1/x)) : 0 < x \le 1\}$ e sia $T = S \cup (\{0\} \times [-1, 1])$. $T$ è connesso? $T$ è connesso per archi? Puoi citare i risultati di N3.

## Completezza e teorema di Baire

11. Quali tra $(0, 1)$, $[0, 1]$, $\mathbb{Q}$ e $\mathbb{Z}$ sono completi? Trova un omeomorfismo da $(0, 1)$ su $\mathbb{R}$. Che cosa dice sulla completezza?
12. Enuncia il teorema di Baire per gli spazi metrici completi. Usalo per dimostrare che $\mathbb{Q}$ con la sua metrica usuale non è completo. (Scrivi $\mathbb{Q}$ come unione di un numero numerabile di insiemi chiusi con interno vuoto.)

## Ordinali, cardinali e scelta

13. Quali tra gli ordinali $5$, $\omega$, $\omega + 3$, $\omega \cdot 2$ e $\omega_1$ sono ordinali successori, e quali sono ordinali limite? Siano $\alpha_0, \alpha_1, \alpha_2, \dots$ ordinali numerabili. Dimostra che il loro estremo superiore è minore di $\omega_1$, e indica dove la dimostrazione usa l'assioma di scelta.
14. Una famiglia $\mathcal{A}$ di sottoinsiemi di un insieme $X$ ha la proprietà dell'intersezione finita quando ogni intersezione di un numero finito di elementi di $\mathcal{A}$ è non vuota. Enuncia il lemma di Zorn. Usalo per dimostrare che ogni famiglia con la proprietà dell'intersezione finita è contenuta in una famiglia massimale con la proprietà dell'intersezione finita.
15. Sia $\mathfrak{c} = 2^{\aleph_0}$. Trova il cardinale di $\mathbb{R}$, di $\mathbb{R}^2$, dell'insieme di tutti i sottoinsiemi di $\mathbb{R}$ e dell'insieme delle applicazioni continue da $\mathbb{R}$ a $\mathbb{R}$. Quale di questi è maggiore di $\mathfrak{c}$?
