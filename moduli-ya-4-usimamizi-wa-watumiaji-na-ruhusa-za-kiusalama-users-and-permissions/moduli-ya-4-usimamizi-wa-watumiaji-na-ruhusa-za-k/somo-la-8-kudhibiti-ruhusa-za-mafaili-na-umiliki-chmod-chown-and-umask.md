---
description: >-
  Fahamu misingi ya ruhusa za usalama za Linux (rwx), tofauti ya ruhusa kwenye
  mafaili na mafolda, matumizi ya chmod na chown, na mbinu za kugundua mianya ya
  SUID na 777.
---

# Somo la 8: Kudhibiti Ruhusa za Mafaili na Umiliki (chmod, chown & umask)

### 8.1 Malengo ya Somo (Learning Objectives)

Mwishoni mwa somo hili, utakuwa na uelewa wa kitaalamu kuhusu:\
• Jinsi ya kusoma alama za ruhusa za usalama (mfano: -rwxr-xr--) unapoandika amri ya ls -l.\
• Maana ya herufi tatu za ruhusa (r, w, x), namba zake (4, 2, 1), na tofauti yake kati ya Faili na Folda.\
• Jinsi ya kufunga mafaili yako ya siri yasomwe na wewe pekee (chmod 600 au chmod 700) na kuwezesha scripts zijiendeshe (chmod +x).\
• Jinsi ya kubadilisha mmiliki na kundi la faili au folda kwa kutumia amri ya chown, pamoja na dhana ya umask.

### &#x20;8.2 Kwa Nini Ruhusa za Mafaili Ni Moyo wa Usalama wa Linux?

Mfumo wa Linux umejengwa kwa msingi wa kutumiwa na watu wengi kwa wakati mmoja (Multi-User System). Kwa sababu hiyo, kila faili na folda ndani ya Linux lina "walinzi" wanaosimamia nani anaruhusiwa kulisoma, kuliandika, au kuliendesha kama programu.\
\
Katika kazi za Ethical Hacking, mojawapo ya makosa makubwa yanayofanywa na wasimamizi wa seva ni kuacha mafaili ya siri (kama passwords, SSH keys, au database configurations) yakiwa na ruhusa zilizofunguliwa kwa kila mtu (777) — jambo linalompa mdukuzi mlango wa wazi wa kuteka mfumo mzima!

### &#x20; 8.3 Jinsi ya Kusoma Alama za Ruhusa (ls -l)

Unapoandika ls -l kwenye Terminal, unaona mstari unaoanza na herufi 10 kama huu:\
\
-rwxr-xr--\
\
Tuzigawe herufi hizi 10 katika makundi manne rahisi:\
1\. Herufi ya Kwanza (- au d): Inaonyesha aina ya kitu.\
• - = Ni Faili la kawaida (Regular File).\
• d = Ni Folda (Directory).\
2\. Herufi 3 zinazofuata (rwx): Ruhusa za Mmiliki wa Faili (Owner / User - u).\
3\. Herufi 3 za katikati (r-x): Ruhusa za Kundi la Watumiaji (Group - g).\
4\. Herufi 3 za mwisho (r--): Ruhusa za Watu Wengine Wote (Others - o).\
\
Maana ya Herufi za Ruhusa na Namba Zake (Octal Values):\
• r (Read = 4): Kwenye faili, ni ruhusa ya kulisoma; kwenye folda, ni ruhusa ya kuona orodha ya mafaili yaliyomo ndani (ls).\
• w (Write = 2): Kwenye faili, ni ruhusa ya kulihariri au kuliandika; kwenye folda, ni ruhusa ya kuongeza au kufuta mafaili yaliyomo ndani.\
• x (Execute = 1): Kwenye faili, ni ruhusa ya kuliendesha kama programu au script; kwenye folda, ni ruhusa ya kuingia ndani ya folda hilo kwa amri ya cd.\
• - (Hakuna = 0): Ruhusa hiyo imefungwa kabisa.

### &#x20; 8.4 Kubadilisha Ruhusa Kwa Kutumia chmod (Change Mode)<br>

Kuna njia mbili kuu za kutumia amri ya chmod: Njia ya Herufi (Symbolic) na Njia ya Namba (Numeric).\
\
Njia ya 1: Njia ya Herufi (Rahisi Zaidi Kwa Kuwasha Scripts)\
• chmod +x skripti.sh — Huongeza ruhusa ya kuendesha (Execute) faili la programu au script kwa kila mtu.\
• chmod -w siri.txt — Huondoa ruhusa ya kuhariri (Write) ili faili lisibadilishwe kwa bahati mbaya.\
• chmod go-rwx siri.txt — Huondoa ruhusa zote (rwx) kwa kundi (g) na watu wengine (o).\
\
Njia ya 2: Njia ya Namba (Inayopendwa Zaidi na Wataalamu)\
Unajumlisha namba (4 + 2 + 1 = 7) kwa kila kundi (Mmiliki, Kundi, Wengine):\
• 7 (4+2+1) = rwx (Ruhusa zote: Kusoma, Kuandika, Kuendesha).\
• 6 (4+2+0) = rw- (Kusoma na Kuandika tu).\
• 5 (4+0+1) = r-x (Kusoma na Kuendesha tu).\
• 4 (4+0+0) = r-- (Kusoma tu).\
• 0 (0+0+0) = --- (Hakuna ruhusa yoyote — Imefungwa kabisa).\
\
Mchanganuo wa Amri (Anatomy of a Command):\
chmod 750 programu.sh\
• chmod = Amri mama (Change Mode) ya kubadilisha ruhusa za faili.\
• 7 = Ruhusa za Mmiliki (rwx = 4+2+1: Kusoma, kuandika, na kuendesha).\
• 5 = Ruhusa za Kundi (r-x = 4+0+1: Kusoma na kuendesha tu).\
• 0 = Ruhusa za Wengine (--- = 0: Hawana ruhusa yoyote).\
• programu.sh = Jina la faili linalobadilishiwa ruhusa.\
\
Mifano 4 ya Namba Zinazotumika Zaidi Duniani:\
• chmod 600 siri.txt — Mmiliki pekee ndiye anayeweza kusoma na kuandika (rw-------). Wengine wote wamefungiwa nje! (Hutumika kulinda SSH Keys).\
• chmod 700 FoldaLaSiri — Mmiliki pekee ndiye anayeweza kuingia, kusoma, na kuandika (rwx------).\
• chmod 755 programu.sh — Mmiliki ana ruhusa zote (7), lakini wengine wanaweza kusoma na kuendesha tu (5), hawawezi kubadilisha.\
• chmod 777 faili.txt — HATARI! Kila mtu ana ruhusa zote (rwxrwxrwx). Epuka kutumia namba hii kwenye mifumo halisi!

### &#x20; 8.5 Kubadilisha Mmiliki (chown) na Ruhusa za Kuzaliwa (umask)<br>

1\. Amri ya chown (Change Owner):\
Wakati mwingine unapotumia sudo kutengeneza faili, mmiliki wake anakuwa root. Ili kulirudisha kwa mtumiaji wako wa kawaida:\
• sudo chown octahubofficial faili.txt — Hubadilisha mmiliki wa faili kuwa octahubofficial.\
• sudo chown -R octahubofficial:octahubofficial FoldaZima — Hubadilisha mmiliki na kundi la folda zima pamoja na mafaili yote yaliyomo ndani (-R = Recursive).\
\
2\. Dhana ya umask (User File-Creation Mask):\
Je, umewahi kujiuliza kwa nini unapotengeneza faili jipya linakuwa na ruhusa za 644 (-rw-r--r--) na folda jipya linakuwa 755 (drwxr-xr-x)? Hii inasimamiwa na mpangilio wa mfumo uitwao umask (mara nyingi huwa 0022), ambao hukata ruhusa za uandishi (w) kwa kundi na wageni ili kulinda mafaili yako mapya tangu sekunde yanapozaliwa.<br>

{% hint style="info" %}
\
\
**Kidokezo cha Ethical Hacking (SUID & World-Writable Files):**

Katika ukaguzi wa usalama (Penetration Testing), wataalamu hutumia amri ya find kutafuta mafaili yaliyoachwa wazi (777) au yenye ruhusa maalum ya SUID (ambayo humruhusu mtumiaji wa kawaida kuendesha programu kwa mamlaka ya root) ili kujipandisha cheo (Privilege Escalation). Kwa mfano, wataalamu hutumia amri hii kuchunguza mfumo:\
find / -perm -4000 2>/dev/null\
Kuelewa chmod na chown ni hatua ya kwanza ya kuziba mianya hiyo!
{% endhint %}

### &#x20; 8.6 Mazoezi ya Vitendo Kwenye Terminal Yako<br>

Fungua Terminal yako ya Ubuntu na ufanye hatua hizi nne kwa mpangilio:\
\
Hatua ya 1: Tengeneza faili la siri ndani ya folda lako la majaribio:\
cd \~/Mazoezi\_Yangu\
echo "Nywila ya Seva: #TzCyber2026!" > siri\_kuu.txt\
\
Hatua ya 2: Angalia ruhusa zake za awali:\
ls -l siri\_kuu.txt\
\
Hatua ya 3: Lifunge faili hilo ili usome wewe pekee (600):\
chmod 600 siri\_kuu.txt\
ls -l siri\_kuu.txt\
(Utaona alama imebadilika kuwa -rw-------!)\
\
Hatua ya 4: Tengeneza script ndogo na uipe ruhusa ya kujiendesha (+x):\
echo 'echo "Mfumo wa Root Access Uko Salama!"' > salamu.sh\
chmod +x salamu.sh\
./salamu.sh



Mfano wa matokeo ya ruhusa kali (600 na 755) kwenye mafaili ya majaribio (siri.txt na skripti.sh):

```
touch siri.txt skripti.sh && chmod 600 siri.txt && chmod 755 skripti.sh && ls -la siri.txt skripti.sh
```

<figure><img src=".gitbook/assets/Kielelezo_8_1.png" alt=""><figcaption></figcaption></figure>

Kielelezo 8.1: Tofauti ya ruhusa za kiusalama kati ya faili la siri (-rw------- / 600) na faili la skripti (-rwxr-xr-x / 755) kupitia amri ya chmod.

{% hint style="info" icon="triangle-exclamation" %}
\
\
**Ukikwama Fanya Hivi (Troubleshooting Box):**\
\
• Tatizo la 1: Nimejaribu kuendesha script yangu kwa kuandika ./salamu.sh nikaambiwa: bash: ./salamu.sh: Permission denied!\
Suluhisho: Faili hilo bado halijapewa ruhusa ya kujiendesha (Execute). Liwezeshe kwanza kwa kuandika:\
chmod +x salamu.sh\
Kisha uliendeshe tena kwa ./salamu.sh.\
\
• Tatizo la 2: Nimejaribu kubadilisha ruhusa za faili la mfumo nikaambiwa "Operation not permitted".\
Suluhisho: Wewe si mmiliki wa faili hilo. Tanguliza sudo mbele ya amri yako (mfano: sudo chmod 644 /etc/faili).<br>
{% endhint %}

### &#x20; 8.7 Zoezi la Kujipima (Somo la 8 — Mtihani wa Moduli ya 4)<br>

Kabla hujaingia Moduli ya 5, hakikisha unaweza kujibu maswali haya matatu:\
1\. Ukiona ruhusa zimeandikwa -rwxr-x---, ni nani mwenye ruhusa ya kuandika/kuhariri (w) faili hilo?\
2\. Herufi x ina maana gani tofauti kati ya Faili la kawaida na Folda (Directory)?\
3\. Kwa nini ni hatari kuweka ruhusa ya chmod 777 kwenye mafaili ya tovuti au seva?

