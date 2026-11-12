# Basys3 Stopwatch & Watch

Basys3 FPGA(Artix-7)에서 동작하는 스톱워치와 시계를 Verilog로 설계하고 검증한 2인 팀 프로젝트입니다. 스위치 하나로 두 모드를 전환하며 4자리 FND에 시간을 표시합니다. 스톱워치는 상승/하강 카운트와 최대 5개의 기록 저장·조회 기능을, 시계는 자릿수 단위 시간 설정 기능을 가집니다.

- **담당 (이도성):** Stopwatch 설계 및 검증 — 다중 시간 기록 저장/출력 기능(Record, Mux_8x4) 구현
- **팀원 (이기광):** Watch 설계 및 검증 — 시간 재설정 기능 구현

> 📑 발표 자료: [Project_STOPWATCH_WATCH.pdf](docs/Project_STOPWATCH_WATCH.pdf)

## System Overview

[![System Overview](docs/system_overview.png)](docs/system_overview.png)

### System Flow

1. **btn_debounce (입력 정제)** — 보드 버튼 4개(L/U/R/D)의 떨림을 제거하고 1클럭 펄스로 만듭니다.
2. **i_demux (입력 분배)** — `sw[1]` 값에 따라 버튼과 스위치 입력을 Watch 또는 Stopwatch 중 한쪽으로만 전달합니다.
3. **Watch / Stopwatch (시간 생성)** — 두 모듈은 항상 백그라운드에서 동작하며 각자 시/분/초/msec 값을 출력합니다.
4. **o_mux (출력 선택)** — `sw[1]` 값에 따라 표시할 시간을 선택합니다.
5. **fnd_controller (표시)** — `sw[0]` 값에 따라 `시:분` 또는 `초:msec`를 4자리 FND에 동적 구동으로 표시합니다.

[![Top Schematic](docs/top_schematic.png)](docs/top_schematic.png)

## 주요 기능

| 모드 | 버튼 | 동작 |
| --- | --- | --- |
| Stopwatch (`sw[1]=0`) | btn_L | Run / Stop |
| | btn_R | Clear (시간 및 기록 초기화) |
| | btn_U | 상승 / 하강 카운트 전환 |
| | btn_D | RUN 중 현재 시간 기록 (최대 5개) |
| | `sw[2]=1` + btn_L / btn_R | 저장된 기록 이전 / 다음 조회 |
| Watch (`sw[1]=1`) | btn_D | RUN ↔ EDIT TIME 전환 |
| | btn_L / btn_R | 수정할 자릿수 선택 (선택 자리 dot 점등) |
| | btn_U | 선택한 자릿수 +1 |

| 입출력 | 동작 |
| --- | --- |
| `sw[0]` | 표시 모드 전환 (`시:분` ↔ `초:msec`) |
| `sw[1]` | Watch / Stopwatch 전환 |
| `led[1:0]` | 현재 스위치 상태 표시 |
| FND | 4자리 시간 표시, dot으로 0.5초 깜빡임 또는 편집 자릿수 표시 |

## 상태 머신

### Stopwatch Control Unit

[![Stopwatch FSM](docs/stopwatch_fsm.png)](docs/stopwatch_fsm.png)

STOP, RUN, CLEAR, MODE, RECORD 5개 상태로 구성됩니다. 상태 출력은 Moore 방식으로 두고, RUN 상태에서 `btn_D` 입력이 들어오는 순간 기록 펄스를 내보내는 RUN → RECORD 전이만 Mealy 방식으로 설계했습니다.

### Watch Control Unit

[![Watch FSM](docs/watch_fsm.png)](docs/watch_fsm.png)

RUN과 EDIT TIME 2개 상태로 구성됩니다. `o_edit_time`은 상태로만 결정되는 Moore 출력이고, `o_left`/`o_right`는 EDIT TIME 상태에서만 입력을 그대로 통과시키는 Mealy 출력입니다.

## 구현 상세

### ① Stopwatch Record: 시프트 레지스터 기반 기록 저장

[![Stopwatch Block](docs/stopwatch_block.png)](docs/stopwatch_block.png)

- 시/분/초/msec(5+6+6+7비트)을 **24비트 하나로 묶어** `w_record[0:4]` 5칸에 저장합니다.
- 기록 신호가 들어오면 새 값은 `w_record[4]`에 저장되고 기존 값은 한 칸씩 밀려나, 가장 오래된 값부터 자동으로 버려집니다.
- `sw[2]=1`이면 `counter`(0~4) 값에 해당하는 기록을 출력하고, `btn_L`/`btn_R`로 counter를 순환시켜 기록을 조회합니다.

### ② Mux_8x4: 실시간 시간 / 기록 선택

[![Stopwatch Schematic](docs/stopwatch_schematic.png)](docs/stopwatch_schematic.png)

- datapath의 실시간 시간과 Record의 저장 시간 중 하나를 선택해 출력합니다.
- 기록 조회 중에도 스톱워치는 계속 동작하며, `sw[2]`를 내리면 진행 중이던 시간이 다시 표시됩니다.

### ③ Watch: Bin to BCD / BCD Combiner

[![Watch Schematic](docs/watch_schematic.png)](docs/watch_schematic.png)

- **Bin to BCD:** 시간 값을 십의 자리와 일의 자리로 분리합니다. 나눗셈 대신 **크기 비교와 감산**으로 구현했습니다. (예: 48 → `ten=4`, `unit=8`)
- **BCD Combiner:** EDIT TIME 모드에서 자릿수 단위로 수정한 값을 다시 이진수로 합칩니다. 곱셈 대신 **비트 시프트**로 ×10을 구현했습니다.

```verilog
assign hour_edit = (hour_ten << 3) + (hour_ten << 1) + hour_unit;  // x10 = x8 + x2
```

## 시뮬레이션

### Stopwatch 기록 저장 / 출력

| 1~2번 저장 | 5번 저장 | 6번 저장 (가장 오래된 값 삭제) |
| --- | --- | --- |
| [![](docs/simulation/stopwatch_record_1_2.png)](docs/simulation/stopwatch_record_1_2.png) | [![](docs/simulation/stopwatch_record_5.png)](docs/simulation/stopwatch_record_5.png) | [![](docs/simulation/stopwatch_record_6.png)](docs/simulation/stopwatch_record_6.png) |

[![Record Out](docs/simulation/stopwatch_record_out.png)](docs/simulation/stopwatch_record_out.png)

`sw[2]=1` 상태에서 counter가 0 → 4 → 0으로 순환하며 저장된 기록이 순서대로 출력되는 것을 확인했습니다.

### Watch 시간 설정

| EDIT TIME (hour_unit +1, min_ten +1 → RUN) | RUN |
| --- | --- |
| [![](docs/simulation/watch_edit_time.png)](docs/simulation/watch_edit_time.png) | [![](docs/simulation/watch_run.png)](docs/simulation/watch_run.png) |

## 트러블슈팅

### ① Stopwatch: msec·min 십의 자리 값이 튀는 현상

- **현상:** 보드에서 msec 십의 자리와 min 십의 자리 값이 비정상적으로 바뀌며 출력됨
- **원인:** MUX에 들어가는 입력 변수 `in5`의 비트 폭을 실제보다 1비트 적게 선언해, 상위 비트가 잘린 값이 출력됨
- **해결:** 시간 데이터 폭에 맞게 비트 폭을 다시 선언

| Before | After |
| --- | --- |
| msec 십의 자리, min 십의 자리 값이 불규칙하게 변함 | 모든 자릿수가 정상 표시됨 ([보드 동작 사진](docs/board_demo.jpg)) |

### ② Watch: Place 30-574 (스위치 입력이 BUFG에 연결됨)

[![Place Error](docs/troubleshooting/watch_place_error.png)](docs/troubleshooting/watch_place_error.png)

- **현상:** Implementation 중 클럭 전용 핀이 아닌 스위치 입력이 BUFG(클럭 버퍼)에 연결되려 하면서 `Place 30-574` 에러 발생
- **원인:** RTL Schematic으로 추적한 결과, 조합 회로 `always @(*)` 블록에서 **출력 초기화가 누락**되어 래치(LDCE)가 추론되었고, Vivado가 래치 enable로 쓰이는 스위치 신호에 BUFG를 자동 삽입함
- **해결:** 조합 회로의 모든 출력에 기본값을 지정해 래치 추론을 제거

| 추론된 래치 | LDCE 프리미티브 |
| --- | --- |
| [![](docs/troubleshooting/watch_latch_schematic.png)](docs/troubleshooting/watch_latch_schematic.png) | [![](docs/troubleshooting/watch_ldce.png)](docs/troubleshooting/watch_ldce.png) |

## 하드웨어

### Board

| 항목 | 사양 |
| --- | --- |
| 보드 | Digilent Basys3 |
| FPGA | Xilinx Artix-7 `XC7A35T-1CPG236C` |
| 클럭 | 100 MHz |

### Pin Map

| 기능 | 핀 | 설정 |
| --- | --- | --- |
| clk | W5 | 100 MHz (`create_clock -period 10.00`) |
| reset | U18 (btnC) | LVCMOS33 |
| btn_U / btn_L / btn_R / btn_D | T18 / W19 / T17 / U17 | LVCMOS33 |
| sw[0] / sw[1] / sw[2] | V17 / V16 / W16 | LVCMOS33 |
| led[0] / led[1] | U16 / E19 | LVCMOS33 |
| fnd_data[7:0] | W7, W6, U8, V8, U5, V5, U7, V7 | LVCMOS33 |
| fnd_com[3:0] | U2, U4, V4, W4 | LVCMOS33 |

## 디렉터리 구조

```
Basys3_Stopwatch_Watch/
├── rtl/
│   ├── stopwatch_watch_top.v      # Top: i_demux, o_mux 포함
│   ├── stopwatch/
│   │   └── stopwatch_wrapper.v    # control_unit, datapath, record, mux_8x4, btn_debounce
│   ├── watch/
│   │   ├── watch_wrapper.v
│   │   ├── watch_control_unit.v   # RUN / EDIT TIME FSM
│   │   ├── watch_datapath.v       # time_counter, din2bcd, bcd_combiner, time_digit_sel
│   │   └── watch_btn_debounce.v
│   └── common/
│       └── fnd_controller.v
├── constrs/
│   └── Basys-3-Master.xdc
└── docs/
    ├── simulation/
    └── troubleshooting/
```

## 결론 및 고찰

- 기록 5개를 24비트 데이터와 시프트 레지스터 구조로 저장해 별도 주소 관리 없이 메모리를 절약했습니다.
- 나눗셈·곱셈 대신 비교기+감산기와 비트 시프트를 사용해 리소스를 줄였습니다.
- Moore와 Mealy 출력을 섞어 사용하면서 각 방식의 응답 타이밍 차이를 확인했습니다.
- 조합 회로의 초기화 누락이 배치와 클럭 자원 할당까지 영향을 준다는 것을 알게 되었고, 증상만 고치기보다 RTL Schematic으로 근본 원인을 찾는 것이 디버깅이라는 점을 확인했습니다.
- 개선 방향
  - 구현 과정에서 불필요한 배치 구조를 가진 모듈을 정리해 최적화
  - 두 팀원이 따로 만든 debounce·counter 모듈을 공통 모듈로 통합

## 빌드 및 실행

1. Vivado에서 새 프로젝트를 만들고 보드로 Basys3(`xc7a35tcpg236-1`)를 선택합니다.
2. `rtl/` 아래 모든 `.v` 파일을 Design Source로, `constrs/Basys-3-Master.xdc`를 Constraint로 추가합니다.
3. Top 모듈을 `stopwatch_watch`로 지정합니다.
4. Synthesis → Implementation → Generate Bitstream 후 보드에 프로그래밍합니다.

## 개발 환경

Verilog HDL · Xilinx Vivado · Digilent Basys3 (Artix-7)
