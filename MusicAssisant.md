# Music Assistant - Errore "Adjusting group members is not allowed"

> **Navigazione**: [[Home]] → [[[HomeAssistant](https://github.com/alex-install/Document/wiki/Troubleshooting-HomeAssistant)]] → **Music Assistant - Sonos Group Fix**

## Descrizione del problema

Music Assistant genera l'errore seguente quando tenta di riprodurre contenuti su dispositivi Sonos:

```
music_assistant_models.errors.PlayerCommandFailed: Adjusting group members is not allowed for group MUSIC_ASSISTANT_SONOS_GROUP
```

## Sintomi

- ❌ Impossibilità di riprodurre musica sui dispositivi Sonos
- ❌ Errori di "UnsupportedFeaturedException" nei log
- ❌ Comandi di play che falliscono con errori di grouping
- ❌ Dispositivi Sonos che sembrano non rispondere ai comandi

## Causa principale

Il problema si verifica quando l'**app Sonos ufficiale è aperta contemporaneamente** a Music Assistant. 

### Perché succede

1. **Conflitto di controllo**: Entrambe le applicazioni tentano di gestire gli stessi dispositivi Sonos
2. **Blocco dei gruppi**: L'app Sonos ufficiale "blocca" i gruppi che sta gestendo attivamente
3. **Priorità dell'app ufficiale**: Sonos dà priorità all'app nativa, respingendo i comandi di Music Assistant
4. **Operazioni di sincronizzazione**: Music Assistant tenta di ricreare/modificare gruppi che sono sotto il controllo dell'app Sonos

## ✅ Soluzione

### Soluzione immediata
**Chiudere completamente l'app Sonos** prima di utilizzare Music Assistant.

### Verifica della risoluzione
1. Chiudi l'app Sonos su tutti i dispositivi (smartphone, tablet, computer)
2. Verifica che l'app non sia attiva in background
3. Testa la riproduzione tramite Music Assistant
4. Controlla che i log non mostrino più errori di grouping

## 📋 Best Practices

### ✅ Cosa fare
- **Usa una sola app alla volta** per controllare i dispositivi Sonos
- **Chiudi sempre l'app Sonos** prima di usare Music Assistant come controller principale
- **Se devi usare l'app Sonos**, chiudi temporaneamente Music Assistant

### ❌ Cosa evitare
- Non lasciare l'app Sonos aperta in background
- Non alternare rapidamente tra le due app
- Non tentare di gestire gli stessi gruppi da entrambe le applicazioni

## 🔧 Troubleshooting avanzato

Se il problema persiste dopo aver chiuso l'app Sonos:

### 1. Riavvio di Music Assistant
```bash
# Se usi Docker
docker restart music-assistant

# Se usi Home Assistant addon
Riavvia l'addon Music Assistant
```

### 2. Reset dei gruppi Sonos
1. Apri l'app Sonos
2. Sciogli tutti i gruppi esistenti
3. Chiudi l'app Sonos
4. Riavvia Music Assistant
5. Ricrea i gruppi tramite Music Assistant (se necessario)

### 3. Riconfigazione provider Sonos
1. Vai alle impostazioni di Music Assistant
2. Disabilita il provider Sonos
3. Riavvia Music Assistant
4. Riabilita il provider Sonos
5. Attendi la nuova scoperta dei dispositivi

## 📊 Log di esempio

### Errore tipico
```
music_assistant_models.errors.UnsupportedFeaturedException: 
Adjusting group members is not allowed for group MUSIC_ASSISTANT_SONOS_GROUP
```

### Dopo la risoluzione
```
DEBUG: Handling command cmd_play for player MUSIC_ASSISTANT_SONOS_GROUP
DEBUG: Successfully started playback on Sonos group
```

## ⚠️ Note importanti

- Questo è un **comportamento normale** del sistema Sonos per prevenire conflitti
- Il problema è **temporaneo** e si risolve chiudendo l'app in conflitto
- **Non è necessario** riconfigurare Music Assistant ogni volta
- La soluzione è **immediata** una volta chiusa l'app Sonos

## 🔗 Pagine correlate

- [[HomeAssistant Troubleshooting]] - Torna alla sezione principale
- [[Home]] - Wiki principale

## 📚 Altre guide Music Assistant

- *[Altre guide da aggiungere]*

---

**Data ultimo aggiornamento**: 23 settembre 2025  
**Testato con**: Music Assistant 2.x, Dispositivi Sonos Gen 2/3  
**Wiki**: [[Home]] → [[HomeAssistant Troubleshooting]] → **Music Assistant - Sonos Group Fix**