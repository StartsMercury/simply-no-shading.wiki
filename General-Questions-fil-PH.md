# Mga Tanong

Kahit hindi ito isang pahinang FAQ, isa pa rin itong pahina ng sagot sa katanungan.

## Ukol sa Pagganap (o _Performance_)

Hindi layunin ng Simply No Shading na mapahusay ang pagganap o _performance_. Gayumpanan may pagsasaalang ang pagganap sa pagpapatupad ng mga tampok o _features_. Malaya ka namang maglaganap ng sariling mong pagsisiyasat ng pagganap, marahil makahanap pa ng mga isyu sa pagganap na dulot ng _mod_ na ito, kung gayon huwag mag-atubiling [magbukas ng isyu].

[magbukas ng isyu]: https://github.com/StartsMercury/simply-no-shading/issues/new/choose

Narito ang ilang aghimuing kabatiran o _technical information_: 
 - Para sa mga tigiling bloke, isang pagsusuri ang tatakbo sa bawat patgilid o _quadlitateral_ o _quad_ sa pagtayo ng _mesh_ ng tipak (client-side chunk loading). 
 - Para sa mga ulap, isang katulad na pagsusuri ang tatakbo sa bawat indibidwal na mukha ng ulap sa muling pagtatayo ng ulap. Kadalasang mangyayari ang muling pagtatayo sa paglisan ng luma at pag-abot ng mga bagong ulap sa lapit ng pananaw. 
 - Para sa mga nilalang o entidad: 
    - Bago ang `1.21.6`, sinipi ang mga piling panloob na _core shaders_ upang pangasiwaan ang animasyon ng paggamit ng Agimat ng Walang Kamatayan at ng anumang kagamitang may nasabing animasyon dahil sa _item components_. Ginagamit nila ang katulad na pagbabago ng _core shaders_ na binanggit sa ibaba, maliban na wala ng pagsusuri, tinanggal ang dating pagtawag sa pagtatabing. 
    - Para sa `1.17`, o kung kaylan idinagdag ang _core shaders_, at mas bago, ipapatakbo ang mga pagsusuri sa tuwing pagkakarga ng mapagkukunan, partikular sa tuwing pangunang pagproseso ng _shader_. Bukod pa rito, may idinaragdag na pagsusuri sa mga piling _core shader_ upang angkop na malaktawan ang orihinal na pagtatabing ng mga nilalang. 
   - Bago ang `1.17`, karaniwang patuloy na pinapalit-palit sa pagiging bukas o patay ang pagtutuos ng pagtatabing sa buong _rendering code_. Baka maaari itong tumawag sa mga pinagbabatayan na lumang kabisa ng OpenGL. Ilang pagsusuri ang idinagdag upang malaktawan ang pagpapalit-palit sa ilang piling bahagi upang tularan ang tampok na pagtatabing ng mga nilalang sa `1.17+`.

## Mga Taguyod na Bersiyon ng Minecraft at Mga Mod Loader

> [!NOTE]
> Kasalukuyang isinaalang-alang ang Mga Taguyod na Bersiyon. Maaaring ito ang magiging pag-aasikaso:
> * bersiyong `7.x` ay mamamalagi para sa parehong mga bersiyon ng Minecraft, maaaring isaalanganin ang mas matatatanda pa.
> * bersiyong `8.x` at sumusunod nito ay malamang na mamamalagi lamang sa pinakabagong bersiyon ng Minecraft.

Dapat payak ang Simply No Shading upang mahulma sa maraming bersiyon ng Minecraft, maluma man o mabago. Bagama't kakaunti lang ang panahon sa pagtataguyod.

Sumusunod ang mga bersiyong makatatanggap ng mga pinakabagong pagbabago sa Simply No Shading: 

1. Pinakabagong pangunahing paglathala (hal. `1.21`, `1.21.1`, ...) 
2. Nakaraang pangunahing paglathala (hal. `1.20.6`, `1.19.4`, `1.18.2`) 
3. Mga birong pagbabago (hal. `24w14potato`)

> [!NOTE]
> Sa pagdating ng _content drops_, maaaring mangailangan ng muling pagsasaalang-alang ang hanay ng mga taguyod na mga bersiyon. Maaaring ganito ang magiging hitsura nito:
> 1. Pinakabagong pangunahing paglathala o _content drop_ at mga kaukulang daliang pagsasaayos (hal. `1.21.6`, `1.21.7`, `1.21.8`)
> 2. Mga nakaraang pangunahing paglathala at _content drop_  (hal. `1.17.1`, `1.19.4`, `1.20.6`, `1.21.1`, `1.21.2`, `1.21.4`, `1.21.5`)
> 4. Mga piniling bersiyon (hal. `1.20.1`)
> 3. Mga birong pagbabago (hal. `24w14potato`)

Sumusunod ang mga bersiyon na maaaring makatanggap ng isang lathala: 

1. Mga pinakabagong _snapshot_
2. Lubos na hiniling na mga lumang bersiyon

Isinaalang-alang na ang pagtaguyod sa iba pang mga _mod loader_ ngunit wala pang mga pangako.

## Karagdagang Pagtaguyod sa Ibang Mga Mod

Iniiwasan ng Simply No Shading na masira o makisira sa ibang mga _mod_. Matutuklasan lamang ang mga hindi pagkakatugma sa pagtagpo nito kaya huwag mag-atubiling [magbukas ng isyu]. Mabuti kung may dokumentasyon o wastong kaaalaman. Maaaring isaalang-alang ang mga _closed-sourced_ na _mod_ ngunit malamang na ito ang pinakamababang pag-uuna.

Gayundin, HINDI isasaalang-alang ang pagiging tugma sa OptiFine sa pamamagitan ng OptiFabric, sa ngayon