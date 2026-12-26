---
description: >-
  Fahamu jinsi Package Manager (apt) inavyofanya kazi kwenye Ubuntu na Kali
  Linux, tofauti kati ya update na upgrade, na jinsi ya kuweka Maktaba Mama za
  Ethical Hacking.
---

# Somo la 9: Kusakinisha Programu Bila Makosa (Package Management)

### 9.1 Malengo ya Somo (Learning Objectives)

Mwishoni mwa somo hili, utakuwa na uwezo wa:\
• Kuelewa jinsi mfumo wa Package Manager (apt) unavyofanya kazi kwenye Ubuntu na Kali Linux (na tofauti yake na pkg ya Termux).\
• Kutofautisha kwa usahihi kati ya amri ya sudo apt update na sudo apt upgrade.\
• Kusakinisha, kutafuta, na kuondoa programu kwa usalama (apt install, apt search, apt remove, apt purge, na apt autoremove).\
• Kuweka Maktaba Mama (Master Dependencies) zinazozuia makosa wakati wa kuweka zana za Ethical Hacking kutoka GitHub.

### &#x20;9.2 Package Manager (apt) ni Nini?

Kwenye simu ya Android unaenda Google Play Store kupakua programu. Kwenye Ubuntu, Debian, na Kali Linux, duka letu kuu linaitwa APT (Advanced Package Tool), na linaendeshwa moja kwa moja kupitia Terminal!\
\
Badala ya kutafuta mafaili ya .exe mtandaoni kama ilivyo kwenye Windows (jambo linaloleta hatari ya kupakua virusi), apt inapakua programu moja kwa moja kutoka kwenye maghala rasmi na salama ya Linux (Repositories) yaliyothibitishwa kwa sahihi za kidijitali (GPG Keys).\
\
(Kumbuka: Kwenye Termux ya kawaida ya Android tunatumia pkg, lakini ndani ya Ubuntu au Kali Linux tunatumia sudo apt).

### &#x20; 9.3 Tofauti ya update na upgrade (Kosa Analofanya Kila Mwanafunzi)

Wanafunzi wengi wapya huchanganya amri hizi mbili. Tofauti yake ni rahisi sana:\
\
• sudo apt update (Kusasisha Orodha ya Bei/Bidhaa):\
Amri hii HAIPAKUI programu mpya. Inaenda kwenye seva za Linux kuuliza: "Je, kuna matoleo mapya ya programu zilizotoka leo?" na kusasisha orodha (Package Index) ya mfumo wako. Lazima uianze hii kila wakati!\
\
• sudo apt upgrade (Kupakua na Kusakinisha Maboresho):\
Baada ya update kujua ni programu zipi zina matoleo mapya, amri hii ndiyo inayopakua na kusasisha programu zako zote kwenda kwenye matoleo mapya.\
\
Amri ya Kijanja ya Kuziunganisha Pamoja:\
Wataalamu huunganisha amri zote mbili kwa alama ya && (inayomaanisha: "ikimaliza ya kwanza bila kosa, endesha ya pili") na kuongeza -y (ili ikubali "Yes" moja kwa moja bila kuuliza maswali):\
\
sudo apt update && sudo apt upgrade -y

### &#x20; 9.4 Amri 5 Kuu za Kusimamia Programu (APT Commands)

\
1\. apt search \[jina] (Kutafuta Programu Dukani):\
• apt search nmap — Hutafuta programu zinazohusiana na nmap.\
\
2\. sudo apt install \[jina] -y (Kusakinisha Programu):\
• sudo apt install curl -y — Husakinisha programu ya curl.\
• sudo apt install git python3 -y — Husakinisha programu nyingi kwa mkupuo mmoja!\
\
Mchanganuo wa Amri (Anatomy of a Command):\
sudo apt install nmap -y\
• sudo = Omba mamlaka ya mkuu wa mfumo (root).\
• apt = Programu mama ya kusimamia vifurushi (Advanced Package Tool).\
• install = Kitendo cha kusakinisha programu mpya.\
• nmap = Jina la programu unayoisakinisha.\
• -y = Kirai cha ziada (Flag) kinachomaanisha "Yes" (kubali uthibitisho wote moja kwa moja).\
\
3\. sudo apt remove na sudo apt purge (Kuondoa Programu):\
• sudo apt remove nmap — Huondoa programu ya nmap (lakini huacha mafaili yake ya mipangilio).\
• sudo apt purge nmap — Huondoa programu KABISA pamoja na mafaili yake yote ya mipangilio (Configuration files).\
\
4\. sudo apt autoremove -y (Kusafisha Uchafu Uliobaki):\
• Huondoa maktaba (dependencies) za zamani ambazo hazihitajiki tena baada ya kufuta programu, na kurudisha nafasi (Storage) ya kompyuta au simu yako.

### &#x20; 9.5 Maktaba Mama za Ethical Hacking (Master Setup Command)

Sababu kuu ya zana nyingi za Ethical Hacking (hasa zile zinazopakuliwa kutoka GitHub) kukataa kufanya kazi ni kukosa lugha za kuziendeshea kama Python, Git, au Curl.\
\
Weka kifurushi hiki mama mara moja tu kwenye mfumo wako, na asilimia 90 ya zana zote utakazopakua baadaye zitafanya kazi bila tatizo:\
\
sudo apt update && sudo apt install git python3 python3-pip curl wget net-tools unzip -y\
<br>

{% hint style="info" %}
\
**Kidokezo cha Ethical Hacking (Supply Chain Security):**

Katika Cybersecurity, mashambulizi ya kisasa yanayojulikana kama Supply Chain Attacks hutokea pale mdukuzi anapoweka programu feki kwenye maghala yasiyo rasmi. Daima hakikisha unasakinisha programu kutoka kwenye maghala rasmi ya apt au GitHub repositories zinazoaminika.
{% endhint %}

### &#x20; 9.6 Mazoezi ya Vitendo Kwenye Terminal Yako

Fungua Terminal yako ya Ubuntu na ufanye hatua hizi tatu:\
\
Hatua ya 1: Sasisha orodha ya mfumo wako:\
sudo apt update\
\
Hatua ya 2: Weka Maktaba Mama za mafunzo yetu:\
sudo apt install git python3 curl wget net-tools -y\
\
Hatua ya 3: Hakikisha kama python3 na git zimekaa sawa kwa kuangalia matoleo yake (--version):\
python3 --version\
git --version

```
python3 --version && git --version
```

<figure><img src=".gitbook/assets/Kielelezo_9_1.png" alt=""><figcaption></figcaption></figure>

Kielelezo 9.1: Uhakiki wa matoleo ya Python 3 na Git baada ya usakinishaji wa maktaba mama kukamilika.



{% hint style="info" icon="triangle-exclamation" %}
\
\
**Ukikwama Fanya Hivi (Troubleshooting Box):**\
\
• Tatizo la 1: Nimeandika sudo apt install ... nikaambiwa: E: Unable to locate package \[jina\_la\_programu]!\
Suluhisho:\
1\. Umekosea herufi ya jina la programu, AU\
2\. Hujafanya sudo apt update kwanza! Endesha sudo apt update kisha jaribu kusakinisha tena.\
\
• Tatizo la 2: Nimepata ujumbe unaosema: E: Could not get lock /var/lib/dpkg/lock-frontend!\
Suluhisho: Hii hutokea ikiwa kuna programu nyingine (au dirisha lingine la Terminal) linasakinisha kitu kwa wakati huohuo, au ulikatisha usakinishaji ghafla. Subiri dakika 1 imalize, au kama imeganda kabisa, rekebisha kwa kuandika:\
sudo dpkg --configure -a<br>
{% endhint %}

### &#x20; 9.7 Zoezi la Kujipima (Somo la 9)

Kabla hujaingia Somo la 10, hakikisha unaweza kujibu maswali haya:\
1\. Kuna tofauti gani kati ya sudo apt update na sudo apt upgrade?\
2\. Alama ya -y mwishoni mwa amri ya sudo apt install git -y inafanya kazi gani?\
3\. Kwa nini ni muhimu kusakinisha git, python3, na curl kabla hujaanza kupakua zana za Ethical Hacking kutoka GitHub?

