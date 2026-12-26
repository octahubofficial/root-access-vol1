---
description: >-
  Jifunze kutofautisha Private na Public IP (ip a, curl ifconfig.me), kupima
  muunganisho na njia ya mtandao (ping, traceroute), kuchunguza miliki ya tovuti
  (whois, nslookup, curl -I), na kukagua milango
---

# Somo la 11: Amri za Msingi za Mtandao na Upelelezi (Basic Networking & Recon)

### 11.1 Malengo ya Somo (Learning Objectives)

Mwishoni mwa somo hili, utakuwa na uwezo wa:\
• Kujua na kutofautisha anwani yako ya mtandao ya ndani (Private IP) na ya nje (Public IP) kwa kutumia amri ya ip a na curl ifconfig.me.\
• Kupima kama kompyuta au tovuti iko hewani, kasi yake (ping), na kufuatilia njia ya seva inakopita (traceroute).\
• Kuchunguza taarifa za usajili wa tovuti (whois), kubadilisha jina la tovuti kuwa namba ya IP (nslookup na dig), na kusoma taarifa za seva (curl -I).\
• Kuona milango ya mtandao iliyo wazi (Open Ports) kwenye mfumo wako kwa kutumia ss -tuln.

### &#x20; 11.2 Kwa Nini Mtandao (Networking) Ni Daraja Kuu la Ethical Hacking?

\
Mashambulizi na ulinzi wa mifumo ya kisasa hufanyika kupitia mtandao (Internet, Wi-Fi, au LAN).&#x20;

Huwezi kulinda au kukagua mfumo ambao hujui jinsi unavyowasiliana na ulimwengu wa nje.

\
Katika hatua ya kwanza ya ukaguzi wa usalama inayoitwa Reconnaissance (Upelelezi wa Awali), mtaalamu hutumia amri za msingi za Linux kukusanya taarifa za mtandao. Upelelezi huu umegawanyika katika sehemu mbili kuu:\
• Passive Reconnaissance (Upelelezi wa Kimyakimya): Kukusanya taarifa za umma bila kugusa seva ya mteja moja kwa moja (mfano: kutumia whois na nslookup).\
• Active Reconnaissance (Upelelezi wa Moja kwa Moja): Kutuma pakiti za majaribio kwenda kwenye mfumo lengwa ili kupima majibu yake (mfano: kutumia ping na curl -I).

### &#x20;11.3 Amri 6 Kuu za Mtandao na Upelelezi Kwenye Linux

1\. ip a (Kujua Anwani Yako ya IP — Private vs. Public IP):\
Kila kifaa kilichounganishwa kwenye mtandao hupewa namba ya utambulisho inayojulikana kama IP Address (Internet Protocol Address).\
• ip a — Huonyesha viunganishi vyote vya mtandao kwenye kifaa chako:\
&#x20; \- lo (Loopback — 127.0.0.1): Hii ni anwani ya kompyuta yako yenyewe (Localhost). Hutumika kufanyia majaribio ndani ya mashine yako bila kuhitaji intaneti.\
&#x20; \- eth0 au wlan0: Hii inaonyesha Private IP yako kwenye Wi-Fi au mtandao wa ndani. (Anwani za Private IP huanza na 192.168.x.x, 10.x.x.x, au 172.16.x.x).\
• Kujua Public IP yako (anwani ya kipekee inayoonekana kwenye intaneti duniani):\
&#x20; curl ifconfig.me\
\
2\. ping na traceroute (Kupima Uhai, Kasi, na Njia ya Mtandao):\
• ping -c 4 google.com — Hutuma pakiti 4 za majaribio (ICMP Echo Requests) kwenda Google na kupima muda wa majibu kwa milliseconds (ms). (-c inamaanisha Count; usipoiweka itaendelea milele hadi ubonyeze Ctrl + C!).\
• traceroute google.com — Huonyesha hatua zote (Hops / Routers) ambazo taarifa zako hupita kutoka kwenye simu au kompyuta yako hadi kufika kwenye seva ya Google.\
\
3\. whois (Upelelezi wa Mmiliki wa Tovuti / Domain Recon):\
Kila tovuti duniani (mfano: example.com) inaposajiliwa, taarifa zake za usajili huwekwa kwenye daftari la kimataifa.\
• whois example.com — Huonyesha kampuni iliyosajili tovuti hiyo (Registrar), tarehe iliyosajiliwa, tarehe itakayoisha muda wake, na seva za majina (Name Servers).\
\
4\. nslookup na dig (Kutafsiri Jina la Tovuti Kuwa Namba ya IP):\
Kompyuta hazielewi majina kama google.com — zinaelewa namba za IP pekee. Mfumo unaotafsiri majina ya tovuti kuwa namba za IP unaitwa DNS (Domain Name System).\
• nslookup google.com — Hukuonyesha namba halisi ya IP ya seva ya Google.\
• dig google.com +short — Hutoa jibu fupi la namba ya IP pekee bila maelezo mengi.\
\
5\. curl -I (Kukagua Utambulisho wa Seva ya Tovuti / HTTP Headers):\
Wataalamu wa usalama hutumia amri hii kuona ni aina gani ya programu ya seva (mfano: Nginx, Apache, au Cloudflare) inayoendesha tovuti lengwa:\
• curl -I https://ubuntu.com — Hurejesha taarifa za kichwa cha mawasiliano (HTTP Response Headers) bila kupakua ukurasa mzima.\
\
6\. ss -tuln (Socket Statistics — Kuona Milango Iliyo Wazi / Open Ports):\
Kompyuta ni kama nyumba yenye milango 65,535 inayoitwa Ports (mfano: Port 80 ni ya tovuti za HTTP, Port 443 ni ya HTTPS, na Port 22 ni ya SSH).\
\
Mchanganuo wa Amri (Anatomy of a Command):\
ss -tuln\
• ss = Amri mama (Socket Statistics) ya kukagua miunganisho ya mtandao (imechukua nafasi ya amri ya zamani ya netstat).\
• -t = Onyesha miunganisho ya TCP (Transmission Control Protocol).\
• -u = Onyesha miunganisho ya UDP (User Datagram Protocol).\
• -l = Onyesha milango iliyo wazi ikisubiri muunganisho (Listening Ports).\
• -n = Onyesha namba za milango moja kwa moja (mfano: 22 au 80) badala ya majina ya huduma.\
<br>

{% hint style="info" %}
\
**Kidokezo cha Ethical Hacking (Port Scanning & Attack Surface):**

Kila mlango ulio wazi (Open Port) unaongeza kile kinachoitwa Attack Surface — yaani sehemu ambazo mdukuzi anaweza kujaribu kuingia ndani ya mfumo ikiwa huduma inayotumia mlango huo ina udhaifu. Ndiyo maana kukagua ss -tuln ni hatua ya kwanza ya ulinzi! (Kwenye Vol. 2, tutajifunza zana kubwa ya Nmap ya kuchunguza milango ya mifumo iliyo mbali).
{% endhint %}

### &#x20; 11.4 Mazoezi ya Vitendo Kwenye Terminal Yako

Fungua Terminal yako ya Ubuntu na ufanye hatua hizi tano kwa mpangilio:\
\
Hatua ya 1: Sakinisha zana za mtandao kama hazipo (whois, dnsutils, traceroute, na iproute2):\
sudo apt update && sudo apt install whois dnsutils traceroute iproute2 -y\
\
Hatua ya 2: Angalia Private IP yako na Public IP yako:\
ip a\
curl ifconfig.me\
\
Hatua ya 3: Pima muunganisho wako kwenda Google (pakiti 4 tu):\
ping -c 4 google.com\
\
Hatua ya 4: Tafuta namba ya IP ya tovuti ya ubuntu.com na kagua Headers zake:\
nslookup ubuntu.com\
curl -I https://ubuntu.com\
\
Hatua ya 5: Angalia milango (Ports) iliyo wazi kwenye mfumo wako:\
ss -tuln



<pre><code><strong>nslookup ubuntu.com &#x26;&#x26; curl -I https://ubuntu.com | head -n 5
</strong></code></pre>

<figure><img src=".gitbook/assets/Kielelezo_11_1.png" alt=""><figcaption></figcaption></figure>

Kielelezo 11.1: Uchambuzi wa anwani za IP za tovuti ya ubuntu.com kupitia nslookup na ukaguzi wa HTTP Headers kupitia curl -I.



{% hint style="info" icon="triangle-exclamation" %}
\
**Ukikwama Fanya Hivi (Troubleshooting Box):**\
\
• Tatizo la 1: Nimeandika ping google.com bila -c 4 na skrini inaendelea kutiririsha mistari bila kusimama!\
Suluhisho: Usiogope! Bonyeza Ctrl + C kwenye keyboard yako — itasimama papo hapo na kukuonyesha muhtasari wa matokeo.\
\
• Tatizo la 2: Nimeandika whois, nslookup, au traceroute nikaambiwa command not found.\
Suluhisho: Zana hizo haziji moja kwa moja kwenye Ubuntu nyepesi. Ziweke kwa kuandika:\
sudo apt update && sudo apt install whois dnsutils traceroute -y\
\
• Tatizo la 3: Amri ya ping inasema Temporary failure in name resolution au Network is unreachable.\
Suluhisho: Simu au kompyuta yako haina muunganisho wa intaneti (bando limekata au Wi-Fi imezima). Washa data au Wi-Fi kisha jaribu tena.
{% endhint %}

### &#x20;11.5 Zoezi la Kujipima (Somo la 11)

Kabla hujaingia Somo la 12 (Mtihani wa Mwisho wa Kitabu!), hakikisha unaweza kujibu maswali haya matatu:\
1\. Anwani ya IP ya 127.0.0.1 (lo) inawakilisha nini kwenye kompyuta?\
2\. Kuna tofauti gani kati ya Private IP na Public IP, na amri ya curl -I inatumika kufanya nini?\
3\. Ni amri ipi unayotumia kuchunguza taarifa za usajili na mmiliki wa tovuti yoyote mtandaoni?

