---
description: >-
  Jifunze kukagua rasilimali za mfumo (uname, free, df, neofetch), kufuatilia
  programu zinazoendeshwa nyuma ya pazia (ps aux, top, htop), na kusimamisha
  michakato hasidi (kill).
---

# Somo la 10: Kuchunguza Mfumo na Michakato (System & Process Monitoring)

### 10.1 Malengo ya Somo (Learning Objectives)

\
Mwishoni mwa somo hili, utakuwa na uwezo wa:\
• Kukagua taarifa za msingi na rasilimali za kompyuta au seva unayochunguza (uname -a, lscpu, free -h, df -h, uptime, na neofetch).\
• Kuona programu zote zinazoendelea kufanya kazi nyuma ya pazia (Processes) kwa kutumia ps aux, top, na htop.\
• Kusimamisha au kuua programu iliyoganda au programu hasidi inayotilia shaka kwa kutumia amri ya kill na killall.

### &#x20; 10.2 Kwa Nini Mtaalamu wa Cybersecurity Huchunguza Michakato (Processes)?

\
Unapoingia kwenye seva au kompyuta inayoshukiwa kuvamiwa na mdukuzi, hatua ya kwanza ya mpelelezi wa usalama (Incident Responder) ni kuangalia nini kinaendelea ndani ya mfumo kwa wakati huo.\
\
Wadukuzi wengi huacha programu za siri (kama Backdoors, Keyloggers, Reverse Shells, au Crypto Miners) zikifanya kazi kimyakimya nyuma ya pazia (Background Processes). Ukijua jinsi ya kusoma michakato (Processes) na matumizi ya RAM au CPU, utaona mara moja programu yoyote isiyo ya kawaida na kuizima!

### &#x20;10.3 Amri 5 za Kukagua Nguvu na Taarifa za Mfumo (System Recon)

\
1\. uname -a (Taarifa za Kiini cha Mfumo — Kernel Info):\
Huonyesha jina la mfumo, toleo la Kernel, na usanifu wa processor (mfano: x86\_64 kwa kompyuta au aarch64 kwa simu za Android).\
(Wadukuzi hutumia uname -a kujua kama Kernel ni ya zamani ili kutafuta udhaifu wa kuivamia — Kernel Exploits).\
\
2\. df -h (Disk Free — Kuangalia Nafasi ya Uhifadhi / Storage):\
Huonyesha kiasi cha nafasi (GB) kilichotumika na kilichobaki kwenye diski yako (-h inamaanisha Human-Readable, yaani kwa GB na MB).\
\
3\. free -h (Kuangalia Matumizi ya RAM):\
Huonyesha jumla ya kumbukumbu ya muda (RAM) iliyopo, iliyotumika, na iliyobaki wazi.\
\
4\. uptime (Muda Ambao Mfumo Umekuwa Hewani):\
Huonyesha kompyuta au seva imewaka kwa muda gani bila kuzimwa, idadi ya watumiaji walioingia, na uzito wa kazi (Load Average) uliopo.\
\
5\. neofetch (Muhtasari wa Kijanja wa Mfumo):\
Huchora nembo kubwa ya Ubuntu au Kali Linux kwa rangi na kuonyesha sifa zote za mfumo wako kwa muonekano wa kitaalamu.

### &#x20; 10.4 Kudhibiti Michakato Inayoendelea (ps, top, htop, na kill)

\
Kila programu inayowashwa kwenye Linux hupewa namba maalum ya utambulisho inayojulikana kama PID (Process ID).\
\
1\. ps aux (Process Status — Picha ya Programu Zote Zilizowaka):\
Huorodhesha programu zote zinazoendeshwa na watumiaji wote (a), taarifa za mmiliki (u), na programu zinazoendeshwa nyuma ya pazia (x).\
\
Mchanganuo wa Amri (Anatomy of a Command):\
ps aux | grep python3\
• ps aux = Orodhesha michakato yote inayoendelea kwenye mfumo mzima.\
• | (Pipe) = Chukua matokeo ya amri ya kushoto uyapeleke kwenye amri ya kulia.\
• grep python3 = Chuja na uonyeshe mistari yenye neno "python3" pekee.\
\
2\. top na htop (Kufuatilia Mfumo Mubashara / Task Manager):\
• top — Ni kama Task Manager ya Windows; inaonyesha mubashara (Live) programu zinazokula CPU na RAM nyingi zaidi. (Bonyeza herufi q kutoka).\
• htop — Ni toleo la kisasa na lenye rangi la top ambalo ni rahisi zaidi kusoma na kudhibiti (Sakinisha kwa: sudo apt install htop -y).\
\
3\. kill (Kuzima Programu Iliyoganda au Inayotilia Shaka):\
Ukishapata namba ya PID ya programu kutoka kwenye ps aux au top:\
• kill 1234 — Hutuma ombi la kistaarabu (SIGTERM) kwa programu yenye PID 1234 ijifunge yenyewe.\
• kill -9 1234 — Nguvu ya Lazima (SIGKILL / Force Kill)! Huilazimisha programu izime mara moja bila mjadala.\
• killall firefox — Huzima programu zote zenye jina firefox kwa wakati mmoja.\
<br>

{% hint style="info" %}
\
**Kidokezo cha Ethical Hacking (Detecting Suspicious Processes):**

Ikiwa unaona matumizi ya CPU yamepanda ghafla hadi asilimia 99% bila sababu, tumia amri ya top au ps aux kuangalia jina la programu inayokula nguvu hiyo na njia yake (/tmp au /dev/shm). Mara nyingi wadukuzi huficha programu hasidi ndani ya folda la /tmp kwa sababu kila mtumiaji ana ruhusa ya kuandika humo!
{% endhint %}

### &#x20; 10.5 Mazoezi ya Vitendo Kwenye Terminal Yako

\
Fungua Terminal yako ya Ubuntu na ufanye hatua hizi nne:\
\
Hatua ya 1: Kagua taarifa za Kernel, RAM, na Storage yako:\
uname -a\
free -h\
df -h\
\
Hatua ya 2: Sakinisha na uwashe zana ya urembo ya neofetch:\
sudo apt install neofetch -y\
neofetch\
\
Hatua ya 3: Angalia programu zinazoendelea kufanya kazi mubashara:\
top\
(Tazama kwa sekunde 5, kisha bonyeza herufi q kutoka).\
\
Hatua ya 4: Washa mchakato wa majaribio nyuma ya pazia (sleep 500 &), tafuta PID yake, kisha uizime:\
sleep 500 &\
ps aux | grep sleep\
(Chukua namba ya pili ya PID itakayotokea, kisha iue kwa kuandika:)\
kill -9 \[weka\_namba\_ya\_PID\_hapa]<br>

```
neofetch && free -h
```

<figure><img src=".gitbook/assets/Kielelezo_10_1.png" alt=""><figcaption></figcaption></figure>

Kielelezo 10.1: Taarifa za mfumo na nembo ya Ubuntu kupitia neofetch pamoja na uchambuzi wa matumizi ya RAM kupitia free -h.\
<br>

{% hint style="info" icon="triangle-exclamation" %}
\
**Ukikwama Fanya Hivi (Troubleshooting Box):**<br>

• Tatizo la 1: Nimeandika kill -9 1234 nikaambiwa: bash: kill: (1234) - Operation not permitted!\
Suluhisho: Programu hiyo inamilikiwa na root au mtumiaji mwingine. Tumia sudo mbele yake:\
sudo kill -9 1234\
\
• Tatizo la 2: Nimeandika neofetch au htop nikaambiwa command not found.\
Suluhisho: Programu hizo haziji moja kwa moja na Ubuntu nyepesi. Zisakinishe kwanza kwa kuandika:\
sudo apt update && sudo apt install neofetch htop -y
{% endhint %}

### &#x20;  10.6 Zoezi la Kujipima (Somo la 10 — Mtihani wa Moduli ya 5)

\
Kabla hujaingia Moduli ya 6 (ya mwisho!), hakikisha unaweza kujibu maswali haya matatu:\
1\. Ni amri ipi unayotumia kuona toleo la Kernel na usanifu wa kompyuta yako?\
2\. Namba ya PID inamaanisha nini katika mfumo wa Linux?\
3\. Kuna tofauti gani kati ya kuandika kill 2050 na kill -9 2050?

