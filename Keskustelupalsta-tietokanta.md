## Määrittely
# Alue
* AlueId integer PRIMARY KEY
* Nimi varchar(50) NOT NULL
* _PalstaId integer FOREIGN KEY (Palsta:PalstaId)_

# Ketju
* KetjuId integer PRIMARY KEY
* Nimi varchar(50) NOT NULL
* AlueId integer FOREIGN KEY (Alue:AlueId)

# Viesti
* ViestiId integer PRIMARY KEY
* Nickname varchar(20) NOT NULL
* Otsikko varchar(50) NOT NULL
* Sisältö varchar(3000) NOT NULL
* Aika timestamp NOT NULL
* Avausviesti boolean NOT NULL
* KetjuId integer FOREIGN KEY (Ketju:KetjuId)
