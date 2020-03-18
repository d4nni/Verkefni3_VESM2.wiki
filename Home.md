# Verkefni 3 svör við spurningum og fleira
## Verkefni 3.1
* i. Helsti munurinn á Graphical og Character LCD er að Character hefur hvern og einn einasta pixel grid á meðan Graphical er bara með einn grid af pixlum, þeir eiga líka til að vera stærri heldur en character skjáirnir og dýrari.
* ii. RS pinninn leyfir microcontroller-inum að segja LCD hvort hann vilji sýna data sem kemur frá data pinnunum, skrifað í ASCII bókstöfum, eða ef það er command byte, eins og "change position of the cursor".
* iii. Ef að RW pinninn er ekki settur í ground fer ekkert í LCD skjáinn og sömuleiðis er ekkert hægt að lesa frá honum vegna þess að hann þarf að tengjast til að sýna einhverja mynd eða lesa eitthvað, sama hvort maður þurfi að nota pinnann eða ekki.
* iv. LCD 1602 getur birt 32 stafi í einu, 16 í efri línu og 16 í neðri. Model númerið segir þetta meðal annars, 16 og 02 eða 16 x 2.
* v. Ástæðan fyrir því af hverju maður þarf að nota nokkra pinna á sama tíma til þess að stýra LCD 1602 er sú að þeir eru að senda gögnin sem skjárinn tekur við og býr til myndir úr þeim.
* Auka Spurning Svar: Maður gæti viljað nota 8 pinna í staðinn fyrir bara 4 til þess að fá aukinn hraða í birtingu upplýsinga á skjánum.
* [Myndband af verklegum hluta](https://www.youtube.com/watch?v=qYBqafArh5s)
* [Kóði](https://github.com/d4nni/Verkefni3_VESM2/blob/master/LCD_Virkni.ino)

## Verkefni 3.2