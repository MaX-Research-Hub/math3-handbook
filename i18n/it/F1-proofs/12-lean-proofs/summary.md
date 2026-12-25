---
title: Riepilogo
source: content/F1-proofs/12-lean-proofs/summary.md
source_hash: "5ca2e203"
translator: agent
reviewed_by: ""
---

- Per leggere una dimostrazione, individua l'obiettivo, trova il piano, controlla ogni passo e verifica i passi su un esempio. Una dimostrazione è un albero di obiettivi: ogni passo sostituisce un obiettivo con obiettivi più semplici, e la dimostrazione è completa quando ogni foglia è una definizione, un assioma o un teorema già dimostrato.
- Una buona dimostrazione scritta dichiara ciò che dimostra, nomina ogni oggetto prima di usarlo, fornisce un motivo per ogni passo non ovvio per chi legge e indica dove termina. Le parole «sia», «supponiamo», «allora», «pertanto» e «quindi» hanno ciascuna una funzione precisa.
- Cinque difetti sono comuni: dimostrare il viceversa o partire dalla tesi, un caso mancante, quantificatori in ordine sbagliato, una divisione per zero e un ragionamento circolare. Verificare esempi mette alla prova un enunciato, ma dimostra solo un enunciato relativo a un numero finito di casi.
- Una tattica modifica l'obiettivo di una dimostrazione in Lean (@def:tactic). Le tattiche `intro`, `apply`, `exact`, `rw`, `simp`, `induction`, `rcases`, `use`, `constructor`, `omega` e `decide` corrispondono ciascuna a un passo di una dimostrazione su carta. L'infoview mostra il contesto e l'obiettivo dopo ogni tattica.
- Mathlib assegna a un lemma un nome derivato dal suo enunciato. Per trovare un lemma, indovina il nome e verificalo con `#check`, usa `exact?` o `apply?`, oppure cerca nella documentazione.
- Lean controlla ogni passo di una dimostrazione, e `#print axioms` mostra se la dimostrazione usa `sorry`. Lean non verifica che un enunciato dica ciò che il suo nome o il suo autore intendono. Controlla che le ipotesi possano essere soddisfatte, che sottrazione e divisione si comportino come su carta e che le definizioni coincidano con quelle usuali.
