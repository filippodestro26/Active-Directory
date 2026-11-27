# 05 – Configurazione e test DFS Replication

## 1. Obiettivo

Questa fase del laboratorio riguarda la configurazione e la verifica di DFS Replication (DFSR) tra i due Domain Controller SERVER01 e SERVER02.

DFS Replication è una tecnologia Windows Server che consente di sincronizzare file e cartelle tra più server attraverso una replica basata su blocchi.

L'obiettivo è verificare la sincronizzazione bidirezionale dei contenuti tra i due server.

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

## 3. Configurazione DFS Replication

È stata configurata la replica DFS tra SERVER01 e SERVER02 per consentire la sincronizzazione dei contenuti tra i due server.

La configurazione permette di verificare la propagazione delle modifiche in entrambe le direzioni.

I nomi esatti del gruppo di replica, della cartella replicata e i relativi percorsi locali devono essere riportati sulla base della configurazione effettivamente presente nell'ambiente.

## 4. Test di replica da SERVER01 a SERVER02

Per verificare il funzionamento della replica è stato creato un file e una cartella all'interno della cartella configurata per DFS Replication su SERVER01.

Successivamente è stata controllata la presenza degli stessi elementi su SERVER02.

**Risultato osservato:**

I file e la cartella creati su SERVER01 sono comparsi correttamente su SERVER02.

<badge color="success">Test superato</badge>

## 5. Test di replica da SERVER02 a SERVER01

È stato eseguito anche il test nella direzione opposta.

Su SERVER02 è stata creata una cartella denominata:

```text
TEST_AUSTRALIA
```

Successivamente è stata verificata la presenza della stessa cartella su SERVER01.

**Risultato osservato:**

La cartella `TEST_AUSTRALIA` è stata replicata correttamente da SERVER02 a SERVER01.

<badge color="success">Test superato</badge>

## 6. Risultati dei test

| Test | Direzione | Risultato |
|---|---|---|
| Creazione di file e cartella | SERVER01 → SERVER02 | Superato |
| Creazione cartella `TEST_AUSTRALIA` | SERVER02 → SERVER01 | Superato |

I test hanno confermato il funzionamento della replica bidirezionale per gli elementi utilizzati durante le prove.

## 7. DFS Replication e DFS Namespace

È importante distinguere due tecnologie:

- **DFS Replication (DFSR):** sincronizza i contenuti delle cartelle tra più server.
- **DFS Namespace (DFSN):** permette di organizzare le cartelle condivise attraverso uno spazio dei nomi logico, offrendo percorsi di accesso indipendenti dal singolo server.

In questa fase è stata verificata la replica DFSR. La configurazione di DFS Namespace non è inclusa nei test documentati in questa parte del laboratorio.

## 8. Limiti dell'ambiente attuale

In questa prima fase entrambi i server si trovano nella stessa rete locale e appartengono al sito Active Directory predefinito.

Non è ancora presente una separazione geografica tra Italia e Australia.

La cartella `TEST_AUSTRALIA` è stata utilizzata come elemento di prova per verificare la replica in direzione SERVER02 → SERVER01; il suo nome non indica una reale posizione geografica del server.

## 9. Sviluppi futuri

Nella seconda parte del progetto verrà realizzata una configurazione più vicina a uno scenario aziendale distribuito geograficamente.

Le attività previste comprendono:

- Configurazione di siti Active Directory distinti.
- Definizione delle subnet associate ai diversi siti.
- Configurazione dei collegamenti tra siti.
- Analisi della replica Active Directory tra sedi geograficamente distanti.
- Configurazione di DFS Namespace.
- Organizzazione delle cartelle condivise.
- Verifica dell'accesso alle risorse tra le sedi.

## 10. Conclusione

I test effettuati hanno confermato il funzionamento della replica DFS bidirezionale tra SERVER01 e SERVER02 per i file e le cartelle utilizzati durante le prove.

Questa configurazione costituisce la base per lo sviluppo della seconda parte del laboratorio, dedicata alla gestione delle risorse condivise in un'infrastruttura distribuita geograficamente.

---

**Ambiente:** laboratorio virtualizzato Windows Server 2022 su VMware.

**Progetto:** Active Directory – Windows Server Labs.
