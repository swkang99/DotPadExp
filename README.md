# DotPadExp

DotPad(닷패드) 그래픽 디스플레이를 Serial(USB) 통신으로 제어하는 C# 실험용 프로그램입니다. 

`Dot Product Protocol Specification`(dot incorporation, v1.0.9)을 구현하여 이미지를 점자/촉각 그래픽으로 변환해 DotPad에 출력하고, 이를 활용한 사용자 실험(Weight Study, Pixel Study)을 진행하기 위한 코드베이스입니다.

## 개요

- **대상 모델**: DPA320A (Dot Pad)
- **통신 방식**: USB Serial (Baud rate 115200, Data bits 8, Parity None), Type-C 케이블로 PC와 연결
- **동작 방식**: PC가 DotPad 프로토콜을 따르는 패킷을 Serial Port로 전송하면 DotPad가 이를 해석하여 점자 셀(Cell)을 구동
- **런타임**: .NET 9.0 (`net9.0`), Windows 전용 (`System.Management`, `OpenCvSharp4.Windows` 사용)

## DotPad 프로토콜 요약

전체 명세는 `Dot_Protocol_Specification_V1.0.9_240319.pdf` 문서를 참고하세요. 본 프로젝트와 직접 관련된 핵심 내용은 다음과 같습니다.

### 패킷 구조

| SYNC(2) | LENGTH(2) | DEST_ID(1) | COMMAND(2) | SEQ_NUM(1) | DATA(N) | CHECK SUM(1) |
|---|---|---|---|---|---|---|

- `SYNC`: 항상 `0xAA 0x55`로 시작
- `LENGTH`: DEST_ID부터 CHECK SUM까지의 길이 (Big Endian)
- `DEST_ID`: 모듈/라인(LINE) ID
- `COMMAND`: 14bit 명령 번호 + 2bit 타입(00 Request / 01 Response / 10 Notification)
- `SEQ_NUM`: Graphic(0x00)/Text(0x80) 모드 등 표시 모드를 지정하는 비트 필드로 사용
- `CHECK SUM`: `0xA5`에서 시작해 DEST_ID~DATA 구간을 XOR한 1바이트 값 (`Request.CheckSum` 참고)

### 본 프로그램이 사용하는 명령어

- `REQ_DISP_LINE (0x02_00)`: 그래픽 영역을 라인(LINE ID) 단위로 전체/부분 출력 → `ReqCellDisplay`
- `REQ_DISP_PARTIAL (0x02_20)`: 그래픽 영역의 사각형 일부만 지정해 출력 (DPA320A 전용) → `ReqPartialDisplay`
- 그 외 `REQ_FW_VER`, `REQ_HW_VERSION`, `REQ_DEV_NAME`, `REQ_BOARD_INFO`는 `Request.cs`에 정의되어 있으나 현재 `CommandFactory`에서는 사용되지 않습니다.

## 요구사항

- Windows + .NET 9 SDK
- NuGet 패키지: `OpenCvSharp4.Windows`, `System.IO.Ports`, `System.Management`
- DotPad(DPA320A)를 USB(Type-C)로 PC에 연결 후, 장치 관리자에서 할당된 COM 포트 확인 (`ComSerial`이 "USB"가 포함된 COM 포트를 자동 탐색하여 첫 번째 포트를 사용)

## 빌드 및 실행

```bash
cd DotPadExp
dotnet build
dotnet run
```

`Program.cs`가 진입점이며 기본 흐름은 다음과 같습니다.

```csharp
ComSerial comSerial = new();
ICommandFactory commandFactory = new CommandFactory();
IDrawingStrategyFactory strategyFactory = new DrawingStrategyFactory();

using Controller controller = new(comSerial, commandFactory, strategyFactory);

// Client client = new(controller);   // Unity 실험 프로그램과 소켓 통신
// client.Listen();

// Test test = new(controller);       // 기능 단위 테스트
// test.TestLine(2);
```

용도에 따라 `Client`(Unity 기반 사용자 실험 연동) 또는 `Test`(기능 테스트)의 주석을 해제하여 사용합니다.

## 디렉터리 구조

```
DotPadExp.sln
DotPadExp/              # 메인 프로그램 개발 디렉터리
├── Program.cs           # C# 진입점 (main)
├── Data/                # DotPad가 다루는 데이터 변환/정의
│   ├── Conversion.cs     # 이미지→점(Dot)→바이트 변환
│   ├── Predefined.cs     # All Up/Down, Line/Partial Up/Down 등 사전 정의 바이트, 이미지 경로
│   └── Transmit.cs       # 전송용 DATA(라인/부분 영역) 생성
├── DotPad/              # DotPad 제어 코드
│   ├── Command/          # 제어 명령어 생성 (Factory Method, Strategy 패턴)
│   │   ├── CommandFactory.cs    # ICommand 생성 팩토리 (Basic/Line/Partial)
│   │   ├── Controller.cs        # 실제 기능 API (AllUp/Down, LineUp/Down, DrawLines, DrawPartial 등)
│   │   └── DrawingStrategy.cs   # Line/Partial 그리기 전략 선택
│   ├── PadArea/           # DotPad 화면 영역/좌표 관리
│   │   ├── Area.cs               # 7개 영역(TopLeft~BottomRight, MiddleCenter) 정의
│   │   └── DotResolutionMapper.cs # 해상도(10x10~40x40)별 영역 시작 좌표 매핑
│   └── Protocol/          # DotPad-PC Serial 프로토콜
│       ├── ComSerial.cs          # Serial Port 연결/송신 (Baud 115200 등)
│       ├── DotPacket.cs          # 패킷 구조체 정의 (현재 미사용, 추후 대비 보존)
│       └── Request.cs            # 프로토콜 명세에 따른 요청 패킷 생성 (CheckSum 포함)
├── Experiment/          # 실험 프로그램 코드
│   ├── Client.cs          # Unity(Server)와 소켓 통신하는 Client
│   ├── Test.cs            # 기능 테스트용 함수 모음
│   └── Study/
│       ├── Study.cs          # 실험 프로그램 추상 클래스 (메시지 파싱 공통 로직)
│       ├── PixelStudy.cs     # 촉각 표현력이 높은 Pixel 조건 탐색 실험 (현재 미사용)
│       └── WeightStudy.cs    # 이미지→점자 변환 가중치 탐색 실험 (Pilot 완료, 현재 미사용)
├── Images/              # 실험에 사용하는 이미지 리소스 (PixelStudy, BrailleImage)
Referenced/              # 초기 개발 시 참고용으로 받은 코드 (레거시, 미사용)
Deprecated/              # 더 이상 사용하지 않지만 참고용으로 보존한 코드
```

### 설계 패턴

- **Factory Method**: `CommandFactory`가 `ICommand`(Basic/Line/Partial Display Command)를 생성
- **Strategy + Factory Method**: `DrawingStrategy`가 Line/Partial 그리기 전략을 선택해 `Controller.DrawCommon`에서 동일한 흐름으로 처리

## 주요 흐름 (이미지 → DotPad 출력)

1. `Conversion.ImageToDots`: 이미지를 Canny edge 검출 후 지정 해상도(`xDotRes x yDotRes`)의 0/1 점(Dot) 배열로 변환
2. `Conversion.DotToByte`: 2x4 픽셀 단위로 묶어 Cell 단위 16진 바이트로 변환
3. `Transmit.SetTxLineData` / `SetTxPartialData`: 변환된 바이트를 프로토콜 DATA 필드 형식(+ 오프셋)으로 구성
4. `CommandFactory` → `ICommand.Execute()`: `Request.CreateReq()`로 최종 패킷을 만들어 `ComSerial.SerialSend()`로 전송

## 알려진 이슈 / 다음 작업 (Next Work)

- **PartialDisplay 이상 현상**: `REQ_DISP_PARTIAL` 사용 시 모든 점이 정상 동작한 이후에도 계속 갱신을 시도하며 고주파음과 발열이 발생. `PartialDisplay`는 갱신 속도가 가장 빨라 포기할 수 없는 기능이므로 해결이 필요함.
  - 추정 원인 1: 점을 만지는 동안 갱신을 막는 모드가 활성화되어 있을 가능성 → 프로토콜 문서/코드 재검토했으나 원인 특정 실패
  - 추정 원인 2: 송신 패킷 길이가 정확히 맞지 않아 명령이 끝나지 않은 상태로 인식 → **NOTI 패킷 처리 기능 추가로 해결 시도 예정**
- **NOTI 처리 미구현**: 현재 코드는 REQ만 전송하고 DotPad가 보내는 NOTI(완료 알림)/RSP(응답)를 수신·파싱하지 않음. REQ 실행 완료 여부를 NOTI로 확인하는 기능 구현이 다음 우선 작업.
- `DotPacket.cs`는 수신 패킷 파싱을 위해 준비된 구조체이나 현재 어디에서도 참조되지 않음 (향후 NOTI/RSP 처리에 활용 가능).
- `PixelStudy`, `WeightStudy`는 연구 계획 변경으로 현재 사용되지 않음 (Weight Study는 Pilot Test까지 완료).

## 참고 자료

- `Dot Product Protocol Specification V1.0.9` [(dot incorporation)](https://www.dotincorp.com/ko) — DotPad 통신 프로토콜 공식 문서
