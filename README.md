# 🛡️ Analisi Forense Email: Investigazione Phishing & Estorsione

In questo repository documento l'analisi tecnica di un tentativo di phishing basato su tecniche di ingegneria sociale e manipolazione degli header.

## 🔍 Caso Studio: Email di Finta Scadenza Account
L'email analizzata utilizza il timore della perdita di dati personali per spingere l'utente a cliccare su un link malevolo.

### 📝 Descrizione del Messaggio
* **Oggetto:** Avviso di blocco account e cancellazione contenuti.
* **Minaccia:** Eliminazione di foto e video entro il **21-04-2026**.
* **Escamotage:** Richiesta di "rinnovo abbonamento gratuito" tramite link esterno.
* **Tecnica:** *Urgency* (creazione di un senso di urgenza estremo).

---

## 🛠️ Analisi Tecnica degli Header
Per questa analisi ho utilizzato **MXToolbox** e **CyberChef**, concentrandomi sulle discrepanze nei metadati.

### 1. Rilevamento di Anomalie nel Mittente
Dall'analisi del sorgente dell'email è emerso un chiaro indicatore di frode:
* **Campo `From`:** Cercava di apparire come un servizio legittimo.
* **Anomalia Riscontrata:** L'indirizzo nel campo `Reply-To` (quello usato in caso di risposta) non corrispondeva affatto all'indirizzo visualizzato nel mittente.
* **Significato Tecnico:** Questa tecnica di **Reply-To Mismatch** serve a dirottare la comunicazione verso l'attaccante, anche se l'email sembra provenire da una fonte diversa.

### 2. Investigazione sui Protocolli di Autenticazione
Utilizzando **MXToolbox**, ho verificato i record di sicurezza del dominio mittente:
* **SPF (Sender Policy Framework):** Risultato `Fail` o `Softfail`. L'IP del server che ha inviato l'email non era autorizzato dal dominio ufficiale.
* **DMARC:** Assente o non configurato correttamente, permettendo l'arrivo del messaggio nella cartella principale invece che nello spam.

### 3. Decodifica dei Link (CyberChef)
Ho estratto l'URL nascosto dietro il pulsante "Rinnova subito". Attraverso **CyberChef**, ho analizzato la stringa scoprendo che:
* Il link non portava al sito ufficiale del servizio, ma a un dominio di terzo livello sospetto creato per il furto di credenziali (Credential Harvesting).

---

## 🚀 Strumenti Utilizzati
1. **MXToolbox**: Analisi dei record DNS, SPF e reputazione IP.
2. **CyberChef**: Decodifica di URL offuscati e analisi delle stringhe Base64.
3. **Analisi Manuale**: Ispezione del codice sorgente dell'email (Original Header).

---

## ✅ Verdetto Finale
**PHISHING CONFERMATO.** Si tratta di un tentativo di estorsione/phishing che sfrutta la tecnica dello spoofing e del Reply-To mismatch. L'email non è stata inviata dai server ufficiali del provider citato.

---

### ⚖️ Disclaimer
Questo progetto ha scopo puramente didattico. Tutte le analisi sono effettuate in ambienti controllati per scopi di studio sulla cybersecurity.
