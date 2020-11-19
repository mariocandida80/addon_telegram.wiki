Per far funzionare Telegram con Home Assistant bisogna configurare 2 cose:<br>
Il notify<br>
Il bot<br>

Per prima cosa andiamo su telegram e cerchiamo "botfather".<br>
Una volta entrati nel bot cliccate su /start dopodiché digitate /newbot e inviate. <br>
Ora digitate /newbot e date invio. <br>
Botfather ora vi chiederà come chiamare il vostro bot.<br>
Digitate un nome e date invio. Se il nome è già stato preso da qualcuno, vi chiederà di inserirne un altro.<br> 
Ora vi chiederà come chiamare il vostro bot. Dovrete aggiungere alla fine il suffisso bot esempio: lamiaprova_bot.<br>
Botfather ora vi darà una chiave API, copiatela che vi servirà in seguito.<br>
Fatto ciò, <a href="https://t.me/get_id_bot">cliccate qui </a>per aprire il bot chatID. Una volta aperto, cliccate su start e poi digitate /getid; copiate il numero della vostra chat ID che a breve ci servirà.<br>

Ora andate in Home Assistant e aprite il file configuration.yaml e aggiungete le seguenti righe:<br>

telegram_bot:
  - platform: polling
    api_key: chiave_API
    allowed_chat_ids:
      - chat_ID

notify:
  - name: Marco
    platform: telegram
    chat_id: chat_ID

Sostituiti chiave_API e chat_ID con quelli che avete ottenuto prima.<br>
Riavviate.

