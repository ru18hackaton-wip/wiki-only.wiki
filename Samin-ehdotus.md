Luodaan wrapperi-luokka _ev3dev_ käskyille, esim. _hackbot_ nimellä. Tällöin "rautarajapinta" on kapseloituna ja välitettävissä ohjelman eri osille. Myöskin "rinnakkaisuudesta" johtuvat ongelmat saadaan helposti korjattua.

Ohjelman ydin pyörisi _py_trees_-kirjaston ympärillä. Se tarjoaa käyttäytymispuun "älyä" varten, jolloin tarvitsee toteuttaa ko. kirjaston Behavior-luokka toimintojen eri osa-alueille. Kirjasto tukee erilaisia solmujen käyttäytymismalleja, aina satunnaisesta sarjalliseen. Puumallin avulla saisimme helposti radan eri osat sarjoitettua, mutta samalla ongelmatilanteet ratkaistua sopivien "virhesolmujen" avulla.

Tarkoitus on vielä testata kirjastoja ennen hackatonia, ettei ehdotus olisi huonosti toimiva.