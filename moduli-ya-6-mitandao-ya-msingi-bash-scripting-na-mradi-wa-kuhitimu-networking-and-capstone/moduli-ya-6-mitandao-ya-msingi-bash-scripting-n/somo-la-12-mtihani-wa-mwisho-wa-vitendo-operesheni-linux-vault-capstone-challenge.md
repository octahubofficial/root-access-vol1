---
description: >-
  Unganisha ujuzi wote kuanzia Somo la 1 hadi la 11 katika mradi wa vitendo wa
  kujenga ngome ya usalama (Linux Vault), kuandika Bash Script ya ukaguzi, na
  kuhitimu rasmi Vol. 1.
---

# Somo la 12: Mtihani wa Mwisho wa Vitendo — Operesheni "Linux Vault" (Capstone Challenge)

### 12.1 Malengo ya Somo (Learning Objectives)

Hongera kwa kufika hatua hii ya mwisho ya ROOT ACCESS: Vol. 1!\
\
Huu si mtihani wa nadharia ya kukariri — hii ni Operesheni ya Vitendo (Hands-On Capstone Lab) inayopima uwezo wako wa kuunganisha ujuzi wote uliojifunza kuanzia Somo la 1 hadi Somo la 11 bila kutumia mouse. Ukikamilisha operesheni hii, utakuwa umetoka rasmi kwenye kundi la watu wanaoogopa Terminal na kuingia kwenye ngazi ya wataalamu wanaomudu msingi wa Linux.

### &#x20; 12.2 Maelezo ya Operesheni: "LINUX VAULT" (Kujenga Ngome Yako ya Siri)

Fikiria umeajiriwa kama Mtaalamu Msaidizi wa Usalama (Junior Security Analyst) na umepewa jukumu la kujenga chumba cha siri ("Vault") ndani ya seva ya Linux, kuhifadhi taarifa za uchunguzi wa mtandao, kufunga chumba hicho kwa ruhusa kali za kiusalama (System Hardening), na kutengeneza programu ndogo ya ukaguzi wa mfumo (Bash Automation Script).\
\
Tekeleza Hatua 7 zifuatazo kwenye Terminal yako kwa mpangilio:\
\
• Hatua ya 1 (Kujenga Ngome):\
Nenda nyumbani kwako (\~) na utengeneze folda jipya litakalokuwa ngome yako ya siri liitwalo RootAccess\_Vault.\
\
• Hatua ya 2 (Kukusanya Taarifa za Mfumo na Mtandao):\
Ingia ndani ya RootAccess\_Vault, kisha tumia amri za Linux kukusanya taarifa hizi nne na kuzihifadhi moja kwa moja ndani ya faili liitwalo ripoti\_ya\_usalama.txt (hakikisha hufuti mstari uliotangulia!):\
1\. Jina la mtumiaji wako (whoami).\
2\. Taarifa za Kernel (uname -a).\
3\. Anwani yako ya mtandao ya nje (curl -s ifconfig.me).\
4\. Matokeo ya pakiti 2 za ping kwenda google.com.\
\
• Hatua ya 3 (Kuhifadhi Ujumbe wa Siri):\
Tumia mhariri wa nano kutengeneza faili la siri liitwalo nywila\_kuu.txt, na uandike ndani yake:\
MSIMBO WA SIRI WA OPERESHENI: #TzCyberDefender2026\
Kisha hifadhi (Ctrl + O, kisha Enter) na utoke (Ctrl + X).\
\
• Hatua ya 4 (Kufunga Ngome Kwa Ruhusa Kali — System Hardening):\
1\. Funga faili la nywila\_kuu.txt ili wewe pekee (Mmiliki) uweze kulisoma na kuliandika, na watu wengine wote wafungiwe nje kabisa (Ruhusa ya 600).\
2\. Funga folda zima la RootAccess\_Vault ili wewe pekee uweze kuingia ndani yake (Ruhusa ya 700).\
\
• Hatua ya 5 (Kuunda Skripti ya Ukaguzi — Bash Automation):\
Ndani ya RootAccess\_Vault, tengeneza faili la programu liitwalo kagua\_mfumo.sh ambalo likiendeshwa litaonyesha:\
1\. Ujumbe: "=== UKAGUZI WA USALAMA UMEANZA ==="\
2\. Matumizi ya RAM (free -h)\
3\. Milango ya mtandao iliyo wazi (ss -tuln)\
Kisha lipe faili hilo ruhusa ya kujiendesha (chmod +x) na uliendeshe (./kagua\_mfumo.sh).<br>

{% hint style="info" %}
\
(**Kidokezo cha Kiufundi:** Mstari wa kwanza wa Bash Script huanza na #!/bin/bash — alama hii inaitwa Shebang, na inauambia mfumo wa Linux utumie programu ya Bash kutafsiri amri zote zilizomo ndani ya faili hilo).
{% endhint %}



• Hatua ya 6 (Uthibitisho wa Kazi — Verification):

Andika ls -la \~/RootAccess\_Vault ili kuonyesha mafaili yote matatu yakiwa na alama sahihi za ruhusa (-rw------- na -rwx------).

• Hatua ya 7 (Kuthibitisha Kuhitimu Kwako):\
Piga picha ya skrini (Screenshot) ikionyesha matokeo ya Hatua ya 6 na utume kwenye jumuiya yetu ya wanafunzi ya Root Access Academy (Telegram) ili uhakikiwe na kupata muongozo wa kuingia Vol. 2!

### &#x20; 12.3 Majibu ya Operesheni (Jipime Baada ya Kujaribu Mwenyewe!)

{% hint style="info" icon="triangle-exclamation" %}
**Tahadhari:** Usiangalie majibu haya kabla hujajaribu Hatua ya 1 hadi ya 6 mwenyewe kwenye Terminal yako!\
\
(Hatua ya 1: Kujenga Ngome)\
cd \~ && mkdir RootAccess\_Vault\
\
(Hatua ya 2: Kukusanya Taarifa za Mfumo na Mtandao)\
cd RootAccess\_Vault\
whoami > ripoti\_ya\_usalama.txt\
uname -a >> ripoti\_ya\_usalama.txt\
curl -s ifconfig.me >> ripoti\_ya\_usalama.txt\
ping -c 2 google.com >> ripoti\_ya\_usalama.txt\
\
(Hatua ya 3: Kuhifadhi Ujumbe wa Siri)\
nano nywila\_kuu.txt\
(Andika ujumbe wa siri, kisha bonyeza Ctrl + O, Enter, na Ctrl + X)\
\
(Hatua ya 4: Kufunga Ngome Kwa Ruhusa Kali)\
chmod 600 nywila\_kuu.txt\
chmod 700 \~/RootAccess\_Vault\
\
(Hatua ya 5: Kuunda na Kuendesha Skripti ya Ukaguzi)\
cat << 'EOF' > kagua\_mfumo.sh\
\#!/bin/bash\
echo "=== UKAGUZI WA USALAMA UMEANZA ==="\
free -h\
ss -tuln\
EOF\
chmod +x kagua\_mfumo.sh\
./kagua\_mfumo.sh\
\
(Hatua ya 6: Uthibitisho wa Kazi)\
ls -la \~/RootAccess\_Vault<br>
{% endhint %}

```
chmod +x kagua_mfumo.sh && ./kagua_mfumo.sh && ls -la ~/RootAccess_Vault
```

<figure><img src=".gitbook/assets/Kielelezo_12_1.png" alt=""><figcaption></figcaption></figure>

Kielelezo 12.1: Uthibitisho wa mwisho wa Operesheni "Linux Vault" ikionyesha matokeo ya skripti ya ukaguzi (./kagua\_mfumo.sh) na ruhusa za kiusalama za mafaili (-rw------- na -rwx------).

### &#x20;12.4 Ukurasa wa Kuhitimu na Hatua Inayofuata (Graduation & Next Steps)

{% hint style="info" icon="square-check" %}
**HONGERA SANA! UMEKAMILISHA RASMI ROOT ACCESS: VOL. 1!**\
\
Kwa kukamilisha masomo yote 12 na Operesheni ya "Linux Vault", sasa una uwezo wa kuendesha mfumo wowote wa Linux duniani kupitia Terminal, kusimamia watumiaji na ruhusa za kiusalama, kusakinisha zana bila makosa, na kufanya uchunguzi wa awali wa mtandao.\
\
Huu ni msingi mkuu wa taaluma ya Cybersecurity. Sasa uko tayari kwa hatua inayofuata ya safari yako:\
\
Kinachofuata Kwenye Vol. 2:\
ROOT ACCESS: THE CYBERSECURITY PLAYBOOK — Vol. 2\
Networking & Reconnaissance (Upelelezi wa Mtandao, Nmap, na Wireshark)\
\
Katika Vol. 2, tutajifunza:\
• Jinsi ya kuchunguza mitandao na kompyuta zilizo mbali kwa kutumia zana kubwa ya Nmap.\
• Jinsi ya kunasa na kuchambua mawasiliano ya mtandao (Packet Sniffing) kwa kutumia Wireshark na Tcpdump.\
• Jinsi ya kutambua huduma zenye udhaifu (Vulnerable Services) kabla wadukuzi hawajazitumia.\
\
Kujiunga na Jumuiya ya Root Access Academy (OctaHub Docs):\
Tembelea ukurasa wetu rasmi kupitia link kwenye Bio ya TikTok (@octahubofficial) au jiunge na kundi letu la Telegram kwa msaada wa moja kwa moja na mijadala ya kiufundi.\
\
Asante kwa kujifunza nasi. Endelea kujilinda, endelea kujifunza!

<br>
{% endhint %}



— Octavian Isack Shabani\
Mwanzilishi, Root Access Academy (OctaHub Docs)
