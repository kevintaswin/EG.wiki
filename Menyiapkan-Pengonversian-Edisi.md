### Deskripsi
Panduan ini (Terkhusus Berkas Sumber Rekonstruksi Edisi Dituju) mungkin saja berubah dan tidak lagi berfungsi di masa mendatang. Sesuaikan saja dengan apa yang terjadi nantinya seperti pada forum:
- ([arsip](https://web.archive.org/web/20240310191357/https://forums.mydigitallife.net/threads/windows-editions-reconstruction-project.80939/)).
- ([arsip](https://web.archive.org/web/20240128222909/https://vn-z.vn/threads/windows-10-enterprises-g-non-official-project.39535)).
### Prasyarat
- Windows 10 versi 2004 atau Windows 11.
- Ruang penyimpanan kosong 20 GiB.
### Struktur Direktori, Subdirektori dan Berkas-Berkas Terkait
1. Buat direktori kerja di `C:\work\`.
2. Buat subdirektori-subdirektori sebagai berikut:

   - `C:\work\logs\` untuk menyimpan catatan kerja.
   - `C:\work\lp\` untuk Sumber Paket Bahasa.
   - `C:\work\mount\` untuk pemodifikasian Edisi Dasar.
   - `C:\work\sxs\` untuk Sumber Edisi Dituju dan Sumber Rekonstruksi Edisi Dituju.
   - `C:\work\temp\` untuk pengolahan sementara DISM selama proses konversi.
3. Buat berkas-berkas kerja sebagai berikut:

   - `C:\work\1.xml`
   - `C:\work\2.xml`
   - `C:\work\3.xml`
   - `C:\work\sxs\Microsoft-Windows-EnterpriseGEdition~31bf3856ad364e35~amd64~~10.0.26100.1.cat`
   - `C:\work\sxs\Microsoft-Windows-EnterpriseGEdition~31bf3856ad364e35~amd64~~10.0.26100.1.mum`
### Menyiapkan Berkas-Berkas Kerja
1. Buat berkas-berkas kerja pada direktori kerja sebagai berikut:
   - `1.xml` untuk mengonversi Edisi Dasar ke Edisi Dituju.
     ```xml
     <?xml version="1.0" encoding="utf-8"?>
     <unattend xmlns="urn:schemas-microsoft-com:unattend">
         <servicing>
             <package action="stage">
                 <assemblyIdentity name="Microsoft-Windows-EnterpriseGEdition" version="10.0.26100.1" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" />
                 <source location="sxs\Microsoft-Windows-EnterpriseGEdition~31bf3856ad364e35~amd64~~10.0.26100.1.mum" />
             </package>
         </servicing>
     </unattend>
     ```
   - `2.xml` untuk menghapus Edisi Dasar dan menggantikan basisnya dengan Edisi Dituju.
     ```xml
     <?xml version="1.0" encoding="utf-8"?>
     <unattend xmlns="urn:schemas-microsoft-com:unattend">
         <servicing>
             <package action="install">
                 <assemblyIdentity name="Microsoft-Windows-EnterpriseGEdition" version="10.0.26100.1" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" />
                 <source location="sxs\Microsoft-Windows-EnterpriseGEdition~31bf3856ad364e35~amd64~~10.0.26100.1.mum" />
             </package>
             <package action="remove">
                 <assemblyIdentity name="Microsoft-Windows-ProfessionalEdition" version="10.0.26100.1" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" />
             </package>
         </servicing>
     </unattend>
     ```
   - `3.xml` untuk menerapkan paket Bahasa Inggris (Amerika Serikat).

     ```xml
     <?xml version="1.0" encoding="utf-8"?>
     <unattend xmlns="urn:schemas-microsoft-com:unattend">
         <servicing>
             <package action="install">
                 <assemblyIdentity name="Microsoft-Windows-Client-LanguagePack-Package" version="10.0.26100.1" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="en-US" />
                 <source location="lp\update.mum" />
             </package>
         </servicing>
     </unattend>
     ```
### Menyiapkan Berkas-Berkas Sumber Paket Bahasa
1. Dapatkan `Microsoft-Windows-Client-LanguagePack-Package-amd64-en-us.esd` langsung dari: ([arsip](https://web.archive.org/web/20240426141442/https://github.com/xLSX285/EnterpriseG/releases/download/24H2_Windows11/Microsoft-Windows-Client-LanguagePack-Package-amd64-en-us.esd)) atau ([arsip](https://web.archive.org/web/20240426141814if_/https://objects.githubusercontent.com/github-production-release-asset-2e65be/674261757/ad7d274f-cda3-46e6-9f36-61ab41d25676?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240426%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240426T141652Z&X-Amz-Expires=300&X-Amz-Signature=5a091c7b280ac6fbe96ac9fe69cf79347e28b15dfb5753a73514243639d5fe69&X-Amz-SignedHeaders=host&actor_id=85927615&key_id=0&repo_id=674261757&response-content-disposition=attachment%3B%20filename%3DMicrosoft-Windows-Client-LanguagePack-Package-amd64-en-us.esd&response-content-type=application%2Foctet-stream)) pada ([arsip](https://web.archive.org/web/20240426142437/https://github.com/xLSX285/EnterpriseG/releases/tag/24H2_Windows11)).
2. Dekompresi `Microsoft-Windows-Client-LanguagePack-Package-amd64-en-us.esd` ke direktori `C:\work\lp\`.
### Menyiapkan Berkas-Berkas Sumber Edisi Dituju
1. Kunjungi ([arsip](https://web.archive.org/web/20240426144005/https://uupdump.net/)).
2. Pada kolom `Search for builds...` ketikkan `26100` ([arsip](https://web.archive.org/web/20240426144304/https://uupdump.net/known.php?q=26100)):
   - Jangan memilih entri `Cumulative Update for Windows 11 Version 24H2 (26100.2) amd64`. Melainkan pilih entri `Windows 11, version 24H2 (26100.2) amd64`.
4. Pada bagian `Browse files` ([arsip](https://web.archive.org/web/20240426144725/https://uupdump.net/selectlang.php?id=f85d43a4-60e9-4607-8997-a761beb7ef77)):

   - Pilih  `All files`.
   - Temukan `Microsoft-Windows-EditionSpecific-EnterpriseG-Package.ESD` ([arsip](https://web.archive.org/web/20240426143453/http://tlu.dl.delivery.mp.microsoft.com/filestreamingservice/files/930b4c44-43d4-48ff-8fed-f37495fc1002?P1=1714143604&P2=404&P3=2&P4=Yky6eDyweFmmjkn%2FQFKU5KsX0KoNRz28m%2FlUYh2eNL7S9lRSFS8Tbk09pAVT37jCtp9uc1pj4e2B0hs2UGQewg%3D%3D)) pada ([arsip](https://web.archive.org/web/20240426143134/https://uupdump.net/getfile.php?id=f85d43a4-60e9-4607-8997-a761beb7ef77&file=Microsoft-Windows-EditionSpecific-EnterpriseG-Package.ESD)) pada ([arsip](https://web.archive.org/web/20240426142733/https://uupdump.net/findfiles.php?id=f85d43a4-60e9-4607-8997-a761beb7ef77)).

      > Kiat: Ubah nama berkas `930b4c44-43d4-48ff-8fed-f37495fc1002` menjadi `Microsoft-Windows-EditionSpecific-EnterpriseG-Package.ESD`.
6. Dekompresi `Microsoft-Windows-EditionSpecific-EnterpriseG-Package.ESD` ke direktori `C:\work\sxs\`.
### Menyiapkan Berkas-Berkas Sumber Rekonstruksi Edisi Dituju
1. Dapatkan langsung dari komunitas: ([arsip](https://web.archive.org/web/20240426130324/https://vn-z.vn/attachments/enterpriseg-zip-txt.57855/)) pada ([arsip](https://web.archive.org/web/20240426130633/https://vn-z.vn/threads/windows-10-enterprises-g-non-official-project.39535/page-641)).

   > Kiat: Ubah nama berkas `enterpriseg.zip.txt` menjadi `enterpriseg.zip`.
3. Dekompresi `enterpriseg.zip` ke `C:\work\sxs\`.
### Menyiapkan Berkas-Berkas Sumber Rekonstruksi Edisi Dituju (Alternatif)
Nomor Bentukan 26100.1: `enterpriseg.zip` ([arsip](https://web.archive.org/web/20240426130324/https://vn-z.vn/attachments/enterpriseg-zip-txt.57855/)) pada ([arsip](https://web.archive.org/web/20240426130633/https://vn-z.vn/threads/windows-10-enterprises-g-non-official-project.39535/page-641))
   <details>
      <summary>Microsoft-Windows-EnterpriseGEdition~31bf3856ad364e35~amd64~~10.0.26100.1.cat</summary>

   ```
Berkas ini tidak dapat disalin ke dalam bentuk teks biasa.
   ```
   </details>
   <details>
      <summary>Microsoft-Windows-EnterpriseGEdition~31bf3856ad364e35~amd64~~10.0.26100.1.mum</summary>

   ```xml
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<assembly xmlns="urn:schemas-microsoft-com:asm.v3" manifestVersion="1.0" copyright="Copyright (c) Microsoft Corporation. All Rights Reserved.">
  <assemblyIdentity name="Microsoft-Windows-EnterpriseGEdition" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
  <package identifier="Windows EnterpriseG Edition" releaseType="Product">
    <update name="Microsoft-Windows-Foundation-Package">
      <package contained="false" integrate="visible">
        <assemblyIdentity name="Microsoft-Windows-Foundation-Package" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-EditionSpecific-EnterpriseG-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-EditionSpecific-EnterpriseG-Package" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Client-Desktop-Required-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Client-Desktop-Required-Package" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Client-Desktop-Required-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Client-Desktop-Required-WOW64-Package" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Win4-Feature">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Win4-Feature" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Win4-WOW64-Feature">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Win4-WOW64-Feature" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Client-Features-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Client-Features-Package" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Client-Features-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Client-Features-WOW64-Package" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-EditionPack-Professional-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-EditionPack-Professional-Package" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-EditionPack-Professional-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-EditionPack-Professional-WOW64-Package" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-RegulatedPackages-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-RegulatedPackages-Package" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-RegulatedPackages-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-RegulatedPackages-WOW64-Package" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Required-ShellExperiences-Desktop-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Required-ShellExperiences-Desktop-Package" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Required-ShellExperiences-Desktop-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Required-ShellExperiences-Desktop-WOW64-Package" version="10.0.26100.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
  </package>
</assembly>
   ```
   </details>

Nomor Bentukan 25398.1: `25398 LTSC Package.7z` ([arsip](https://web.archive.org/web/20240426152232/https://pixeldrain.com/api/file/KJBThrE1?download)) pada ([arsip](https://web.archive.org/web/20240426153003/https://pixeldrain.com/u/KJBThrE1)) pada ([arsip](https://web.archive.org/web/20240426153451/https://forums.mydigitallife.net/threads/windows-editions-reconstruction-project.80939/page-782)).
   <details>
      <summary>Microsoft-Windows-EnterpriseGEdition~31bf3856ad364e35~amd64~~10.0.25398.1.cat</summary>

   ```
Berkas ini tidak dapat disalin ke dalam bentuk teks biasa.
   ```
   </details>
   <details>
      <summary>Microsoft-Windows-EnterpriseSEdition~31bf3856ad364e35~amd64~~10.0.25398.1.mum</summary>

   ```xml
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<assembly xmlns="urn:schemas-microsoft-com:asm.v3" manifestVersion="1.0" copyright="Copyright (c) Microsoft Corporation. All Rights Reserved.">
  <assemblyIdentity name="Microsoft-Windows-EnterpriseSEdition" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
  <package identifier="Windows EnterpriseS Edition" releaseType="Product">
    <update name="Microsoft-Windows-Foundation-Package">
      <package contained="false" integrate="visible">
        <assemblyIdentity name="Microsoft-Windows-Foundation-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-EditionSpecific-EnterpriseS-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-EditionSpecific-EnterpriseS-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-EditionSpecific-EnterpriseS-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-EditionSpecific-EnterpriseS-WOW64-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Client-Desktop-Required-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Client-Desktop-Required-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Client-Desktop-Required-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Client-Desktop-Required-WOW64-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Client-Features-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Client-Features-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Client-Features-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Client-Features-WOW64-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-EditionPack-Professional-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-EditionPack-Professional-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-EditionPack-Professional-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-EditionPack-Professional-WOW64-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Common-RegulatedPackages-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Common-RegulatedPackages-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Common-RegulatedPackages-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Common-RegulatedPackages-WOW64-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Required-ShellExperiences-Desktop-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Required-ShellExperiences-Desktop-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Required-ShellExperiences-Desktop-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Required-ShellExperiences-Desktop-WOW64-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Runlevel-Win4-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Runlevel-Win4-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Runlevel-Win4-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Runlevel-Win4-WOW64-Package" version="10.0.25398.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
  </package>
</assembly>

   ```
   </details>

Nomor Bentukan 19041.1: `enterpriseg_19041_x64.7z` ([arsip](https://web.archive.org/web/20231108060757/https://cdn.discordapp.com/attachments/672145521380556820/672145575335952404/enterpriseg_19041_x64.7z)) pada ([arsip](https://web.archive.org/web/20240128222909/https://vn-z.vn/threads/windows-10-enterprises-g-non-official-project.39535))
   <details>
      <summary>Microsoft-Windows-EnterpriseGEdition~31bf3856ad364e35~amd64~~10.0.19041.1.cat</summary>

   ```
Berkas ini tidak dapat disalin ke dalam bentuk teks biasa.
   ```
   </details>
   <details>
      <summary>Microsoft-Windows-EnterpriseGEdition~31bf3856ad364e35~amd64~~10.0.19041.1.mum</summary>

   ```xml
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<assembly xmlns="urn:schemas-microsoft-com:asm.v3" manifestVersion="1.0" copyright="Copyright (c) Microsoft Corporation. All Rights Reserved.">
  <assemblyIdentity name="Microsoft-Windows-EnterpriseGEdition" version="10.0.19041.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
  <package identifier="Windows EnterpriseG Edition" releaseType="Product">
    <update name="Microsoft-Windows-Foundation-Package">
      <package contained="false" integrate="visible">
        <assemblyIdentity name="Microsoft-Windows-Foundation-Package" version="10.0.19041.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-EditionSpecific-EnterpriseG-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-EditionSpecific-EnterpriseG-Package" version="10.0.19041.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Client-Desktop-Required-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Client-Desktop-Required-Package" version="10.0.19041.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Client-Desktop-Required-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Client-Desktop-Required-WOW64-Package" version="10.0.19041.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Client-Features-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Client-Features-Package" version="10.0.19041.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Client-Features-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Client-Features-WOW64-Package" version="10.0.19041.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-EditionPack-Professional-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-EditionPack-Professional-Package" version="10.0.19041.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-EditionPack-Professional-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-EditionPack-Professional-WOW64-Package" version="10.0.19041.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-RegulatedPackages-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-RegulatedPackages-Package" version="10.0.19041.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-RegulatedPackages-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-RegulatedPackages-WOW64-Package" version="10.0.19041.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Required-ShellExperiences-Desktop-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Required-ShellExperiences-Desktop-Package" version="10.0.19041.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
    <update name="Microsoft-Windows-Required-ShellExperiences-Desktop-WOW64-Package">
      <package contained="false" integrate="hidden">
        <assemblyIdentity name="Microsoft-Windows-Required-ShellExperiences-Desktop-WOW64-Package" version="10.0.19041.1" processorArchitecture="amd64" language="neutral" buildType="release" publicKeyToken="31bf3856ad364e35" />
      </package>
    </update>
  </package>
</assembly>
   ```
   </details>