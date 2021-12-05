A backend ASP.NET Core alatt íródott, és a felépítéséhez a BLL-DAL architektúrát használtuk:

![](https://github.com/mmarci19/VIHIMA06-hf/blob/main/images/bll%20dal.drawio%20(1).png)

## BLL - BUSINESS LOGIC LAYER
## CaffStore.Bll

**Dto (Data Transfer Object):**

* CiffDto:
* * Egy .ciff fájlt reprezentáló Dto.
+Enumerable<string> Tags
+string Caption

* CommentDto: 
* * Egy kommentet reprezentáló Dto.
+string Username
+DateTime createdAd
+string Content

* DetailsDto:
* * Egy kép adatait reprezentáló Dto.
+Guid id
+string Date
+string Creator
+string FileName
+string GifRoute
+List<CiffDto> Ciffs
+List<CommentDto> Comments

* UploadedImagesResponseDto:
* * Egy feltöltött képet reprezentáló Dto.
+Guid id
+string FileName
+string GifRoute
+string CaffRoute

* UserDto:
* * Egy felhasználót reprezentáló Dto.
+string Id
+string UserName

**Interfészek:**
* IStoreService:
A kontrollerrel megegyező függvények.

* IUserService:
* * GetCurrentUserId():
A jelenlegi felhasználó ID-jának visszaadása
* * GetCurrentUserName()
A jelenlegi felhasználó nevének visszaadása
* * GetCurrentUserRole()
A jelenlegi felhasználó "jogát" adja vissza

* Szolgáltatások:
* * StoreService
* * UserService

Implementálják az interfészeket.

* Natív komponens hívása:

* A backend parancssori argumentumokkal hívódnak meg.

![](https://github.com/mmarci19/VIHIMA06-hf/blob/main/images/Ke%CC%81pernyo%CC%8Bfoto%CC%81%202021-12-05%20-%2023.19.43.png)

***


## DAL - DATA ACCESS LAYER
## CaffStore.Dal 

* Modellek:

* CaffFile
* * +Guid id
* * +string OriginalFileName
* * +ICollection<Comment> Comments
* * +string GifRoute
* * +string CaffRoute
* * +string Date
* * +string Creator
* * ICollection<CiffFile> CiffFiles

* CiffCile
* * +Guid id
* * +string Caption
* * +IEnumerable<Tag> Tags
* * +Guid CaffFileId
* * +CaffFile caffFile

* Comment
* * +Guid Id 
* * +string Author 
* * +DateTime CommentDate 
* * +string Content
* * +Guid CaffFileId 
 
* Tag
* * +string: Text

**CaffStore.Api**

* Kontrollerek: 

* * StoreController:
 UploadAsync():
A képfeltöltés aszinkron megvalósítása.
* * BrowseImages(filter):
A filterrel megadott szöveg alapján lehet keresni a feltöltött képek között, aszinkron módon
* * GetImageById(id):
A megadott id alapján lehet képet keresni, aszinkron módon
* * AddComment(imageID, comment):
Komment hozzáadása aszinkron módon

## Felhasználói azonosító komponens:

## CaffStore.IdentityProvider

**Kontrollerek:**

* UserController:
* * Get(): egy adott felhasználó visszaadása
* * SetUserName(): felhasználónév beállítása

* Dto:
* * +string Id
* * +string UserName

* Servicek:
* * ProfileService:

* GetProfileDataAsync()
* * Aszinkron kérés a felhasználói adatok lekérésére

* IsActive()
* * A felhasználó aktív-e

# Backend statikus tesztelése

A backend oldali kód statikus tesztelésére a SonarQube elemző eszközét használtuk.

![Backend statikus tesztelése](https://github.com/mmarci19/VIHIMA06-hf/blob/main/images/backend_static.PNG?raw=true)

A tool konkrét sebezhetőséget nem talált, azonban ellátott hasznos kódolási stílusbeli tanácsokkal, illetve felhívta a figyelmünket potenciálisan aggályos fejlesztői döntésekre, mint például hogy nem maximáltuk a feltölthető fájl méretét. 

![Fajlmeret nincs korlatozva](https://github.com/mmarci19/VIHIMA06-hf/blob/main/images/backend_filesize.PNG?raw=true)


# Unit Testek

### A StoreController alapműködését hivatott ellenőrizni.

* browseImagesReturnNotNull() 
A képek böngészése nem null-t ad vissza.

* getImageByIdReturnNotNull()
Egy kép lekérése nem null-t ad vissza.

* AddCommentTest()
Komment hozzáadása sikeres-e.

