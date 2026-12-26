---
description: >-
  Elewa ramani ya mafolda ya msingi ya Linux (/, /home, /root, /etc, /var, /bin,
  /tmp) na tofauti yake na mfumo wa Windows.
---

# Somo la 3: Muundo wa Mafolda ya Linux (Linux File System Hierarchy)



### 3.1 Malengo ya Somo (Learning Objectives)

\
Mwishoni mwa somo hili, utakuwa na uelewa wa kitaalamu wa:\
• Kuelewa tofauti ya msingi kati ya mfumo wa kuhifadhi mafaili wa Linux na ule wa Windows (Drive C:\\).\
• Kutambua kazi za mafolda saba (7) muhimu zaidi katika mfumo wa Linux (/, /home, /root, /etc, /var, /bin, na /tmp).\
• Kujua mahali wataalamu wa Cybersecurity wanapokwenda kutafuta nywila (Passwords), kumbukumbu za uhalifu (Logs), na mafaili ya usanidi (Configuration Files).\
<br>

### &#x20;3.2 Tofauti Kuu Kati ya Mafaili ya Windows na Linux

\
Kama umezoea kutumia kompyuta za Windows, umezoea kuona mafaili yakigawanywa katika herufi za viendeshi (Drives) kama vile Local Disk (C:\\), (D:\\), au (E:\\).\
\
Kwenye mfumo wa Linux, hakuna kitu kinachoitwa "Drive C:\\" wala "Drive D:\\". Badala yake, Linux inatumia muundo unaofanana na mti uliogeuzwa juu chini (Inverted Tree Structure). Kila kitu kwenye Linux—iwe faili la maandishi, programu, hard disk, au flash disk—kinaanzia kwenye shina moja kuu linaloitwa Root Directory na kuwakilishwa na alama ya mkwaju mmoja (/).<br>

### &#x20; 3.3 Mafolda 7 Muhimu Zaidi Kwenye Linux (The Big 7 Directories)

\
Kama mpelelezi wa kidijitali na mtaalamu wa Cybersecurity, unapaswa kuyafahamu mafolda haya saba kama unavyofahamu vyumba vya nyumba yako:\
\
1\. / (Root Directory — Shina Kuu la Mfumo)\
Hili ndilo chimbuko la kila kitu kwenye Linux. Mafolda na mafaili yote yanazaliwa chini ya alama hii ya /. Msimamizi mkuu wa mfumo (Root User) pekee ndiye mwenye mamlaka ya kufanya mabadiliko makubwa hapa.\
\
2\. /home (Nyumbani kwa Watumiaji wa Kawaida)\
Hapa ndipo panapohifadhiwa mafaili binafsi ya kila mtumiaji wa kompyuta. Kwa mfano, ikiwa jina lako la mtumiaji ni octahubofficial, folda lako binafsi litakuwa /home/octahubofficial. Ndani yake ndipo unapokuta Desktop, Documents, na Downloads.\
\
3\. /root (Nyumbani kwa Mfalme wa Mfumo — Superuser)\
Tofauti na watumiaji wa kawaida wanaokaa ndani ya /home, mtumiaji mkuu wa mfumo (Root) ana kasri lake maalum linaloitwa /root. Mtumiaji wa kawaida haruhusiwi kuchungulia ndani ya folda hili.\
\
4\. /etc (Ubongo wa Usanidi — Configuration Files)\
Neno "etc" linasimamia badala ya "Et Cetera". Hili ndilo folda lenye mafaili yote ya mipangilio (Settings) ya mfumo na programu. Katika Cybersecurity, hili ni eneo la dhahabu kwa sababu linahifadhi orodha ya watumiaji (/etc/passwd) na mafaili ya ruhusa za usalama.\
\
5\. /var (Taarifa Zinazobadilika na Kumbukumbu — Variable & Logs)\
Hapa ndipo mfumo unahifadhi taarifa zinazobadilika mara kwa mara, hasa kumbukumbu za matukio ya kiusalama (System Logs) ndani ya /var/log. Mdukuzi akiingia kwenye seva, wachunguzi wa Blue Team hukimbilia kwenye /var/log kuona nyayo zake.\
\
6\. /bin (Zana na Amri za Msingi — Essential Binaries)\
Hapa ndipo zinapohifadhiwa programu na amri muhimu zinazotumiwa na watumiaji wote kila siku, kama vile ls, cp, mv, na rm. Bila folda hili, Terminal haiwezi kufanya kazi.\
\
7\. /tmp (Chumba cha Muda — Temporary Files)\
Hili ni folda la kuhifadhi mafaili ya muda mfupi. Kila mtumiaji ana ruhusa ya kuweka mafaili hapa, lakini mfumo ukizimwa na kuwashwa upya (Reboot), mafaili yote yaliyomo ndani ya /tmp hufutwa otomatiki.\
<br>

### &#x20;3.4 Mazoezi ya Vitendo Kwenye Terminal Yako

\
Fungua Terminal yako ya Ubuntu na utumie amri ya kuorodhesha (ls) kuchungulia shina kuu la mfumo wako:\
\
Hatua ya 1: Angalia mafolda yote yaliyopo kwenye shina kuu (/):\
ls /\
\
Hatua ya 2: Angalia orodha ya watumiaji waliopo kwenye mfumo:\
ls /home\
\
Hatua ya 3: Jaribu kuchungulia ndani ya /root (utaona ujumbe wa kuzuiliwa ikiwa wewe ni mtumiaji wa kawaida):\
ls /root



```
cd / && pwd && ls -la
```

<figure><img src=".gitbook/assets/Kielelezo_3_1 (1).png" alt=""><figcaption></figcaption></figure>

Kielelezo 3.1: Muundo wa mafolda makuu kwenye mzizi wa mfumo wa Linux (Root Directory /) kupitia amri ya ls -la.



{% hint style="info" icon="triangle-exclamation" %}
\
\
**Ukikwama Fanya Hivi (Troubleshooting Box):**\
\
• Tatizo la 1: Nimeandika "ls /root" nikapata ujumbe unaosema "Permission denied".\
Suluhisho: Hiyo siyo hitilafu ya mfumo! Ni uthibitisho kuwa ulinzi wa Linux unafanya kazi. Folda la /root linafunguliwa na msimamizi mkuu pekee (tutajifunza jinsi ya kutumia amri ya sudo kulifikia kwenye Moduli ya 4).\
\
• Tatizo la 2: Ninachanganya kati ya alama ya mkwaju (/) na /root.\
Suluhisho: Kumbuka kuwa / pekee ndiyo shina kuu la mfumo mzima, wakati /root ni folda la nyumbani la msimamizi mkuu lililopo ndani ya /.\
<br>
{% endhint %}



### 3.5 Zoezi la Kujipima (Somo la 3)

\
\
Kabla hujaingia Somo la 4, hakikisha unaweza kujibu maswali haya matatu kwa ufasaha:\
1\. Kwenye Linux, ni alama ipi inayowakilisha shina kuu la mfumo mzima (badala ya Drive C:\ ya Windows)?\
2\. Ni folda lipi ambalo wataalamu wa ulinzi (Blue Team) hulichunguza kwanza wanapotaka kuona kumbukumbu za mashambulizi (System Logs)?

3\. Kuna tofauti gani kati ya /home na /root?
