# 05 – Configurazione e test DFS Replication

## 1. Obiettivo

Questa fase del laboratorio riguarda la configurazione e la verifica di DFS Replication (DFSR) tra i due Domain Controller SERVER01 e SERVER02.

L'obiettivo è sincronizzare file e cartelle tra i due server, verificando il funzionamento della replica in entrambe le direzioni.

## 2. Ambiente di laboratorio

| Componente | Configurazione |
|---|---|
| Dominio Active Directory | `destronet.local` |
| Server 1 | SERVER01 |
| Indirizzo IPv4 SERVER01 | `192.168.1.24` |
| Server 2 | SERVER02 |
| Indirizzo IPv4 SERVER02 | `192.168.1.12` |
| Sistema operativo | Windows Server 2022 Standard Evaluation |
| Tecnologia di replica | DFS Replication (DFSR) |

Entrambi i server appartengono allo stesso dominio Active Directory e sono configurati come Domain Controller.

## 3. Cartelle condivise

Nel laboratorio è stata predisposta una cartella condivisa pubblica, utilizzata per organizzare e rendere accessibili le risorse attraverso la rete.

La condivisione permette di approfondire:

- Accesso alle cartelle tramite rete.
- Condivisione delle risorse tra server.
- Gestione delle autorizzazioni di accesso.
- Utilizzo delle cartelle condivise in un ambiente Windows Server.

La condivisione di rete e la replica DFSR sono funzionalità distinte: una cartella condivisa consente l'accesso ai contenuti, mentre DFS Replication sincronizza i contenuti tra le cartelle replicate configurate.

## 4. Configurazione DFS Replication

È stata configurata DFS Replication tra SERVER01 e SERVER02 per consentire la sincronizzazione dei contenuti tra i due server.

La configurazione permette di verificare la propagazione delle modifiche in entrambe le direzioni.

I nomi esatti del gruppo di replica, della cartella replicata e i relativi percorsi locali devono essere riportati sulla base della configurazione effettivamente presente nell'ambiente.

## 5. Test di replica da SERVER01 a SERVER02

Per verificare il funzionamento della replica è stato creato un file e una cartella all'interno della cartella configurata per DFS Replication su SERVER01.

Successivamente è stata controllata la presenza degli stessi elementi su SERVER02.

**Risultato osservato:**

I file e la cartella creati su SERVER01 sono comparsi correttamente su SERVER02.

<badge color="success">Test superato</badge>

## 6. Test di replica da SERVER02 a SERVER01

È stato eseguito anche il test nella direzione opposta.

Su SERVER02 è stata creata una cartella denominata:

```text id="j8r7hf"
Pubblica
```

Successivamente è stata verificata la presenza della stessa cartella su SERVER01.

**Risultato osservato:**

La cartella `Pubblica` è stata replicata correttamente da SERVER02 a SERVER01.

<badge color="success">Test superato</badge>

*Nota: il nome `Pubblica` è stato utilizzato esclusivamente per identificare la cartella di prova. Non indica una sede geografica o una separazione fisica tra i server.*

## 7. Risultati dei test

| Test | Direzione | Risultato |
|---|---|---|
| Creazione di file e cartella | SERVER01 → SERVER02 | Superato |
| Creazione cartella `Pubblica` | SERVER02 → SERVER01 | Superato |

I test hanno confermato il funzionamento della replica bidirezionale per gli elementi utilizzati durante le prove.

## 8. DFS Replication e DFS Namespace

È importante distinguere due tecnologie:

- **DFS Replication (DFSR):** sincronizza i contenuti delle cartelle tra più server.
- **DFS Namespace (DFSN):** permette di organizzare le cartelle condivise attraverso uno spazio dei nomi logico, offrendo percorsi di accesso indipendenti dal singolo server.

In questa fase è stata verificata DFS Replication. La configurazione di DFS Namespace non è inclusa nei test documentati.

## 9. Limiti dell'ambiente attuale

In questa prima fase entrambi i server si trovano nella stessa rete locale e appartengono al sito Active Directory predefinito.

Non è stata configurata una separazione geografica tra i server.

La configurazione realizzata rappresenta un ambiente di laboratorio locale per lo studio di Active Directory, delle cartelle condivise e della replica DFS.

## 10. Sviluppi futuri

Nella seconda parte del progetto verrà realizzata una configurazione più vicina a uno scenario aziendale distribuito geograficamente.

Le attività previste comprendono:

- Simulazione di due sedi geograficamente distinte: Italia e Australia.
- Configurazione di siti Active Directory distinti.
- Definizione delle subnet associate alle sedi.
- Configurazione dei collegamenti tra siti.
- Analisi della replica Active Directory tra sedi differenti.
- Configurazione di DFS Namespace.
- Organizzazione delle cartelle condivise.
- Verifica dell'accesso alle risorse tra le sedi.

## 11. Conclusione

I test effettuati hanno confermato il funzionamento della replica DFS bidirezionale tra SERVER01 e SERVER02 per i file e le cartelle utilizzati durante le prove.

Questa configurazione costituisce la base per lo sviluppo della seconda parte del laboratorio, dedicata alla gestione delle risorse condivise e alla progettazione di un'infrastruttura Windows Server distribuita geograficamente.

---

**Ambiente:** laboratorio virtualizzato Windows Server 2022 su VMware.

**Tecnologie:** Active Directory Domain Services, DNS, cartelle condivise SMB e DFS Replication.

**Progetto:** Active Directory – Windows Server Labs.
