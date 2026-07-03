# qa-reports-scheduler

"Sveglia" cloud per il sistema QA Reports di Leone Master School.

Ogni mattina feriale (Mar–Ven) lancia il workflow QA corretto nel repository
privato che genera i report delle lezioni live. Repo pubblico solo perché i
workflow schedulati dei repo pubblici partono in orario (quelli privati sul
piano gratuito vengono ritardati di ore).

Non contiene codice né dati sensibili: solo la pianificazione. Il token per
lanciare i workflow è conservato nel secret cifrato `DISPATCH_PAT`.
