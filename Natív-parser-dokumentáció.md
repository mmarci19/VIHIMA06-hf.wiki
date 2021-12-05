# Natív parser komponens dokumentáció

Az alkalmazás CAFF feldolgozásáért felelős natív komponensét C++ nyelven írtuk. Úgy működik, hogy parancssori a paraméterként megadott .CAFF fájlt beolvassa, és amennyiben szintaiktikailag megfelel, elvégezzük a konverziót. Sikeres konverzió esetén az output fájlok a bináris állomány mellé íródnak. Maga a kimeneti animáció outgif.gif néven áll elő, a hozzá tartozó, CAFF fájl által tartalmazott metaadatokat pedig az out.json állomány tartalmazza. Sikeres konvertálást a program standard kimenetére írt CONVERSION SUCCESFUL üzenettel jelzi, amennyiben pedig valami hiba történt a feldolgozás közben, a standard errorra, soronként kerülnek kiírásra a hiba okai.

Futtatás példa (Windows):
`./parser.exe 3.caff`


### A konvertálás folyamata:


A konvertálás a convert_caff függvény meghívásával történik, az alább látható módon:

	void convert_caff(string filename) {
		std::ifstream stream(filename, std::ios::in | std::ios::binary);
		caffFileData = std::vector<uint8_t>(std::istreambuf_iterator<char>(stream), std::istreambuf_iterator<char>());
		long long fileByteCount = caffFileData.size();
		long long position = 0;
		do {
			position = read_block(position);
		} while (position < fileByteCount);

		...
		// Write gif data to file
		...
	}

Először beolvassuk a paraméterként kapott elérési útról a fájlt egy bufferbe, később ebből a bufferből fogjuk olvasni a fájladatokat. Egy position változóban tartjuk nyilván, hogy aktuálisan hol tartunk a fájl feldolgozásában, ez kezdetben 0. A read_block függvény egy CAFF blokk feldolgozását végzi, és visszatér a blokk végi pozícióval. Miután minden blokkot feldolgozott a program, és nem eredményezett hibát, fájlba írjuk a gifet és a hozzá tartozó jsont. A gif fájlt egy gif-h nevű, nyílt forráskódú könyvtár segítségével generáljuk(https://github.com/charlietangora/gif-h).

A `read_block` függvény `read_block_header(long startIndex)` hívásával kezdődik, ami kiolvassa a block típusát és hosszát, majd visszatér egy ezeket tartalmazó struktúrával.
A block type függvényében `read_caff_header_data(long startIndex)`, `read_caff_credits_data(long startIndex)`, `read_caff_animation_data(long startIndex)` függvények valamelyike hívódik meg.

A `read_caff_animation_data(long startIndex)` függvény esetén a hossz beolvasása után `CiffParse(long startIndex)` függvény hívásával kiolvassuk egy CIFF blokkhoz tartozó meta- és képadatokat, majd egy struktúrában visszaadjuk azokat.

Feldolgozás közben különféle ellenőrzéseket végzünk hosszokra, "magic string" értékekre.
Biztonsági megfontolásokból a bufferből való olvasáshoz `.at(index)` függvényt használjuk, amely túlindexelés esetén kivételd dob.

 # Natív komponens statikus tesztelése
A natív komponens statikus tesztelésére a CppCheck tool-t használtuk, amely elemzi a projekt összes .c,.cpp,.h,.hpp, stb.. kiterjesztésű állományát.

![](https://github.com/mmarci19/VIHIMA06-hf/blob/main/images/native_static.PNG?raw=true)

# Natív komponens dinamikus tesztelése
A natív komponenst a Valgrind memóriaszivárgást detektáló tooljával teszteltük az összes kiadott fájllal, és egy módosított, hibás állománnyal.

![](https://github.com/mmarci19/VIHIMA06-hf/blob/main/images/native_memcheck.png?raw=true)