### Deskripsi
Banyak edisi yang dapat pengguna dapatkan melalui [uupdump.net](uupdump.net). Namun, edisi tersebut haruslah dibentuk dari edisi mendasarnya. Di antaranya sebagai berikut:
|Edisi Dasar|Edisi Konversi|
|-|-|
|Home China `CoreCountrySpecific`|
|Home `Core`|<li>Home Single Language `CoreSingleLanguage`</li><li>S `Cloud`</li><li>SE `CloudEdition`</li><li>Starter `Starter`</li>|
|Home N `CoreN`|<li>Home Single Language N `CoreSingleLanguageN`</li><li>S N `CloudN`</li><li>SE N `CloudEditionN`</li><li>Starter `StarterN`</li>|
|Pro China `ProfessionalCountrySpecific`|
|Pro `Professional`|<li>Education `Education`</li><li>Enterprise `Enterprise`</li><li>Enterprise G `EnterpriseG`</li><li>Enterprise LTSC `EnterpriseS`</li><li>Enterprise multi-session / Virtual Desktops `ServerRdsh`</li><li>IoT Enterprise `IoTEnterprise`</li><li>IoT Enterprise LTSC `IoTEnterpriseS`</li><li>IoT Enterprise Subscription `IoTEnterpriseK`</li><li>Pro Education `ProfessionalEducation`</li><li>Pro for Workstations `ProfessionalWorkstation`</li><li>Pro Single Language `ProfessionalSingleLanguage`</li>|
|Pro N `ProfessionalN`|<li>Education N `EducationN`</li><li>Enterprise G N `EnterpriseGN`</li><li>Enterprise LTSC N `EnterpriseSN`</li><li>Enterprise N `EnterpriseN`</li><li>Pro Education N `ProfessionalEducationN`</li><li>Pro N for Workstations `ProfessionalWorkstationN`</li>|
|Team `PPIPro`|


### Prasyarat
1. Kunjungi [uupdump.net](uupdump.net).
2. Pada kolom `Search for builds...` ketikkan `26100`.
3. Jangan memilih entri `Cumulative Update for Windows 11 Version 24H2 (26100.2) amd64`. Melainkan pilihlah entri `Windows 11, version 24H2 (26100.2) amd64`.
4. Pada bagian `Choose language`:

   - Pilihlah  `English (United States)`.
   - Kemudian `Next`.
5. Pada bagian `Choose edition`:

   - Nonaktifkan centang pada `Windows Home`.
   - Aktifkan centang pada `Windows Pro`.
   - Kemudian `Next`.
6. Pada bagian `Select your download options`:

   - Pilihlah `Download and convert to ISO`.
   - Nonaktifkan centang pada `Include updates (Windows converter only)`. 
   - Aktifkan centang pada `Run component cleanup (Windows converter only)`.
   - Kemudian `Create download package`.
7. Tunggu beberapa saat hingga unduhan selesai. Kemudian dekompresi isinya.

### Pengonfigurasian ConvertConfig.ini
<details>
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
   <summary>Sesudah</summary>

```
12:     Microsoft.WindowsStore_8wekyb3d8bbwe
13:     Microsoft.StorePurchaseApp_8wekyb3d8bbwe
15:     Microsoft.VCLibs.140.00_8wekyb3d8bbwe
```