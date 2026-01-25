> [!CAUTION]
>AUTO_DOMRU_USB_2025.ps1
>расширение файла обязательно к изменению
> далее содержание файла [код автоматический]
>для сохранения фала : " zapret-win-bundle-master\zapret-winws\AUTO_DOMRU_USB_2025.ps1 " 
> код пока не зависит от версии

  ```
# 1. Авто-права администратора
if (!([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)) {
    Start-Process powershell.exe -ArgumentList "-NoProfile -ExecutionPolicy Bypass -File `"$PSCommandPath`"" -Verb RunAs
    exit
}

# 2. ПРАВКА КОНФИГА FALLOUT 76 (безопасно)
$F76Config = "$env:USERPROFILE\Documents\My Games\Fallout 76\Fallout76Prefs.ini"
if (Test-Path $F76Config) {
    (Get-Content $F76Config) -replace 'bFull Screen=.*', 'bFull Screen=0' `
                             -replace 'bBorderless=.*', 'bBorderless=1' `
                             -replace 'iPresentInterval=.*', 'iPresentInterval=0' | Set-Content $F76Config -ErrorAction SilentlyContinue
}

# 3. СЕТЕВАЯ ПОДГОТОВКА
Write-Host ">>> Сброс кэша и установка Google DNS..." -ForegroundColor Cyan
ipconfig /flushdns | Out-Null
$Adapters = Get-NetAdapter | Where-Object { $_.Status -eq "Up" }
foreach ($adapter in $Adapters) { Set-DnsClientServerAddress -InterfaceIndex $adapter.ifIndex -ServerAddresses ("8.8.8.8", "8.8.4.4") -ErrorAction SilentlyContinue }

# 4. ПОИСК winws.exe В ТЕКУЩЕЙ ПАПКЕ (ИСПРАВЛЕНО)
$WinwsPath = Join-Path $PSScriptRoot "winws.exe" # Ищем ровно там, где лежит скрипт

if (!(Test-Path $WinwsPath)) {
    Write-Host "!!! КРИТИЧЕСКАЯ ОШИБКА: winws.exe не найден в $PSScriptRoot" -ForegroundColor Red
    Write-Host "!!! Убедитесь, что winws.exe лежит рядом с этим скриптом." -ForegroundColor Red
    pause; exit
}

Stop-Process -Name "winws" -ErrorAction SilentlyContinue

# 5. ЗАПУСК ZAPRET
$Args = @("--ipv6-disable", "--wf-tcp=80,443", "--wf-udp=443,50000-65535", "--filter-tcp=443 --dpi-desync=fake,multidisorder --dpi-desync-split-pos=1,midsld --dpi-desync-repeats=11 --dpi-desync-fooling=badseq --new", "--filter-udp=50000-65535 --dpi-desync=blind --dpi-desync-cutoff=n2 --new", "--filter-udp=443 --dpi-desync=fake --dpi-desync-repeats=6 --new", "--filter-tcp=80 --hostcase --new")
Start-Process -FilePath $WinwsPath -ArgumentList $Args -WindowStyle Hidden

Write-Host "`n=======================================================" -ForegroundColor White
Write-Host " ГОТОВО! Fallout 76 настроен, обход запущен." -ForegroundColor Green
Write-Host "=======================================================" -ForegroundColor White
Write-Host " Нажми ЛЮБУЮ КЛАВИШУ для выхода и возврата DNS." -ForegroundColor Yellow

$null = $Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")

# 6. ОТКАТ
foreach ($adapter in $Adapters) { Set-DnsClientServerAddress -InterfaceIndex $adapter.ifIndex -ResetServerAddresses -ErrorAction SilentlyContinue }
Stop-Process -Name "winws" -Force -ErrorAction SilentlyContinue
Write-Host ">>> DNS сброшен, всё выключено." -ForegroundColor Green
Start-Sleep -Seconds 2

```

['zapret_skipt'](https://github.com/RobertoGol/zapret_skript_auto);
<br>
<br>
[`Back`](https://github.com/RobertoGol/Github_For_Starter-Student/blob/main/README.md);['bitchat'](https://github.com/RobertoGol/bitchat_Copy_for_RJ/tree/main);['Connect_need_folder_on_pc_,_rasbery_or_esp32_with_sdcard_64Gb_for_webserf'](https://github.com/RobertoGol/Github_For_Starter-Student/blob/main/Connect.md);
<p align="center">
  <img width=90% src="https://github.com/RobertoGol/Dedsec_Discord_Theme/blob/main/Picture/landscape-hill-sky-clouds-morning-mist-844455-wallhere.com.jpg" alt="banner" />
</p>

>[` Back `](https://github.com/RobertoGol/Github_For_Starter-Student/blob/main/README.md);
>[' bitchat '](https://github.com/RobertoGol/bitchat_Copy_for_RJ/tree/main);
>['Connect_Computers']();

<div align="center">

[![' Back '](https://github.com/RobertoGol/Things/blob/main/13_4_76.png)](https://github.com/RobertoGol/Github_For_Starter-Student/blob/main/README.md)
[![' bitchat '](https://raw.githubusercontent.com/RobertoGol/Things/main/1_31_12.png)](https://github.com/RobertoGol/bitchat_Copy_for_RJ/tree/main)
[![' Connect_Computers '](https://raw.githubusercontent.com/RobertoGol/Things/main/14_2_716.png)](https://github.com/RobertoGol/Github_For_Starter-Student/blob/main/Connect.md)

</div>