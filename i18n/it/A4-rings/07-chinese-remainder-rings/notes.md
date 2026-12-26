---
title: Note
source: content/A4-rings/07-chinese-remainder-rings/notes.md
source_hash: "310978ce"
translator: agent
reviewed_by: ""
---

## Storia

Il più antico problema noto di questo tipo si trova nel *Sunzi Suanjing*, il manuale matematico di Sunzi. La sua data è incerta e le stime moderne variano dal terzo al quinto secolo. Il Problema 26 del suo terzo capitolo chiede un numero che lasci resto $2$ contando a gruppi di tre, $3$ contando a gruppi di cinque e $2$ contando a gruppi di sette. La sua regola moltiplica i resti per $70$, $21$ e $15$ e sottrae multipli di $105$ [@oconnor2003sz]. Questi sono gli elementi $e_i$ del @thm:rcrt-crt per questo caso (@exr:rcrt-sunzi).

Qin Jiushao diede un metodo generale nel suo *Trattato matematico in nove sezioni* del 1247. Il trattato si apre con il problema dei resti. Per prima cosa Qin sostituì i moduli non a due a due coprimi con moduli a due a due coprimi che hanno le stesse soluzioni, come nell'@exr:rcrt-qin [@oconnor2003qj; @knuth1997, Sezione 4.3.2]. In Europa, Gauss trattò le congruenze di primo grado e i loro sistemi nella Sezione 2 delle *Disquisitiones Arithmeticae* [@gauss1801].

La forma per gli ideali arrivò con gli anelli astratti del XX secolo. Garner propose nel 1959 di calcolare con i resti dei numeri modulo vari moduli e diede un modo per tornare dai resti al numero [@garner1959]. I metodi multimodulari sono ormai standard nel calcolo simbolico, per prodotti, determinanti e massimo comune divisore di polinomi [@knuth1997, Sezione 4.3.2].

## Dove porta questo capitolo

Il Capitolo 9 usa il teorema per la struttura dei moduli finitamente generati su un dominio a ideali principali. Un modulo ciclico $R/(a)$ con $a = p_1^{k_1} \cdots p_r^{k_r}$ si spezza come prodotto dei moduli $R/(p_i^{k_i})$. Questo è il passo dai fattori invarianti ai divisori elementari, per i gruppi abeliani e per la forma canonica razionale di una matrice. A5 usa il teorema per spezzare $F[x]/(f)$ in campi quando $f$ non ha fattori ripetuti. L'algebra commutativa usa gli idempotenti per spezzare un anello in pezzi che non si possono spezzare ancora.

## Altri libri

[@dummitfoote2004, Sezione 7.6] dimostra il teorema per ideali coprimi di un anello commutativo nello stesso modo e lo applica a $\mathbb{Z}/n$ e a $F[x]$. [@knuth1997, Sezione 4.3.2] tratta l'aritmetica modulare come metodo di calcolo, con la conversione di Garner, la sua storia e la scelta dei moduli per un computer.
