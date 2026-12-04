# RL78／F24 Custom Transfer 參考目標

[繁體中文](README.zh-TW.md) | [English](README.md)

此 CS+ 工程提供非破壞性的 `Custom Transfer` 流程，驗證 PC → MCU CAN host → CAN → MCU device 的 request／response，不擦除或寫入 App Flash。

## 公開範例與 checkout 配置

- [本 CAN Transfer 量測](https://github.com/released/RL78_F24_CAN_Transfer)
- [配對 Boot 工程](https://github.com/released/RL78_F24_Boot_loader_CAN)
- [配對 CAN App 工程](https://github.com/released/RL78_F24_Boot_loader_CAN_app)
- [Tool 操作指南](https://released.github.io/slide_simple_renesas_isp_tool/)
- [Boot／App 移植指南（繁中）](https://released.github.io/slide_boot_loader_for_RL78/#boot-app-porting)

Transfer 工程包含自己的 SC output、HAL APIs 與建置工具。

- Transfer 是以燒錄器安裝的 standalone 映像，不是 Boot-aware App 或 update BIN。
- 安裝時會取代 reset／vector 區域的 Boot。傳輸測試後須安裝 Boot／App，才能使用韌體更新流程。

## 硬體與 CAN 設定

| 項目 | 設定 |
| --- | --- |
| MCU | RL78／F24 R7F124FPJ5xFB，256 KiB code flash、24 KiB RAM |
| Clock | X1 4 MHz → PLL 80 MHz → CPU／CAN 40 MHz |
| CAN | Classical、standard 11-bit IDs、500 kbit/s |
| Pins | P10 TX／P11 RX，P12 LOW 啟用 transceiver normal operation |
| Request／response | `0x710`／`0x711`，exact filter `0x710/0x7FF` |
| Debug UART0 | 115200 8-N-1，P15 TX／P16 RX |
| Identity | Target `0xF24B`，DEVICE_INFO 回傳八字元 part prefix |

CAN TAB 選 `Custom Transfer`，`CAN Upgrade` 為不同流程。須確認實際 transceiver 電源、standby、共地、終端電阻與相同 bitrate。

## UART 比對 trace

`can_transfer_config.h` 的 `CAN_TRANSFER_UART_TRACE_ENABLE` 預設為 `1U`。Main loop 列印完整 request／response frames，PING 範例如下：

```text
TRACE CT RX id=0x710 dlc=8 data=[A5 01 01 02 12 34 56 9A] seq=1 command=0x02 crc=OK
TRACE CT TX id=0x711 dlc=8 data=[5A 01 01 02 12 34 56 DE] seq=1 command=0x02 crc=OK
```

- 最後一 byte 是 bytes 0..6 的 CRC8／ATM，須比較實際擷取資料。
- `CAN_TransferProtocol_Process()` 在 main loop 執行。Interrupt handlers 不解析 request、不列印文字，也不等待 UART。

Startup 也會回報初始化明細：

```text
clock status: OK; X1=4M PLL80 CPU/CAN40
CAN init: OK result=0x0000 stage=<stage> global_status=<raw status> channel_status=<raw status>
CAN config: Classical 500K request=0x710 response=0x711 filter=0x710/0x7FF STB=P12_LOW
hardware_init finish
```

`result=0x0000` 代表初始化成功。應記錄實際 stage／status，placeholder 不是預期數值。`STB=P12_LOW` 描述 MCU latch，不是 transceiver 電壓量測。

- Main loop 擷取並清除 Classical CAN flags，更新 GET_STATS 的 warning／passive／bus-off counters 與 last flags。
- UART 摘要最多每 250 ms 一次。重複 flags 可能合併，counter 代表擷取到的觀察，不保證涵蓋每次實體錯誤。
- 詳見 [Custom Transfer 診斷](https://released.github.io/slide_simple_renesas_isp_tool/#transfer-diagnostics)。

比對擷取流程：

1. 建置並以燒錄器安裝 `DefaultBuild/RL78_F24_CAN_Transfer.hex`。
2. 以 115200 baud 擷取 Device UART0。
3. Tool 執行 Probe Host，選 Custom Transfer，啟用 `Detailed trace (slower)` 與 `Start Log`，再 discovery 與 Transfer Test。
4. 比較 PC TX 對 Device RX、Device TX 對 PC RX：ID、DLC、全部八 bytes、sequence、command 與 CRC。Timestamp 分屬不同時鐘。

- 已驗證的 Tool／UART 擷取見 [F24 Device Transfer 範例](https://released.github.io/slide_simple_renesas_isp_tool/#f24-custom-transfer-example)。
- 量測 throughput／queue／timing 時，將 trace define 設為 `0U` 並 clean rebuild。Error capture／GET_STATS 仍保留，blocking UART 文字則會改變 main-loop timing。

## 建置與產物

以 CS+ 與 CC-RL 開啟此工程的 `.mtpj`，執行 **Build / Rebuild**。既有工程建置 hooks 會自動執行。

<details><summary>選用命令列建置</summary>

可直接使用 CS+／CC-RL 建置。以下為在此 Transfer 目錄透過 Windows PowerShell 5.1 執行的替代入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

</details>

Helper 準備工程、呼叫 clean build、檢查 CS+ summary 並封裝 HEX，不需要安裝 Python 或 SRecord。

| 檔案 | 用途 |
| --- | --- |
| `DefaultBuild/RL78_F24_CAN_Transfer.hex` | Standalone 燒錄映像，Git 發布保留此檔 |
| `DefaultBuild/RL78_F24_CAN_Transfer.mot`／`.map` | 本地 compiler／section 檢查輸入，建置時重新產生 |

本地 `tmp/` outputs 不納入發布。[發布流程](https://github.com/released/simple_renesas_isp_tool/blob/main/docs/GITHUB_PUBLISH_zh-TW.md)封存其他 DefaultBuild 檔案，不刪除復原副本。

## 驗證要求

所選工程的 CS+ hooks 檢查其 linked image。選用 native register／protocol models 屬於維護者驗證，使用既有 MSVC 環境。

- Model coverage 包含 initialization stages、flag capture／clear、statistics、trace settings 與 timer wrap，與一般 CS+ 韌體建置分開。
- 一般 discovery 與 Transfer Test 已驗證。Waveform 量測、長時間壓力及注入故障復原仍各自需要實板紀錄。

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## UART0 本機 reset

- 診斷 UART0 使用 115200、8-N-1。Terminal TX 接 Device UART0 RX，兩端共地。
- 傳送 `z` 或 `Z`，由前景迴圈要求一般 MCU reset。
- App 重啟沿用既有 Boot／App 驗證流程。Tool Enter Boot 仍為獨立的更新模式操作。

## 角色與啟動流程

- 角色：Transfer。
- [F24／CAN Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-f24-can)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
