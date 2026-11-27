# 03 – Configurazione e verifiche DNS

## 1. Obiettivo

Questo documento descrive la configurazione e le verifiche del servizio DNS nell'infrastruttura Active Directory del laboratorio.

Il DNS è un servizio fondamentale per Active Directory: consente ai client e ai Domain Controller di individuare i servizi del dominio, risolvere i nomi dei server e supportare il processo di autenticazione.

## 2. Ambiente di laboratorio

| Componente | Configurazione |
|---|---|
| Dominio Active Directory | `destronet.local` |
| Domain Controller principale | SERVER01 |
| Indirizzo IPv4 SERVER01 | `192.168.1.24` |
| Domain Controller aggiuntivo | SERVER02 |
| Indirizzo IPv4 SERVER02 | `192.168.1.12` |
| DNS su SERVER01 | Installato |
| DNS su SERVER02 | Installato |

## 3. Configurazione DNS su SERVER01

SERVER01 ospita il servizio DNS utilizzato dall'infrastruttura Active Directory.

La configurazione DNS del server prevede il riferimento al servizio locale, attraverso gli indirizzi:

```text
127.0.0.1
::1
```

Questi indirizzi identificano rispettivamente l'interfaccia locale IPv4 e IPv6.

## 4. Zone DNS di Active Directory

Durante le verifiche su SERVER01 sono state individuate le seguenti zone:

| Zona DNS | Descrizione |
|---|---|
| `destronet.local` | Zona principale del dominio Active Directory |
| `_msdcs.destronet.local` | Zona utilizzata per individuare i servizi e i Domain Controller |

La zona `_msdcs` contiene informazioni fondamentali per l'individuazione dei servizi Active Directory.

## 5. Record DNS SRV

Sono stati verificati i record SRV relativi ai servizi LDAP e Kerberos.

Questi record permettono ai computer appartenenti al dominio di individuare i servizi necessari per l'autenticazione e la comunicazione con i Domain Controller.

Tra i record verificati:

- `_ldap`, utilizzato per individuare i servizi LDAP.
- `_kerberos`, utilizzato per individuare i servizi Kerberos.

## 6. Configurazione DNS su SERVER02

Prima di entrare nel dominio, SERVER02 è stato configurato per utilizzare SERVER01 come server DNS preferito.

**DNS preferito:**

```text
192.168.1.24
```

Questa configurazione ha consentito a SERVER02 di risolvere il nome del dominio `destronet.local` e individuare il Domain Controller esistente durante la fase di aggiunta al dominio e promozione.

Durante la promozione di SERVER02 è stato installato anche il ruolo DNS.

## 7. Verifiche DNS

Le verifiche del servizio DNS sono state effettuate attraverso gli strumenti di Windows Server.

È stato utilizzato il comando:

```powershell
dcdiag /test:dns
```

Il controllo ha restituito risultati prevalentemente positivi, con un'avvertenza relativa all'indirizzamento IP dinamico.

Sono stati inoltre controllati i record SRV e le zone DNS presenti sul server.

## 8. Comandi utili per le verifiche

I seguenti comandi PowerShell possono essere utilizzati per ripetere i controlli DNS.

### 8.1 Risoluzione del dominio

```powershell
Resolve-DnsName destronet.local -Server 192.168.1.24
```

### 8.2 Individuazione dei Domain Controller tramite record LDAP

```powershell
Resolve-DnsName -Name "_ldap._tcp.dc._msdcs.destronet.local" -Type SRV -Server 192.168.1.24
```

### 8.3 Verifica dei record Kerberos

```powershell
Resolve-DnsName -Name "_kerberos._tcp.destronet.local" -Type SRV -Server 192.168.1.24
```

Questi comandi sono riportati come strumenti di verifica ripetibile. Non vengono attribuiti risultati specifici a esecuzioni non documentate.

## 9. Considerazioni tecniche

La corretta configurazione DNS è indispensabile per il funzionamento di Active Directory.

In particolare, i record SRV consentono ai sistemi appartenenti al dominio di individuare automaticamente i servizi LDAP e Kerberos.

SERVER01 e SERVER02 dispongono entrambi del ruolo DNS. La verifica approfondita della replica delle zone DNS tra i due server costituisce un'attività distinta dalle verifiche di risoluzione dei nomi e deve essere documentata con test specifici.

## 10. Conclusione

Le verifiche effettuate hanno permesso di controllare la presenza delle zone DNS del dominio e dei record necessari al funzionamento di Active Directory.

La configurazione DNS costituisce un elemento fondamentale per la comunicazione tra i Domain Controller e per le successive attività di replica.

---

**Ambiente:** laboratorio virtualizzato Windows Server 2022 su VMware.

**Progetto:** Active Directory – Windows Server Labs.
