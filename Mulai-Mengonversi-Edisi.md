### Deskripsi
Pada tahap inilah proses konversi dimulai.

### Mulai Mengonversi Edisi (Manual)
1. Buka Command Prompt sebagai Administrator dan arahkan ke direktori kerja:

   - `cd C:\work`
2. Pasang Edisi Dasar ke C:\work\mount:

   - `dism /logpath:logs\mount.log /mount-wim /wimfile:install.wim /index:1 /mountdir:mount`
3. Tambahkan informasi pembentuk (opsional):

   - `reg load HKLM\MOUNTSOFT mount\Windows\System32\config\SOFTWARE`
   - `reg add "HKLM\MOUNTSOFT\Microsoft\Windows NT\CurrentVersion" /v EditionSubManufacturer /t REG_SZ /d "Contoso Corporation" /f`
   - `reg add "HKLM\MOUNTSOFT\Microsoft\Windows NT\CurrentVersion" /v EditionSubstring /t REG_SZ /d "Contoso" /f`
   - `reg add "HKLM\MOUNTSOFT\Microsoft\Windows NT\CurrentVersion" /v EditionSubVersion /t REG_SZ /d "24H2" /f`
   - `reg unload HKLM\MOUNTSOFT`
4. Salin berkas asosiasi bawaan OEM Edisi Dasar ke direktori kerja saat ini (opsional):

   - `copy /y mount\Windows\System32\OEMDefaultAssociations.xml .`
   - `copy /y mount\Windows\System32\OEMDefaultAssociations.dll .`
5. Salin berkas lisensi Edisi Dasar ke direktori kerja saat ini:

   - `copy /y mount\Windows\System32\en-US\Licenses\Volume\Professional\license.rtf .`
6. Konversi Edisi Dasar menjadi Edisi Dituju:

   - `dism /logpath:logs\1.log /scratchdir:"%~dp0temp" /image:mount /apply-unattend:1.xml`
7. Hapus Edisi Dasar dan menggantikan basisnya dengan Edisi Dituju:

   - `dism /logpath:logs\2.log /scratchdir:"%~dp0temp" /image:mount /apply-unattend:2.xml`
8. Terapkan paket Bahasa Inggris (Amerika Serikat).

   - `dism /logpath:logs\3.log /scratchdir:"%~dp0temp" /image:mount /apply-unattend:3.xml`
9. Salin berkas pelayanan Edisi Dituju:

   - `copy mount\Windows\servicing\Editions\EnterpriseGEdition.xml mount\Windows\EnterpriseG.xml`
10. Terapkan perubahan Edisi Dituju:

    - `dism /logpath:logs\4.log /scratchdir:"%~dp0temp" /image:mount /apply-unattend:mount\Windows\EnterpriseG.xml`
11. Setel kunci lisensi volume generik (GVLK) Edisi Dituju (EnterpriseG):

    - `dism /logpath:logs\5.log /scratchdir:"%~dp0temp" /image:mount /set-productkey:YYVX9-NTFWV-6MDM3-9PT4T-4M68B`
12. Pastikan Edisi Dituju sudah sesuai:

    - `dism /logpath:logs\6-currentedition.log /scratchdir:"%~dp0temp" /image:mount /get-currentedition`
13. Periksa Edisi Dituju lainnya selain yang sudah diterapkan:

    - `dism /logpath:logs\6-targetedition.log /scratchdir:"%~dp0temp" /image:mount /get-targeteditions`
14. Salin berkas asosiasi bawaan OEM dari Edisi Dasar sebelumnya ke Edisi Dituju (opsional):

     - `copy /y OEMDefaultAssociations.xml mount\Windows\System32`
     - `copy /y OEMDefaultAssociations.dll mount\Windows\System32`
15. Salin berkas lisensi dari Edisi Dasar sebelumnya ke Edisi Dituju:

     - `copy /y license.rtf mount\Windows\System32`
     - `copy /y license.rtf mount\Windows\System32\en-US\Licenses\_Default\EnterpriseG`
16. Hapus berkas sisa dari Edisi Dasar dan lisensi contoh Edisi Dituju:

     - `del mount\Windows\Professional.xml`
     - `del mount\Windows\System32\en-US\Licenses\_Default\EnterpriseG\placeholder.rtf`
17. Hapus paket-paket bawaan non krusial:

     - `dism /image:mount /remove-package /packagename:Microsoft-OneCore-ApplicationModel-Sync-Desktop-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Ethernet-Client-Intel-E1i68x64-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Ethernet-Client-Intel-E2f68-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Ethernet-Client-Realtek-Rtcx21x64-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Ethernet-Client-Vmware-Vmxnet3-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Hello-Face-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-InternetExplorer-Optional-Package~31bf3856ad364e35~amd64~en-US~11.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-InternetExplorer-Optional-Package~31bf3856ad364e35~amd64~~11.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-LanguageFeatures-Basic-en-us-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-LanguageFeatures-Handwriting-en-us-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-LanguageFeatures-OCR-en-us-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-LanguageFeatures-Speech-en-us-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-LanguageFeatures-TextToSpeech-en-us-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-MediaPlayer-Package~31bf3856ad364e35~amd64~en-US~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-MediaPlayer-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-MediaPlayer-Package~31bf3856ad364e35~wow64~en-US~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-MediaPlayer-Package~31bf3856ad364e35~wow64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Printing-PMCPPC-FoD-Package~31bf3856ad364e35~amd64~en-US~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Printing-PMCPPC-FoD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-StepsRecorder-Package~31bf3856ad364e35~amd64~en-US~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-StepsRecorder-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-StepsRecorder-Package~31bf3856ad364e35~wow64~en-US~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-StepsRecorder-Package~31bf3856ad364e35~wow64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-TabletPCMath-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-VBSCRIPT-FoD-Package~31bf3856ad364e35~amd64~en-US~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-VBSCRIPT-FoD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-VBSCRIPT-FoD-Package~31bf3856ad364e35~wow64~en-US~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-VBSCRIPT-FoD-Package~31bf3856ad364e35~wow64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wallpaper-Content-Extended-FoD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Broadcom-Bcmpciedhd63-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Broadcom-Bcmwl63a-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Broadcom-Bcmwl63al-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwbw02-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwew00-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwew01-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwlv64-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwns64-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwsw00-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwtw02-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwtw04-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwtw06-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwtw08-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwtw10-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Marvel-Mrvlpcie8897-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Qualcomm-Athw8x-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Qualcomm-Athwnx-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Qualcomm-Qcamain10x64-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Ralink-Netr28x-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Realtek-Rtl8192se-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Realtek-Rtwlane-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Realtek-Rtwlane01-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-Wifi-Client-Realtek-Rtwlane13-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-WMIC-FoD-Package~31bf3856ad364e35~amd64~en-US~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-WMIC-FoD-Package~31bf3856ad364e35~amd64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-WMIC-FoD-Package~31bf3856ad364e35~wow64~en-US~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:Microsoft-Windows-WMIC-FoD-Package~31bf3856ad364e35~wow64~~10.0.26100.1`
     - `dism /image:mount /remove-package /packagename:OpenSSH-Client-Package~31bf3856ad364e35~amd64~~10.0.26100.1`

       > Kiat: Beberapa paket-paket berikut dapat mengakibatkan sistem tidak dapat diinstal (Terlebih lagi memulainya) saat memasuki Windows Setup. Namun, ada juga paket-paket yang memang tidak dapat dihapus sebab bukan merupakan bagian dari kategori paket `OnDemand Pack`:
       > - Microsoft-OneCore-DirectX-Database-FOD-Package\~31bf3856ad364e35\~amd64\~\~10.0.26100.1
       > - Microsoft-Windows-Client-LanguagePack-Package\~31bf3856ad364e35\~amd64\~en-US\~10.0.26100.1
       > - Microsoft-Windows-FodMetadata-Package\~31bf3856ad364e35\~amd64\~\~10.0.26100.1
       > - Microsoft-Windows-FodMetadataServicing-Desktop-CompDB-Package\~31bf3856ad364e35\~amd64\~\~10.0.26100.1
       > - Microsoft-Windows-FodMetadataServicing-Desktop-Metadata-Package\~31bf3856ad364e35\~amd64\~\~10.0.26100.1
       > - Microsoft-Windows-Foundation-Package\~31bf3856ad364e35\~amd64\~\~10.0.26100.1
       > - Microsoft-Windows-Kernel-LA57-FoD-Package\~31bf3856ad364e35\~amd64\~\~10.0.26100.1
       > - Microsoft-Windows-Licenses-EnterpriseG-Package\~31bf3856ad364e35\~amd64\~en-US\~10.0.26100.1
       > - Microsoft-Windows-Licenses-EnterpriseG-Package\~31bf3856ad364e35\~amd64\~\~10.0.26100.1
       > - Microsoft-Windows-Notepad-System-FoD-Package\~31bf3856ad364e35\~amd64\~en-US\~10.0.26100.1
       > - Microsoft-Windows-Notepad-System-FoD-Package\~31bf3856ad364e35\~amd64\~\~10.0.26100.1
       > - Microsoft-Windows-Notepad-System-FoD-Package\~31bf3856ad364e35\~wow64\~en-US\~10.0.26100.1
       > - Microsoft-Windows-Notepad-System-FoD-Package\~31bf3856ad364e35\~wow64\~\~10.0.26100.1
       > - Microsoft-Windows-PowerShell-ISE-FOD-Package\~31bf3856ad364e35\~amd64\~en-US\~10.0.26100.1
       > - Microsoft-Windows-PowerShell-ISE-FOD-Package\~31bf3856ad364e35\~amd64\~\~10.0.26100.1
       > - Microsoft-Windows-PowerShell-ISE-FOD-Package\~31bf3856ad364e35\~wow64\~en-US\~10.0.26100.1
       > - Microsoft-Windows-PowerShell-ISE-FOD-Package\~31bf3856ad364e35\~wow64\~\~10.0.26100.1
       > - Microsoft-Windows-SenseClient-FoD-Package\~31bf3856ad364e35\~amd64\~en-US\~10.0.26100.1
       > - Microsoft-Windows-SenseClient-FoD-Package\~31bf3856ad364e35\~amd64\~\~10.0.26100.1
18. Komitkan perubahan pada Edisi Dituju:

     - `dism /logpath:logs\unmount.log /unmount-wim /mountdir:mount /commit`
19. Ubah informasi edisi pada berkas install.wim:

    - `wimlib-imagex info install.wim 1 "Windows 10 Enterprise G" "Windows 10 Enterprise G"`
20. Hapus jejak pemodifkasian edisi sekaligus kompres maksimal berkas install.wim. Guna menghindari penggunaan penyimpanan berlebih:

    - `wimlib-imagex export install.wim all install.esd --recompress --solid`

      > Kiat: Gunakan `--compress=XPRESS` daripada `--solid` dikala ingin melakukan banyak pengujian.
### Mulai Mengonversi Edisi (Otomatis)
1. Perintah-perintah di bawah ini dapat disalin, ditempel dan langsung dijalankan dalam bentuk berkas `batch` untuk mempermudah pengonversian:
    ```bat
    dism /logpath:logs\mount.log /mount-wim /wimfile:install.wim /index:1 /mountdir:mount
    reg load HKLM\MOUNTSOFT mount\Windows\System32\config\SOFTWARE
    reg add "HKLM\MOUNTSOFT\Microsoft\Windows NT\CurrentVersion" /v EditionSubManufacturer /t REG_SZ /d "Contoso Corporation" /f
    reg add "HKLM\MOUNTSOFT\Microsoft\Windows NT\CurrentVersion" /v EditionSubstring /t REG_SZ /d "Contoso" /f
    reg add "HKLM\MOUNTSOFT\Microsoft\Windows NT\CurrentVersion" /v EditionSubVersion /t REG_SZ /d "24H2" /f
    reg unload HKLM\MOUNTSOFT
    copy /y mount\Windows\System32\OEMDefaultAssociations.xml .
    copy /y mount\Windows\System32\OEMDefaultAssociations.dll .
    copy /y mount\Windows\System32\en-US\Licenses\Volume\Professional\license.rtf .
    dism /logpath:logs\1.log /scratchdir:"%~dp0temp" /image:mount /apply-unattend:1.xml
    dism /logpath:logs\2.log /scratchdir:"%~dp0temp" /image:mount /apply-unattend:2.xml
    dism /logpath:logs\3.log /scratchdir:"%~dp0temp" /image:mount /apply-unattend:3.xml
    copy mount\Windows\servicing\Editions\EnterpriseGEdition.xml mount\Windows\EnterpriseG.xml
    dism /logpath:logs\4.log /scratchdir:"%~dp0temp" /image:mount /apply-unattend:mount\Windows\EnterpriseG.xml
    dism /logpath:logs\5.log /scratchdir:"%~dp0temp" /image:mount /set-productkey:YYVX9-NTFWV-6MDM3-9PT4T-4M68B
    dism /logpath:logs\6-currentedition.log /scratchdir:"%~dp0temp" /image:mount /get-currentedition
    dism /logpath:logs\6-targetedition.log /scratchdir:"%~dp0temp" /image:mount /get-targeteditions
    copy /y OEMDefaultAssociations.xml mount\Windows\System32
    copy /y OEMDefaultAssociations.dll mount\Windows\System32
    copy /y license.rtf mount\Windows\System32
    copy /y license.rtf mount\Windows\System32\en-US\Licenses\_Default\EnterpriseG
    del mount\Windows\Professional.xml
    del mount\Windows\System32\en-US\Licenses\_Default\EnterpriseG\placeholder.rtf
    dism /image:mount /remove-package /packagename:Microsoft-OneCore-ApplicationModel-Sync-Desktop-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Ethernet-Client-Intel-E1i68x64-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Ethernet-Client-Intel-E2f68-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Ethernet-Client-Realtek-Rtcx21x64-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Ethernet-Client-Vmware-Vmxnet3-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Hello-Face-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-InternetExplorer-Optional-Package~31bf3856ad364e35~amd64~en-US~11.0.26100.1 /packagename:Microsoft-Windows-InternetExplorer-Optional-Package~31bf3856ad364e35~amd64~~11.0.26100.1 /packagename:Microsoft-Windows-LanguageFeatures-Basic-en-us-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-LanguageFeatures-Handwriting-en-us-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-LanguageFeatures-OCR-en-us-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-LanguageFeatures-Speech-en-us-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-LanguageFeatures-TextToSpeech-en-us-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-MediaPlayer-Package~31bf3856ad364e35~amd64~en-US~10.0.26100.1 /packagename:Microsoft-Windows-MediaPlayer-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-MediaPlayer-Package~31bf3856ad364e35~wow64~en-US~10.0.26100.1 /packagename:Microsoft-Windows-MediaPlayer-Package~31bf3856ad364e35~wow64~~10.0.26100.1 /packagename:Microsoft-Windows-Printing-PMCPPC-FoD-Package~31bf3856ad364e35~amd64~en-US~10.0.26100.1 /packagename:Microsoft-Windows-Printing-PMCPPC-FoD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-StepsRecorder-Package~31bf3856ad364e35~amd64~en-US~10.0.26100.1 /packagename:Microsoft-Windows-StepsRecorder-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-StepsRecorder-Package~31bf3856ad364e35~wow64~en-US~10.0.26100.1 /packagename:Microsoft-Windows-StepsRecorder-Package~31bf3856ad364e35~wow64~~10.0.26100.1 /packagename:Microsoft-Windows-TabletPCMath-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-VBSCRIPT-FoD-Package~31bf3856ad364e35~amd64~en-US~10.0.26100.1 /packagename:Microsoft-Windows-VBSCRIPT-FoD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-VBSCRIPT-FoD-Package~31bf3856ad364e35~wow64~en-US~10.0.26100.1 /packagename:Microsoft-Windows-VBSCRIPT-FoD-Package~31bf3856ad364e35~wow64~~10.0.26100.1 /packagename:Microsoft-Windows-Wallpaper-Content-Extended-FoD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Broadcom-Bcmpciedhd63-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Broadcom-Bcmwl63a-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Broadcom-Bcmwl63al-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwbw02-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwew00-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwew01-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwlv64-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwns64-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwsw00-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwtw02-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwtw04-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwtw06-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwtw08-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Intel-Netwtw10-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Marvel-Mrvlpcie8897-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Qualcomm-Athw8x-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Qualcomm-Athwnx-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Qualcomm-Qcamain10x64-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Ralink-Netr28x-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Realtek-Rtl8192se-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Realtek-Rtwlane-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Realtek-Rtwlane01-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-Wifi-Client-Realtek-Rtwlane13-FOD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-WMIC-FoD-Package~31bf3856ad364e35~amd64~en-US~10.0.26100.1 /packagename:Microsoft-Windows-WMIC-FoD-Package~31bf3856ad364e35~amd64~~10.0.26100.1 /packagename:Microsoft-Windows-WMIC-FoD-Package~31bf3856ad364e35~wow64~en-US~10.0.26100.1 /packagename:Microsoft-Windows-WMIC-FoD-Package~31bf3856ad364e35~wow64~~10.0.26100.1 /packagename:OpenSSH-Client-Package~31bf3856ad364e35~amd64~~10.0.26100.1
    dism /logpath:logs\unmount.log /unmount-wim /mountdir:mount /commit
    wimlib-imagex info install.wim 1 "Windows 10 Enterprise G" "Windows 10 Enterprise G"
    wimlib-imagex export install.wim all install.esd --recompress --solid
    ```
