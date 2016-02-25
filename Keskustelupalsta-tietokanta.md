## Määrittely
# Alue
* AlueId integer PRIMARY KEY
* Nimi varchar(50) NOT NULL

# Ketju
* KetjuId integer PRIMARY KEY
* Nimi varchar(50) NOT NULL (<-- tätä varcharia täytyy kasvattaa, jotta se mahtuu olemaan hieman pidempi keskustelunavausviesti. T:Henri)
* AlueId integer FOREIGN KEY (Alue:AlueId)

# Viesti
* ViestiId integer PRIMARY KEY
* Nickname varchar(20) NOT NULL
* Otsikko varchar(50) NOT NULL
* Sisalto varchar(3000) NOT NULL
* Aika timestamp NOT NULL
* Avausviesti boolean NOT NULL (<-- tämä boolean pitäisi mun mielestä pudottaa kokonaan pois, koska Ketjut ovat meillä itseasiassa niitä keskustelunavauksia ja kaikki Viestit ovat vain vastauksia niihin. Tosin tällöin tarvitsee ehkä myös Ketjuun nicknamen ja timestampin... Ja lisäksi viesteissä otsikko taitaa olla turha sen perusteella, miltä niiden tulee näyttää tuolla ryhmätyöohjeissa. T:Henri)
* KetjuId integer FOREIGN KEY (Ketju:KetjuId)
