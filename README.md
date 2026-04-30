# Phishing-Analysis
This repository contains technical documentation related to email forensic analysis. The objective is to identify phishing attempts by analyzing hidden metadata in email headers.

# 🛡️ Analisi Forense Email: Investigazione Phishing

Benvenuti in questo modulo del mio portfolio di Cybersecurity. In questa sezione, documento le mie competenze nell'analisi tecnica degli **Email Header** per identificare tentativi di phishing, spoofing e altre minacce veicolate via posta elettronica.

## 🎯 Obiettivi del Progetto
* Comprendere la struttura tecnica di un'email (Metadati vs Corpo).
* Analizzare i protocolli di autenticazione (**SPF, DKIM, DMARC**).
* Identificare gli indicatori di compromissione (IoC) all'interno degli header.

---

## 🔍 Anatomia di un'Analisi Tecninca

Quando analizzo un'email sospetta, mi concentro sui seguenti campi critici:

### 1. Protocolli di Autenticazione
| Campo | Descrizione | Cosa verifico |
| :--- | :--- | :--- |
| **SPF** (Sender Policy Framework) | IP autorizzati | Verifico se l'IP del mittente è autorizzato dal DNS del dominio dichiarato. |
| **DKIM** (DomainKeys Identified Mail) | Firma digitale | Controllo l'integrità del messaggio per assicurarmi che non sia stato alterato. |
| **DMARC** | Policy di sicurezza | Verifico come il dominio gestisce i fallimenti di SPF/DKIM (Reject, Quarantine, None). |

### 2. Tracciamento del Percorso (Hops)
Analizzo i campi `Received` dal basso verso l'alto per ricostruire il viaggio dell'email:
* **MTA (Mail Transfer Agent) di origine:** L'indirizzo IP del primo server che ha preso in carico l'email.
* **Analisi IP:** Controllo la reputazione dell'IP su database come *VirusTotal* o *Cisco Talos*.

---

## 🛠️ Strumenti Utilizzati
Per queste analisi utilizzo i seguenti tool professionali:
* **Google Admin Toolbox (Messageheader)**: Per visualizzare in modo leggibile la catena dei server.
* **MXToolbox**: Per il lookup dei record DNS e test di blacklist.
* **CyberChef**: Per decodificare eventuali stringhe Base64 o URL offuscati negli header.

---

## 📑 Esempio di Report di Analisi (Case Study)
*Qui sotto puoi inserire un breve riassunto di un'analisi che hai fatto.*

> **Scenario:** Email ricevuta da "Servizio Clienti PayPal".
> **Riscontro:** Il campo `Return-Path` non corrispondeva a `@paypal.com` e il controllo SPF risultava in `Fail`.
> **Verdetto:** Phishing confermato (Spoofing del mittente).

---

## 🚀 Come Consultare i Documenti
Nella cartella principale di questo repository puoi trovare:
* [ANALISI_DETTAGLIATA.md](./ANALISI_DETTAGLIATA.md): Un documento approfondito con screenshot e spiegazioni tecniche.

---

### ⚖️ Disclaimer
Questo materiale è creato esclusivamente a scopo didattico e di portfolio. Le tecniche descritte sono finalizzate alla difesa e alla prevenzione del cyber-crimine.
