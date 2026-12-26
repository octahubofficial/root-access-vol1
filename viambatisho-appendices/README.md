---
description: >-
  Orodha ya marejeleo ya haraka (Quick Reference Guide) ya amri zote kuu za
  Linux Terminal zilizofundishwa kuanzia Somo la 1 hadi Somo la 12.
---

# Appendix A: Master Linux Command Cheat Sheet

### A.1 Utangulizi wa Rejea ya Haraka (Quick Reference Guide)

Kiambatisho hiki kimekusanya amri zote muhimu za Linux Terminal zilizofundishwa katika ROOT ACCESS: Vol. 1. Kitumie kama mwongozo wa haraka wakati wa mazoezi yako ya kila siku au unapofanya ukaguzi wa mifumo.<br>

### A.2 Urambazaji na Mfumo wa Mafolda (Navigation & Directory Structure — Somo la 3 & 4)

• pwd — Huonyesha njia kamili ya folda ulilopo sasa (Print Working Directory).\
• ls — Huorodhesha mafaili na mafolda yaliyomo ndani ya folda ulilopo.\
• ls -la — Huonyesha mafaili yote (pamoja na yaliyofichwa yanayoanza na nukta) na ruhusa zake.\
• cd \[jina\_la\_folda] — Huhama kutoka folda moja kwenda lingine (Change Directory).\
• cd .. — Hurudi hatua moja nyuma kwenda folda mama (Parent Directory).\
• cd \~ — Hurudi moja kwa moja kwenye folda lako la nyumbani (Home Directory).\
• tree — Huonyesha muundo wa mafolda kwa mtindo wa matawi ya mti.



### A.3 Usimamizi wa Mafaili na Mafolda (File & Directory Management — Somo la 5)

• mkdir \[jina] — Hutengeneza folda jipya (Make Directory).\
• mkdir -p \[njia/ya/mafolda] — Hutengeneza mafolda mengi yaliyopachikana kwa wakati mmoja.\
• touch \[faili.txt] — Hutengeneza faili jipya tupu.\
• cp \[chanzo] \[lengwa] — Hunakili faili kwenda sehemu nyingine (Copy).\
• cp -r \[folda\_chanzo] \[folda\_lengwa] — Hunakili folda zima pamoja na vilivyomo ndani.\
• mv \[chanzo] \[lengwa] — Huhamisha faili au kubadilisha jina la faili/folda (Move / Rename).\
• rm \[faili] — Hufuta faili moja moja (Remove).\
• rm -rf \[folda] — Hufuta folda zima na kila kilichomo kwa nguvu (Tumia kwa tahadhari kubwa!).



### A.4 Kusoma, Kuandika na Kuchuja Mafaili (Reading, Editing & Filtering — Somo la 6)

• cat \[faili] — Huonyesha maudhui yote ya faili kwenye skrini.\
• less \[faili] — Hufungua faili refu ukurasa kwa ukurasa (Bonyeza Q kutoka).\
• head -n 10 \[faili] — Huonyesha mistari 10 ya kwanza ya faili.\
• tail -n 10 \[faili] — Huonyesha mistari 10 ya mwisho ya faili.\
• nano \[faili] — Hufungua mhariri rahisi wa maandishi ndani ya Terminal (Ctrl+O kuhifadhi, Ctrl+X kutoka).\
• grep "\[neno]" \[faili] — Hutafuta neno au mfuatano maalum ndani ya faili.\
• \[amri] > \[faili] — Huhifadhi matokeo ya amri ndani ya faili (hufuta yaliyokuwemo awali).\
• \[amri] >> \[faili] — Huongeza matokeo ya amri mwishoni mwa faili bila kufuta yaliyokuwemo.<br>

### &#x20;A.5 Watumiaji na Ruhusa za Kiusalama (Users & Permissions — Somo la 7 & 8)

• whoami — Huonyesha jina la mtumiaji aliyeingia kwenye Terminal sasa.\
• id — Huonyesha namba ya utambulisho wa mtumiaji (UID) na makundi yake (GID).\
• sudo \[amri] — Huendesha amri kwa mamlaka ya msimamizi mkuu wa mfumo (Superuser / Root).\
• adduser \[mtumiaji] — Hutengeneza akaunti mpya ya mtumiaji.\
• passwd \[mtumiaji] — Hubadilisha nywila (Password) ya mtumiaji.\
• chmod 600 \[faili] — Hufunga faili ili mmiliki pekee aweze kusoma na kuandika.\
• chmod 700 \[folda] — Hufunga folda ili mmiliki pekee aweze kuingia ndani.\
• chmod 755 \[faili] — Hutoa ruhusa kamili kwa mmiliki, na ruhusa ya kusoma/kuendesha kwa wengine.\
• chmod +x \[skripti.sh] — Hulipa faili ruhusa ya kujiendesha kama programu (Executable).\
• chown \[mtumiaji]:\[kundi] \[faili] — Hubadilisha umiliki wa faili au folda.<br>

### A.6 Usakinishaji wa Programu na Uchunguzi wa Mfumo (Packages & System Monitoring — Somo la 9 & 10)

• sudo apt update — Husasisha orodha ya programu zinazopatikana kwenye hazina (Repositories).\
• sudo apt upgrade -y — Husasisha programu zote zilizosakinishwa kwenda matoleo mapya.\
• sudo apt install \[programu] — Husakinisha programu mpya kwenye Ubuntu/Debian.\
• sudo apt remove \[programu] — Huondoa programu iliyosakinishwa.\
• uname -a — Huonyesha taarifa kamili za mfumo na toleo la Linux Kernel.\
• free -h — Huonyesha matumizi ya kumbukumbu ya muda mfupi (RAM) kwa kipimo kinachosomeka.\
• df -h — Huonyesha nafasi iliyotumika na iliyobaki kwenye diski (Hard Drive / Storage).\
• ps aux — Huorodhesha michakato yote (Processes) inayoendelea kufanya kazi kwenye mfumo.\
• top / htop — Huonyesha michakato na matumizi ya CPU/RAM kwa wakati halisi (Real-Time).\
• kill -9 \[PID] — Husimamisha kwa nguvu programu iliyokwama kwa kutumia namba yake (Process ID).<br>

### A.7 Mitandao wa Msingi na Upelelezi (Basic Networking & Recon — Somo la 11 & 12)

• ip a — Huonyesha anwani zako za mtandao za ndani (Private IP) na kadi za mtandao.\
• curl -s ifconfig.me — Huonyesha anwani yako ya mtandao ya nje inayotambulika duniani (Public IP).\
• ping -c 4 \[tovuti/IP] — Hupima uhai na kasi ya muunganisho kwenda kwenye seva lengwa.\
• traceroute \[tovuti] — Hufuatilia vituo vyote (Routers) ambavyo taarifa hupita hadi kufika lengwa.\
• whois \[tovuti] — Hukusanya taarifa za umiliki na usajili wa jina la tovuti (Domain).\
• nslookup \[tovuti] — Hutafsiri jina la tovuti kuwa namba yake ya IP (DNS Lookup).\
• curl -I \[tovuti] — Husoma taarifa za utambulisho wa seva ya tovuti (HTTP Headers).\
• ss -tuln — Huonyesha milango ya mtandao iliyo wazi (Open Ports) kwenye mfumo wako.

