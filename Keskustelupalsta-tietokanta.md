## Määrittely
# Alue
* AlueId integer PRIMARY KEY
* Nimi varchar(50) NOT NULL
> CREATE TABLE Alue (AlueId integer PRIMARY KEY, Nimi varchar(50) NOT NULL);

# Ketju
* KetjuId integer PRIMARY KEY
* Nimi varchar(1000) NOT NULL
* AlueId integer FOREIGN KEY (Alue:AlueId)
> CREATE TABLE Ketju (KetjuId integer PRIMARY KEY, Nimi varchar(1000) NOT NULL, 
> AlueId integer NOT NULL, FOREIGN KEY(AlueId) REFERENCES Alue(AlueId));

# Viesti
* ViestiId integer PRIMARY KEY
* Nickname varchar(50) NOT NULL
* Sisalto varchar(3000) NOT NULL
* Aika timestamp NOT NULL
* KetjuId integer FOREIGN KEY (Ketju:KetjuId)
> CREATE TABLE Viesti (ViestiId integer PRIMARY KEY, Nickname varchar(50) NOT NULL,
> Sisalto varchar(3000) NOT NULL, Aika timestamp NOT NULL, 
> KetjuId integer NOT NULL, FOREIGN KEY(KetjuId) REFERENCES Ketju(KetjuId));