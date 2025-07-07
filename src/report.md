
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


`-` Keling, statik marshrutlash yordamida ikkita mashinani qanday ulashni aniqlaylik.

**== Topshiriq ==**

##### Ikkita virtual mashinani ishga tushiring (keyingi o‘rinlarda — **ws1** va **ws2**).

##### Mavjud tarmoq interfeyslarini ko'rish uchun `ip a` buyrug'idan foydalaning.
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotni joylashtiring. 
##### Ikkala mashinada ham ichki tarmoqqa mos keladigan tarmoq interfeysini tavsiflang va quyidagi manzillar va niqoblarni belgilang: ws1 - *192.168.100.10*, niqob /16, ws2 - *172.24.116.8*, niqob /12.
- Hisobotda har bir mashina uchun o'zgartirilgan *etc/netplan/00-installer-config.yaml* faylining mazmunini o'z ichiga olgan skrinshotlarni joylashtiring.
##### Tarmoq xizmatini qayta ishga tushirish uchun netplan application buyrug'ini ishga tushiring.
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.

#### 2.1. Statik marshrutni qo'lda qo'shish
##### `ip r add` kabi buyruq yordamida bir mashinadan ikkinchisiga va orqaga statik marshrut qo'shing.
##### Mashinalar orasidagi ulanishni ping qiling.
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.

#### 2.2. Saqlash bilan statik marshrut qo'shish
##### Mashinalarni qayta ishga tushiring.
##### */etc/netplan/00-installer-config.yaml fayli yordamida bir mashinadan ikkinchisiga statik marshrut qo'shing.*
- Hisobotda o'zgartirilgan */etc/netplan/00-installer-config.yaml* faylining mazmunini o'z ichiga olgan skrinshotni joylashtiring.
##### Mashinalar orasidagi ulanishni ping qiling.
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.

## Part 3. **iperf3** utilitasi 

`-` Endi biz ikkita mashinani ulab olganimizdan so’ng, menga javob bering: mashinalar o'rtasida ma'lumot uzatishda eng muhimi nima? 

`-` Ulanish tezligi? 

`-` To’ppa-to'g'ri. Biz buni **iperf3** utilitasi yordamida tekshiramiz.

**== Topshiriq ==**

*Ushbu topshiriqda 2 Qismdagi ws1 va ws2 virtual mashinalaridan foydalaniladi*

#### 3.1. Ulanish tezligi
##### O'zgartiring va hisobotga yozing: 8 Mbit / s dan MB / s ga, 100 MB / s dan Kbit ga, 1 Gbit / s dan Mbps ga.

#### 3.2. iperf3 utilitasi 
##### Ws1 va ws2 o'rtasidagi ulanish tezligini o'lchang.
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.

## Part 4. Tarmoqli ekran

`-` Mashinalarni ulagandan so'ng, biz quyidagi vazifaga duch kelamiz: ulanish orqali o'tadigan ma’lumotlarni boshqarish. Bu maqsadda tarmoq ekranlari qo'llaniladi.

**== Topshiriq ==**

*Ishbu topshiriqda 2-qismdagi ws1 va ws2 virtual mashinalaridan foydalanadi*

#### 4.1. iptables utilitasi*
##### ws1 va ws2 da fayrvolni imitatsiya qiluvchi */etc/firewall.sh* faylini yarating:
```shell
#!/bin/sh

# “filter” (по умолчанию) jadvalida barcha qoidalarni o’chirish.
iptables -F
iptables -X
```
##### Faylga ketma-ket quyidagi qoidalarni qo’shish kerak:
##### 1) ws1 da boshida taqiqlovchi qoida va oxirida ruxsat berish qoidasi yozilgan strategiyani qo'llang (bu 4 va 5 ndlarga tegishli).
##### 2) ws2 da ruxsat beruvchi qoida boshida va taqiqlovchi qoida oxirida yoziladigan strategiyani qo'llang (bu 4 va bandlarga tegishli).
##### 3) 22 (ssh) va 80 (http) portlari uchun mashinalarda ochiq kirish.
##### 4) *Echo reply* taqiqlash (mashina "ping" qilmasligi kerak, ya’ni OUTPUT bloklanishi kerak).
##### 5) *Echo reply* ruxsat bering (mashina ping qilishi kerak).
- Hisobotda har bir mashina uchun */etc/firewall* faylining mazmuni bilan skrinshotlarni joylashtiring.
##### Fayllarni ikkala mashinada `chmod +x /etc/firewall.sh` va `/etc/firewall.sh` buyruqlari bilan ishga tushiring.
- Hisobotda ikkala faylning ishga tushirilishining skrinshotlarini joylashtiring.
- Hisobotingizda birinchi va ikkinchi fayllarda qo'llanilgan strategiyalar o'rtasidagi farqni tasvirlab bering.

#### 4.2. nmap utilitasi
##### **ping** qilmaydigan mashinani topish uchun ping buyrug'idan foydalaning, so'ngra **nmap** yordam dasturidan mashina xosti ishlayotganligini ko'rsating.
*Tekshiring: nmap chiqishi shunday deyishi kerak: `Host is up`*.
- Hisobotda foydalanilgan **ping** va **nmap** buyruqlarining chaqiruvi va chiqishi bilan skrinshotlarni qo'shing.

##### Virtual mashina tasvirlari qoldiqlarini saqlang
**P.S. Hech qanday holatda Git-ga damplarni saqlamang!**

## Part 5. Tarmoqning static marshrutizatsiyasi

`-` Hozirgacha biz faqat ikkita mashinani uladik, ammo endi butun tarmoqni statik marshrutlash vaqti keldi.

**== Topshiriq ==**

Tarmoq: \
![part5_network](misc/images/part5_network.png)

##### Beshta virtual mashinani ko’taring (3 ta ishchi stansiya (ws11, ws21, ws22) va 2 ta router (r1, r2)).

#### 5.1. Mashina adreslarini sozlash

##### Rasmdagi tarmoqqa muvofiq *etc/netplan/00-installer-config.yaml* da mashina konfiguratsiyasini sozlang.
- Hisobotda har bir mashina uchun *etc/netplan/00-installer-config.yaml* faylining mazmuni bilan skrinshotlarni joylashtiring.
##### Tarmoq xizmatini qayta ishga tushiring. Agar xato bo'lmasa, mashina manzili to'g'ri o'rnatilganligini tekshirish uchun `ip -4 a` buyrug'idan foydalaning. Shuningdek, ws22 ni ws21 dan ping qiling. Xuddi shunday, ws11 dan ping r1.
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.

#### 5.2. IP -manzillarning yo’naltirilishini yoqish

##### IP yo'qishni ishlatish uchun marshrutizatorlarda buyruqni bajaring:
`sysctl -w net.ipv4.ip_forward=1`
*Bunday yondashuvda qayta yo’naltirish tizimni qayta yuklagandan so’ng ishlamaydi.*
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan ekran tasvirini joylang.
##### */etc/sysctl.conf* faylini oching va unga quyidagi qatorni qo'shing:
`net.ipv4.ip_forward = 1`
*Ushbu yondashuvdan foydalanilganda, IP-qayta yo’naltirish doimiy ravishda yoqilgan.*
- Hisobotda o'zgartirilgan */etc/ysctl.conf.* faylining mazmunini o'z ichiga olgan skrinshotni.

#### 5.3.  marshrutni sozlash

Shlyuzni qo'shgandan so'ng `ip r` buyrug'ining chiqishing namunasi:
```
default via 10.10.0.1 dev eth0 
10.10.0.0/18 dev eth0 proto kernel scope link src 10.10.0.2
```
##### Ish stantsiyalari uchun  marshrutni (shlyuz) sozlang. Buni amalga oshirish uchun konfiguratsiya faylida yo'riqnoma IP-dan oldin default tni qo'shing.
- Hisobotda *etc/netplan/00-installer-config.yaml* faylining mazmunini o'z ichiga olgan skrinshotni joylashtiring;
##### `ip r` ni chaqiring va marshrutlash jadvalida marshrut qo'shilganligini ko'rsating.
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.
##### ws11 dan ping router r2 va ping qabul qilinayotganini r2 ko'rsating. Buning uchun buyruqdan foydalaning:
`tcpdump -tn -i eth0`
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.

#### 5.4. Statik marshrutlarni qo’shish

##### Konfiguratsiya faylida r1 va r2 marshrutizatorlariga statik marshrutlarni qo'shing. 10.20.0.0/26 tarmog'iga r1 marshrutiga misol:
```shell
# eth1 tarmoq interfeysi tavsifining oxiriga qo'shing:
`-` to: 10.20.0.0 
via: 10.100.0.12
```
- Hisobotda har bir router uchun o'zgartirilgan *etc/netplan/00-installer-config.yaml* faylining mazmunini o'z ichiga olgan skrinshotlarni joylashtiring.
##### `ip r` ni chaqiring va ikkala routerda marshrutlar bilan jadvallarni ko'rsating. r1 dagi jadval misoli:
```
10.100.0.0/16 dev eth1 proto kernel scope link src 10.100.0.11
10.20.0.0/26 via 10.100.0.12 dev eth1
10.10.0.0/18 dev eth0 proto kernel scope link src 10.10.0.1
```
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.
##### ws11 da quyidagi buyruqlarini ishga tushiring:
`ip r list 10.10.0.0/[tarmoq niqobi] va ip r list 0.0.0.0/0`
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotni joylashtiring; 
- Hisobotda nima uchun 10.10.0.0/\[tarmoq niqobi\] manzili uchun 0.0.0.0/0 dan boshqa marshrut tanlanganligini tushuntiring, garchi u  marshrut ostida bo'lsa-da.

#### 5.5. Marshrutizatorlar ro’yxatini qurish

Shlyuz qo'shgandan so'ng **traceroute** utilitasining chiqishi misoli:
```
1 10.10.0.1 0 ms 1 ms 0 ms 
2 10.100.0.12 1 ms 0 ms 1 ms 
3 10.20.0.10 12 ms 1 ms 3 ms
```
##### r1-da damp buyrug'ini ishga tushiring:
`tcpdump -tnv -i eth0`
##### Traceroute utilitasidan foydalanib, ws11 dan ws21 gacha bo'lgan yo'lda marshrutizatorlar ro'yxatini tuzing.
- Hisobotda foydalanilgan buyruqlar (tcpdump va traceroute) chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring; 
- Hisobotda, r1 bo'yicha chiqindixonadan olingan natijaga asoslanib, **traceroute** yordamida yo'l qurilishi qanday ishlashi printsipini tushuntiring.

#### 5.6. Marshrutlash uchun ICMP protokolidan foydalanish
##### Buyruq yordamida eth0 orqali o'tayotgan tarmoq trafigini ushlab turish uchun r1 da ishga tushiring:**
`tcpdump -n -i eth0 icmp`
##### Mavjud bo'lmagan IP bilan (masalan, 10.30.0.111) ws11-dan quyidagi buyruq yordamida ping yuboring :
`ping -c 1 10.30.0.111`
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.

##### Virtual mashinalarning rasmlarini saqlang.
**P.S. Hech qanday holatda Git-ga axlatlarni saqlamang!**

## Part 6. DHCP yordamida IP ni dinamik sozlash

`-` Bizning keyingi qadamimiz siz allaqachon bilgan **DHCP** xizmati bilan ko'proq tanishish bo'ladi.

**== Topshiriq ==**

*Ushbu topshiriqda 5-qismdagi virtual mashinalardan foydalanadi.*

##### r2 uchun */etc/dhcp/dhcpd.conf* faylida **DHCP** xizmati konfiguratsiyasini sozlang:** 
##### 1) router manzilini, DNS serverini va ichki tarmoq manzilini belgilang. r2 uchun fayl namunasi:
```shell
subnet 10.100.0.0 netmask 255.255.0.0 {}

subnet 10.20.0.0 netmask 255.255.255.192
{
    range 10.20.0.2 10.20.0.50;
    option routers 10.20.0.1;
    option domain-name-servers 10.20.0.1;
}
```
##### 2) *resolv.conf* faylida `nameserver 8.8.8.8` ni yozing.
- Hisobotda o'zgartirilgan fayllarning mazmuni bilan skrinshotlarni joylashtiring.
##### `systemctl restart isc-dhcp-serve`r buyrug'i yordamida DHCP xizmatini qayta ishga tushiring. `reboot` orqali ws21 mashinasini qayta ishga tushiring va `ip a` orqali u manzilni olganligini ko'rsating. Shuningdek, ws22 ni ws21 dan ping qiling.
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.

##### Buning uchun ws11 uchun MAC manzilini belgilang, *etc/netplan/00-installer-config.yaml* ga quyidagi qatorlarni qo'shing: `macaddress: 10:10:10:10:10:BA`, `dhcp4: true`.
- Hisobotda o'zgartirilgan faylning mazmunini o'z ichiga olgan skrinshotni joylashtiring *etc/netplan/00-installer-config.yaml.*
##### r1 uchun sozlash r2 ga o'xshaydi, lekin MAC manziliga (ws11) qat'iy bog'langan manzillarni bering.
##### Shunga o'xshash testlarni o'tkazing.
- Hisobotda ushbu elementni r2 uchun sozlama bilan bir xil tarzda tavsiflang.
##### ws21 dan IP manzil yangilanishini so'rang.
- Hisobotda yangilanishdan oldin va keyin IP skrinshotlarini kiriting.
- Hisobotda ushbu nuqtada qaysi **DHCP** server parametrlaridan foydalanganingizni tasvirlab bering.

##### Virtual mashinalarning dampalarini saqlang.
**P.S. Hech qanday holatda Git-ga axlatlarni saqlamang!**

## Part 7. NAT
`-` Va nihoyat, pirojnoe ustidagi krem sifatida men sizga manzilni o'zgartirish mexanizmi haqida gapirib beraman.

**== Topshiriq ==**

*Ushbu topshiriq 5-qismdagi virtual mashinalardan foydalanadi.*
##### ws22 va r1 da */etc/apache2/ports.conf* faylida `Listen 80` qatorini `Listen 0.0.0.0:80` ga o'zgartiring, ya'ni Apache2 serverini hammaga ochiq qiling.
- Hisobotga o‘zgartirilgan fayl tarkibini aks ettiruvchi skrinshotni joylang.
##### ws22 va r1 da `service apache2 start` buyrug’I bilan Apache veb-serverini sihga tushiring.
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.
##### r2-da 4-qismdagi Faervolga o'xshash tarzda yaratilgan Faervolga quyidagi qoidalarni qo'shing:
##### 1) filter jadvalidagi qoidalarni olib tashlash - `iptables -F`;
##### 2) "NAT" jadvalidagi qoidalarni o'chirish - `iptables -F -t nat`;
##### 3) Barcha yo'naltirilgan paketlarni tashlang - `iptables --policy FORWARD DROP`.
##### Faylni 4-qismdagi kabi ishga tushiring.
##### `ping` buyrug'i bilan ws22 va r1 o'rtasidagi ulanishni tekshiring.
*Ushbu qoidalar bilan faylni ishga tushirganda, ws22 r1 bilan ping qilmasligi kerak.*
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring. 
##### Faylga yana bitta qoidani qo’shing:
##### 4) Barcha ICMP protokol paketlarini marshrutlashga ruxsat bering.
##### Faylni 4-qismdagi kabi ishga tushiring.
##### Ping buyrug'i bilan ws22 va r1 o'rtasidagi ulanishni tekshiring.
*Ushbu qoidalar bilan faylni ishga tushirganda, ws22 r1 bilan ping qilishi kerak.*
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.
##### Faylga yana ikkita qoida qo'shing:
##### 5) **SNAT** yoqing, ya'ni r2 orqasida joylashgan mahalliy tarmoqdan barcha mahalliy IP-larni maskalash (5-qismdagi belgilarga muvofiq - tarmoq 10.20.0.0).
*Maslahat: Ichki paketlarni, shuningdek o'rnatilgan ulanishga ega tashqi paketlarni yo'naltirish haqida o'ylash kerak.*
##### 6) R2 mashinasining 8080-portida **DNAT** yoqing va tarmoqdan tashqaridan ws22-da ishlaydigan Apache veb-serveriga kirishni qo'shing.
*Maslahat: siz ulanishga harakat qilganingizda, ws22 va 80 port uchun mo'ljallangan yangi TCP ulanishi paydo bo'lishini hisobga olish kerak.*
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.
##### Faylni 4-qismdagi kabi ishga tushiring.
*Sinovdan oldin VirtualBox-da, agar u yoqilgan bo'lsa, NAT tarmoq interfeysini (uning mavjudligini `ip a` buyrug'i yordamida tekshirish mumkin) o'chirib qo'yish tavsiya etiladi.*
##### **SNAT** uchun TCP ulanishini tekshiring: buning uchun ws22 dan r1-dagi Apache serveriga buyruq bilan ulaning: `telnet [manzil] [port]`
##### **DNAT** uchun TCP ulanishini tekshiring: buning uchun r1 dan ws22 dagi Apache serveriga telnet buyrug'i yordamida ulaning (r2 manzili va 8080 portidan foydalaning).
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.

##### Virtual mashinalarning damplarini saqlang.
**P.S. Hech qanday holatda Git-ga axlatlarni saqlamang!**

## Part 8. Qo'shimcha ravishda. **SSH Tunnels** bilan tanishish

`-` Menda hammasi shu. Senda yana biron savol bormi?

`-` Ha, yana bir narsa haqida so'ramoqchi edim. Ishda kompaniyamning o‘quv loyihalari borligini kutilmaganda eshitdim. Tafsilotlarni bilmayman, lekin men, albatta, ko'rib chiqmoqchiman ... Balki foydali bo'ladi. 

`-` Haqiqatan ham qiziq, lekin bu borada sizga qanday yordam bera olaman? 

`-` Gap shundaki, ushbu loyihalarga erishish uchun siz yopiq tarmoqqa kirish huquqiga ega bo'lishingiz kerak. Bu haqda biror narsa tavsiya qila olasizmi?

`-` Albatta, berasiz... Bu yordam berishiga yuz foiz ishonchim komil emas, lekin sizga SSH tunnellari bu haqda aytib bera olaman.

**== Topshiriq ==** 

*Ushbu topshiriq 5-qismdagi virtual mashinalardan foydalanadi.*

##### r2-da 7-qismdagi qoidalar bilan xavfsizlik devorini ishga tushiring.
##### **Apache** veb-serverini ws22-da faqat localhost-da ishga tushiring (ya'ni */etc/apache2/ports.conf* faylida o'zgartiring. `Listen 80` mahalliy `Listen localhost:80`).
##### ws21-dan ws22-da veb-serverga kirish uchun ws21-dan 
## Part 1. **ipcalc** vositasi

`-` Shunday qilib, keling, IP-manzillar bilan tanishish orqali ajoyib tarmoqlar olamiga kirishni boshlaylik. Buning uchun biz **ipcalc** vositasidan foydalanamiz. 

**== Topshiriq ==**

##### Virtual mashinani ko'taring (keyingi o'rinlarda ws1 deb yuritiladi)

#### 1.1. Tarmoqlar va niqoblar

##### Aniqla va hisobotga yozib qo’y:

##### 1) Tarmoq manzili *192.167.38.54/13*
##### 2) 255.255.255.0 niqobini prefiks va ikkilik yozuvga, */15* ni oddiy va ikkilik belgilarga aylantirish, *11111111.11111111.11111111.11110000* oddiy va prefiksda
##### 3) */8, 11111111.11111111.00000000.00000000, 255.255.254.0* va */4* niqoblarida *12.167.38.4* tarmog'idagi minimal va maksimal xost*

#### 1.2. localhost
##### Quyidagi IP manzillari bilan localhost-da ishlayotgan dastur bilan bog'lanish mumkinligini aniqlang va hisobotga yozing: *194.34.23.100, 127.0.0.2, 127.1.0.1, 128.0.0.1*

#### 1.3. Tarmoqlar diapazonlari va segmentlari  
##### Aniqlang va hisobotga yozing:  
##### 1) Quyidagi IP-lardan qaysilarini jamoat (ommaviy) sifatida, qaysilarini esa faqat shaxsiy sifatida ishlatish mumkin: *10.0.0.45*, *134.43.0.2*, *192.168.4.2*, *172.20.250.4*, *172.0.2.1*, *192.172.0.1*, *172.68.0.2*, *172.16.255.255*, *10.10.10.10*, *192.169.168.1*  
##### 2) *10.10.0.0/18* tarmog‘ida quyidagi IP-manzillardan qaysilari shlyuz manzili bo‘lishi mumkin: *10.0.0.1*, *10.10.0.2*, *10.10.10.10*, *10.10.100.1*, *10.10.1.255*  

## Part 2. Ikki mashina o'rtasida statik marshrutizatsiya

`-` Keling, statik marshrutlash yordamida ikkita mashinani qanday ulashni aniqlaylik.

**== Topshiriq ==**

##### Ikkita virtual mashinani ishga tushiring (keyingi o‘rinlarda — **ws1** va **ws2**).

##### Mavjud tarmoq interfeyslarini ko'rish uchun `ip a` buyrug'idan foydalaning.
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotni joylashtiring. 
##### Ikkala mashinada ham ichki tarmoqqa mos keladigan tarmoq interfeysini tavsiflang va quyidagi manzillar va niqoblarni belgilang: ws1 - *192.168.100.10*, niqob /16, ws2 - *172.24.116.8*, niqob /12.
- Hisobotda har bir mashina uchun o'zgartirilgan *etc/netplan/00-installer-config.yaml* faylining mazmunini o'z ichiga olgan skrinshotlarni joylashtiring.
##### Tarmoq xizmatini qayta ishga tushirish uchun netplan application buyrug'ini ishga tushiring.
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.

#### 2.1. Statik marshrutni qo'lda qo'shish
##### `ip r add` kabi buyruq yordamida bir mashinadan ikkinchisiga va orqaga statik marshrut qo'shing.
##### Mashinalar orasidagi ulanishni ping qiling.
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.

#### 2.2. Saqlash bilan statik marshrut qo'shish
##### Mashinalarni qayta ishga tushiring.
##### */etc/netplan/00-installer-config.yaml fayli yordamida bir mashinadan ikkinchisiga statik marshrut qo'shing.*
- Hisobotda o'zgartirilgan */etc/netplan/00-installer-config.yaml* faylining mazmunini o'z ichiga olgan skrinshotni joylashtiring.
##### Mashinalar orasidagi ulanishni ping qiling.
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.

## Part 3. **iperf3** utilitasi 

`-` Endi biz ikkita mashinani ulab olganimizdan so’ng, menga javob bering: mashinalar o'rtasida ma'lumot uzatishda eng muhimi nima? 

`-` Ulanish tezligi? 

`-` To’ppa-to'g'ri. Biz buni **iperf3** utilitasi yordamida tekshiramiz.

**== Topshiriq ==**

*Ushbu topshiriqda 2 Qismdagi ws1 va ws2 virtual mashinalaridan foydalaniladi*

#### 3.1. Ulanish tezligi
##### O'zgartiring va hisobotga yozing: 8 Mbit / s dan MB / s ga, 100 MB / s dan Kbit ga, 1 Gbit / s dan Mbps ga.

#### 3.2. iperf3 utilitasi 
##### Ws1 va ws2 o'rtasidagi ulanish tezligini o'lchang.
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.

## Part 4. Tarmoqli ekran

`-` Mashinalarni ulagandan so'ng, biz quyidagi vazifaga duch kelamiz: ulanish orqali o'tadigan ma’lumotlarni boshqarish. Bu maqsadda tarmoq ekranlari qo'llaniladi.

**== Topshiriq ==**

*Ishbu topshiriqda 2-qismdagi ws1 va ws2 virtual mashinalaridan foydalanadi*

#### 4.1. iptables utilitasi*
##### ws1 va ws2 da fayrvolni imitatsiya qiluvchi */etc/firewall.sh* faylini yarating:
```shell
#!/bin/sh

# “filter” (по умолчанию) jadvalida barcha qoidalarni o’chirish.
iptables -F
iptables -X
```
##### Faylga ketma-ket quyidagi qoidalarni qo’shish kerak:
##### 1) ws1 da boshida taqiqlovchi qoida va oxirida ruxsat berish qoidasi yozilgan strategiyani qo'llang (bu 4 va 5 ndlarga tegishli).
##### 2) ws2 da ruxsat beruvchi qoida boshida va taqiqlovchi qoida oxirida yoziladigan strategiyani qo'llang (bu 4 va bandlarga tegishli).
##### 3) 22 (ssh) va 80 (http) portlari uchun mashinalarda ochiq kirish.
##### 4) *Echo reply* taqiqlash (mashina "ping" qilmasligi kerak, ya’ni OUTPUT bloklanishi kerak).
##### 5) *Echo reply* ruxsat bering (mashina ping qilishi kerak).
- Hisobotda har bir mashina uchun */etc/firewall* faylining mazmuni bilan skrinshotlarni joylashtiring.
##### Fayllarni ikkala mashinada `chmod +x /etc/firewall.sh` va `/etc/firewall.sh` buyruqlari bilan ishga tushiring.
- Hisobotda ikkala faylning ishga tushirilishining skrinshotlarini joylashtiring.
- Hisobotingizda birinchi va ikkinchi fayllarda qo'llanilgan strategiyalar o'rtasidagi farqni tasvirlab bering.

#### 4.2. nmap utilitasi
##### **ping** qilmaydigan mashinani topish uchun ping buyrug'idan foydalaning, so'ngra **nmap** yordam dasturidan mashina xosti ishlayotganligini ko'rsating.
*Tekshiring: nmap chiqishi shunday deyishi kerak: `Host is up`*.
- Hisobotda foydalanilgan **ping** va **nmap** buyruqlarining chaqiruvi va chiqishi bilan skrinshotlarni qo'shing.

##### Virtual mashina tasvirlari qoldiqlarini saqlang
**P.S. Hech qanday holatda Git-ga damplarni saqlamang!**

## Part 5. Tarmoqning static marshrutizatsiyasi

`-` Hozirgacha biz faqat ikkita mashinani uladik, ammo endi butun tarmoqni statik marshrutlash vaqti keldi.

**== Topshiriq ==**

Tarmoq: \
![part5_network](misc/images/part5_network.png)

##### Beshta virtual mashinani ko’taring (3 ta ishchi stansiya (ws11, ws21, ws22) va 2 ta router (r1, r2)).

#### 5.1. Mashina adreslarini sozlash

##### Rasmdagi tarmoqqa muvofiq *etc/netplan/00-installer-config.yaml* da mashina konfiguratsiyasini sozlang.
- Hisobotda har bir mashina uchun *etc/netplan/00-installer-config.yaml* faylining mazmuni bilan skrinshotlarni joylashtiring.
##### Tarmoq xizmatini qayta ishga tushiring. Agar xato bo'lmasa, mashina manzili to'g'ri o'rnatilganligini tekshirish uchun `ip -4 a` buyrug'idan foydalaning. Shuningdek, ws22 ni ws21 dan ping qiling. Xuddi shunday, ws11 dan ping r1.
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.

#### 5.2. IP -manzillarning yo’naltirilishini yoqish

##### IP yo'qishni ishlatish uchun marshrutizatorlarda buyruqni bajaring:
`sysctl -w net.ipv4.ip_forward=1`
*Bunday yondashuvda qayta yo’naltirish tizimni qayta yuklagandan so’ng ishlamaydi.*
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan ekran tasvirini joylang.
##### */etc/sysctl.conf* faylini oching va unga quyidagi qatorni qo'shing:
`net.ipv4.ip_forward = 1`
*Ushbu yondashuvdan foydalanilganda, IP-qayta yo’naltirish doimiy ravishda yoqilgan.*
- Hisobotda o'zgartirilgan */etc/ysctl.conf.* faylining mazmunini o'z ichiga olgan skrinshotni.

#### 5.3.  marshrutni sozlash

Shlyuzni qo'shgandan so'ng `ip r` buyrug'ining chiqishing namunasi:
```
default via 10.10.0.1 dev eth0 
10.10.0.0/18 dev eth0 proto kernel scope link src 10.10.0.2
```
##### Ish stantsiyalari uchun  marshrutni (shlyuz) sozlang. Buni amalga oshirish uchun konfiguratsiya faylida yo'riqnoma IP-dan oldin default tni qo'shing.
- Hisobotda *etc/netplan/00-installer-config.yaml* faylining mazmunini o'z ichiga olgan skrinshotni joylashtiring;
##### `ip r` ni chaqiring va marshrutlash jadvalida marshrut qo'shilganligini ko'rsating.
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.
##### ws11 dan ping router r2 va ping qabul qilinayotganini r2 ko'rsating. Buning uchun buyruqdan foydalaning:
`tcpdump -tn -i eth0`
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.

#### 5.4. Statik marshrutlarni qo’shish

##### Konfiguratsiya faylida r1 va r2 marshrutizatorlariga statik marshrutlarni qo'shing. 10.20.0.0/26 tarmog'iga r1 marshrutiga misol:
```shell
# eth1 tarmoq interfeysi tavsifining oxiriga qo'shing:
`-` to: 10.20.0.0 
via: 10.100.0.12
```
- Hisobotda har bir router uchun o'zgartirilgan *etc/netplan/00-installer-config.yaml* faylining mazmunini o'z ichiga olgan skrinshotlarni joylashtiring.
##### `ip r` ni chaqiring va ikkala routerda marshrutlar bilan jadvallarni ko'rsating. r1 dagi jadval misoli:
```
10.100.0.0/16 dev eth1 proto kernel scope link src 10.100.0.11
10.20.0.0/26 via 10.100.0.12 dev eth1
10.10.0.0/18 dev eth0 proto kernel scope link src 10.10.0.1
```
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.
##### ws11 da quyidagi buyruqlarini ishga tushiring:
`ip r list 10.10.0.0/[tarmoq niqobi] va ip r list 0.0.0.0/0`
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotni joylashtiring; 
- Hisobotda nima uchun 10.10.0.0/\[tarmoq niqobi\] manzili uchun 0.0.0.0/0 dan boshqa marshrut tanlanganligini tushuntiring, garchi u  marshrut ostida bo'lsa-da.

#### 5.5. Marshrutizatorlar ro’yxatini qurish

Shlyuz qo'shgandan so'ng **traceroute** utilitasining chiqishi misoli:
```
1 10.10.0.1 0 ms 1 ms 0 ms 
2 10.100.0.12 1 ms 0 ms 1 ms 
3 10.20.0.10 12 ms 1 ms 3 ms
```
##### r1-da damp buyrug'ini ishga tushiring:
`tcpdump -tnv -i eth0`
##### Traceroute utilitasidan foydalanib, ws11 dan ws21 gacha bo'lgan yo'lda marshrutizatorlar ro'yxatini tuzing.
- Hisobotda foydalanilgan buyruqlar (tcpdump va traceroute) chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring; 
- Hisobotda, r1 bo'yicha chiqindixonadan olingan natijaga asoslanib, **traceroute** yordamida yo'l qurilishi qanday ishlashi printsipini tushuntiring.

#### 5.6. Marshrutlash uchun ICMP protokolidan foydalanish
##### Buyruq yordamida eth0 orqali o'tayotgan tarmoq trafigini ushlab turish uchun r1 da ishga tushiring:**
`tcpdump -n -i eth0 icmp`
##### Mavjud bo'lmagan IP bilan (masalan, 10.30.0.111) ws11-dan quyidagi buyruq yordamida ping yuboring :
`ping -c 1 10.30.0.111`
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotni joylashtiring.

##### Virtual mashinalarning rasmlarini saqlang.
**P.S. Hech qanday holatda Git-ga axlatlarni saqlamang!**

## Part 6. DHCP yordamida IP ni dinamik sozlash

`-` Bizning keyingi qadamimiz siz allaqachon bilgan **DHCP** xizmati bilan ko'proq tanishish bo'ladi.

**== Topshiriq ==**

*Ushbu topshiriqda 5-qismdagi virtual mashinalardan foydalanadi.*

##### r2 uchun */etc/dhcp/dhcpd.conf* faylida **DHCP** xizmati konfiguratsiyasini sozlang:** 
##### 1) router manzilini, DNS serverini va ichki tarmoq manzilini belgilang. r2 uchun fayl namunasi:
```shell
subnet 10.100.0.0 netmask 255.255.0.0 {}

subnet 10.20.0.0 netmask 255.255.255.192
{
    range 10.20.0.2 10.20.0.50;
    option routers 10.20.0.1;
    option domain-name-servers 10.20.0.1;
}
```
##### 2) *resolv.conf* faylida `nameserver 8.8.8.8` ni yozing.
- Hisobotda o'zgartirilgan fayllarning mazmuni bilan skrinshotlarni joylashtiring.
##### `systemctl restart isc-dhcp-serve`r buyrug'i yordamida DHCP xizmatini qayta ishga tushiring. `reboot` orqali ws21 mashinasini qayta ishga tushiring va `ip a` orqali u manzilni olganligini ko'rsating. Shuningdek, ws22 ni ws21 dan ping qiling.
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.

##### Buning uchun ws11 uchun MAC manzilini belgilang, *etc/netplan/00-installer-config.yaml* ga quyidagi qatorlarni qo'shing: `macaddress: 10:10:10:10:10:BA`, `dhcp4: true`.
- Hisobotda o'zgartirilgan faylning mazmunini o'z ichiga olgan skrinshotni joylashtiring *etc/netplan/00-installer-config.yaml.*
##### r1 uchun sozlash r2 ga o'xshaydi, lekin MAC manziliga (ws11) qat'iy bog'langan manzillarni bering.
##### Shunga o'xshash testlarni o'tkazing.
- Hisobotda ushbu elementni r2 uchun sozlama bilan bir xil tarzda tavsiflang.
##### ws21 dan IP manzil yangilanishini so'rang.
- Hisobotda yangilanishdan oldin va keyin IP skrinshotlarini kiriting.
- Hisobotda ushbu nuqtada qaysi **DHCP** server parametrlaridan foydalanganingizni tasvirlab bering.

##### Virtual mashinalarning dampalarini saqlang.
**P.S. Hech qanday holatda Git-ga axlatlarni saqlamang!**

## Part 7. NAT
`-` Va nihoyat, pirojnoe ustidagi krem sifatida men sizga manzilni o'zgartirish mexanizmi haqida gapirib beraman.

**== Topshiriq ==**

*Ushbu topshiriq 5-qismdagi virtual mashinalardan foydalanadi.*
##### ws22 va r1 da */etc/apache2/ports.conf* faylida `Listen 80` qatorini `Listen 0.0.0.0:80` ga o'zgartiring, ya'ni Apache2 serverini hammaga ochiq qiling.
- Hisobotga o‘zgartirilgan fayl tarkibini aks ettiruvchi skrinshotni joylang.
##### ws22 va r1 da `service apache2 start` buyrug’I bilan Apache veb-serverini sihga tushiring.
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.
##### r2-da 4-qismdagi Faervolga o'xshash tarzda yaratilgan Faervolga quyidagi qoidalarni qo'shing:
##### 1) filter jadvalidagi qoidalarni olib tashlash - `iptables -F`;
##### 2) "NAT" jadvalidagi qoidalarni o'chirish - `iptables -F -t nat`;
##### 3) Barcha yo'naltirilgan paketlarni tashlang - `iptables --policy FORWARD DROP`.
##### Faylni 4-qismdagi kabi ishga tushiring.
##### `ping` buyrug'i bilan ws22 va r1 o'rtasidagi ulanishni tekshiring.
*Ushbu qoidalar bilan faylni ishga tushirganda, ws22 r1 bilan ping qilmasligi kerak.*
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring. 
##### Faylga yana bitta qoidani qo’shing:
##### 4) Barcha ICMP protokol paketlarini marshrutlashga ruxsat bering.
##### Faylni 4-qismdagi kabi ishga tushiring.
##### Ping buyrug'i bilan ws22 va r1 o'rtasidagi ulanishni tekshiring.
*Ushbu qoidalar bilan faylni ishga tushirganda, ws22 r1 bilan ping qilishi kerak.*
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.
##### Faylga yana ikkita qoida qo'shing:
##### 5) **SNAT** yoqing, ya'ni r2 orqasida joylashgan mahalliy tarmoqdan barcha mahalliy IP-larni maskalash (5-qismdagi belgilarga muvofiq - tarmoq 10.20.0.0).
*Maslahat: Ichki paketlarni, shuningdek o'rnatilgan ulanishga ega tashqi paketlarni yo'naltirish haqida o'ylash kerak.*
##### 6) R2 mashinasining 8080-portida **DNAT** yoqing va tarmoqdan tashqaridan ws22-da ishlaydigan Apache veb-serveriga kirishni qo'shing.
*Maslahat: siz ulanishga harakat qilganingizda, ws22 va 80 port uchun mo'ljallangan yangi TCP ulanishi paydo bo'lishini hisobga olish kerak.*
- Hisobotda foydalanilgan buyruqning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.
##### Faylni 4-qismdagi kabi ishga tushiring.
*Sinovdan oldin VirtualBox-da, agar u yoqilgan bo'lsa, NAT tarmoq interfeysini (uning mavjudligini `ip a` buyrug'i yordamida tekshirish mumkin) o'chirib qo'yish tavsiya etiladi.*
##### **SNAT** uchun TCP ulanishini tekshiring: buning uchun ws22 dan r1-dagi Apache serveriga buyruq bilan ulaning: `telnet [manzil] [port]`
##### **DNAT** uchun TCP ulanishini tekshiring: buning uchun r1 dan ws22 dagi Apache serveriga telnet buyrug'i yordamida ulaning (r2 manzili va 8080 portidan foydalaning).
- Hisobotda foydalanilgan buyruqlarning chaqiruvi va chiqishi bilan skrinshotlarni joylashtiring.

##### Virtual mashinalarning damplarini saqlang.
**P.S. Hech qanday holatda Git-ga axlatlarni saqlamang!**

## Part 8. Qo'shimcha ravishda. **SSH Tunnels** bilan tanishish

`-` Menda hammasi shu. Senda yana biron savol bormi?

`-` Ha, yana bir narsa haqida so'ramoqchi edim. Ishda kompaniyamning o‘quv loyihalari borligini kutilmaganda eshitdim. Tafsilotlarni bilmayman, lekin men, albatta, ko'rib chiqmoqchiman ... Balki foydali bo'ladi. 

`-` Haqiqatan ham qiziq, lekin bu borada sizga qanday yordam bera olaman? 

`-` Gap shundaki, ushbu loyihalarga erishish uchun siz yopiq tarmoqqa kirish huquqiga ega bo'lishingiz kerak. Bu haqda biror narsa tavsiya qila olasizmi?

`-` Albatta, berasiz... Bu yordam berishiga yuz foiz ishonchim komil emas, lekin sizga SSH tunnellari bu haqda aytib bera olaman.

**== Topshiriq ==** 

*Ushbu topshiriq 5-qismdagi virtual mashinalardan foydalanadi.*

##### r2-da 7-qismdagi qoidalar bilan xavfsizlik devorini ishga tushiring.
##### **Apache** veb-serverini ws22-da faqat localhost-da ishga tushiring (ya'ni */etc/apache2/ports.conf* faylida o'zgartiring. `Listen 80` mahalliy `Listen localhost:80`).
##### ws21-dan ws22-da veb-serverga kirish uchun ws21-dan ws22-ga mahalliy TCP yo'naltirishdan foydalaning.
##### ws11-dan ws22-dagi veb-serverga kirish uchun ws11-dan ws22-ga masofaviy TCP-ni yo'naltirishdan foydalaning.
##### Ulanish avvalgi ikkala bosqichda ham ishlaganligini tekshirish uchun ikkinchi terminalga o'ting (masalan, Alt + F2 tugmalari yordamida) va buyruqni bajaring:
`telnet 127.0.0.1 [локальный порт]`
- Hisobotda ushbu to'rtta bandni bajarish uchun zarur bo'lgan buyruqlarni tavsiflang, shuningdek, ularning chaqiruvi va chiqishining skrinshotlarini ilova qiling.

##### Virtual mashinalarning damplarini saqlang.
**P.S. Hech qachon git-ga damplarni saqlamang!**

## Chapter IV

`-` Yordamingiz uchun katta rahmat!

`-` Marhamat! Boshqaruv asoslarini eslab qolish men uchun ham foydali bo'ldi. Men yangi narsalarni o'rganishga va DevOps-ga kirishga qaror qildim.

`-` Voy! Ish topdingizmi? 

`-` Ha, ammo, ko'chib ketishga to’g’ri keladi. Shunday qilib, keyingi safar hamma narsani o'zingiz o'zlashtirishingiz kerak bo'ladi.

`-` Ertami-kechmi baribir boshlashim kerak edi, shuning uchun bu faqat yaxshilikka bo’lsa kerak. Keyin biz sizga albatta qo'ng'iroqlashamiz va muvaffaqiyatlaringiz haqida aytib berasiz! 

`-` Siz esa o’zingizniki bilan!

\> *Sebastyan bilan bir muddat mavhum mavzularda suhbatlashasiz, yoqimli musiqa tinglaysiz va buyurtma bergan ichimlikni tugatasiz, shundan so‘ng xayrlashasiz...*
ws22-ga mahalliy TCP yo'naltirishdan foydalaning.
##### ws11-dan ws22-dagi veb-serverga kirish uchun ws11-dan ws22-ga masofaviy TCP-ni yo'naltirishdan foydalaning.
##### Ulanish avvalgi ikkala bosqichda ham ishlaganligini tekshirish uchun ikkinchi terminalga o'ting (masalan, Alt + F2 tugmalari yordamida) va buyruqni bajaring:
`telnet 127.0.0.1 [локальный порт]`
- Hisobotda ushbu to'rtta bandni bajarish uchun zarur bo'lgan buyruqlarni tavsiflang, shuningdek, ularning chaqiruvi va chiqishining skrinshotlarini ilova qiling.

##### Virtual mashinalarning damplarini saqlang.
**P.S. Hech qachon git-ga damplarni saqlamang!**

## Chapter IV

`-` Yordamingiz uchun katta rahmat!

`-` Marhamat! Boshqaruv asoslarini eslab qolish men uchun ham foydali bo'ldi. Men yangi narsalarni o'rganishga va DevOps-ga kirishga qaror qildim.

`-` Voy! Ish topdingizmi? 

`-` Ha, ammo, ko'chib ketishga to’g’ri keladi. Shunday qilib, keyingi safar hamma narsani o'zingiz o'zlashtirishingiz kerak bo'ladi.

`-` Ertami-kechmi baribir boshlashim kerak edi, shuning uchun bu faqat yaxshilikka bo’lsa kerak. Keyin biz sizga albatta qo'ng'iroqlashamiz va muvaffaqiyatlaringiz haqida aytib berasiz! 

`-` Siz esa o’zingizniki bilan!

\> *Sebastyan bilan bir muddat mavhum mavzularda suhbatlashasiz, yoqimli musiqa tinglaysiz va buyurtma bergan ichimlikni tugatasiz, shundan so‘ng xayrlashasiz...*
