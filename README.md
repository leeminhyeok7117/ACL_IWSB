# ACL IWSB — 큐브위성 노드 간 IQ 측정 · 무선(OTA) 펌웨어 업데이트

EFR32FG12P(Silicon Labs) 기반 큐브위성 무선 노드 5개(Master 1 + Slave 4)의 펌웨어 저장소입니다. 두 가지 기능을 담고 있습니다.

1. **IWSB 측정 미션** — 노드들이 서로 번갈아 신호를 쏘고, 나머지 노드가 그 순간의 원시 IQ 샘플을 취득해 탑재컴퓨터(OBC)로 내려보냅니다. 날개 전개각 추정에 쓰이며, IQ 해석과 각도 계산은 지상에서 합니다. 노드는 취득과 전달만 담당합니다.
2. **무선(OTA) 펌웨어 업데이트** — OBC가 넘겨준 펌웨어 이미지를 Master가 Slave에 배포합니다. 검증 후 설치와 자동 롤백으로, 접근할 수 없는 궤도상 노드가 잘못된 이미지 때문에 영구 손실되는 것을 막습니다.

두 기능은 같은 펌웨어 안에 함께 들어 있고, OTA가 진행되는 동안에는 측정이 자동으로 양보합니다.

---

## 1. 저장소 구성

각 폴더는 Simplicity Studio v5 프로젝트입니다.

| 폴더 | 내용 | 상태 |
|------|------|------|
| `cubesat_TX_IWSB/` | Master. OTA 서버 + IWSB 측정 오케스트레이터 + OBC SPI/I2C 슬레이브 | **현재 개발본** |
| `cubesat_RX_IWSB/` | Slave. OTA 클라이언트 + IWSB 측정(송신원/청취자) + IQ 리포트 | **현재 개발본** |
| `bootloader-storage-spiflash-sfdp-single/` | Gecko Bootloader (외부 SPI 플래시, 단일 슬롯) | 사용 중 |
| `cubesat_TX/`, `cubesat_RX/` | OTA 전용 기준 펌웨어 (IWSB 측정 없음) | 기준본 |
| `cubesat_TX_IWSB_fix/` | `cubesat_TX_IWSB`의 2026-08-11 시점 사본 | 보관용 |
| `cubesat_RX_test/` | TDMA push 방식의 이전 세대 RX | 보관용 |
| `sdr_test/` | RAIL 단독 시험 — BTN0로 고정 패킷 10,000개 연속 송신 + I2C 펌웨어 수신 시험 | 실험 |
| `rail_soc_empty/` | RAIL 빈 예제 | 실험 |
| `BRD4253A_EFR32FG12_spi_slave_interrupt/` | Silicon Labs USART SPI 슬레이브 예제 (OBC SPI 구현 참고용) | 참고 |
| `SDR_CONTROLLER/` | 다른 저장소를 가리키는 링크만 등록되어 있고, 내용은 이 저장소에 없음 | — |
| `*.zip` | 특정 날짜의 `cubesat_TX_IWSB` / `cubesat_RX_IWSB` 묶음 | 보관용 |

관련 문서: [OTA_VERSION_COMPARISON.md](OTA_VERSION_COMPARISON.md) — OTA 펌웨어 ver1 → ver2 변경 기록.

`cubesat_*_IWSB`의 주요 소스:

```
app_init.c      부팅 순서: 부트로더 → 롤백 가드 → 보안키 → 네트워크 → (TX) OBC SPI/I2C 슬레이브
app_process.c   메인 로직: 측정 상태머신, OTA 상태머신, 폴링, OBC 명령 처리
app_process.h   RF 메시지 타입, 측정 타이밍 상수 (TX와 RX가 같은 값을 써야 함)
iq_capture.c/h  RAIL IQ 캡처, 연속 송신(PN9), OBC 리드백 프레임 정의
fw_guard.c/h    롤백 가드 (golden 이미지 A/B, 부팅 카운터, 워치독)
app_cli.c       지상 시험용 CLI
```

---

## 2. 시스템 구성

| 노드 | 프로젝트 | Connect 역할 | 측정에서의 ID |
|------|----------|--------------|----------------|
| Master | `cubesat_TX_IWSB` | Coordinator (Sink) | `0` |
| Slave ×4 | `cubesat_RX_IWSB` | End Device (Sensor) | `1`~`4` (`device_id`) |

```mermaid
flowchart LR
    GS[지상국] --> MOBC[Main OBC]
    MOBC --> AOBC["AP_OBC<br/>(SPI/I2C 마스터)"]
    AOBC <-->|"SPI 또는 I2C"| TX["Master<br/>cubesat_TX_IWSB"]
    TX <-->|Connect RF| RX1["Slave 1"]
    TX <-->|Connect RF| RX2["Slave 2"]
    TX <-->|Connect RF| RX3["Slave 3"]
    TX <-->|Connect RF| RX4["Slave 4"]
    TX --- FLASH[("외부 SPI 플래시")]
```

| 항목 | 값 |
|------|-----|
| MCU | EFR32FG12P433F1024 (개발보드 BRD4253A는 GL125, 위성보드는 GM48 패키지) |
| SDK | Gecko SDK 4.5.0 (Flex SDK, Silicon Labs Connect 스택) |
| 무선 채널 | 915.0 MHz + 0.4 MHz × 채널번호, 채널 0~20 (915.0~923.0 MHz) |
| 네트워크 | 스타 토폴로지, PAN ID `0xFFFF`, AES-128 보안 |
| home 채널 | 네트워크를 만들 때의 기본 채널. 측정할 때만 다른 채널로 잠깐 옮겼다가 돌아옴 |
| 커스텀 엔드포인트 | `0x02` (OTA 플러그인은 13번을 사용) |

평상시 Master는 5초 주기로 각 Slave를 폴링합니다. Slave는 `device_id`, 펌웨어 버전, 롤백 가드 상태(golden 보유 여부, probation, 활성 슬롯 A/B)를 응답합니다.

---

## 3. IWSB 측정 미션

### 3.1 전체 흐름

OBC가 명령 `0x05` 하나를 보내면 Master가 **스윕 100회**를 자동으로 수행합니다. 100회분을 한꺼번에 담을 RAM이 없으므로, 스윕 1회가 끝날 때마다 결과(배치)를 OBC가 가져가고 그 뒤에 다음 스윕을 시작합니다.

```mermaid
sequenceDiagram
    participant OBC as AP_OBC
    participant TX as Master
    participant RX as Slave ×4

    OBC->>TX: 0x05 (미션 시작)
    loop 스윕 100회
        loop 25 라운드 (송신원 5 × 채널 5)
            TX->>RX: MEAS_CMD (송신원, 채널) 브로드캐스트
            Note over TX,RX: 전 노드가 측정 채널로 이동
            Note over TX,RX: 송신원은 PN9 연속 송신, 나머지 4개 노드는 IQ 캡처
            Note over TX,RX: 전 노드가 home 채널로 복귀
            RX->>TX: IQ_REPORT (레코드당 조각 4개)
        end
        Note over TX: 배치를 리드백 프레임으로 준비
        OBC->>TX: 프레임 읽기 (헤더의 batch_ready 확인 후 전체 회수)
        OBC->>TX: 0x06 (배치 수신 확인)
    end
```

### 3.2 스윕 1회의 구조

- **송신원**: Master(0) → Slave 1 → 2 → 3 → 4 순서.
- **채널**: `{0, 5, 10, 15, 20}` = 915.0 / 917.0 / 919.0 / 921.0 / 923.0 MHz (`meas_ch_list[]`).
- **라운드**: 송신원 5 × 채널 5 = 25회. 라운드마다 나머지 4개 노드가 청취하므로 **스윕당 레코드 100개**(20개 링크 × 5채널)가 나옵니다.
- **소요 시간**: 라운드당 약 0.78초, 스윕 1회 약 19초.

라운드 1회의 타이밍(`app_process.h`):

| 시점 | 동작 |
|------|------|
| 0 ms | Master가 `MEAS_CMD` 브로드캐스트 |
| +30 ms | 측정 채널로 전환 (방송이 실제로 나갈 시간을 준 뒤) |
| 슬롯 20~230 ms | 송신원이 PN9 스트림을 연속 송신 |
| 슬롯 80 ms | 청취 노드가 IQ 버스트 1회 캡처 |
| 슬롯 250 ms | 스트림 정지, 전 노드 home 채널 복귀 |
| 이후 500 ms | 리포트 수집. Slave는 `50 + 28 × ((device_id − 1) × 4 + 조각번호)` ms에 조각을 보내 서로 겹치지 않게 함 |

짧은 비콘 패킷 대신 연속 송신을 쓰는 이유는, IQ 캡처 창이 매우 짧아 패킷과 겹칠 확률이 사실상 0이었기 때문입니다. 송신원이 슬롯 내내 끊김 없이 쏘면 언제 캡처해도 신호가 담깁니다.

### 3.3 IQ 캡처 방식 (`iq_capture.c`)

- Connect 스택이 RAIL(라디오)을 패킷 모드로 소유하고 있고, RAIL의 IQ 출력은 패킷 수신과 동시에 쓸 수 없습니다. 그래서 측정 슬롯 안에서만 라디오를 잠깐 빌려 **IQ 모드 전환 → 캡처 → 패킷 모드 복원**을 합니다.
- 스택은 RAIL 핸들을 공개하지 않으므로, RAIL이 부팅 때 부르는 `RAILCb_SetupRxFifo()`를 재정의해 핸들을 얻습니다.
- 연속 송신도 RAIL 레벨에서 직접 수행합니다. Connect의 `emberStartTxStream()`은 네트워크에 가입한 상태에서는 거부되기 때문입니다.
- 샘플은 I/Q 각 16비트 부호 있는 정수입니다. 수신 시작 직후 이득이 정착하기 전의 48개를 버리고, 원시 샘플 8개당 1개를 남겨 **링크당 64개**를 기록합니다.

### 3.4 RF 메시지 (엔드포인트 `0x02`)

| 메시지 | 코드 | 방향 | 내용 |
|--------|------|------|------|
| `MEAS_CMD` | `0xC0` | Master → 전체 | `[seq][tx_id][ch][n]` 라운드 통지 |
| `IQ_REPORT` | `0xC3` | 청취자 → Master | `[seq][tx_id][ch][rx_id][frag_idx][n_frags][n_samp]` + IQ. 조각당 최대 20샘플(88바이트) |
| `IQ_RELAY` | `0xC4` | Slave → 형제(브로드캐스트) | Master로 직접 못 보낸 레코드를 형제가 대신 전달 (5절 참고) |
| `ID_ANNOUNCE` | `0xA0` | Slave → Master | `device_id` + EUI-64 |
| `POLL_REQUEST` / `POLL_RESPONSE` | `0xB0` / `0xB1` | Master ↔ Slave | 생존, 펌웨어 버전, 롤백 가드 상태 |
| `OTA_PREPARE` / `OTA_PREPARE_ACK` | `0xF0` / `0xF1` | Master ↔ Slave | OTA 수신 준비 |

`seq`는 라운드 번호가 아니라 **스윕 번호**입니다. 한 스윕의 레코드 100개가 같은 `seq`를 가지며, 라운드는 `(seq, tx_id, channel)` 조합으로 구분합니다. `MEAS_BEACON`(`0xC1`)과 `MEAS_REPORT`(`0xC2`)는 이전 RSSI 측정 방식의 메시지로, 코드에는 남아 있지만 현재 미션에서는 쓰지 않습니다.

### 3.5 OBC 인터페이스

Master는 SPI와 I2C 양쪽 모두 슬레이브이며, 어느 쪽으로든 같은 명령을 받습니다.

| | SPI | I2C |
|---|-----|-----|
| 주변장치 | USART0 | I2C0 |
| 핀 | PA0 = MOSI, PA1 = MISO, PA2 = SCLK, PA3 = CS_N | PC10 = SDA, PC11 = SCL |
| 설정 | 모드 0 (CPOL=0, CPHA=0), MSB first | 7비트 주소 `0x71` |

SPI가 USART0을 쓰므로 Master의 디버그 콘솔은 RTT입니다.

**명령** (첫 바이트가 명령 코드):

| 코드 | 이름 | 형식 | 동작 |
|------|------|------|------|
| `0x00` | DUMMY | — | 무시 |
| `0x01` | DATA | `[cc]` | 상태 로그 출력 |
| `0x02` | FW_UPDATE | `[cc][packet_num:2 LE][len:1][data:N]` | 펌웨어(GBL) 스트리밍. 마지막 패킷은 `packet_num = 0xFFFF` |
| `0x03` | ERASE | `[cc][slot]` | 스토리지 슬롯 지우기 |
| `0x04` | START | `[cc][target]` | OTA 시작. `0` = Master 자신, `1`~`4` = 해당 Slave |
| `0x05` | IQ_START | `[cc]` | IWSB 미션 시작 (스윕 100회) |
| `0x06` | IQ_READ | `[cc]` | 현재 배치를 정상 수신했다는 확인 → 다음 스윕 진행 |

길이가 규격과 맞지 않는 프레임은 실행하지 않습니다. SPI 읽기 중에 생기는 더미 바이트가 우연히 `0x03`(ERASE)으로 해석되는 사고를 막기 위한 것입니다.

**리드백 프레임** (고정 길이 33,155바이트 = 헤더 8 + 레코드 127칸 × 261):

| 오프셋 | 필드 | 설명 |
|--------|------|------|
| 0 | magic | `0xA5`. 유휴 상태의 MISO는 `0x5A` |
| 1 | mission_active | 1 = 미션 수행 중 |
| 2 | sweeps_done | 완료한 스윕 수 |
| 3 | sweeps_total | 100 |
| 4 | batch_ready | 1 = 이 프레임에 새 배치가 실려 있음 |
| 5 | n_records | 유효 레코드 수 |
| 6 | batch_seq | 배치 일련번호. 같은 배치를 다시 읽었는지 구분 |
| 7 | — | 0 |
| 8~ | 레코드 | `[tx_id][rx_id][channel][seq][n_samp]` + IQ 64샘플 (`I_lo I_hi Q_lo Q_hi`, 빈 자리는 0) |

EFR32는 슬레이브라 스스로 전송을 시작할 수 없습니다. 그래서 스윕이 끝나면 프레임을 미리 준비해 두고, OBC가 폴링해서 가져갑니다. 앞 8바이트만 읽으면 상태 확인, 전체를 읽으면 데이터 회수입니다.

- 레코드가 0개인 스윕도 프레임을 준비합니다. "스윕 1회 = 배치 1회 = `0x06` 1회" 대응을 유지하기 위해서입니다.
- OBC가 30초 안에 `0x06`을 보내지 않으면 그 배치를 버리고 다음 스윕으로 넘어갑니다.
- 스윕 1회가 60초를 넘으면 강제 중단하고, 스윕을 180초 동안 시작하지 못하면(OTA 진행, 네트워크 미형성 등) 미션을 포기합니다.

### 3.6 측정 중 안전장치

- **home 채널 감시**: 측정 중이 아닌데 라디오가 home 채널에 있지 않으면 매 tick마다 되돌립니다. Master가 측정 채널에 남으면 네트워크 전체가 끊기기 때문입니다.
- **스트림 감시 타이머**: 연속 송신이 400 ms를 넘기면 인터럽트에서 강제로 끕니다. tick이 밀려도 채널을 계속 점유하지 않습니다.
- **수신 복구**: IQ 캡처 후 패킷 수신 복원에 실패하면 tick에서 계속 재시도합니다.
- **OTA 우선**: OTA가 시작되면 측정을 즉시 중단하고 home 채널로 돌아갑니다. Slave도 OTA 다운로드 중에는 `MEAS_CMD`를 무시합니다.
- **부팅 사유 기록**: Master는 부팅 때 리셋 원인 레지스터(워치독, 전원, 소프트 리셋 등)를 로그로 남깁니다.

---

## 4. OTA 펌웨어 업데이트

### 4.1 절차

```mermaid
sequenceDiagram
    participant OBC as AP_OBC
    participant TX as Master
    participant RX as Slave

    OBC->>TX: ERASE(0x03) slot 0
    OBC->>TX: FW_UPDATE(0x02) … (청크마다 되읽어 검증)
    OBC->>TX: START(0x04) target=N
    TX->>RX: OTA_PREPARE
    RX->>TX: OTA_PREPARE_ACK (슬롯 지우기 완료)
    TX->>RX: 이미지 배포 (Connect Unicast OTA)
    RX-->>RX: bootloader_verifyImage()
    TX->>RX: 부트로드 요청
    RX-->>RX: fw_guard_arm_pending() → 재부팅·설치
    RX->>TX: 재가입 + ID_ANNOUNCE
```

- `target = 1`~`4`: 해당 Slave로 배포합니다. OBC는 `START` 한 번만 보내면 되고, 나머지는 Master의 상태머신이 진행합니다. Slave가 준비 응답을 하지 않으면 3회까지 재시도한 뒤 대기 상태로 돌아갑니다.
- `target = 0`: Master 자신에게 설치합니다(`verifyImage → setImageToBootload → fw_guard_arm_pending → rebootAndInstall`). Master는 단일 장애점이라 실패하면 모든 Slave로 가는 OTA 경로가 끊깁니다.
- 배포가 끝나도 이미지는 슬롯에 남아 있어, 같은 이미지를 다른 Slave에 바로 다시 배포할 수 있습니다.

### 4.2 3단계 방어

| 단계 | 방어 |
|------|------|
| 수신 | 청크를 쓴 직후 같은 영역을 되읽어 비교. 누적 오프셋이 슬롯 크기를 넘으면 중단 |
| 설치 | `bootloader_verifyImage()`가 성공한 경우에만 설치. 실패하면 현재 펌웨어 유지 |
| 부팅 | 롤백 가드(`fw_guard`) — 아래 표 |

| 롤백 가드 상태 | 동작 |
|----------------|------|
| 설치 직전 | `fw_guard_arm_pending()` — 다음 부팅을 probation으로 표시 |
| probation 부팅 | 부팅 카운터 증가 |
| 정상 확인 | 네트워크가 15초 연속 유지되면 현재 이미지를 golden으로 저장하고 카운터 초기화 |
| 확인 실패 | 180초 안에 정상 확인이 안 되면 스스로 리셋 |
| 5회 누적 | 외부 플래시의 golden 이미지로 자동 복구 설치 |

- golden은 A/B 두 영역을 번갈아 씁니다. 비활성 영역에 쓰고 되읽어 검증한 뒤 NVM3의 활성 표시를 바꾸므로, 도중에 전원이 꺼져도 기존 golden이 남습니다.
- 워치독(WDOG0, 약 128초)이 함께 동작해 멈춘 펌웨어를 리셋합니다.
- Master의 SLOT0는 자기 펌웨어와 Slave용 펌웨어가 함께 쓰는 공간입니다. 그래서 Master는 자기 OTA 직후(probation)에만 golden을 저장합니다(`FW_GUARD_CAPTURE_ON_BOOTSTRAP = 0`). Slave용 이미지가 Master의 golden으로 저장되는 것을 막기 위해서입니다.

### 4.3 Slave 네트워크 자가복구

- 재가입 간격을 2초에서 20초까지 늘려 가며 재시도합니다.
- 전송이 3회 연속 실패하면 재가입합니다. OTA 다운로드 중에는 하지 않습니다.
- 5분 동안 가입하지 못하면 칩을 리셋합니다.
- 노드 ID가 `0x0000`(코디네이터)으로 잘못 복원되면 네트워크 상태를 지우고 재부팅합니다.

### 4.4 Slave `device_id` 정하기

`cubesat_RX_IWSB/app_process.h`의 `MY_DEVICE_ID_FALLBACK`으로 정합니다.

| 값 | 동작 |
|----|------|
| `1`~`4` | 그 보드는 반드시 이 ID. NVM3 저장값과 다르면 덮어씀. **첫 설치 때 보드별로 따로 빌드** |
| `0xFF` | NVM3에 저장된 ID를 사용. 이후 업데이트는 **이미지 하나로 4개 보드 공통** |

보드의 EUI-64를 알고 있으면 `g_eui64_map[]`에 적어 첫 설치도 이미지 하나로 할 수 있습니다. EUI-64는 Master 로그의 `ID_ANNOUNCE` 출력이나 `commander device info`로 확인합니다.

---

## 5. 현재 상태와 알려진 한계

- **지상 시험**: 2026-08-12 커밋 기록 기준으로 100회 중 약 55회 성공 단계입니다.
- **중계(`IQ_RELAY`)**: Slave 쪽 송신·전달은 구현되어 있지만, Master(`cubesat_TX_IWSB/app_process.c`)에는 `0xC4`를 받아 처리하는 코드가 아직 없습니다. 형제가 대신 보낸 조각은 Master에서 버려집니다.
- **측정 채널 목록**: `meas_ch_list[]`에 home 채널(0)이 들어 있습니다. 같은 파일의 주석은 home 채널에서 연속 송신하면 폴링과 재가입이 막히므로 넣지 말라고 설명하고 있어, 코드와 주석이 어긋나 있습니다.
- **`0x01` DATA 명령**: 로그만 남기고 OBC로 돌려주는 응답은 없습니다.
- **`ota_start` CLI**: I2C 없이 OTA를 시작하는 시험 전용 명령입니다. 비행 전에 제거할 대상으로 표시되어 있습니다.
- **첫 OTA**: golden 이미지가 아직 없어 롤백으로 보호되지 않습니다.
- **TX/RX 교차 설치**: `verifyImage`는 이미지가 Master용인지 Slave용인지 구분하지 못합니다. 운용 규칙으로 피해야 합니다.
- **외부 플래시 크기**: 롤백 영역과 로그 영역은 4 MB 플래시를 전제로 합니다. 플래시가 작으면 해당 기능이 스스로 꺼집니다.

---

## 6. 메모리 맵

**외부 SPI 플래시 (4 MB)**

| 주소 | 크기 | 용도 |
|------|------|------|
| `0x000000` | 512 kB | SLOT0 — OTA 이미지 저장 (부트로더 스토리지) |
| `0x180000` | 256 kB | golden A |
| `0x1C0000` | 256 kB | golden B |
| `0x200000` | 2 MB | RSSI 로그 (Master 전용. 현재 IQ 미션에서는 쓰지 않음) |

IQ 측정 결과는 플래시에 쓰지 않고 RAM 링버퍼(127 레코드)에서 OBC로 바로 넘깁니다.

**NVM3 키**

| 키 | 노드 | 용도 |
|----|------|------|
| `0x0001` | Slave | `device_id` |
| `0x0002` | Master | Slave 목록 (리셋 후 복원) |
| `0x0003` | 공통 | 롤백 가드 상태 |
| `0x0010` | Master | RSSI 로그 쓰기 위치 |

---

## 7. 빌드와 플래싱

### 7.1 준비

1. Simplicity Studio v5와 Gecko SDK 4.5.0(Flex SDK 포함)을 설치합니다.
2. File → Import로 프로젝트 폴더를 불러옵니다.
3. Simplicity Commander를 PATH에 등록합니다 (`.../SimplicityStudio/v5/developer/adapter_packs/commander`).

빌드 폴더(`GNU ARM v12.2.1 - Default/`)의 makefile과 오브젝트 파일은 Studio가 빌드할 때마다 다시 만들기 때문에 저장소에 넣지 않습니다(`.gitignore`). 펌웨어 결과물(`.s37`, `.hex`, `.bin`, `.gbl`, `.axf`)은 들어 있습니다.

### 7.2 최초 플래싱 (J-Link, 보드당 1회)

```bash
# 1) 부트로더 — 1단계 부트로더가 들어 있는 combined 파일을 써야 함
commander flash bootloader-storage-spiflash-sfdp-single/artifact/bootloader-storage-spiflash-sfdp-single-combined.s37

# 2) 애플리케이션
commander flash cubesat_TX_IWSB.s37     # Master 보드
commander flash cubesat_RX_IWSB.s37     # Slave 보드 (device_id별로 빌드, 4.4절)
```

`.bin`은 주소 정보가 없어 부트로더를 덮어쓸 수 있으므로 `.s37`이나 `.hex`를 씁니다.

### 7.3 OTA용 이미지 만들기

```bash
commander gbl create app.gbl --app app.s37
```

각 프로젝트의 `connect_create_gbl_image.sh` / `.bat`로도 만들 수 있습니다. 압축과 서명은 부트로더에 해당 구성요소가 있을 때만 쓰며, 이 프로젝트는 기본 GBL로 동작합니다.

### 7.4 부트로더 설정

| 설정 | 값 |
|------|-----|
| 구성요소 | `bootloader_common_storage_single`, `bootloader_spiflash_storage_sfdp` |
| `BTL_STORAGE_BASE_ADDRESS` | `0` |
| `SLOT0_START` / `SLOT0_SIZE` | `0` / `524288` |

### 7.5 예제에서 프로젝트를 새로 만들 때

기반 예제는 Master가 **Connect - SoC Sink**, Slave가 **Connect - SoC Sensor**입니다. 추가한 주요 구성요소는 다음과 같습니다.

- 공통: NVM3 Default Instance(`nvm3_default`), Frequency Hopping(`connect_frequency_hopping`), Log(`app_log`), CLI
- Master: OTA Unicast Bootloader Server, Bootloader Application Interface, I2C(`emlib_i2c`), DMADRV, IO Stream RTT, Simple LED(`led0`)
- Slave: OTA Unicast Bootloader Client, Connect OTA Bootloader Interface, Watchdog(`emlib_wdog`), IO Stream(VCOM)

정확한 목록은 각 프로젝트의 `.slcp` 파일에 있습니다.

---

## 8. 지상 시험용 CLI (Master)

| 명령 | 용도 |
|------|------|
| `iq_start` | 미션 시작 (OBC의 `0x05`와 같은 경로) |
| `iq_abort` | 미션 중단 |
| `iq_status` | 쌓인 IQ 레코드 수 |
| `iq_auto` | 배치 자동 회수 켜기/끄기. OBC 없이 시험할 때 사용하며 비행 기본값은 끔 |
| `iq_dump` | 쌓인 IQ 레코드 출력 |
| `spi_stat` / `spi_clear` | SPI 슬레이브 진단 (수신 바이트 수, CS 엣지 수, 오버런 등) |
| `spi_inject` | 실제 SPI 없이 명령 처리 경로만 시험 |
| `slave_list` / `poll_status` | 등록된 Slave와 폴링 상태 |
| `ota_target` / `ota_start` | OTA 대상 지정 / 시험용 OTA 시작 |
| `meas`, `meas_stat`, `meas_clear`, `meas_auto` | 스윕 1회 실행과 RSSI 로그 관리 |

미션 중 Master 로그에는 스윕마다 `[HEALTH]` 줄이 찍힙니다. 노드별 레코드 수, `ID_ANNOUNCE` 수신 횟수, 자식 테이블 점유를 보여 주므로, Slave에 콘솔을 붙이지 못해도 "네트워크에서 빠졌는지"와 "붙어 있는데 측정만 실패하는지"를 구분할 수 있습니다.

---

## 9. 참고 문서

- [UG435.06: Bootloading and OTA with Silicon Labs Connect](https://www.silabs.com/documents/public/user-guides/ug435-06-bootloading-and-ota-with-connect-v3x.pdf)
- [UG489: Silicon Labs Gecko Bootloader User Guide (GSDK 4.0+)](https://www.silabs.com/documents/public/user-guides/ug489-gecko-bootloader-user-guide-gsdk-4.pdf)
- [Connect Stack API Reference — OTA Unicast Bootloader](https://docs.silabs.com/connect-stack/latest/connect-stack-api/ota-unicast-bootloader-server)
- [UG162: Simplicity Commander Reference Guide](https://www.silabs.com/documents/public/user-guides/ug162-simplicity-commander-reference-guide.pdf)
- [AN1135: Using Third Generation Non-Volatile Memory (NVM3)](https://www.silabs.com/documents/public/application-notes/an1135-using-third-generation-nonvolatile-memory.pdf)

---

*Yonsei ACL — IWSB CubeSat*
