
## 1.35.0 (03-12-2026)

### Bugfix: 1
- [#41518](https://parermine.regione.emilia-romagna.it/issues/41518) Riconoscimento formato errato per file WAV di grandi dimensioni (oltre 4 GiB)

### Novità: 1
- [#41487](https://parermine.regione.emilia-romagna.it/issues/41487) Patch di sicurezza (aggiornamenti Novembre 2026)

## 1.34.0 (23-10-2026)

### Novità: 2
- [#41204](https://parermine.regione.emilia-romagna.it/issues/41204) Aggiornamento libreria DSS 6.5
- [#41203](https://parermine.regione.emilia-romagna.it/issues/41203) Gestione delle vulnerabilità riscontrate dai test di sicurezza settembre 2026

## 1.33.1 (14-09-2026)

### Bugfix: 1
- [#40966](https://parermine.regione.emilia-romagna.it/issues/40966) Correzione gestione configurazioni su HTTP client generico timeoutConnectionRequest + timeoutResponse 

## 1.33.0 (30-06-2026)

### Novità: 2
- [#40764](https://parermine.regione.emilia-romagna.it/issues/40764) Modifica servizio di verifica firma digitale in "Verifica firma digitale e controllo formati" con introduzione parametro per ottenere il solo formato
- [#40761](https://parermine.regione.emilia-romagna.it/issues/40761) Ottimizzazioni / code re-factor generali con impatto su risorse utilizzate

## 1.32.0 (05-05-2026)

### Novità: 2
- [#40332](https://parermine.regione.emilia-romagna.it/issues/40332) Migrazione Spring Boot 4.x
- [#40321](https://parermine.regione.emilia-romagna.it/issues/40321) Patch di sicurezza per interventi legati a CVE

## 1.31.0 (03-03-2026)

### Novità: 2
- [#40034](https://parermine.regione.emilia-romagna.it/issues/40034) Introduzione certificati AgiD (CA Ministero della difesa) per trusted liste (LOTL)
- [#39961](https://parermine.regione.emilia-romagna.it/issues/39961) Patch di sicurezza per interventi legati a CVE

## 1.30.0 (11-12-2025)

### Bugfix: 2
- [#39413](https://parermine.regione.emilia-romagna.it/issues/39413) Correzione marshalling response "org.springframework.http.converter.HttpMessageNotWritableException: Could not marshal [it.eng.parer.eidas.model.EidasWSReportsDTOTree]: null"
- [#39412](https://parermine.regione.emilia-romagna.it/issues/39412) Correzione gestione LDAP server connection timeout

### Novità: 1
- [#39402](https://parermine.regione.emilia-romagna.it/issues/39402) Patch di sicurezza per interventi legati a CVE

## 1.29.0 (18-09-2025)

### Novità: 1
- [#38977](https://parermine.regione.emilia-romagna.it/issues/38977) Aggiornamento libreria DSS 6.3

## 1.28.0 (22-08-2025)

### Novità: 1
- [#38976](https://parermine.regione.emilia-romagna.it/issues/38976) Introduzione certificato trusted TrustPro QTSP Ltd ("DigiCert Global G2 TLS RSA SHA256 2020 CA1")

## 1.27.0 (07-05-2025)

### Novità: 1
- [#37620](https://parermine.regione.emilia-romagna.it/issues/37620) Aggiornamento librerie obsolete primo quadrimestre 2025

## 1.26.0 (07-03-2025)

### Novità: 2
- [#37263](https://parermine.regione.emilia-romagna.it/issues/37263) Aggiornamento spring boot 3.4.x
- [#37249](https://parermine.regione.emilia-romagna.it/issues/37249) Introduzione di root path esplicito

## 1.25.0 (29-01-2025)

### Novità: 1
- [#34663](https://parermine.regione.emilia-romagna.it/issues/34663) Aggiornamento libreria DSS 6.1

## 1.24.0 (12-12-2024)

### Novità: 1
- [#34662](https://parermine.regione.emilia-romagna.it/issues/34662) Aggiornamento libreria DSS 6.0

## 1.23.0 (19-08-2024)

### Novità: 1
- [#33042](https://parermine.regione.emilia-romagna.it/issues/33042) Aggiornamento librerie obsolete 2024

## 1.22.1 (24-06-2024)

### Bugfix: 1
- [#32811](https://parermine.regione.emilia-romagna.it/issues/32811)  Correzione gestione "log level error" nei casi di errori "non previsti" da "gestiti in verifica firma digitale"

## 1.22.0 (12-06-2024)

### Novità: 1
- [#32708](https://parermine.regione.emilia-romagna.it/issues/32708) Disattivazione PDF/PADES validation security checks (DSS)

## 1.21.0 (10-06-2024)

### Novità: 1
- [#32690](https://parermine.regione.emilia-romagna.it/issues/32690)  Introduzione di logica centralizzata per invocazione revocation URL via "single client instance" (DSS)

## 1.20.0 (06-06-2024)

### Novità: 1
- [#32661](https://parermine.regione.emilia-romagna.it/issues/32661) Ottimizzazione/Re-factor apache client utilizzato per recupero documento da verificare e parametro per disattivazione verifica SSL

## 1.19.0 (31-05-2024)

### Novità: 1
- [#32644](https://parermine.regione.emilia-romagna.it/issues/32644) Introduzione logging JSON body request

## 1.18.0 (22-05-2024)

### Novità: 1
- [#32595](https://parermine.regione.emilia-romagna.it/issues/32595) Introduzione Apache basic client "no-retry" per recupero oggetto da object storage

## 1.17.0 (10-04-2024)

### Novità: 2
- [#31808](https://parermine.regione.emilia-romagna.it/issues/31808) Rilassamento vincoli con verifica OCSP e data certificato antecedenete a quella del responder
- [#31709](https://parermine.regione.emilia-romagna.it/issues/31709) Gestione migliorata sorgenti revoche (cache / online)

## 1.16.0 (14-03-2024)

### Novità: 1
- [#31419](https://parermine.regione.emilia-romagna.it/issues/31419) Attivazione statistiche per monitoraggio con prometheus

## 1.15.1 (16-02-2024)

### Bugfix: 1
- [#31275](https://parermine.regione.emilia-romagna.it/issues/31275) Correzione errore PKI su https://elektroninisparasas.lt/LT-TSL.xml

## 1.15.0 (29-01-2024)

### Novità: 2
- [#31006](https://parermine.regione.emilia-romagna.it/issues/31006) Introduzione PARER custom policy constraint.xml
- [#30988](https://parermine.regione.emilia-romagna.it/issues/30988) Aggiornamento libreria DSS 5.13

## 1.14.0 (05-12-2023)

### Novità: 1
- [#30720](https://parermine.regione.emilia-romagna.it/issues/30720) Eliminazione delle logiche custom per estrarre informazioni dal report Eidas

## 1.13.0 (13-11-2023)

### Novità: 1
- [#30839](https://parermine.regione.emilia-romagna.it/issues/30839) Aggiornamento documentazione di progetto

## 1.12.0 (29-09-2023)

### Novità: 1
- [#30417](https://parermine.regione.emilia-romagna.it/issues/30417) Utilizzo della modalità fluent di slf4j

## 1.11.2 (26-09-2023)

### Bugfix: 1
- [#30312](https://parermine.regione.emilia-romagna.it/issues/30312) Correzione errori di recupero delle CRL 

## 1.11.1 (13-09-2023)

### Bugfix: 2
- [#30189](https://parermine.regione.emilia-romagna.it/issues/30189) Eliminazione OracleDB constraint e introduzione configurazione per eliminazione di oggetti "non più validi"
- [#30078](https://parermine.regione.emilia-romagna.it/issues/30078) Correzione processo di verifica documenti "multi busta" con DSS-EIDAS versione 5.12

## 1.11.0 (16-08-2023)

### Novità: 3
- [#29863](https://parermine.regione.emilia-romagna.it/issues/29863) Aggiornamento librerie obsolete 2023
- [#29853](https://parermine.regione.emilia-romagna.it/issues/29853) Aggiornamento alle versione 5.12 della libreria DSS
- [#29852](https://parermine.regione.emilia-romagna.it/issues/29852) Modifica gestione TLS (rimosso il default alla versione v1.2) con inserimento certificato trusted "Certigna Services CA" 

## 1.10.0 (28-06-2023)

### Novità: 2
- [#29717](https://parermine.regione.emilia-romagna.it/issues/29717) Gestione casi in cui il certificato del responder OCSP ha data di inizio validità maggiore del riferimento temporale a cui si chiede di verificare la firma
- [#29693](https://parermine.regione.emilia-romagna.it/issues/29693) Introduzione degli attribute su reponse dei servizi (ETag + last-modified) e aggiornamento spring boot

## 1.9.0 (19-05-2023)

### Novità: 1
- [#27885](https://parermine.regione.emilia-romagna.it/issues/27885) Gestione risposta Verifica Eidas se impostato a true UtilizzoDataFirmaPerRifTemp

## 1.8.0 (28-02-2023)

### Novità: 1
- [#28008](https://parermine.regione.emilia-romagna.it/issues/28008) Modifica parametri di input per object storage

## 1.7.0 (10-01-2023)

### Novità: 1
- [#28141](https://parermine.regione.emilia-romagna.it/issues/28141)  Aggiornamento libreria dss 5.11

## 1.6.0 (23-11-2022)

### Novità: 1
- [#27525](https://parermine.regione.emilia-romagna.it/issues/27525) aggiornamento libreria dss 5.10

## 1.5.0 (18-10-2022)

### Novità: 1
- [#27361](https://parermine.regione.emilia-romagna.it/issues/27361) Analisi librerie obsolete 2022

## 1.4.1 (03-08-2022)

### Bugfix: 1
- [#27524](https://parermine.regione.emilia-romagna.it/issues/27524) Correzione verifica firma documenti PDF PADES

## 1.4.0 (31-05-2022)

### Novità: 1
- [#27181](https://parermine.regione.emilia-romagna.it/issues/27181) Aggiornamento libreria DSS 5.9

## 1.3.4

### Bugfix: 1
- [#27182](https://parermine.regione.emilia-romagna.it/issues/27182) Correzione gestione log applicativi

### Novità: 2
- [#27183](https://parermine.regione.emilia-romagna.it/issues/27183) Migrazione su Oracle del db h2 interno all'applicazione 
- [#27013](https://parermine.regione.emilia-romagna.it/issues/27013) Introduzione supporto decodifica base64 

## 1.3.3

### Novità: 1
- [#27098](https://parermine.regione.emilia-romagna.it/issues/27098) Aggiornamento Springboot per vulnerabilità Spring4Shell

## 1.3.2 (08-02-2022)

### Novità: 1
- [#26665](https://parermine.regione.emilia-romagna.it/issues/26665) Aggiornamento librerie obsolete primo quadrimestre 2021

## 1.3.1 (09-12-2021)

### Novità: 1
- [#26363](https://parermine.regione.emilia-romagna.it/issues/26363)  Gestione system logging attraverso logback

## 1.3.0

### Novità: 1
- [#24518](https://parermine.regione.emilia-romagna.it/issues/24518) Gestione degli ocsp in fase di verifica firme

## 1.2.2

### Bugfix: 1
- [#25763](https://parermine.regione.emilia-romagna.it/issues/25763) Correzione recupero mimetype

## 1.2.1

### Novità: 1
- [#25402](https://parermine.regione.emilia-romagna.it/issues/25402) Aggiornamento jdk versione 11
## 1.2.0

### Novità: 1
- [#25244](https://parermine.regione.emilia-romagna.it/issues/25244) Aggiornamento immagine Ubi RedHat JDK 11

## 1.1.8 (20-05-2021)

### Novità: 1
- [#25133](https://parermine.regione.emilia-romagna.it/issues/25133)  Aggiornamento immagine Ubi RedHat


## 1.0.5 (2019-11-12)
### Added
 * [94f59b8](../../commit/94f59b8) - __(Stefano Sinatti)__ /v1/report-firma output XML / EidasParerException as JSON
 * [b7a31f5](../../commit/b7a31f5) - __(Stefano Sinatti)__ REST API: Fixed Jaxb serializazion problem (Response JSON Object)
 * [8879489](../../commit/8879489) - __(Lorenzo Snidero)__ Disabilitato il controllo OCSP

Disabilitato il controllo delle revoche tramite OCSP. In questo recupera le informazioni dalla lista di distribuzione delle CRL (ove specificata).
Quando verrà effettuata l'implementazione anche su SACER dell'OCSP andrà ri-abilitato.

 
 * [9e98d69](../../commit/9e98d69) - __(Stefano Sinatti)__ fix exception management
 * [d0aee61](../../commit/d0aee61) - __(Lorenzo Snidero)__ FIX: rilanciata l'eccezione gestita

Rilanciata l'eccezione gestita nel blocco try-catch-finally.
Wrappando l'eccezione in un'eccezione _terminale_ gestita è possibile, lato sacerws, gestire in maniera più efficiente il retry mandandolo in corto-circuito.
Senza rilanciare l'eccezione su sacerws andava in null pointer exception il popolamento di EsitoValidazioneEidas (i report erano nulli).

 * [812317d](../../commit/812317d) - __(Stefano Sinatti)__ fix gestione exception with final / log timing
 * [b121f31](../../commit/b121f31) - __(Stefano Sinatti)__ [ci skip] fix default config
 * [a2bce05](../../commit/a2bce05) - __(Lorenzo Snidero)__ FIX: Inizializzazione lista su eccezione default

Nel metodo toString dell'EidasParerException viene ciclata la lista dei dettagli. Se non viene inizializzata viene lanciata un'eccezione.
Inizializzata la lista con un ArrayList vuoto.

 * [32d9402](../../commit/32d9402) - __(Stefano Sinatti)__ [ci skip] fix deployments config
 * [d64f6c9](../../commit/d64f6c9) - __(Stefano Sinatti)__ fix UI + dss.properties su yaml
 * [502c054](../../commit/502c054) - __(Stefano Sinatti)__ fix UI
 * [42e96b2](../../commit/42e96b2) - __(Stefano Sinatti)__ re-factor coding
 * [d4d8f95](../../commit/d4d8f95) - __(Stefano Sinatti)__ introdotta validazione input / fix UI
 * [6cd9460](../../commit/6cd9460) - __(Stefano Sinatti)__ [ci skip] fix formatted java file
 * [59f8219](../../commit/59f8219) - __(Stefano Sinatti)__ input verified
 * [d180590](../../commit/d180590) - __(Stefano Sinatti)__ [ci skip] fix / cleaning code / tika 1.22
 * [6408e60](../../commit/6408e60) - __(Stefano Sinatti)__ fix / cleaning code
 * [1060e41](../../commit/1060e41) - __(Stefano Sinatti)__ [ci skip] DSS + H2
 * [047d2fb](../../commit/047d2fb) - __(Stefano Sinatti)__ logging with UUID / fix code
 * [a0b69a4](../../commit/a0b69a4) - __(Stefano Sinatti)__ fix : verifica se report contiene almeno una firma
 * [8a7e452](../../commit/8a7e452) - __(Stefano Sinatti)__ fix gestione crl number
 * [bde8412](../../commit/bde8412) - __(Stefano Sinatti)__ fix gestione input idComponente/SottoComponente
 * [425d629](../../commit/425d629) - __(Stefano Sinatti)__ [ci skip] Update .gitlab-ci.yml
 * [cad16d6](../../commit/cad16d6) - __(Stefano Sinatti)__ fix page
 * [7263d7f](../../commit/7263d7f) - __(Stefano Sinatti)__ added search on prop
 * [7da3b34](../../commit/7da3b34) - __(Stefano Sinatti)__ thymeleaf fragments applied
 * [2d34546](../../commit/2d34546) - __(Stefano Sinatti)__ fix code and okd deployments
 * [53b75df](../../commit/53b75df) - __(Stefano Sinatti)__ fix html
 * [1e1c5fe](../../commit/1e1c5fe) - __(Stefano Sinatti)__ Spring security supported
 * [309244d](../../commit/309244d) - __(Lorenzo Snidero)__ FEAT: Aggiunte date di validazione

Aggiunta compilazione di data/ora di inizio e fine verifica.

 * [c32c4a3](../../commit/c32c4a3) - __(Lorenzo Snidero)__ FIX: aggiunta propOrder relativa al selfLink

Aggiunto nell'oggetto di risposta eidas il selfLink. Senza questa aggiunta il marshal (su sacerws) fallisce

* [f4a995d](../../commit/f4a995d) - __(Stefano Sinatti)__ fix exception handler
 * [a4d2b9b](../../commit/a4d2b9b) - __(Stefano Sinatti)__ SelfLink added & code re-factor
 * [1d29c1c](../../commit/1d29c1c) - __(Stefano Sinatti)__ aggiunto su model EsitoValidazioneEidas
 * [2609909](../../commit/2609909) - __(Lorenzo Snidero)__ Aggiunta ENV_VAR per abilitare Jolokia. Aggiunta la variabile d'ambiente AB_JOLOKIA_OFF a true per esporre jolokia fornito da spring boot.
 * [5466c96](../../commit/5466c96) - __(Stefano Sinatti)__ actuator exposed changed
 * [2609909](../../commit/2609909) - __(Lorenzo Snidero)__ Aggiunta ENV_VAR per abilitare Jolokia

Aggiunta la variabile d'ambiente AB_JOLOKIA_OFF a true per esporre jolokia fornito da spring boot.

 * [9d1687f](../../commit/9d1687f) - __(Lorenzo Snidero)__ Recupero del crl number

Aggiunta l'estrazione dell'estensione CRL number (OID 2.5.29.20) dalla CRL.
L'informazione è stata aggiunta alla mappa delle estensioni.

 * [8156fc9](../../commit/8156fc9) - __(Lorenzo Snidero)__ Compilazione estensioni su marca e firma

Aggiunta delle estensioni relative alla marca e alla firma sul report.
Le estensioni sono relative al base64 della firma o della marca apposta.

 * [2bcc311](../../commit/2bcc311) - __(Lorenzo Snidero)__ Estrazione del base64 relativa alla firma/marca

Estrazione dei byte relativi alla firma. Tali byte vengono codificati in base64 e restituiti a sacer per essere salvati su ARO_MARCA_COMP e ARO_FIRMA_COMP.
Prima versione (non definitiva).
