### Deskripsi
Banyak edisi yang dapat pengguna dapatkan melalui ([arsip](https://web.archive.org/web/20240426144005/https://uupdump.net/)). Namun, edisi tersebut harus dibentuk dari edisi mendasarnya. Di antaranya sebagai berikut:
|Edisi Dasar|Edisi Dituju|
|-|-|
|Home China `CoreCountrySpecific`|
|Home `Core`|<li>Home Single Language `CoreSingleLanguage`</li><li>S `Cloud`</li><li>SE `CloudEdition`</li><li>Starter `Starter`</li>|
|Home N `CoreN`|<li>Home Single Language N `CoreSingleLanguageN`</li><li>S N `CloudN`</li><li>SE N `CloudEditionN`</li><li>Starter `StarterN`</li>|
|Pro China `ProfessionalCountrySpecific`|
|Pro `Professional`|<li>Education `Education`</li><li>Enterprise `Enterprise`</li><li>Enterprise G `EnterpriseG`</li><li>Enterprise LTSC `EnterpriseS`</li><li>Enterprise multi-session / Virtual Desktops `ServerRdsh`</li><li>IoT Enterprise `IoTEnterprise`</li><li>IoT Enterprise LTSC `IoTEnterpriseS`</li><li>IoT Enterprise Subscription `IoTEnterpriseK`</li><li>Pro Education `ProfessionalEducation`</li><li>Pro for Workstations `ProfessionalWorkstation`</li><li>Pro Single Language `ProfessionalSingleLanguage`</li>|
|Pro N `ProfessionalN`|<li>Education N `EducationN`</li><li>Enterprise G N `EnterpriseGN`</li><li>Enterprise LTSC N `EnterpriseSN`</li><li>Enterprise N `EnterpriseN`</li><li>Pro Education N `ProfessionalEducationN`</li><li>Pro N for Workstations `ProfessionalWorkstationN`</li>|
|Team `PPIPro`|


### Mendapatkan Paket Pengunduh
1. Kunjungi ([arsip](https://web.archive.org/web/20240426144005/https://uupdump.net/)).
2. Pada kolom `Search for builds...` ketikkan `26100` ([arsip](https://web.archive.org/web/20240426144304/https://uupdump.net/known.php?q=26100)):
   - Jangan memilih entri `Cumulative Update for Windows 11 Version 24H2 (26100.2) amd64`. Melainkan pilih entri `Windows 11, version 24H2 (26100.2) amd64`.
4. Pada bagian `Choose language` ([arsip](https://web.archive.org/web/20240426144725/https://uupdump.net/selectlang.php?id=f85d43a4-60e9-4607-8997-a761beb7ef77)):

   - Pilih  `English (United States)`.
   - Kemudian `Next`.
5. Pada bagian `Choose edition` ([arsip](https://web.archive.org/web/20240426145142/https://uupdump.net/selectedition.php?id=f85d43a4-60e9-4607-8997-a761beb7ef77&pack=en-us)):

   - Nonaktifkan centang pada `Windows Home`.
   - Aktifkan centang pada `Windows Pro`.
   - Kemudian `Next`.
6. Pada bagian `Select your download options` ([arsip](https://web.archive.org/web/20240426145537/https://uupdump.net/download.php?id=f85d43a4-60e9-4607-8997-a761beb7ef77&pack=en-us&edition=professional)):

   - Pilih `Download and convert to ISO`.
   - Nonaktifkan centang pada `Include updates (Windows converter only)`. 
   - Aktifkan centang pada `Run component cleanup (Windows converter only)`.
   - Kemudian `Create download package`.
7. Tunggu beberapa saat hingga berkas UUP selesai terunduh. Kemudian dekompresi isinya.
### Pengonfigurasian ConvertConfig.ini
<details>
   <summary>Sebelum</summary>

```ini
3:      AddUpdates   =1
5:      Cleanup      =1
5:      ResetBase    =0
16:     SkipLCUmsu   =0
17:     SkipEdge     =0
25:     CustomList   =0
```
</details>
<details open>
<summary>Sesudah</summary>

```ini
3:      AddUpdates   =0
5:      Cleanup      =0
5:      ResetBase    =1
16:     SkipLCUmsu   =1
17:     SkipEdge     =1
25:     CustomList   =1
```
</details>

### Pengonfigurasian CustomAppsList.txt
<details>
   <summary>Sebelum</summary>

```
12:     Microsoft.WindowsStore_8wekyb3d8bbwe
13:     Microsoft.StorePurchaseApp_8wekyb3d8bbwe
15:     Microsoft.VCLibs.140.00_8wekyb3d8bbwe
```
</details>
<details open>
<summary>Sesudah</summary>

```
12:     #Microsoft.WindowsStore_8wekyb3d8bbwe
13:     #Microsoft.StorePurchaseApp_8wekyb3d8bbwe
15:     #Microsoft.VCLibs.140.00_8wekyb3d8bbwe
```
</details>

> Kiat: Aplikasi `Microsoft.SecHealthUI_8wekyb3d8bbwe` tetap diintegrasikan guna dapat menonaktifkan fitur-fitur keamanan lainnya. Sebab faktanya, pada proses pembentukan `Edisi Dasar` seluruh paket pendukung `Windows Security` tidak dapat dikecualikan.
### Mulai Membentuk Edisi Dasar
Klik kanan pada berkas `uup_download_windows.cmd` dan pilih `Run as administrator`. Tunggu sekitar 30 menit hingga pembentukan `Edisi Dasar` selesai sepenuhnya.
