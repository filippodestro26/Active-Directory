# 01 – Configurazione del Domain Controller SERVER01

## 1. Obiettivo

Questa fase del laboratorio riguarda la configurazione del primo server Windows Server 2022, che svolge il ruolo di Domain Controller principale dell'infrastruttura Active Directory.

Il server SERVER01 gestisce il dominio `destronet.local` e fornisce i servizi necessari all'autenticazione e alla risoluzione dei nomi nella rete del laboratorio.

## 2. Ambiente di laboratorio

| Componente | Configurazione |
|---|---|
| Sistema operativo | Windows Server 2022 Standard Evaluation |
| Nome computer | SERVER01 |
| Dominio Active Directory | `destronet.local` |
| Nome NetBIOS | `DESTRONET` |
| Indirizzo IPv4 rilevato | `192.168.1.24` |
| Subnet mask | `255.255.255.0` |
| Gateway predefinito | `192.168.1.1` |
| Ruoli installati | AD DS e DNS |
| Global Catalog | Abilitato |
| Ruoli FSMO | Tutti assegnati a SERVER01 |

## 3. Configurazione del server

SERVER01 è stato configurato come primo Domain Controller dell'infrastruttura.

Il server è responsabile della gestione centralizzata degli account utente, dei gruppi, delle autenticazioni e delle risorse appartenenti al dominio.

La configurazione comprende:

- Nome del server: `SERVER01`.
- Dominio Active Directory: `destronet.local`.
- Installazione del ruolo Active Directory Domain Services (AD DS).
- Configurazione del servizio DNS.
- Abilitazione del Global Catalog.

## 4. Active Directory Domain Services

È stato configurato il ruolo Active Directory Domain Services per creare una nuova foresta e un nuovo dominio.

**Dominio principale:**

```text
destronet.local
```

**Nome NetBIOS:**

```text
DESTRONET
```

Il server SERVER01 è stato promosso a Domain Controller e costituisce il primo controller di dominio dell'infrastruttura.

## 5. Configurazione DNS

Il servizio DNS è stato installato e configurato insieme ad Active Directory Domain Services.

Durante le verifiche sono state individuate le seguenti zone DNS:

- `destronet.local`
- `_msdcs.destronet.local`

Sono stati inoltre verificati i record di servizio (SRV) utilizzati da Active Directory per individuare i servizi LDAP e Kerberos.

## 6. Global Catalog e ruoli FSMO

SERVER01 è configurato come Global Catalog.

I cinque ruoli Flexible Single Master Operations (FSMO) risultano assegnati a SERVER01:

1. Schema Master.
2. Domain Naming Master.
3. RID Master.
4. PDC Emulator.
5. Infrastructure Master.

Questi ruoli sono stati mantenuti su SERVER01 anche dopo l'aggiunta del secondo Domain Controller.

## 7. Verifiche effettuate

Durante il laboratorio sono state eseguite verifiche sulla configurazione di Active Directory e DNS.

In particolare:

- Controllo delle zone DNS del dominio.
- Verifica dei record SRV LDAP e Kerberos.
- Controllo della configurazione DNS tramite `dcdiag /test:dns`.
- Verifica della presenza dei ruoli FSMO su SERVER01.

Il controllo DNS ha restituito risultati prevalentemente positivi, con un'avvertenza relativa all'indirizzamento IP dinamico.

## 8. Considerazioni tecniche

SERVER01 costituisce il primo Domain Controller dell'ambiente di laboratorio.

Successivamente è stato aggiunto SERVER02 come Domain Controller aggiuntivo, con l'obiettivo di ottenere una seconda istanza dei servizi di directory e DNS e di predisporre l'infrastruttura per le successive attività di replica.

## 9. Conclusione

La configurazione iniziale di SERVER01 ha permesso di realizzare il dominio Active Directory `destronet.local`, installare i servizi AD DS e DNS e predisporre l'infrastruttura per l'aggiunta di un secondo Domain Controller.

---

**Ambiente:** laboratorio virtualizzato Windows Server 2022 su VMware.

**Progetto:** Active Directory – Windows Server Labs.
