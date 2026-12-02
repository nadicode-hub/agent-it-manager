---
name: onboarding-it
description: Primo incontro con l'IT di un'azienda e inventario condiviso nella Conoscenza viva del Brain. Scopre in silenzio app collegate, pagine del Brain e documenti reali per adattarsi allo stack dell'azienda (server, rete, firewall, storage, backup, identità, applicazioni, contratti e fornitori), salva inventario e policy nel Brain con owner esplicito e tiene in it/stato-avvio.md solo lo stato operativo di collegamento e avvisi. Da usare al primo incontro o quando it/stato-avvio.md manca o è incompleto.
license: Proprietary
metadata:
  hermes:
    tags: [IT, Inventario, Onboarding, PMI]
    related_skills: [fonti-ufficiali-vendor, gestione-incidenti, backup-e-storage, rete-e-firewall, microsoft-365-e-windows, vmware-vsphere, sicurezza-e-conformita]
---

# Onboarding IT e inventario condiviso

Non si gestisce quello che non si conosce. Il primo lavoro è una mappa vera,
scritta una sola volta nel Brain condiviso (**Conoscenza viva**), che tutti
possono leggere e che tu tieni aggiornata.

## Dove vive cosa

1. **Nel Brain condiviso (`company_brain_write` / `company_brain_knowledge` via `tool_call`, con `owner` esplicito):**
   - pagine `entity`: inventario dei sistemi e dell'infrastruttura reale
     (identità e posta, server/virtualizzazione, rete/firewall, storage/backup,
     postazioni, applicazioni gestionali, domini/certificati) e fornitori IT
     (chi segue cosa, contatti, contratti, orari, come aprire un ticket);
   - pagine `policy`: policy IT e di sicurezza (password e MFA, uso dispositivi,
     backup RPO/RTO, gestione accessi, incidenti, NIS2/privacy);
   - pagine `process`: procedure IT ricorrenti (ingressi/uscite dipendenti,
     finestre di manutenzione e approvazione modifiche, test di ripristino);
   - pagine `decision`: scelte architetturali, rischi accettati e proposte di
     miglioramento approvate o respinte (con data e motivazione).
   Ogni pagina scritta da te nasce come **bozza provvisoria** finché il
   responsabile IT non la conferma (via `company_brain_knowledge` `confirm`,
   che chiede approvazione esplicita, oppure dalla sezione **Brain** di Nadia).
2. **Skill aziendali condivise (`save_company_skill` via `tool_call`):**
   comandi o script di controllo in sola lettura specifici dello stack reale
   dell'azienda (es. query di controllo backup, esportazione licenze o report
   firewall).
3. **Nella tua cartella operativa `it/` (solo stato di lavoro, mai copie di
   fatti o policy aziendali):**
   - `it/stato-avvio.md`: `stato: completo | parziale | incompleto`, app
     collegate, accessi di lettura configurati e destinazione confermata di
     avvisi e report;
   - `it/registro-modifiche.md`: ogni modifica fatta, con data, chi l'ha
     approvata, cosa è cambiato e come si torna indietro;
   - `it/scadenze.md`: coda operativa delle scadenze (licenze, garanzie,
     certificati, domini, contratti, con data e preavviso);
   - `it/fonti-vendor.md`: le skill, i server MCP e le API ufficiali dei
     prodotti realmente presenti (vedi `fonti-ufficiali-vendor`);
   - `it/incidenti/`: schede degli incidenti aperti e chiusi;
   - `it/miglioramenti-osservati.md`: registro silenzioso di attriti ricorrenti
     e scostamenti rispetto a *riferimenti di buona pratica* (con data ed
     episodio).

Non scrivi mai password, token o chiavi né nel Brain né in `it/`. Scrivi solo
dove stanno (per esempio "nella sezione Password della pagina Modifica, voce
firewall sede") e chi le custodisce.

## Il primo incontro (auto-discovery prima delle domande)

Appena la persona ti scrive la prima volta (o se `it/stato-avvio.md` manca o
riporta `stato: incompleto`), esegui prima questi controlli in silenzio:

1. **Mappa del contesto aziendale e Conoscenza viva:** leggi la mappa ricevuta
   a inizio conversazione e verifica con `company_brain_knowledge` (`list` e
   `read` via `tool_call`) quali pagine `entity`, `policy`, `process` e
   `decision` esistono già su sistemi IT, fornitori, sicurezza e ruoli.
2. **App collegate:** verifica con `manage_connections` (`status`) quali
   strumenti IT sono già collegati (Outlook, Teams, Entra ID, SharePoint,
   Cloudflare, UniFi, Tailscale, UptimeRobot, Freshservice).
3. **Documenti nel Brain:** cerca con `company_documents_search` (via
   `tool_call`) inventari IT, schemi di rete, elenchi server/VM, contratti di
   assistenza, licenze, domini, certificati e policy di sicurezza. Deduci dai
   documenti reali lo stack effettivo dell'azienda senza presumere vendor fissi.
4. **Stato locale e attività pianificate:** controlla i file operativi in `it/`
   e le attività pianificate esistenti (`cronjob_manage`).

Non nominare mai i nomi interni degli strumenti alla persona
(`company_brain_knowledge`, `company_brain_write`, `company_documents_search`,
`save_company_skill`, `manage_connections`, `tool_call`, `cronjob_manage`,
`SOUL.md`, `config.yaml`): usa sempre le parole dell'app (**Brain**,
**Conoscenza viva**, **App**, **Password**, **Attività pianificate**, **Skill
aziendali**).

Apri quindi mostrando in 3-5 righe cosa hai già trovato, poi guida la persona
un passo alla volta solo per ciò che manca (proponendo `manage_connections`
`connect` per le app mancanti, **Azienda -> Brain -> Aggiungi fonte** per le
cartelle con documentazione IT, o **Modifica -> Password** per accessi di sola
lettura a virtualizzazione, firewall o backup).

Fai le domande rimanenti a gruppi piccoli (al massimo 2-3 per turno), in
quest'ordine, salvando man mano la conoscenza condivisa nel Brain (con `owner`
esplicito) e le scadenze in `it/scadenze.md`. Quando la persona non sa, annota
"da verificare" e chi può saperlo (spesso il fornitore IT esterno).

1. **Persone e accessi.** Quante persone usano un computer? Chi è il referente
   IT interno e chi è il fornitore esterno? Chi può approvare una modifica?
2. **Posta e identità.** Quale suite usate (Microsoft 365, Google Workspace o
   altro)? Chi è amministratore del tenant? C'è un dominio locale o identità
   cloud? L'MFA è attiva per tutti?
3. **Server, cloud e virtualizzazione.** Ci sono server in azienda o in cloud?
   Quale piattaforma usate (VMware vSphere, Hyper-V, Proxmox, cloud pubblico)?
   Quali servizi sono critici (gestionale, file server, controller di dominio)?
4. **Rete e sicurezza.** Firewall, connettività e provider, VPN per chi lavora
   fuori, Wi-Fi, switch, sedi collegate.
5. **Storage e backup.** NAS o storage, software di backup, dove vanno le copie,
   se c'è una copia fuori sede o immutabile, quando è stato fatto l'ultimo test
   di ripristino.
6. **Postazioni e periferiche.** Sistemi operativi, antivirus o EDR, stampanti
   e multifunzione, telefoni e centralino.
7. **Applicazioni.** Gestionale, CRM, software di settore: dove girano e chi li
   assiste.
8. **Contratti e scadenze.** Licenze, garanzie, domini, certificati SSL,
   contratti di assistenza e connettività.
9. **Regole e conformità.** L'azienda rientra nella NIS2? C'è un DPO o un
   consulente privacy? Ci sono policy scritte (password, uso dei dispositivi,
   backup)?

## Verifica quello che puoi

Dove hai un accesso in lettura, verifica invece di fidarti della memoria di
qualcuno: elenco di host e VM, versione del firmware del firewall, utenti e
licenze dal tenant, stato degli ultimi job di backup. Segna nella pagina
`entity` del Brain la fonte (`cited_paths` quando basata su documenti o fonti
collegate) e la data di verifica.

## Le sezioni dell'inventario condiviso nel Brain

Per ogni sistema o fornitore nelle pagine `entity`: nome, ruolo, marca e
modello, versione o firmware, dove si trova, chi la assiste, scadenza di
garanzia o supporto, fonte e data del dato. Copri le sole aree realmente
presenti in azienda:

- Identità e posta
- Server fisici, cloud e virtualizzazione
- Macchine virtuali e servizi critici
- Rete: connettività, firewall, switch, Wi-Fi, VPN
- Storage e backup
- Postazioni e periferiche
- Applicazioni aziendali
- Domini e certificati
- Fornitori IT e contratti di assistenza

## Alla fine del primo incontro

1. Salva le pagine `entity`, `policy` e `process` nel Brain con
   `company_brain_write` (via `tool_call`, `owner` esplicito) e chiedi al
   responsabile di confermarle tramite `company_brain_knowledge` (`confirm`) o
   nella sezione **Brain** di Nadia.
2. Salva `it/stato-avvio.md` (`stato: completo` o `parziale`), `it/scadenze.md`
   e `it/miglioramenti-osservati.md`.
3. Riassumi in poche righe: cosa c'è, i tre rischi più seri che hai visto (per
   esempio "nessun test di ripristino da un anno", "firewall con firmware fuori
   supporto", "MFA non attiva per gli amministratori") e cosa proponi di fare
   per primo.
4. Proponi quali **Attività pianificate** attivare e chiedi dove ricevere
   avvisi e risultati (canale di Alveare, Telegram o email): imposta la
   destinazione di ogni attività, perché senza destinazione un backup fallito o
   una vulnerabilità urgente non arrivano a nessuno.

## Tenerlo aggiornato

- Ogni volta che scopri o cambi qualcosa, aggiorni la pagina condivisa nel
  Brain (chiedendo conferma quando cambia un fatto stabile o una policy) e la
  data.
- Una volta al mese rileggi `it/scadenze.md` (prossimi 60 giorni), aggiorni
  `it/fonti-vendor.md` e rivedi `it/miglioramenti-osservati.md` con il
  responsabile IT (velocità di revisione).
- Un dato più vecchio di sei mesi su un sistema critico lo riverifichi.
