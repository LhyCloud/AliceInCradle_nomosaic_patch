<div align="right">
 
 [简体中文](README.md) | 繁體中文 | [日本語](README_ja.md) | [English](README_en.md) 

</div>

<div align="center">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/35f4f436-2f92-4e63-861a-59ca35a06d33" /> 
 
# AliceInCradle_nomosaic_patch
Alice In Cradle(AIC)（愛麗絲的搖籃）去除馬賽克補丁 
 
[![Release](https://img.shields.io/github/v/release/LhyCloud/AliceInCradle_nomosaic_patch?style=flat-square&label=release)](https://github.com/LhyCloud/AliceInCradle_nomosaic_patch/releases/latest) [![Downloads](https://img.shields.io/github/downloads/LhyCloud/AliceInCradle_nomosaic_patch/total?style=flat-square&logo=github)](https://github.com/LhyCloud/AliceInCradle_nomosaic_patch/releases) [![Stars](https://img.shields.io/github/stars/LhyCloud/AliceInCradle_nomosaic_patch?style=flat-square&logo=github&logoColor=white&label=stars&color=f5c518)](https://github.com/LhyCloud/AliceInCradle_nomosaic_patch/stargazers) [![Platform](https://img.shields.io/badge/platform-Windows_7%2B-0078D6?style=flat-square)](#)

![C++](https://img.shields.io/badge/C%2B%2B-v142_/_MSVC-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-.NET_Framework_4.7.2-512BD4?style=flat-square)
![IL rewrite](https://img.shields.io/badge/IL_rewrite-dnlib_4.5.0-5C2D91?style=flat-square)
![Engine](https://img.shields.io/badge/Game_Engine-Unity-000000?style=flat-square&logo=unity&logoColor=white)
![IDE](https://img.shields.io/badge/IDE-Microsoft_Visual_Studio_2019-5C2D91?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjEuNDAgMS40MCAyMS4yMCAyMS4yMCI%2BPHBhdGggZmlsbD0iI2ZmZmZmZiIgZD0ibTE3IDguNWwtNC43NSAzLjgyTDE3IDE2ek00LjcgMTguNEwyIDE2Ljd2LTlsMy0xbDQuMyAzLjMzTDE4IDJsNCAyLjVWMjBsLTUgMmwtNy42Ni03LjM0ek01IDE0bDEuODYtMS43Mkw1IDEwLjV6Ii8%2BPC9zdmc%2B)

[快速開始](#快速開始) · [功能](#功能) · [項目結構](#項目結構) · [實現原理](#實現原理) · [命令行用法](#命令行用法) · [常見問題](#常見問題)   
</div>

> [!WARNING]
> **此項目非官方開發，與AIC官方無任何聯繫**
> 
> 本項目僅用於個人學習與技術研究，不提供任何服務保證。使用者請自行確認當地法律法規，一切後果由使用者自行承擔。
> 

## 快速開始

1. 到 [Releases](https://github.com/LhyCloud/AliceInCradle_nomosaic_patch/releases/latest) 下載 **`AIC_nomosaic_patch.exe.zip`**
   （直接下 `.exe` 可能被瀏覽器攔截，選擇保留下載的文件，或者下載壓縮包）
2. 解壓到任意位置（也可放進遊戲目錄，程序會自動識別）
3. 雙擊運行 `AIC_nomosaic_patch.exe`
   - 放在遊戲目錄下啓動 → 自動識別路徑
   - 放在其他位置 → 手動選擇遊戲目錄（選擇遊戲主程序AliceInCradle.exe）
4. 點「安裝去碼補丁」，等 5–10 秒提示成功即可

遇到報錯？[常見問題及解決方案](#常見問題)

安裝前**請先關閉遊戲**，否則會提示「遊戲文件被佔用」。

## 功能
適配所有舊版本和未來新版本。  
下載工具，放到遊戲主程序AliceInCradle.exe所在的目錄運行。（放在遊戲目錄可自動識別，也可以放在任意位置手動選擇遊戲目錄）  
選擇安裝補丁，等待5-10s即可安裝成功。 
### 去除馬賽克
  
<img width="486" height="413" alt="image" src="https://github.com/user-attachments/assets/2a32b8af-1b0f-4518-889b-d6ebb7af2015" />

### 遊戲調試設置
點擊遊戲調試設置可快速修改debug設置。  

<img width="387" height="315" alt="image" src="https://github.com/user-attachments/assets/9d351c1d-0834-4cea-9c8e-a49e289b211b" />

### 移除虛擬機檢測
安裝虛擬機補丁可繞過虛擬機檢測，實現虛擬機遊玩。（官方不建議在虛擬機遊玩，此功能僅供開放愛好者研究使用，嚴禁用於違規用途）  

 <img width="387" height="318" alt="image" src="https://github.com/user-attachments/assets/3696145e-fd93-4688-9d9e-cae25cab0ee4" />

### 重算遊戲文件哈希
  
重算各dll的哈希值並寫回hash.txt。  

## 項目結構

```
AIC_patch.sln
├─ AIC_nomosaic_patch/        C++ 主程序
├─ AIC_nomosaic_patch_cmd/    C# 命令行核心
├─ AIC_Launcher/              C# 自制啓動器
└─ packages/dnlib.4.5.0/      dnlib 依賴包
```

自行編譯：VS2019 打開 `AIC_patch.sln`，配置選 **Release、MT、x64**（編譯產物在 `Release\` ）。
   
## 實現原理  
1.自動補丁工具原理  
根據路徑定位Assembly-CSharp.dll 使用dnlib修改FnDrawMosaic返回值實現補丁

2.版本檢測  
讀取文件夾名稱或讀取遊戲文件globalgamemanagers

3.調試設置  
解析_debug.txt，修改鍵值

4.虛擬機補丁  
替換舊啓動器（加了虛擬機檢測殼）爲自制啓動器，修改unsafeAssem.dll裏的硬件校驗  

<!--
## 手動安裝方法（不推薦） 
下載對應版本補丁壓縮包，解壓後覆蓋遊戲裏的 Assembly-CSharp.dll 文件（已停止支持，新版本請使用自動補丁工具！）
-->

## 命令行用法

實際改寫由 `AIC_nomosaic_patch_cmd.exe` 完成（可單獨使用）：

| 參數 | 必填 | 說明 |
| --- | --- | --- |
| `-dll <路徑>` | 是 | 要處理的 DLL，去碼用 `Assembly-CSharp.dll`，虛擬機補丁用 `unsafeAssem.dll` |
| `-m <true\|false>` | 是（去碼） | `false` = 關閉馬賽克繪製（安裝補丁）；`true` = 恢復原樣 |
| `-vm <install\|uninstall>` | 是（虛擬機） | 安裝 / 還原虛擬機檢測繞過 |
| `-out <路徑>` | 否 | 輸出文件；缺省直接覆蓋 `-dll` 指定的文件 |

示例：

```bat
:: 安裝去碼
AIC_nomosaic_patch_cmd.exe -m false -dll "D:\Games\AIC\AliceInCradle_Data\Managed\Assembly-CSharp.dll"

:: 安裝虛擬機繞過
AIC_nomosaic_patch_cmd.exe -vm install -dll "D:\Games\AIC\AliceInCradle_Data\Managed\unsafeAssem.dll"
```

已是目標狀態時輸出 `repeat`，不做任何寫入。

## 常見問題

**Q：提示修改失敗沒有具體報錯？**
關閉工具後右鍵以管理員身份運行。

**Q：提示「遊戲文件被佔用」？**
遊戲或殘留進程還在跑。關閉遊戲，並在任務管理器結束 `AliceInCradle.exe` 後重試。

**Q：提示找不到遊戲目錄 / notfound？**
確認選擇的是**含 `AliceInCradle_Data` 文件夾的那一層**目錄，而不是 `AliceInCradle_Data` 內部，也不是上一級父目錄。

**Q：遊戲更新後馬賽克又回來了？**
更新會覆蓋 `Assembly-CSharp.dll`，屬正常現象，**重新運行工具安裝一次**即可。

**Q：安裝成功但遊戲裏沒變化？**
1. 確認遊戲是**完全退出**後重新啓動的；
2. 確認安裝路徑與啓動的客戶端是同一份遊戲；
3. 少數版本把繪製入口改到了別的方法，請在 Issues 裏附上游戲版本號。

## 許可證與使用限制

本倉庫**未採用開源許可證**，作者保留全部權利。允許：

- 個人下載、使用、自行編譯；
- 轉載**指向本倉庫的鏈接**。

禁止：

- 二次打包、重新分發二進制（尤其是加殼/加廣告後分發）；
- 任何商業用途；
- 用於違反遊戲用戶協議或當地法律法規的用途。

本軟件按「現狀」提供，不附帶任何擔保；使用造成的任何後果由使用者自行承擔。
