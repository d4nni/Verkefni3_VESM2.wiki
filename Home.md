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
### 1. svör
* i. Stepper motor er þannig ólíkur hefðbundnum DC motor að hann eru góður til að fá nákvæma stöðu og er oftast kassalaga á meðan DC er oftast í formi sívalnings.
* ii. Servo motor er þannig ólíkur hefðbundnum DC motor að hann er fær um að færast á nákvæmari stöðu en DC motorinn, en þó eru einhverjir servos sem hafa ekki þann eiginleika. Servo motorinn sömuleiðis eins og stepper motorinn er oftast kassalaga.
* iii. Til þess að stjórn hvaða átt DC motor snýst þarf maður að breyta tengingum á gnd og volts, s.s. ef maður er með mótor tengdan gnd í gnd og volt í volt þarf maður að tengja nákvæmlega öfugt til að fá hann til að snúast í hina áttina þ.e.a.s. gnd í volt í volt í gnd. 
* iv. Transistor er hannaður til þess að magna upp strauminn og eru þeir allir mismunandi þegar kemur að hvað þeir geta mikið.
* v. NPN transistor leyfir rafmagni að að flæða þegar straumur er settur í gegnum hann á meðan PNP gerir nákvæmlega öfugt, s.s stoppar rafmagnið þegar hann er tengdur.
### TinkerCad 
* [TinkerCad Tengill](https://www.tinkercad.com/things/hwTvztRly4n-verkefni-3-32-vesm2/editel)
### 3. svör
* i. Maður þarf að nota pwm pinna til að stjórna dc motor vegna þess að hann les skipanir í gegnum pulse width modulation og þess vegna notar maður pinna sem getur sent frá sér slíkt merki.
* ii. Transistor er notaður til að hafa stjórn á öllum straumnum sem kemur frá dc motornum, viðnámið deyfir straum sem flæðir inn í transistorinn og díóðan verndar arduino-inn eða transistorinn þegar rafmagnið er tekið af motornum.
### Myndband og ljósmynd
 ![](https://github.com/d4nni/Verkefni3_VESM2/blob/master/20200323_125939%5B1%5D.jpg)
* [Kóði](https://github.com/d4nni/Verkefni3_VESM2/blob/master/Lesson13_codeDcMotor.ino)
* Verklegi hlutinn virkaði ekki af einhverjum ástæðum, svo það er ekkert myndband, bara ljósmynd

## Verkefni 3.3
### Tinkercad
* [Tinkercad tengill](https://www.tinkercad.com/things/jDlvgwCB3Zl-verkefni-3-33-vesm2/editel)
### Ljósmynd
![](https://github.com/d4nni/Verkefni3_VESM2/blob/master/20200326_175325%5B1%5D.jpg)
* Sama sagan með mótorinn, hann vildi ekki fara í gang og ég reyndi allt sem gat verið að. Ég geri fastlega ráð fyrir því að það sé einhver galli í honum, en ég vona að það reynist ekki rétt.
### 2. svör
* i. Með L293D driver er hægt að keyra 2 mótora á sama tíma og hjálpar hann einmitt til við að keyra dc mótora.
* ii. Helsti munurinn á L293D og L293 er sá að L293D er með innbyggða díóðu og að áframhaldandi straumur í L293 Outputs er 1 Amper á meðan í L293D Outputs er hann 600 mA
* iii. Kóða búturinn er lesinn þannig að enable pin eða pinni 1 H-Bridge startar ferlinu að mótorinn spinnist og er hann þá á þeim hraða sem speed gefur upp. Síðan eru in1 og in2 pinnarnir stilltir eftir hvaða átt mótorinn á að snúast og þeir verða alltaf að vera öfugt stilltir við hvorn annan til að þess að láta hann snúast.
* iv. +V pinnarnir tveir eru þannig hannaðir að pinni 8 sendir rafmagn á mótorana og pinni 16 útvegar rafmagn fyrir chip rökfræðina.
### 3. svör
* i. Brushed Dc motorar væru notaðir í t.d. þráðlausum borum og jafnvel lestum og bílum. Þessir mótorar eru fínir í það vegna þess að þeir geta verið bæði litlir og stórir og eru þeir skilvirkir og léttleiknir.
* ii. Brushless Dc motorar væru notaðir í t.d. drif og viftur vegna þess að þeir eru mjög hljóðlátir og þægilegir, en ekki eins og brushed motorarnir, sem búa þá til meiri hávaða og eru vélrænni en brushless motorar.
* iii. Stepper motorar eru oft notaðir í prentara eða klukkur vegna þess hversu nákvæmir þeir eru í hreyfingu.
* [Kóði](https://github.com/d4nni/Verkefni3_VESM2/blob/master/Lesson15_codeDcMotor.ino)