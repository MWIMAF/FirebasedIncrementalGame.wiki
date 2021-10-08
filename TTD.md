# Technical Design Document
Incremental Game
***
## Content History

| Time  | Ver |  Author  | Changes |
| ------------- | ------------- |  ------------- | ------------- |
| 8-10-2021  | 0.1  | MWIMAF  | Initial document  |
| 8-10-2021  | 0.1.1  | MWIMAF  | Add class diagram and activity diagram.  |
***
## Table of Content
I. Template Version history
<br/>II. Content version history
<br/>III. Version History

1. Introduction
<br/> 1.1 Purpose and Objective
<br/> 1.2 Project Scope
2. Technical Overview
<br/> 2.1 Target System Requirements
<br/> 2.2. Tools Used
<br/> 2.3. Engines & Middleware
<br/> 2.4. File Format
<br/> 2.5. Technical Code
1. Technical Feature
<br/> 3.1. Unlock Resource
<br/> 3.2. Upgrade Level Resource
<br/> 3.3. Auto-Collect Gold
<br/> 3.4. Tap to Collect Gold
<br/> 3.5. Achievement
<br/> 3.6. Local Save Game
<br/> 3.7. Cloud Save Game
1. Technical Design
<br/> 4.1. Class Diagram
<br/> 4.2. Activity Diagram
1. Administrative Data
<br/> 5.1. Firebase
1. Other Notes

***
## Introduction
Incremental Game adalah sebuah game dimana player mendapatkan Gold secara otomatis atau melakukan tap-tap pada koin. Game ini mengimplementasikan konsep Singleton dalam Object Oriented Programming (OOP).
### Purpose And objective
Incremental Game ditargetkan untuk pemain casual yang tidak ingin bermain terlalu sering melainkan hanya untuk menghabiskan waktu. Kategori permainan ini adalah Game Idle dimana pemain tidak perlu melakukan apapun untuk bermain. Permainan ini bertujuan untuk meng-upgrade setiap resource yang ada untuk meningkatkan level-nya dan mendapatkan gold lebih banyak dari resource tersebut dengan jumlah yang sesuai level dari resource-nya.
### Project Scope
Pada permainan ini akan diimplementasikan fitur-fitur berikut:
* Unlock resource
* Upgrade level resource
* Auto-collect gold
* Tap to collect gold
* Achievement
* Local save game
* Cloud save game

***
## Technical Overview
### Target system requirement
 Platform/OS: Android 4.1 API Level 16
<br/> RAM: 512MB
## Tool Used
| Users  | Tool |  Use  |
| ------------- | ------------- |  ------------- |
| Prog  | Java SDK  | jdk_v1.8.0_291 and jre_v1.8.0_291-b10  |
| Prog | Android SDK  | Android API Level 30  |
| Prog  | Unity  | 2018.3.3f1 |
| Prog | Firebase | Firebase Unity SDK  |

### Engine & Malware
Game ini akan dibuat dengan menggunakan Unity2D game engine. UI dalam game pun akan menggunakan fitur Canvas UI dari Unity untuk mempermudah pengerjaan. Untuk fitur save cloud akan menggunakan Firebase yang diakses dengan library dari Firebase Unity SDK.
### File Format
| Asset  | .png |  Image used in game  |
| ------------- | ------------- |  ------------- |
| Code Script | .cs | Game Script |
### Technical Specification
Platform : android
<br> programming languange: C#

***
## Technical Feature
### Unlock Resource
Resource dalam game ini ada 4 macam yaitu:
 * Click
 * Pegawai Magang
 * Pegawai Tetap
 * Manager
Semua resource dapat di-unlock kecuali resource pertama, yaitu "Click". Resource dapat di-unlock sesuai dengan harga unlock-nya.

<br/> 3.1.1. Implementation 1 - Active/Deactive Game Object
<br/> Setiap resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost tersebut akan ter-unlock.

<br/> 3.1.2 Selected Implementation
<br/> Fitur unlock resource akan menggunakan implementasi 1 karena lebih mudah dalam pengerjaannya.
### Upgrade dan Resource
Setiap resource dapat diupgrade level-nya sehingga gold yang didapatkan dari resource itu lebih banyak

<br/> 3.2.1. Implementation 1 - Private Property
<br/> Tingkat level disimpan di dalam property pada kelas masing-masing resource dengan access private. Setiap button "Upgrade" diklik maka level dinaikkan satu.

<br/> 3.2.2. Selected Implementation
<br/> Menggunakan private property sehingga level tidak dapat diubah oleh kelas lain.
### Auto Collect Gold
<br/> Player akan mendapatkan gold secara otomatis tanpa perlu tap koin setiap detik. Jumlah gold yang didapatkan per detik adalah 10% dari output gold normal (dengan tap koin)

<br/> 3.3.1. Implementation 1 - Game Manager
<br/> Game manager akan mengeksekusi fungsi auto-collect setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah gold yang didapat lalu tambahkan ke property total gold pada game manager.

<br/> 3.3.2. Selected Implementation
<br/> Karena property total gold memiliki access private maka eksekusi auto-collect harus dilakukan di dalam Game Manager.
### Tap to Collect Gold
<br/> Player dapat men-tap ikon koin pada layar untuk mendapatkan gold lebih banyak. Banyaknya gold yang didapat setiap tap adalah total output gold <br/> setiap resource yang sudah ter-unlock. Output setiap resource dihitung dengan rumus
BaseOutput * level.

<br/> 3.4.1 Implementation 1 - Tap Area
<br/> Membuat game object Tap Area yang mencakup semua area yang dapat di tap oleh player untuk mendapatkan gold. Kemudian tambahkan event listener OnPointerDown

<br/> 3.4.2. Selected Implementation
<br/> Dengan menggunakan Tap Area maka player tidak harus tap koin dengan sangat akurat, dengan begitu player dapat tap dimana saja asal didalam Tap Area tersebut.
### Achievement
<br/> Player akan mendapatkan achievement setiap kali unlock resource baru.

<br/> 3.5.1. Implementation 1 - Achievement Singleton Class
<br/> Buat singleton untuk meng-handle ketika player unlock resource baru.

<br/> 3.5.2. Selected Implementation
<br/> Untuk meng-handle achievement hanya diperlukan satu instance saja, oleh karena itu gunakan singleton.

<br/> 3.6. Local Save Game
<br/> Semua progress player akan disimpan di sebuah file save game, sehingga ketika game keluar progress tidak di-reset.

<br/> 3.6.1. Implementation 1 - PlayerPrefs
<br/> PlayerPrefs dapat digunakan untuk menyimpan save game.

<br/> 3.6.2. Implementation 2 - File
<br/> Buat file save game secara manual sehingga dapat dienkripsi dengan metode apapun.

<br/> 3.6.3. Selected Implementation
<br/> Save game akan menggunakan PlayerPrefs, karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.

### Cloud Game Save
<br/> Save game lokal akan dikirim ke server cloud.

<br/> 3.7.1. Implementation 1 - Firebase
<br/> File save game akan dikirim ke Storage Firebase. Implementasi ini memerlukan Firebase Unity SDK.

<br/> 3.7.2. Implementation 2 - Amazon S3 Bucket
<br/> File save game akan disimpan di cloud storage Amazon S3 Bucket

<br/> 3.7.3. Selected Implementation
<br/> File save game akan disimpan di Storage Firebase, karena lebih mudah implementasinya serta Firebase sudah didesain untuk digunakan oleh aplikasi mobile.

***

## Technical Design
### Class Diagram
![](https://camo.githubusercontent.com/c90473b85165b9d52b2ba3c786c437e39d2b15aac9b898a822981bf1c2fd817a/68747470733a2f2f692e696d6775722e636f6d2f6c6f61686258662e6a7067)
### Activity Diagram
![](https://camo.githubusercontent.com/1aecd718975b2cfcc4bb7a0f86cbad117dffaa920efa08f937d9d48f5fcadfff/68747470733a2f2f692e696d6775722e636f6d2f51495649784f352e6a7067)

***

## Administrative Data
### Firebase
| Email  | Contact [MWIMAF](https://github.com/MWIMAF) for more info |
| ------------- | ------------- |

## Other Notes
Dokumen ini dibuat untuk memenuhi tugas DILo Game Academy