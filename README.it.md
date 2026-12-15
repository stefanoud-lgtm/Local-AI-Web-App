<h1 align="center">🧠 Synapse</h1>

<p align="center"><b>Un assistente AI privato che gira interamente sul tuo PC. Offline di default: i tuoi dati non lasciano mai il computer.</b></p>

<p align="center">
<img alt="Platform" src="https://img.shields.io/badge/platform-Windows_10_%7C_11-0078D6?style=for-the-badge&logo=windows&logoColor=white&labelColor=555"> <img alt="Status" src="https://img.shields.io/badge/status-active_development-F07F2F?style=for-the-badge&labelColor=555"> <img alt="Privacy" src="https://img.shields.io/badge/privacy-local_first-2EA44F?style=for-the-badge&labelColor=555"><br>
<img alt="GPU" src="https://img.shields.io/badge/GPU-RTX_3050_8GB-76B900?style=for-the-badge&logo=nvidia&logoColor=white&labelColor=555"> <img alt="LLM" src="https://img.shields.io/badge/LLM-Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white&labelColor=555"> <img alt="License" src="https://img.shields.io/badge/license-proprietary-8A2BE2?style=for-the-badge&labelColor=555">
</p>

<p align="center"><a href="README.md">English</a> · Italiano</p>

![Demo di Synapse](docs/images/synapse-demo.gif)

*Schermata di accesso, poi una domanda a cui risponde il modello locale.*

## 💡 Cos'è

Synapse esegue un modello linguistico direttamente sul tuo PC. Niente cloud, niente abbonamento, nessun dato inviato altrove. Internet resta spento finché non lo attivi tu.

- **Privato per costruzione.** Un LLM locale risponde sul tuo hardware.
- **Gira su hardware comune.** Sviluppato e provato su una sola RTX 3050 da 8 GB di VRAM.
- **Due interfacce, un solo assistente.** Un HUD minimale da desktop per le domande veloci e un'app web per i lavori più lunghi.

## 🎬 Video

https://github.com/stefanoud-lgtm/Local-AI-Web-App/assets/REPLACE-WITH-VIDEO-LINK

<sub>Video completo: schermata di accesso e una domanda con risposta offline.</sub>

## 🖥️ Interfacce

### HUD da desktop

Una piccola barra in stile Dynamic Island che non dà fastidio. Si apre e si chiude con `Alt + Spazio`, lascia passare i click quando è inattiva e ha un indicatore di stato (pronto, sta rispondendo, non disponibile). Ricorda la conversazione e conserva la cronologia delle chat.

| Compatto | Esteso |
|---|---|
| ![HUD compatto](docs/images/hud-compact.png) | ![HUD esteso](docs/images/hud-expanded.png) |
| Solo la barra | Barra con il campo di testo |

### App web

L'ambiente di lavoro completo, come finestra del desktop o nel browser: progetti, cronologia delle conversazioni con ricerca e accesso remoto facoltativo tramite Cloudflare Tunnel, protetto da login.

![Schermata di accesso](docs/images/login.png)

## 🚀 Funzioni

| Funzione | Cosa fa |
|---|---|
| Ricerca nei documenti locali | Fai domande su file PDF, Word, OpenDocument ed Excel. Le risposte citano le fonti |
| Memoria a lungo termine | Ricorda informazioni utili tra una sessione e l'altra, cifrate sul tuo PC. Puoi rivederle o cancellarle quando vuoi |
| Voce offline | Riconoscimento vocale (faster-whisper) e sintesi vocale (Piper), senza internet |
| Strumenti integrati | Calcolatrice, conversione di unità, data e ora, promemoria |
| Geografia italiana offline | Oltre 63.000 luoghi da GeoNames, con dettagli e distanze |
| Modalità mista (facoltativa) | Ricerca web anonima, solo se la attivi |

## 🔒 Sicurezza e privacy

- Offline di default: andare online è sempre una tua scelta
- Backend solo locale: l'accesso remoto passa solo da un tunnel autenticato
- Password con hash e salt, con cambio obbligatorio al primo accesso
- Accesso per ruoli: le funzioni di amministrazione sono riservate agli admin
- Cifratura dei dati locali a riposo (Windows DPAPI)
- Regola firewall facoltativa per bloccare tutto il traffico in uscita
- Attenta alla prompt injection: documenti e risultati web sono trattati come dati, mai come istruzioni

## ⚙️ Requisiti

- Windows 10 o 11
- GPU NVIDIA con almeno 8 GB di VRAM (provato su RTX 3050 8 GB)
- [Ollama](https://ollama.com/) con almeno un modello (predefinito: `qwen2.5:7b`)

## 🆕 Novità recenti (ottobre 2026)

- Nuovo HUD da desktop, minimale
- Modalità agente rimossa: l'assistente non esegue più comandi né modifica file, e questo riduce la superficie d'attacco
- Rafforzamento della sicurezza su autenticazione, controllo degli accessi ed esposizione di rete
- Memoria della conversazione e cronologia delle chat nell'HUD

## 🗺️ Roadmap

Fatto: LLM locale con Ollama, ricerca nei documenti con citazioni, memoria cifrata, voce offline, strumenti e geografia, ricerca web facoltativa, accesso remoto, nuovo HUD, rafforzamento della sicurezza.

Prossimi passi:
- [ ] Interfaccia web ridisegnata
- [ ] Temi chiaro e scuro
- [ ] Supporto a più monitor e più impostazioni per l'HUD
- [ ] Risposte più veloci

## 🕰️ Storia del progetto

- **Gennaio–aprile 2026:** prima versione. Non reggeva, così invece di rattopparla l'ho cancellata e ho ricominciato.
- **Giugno 2026:** riscrittura completa. È l'attuale Synapse, sviluppato di continuo da allora: oltre 150 ore finora, compreso un mese a tempo pieno a luglio.

## 👤 Autore

Stefano, 17 anni, maker italiano. [Sito web](https://stefanoud-lgtm.github.io/)

## 📄 Licenza

© 2026 Stefano. Tutti i diritti riservati.

Synapse è un software proprietario. Il codice sorgente non è pubblico. Nessuna parte di questo repository (testi, immagini, documentazione) può essere copiata, modificata, ridistribuita o usata a scopo commerciale senza il permesso scritto dell'autore.

Informazioni e collaborazioni: licensing@thexxaixx.uk
