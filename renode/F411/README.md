# Renode로 NUCLEO-F411RE 시뮬레이션 실습

보드 없이 STM32CubeIDE에서 빌드한 `.elf`를 Renode에서 실행하고, UART 출력·LED·버튼 동작을 확인한 뒤 GDB로 디버깅하는 실습입니다.

## 0. 실습 목표

1. Renode를 설치하고 NUCLEO-F411RE 머신을 구성한다.
2. CubeIDE 프로젝트(LED 토글 + UART printf + 버튼)를 빌드한다.
3. 빌드된 `.elf`를 Renode에서 실행하고 UART 출력과 LED 상태를 확인한다.
4. Renode GDB 서버에 연결해 브레이크포인트/스텝 디버깅을 수행한다.
5. Robot Framework로 동작을 자동 검증한다. (선택)

### 보드 하드웨어 정보 (NUCLEO-F411RE)

| 항목 | 내용 |
|---|---|
| MCU | STM32F411RET6 (Cortex-M4F, 최대 100MHz) |
| Flash / SRAM | 512KB (0x08000000) / 128KB (0x20000000) |
| 사용자 LED LD2 | PA5 |
| 사용자 버튼 B1 | PC13 (누르면 Low) |
| ST-LINK 가상 COM | USART2 (PA2: TX, PA3: RX) |

---

## 1. Renode 설치

### Windows
1. https://github.com/renode/renode/releases 에서 최신 `renode-*.msi` (또는 portable zip)를 받아 설치한다.
2. 설치 후 `Renode` 를 실행하면 모니터 콘솔 창이 열린다.

### Ubuntu
```bash
# 릴리스 페이지에서 .deb 또는 portable tar.gz 다운로드 후
sudo apt install ./renode_*.deb
renode --version
```

### 설치 확인
Renode 모니터에서 다음을 입력한다.
```
(monitor) version
```

> Renode 설치 폴더의 `platforms/boards/`, `platforms/cpus/`, `scripts/single-node/` 아래에 기본 제공 플랫폼 및 예제 스크립트가 있다. 이후 단계에서 이 경로를 `@` 접두사로 참조한다.

---

## 2. NUCLEO-F411RE 플랫폼 파일 확인

Renode는 보드를 `.repl` (Renode Platform description) 파일로 정의한다. 먼저 F411 관련 파일이 있는지 확인한다.

**Windows (PowerShell)**
```powershell
dir "C:\Program Files\Renode\platforms" -Recurse -Filter "*f411*"
```

**Linux**
```bash
find /opt/renode/platforms -iname "*f411*"
```

- `nucleo_f411re.repl` 이 있으면 그대로 사용한다. (3장 방법 A)
- 없거나 필요한 주변장치가 빠져 있으면 `stm32f4` 계열 `.repl` 을 기반으로 직접 작성한다. (3장 방법 B)

> 설치 버전에 따라 제공 파일 목록이 다를 수 있으므로 반드시 위 명령으로 확인한다.

---

## 3. 머신 구성

작업 폴더를 만든다.
```
renode_f411/
├── f411.resc          # Renode 실행 스크립트
├── nucleo_f411re_custom.repl   # (방법 B에서만)
└── firmware.elf       # CubeIDE 빌드 결과물 복사본
```

### 방법 A. 제공되는 보드 정의 사용

`f411.resc`
```
using sysbus

mach create "nucleo_f411re"
machine LoadPlatformDescription @platforms/boards/nucleo_f411re.repl

showAnalyzer sysbus.usart2

macro reset
"""
    sysbus LoadELF @firmware.elf
"""
runMacro $reset
```

### 방법 B. 직접 `.repl` 작성

기존 `stm32f4` 계열 정의를 `using` 으로 가져와 보드 요소(LED, 버튼)만 추가하는 방식이다. 기반이 되는 파일 이름은 2장에서 확인한 이름을 사용한다.

`nucleo_f411re_custom.repl` (구조 예시)
```
using "platforms/cpus/stm32f411.repl"

// LD2 : PA5
ld2: Miscellaneous.LED @ gpioPortA 5

gpioPortA:
    5 -> ld2@0

// B1 : PC13 (Active Low)
b1: Miscellaneous.Button @ gpioPortC 13
    -> gpioPortC@13
    invert: true
```

> `.repl` 문법은 버전에 따라 세부 속성이 다를 수 있다. 오류가 나면 Renode 설치 폴더의 다른 보드(예: `stm32f4_discovery-kit.repl`)의 LED/Button 정의를 참고해 같은 형식으로 맞춘다.

`f411.resc` 의 플랫폼 줄만 바꾼다.
```
machine LoadPlatformDescription @nucleo_f411re_custom.repl
```

### 실행
Renode 모니터에서:
```
(monitor) i @f411.resc
(monitor) start
```
또는 커맨드라인에서:
```bash
renode f411.resc
```

---

## 4. CubeIDE 프로젝트 만들기

### 4.1 프로젝트 생성
1. **File → New → STM32 Project** → Board Selector에서 `NUCLEO-F411RE` 선택
2. 프로젝트명 예: `F411_Renode_Lab`, Targeted Language: **C**
3. "Initialize all peripherals with their default Mode" 는 **Yes** 로 두어도 되나, 이후 설정을 확인한다.

### 4.2 .ioc 설정 확인

| 항목 | 설정 |
|---|---|
| PA5 | GPIO_Output (라벨 `LD2`) |
| PC13 | GPIO_Input (라벨 `B1`) |
| USART2 | Asynchronous, 115200, 8N1 (PA2/PA3) |
| SYS → Debug | Serial Wire |

### 4.3 클럭 설정 (중요)

시뮬레이터 실습 첫 단계에서는 클럭 문제를 분리하기 위해 **단순 구성**부터 시작하는 것을 권장한다.

- **1단계 (권장)**: Clock Configuration에서 HSI(16MHz) → SYSCLK 직결, PLL 미사용
- **2단계**: HSE(Bypass, 8MHz) → PLL → 100MHz 로 변경해 동일하게 동작하는지 확인

HAL 초기화(`SystemClock_Config`)는 `HSERDY`, `PLLRDY`, 스위치 상태 비트를 폴링한다. 시뮬레이터의 RCC 모델이 해당 비트를 올려주지 않으면 이 구간에서 멈춘다. 멈추는 경우 8장 문제 해결을 참고한다.

### 4.4 printf 리다이렉션

`main.c` 의 USER CODE 영역에 추가한다.

```c
/* USER CODE BEGIN Includes */
#include <stdio.h>
/* USER CODE END Includes */
```

```c
/* USER CODE BEGIN 0 */
int _write(int file, char *ptr, int len)
{
    HAL_UART_Transmit(&huart2, (uint8_t *)ptr, len, HAL_MAX_DELAY);
    return len;
}
/* USER CODE END 0 */
```

### 4.5 애플리케이션 코드

```c
/* USER CODE BEGIN 2 */
setvbuf(stdout, NULL, _IONBF, 0);   // printf 즉시 출력
printf("\r\n=== NUCLEO-F411RE Renode Lab ===\r\n");
uint32_t count = 0;
/* USER CODE END 2 */

while (1)
{
    /* USER CODE BEGIN 3 */
    HAL_GPIO_TogglePin(LD2_GPIO_Port, LD2_Pin);

    GPIO_PinState btn = HAL_GPIO_ReadPin(B1_GPIO_Port, B1_Pin);
    printf("count=%lu LD2=%d B1=%s\r\n",
           (unsigned long)count++,
           (int)HAL_GPIO_ReadPin(LD2_GPIO_Port, LD2_Pin),
           (btn == GPIO_PIN_RESET) ? "PRESSED" : "released");

    HAL_Delay(500);
    /* USER CODE END 3 */
}
```

### 4.6 빌드
1. **Project → Build Project** (망치 아이콘)
2. 결과 파일: `<workspace>/F411_Renode_Lab/Debug/F411_Renode_Lab.elf`
3. 이 파일을 `renode_f411/firmware.elf` 로 복사한다. (또는 `.resc` 에서 절대 경로 지정)

> 디버그(Debug) 빌드는 `-O0` 이라 시뮬레이션이 약간 느릴 뿐 동작에는 문제가 없다.

---

## 5. 시뮬레이션 실행 및 확인

### 5.1 실행
```
(monitor) i @f411.resc
(monitor) start
```

### 5.2 UART 출력 확인
`showAnalyzer sysbus.usart2` 로 열린 창에 0.5초 간격으로 다음 출력이 나타나면 성공이다.

```
=== NUCLEO-F411RE Renode Lab ===
count=0 LD2=1 B1=released
count=1 LD2=0 B1=released
...
```

### 5.3 LED 상태 확인
LED 변화를 로그로 보려면 로그 레벨을 올린다.
```
(monitor) logLevel -1 sysbus.gpioPortA
```
또는 `.repl` 에 정의한 LED 이름(예: `ld2`)에 대한 로그/상태를 확인한다. 어떤 이름의 주변장치가 있는지는 다음으로 확인한다.
```
(monitor) peripherals
(monitor) sysbus.gpioPortA <Tab>
```

### 5.4 버튼 입력
`.repl` 에 정의된 버튼 이름을 확인한 뒤 누르고 뗀다. (이름은 정의에 따라 다름)
```
(monitor) sysbus.gpioPortC.b1 PressAndRelease
(monitor) sysbus.gpioPortC.b1 Press
(monitor) sysbus.gpioPortC.b1 Release
```
UART 출력에 `B1=PRESSED` 가 나타나는지 확인한다. (버튼 폴링 주기가 500ms 이므로 `Press` 후 잠시 유지해야 읽힌다.)

### 5.5 유용한 모니터 명령

| 명령 | 설명 |
|---|---|
| `start` / `pause` | 실행 / 일시정지 |
| `reset` | 머신 리셋 |
| `sysbus LoadELF @file.elf` | ELF 다시 로드 |
| `cpu PC` | 현재 PC 확인 |
| `cpu Step` | 명령 1개 실행 |
| `sysbus ReadDoubleWord 0x40020014` | GPIOA ODR 읽기 |
| `sysbus WriteDoubleWord 0x40020014 0x20` | GPIOA ODR 쓰기 |
| `logLevel 0` | 로그 레벨 조정 (-1: 상세 ~ 3: 오류만) |
| `emulation SetGlobalSerialExecution True` | 재현성 있는 실행 |

---

## 6. GDB 디버깅 (CubeIDE 연동)

### 6.1 Renode에서 GDB 서버 시작
`f411.resc` 에 추가한다.
```
machine StartGdbServer 3333
```
이렇게 하면 `start` 전에 CPU가 정지된 상태로 디버거 접속을 기다리게 하려면 `start` 를 넣지 않고 디버거에서 `continue` 한다.

### 6.2 커맨드라인 GDB로 확인
```bash
arm-none-eabi-gdb F411_Renode_Lab.elf
(gdb) target remote localhost:3333
(gdb) monitor start        # 필요 시
(gdb) break main
(gdb) continue
(gdb) next
(gdb) print count
(gdb) info registers
```
`arm-none-eabi-gdb` 는 CubeIDE 설치 폴더의 `plugins` 아래 GNU Tools for STM32 경로에도 포함되어 있다.

### 6.3 CubeIDE 디버그 설정
1. **Run → Debug Configurations…**
2. **GDB Hardware Debugging**(없으면 **C/C++ Remote Application**) → New
3. 설정
   - C/C++ Application: `Debug/F411_Renode_Lab.elf`
   - Debugger 탭: GDB Command는 `arm-none-eabi-gdb`, **Use remote target**, JTAG Device: Generic TCP/IP, Host `localhost`, Port `3333`
   - Startup 탭: "Load image" / "Resume" 는 해제하고, 초기 명령에 `monitor start` 는 넣지 않거나 필요 시에만 추가
4. Debug 실행 후 `main` 의 브레이크포인트, 변수 창, 레지스터 창을 확인한다.

> ST-LINK용 "STM32 C/C++ Application" 설정이 아니라 **일반 GDB 원격 접속** 설정을 사용해야 한다.

---

## 7. 자동 검증 (선택) — Robot Framework

Renode 는 Robot Framework 를 내장 지원한다.

`f411_test.robot`
```robot
*** Settings ***
Suite Setup       Setup
Suite Teardown    Teardown
Test Setup        Reset Emulation
Resource          ${RENODEKEYWORDS}

*** Variables ***
${RESC}           @${CURDIR}/f411.resc

*** Test Cases ***
Should Print Banner And Count
    Execute Command           include ${RESC}
    Create Terminal Tester    sysbus.usart2
    Start Emulation
    Wait For Line On Uart     NUCLEO-F411RE Renode Lab    timeout=5
    Wait For Line On Uart     count=0    timeout=5
    Wait For Line On Uart     count=1    timeout=5
```

실행:
```bash
renode-test f411_test.robot
```

---

## 8. 문제 해결

| 증상 | 원인 | 대처 |
|---|---|---|
| UART 출력이 아무것도 없음 | `SystemClock_Config` 에서 정지 | `pause` 후 `cpu PC` 확인 → 심볼과 대조. 클럭을 HSI 단독으로 단순화 |
| `HAL_Delay` 에서 영원히 대기 | SysTick 인터럽트 미발생 | `peripherals` 로 SysTick/NVIC 존재 확인, `.repl` 에 `nvic` 와 `cpu` 의 `nvic` 연결 확인 |
| 출력이 매우 느리거나 시간이 안 맞음 | 가상 시간 vs 실제 시간 | `emulation SetGlobalQuantum "0.000010"`, `cpu PerformanceInMips 100` 시도 |
| `.repl` 로드 오류 | 속성/문법 버전 차이 | 설치 폴더의 유사 보드 `.repl` 를 복사해 수정 |
| 버튼이 반응 없음 | Active Low 설정 오류 | `invert` 설정 확인, `Press` 후 유지 시간 확인 |
| 특정 주변장치(Hard Fault) | 미구현 레지스터 접근 | `logLevel -1` 로 "unhandled read/write" 로그 확인 |

### 로그로 미구현 레지스터 찾기
```
(monitor) logLevel -1
(monitor) sysbus LogPeripheralAccess sysbus.rcc true
```
`unhandled` 메시지에 나타나는 주소를 RM0383(STM32F411 Reference Manual)과 대조해 어떤 레지스터인지 확인한다.

---

## 9. 확장 실습 과제

1. **타이머 인터럽트**: TIM2 로 1초 주기 인터럽트를 만들고 콜백에서 LED 토글
2. **EXTI 버튼 인터럽트**: B1 을 EXTI13 으로 바꿔 인터럽트 방식으로 처리
3. **UART 수신**: `HAL_UART_Receive_IT` 로 에코 프로그램 작성, Renode에서 입력
   ```
   (monitor) sysbus.usart2 WriteChar 0x41
   ```
4. **PWM / ADC / I2C**: Renode 의 해당 주변장치 모델 지원 범위를 확인하고, 지원되지 않는 항목은 `.repl` 에 모델을 추가하거나 Python 주변장치로 대체
5. **FreeRTOS**: CubeMX 에서 FreeRTOS(CMSIS-RTOS v2) 활성화 후 두 태스크로 LED/UART 분리

---

## 10. 정리

| 단계 | 산출물 |
|---|---|
| CubeIDE 빌드 | `Debug/*.elf` |
| Renode 구성 | `f411.resc` + `.repl` |
| 동작 확인 | UART 창, LED/버튼 로그 |
| 디버깅 | GDB `localhost:3333` |
| 자동화 | `renode-test` |

**핵심 포인트**
- Renode는 실제 보드의 레지스터 수준을 모델링하므로 **같은 elf** 를 변경 없이 실행할 수 있다.
- 처음에는 **클럭을 단순화**하고, 동작이 확인되면 PLL 100MHz 구성으로 올린다.
- 막히면 `logLevel -1` 과 `LogPeripheralAccess` 로 **어떤 레지스터에서 멈췄는지** 먼저 확인한다.
