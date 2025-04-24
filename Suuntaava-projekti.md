**Suuntaava-projekti (Mika Soininen, 2420064)**

Tilasin MQTT:lta toissijaista topiccia automaatio2/#. Ihmettelin aluksi, kun data oli hieman erilaista kun ensimmäisessä topicissa. Sovelluksen rakennus komentokehotteessa tuotti hieman hankaluuksia, sillä olin muutamia kohtia tehnyt alkujaan eri tavalla ja tarvittavia tiedostoja oli hieman eri poluissa, mikä vaikeutti cmd:n ajamista. Yksi error tuli esimerkiksi komennosta: git push heroku master. Se ratkesi komennolla: heroku git:remote -a mika2404, jolla konfiguroin heroku remoten Git repositoryyn. Lopulta pushin suoritin main -komennolla, koska master antoi erroria. Kaikista erroreista kuitenkin selvittiin ja saatiin appi pyörimään oikein.

Koodissa on myös hieman omaa, lähinnä visualisointia ja inputtia käyttäjälle, kuten kirjekuoren kuva ja teksti "viesti vastaanotettu" (Kun data tulee brokerilta ja se tallennetaan MongoDB). Koodin pieniä muokkauksia voi myös katsella code välilehdeltä.

Alla näyte komentokehotteesta, kun appi käynnistettiin ja ensimmäinen datapaketti tuli välittäjäpalvelimelta:

2025-04-24T18:48:15.168046+00:00 app[api]: Scaled to web@0:Basic worker@1:Basic by user mika.soininen3@metropolia.fi
2025-04-24T18:48:15.286217+00:00 heroku[web.1]: State changed from crashed to down
2025-04-24T18:48:29.212969+00:00 heroku[worker.1]: Starting process with command `node mqtt_mongo.js`
2025-04-24T18:48:29.847489+00:00 heroku[worker.1]: State changed from starting to up
2025-04-24T18:48:30.521075+00:00 app[worker.1]: ✅ Yhdistetty MQTT-brokeriin
2025-04-24T18:51:10.615201+00:00 app[worker.1]: 📩 Viesti vastaanotettu: { lightsensor: 35, moisturesensor: 0, soundsensor: 33 }
2025-04-24T18:51:11.858403+00:00 app[worker.1]: ✅ Data tallennettu MongoDB:hen







