
## Part 1. **ipcalc** vositasi

##### Virtual mashinani ko'taring (keyingi o'rinlarda ws1 deb yuritiladi)

#### 1.1. Tarmoqlar va niqoblar

##### 1) Tarmoq manzili *192.167.38.54/13*
![alt text](screenshoot/part1/1.1_1.png)

192.167.38.54 - Tarmoq: 192.160.0.0

___


##### 2) 255.255.255.0 niqobini prefiks va ikkilik yozuvga, */15* ni oddiy va ikkilik belgilarga aylantirish, *11111111.11111111.11111111.11110000* oddiy va prefiksda

2.1  
![alt text](screenshoot/part1/1.1_2_1.png)

255.255.255.0 niqobini prefiks va ikkilik yozuvga

CIDR: /24  
Niqob: 255.255.255.0  
Ikkilik niqob: 11111111.11111111.11111111.00000000

2.2  
![alt text](screenshoot/part1/1.1_2.2.png)

CIDR: /15  
Niqob: 255.254.0.0  
Ikkilik niqob: 11111111.11111110.00000000.00000000

2.3  
![alt text](screenshoot/part1/1.1_2.3.png)

CIDR: /28  
Niqob: 255.255.255.240  
Ikkilik niqob: 11111111.11111111.11111111.11110000

---


##### 3) */8, 11111111.11111111.00000000.00000000, 255.255.254.0* va */4* niqoblarida *12.167.38.4* tarmog'idagi minimal va maksimal xost*

/8 
![alt text](screenshoot/part1/1.1_3.1.png)  
 MIN host: *12.0.0.1* MAX host: *12.255.255.254*

/16 
![alt text](screenshoot/part1/1.1_3.2.png)  
 MIN host: *12.167.0.1* MAX host: *12.167.255.254*

/23
![alt text](screenshoot/part1/1.1_3.3.png)  
 MIN host: *12.167.38.1*  MAX host: *12.167.39.254*

/4
![alt text](screenshoot/part1/1.1_3.4.png)  
 MIN host: *0.0.0.1* MAX host: *15.255.255.254*

 ---


#### 1.2. localhost
##### Quyidagi IP manzillari bilan localhost-da ishlayotgan dastur bilan bog'lanish mumkinligini aniqlang va hisobotga yozing: *194.34.23.100, 127.0.0.2, 127.1.0.1, 128.0.0.1*

ishlatilishi :   
ping 127.0.0.2  
ping 127.1.0.1  
ping 194.34.23.100  
ping 128.0.0.1  

127.0.0.2 va 127.1.0.1 javob qaytaradi, lekin 194.34.23.100 va 128.0.0.1 odatda javob qaytarmaydi (agar tarmoq sozlamalaringiz boshqacha bo‘lmasa).

---

#### 1.3. Tarmoqlar diapazonlari va segmentlari  

##### 1) Quyidagi IP-lardan qaysilarini jamoat (ommaviy) sifatida, qaysilarini esa faqat shaxsiy sifatida ishlatish mumkin: *10.0.0.45*, *134.43.0.2*, *192.168.4.2*, *172.20.250.4*, *172.0.2.1*, *192.172.0.1*, *172.68.0.2*, *172.16.255.255*, *10.10.10.10*, *192.169.168.1*  
##### 2) *10.10.0.0/18* tarmog‘ida quyidagi IP-manzillardan qaysilari shlyuz manzili bo‘lishi mumkin: *10.0.0.1*, *10.10.0.2*, *10.10.10.10*, *10.10.100.1*, *10.10.1.255*    

---
1)   
10.0.0.0 - 10.255.255.255 (10.0.0.0/8)   
172.16.0.0 - 172.31.255.255 (172.16.0.0/12)   
192.168.0.0 - 192.168.255.255 (192.168.0.0/16)   
Bundan tashqari, boshqa manzillar odatda jamoat (ommaviy) sifatida ishlatiladi, lekin ba'zi maxsus    diapazonlar (masalan, 172.0.0.0/12 tashqarisidagi 172.x.x.x manzillari) ham jamoat bo'lishi mumkin.    
    
IP manzillarni tahlil qilish:     
---

2)
 Tarmoq manzili: 10.10.0.0/18
Subnet maskasi: /18 = 255.255.192.0
Diapazon:
Birinchi manzil (tarmoq manzili): 10.10.0.0
Oxirgi manzil (broadcast): 10.10.63.255
Foydalaniladigan manzillar: 10.10.0.1 - 10.10.63.254
Shlyuz (gateway) manzili odatda tarmoqning birinchi yoki oxirgi foydalaniladigan manzillaridan biri sifatida tanlanadi (masalan, 10.10.0.1 yoki 10.10.63.254), lekin texnik jihatdan tarmoq ichidagi istalgan foydalaniladigan manzil shlyuz sifatida ishlatilishi mumkin (tarmoq va broadcast manzillari bundan mustasno).

IP manzillarni tekshirish:
10.0.0.1: 10.10.0.0/18 tarmog‘idan tashqarida, shlyuz bo‘lishi mumkin emas.
10.10.0.2: 10.10.0.0/18 ichida, shlyuz bo‘lishi mumkin.
10.10.10.10: 10.10.0.0/18 ichida, shlyuz bo‘lishi mumkin.
10.10.100.1: 10.10.0.0/18 tarmog‘idan tashqarida (100 > 63), shlyuz bo‘lishi mumkin emas.
10.10.1.255: 10.10.0.0/18 ichida, shlyuz bo‘lishi mumkin.


---
## Part 2. Ikki mashina o'rtasida statik marshrutizatsiya

**== Topshiriq ==**
![alt text](screenshoot/part2/1.1.png)

##### Mavjud tarmoq interfeyslarini ko'rish uchun `ip a` buyrug'idan foydalaning.
![alt text](screenshoot/part2/1.2.png)

##### Ikkala mashinada ham ichki tarmoqqa mos keladigan tarmoq interfeysini tavsiflang va quyidagi manzillar va niqoblarni belgilang: ws1 - *192.168.100.10*, niqob /16, ws2 - *172.24.116.8*, niqob /12.
![alt text](screenshoot/part2/1.3_ws1.png)

![alt text](screenshoot/part2/1.4_ws2.png)

##### Tarmoq xizmatini qayta ishga tushirish uchun netplan application buyrug'ini ishga tushiring.
![alt text](screenshoot/part2/1.5_ws1_apply.png)

![alt text](screenshoot/part2/1.6_ws2_apply.png)

#### 2.1. Statik marshrutni qo'lda qo'shish
##### `ip r add` kabi buyruq yordamida bir mashinadan ikkinchisiga va orqaga statik marshrut qo'shing.
##### Mashinalar orasidagi ulanishni ping qiling.
![alt text](screenshoot/part2/1.7_ws1_ipR.png)

![alt text](screenshoot/part2/1.8_ws2_ipR.png)


#### 2.2. Saqlash bilan statik marshrut qo'shish
##### */etc/netplan/00-installer-config.yaml fayli yordamida bir mashinadan ikkinchisiga statik marshrut qo'shing.*
![alt text](screenshoot/part2/1.9_ws1.png)

![alt text](screenshoot/part2/1.10_ws2.png)


##### Mashinalar orasidagi ulanishni ping qiling.
![alt text](screenshoot/part2/2.1_ws1.png)

![alt text](screenshoot/part2/2.2_ws2.png)

## Part 3. **iperf3** utilitasi 
**== Topshiriq ==**
#### 3.1. Ulanish tezligi
##### O'zgartiring va hisobotga yozing: 8 Mbit / s dan MB / s ga, 100 MB / s dan Kbit ga, 1 Gbit / s dan Mbps ga.

1 byte (B) = 8 bit (b)
1 kilobit (Kb) = 1000 bit
1 megabit (Mb) = 1000 Kb = 1 000 000 bit
1 megabyte (MB) = 8 Mbit
1 gigabit (Gb) = 1000 Mb


| Kiruvchi birlik | O‘zgartirilgan birlik | Javob          |
| --------------- | --------------------- | -------------- |
| 8 Mbit/s        | MB/s                  | 1 MB/s         |
| 100 MB/s        | Kbit/s                | 800,000 Kbit/s |
| 1 Gbit/s        | Mbps                  | 1000 Mbps      |

#### 3.2. iperf3 utilitasi 
##### Ws1 va ws2 o'rtasidagi ulanish tezligini o'lchang.
![alt text](screenshoot/part3/2.1.png)
![alt text](screenshoot/part3/2.2.png)


## Part 4. Tarmoqli ekran
**== Topshiriq ==**
#### 4.1. iptables utilitasi*
##### ws1 va ws2 da fayrvolni imitatsiya qiluvchi */etc/firewall.sh* faylini yarating:

# “filter” (по умолчанию) jadvalida barcha qoidalarni o’chirish.

iptables -F
iptables -X

##### Faylga ketma-ket quyidagi qoidalarni qo’shish kerak:
##### 1) ws1 da boshida taqiqlovchi qoida va oxirida ruxsat berish qoidasi yozilgan strategiyani qo'llang (bu 4 va 5 ndlarga tegishli).
##### 2) ws2 da ruxsat beruvchi qoida boshida va taqiqlovchi qoida oxirida yoziladigan strategiyani qo'llang (bu 4 va bandlarga tegishli).
##### 3) 22 (ssh) va 80 (http) portlari uchun mashinalarda ochiq kirish.
##### 4) *Echo reply* taqiqlash (mashina "ping" qilmasligi kerak, ya’ni OUTPUT bloklanishi kerak).
##### 5) *Echo reply* ruxsat bering (mashina ping qilishi kerak).
![alt text](screenshoot/part4/1.1_ws1.png)
![alt text](screenshoot/part4/1.2_ws2.png)
##### Fayllarni ikkala mashinada `chmod +x /etc/firewall.sh` va `/etc/firewall.sh` buyruqlari bilan ishga tushiring.
![alt text](screenshoot/part4/1.3_ws1_ws2.png)

Birinchi va ikkinchi fayllarda ishlatilgan strategiyalar orasidagi farq shundaki, ws1 kompyuterida biz birinchi navbatda drop qoidasini o‘rnatdik, shuning uchun bu kompyuter ping qilishga javob bermaydi.

#### 4.2. nmap utilitasi
##### **ping** qilmaydigan mashinani topish uchun ping buyrug'idan foydalaning, so'ngra **nmap** yordam dasturidan mashina xosti ishlayotganligini ko'rsating.
ping yordamida   
![alt text](screenshoot/part4/2.1_ws1.png)
![alt text](screenshoot/part4/2.2_ws2.png)

nmap yordamida   
![alt text](screenshoot/part4/2.3_ws1_nmap.png)
![alt text](screenshoot/part4/2.4_ws2_nmap.png)

##### Virtual mashina tasvirlari qoldiqlarini saqlang
**P.S. Hech qanday holatda Git-ga damplarni saqlamang!**

## Part 5. Tarmoqning static marshrutizatsiyasi
**== Topshiriq ==**

##### Beshta virtual mashinani ko’taring (3 ta ishchi stansiya (ws11, ws21, ws22) va 2 ta router (r1, r2)).

#### 5.1. Mashina adreslarini sozlash

![alt text](screenshoot/part5/1_mashinalar.png)

##### Rasmdagi tarmoqqa muvofiq *etc/netplan/00-installer-config.yaml* da mashina konfiguratsiyasini sozlang.
![alt text](screenshoot/part5/1.1_r1.png)
![alt text](screenshoot/part5/1.2_r2.png)
![alt text](screenshoot/part5/1.3_ws11.png)
![alt text](screenshoot/part5/1.4_ws21.png)
![alt text](screenshoot/part5/1.5_ws22.png)

sung 'sudo netplan apply' buyrug'i

##### Tarmoq xizmatini qayta ishga tushiring. Agar xato bo'lmasa, mashina manzili to'g'ri o'rnatilganligini tekshirish uchun `ip -4 a` buyrug'idan foydalaning. Shuningdek, ws22 ni ws21 dan ping qiling. Xuddi shunday, ws11 dan ping r1.
![alt text](screenshoot/part5/1.6_r1.png)
![alt text](screenshoot/part5/1.7_r2.png)
![alt text](screenshoot/part5/1.8_ws22.png)

va ws22 ni ws21 dan ping, xuddi shunday ws11 dan ping r1
![alt text](screenshoot/part5/1.9_ws21tows22.png)
![alt text](screenshoot/part5/1.10_ws11to_r1.png)
#### 5.2. IP -manzillarning yo’naltirilishini yoqish

##### IP yo'qishni ishlatish uchun marshrutizatorlarda buyruqni bajaring:
`sysctl -w net.ipv4.ip_forward=1`
![alt text](screenshoot/part5/2.1.png)

![alt text](screenshoot/part5/2.2.png)


##### */etc/sysctl.conf* faylini oching va unga quyidagi qatorni qo'shing:
`net.ipv4.ip_forward = 1`

![alt text](screenshoot/part5/2.3_r1.png)
![alt text](screenshoot/part5/2.4_r2.png)

#### 5.3.  marshrutni sozlash

##### Ish stantsiyalari uchun  marshrutni (shlyuz) sozlang. Buni amalga oshirish uchun konfiguratsiya faylida yo'riqnoma IP-dan oldin default tni qo'shing.
![alt text](screenshoot/part5/3.1_ws11.png)
![alt text](screenshoot/part5/3.2_ws21.png)
![alt text](screenshoot/part5/3.3_ws22.png)

##### `ip r` ni chaqiring va marshrutlash jadvalida marshrut qo'shilganligini ko'rsating.
![alt text](screenshoot/part5/3.4_ws11.png)
![alt text](screenshoot/part5/3.5_ws21.png)
![alt text](screenshoot/part5/3.6_ws22.png)

##### ws11 dan ping router r2 va ping qabul qilinayotganini r2 ko'rsating. Buning uchun buyruqdan foydalaning:
`tcpdump -tn -i eth0`

![alt text](screenshoot/part5/3.7_ws11.png)
![alt text](screenshoot/part5/3.8_r1.png)
![alt text](screenshoot/part5/3.8_r2.2.png)

#### 5.4. Statik marshrutlarni qo’shish

##### Konfiguratsiya faylida r1 va r2 marshrutizatorlariga statik marshrutlarni qo'shing. 10.20.0.0/26 tarmog'iga r1 marshrutiga misol:
![alt text](screenshoot/part5/4.1_r1.png)
![alt text](screenshoot/part5/4.2_r2.png)

##### `ip r` ni chaqiring va ikkala routerda marshrutlar bilan jadvallarni ko'rsating. r1 dagi jadval misoli:

![alt text](screenshoot/part5/4.3_r1.png)
![alt text](screenshoot/part5/4.4_r2.png)

##### ws11 da quyidagi buyruqlarini ishga tushiring:
`ip r list 10.10.0.0/[tarmoq niqobi] va ip r list 0.0.0.0/0`
![alt text](screenshoot/part5/4.5_ws11.png)

0.0.0.0/0 manzili odatda "har qanday manzil" degan ma’noni anglatadi, shuning uchun ip r list 0.0.0.0/0 buyrug‘i qurilmada mavjud bo‘lgan barcha marshrutlarni ko‘rsatadi.
ip r list 10.10.0.0/18 buyrug‘ining natijasi esa boshqacha bo‘ladi, chunkshundazil qurilmaning o‘z tarmog‘ida mavjud va paketni yo‘naltirish uchun marshrutizatorga murojaat qilishning hojati yo‘q.

#### 5.5. Marshrutizatorlar ro’yxatini qurish

![alt text](screenshoot/part5/5.1_r1.png)

##### r1-da damp buyrug'ini ishga tushiring:
`tcpdump -tnv -i eth0`
##### Traceroute utilitasidan foydalanib, ws11 dan ws21 gacha bo'lgan yo'lda marshrutizatorlar ro'yxatini tuzing.

![alt text](screenshoot/part5/5.2_w11tows21.png)

#### 5.6. Marshrutlash uchun ICMP protokolidan foydalanish
##### Buyruq yordamida eth0 orqali o'tayotgan tarmoq trafigini ushlab turish uchun r1 da ishga tushiring:**
`tcpdump -n -i eth0 icmp`
![alt text](screenshoot/part5/6.2_r1.png)

##### Mavjud bo'lmagan IP bilan (masalan, 10.30.0.111) ws11-dan quyidagi buyruq yordamida ping yuboring :
`ping -c 1 10.30.0.111`
![alt text](screenshoot/part5/6.1_ws11.png)

##### Virtual mashinalarning rasmlarini saqlang.
**P.S. Hech qanday holatda Git-ga axlatlarni saqlamang!**



## Part 6. DHCP yordamida IP ni dinamik sozlash



**== Topshiriq ==**

##### r2 uchun */etc/dhcp/dhcpd.conf* faylida **DHCP** xizmati konfiguratsiyasini sozlang:** 

##### 1) router manzilini, DNS serverini va ichki tarmoq manzilini belgilang. r2 uchun fayl namunasi:

![alt text](screenshoot/part6/1.1_r2.png)

##### 2) *resolv.conf* faylida `nameserver 8.8.8.8` ni yozing.
![alt text](screenshoot/part6/2.1_r2.png)

##### `systemctl restart isc-dhcp-serve`r buyrug'i yordamida DHCP xizmatini qayta ishga tushiring. `reboot` orqali ws21 mashinasini qayta ishga tushiring va `ip a` orqali u manzilni olganligini ko'rsating. Shuningdek, ws22 ni ws21 dan ping qiling.
![alt text](screenshoot/part6/2.2_ws21.png)
![alt text](screenshoot/part6/2.3_r2.png)

##### Buning uchun ws11 uchun MAC manzilini belgilang, *etc/netplan/00-installer-config.yaml* ga quyidagi qatorlarni qo'shing: `macaddress: 10:10:10:10:10:BA`, `dhcp4: true`.

![alt text](screenshoot/part6/2.4_ws21toWs22.png)
![alt text](screenshoot/part6/2.5_ws11__macaddress.png)
![alt text](screenshoot/part6/2.6_ws11_macadd_settings.png)

##### r1 uchun sozlash r2 ga o'xshaydi, lekin MAC manziliga (ws11) qat'iy bog'langan manzillarni bering.
##### Shunga o'xshash testlarni o'tkazing.
![alt text](screenshoot/part6/2.7_r1.png)

![alt text](screenshoot/part6/2.8_r2.png)

![alt text](screenshoot/part6/2.9_r2.png)
##### ws21 dan IP manzil yangilanishini so'rang.

![alt text](screenshoot/part6/2.10_ws21.png)

![alt text](screenshoot/part6/2.11_ws21.png)\



## Part 7. NAT


**== Topshiriq ==**
##### ws22 va r1 da */etc/apache2/ports.conf* faylida `Listen 80` qatorini `Listen 0.0.0.0:80` ga o'zgartiring, ya'ni Apache2 serverini hammaga ochiq qiling.

![alt text](screenshoot/part7/1.1_ws22.png)
![alt text](screenshoot/part7/1.2_ws22_r1.png)


##### ws22 va r1 da `service apache2 start` buyrug’I bilan Apache veb-serverini sihga tushiring.

![alt text](screenshoot/part7/1.3.png)


##### r2-da 4-qismdagi Faervolga o'xshash tarzda yaratilgan Faervolga quyidagi qoidalarni qo'shing:
##### 1) filter jadvalidagi qoidalarni olib tashlash - `iptables -F`;
##### 2) "NAT" jadvalidagi qoidalarni o'chirish - `iptables -F -t nat`;
##### 3) Barcha yo'naltirilgan paketlarni tashlang - `iptables --policy FORWARD DROP`

![alt text](screenshoot/part7/1.4_r2.png)


##### Faylni 4-qismdagi kabi ishga tushiring.

![alt text](screenshoot/part7/1.5_r2.png)

##### `ping` buyrug'i bilan ws22 va r1 o'rtasidagi ulanishni tekshiring. ping bulmasligi kerak

![alt text](screenshoot/part7/1.6_ws22.png)

##### Faylga yana bitta qoidani qo’shing:
##### 4) Barcha ICMP protokol paketlarini marshrutlashga ruxsat bering.
##### Faylni 4-qismdagi kabi ishga tushiring.
##### Ping buyrug'i bilan ws22 va r1 o'rtasidagi ulanishni tekshiring.

![alt text](screenshoot/part7/1.7_r2.png)
![alt text](screenshoot/part7/1.8_r2.png)
![alt text](screenshoot/part7/1.9_ws22And_r2.png)


##### Faylga yana ikkita qoida qo'shing:
##### 5) **SNAT** yoqing, ya'ni r2 orqasida joylashgan mahalliy tarmoqdan barcha mahalliy IP-larni maskalash (5-qismdagi belgilarga muvofiq - tarmoq 10.20.0.0).
##### 6) R2 mashinasining 8080-portida **DNAT** yoqing va tarmoqdan tashqaridan ws22-da ishlaydigan Apache veb-serveriga kirishni qo'shing.
##### Faylni 4-qismdagi kabi ishga tushiring.

![alt text](screenshoot/part7/1.10_r2.png)


##### **SNAT** uchun TCP ulanishini tekshiring: buning uchun ws22 dan r1-dagi Apache serveriga buyruq bilan ulaning: `telnet [manzil] [port]`
##### **DNAT** uchun TCP ulanishini tekshiring: buning uchun r1 dan ws22 dagi Apache serveriga telnet buyrug'i yordamida ulaning (r2 manzili va 8080 portidan foydalaning).

![alt text](screenshoot/part7/1.11_ws22.png)
![alt text](screenshoot/part7/1.12_r1.png)

## Part 8. Qo'shimcha ravishda. **SSH Tunnels** bilan tanishish
**== Topshiriq ==** 


##### r2-da 7-qismdagi qoidalar bilan xavfsizlik devorini ishga tushiring.

![alt text](screenshoot/part8/1.1_r2.png)

##### **Apache** veb-serverini ws22-da faqat localhost-da ishga tushiring (ya'ni */etc/apache2/ports.conf* faylida o'zgartiring. `Listen 80` mahalliy `Listen localhost:80`).
 
![alt text](screenshoot/part8/1.2_ws22.png)
![alt text](screenshoot/part8/1.2_ws22_2.png)

##### ws21-dan ws22-da veb-serverga kirish uchun ws21-dan ws22-ga mahalliy TCP yo'naltirishdan foydalaning.
![alt text](screenshoot/part8/1.3_ws21.png)
ssh -L 8080:127.0.0.1:80 ws22@10.20.0.20 - mana shu buyruq yordamida ishlatdim

##### ws11-dan ws22-dagi veb-serverga kirish uchun ws11-dan ws22-ga masofaviy TCP-ni yo'naltirishdan foydalaning.

![alt text](screenshoot/part8/1.4_ws11.png)

##### Ulanish avvalgi ikkala bosqichda ham ishlaganligini tekshirish uchun ikkinchi terminalga o'ting (masalan, Alt + F2 tugmalari yordamida) va buyruqni bajaring:
`telnet 127.0.0.1 [локальный порт]`

![alt text](screenshoot/part8/1.5_ws11andWs21.png)
