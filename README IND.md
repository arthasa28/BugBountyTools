# 🕵️ **A-to-Z Bug Bounty Hunting Tools** [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Daftar pilihan alat (tools) yang digunakan oleh para Bug Bounty hunter dan peneliti keamanan untuk menguji aplikasi web, API, aplikasi seluler, aplikasi cloud, dan infrastruktur jaringan. Alat-alat ini membantu dalam proses pengintaian (reconnaissance), pemindaian, fuzzing, eksploitasi, dan pelaporan kerentanan.

---

## 📌 Daftar Isi  
- [Pengintaian (Reconnaissance)](#-pengintaian-reconnaissance)
- [Enumerasi Subdomain](#-enumerasi-subdomain)
- [Pengujian Aplikasi Web](#-pengujian-aplikasi-web)
- [Pengujian Keamanan API](#-pengujian-keamanan-api)
- [Pengujian Keamanan Aplikasi Seluler](#-pengujian-keamanan-aplikasi-seluler)
- [Pengujian Keamanan Cloud](#-pengujian-keamanan-cloud)
- [Pengujian Keamanan Jaringan](#-pengujian-keamanan-jaringan)
- [Pemindai Kerentanan (Vulnerability Scanners)](#-pemindai-kerentanan-vulnerability-scanners)
- [Alat Fuzzing](#-alat-fuzzing)
- [Alat Eksploitasi](#-alat-eksploitasi)
- [Pelaporan & Otomatisasi](#-pelaporan--otomatisasi)

---

## 🔍 Pengintaian (Reconnaissance)  

Alat untuk mengumpulkan informasi publik tentang target.
- **[Amass](https://github.com/owasp-amass/amass)** - Pengintaian mendalam dan enumerasi DNS    
- **[Assetfinder](https://github.com/tomnomnom/assetfinder)** - Mencari domain terkait  
- **[Hakrawler](https://github.com/hakluke/hakrawler)** - Menelusuri (crawl) aplikasi web untuk mencari endpoint  
- **[Gauplus](https://github.com/bp0lr/gauplus)** - Mengambil URL dari berbagai sumber  
- **[Waybackurls](https://github.com/tomnomnom/waybackurls)** - Mengambil URL dari Wayback Machine  
- **[Katana](https://github.com/projectdiscovery/katana)** - Crawler web tingkat lanjut  
- **[Findomain](https://github.com/Findomain/Findomain)** - Penemuan domain yang cepat
- **[ParamSpider](https://github.com/devanshbatham/ParamSpider)** - Menambang URL dari arsip web untuk bug hunting/fuzzing/penyelidikan lebih lanjut

---

## 🌐 Enumerasi Subdomain  

Sangat penting untuk memetakan permukaan serangan (attack surface) sebuah aplikasi.  

- **[Subfinder](https://github.com/projectdiscovery/subfinder)** - Penemuan subdomain secara pasif
- **[Sublist3r](https://github.com/aboul3la/Sublist3r)** - Enumerasi subdomain menggunakan berbagai sumber  
- **[Knockpy](https://github.com/guelfoweb/knock)** - Penemuan subdomain menggunakan serangan kamus (dictionary attack)  
- **[Chaos](https://github.com/projectdiscovery/chaos-client)** - Menemukan subdomain bug bounty dari Chaos DB  

---

## 🛠 Pengujian Aplikasi Web  

Alat untuk menguji kerentanan keamanan pada aplikasi web.  

- **[Burp Suite](https://portswigger.net/burp)** - Kerangka kerja pengujian keamanan web  
- **[OWASP ZAP](https://www.zaproxy.org/)** - Pemindai aplikasi web sumber terbuka  
- **[SQLmap](https://github.com/sqlmapproject/sqlmap)** - Alat injeksi SQL otomatis  
- **[XSStrike](https://github.com/s0md3v/XSStrike)** - Pemindai XSS tingkat lanjut  
- **[Nuclei](https://github.com/projectdiscovery/nuclei)** - Pemindai kerentanan cepat menggunakan templat khusus  
- **[Kxss](https://github.com/Emoe/kxss)** - Mendeteksi kerentanan cross-site scripting (XSS)  
- **[CRLFuzz](https://github.com/dwisiswant0/crlfuzz)** - Mendeteksi kerentanan injeksi CRLF  

---

## 🔌 Pengujian Keamanan API  

Alat untuk menguji API REST, GraphQL, dan SOAP.  

- **[Postman](https://www.postman.com/)** - Pengujian API dan riset keamanan  
- **[GraphQLmap](https://github.com/swisskyrepo/GraphQLmap)** - Pengujian keamanan GraphQL otomatis  
- **[NoSQLMap](https://github.com/codingo/NoSQLMap)** - Mendeteksi dan mengeksploitasi kerentanan injeksi NoSQL  
- **[JWT_Tool](https://github.com/ticarpi/jwt_tool)** - Memanipulasi dan menguji token JWT  
- **[Kiterunner](https://github.com/assetnote/kiterunner)** - Brute-force endpoint API  

---

## 📱 Pengujian Keamanan Aplikasi Seluler  

Alat untuk menguji aplikasi Android dan iOS.  

- **[MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF)** - Kerangka kerja pengujian keamanan seluler  
- **[Frida](https://frida.re/)** - Toolkit instrumentasi dinamis untuk manipulasi runtime  
- **[Objection](https://github.com/sensepost/objection)** - Toolkit penilaian keamanan seluler saat runtime  
- **[APKTool](https://github.com/iBotPeaches/Apktool)** - Melakukan reverse engineering pada aplikasi Android  
- **[Dex2Jar](https://github.com/pxb1988/dex2jar)** - Mengonversi file Android DEX ke JAR  

---

## ☁ Pengujian Keamanan Cloud  

Alat untuk menguji AWS, Azure, GCP, dan platform cloud lainnya.  

- **[CloudBrute](https://github.com/0xsha/CloudBrute)** - Penemuan aset cloud  
- **[Pacu](https://github.com/RhinoSecurityLabs/pacu)** - Toolkit pengujian penetrasi AWS  
- **[CloudMapper](https://github.com/duo-labs/cloudmapper)** - Visualisasi aset dan izin cloud  
- **[ScoutSuite](https://github.com/nccgroup/ScoutSuite)** - Alat audit keamanan multi-cloud  

---

## 🌍 Pengujian Keamanan Jaringan  

Alat untuk menilai kerentanan keamanan jaringan.  

- **[Nmap](https://nmap.org/)** - Pemindaian jaringan dan fingerprinting  
- **[Masscan](https://github.com/robertdavidgraham/masscan)** - Pemindaian jaringan yang sangat cepat  
- **[Shodan](https://www.shodan.io/)** - Pengintaian jaringan di seluruh internet  
- **[RustScan](https://github.com/RustScan/RustScan)** - Pemindaian port jaringan yang cepat  
- **[Zmap](https://github.com/zmap/zmap)** - Pemindai jaringan skala besar  
- **[NetFuzzer](https://github.com/0xKayala/NetFuzzer)** - Alat penilaian keamanan jaringan yang komprehensif  

---

## 🔎 Pemindai Kerentanan (Vulnerability Scanners)  

Alat otomatis untuk mengidentifikasi kerentanan.  

- **[NucleiFuzzer](https://github.com/0xKayala/NucleiFuzzer)** - Alat otomatisasi yang kuat untuk pemindaian kerentanan web  
- **[Nessus](https://www.tenable.com/products/nessus)** - Pemindai kerentanan komersial  
- **[OpenVAS](https://www.openvas.org/)** - Pemindai kerentanan sumber terbuka  
- **[Nikto](https://github.com/sullo/nikto)** - Pemindai kerentanan server web  
- **[WhatWeb](https://github.com/urbanadventurer/WhatWeb)** - Mendeteksi teknologi web dan kerentanan  

---

## 🧪 Alat Fuzzing  

Alat untuk melakukan fuzzing pada aplikasi web dan API.  

- **[ffuf](https://github.com/ffuf/ffuf)** - Fuzzing web yang cepat  
- **[wfuzz](https://github.com/xmendez/wfuzz)** - Fuzzing aplikasi web  
- **[Dirsearch](https://github.com/maurosoria/dirsearch)** - Brute-force direktori  
- **[Gobuster](https://github.com/OJ/gobuster)** - Brute-force direktori dan DNS  

---

## 💥 Alat Eksploitasi  

Alat untuk mengeksploitasi kerentanan yang ditemukan.  

- **[Commix](https://github.com/commixproject/commix)** - Alat eksploitasi injeksi perintah OS otomatis All-in-One  
- **[Dalfox](https://github.com/hahwul/dalfox)** - Pemindai XSS sumber terbuka yang berfokus pada otomatisasi  
- **[Metasploit](https://github.com/rapid7/metasploit-framework)** - Kerangka kerja eksploitasi  
- **[Xsploit](https://github.com/BlackArch/blackarch/tree/master/exploits/xsploit)** - Otomatisasi eksploit  
- **[RouterSploit](https://github.com/threat9/routersploit)** - Mengeksploitasi router dan perangkat IoT  

---

## 📋 Pelaporan & Otomatisasi  

Alat untuk otomatisasi pengintaian dan pelaporan kerentanan.  

- **[Bugcrowd Templates](https://github.com/bugcrowd/vulnerability-rating-taxonomy)** - Templat pelaporan  
- **[HackerOne Templates](https://github.com/Hacker0x01/hacker101)** - Panduan pelaporan  
- **[ReconFTW](https://github.com/six2dez/reconftw)** - Alat pengintaian otomatis  
- **[BountyIt](https://github.com/bassammaged/BountyIt)** - Otomatisasi bug bounty  

---

## 📢 Kontribusi  

Jika Anda memiliki saran alat tambahan, jangan ragu untuk mengirimkan pull request!  

---

## 📜 Lisensi  

Proyek ini dilisensikan di bawah [MIT License](LICENSE).
