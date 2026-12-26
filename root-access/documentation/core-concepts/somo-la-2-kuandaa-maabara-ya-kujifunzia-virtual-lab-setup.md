---
description: >-
  Jifunze umuhimu wa Virtual Lab na hatua za kusakinisha Ubuntu 24.04 LTS (XFCE)
  kwenye Android (Termux/Andronix) au kompyuta (VirtualBox).
---

# Somo la 2: Kuandaa Maabara ya Kujifunzia (Virtual Lab Setup)



### 2.1 Malengo ya Somo (Learning Objectives)

\
Mwishoni mwa somo hili, utakuwa na uelewa na uwezo wa kitaalamu wa:\
• Kuelewa kwa nini wataalamu wa usalama hawafanyi majaribio ya Ethical Hacking kwenye mifumo halisi ya watu au taasisi (Production Systems).\
• Kuandaa "Maabara Yako Salama" (Virtual Lab) ya Linux kwenye simu janja ya Android (kupitia Termux na Ubuntu Desktop) au kwenye kompyuta (kupitia VirtualBox).\
• Kudhibiti na kuzuia hitilafu za kiufundi zinazotokea mara kwa mara, kama vile kuzima kwa programu ghafla (Phantom Process Killer) kwenye mfumo wa Android.

### &#x20;  2.2 Kwa Nini Tunahitaji Maabara Salama (Virtual Lab Environment)?

\
Katika ulimwengu wa Cybersecurity, huwezi kujifunza kuendesha gari katikati ya barabara kuu yenye msongamano wa magari—lazima uanze kwenye uwanja maalum wa mazoezi.\
\
Maabara ya kujifunzia (Virtual Lab) ni mazingira ya kompyuta yaliyotengwa mahsusi kwa ajili ya mafunzo na majaribio ya kiusalama. Faida yake kuu ni kwamba ukikosea kuandika amri (Command) au ukiharibu mfumo ndani ya maabara hii, simu yako au kompyuta yako kuu haipati madhara yoyote, na unaweza kuirejesha katika hali yake ya awali (Reset) ndani ya dakika chache.<br>

### &#x20; 2.3 Njia ya 1: Kuweka Ubuntu Desktop Kwenye Simu ya Android



\
Kwa wanafunzi wanaotumia simu ya Android (yenye angalau RAM 4GB na nafasi ya kuhifadhi ya 4GB iliyobaki), unaweza kuendesha mfumo kamili wa kompyuta ya Ubuntu Linux bila kuhatarisha usalama wa simu yako (bila kufanya Root):\
\
Hatua ya 1: Pakua Programu Tatu Muhimu\
1\. Termux: Pakua kutoka tovuti rasmi ya F-Droid (f-droid.org) au ukurasa rasmi wa GitHub wa Termux.\
(Tahadhari Muhimu: Usipakue Termux kutoka Google Play Store. Toleo lililopo huko lilishapitwa na wakati na litashindwa kupakua au kusakinisha vifurushi vipya vya Linux).\
2\. Andronix: Pakua na usakinishe kutoka Google Play Store.\
3\. RVNC Viewer (RealVNC): Pakua kutoka Google Play Store (au tumia kipengele kipya cha "Open the desktop" kilichopo ndani ya Andronix).\
\
Hatua ya 2: Zuia Simu Isizime Termux (Battery Optimization)\
Kwenye matoleo mapya ya Android (Android 12 na kuendelea), mfumo wa simu hufunga programu zinazotumia nguvu kubwa nyuma ya pazia (Background Processes). Ili kuzuia hili:\
• Fungua Settings ya simu yako > Battery > App Battery Management > Tafuta Termux > Chagua Unrestricted (au Don't optimize / Allow background activity).\
\
Hatua ya 3: Pakua na Sakinisha Ubuntu 24.04 LTS (XFCE)\
1\. Fungua programu ya Andronix > Gusa "Linux distros" > Chagua "Ubuntu" > Chagua toleo la "Ubuntu 24.04 LTS".\
2\. Chagua "Desktop Environment" > Chagua "XFCE" (hii ni kioo chepesi cha picha kinachohitaji takriban 1.6 GB za intaneti).\
3\. Bonyeza kitufe cha "Copy" ili kunakili amri (Command) ya usakinishaji iliyotengenezwa.\
4\. Fungua Termux, gusa skrini na ubonyeze "Paste", kisha bonyeza Enter kwenye kibodi.\
5\. Vuta pazia la arifa (Notification bar) juu ya simu na ubonyeze "Acquire wakelock" kwenye arifa ya Termux ili mfumo usikate muunganisho wakati wa upakuaji.\
\
Hatua ya 4: Kuwasha Kioo cha Kompyuta (VNC Server)\
1\. Upakuaji ukikamilika, mfumo utakuomba uweke nenosiri (Password) la tarakimu 6 (mfano: 123456). (Kumbuka: Herufi au namba hazitaonekana unapoandika—hii ni hatua ya kiusalama ya Linux). Bonyeza Enter kisha urudie tena ili kuthibitisha (Verify).\
2\. Mfumo ukikuuliza "Would you like to enter a view-only password (y/n)?", andika n kisha bonyeza Enter.\
3\. Mwishoni utaona anwani ya seva ya kioo: localhost:1.\
4\. Fungua programu ya RVNC Viewer, gusa alama ya (+), weka Address: localhost:1, Name: Ubuntu, bonyeza Connect, na uingize Password yako. Sasa uko ndani ya kompyuta kamili ya Ubuntu!<br>

### &#x20; 2.4 Njia ya 2: Kuweka Linux Kwenye Kompyuta (Windows / macOS)

\
Kwa wanafunzi wanaotumia kompyuta mpakato (Laptop) au kompyuta ya mezani (Desktop) yenye angalau RAM 8GB:\
1\. Pakua na usakinishe programu ya bure ya Oracle VirtualBox (virtualbox.org).\
2\. Pakua faili la mfumo (ISO Image) la Ubuntu Desktop (ubuntu.com) au Kali Linux (kali.org).\
3\. Fungua VirtualBox, bonyeza "New", tengeneza kompyuta ya kufikirika (Virtual Machine) yenye angalau 2GB hadi 4GB za RAM na 25GB za hifadhi (Storage), pachika faili la ISO, kisha uwashe (Start) na ufuate hatua za usakinishaji (Installation).

{% hint style="info" icon="triangle-exclamation" %}
\
\
**Ukikwama Fanya Hivi (Troubleshooting Box):**\
\
• Tatizo la 1: Termux inatoa ujumbe wa "Unable to locate package" au inashindwa kupakua faili.\
Suluhisho: Hakikisha ulipakua Termux kutoka F-Droid (siyo Google Play Store), na uanze kwa kusasisha orodha ya vifurushi vya mfumo kwa kuandika: pkg update && pkg upgrade -y\
\
• Tatizo la 2: Kioo cha Ubuntu kwenye RVNC Viewer kinakata ghafla baada ya dakika chache (Error: Process completed - signal 9).\
Suluhisho: Hii husababishwa na mfumo wa ulinzi wa Android unaoitwa "Phantom Process Killer". Hakikisha umeweka Termux kwenye "Unrestricted" kwenye mipangilio ya betri, na usifunge programu ya Termux inapofanya kazi nyuma ya pazia.\
\
• Tatizo la 3: Nimefunga Termux na nikirudi kioo cha RVNC hakifunguki.\
Suluhisho: Ukifunga Termux kabisa, unapaswa kuwasha Ubuntu tena kwa kuandika ./start-ubuntu24.sh kisha uwashe seva ya kioo kwa kuandika vncserver-start.<br>
{% endhint %}



### &#x20;2.5 Zoezi la Kujipima (Somo la 2)

\
Kabla hujaingia Moduli ya 2, hakikisha umekamilisha hatua hizi mbili za vitendo:\
1\. Umefanikiwa kufungua Terminal ya Ubuntu (iwe kwenye simu yako au kwenye kompyuta).\
2\. Umejaribu kuandika amri ifuatayo ndani ya Terminal na kubonyeza Enter ili kuthibitisha jina la mtumiaji wako (Username):



```
whoami && neofetch
```

<figure><img src="../.gitbook/assets/Kielelezo_2_1.png" alt=""><figcaption></figcaption></figure>

Kielelezo 2.1: Mazingira ya Ubuntu 24.04.5 LTS na taarifa za mfumo kupitia amri ya neofetch.

