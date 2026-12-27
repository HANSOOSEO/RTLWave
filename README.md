# RTLWave

[한국어](#한국어) · [English](#english) · [Issues](https://github.com/HANSOOSEO/RTLWave/issues)

**다운로드 / Download** · [Windows x64 (.exe)](https://github.com/HANSOOSEO/RTLWave/releases/download/v0.12.0/RTLWave_0.12.0_x64-setup.exe) · [Ubuntu 24.04 amd64 (.deb)](https://github.com/HANSOOSEO/RTLWave/releases/download/v0.12.0/RTLWave_0.12.0_amd64.deb)

Verilog 코드를 작성하고, 모듈을 연결하고, 파형의 특정 순간을 회로도에서 확인할 수 있는 데스크톱 앱입니다.

RTLWave is a desktop app for writing Verilog, wiring modules and inspecting signal values on a schematic as you move through a waveform.

![RTLWave schematic and waveforms at 105 ns · 105 ns의 회로도와 파형](docs/schematic-wave.png)

**회로도와 파형 연동** · 빨간 커서를 105 ns에 놓으면 회로도와 파형 양쪽에서 두 곱셈기의 출력 `8`과 `16`, 합계 `24`, 누적값 `129`를 확인할 수 있습니다.

**Schematic and waveforms** · At 105 ns, the pinned values on the schematic match the waveform readouts. The multipliers output `8` and `16`, their sum is `24`, and the accumulator holds `129`.

<details>
<summary><strong>가상 FPGA 보드 보기 · See the virtual FPGA board</strong></summary>

![RTLWave Verilog editor and virtual board displaying 5A3C · 코드 편집기와 가상 보드](docs/virtual-board.png)

**가상 보드** · 스위치 16개의 상태가 LED에 그대로 반영됩니다. 7세그먼트 표시기는 스위치 네 개씩을 묶어 16진수 `5A3C`로 보여줍니다.

**Virtual board** · The LEDs mirror all 16 switches. Each seven-segment digit reads four switches, giving `5A3C` in hexadecimal.

</details>

## 한국어

### Windows 설치

1. GitHub의 [**Releases**](https://github.com/HANSOOSEO/RTLWave/releases/tag/v0.12.0)에서 Windows x64 설치 파일 `RTLWave_0.12.0_x64-setup.exe`를 받습니다.
2. 인터넷에 연결한 상태에서 설치 파일을 실행합니다. 여유 공간은 2GB 이상을 권장합니다. 설치 중 Verilator, Icarus Verilog와 빌드 도구를 MSYS2에서 자동으로 받습니다. 첫 설치는 몇 분 걸릴 수 있습니다.
3. 시작 메뉴에서 **RTLWave**를 엽니다. 시작 화면 오른쪽 위에서 한국어와 영어를 전환할 수 있습니다.

설치 파일에는 디지털 서명이 없습니다. [릴리스 페이지](https://github.com/HANSOOSEO/RTLWave/releases/tag/v0.12.0)에서 SHA-256 해시를 확인할 수 있습니다.

시뮬레이션 도구는 현재 사용자 계정의 `%LOCALAPPDATA%\RTLWaveTools\v1`에 설치합니다. 시스템 PATH는 바꾸지 않습니다. 도구 설치에 실패하면 네트워크 연결과 이 폴더의 `setup-error.txt`를 확인한 뒤 설치 파일을 다시 실행하세요.

### Ubuntu 24.04 설치 · amd64

[Ubuntu 설치 파일(.deb)](https://github.com/HANSOOSEO/RTLWave/releases/download/v0.12.0/RTLWave_0.12.0_amd64.deb)을 내려받고 파일을 저장한 폴더에서 터미널을 열어 다음 명령을 실행하세요.

```bash
sudo apt install ./RTLWave_0.12.0_amd64.deb
```

APT가 Ubuntu 저장소에서 Verilator와 Icarus Verilog 등 필요한 패키지를 함께 설치합니다. 앱 목록에서 **RTLWave**를 열거나 터미널에 `rtlwave`를 입력하세요. 제거하려면 `sudo apt remove rtl-wave`를 실행하세요.

WSL의 임시 Ubuntu 24.04 환경에서 설치, 가상 화면 실행, 시뮬레이션과 제거를 확인했습니다. 별도 Linux 데스크톱에서는 아직 검증하지 않았습니다.

### 첫 프로젝트에서 파형까지

1. **새 프로젝트**에서 프로젝트 이름과 만들 위치를 정합니다. 처음에는 내 문서 폴더가 표시됩니다. 문서 폴더가 없으면 홈 폴더를 사용합니다. 위치를 직접 입력하거나 **찾아보기**로 변경할 수 있습니다. 다음에는 마지막으로 프로젝트를 만든 상위 폴더가 표시됩니다. 기존 설계가 있다면 **기존 폴더 열기**를 선택하세요.
2. **src → +**에서 모듈 이름을 입력하면 `.v` 파일에 모듈 틀이 만들어집니다. 필요한 포트와 동작을 작성합니다. 기존 파일은 **src**를 우클릭해 가져올 수 있습니다.
3. **sim → +**에서 시험할 모듈과 토글할 클럭 입력을 선택합니다. 조합 회로는 **(클럭 없음)**을 고릅니다. 생성된 테스트벤치에서 입력값과 시간 지연을 정하고 기대하는 출력을 검사하는 코드를 작성합니다.
4. **실행 결과**에서 시뮬레이터를 고릅니다. **Ctrl+S**는 저장하고 시뮬레이션합니다. 상단 **저장** 버튼은 저장만 합니다. 저장하지 않은 변경 사항으로 실행하려면 **▶ 시뮬레이션**을 누릅니다. 테스트벤치가 여러 개면 원하는 파일을 우클릭해 **이 테스트벤치로 실행**을 선택합니다.
5. **파형**에서 모듈을 펼치고 신호를 선택합니다. 파형을 클릭하면 빨간 커서가 이동합니다. **← / →**로 이전 또는 다음 변화 시점으로 이동합니다. 파형이 비어 있다면 **실행 설정 → 파형 기록**과 테스트벤치의 시간 지연을 확인하세요.

### 시뮬레이터 선택 가이드

- **작은 설계를 빠르게 시험할 때는 Icarus Verilog**를 추천합니다. 모듈 하나를 수정하고 짧은 테스트벤치를 자주 다시 실행할 때 편리합니다.
- **큰 설계나 긴 시뮬레이션에는 Verilator**를 추천합니다. RTLWave의 기본 엔진으로, 첫 실행 때 C++ 컴파일에 시간이 걸립니다. 실제 속도는 설계와 실행 환경에 따라 달라집니다.
- **X/Z 값을 확인할 때는** 설계 크기와 관계없이 Icarus Verilog로 파형을 다시 기록하세요. 지정한 신호만 기록하는 모드와 가상 보드도 Icarus를 사용합니다.

### 기능별 사용법

| 기능 | 사용 방법 |
| --- | --- |
| 설계 탐색 | **src** 옆에서 폴더 보기와 모듈 보기를 전환합니다. 회로도에서 블록을 눌러 내부로 들어가고 **↑**로 상위 계층에 돌아옵니다. |
| 모듈 배선 | 설계 파일을 우클릭해 **상위 모듈로 보기**를 선택합니다. 하위 모듈을 **회로도에 추가**하고 포트 사이를 드래그합니다. **변경 미리보기**를 검토하고 **연결 코드 적용**을 누릅니다. 기존 인스턴스의 배선을 바꾸면 코드가 즉시 변경될 수 있습니다. |
| 회로도와 파형 연동 | 전체 신호를 기록한 뒤 **회로도 + 파형**을 누릅니다. 배선 위에 마우스를 올려 커서 시점의 값을 읽고, 우클릭해 **회로도에 값 고정**을 선택합니다. 동일한 모듈이 여러 개라면 인스턴스 경로를 확인합니다. |
| 파형 확대와 표시 | 휠로 확대하거나 **Shift + 드래그**로 범위를 고릅니다. 더블클릭하면 현재 구간 전체가 보입니다. 신호 이름을 우클릭해 진법, 부호, ASCII, 고정소수점이나 아날로그 그래프를 선택합니다. **▸**로 버스의 각 비트를 펼칩니다. |
| 검색과 오류 확인 | 파형에서 **Ctrl+F**로 값을 찾고 **F3 / Shift+F3**로 결과를 이동합니다. **보기 → X/Z 자동 탐색**에서 미정값과 고임피던스가 처음 발생한 시점을 찾습니다. 컴파일 오류는 실행 결과에서 해당 항목을 눌러 소스 줄을 확인합니다. |
| 표시선과 메모 | 파형이나 시간축을 우클릭해 표시선을 추가하거나 메모를 작성합니다. **메모** 탭의 시간 버튼을 누르면 그 시점으로 돌아갑니다. 메모는 이 PC의 앱 프로필에 저장되므로 프로젝트 폴더를 복사해도 함께 이동하지 않습니다. |
| 가상 보드와 UART | **핀 설정**에서 포트를 연결하고 **가상 보드 → 보드 켜기**를 누릅니다. 스위치와 버튼으로 입력을 바꾸고 LED와 7세그먼트 표시기를 확인합니다. UART는 RX에 U1, TX에 U2를 지정하고 터미널의 통신 속도를 설계와 맞춥니다. |
| 메모리 파일 | **mem**에 `.hex` 또는 `.mem` 파일을 등록합니다. 설계에서 해당 파일의 프로젝트 상대 경로를 사용해 16진수는 `$readmemh`, 2진수는 `$readmemb`로 읽습니다. |
| 화면 배치 | 탭을 끌어 화면을 나누거나 창 밖에 놓아 분리합니다. **보기**에서 닫은 패널을 다시 엽니다. |

신뢰하는 HDL만 실행하세요. 시뮬레이션은 격리된 환경에서 실행되지 않습니다. 회로도는 코드 이해를 돕는 뷰입니다. 복잡한 생성 구문이나 최적화로 사라진 신호는 일부 표시되지 않을 수 있습니다. 실제 FPGA 합성이나 다운로드는 지원하지 않습니다.

## English

### Install on Windows

1. Open [**Releases**](https://github.com/HANSOOSEO/RTLWave/releases/tag/v0.12.0) on GitHub and download `RTLWave_0.12.0_x64-setup.exe` for Windows x64.
2. Run the installer while connected to the internet. Allow at least 2 GB of free space. Setup downloads Verilator, Icarus Verilog and the build tools from MSYS2 automatically. The first installation may take several minutes.
3. Open **RTLWave** from the Start menu. Choose **English** in the upper-right corner of the start screen.

The installer is unsigned. The [release page](https://github.com/HANSOOSEO/RTLWave/releases/tag/v0.12.0) lists its SHA-256 checksum.

Setup installs the tools for your account under `%LOCALAPPDATA%\RTLWaveTools\v1` and leaves the system PATH unchanged. If tool setup fails, check your connection and `setup-error.txt` in that folder, then run the installer again.

### Install on Ubuntu 24.04 · amd64

Download the [Ubuntu package (.deb)](https://github.com/HANSOOSEO/RTLWave/releases/download/v0.12.0/RTLWave_0.12.0_amd64.deb), open a terminal in the download folder and run the following command.

```bash
sudo apt install ./RTLWave_0.12.0_amd64.deb
```

APT installs dependencies including Verilator and Icarus Verilog from the Ubuntu repositories. Launch **RTLWave** from the applications menu or run `rtlwave`. To uninstall, run `sudo apt remove rtl-wave`.

Installation, launch on a virtual display, simulation and removal were tested in a temporary Ubuntu 24.04 environment under WSL. Testing on a standalone Linux desktop is still pending.

### From a new project to your first waveform

1. Choose **New project** and enter a name. The location defaults to your Documents folder on first use, or your home folder if Documents is unavailable. Type a path or select **Browse** to change it. RTLWave remembers the last parent folder you used to create a project. Choose **Open folder** to work on an existing design.
2. Click **+** next to **src** and enter a module name to create a `.v` file. Define the ports and logic. To import existing files, right-click **src**.
3. Click **+** next to **sim**, choose the module to test and select the clock input to toggle. Select **(no clock)** for a combinational design. Edit the generated testbench to drive inputs, advance simulation time and check the expected outputs.
4. Pick a simulator in **Console**. Press **Ctrl+S** to save and simulate. The toolbar **Save** button only saves. Click **▶ Simulate** to run the current editor contents without saving. If you have multiple testbenches, right-click the one you want and choose **Use this testbench**.
5. In **Waveforms**, expand a module and select signals. Click the timeline to place the red cursor. Use **← / →** to step between transitions. If the viewer is empty, check **Run settings → Waveform recording** and make sure your testbench advances time.

### Choosing a simulator

- **For quick tests on small designs, we recommend Icarus Verilog.** It works well when you frequently edit a module and rerun a short testbench.
- **For large designs or long simulations, we recommend Verilator.** It is the default engine in RTLWave. The first run takes extra time to compile C++. Actual performance depends on the design and your system.
- **To inspect X/Z values**, record a new waveform with Icarus Verilog regardless of design size. The virtual board and selected-signal recording also use Icarus.

### Feature guide

| Feature | How to use it |
| --- | --- |
| Explore a design | Switch between **Folders** and **Modules** next to **src**. Click a schematic block to enter it. Use **↑** to return to its parent. |
| Wire modules | Right-click the source file and choose **Use as parent module**. Choose **Add to diagram** for each child, then drag between ports. Review **Preview** before clicking **Apply wiring**. Editing connections on existing instances can change the source immediately. |
| Inspect a wire over time | Record all signals and click **Diagram + wave**. Hover over a wire to see its value at the cursor. Right-click and choose **Pin value on diagram**. Check the instance path when the same module appears more than once. |
| Navigate waveforms | Zoom with the wheel or **Shift + drag** over a range. Double-click to fit the current page. Right-click a signal name to change the radix, signedness, ASCII or fixed-point format, or show an analog graph. Expand **▸** to inspect individual bus bits. |
| Find values and errors | Press **Ctrl+F** in the waveform viewer and use **F3 / Shift+F3** to move between matches. Open **View → Find X/Z** to locate the first unknown or high-impedance value. Click a compiler diagnostic in the console to jump to its source line. |
| Mark and annotate | Right-click a waveform or the time axis to add a marker or note. Click a timestamp in **Notes** to return to that point. Notes stay in the local app profile when you copy a project folder. |
| Virtual board and UART | Map ports in **Pin assignment**, then choose **Virtual board → Power on**. Toggle switches and buttons to inspect LEDs and seven-segment displays. For UART, assign RX to U1 and TX to U2. Match the terminal baud rate to your design. |
| Memory files | Register `.hex` or `.mem` files under **mem**. Use a project-relative path with `$readmemh` for hexadecimal text or `$readmemb` for binary text. |
| Arrange panels | Drag a tab to split the workspace or drop it outside the app to open a separate window. Reopen closed panels from **View**. |

Run only HDL you trust. Simulations are not sandboxed. Complex generate constructs and signals removed by optimization may be missing from the schematic. RTLWave does not synthesize designs or program physical FPGAs.

## 외부 도구 · External tools

두 시뮬레이터는 별도 프로그램으로 실행됩니다. Windows에서는 [MSYS2](https://www.msys2.org/), Ubuntu에서는 APT를 통해 설치합니다.

RTLWave runs both simulators as separate programs. Windows setup uses MSYS2, and Ubuntu uses APT.

| 도구 · Tool | 라이선스 · License | 패키지와 소스 · Package and source |
| --- | --- | --- |
| [Verilator](https://github.com/verilator/verilator) | [LGPL 3.0 or Artistic License 2.0](https://verilator.org/guide/latest/copyright.html) | [MSYS2 Verilator](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-verilator) |
| [Icarus Verilog](https://github.com/steveicarus/iverilog) | [GPL 2.0 or later](https://github.com/steveicarus/iverilog/blob/master/COPYING) | [MSYS2 Icarus Verilog](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-iverilog) |

## 의견을 들려주세요 · Feedback

아직 부족한 부분이 많습니다. 쓰면서 불편했던 점, 예상과 다르게 동작한 부분, 추가되면 좋을 기능을 [**GitHub Issues → New issue**](https://github.com/HANSOOSEO/RTLWave/issues/new)에 편하게 남겨 주세요. 어떤 작업을 하려 했는지와 실제로 무슨 일이 일어났는지 알려 주시면 개선하는 데 큰 도움이 됩니다. 로그나 화면을 공유할 때는 개인 정보와 공개할 수 없는 코드를 가려 주세요.

I’d love to hear what felt awkward, what didn’t work as expected, and what you’d like to see next. Please open an issue under [**GitHub Issues → New issue**](https://github.com/HANSOOSEO/RTLWave/issues/new). Tell me what you were trying to do and what happened. Remove personal information and private code before sharing screenshots or logs.

## 제작 방식 · How I built RTLWave

저는 RTLWave의 코드를 직접 작성하지 않았습니다. 원하는 기능을 AI에 설명하고, 실행 결과를 확인하며 수정을 요청하는 **바이브 코딩** 방식으로 만들었습니다.

I didn’t write the code for RTLWave myself. I built it through **vibe coding** with AI, describing the features I wanted, testing the results and asking the AI to make changes.
