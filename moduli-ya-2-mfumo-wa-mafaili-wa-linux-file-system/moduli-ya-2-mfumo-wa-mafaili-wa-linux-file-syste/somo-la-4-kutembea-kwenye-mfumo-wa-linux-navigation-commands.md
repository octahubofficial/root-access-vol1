---
description: >-
  Jifunze amri tatu kuu za kutembea kwenye mfumo wa Linux (pwd, ls, cd), kuona
  mafaili yaliyofichwa, na kutumia TAB Auto-Complete.
---

# Somo la 4: Kutembea Kwenye Mfumo wa Linux (Navigation Commands)

### 4.1 Malengo ya Somo (Learning Objectives)

\
Mwishoni mwa somo hili, utakuwa na uwezo wa:\
• Kujua anwani kamili ya mahali ulipo ndani ya mfumo wa Linux wakati wowote (pwd).\
• Kuona mafaili na mafolda yote—ikiwemo mafaili yaliyofichwa ya mfumo (ls, ls -la).\
• Kuingia na kutoka kwenye mafolda mbalimbali kwa kasi na ustadi wa kitaalamu (cd, cd .., cd \~, cd -).

### &#x20;4.2 Kwa Nini Tunatembea kwa Maandishi Badala ya Kubonyeza Folda?

Katika ulimwengu wa Ethical Hacking, mara nyingi utakuwa unaingia kwenye seva (Servers) zilizo mbali ambazo hazina kioo cha picha (GUI) wala kipanya (Mouse). Kitu pekee utakachokuwa nacho ni mstari mmoja wa maandishi (Terminal).

\
Ili usipotee kwenye giza la mafolda elfu moja, unahitaji zana tatu za msingi za mpelelezi: Dira (pwd), Tochi (ls), na Hatua (cd).

### &#x20; 4.3 Amri 3 Kuu za Kutembea Kwenye Linux (The Navigation Trio)

\
1\. pwd (Print Working Directory — Dira Yako)\
Amri hii inakuambia anwani kamili (Absolute Path) ya folda ulilopo sasa hivi. Ukijihisi umepotea kwenye mafolda, andika pwd na ubonyeze Enter.\
\
Mfano wa Amri na Matokeo:\
pwd\
/home/octahubofficial\
\
2\. ls (List — Tochi Yako ya Kuona Vilivyomo)\
Amri hii inakuonyesha orodha ya mafaili na mafolda yote yaliyomo ndani ya folda ulilopo. Hata hivyo, wataalamu hawatumii ls peke yake; wanatumia "Flags" (virai vya ziada) kupata taarifa zaidi za kiusalama:\
\
• ls\
Huonyesha mafaili na mafolda ya kawaida tu.\
\
• ls -l\
Huonyesha maelezo ya kina (Long format: ruhusa za usalama, mmiliki, ukubwa wa faili, na tarehe).\
\
• ls -a\
Huonyesha mafaili YOTE, yakiwemo yaliyofichwa (Hidden files — ambayo huanza na nukta, mfano: .zshrc).\
\
• ls -la\
(Amri Pendwa ya Wataalamu!) Inaunganisha zote mbili: inaonyesha mafaili yote pamoja na yaliyofichwa kwa maelezo kamili.\
\
Mchanganuo wa Amri (Anatomy of a Command):\
ls -la /etc\
• ls = Amri mama (Command) ya kuorodhesha.\
• -la = Virai vya ziada (Flags) vinavyoomba maelezo marefu (-l) na mafaili yaliyofichwa (-a).\
• /etc = Mahali panapokaguliwa (Target Directory).\
\
3\. cd (Change Directory — Hatua za Kuhama Folda)\
Amri hii inakuhamisha kutoka folda moja kwenda lingine. Angalia mifano hii mitano muhimu:\
\
• cd /tmp\
Kuingia ndani ya folda la muda (/tmp) lililopo kwenye mfumo.

\
• cd /etc\
Kuruka moja kwa moja kwenda kwenye folda la mfumo (/etc) kutoka popote ulipo.\
\
• cd ..\
Kurudi hatua MOJA nyuma (kwenda kwenye folda mama / Parent Directory).\
\
• cd \~\
Kurudi moja kwa moja nyumbani kwako (/home/mtumiaji) kutoka popote ulipo.\
\
• cd -\
Kurudi kwenye folda ulilotoka sekunde chache zilizopita (kama kitufe cha "Back" kwenye kivinjari).

{% hint style="info" %}
\
\
Siri ya Kuchapa kwa Kasi ya Mtaalamu (TAB Auto-Complete):\
Usiandike majina marefu ya mafolda kwa mkono! Ukianza kuandika herufi mbili au tatu za mwanzo (mfano: cd Doc), bonyeza kitufe cha TAB kwenye kibodi yako. Linux itakumalizia neno lote (cd Documents/) papo hapo! Hii inazuia makosa ya herufi na kuongeza kasi mara 10.
{% endhint %}

### &#x20; 4.4 Mazoezi ya Vitendo Kwenye Terminal Yako

\
Fungua Terminal yako ya Ubuntu na ufanye hatua hizi tano kwa mpangilio:\
\
Hatua ya 1: Angalia uko wapi sasa hivi:\
pwd\
\
Hatua ya 2: Angalia mafaili yote (ikiwemo yaliyofichwa):\
ls -la\
\
Hatua ya 3: Nenda kwenye folda la muda (/tmp):\
cd /tmp\
\
Hatua ya 4: Thibitisha kuwa umefika /tmp:\
pwd\
\
Hatua ya 5: Rudi nyumbani kwako mara moja:\
cd \~



```
cd ~ && pwd && ls -la && cd /etc && pwd && cd ~ && pwd
```

<figure><img src=".gitbook/assets/Kielelezo_4_1.png" alt=""><figcaption></figcaption></figure>

Kielelezo 4.1: Urambazaji wa mafolda kati ya saraka ya nyumbani (/home/octahubofficial) na /etc kwa kutumia amri za cd, pwd, na ls -la.



{% hint style="info" icon="triangle-exclamation" %}
\
\
**Ukikwama Fanya Hivi (Troubleshooting Box):**\
\
• Tatizo la 1: Nimeandika "cd documents" nikaambiwa "No such file or directory", ingawa naiona kwenye "ls"!\
Suluhisho: Linux inaheshimu herufi kubwa na ndogo (Case-Sensitive). Folda la "Documents" linaanza na herufi kubwa 'D'. Kwenye Linux, "Documents" na "documents" ni vitu viwili tofauti kabisa.\
\
• Tatizo la 2: Folda lina nafasi katikati ya jina (mfano: "My Files"), na nikiandika "cd My Files" linakataa!\
Suluhisho: Weka jina ndani ya alama za nukuu (" ") au weka alama ya mkwaju wa nyuma (\\) kabla ya nafasi:\
cd "My Files"   AU   cd My\ Files
{% endhint %}



### &#x20; 4.5 Zoezi la Kujipima (Somo la 4 — Mtihani wa Moduli ya 2)

\
Kabla hujaingia Moduli ya 3, hakikisha unaweza kujibu maswali haya matatu kwa ufasaha:\
1\. Ni amri ipi unayotumia kuona mafaili yaliyofichwa (Hidden files) ndani ya folda?\
2\. Ukiwa ndani ya /var/log/apache2, utaandika amri gani fupi kurudi nyumbani kwako (/home) kwa mkupuo mmoja?\
3\. Kwa nini wataalamu wa Linux wanapenda kutumia kitufe cha TAB wanapoandika amri?

