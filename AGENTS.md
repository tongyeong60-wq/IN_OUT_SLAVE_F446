# IN_OUT_SLAVE_F446 작업 규칙

이 파일은 `IN_OUT_SLAVE_F446` 저장소 전체에 적용한다. 이 F446 프로젝트의 현재 소스와 작업 트리만을 기준으로 사용한다. 구형 F103 `IN_OUT_SLAVE`는 읽기·참조·분석·수정하거나 그 안에 파일을 만들지 않는다.

## 공통 운영 규칙

- 안전한 로컬 코드 수정과 직접 관련된 정적 검사, 호스트 테스트 및 해당 target의 일반 빌드는 작업계획에 대한 중간 승인 없이 연속 수행한다.
- 요구사항이 불명확하고 선택에 따라 구현 결과가 달라질 때만 사용자에게 질문한다.
- 관련 없는 리팩터링, 요청하지 않은 변경, 변경하지 않은 영역의 전체 감사를 하지 않는다.
- 동일한 검사나 이미 실패가 확정된 절차를 이유 없이 반복하지 않는다.
- 하위 에이전트와 반복 교차검증은 사용자가 명시적으로 요청한 대규모 통합 감사에만 사용한다.
- 작업 전 Git 상태와 관련 diff를 확인하고, 기존 사용자 변경사항을 덮어쓰거나 되돌리지 않는다.
- 빌드 성공을 실기 검증 성공으로 표현하지 않는다.

### 별도 승인 없이 가능한 작업

- 저장소·소스·설정의 읽기와 분석
- `git status`, `git diff`, `git log`, `git show`, `git rev-parse` 등 읽기 전용 Git 확인
- 사용자가 요구한 범위의 코드 수정
- 직접 관련된 정적 검사·호스트 테스트와 해당 target의 일반 빌드
- 빌드 산출물의 해시와 크기 확인

### 별도 승인이 필요한 작업

- `.ioc` 변경
- 핀 매핑, Clock tree, NVIC, DMA, UART, Timer, GPIO 주변장치 구성 변경
- 기존 프로토콜의 명령 문자열, 주소, CRC, sequence, timeout, retry, 프레임 종단문자 변경
- 기존 Flash·SD 저장 형식이나 저장 레이아웃 변경
- 실기기 연결·동작, UART·RS485 실제 송신, 펌웨어 업로드
- `git add`, commit, push, branch 생성·전환, pull, merge, rebase
- 파일 삭제, `git reset`, `git restore`, `git checkout`, `git clean` 등 파괴적이거나 기존 작업을 되돌릴 수 있는 작업

사용자가 보호 항목의 변경을 요구했더라도 현재 계약과 영향을 짧게 설명하고 변경 범위를 확인받은 뒤 수정한다. 보호 항목과 연결된 코드나 설정을 읽고 분석하는 데에는 승인을 요구하지 않는다.

## 공통 펌웨어·안전 규칙

- STM32F446RET6/LQFP64와 해당 프로젝트의 실제 보드 구성을 기준으로 한다.
- RTOS를 새로 도입하지 않고 bare-metal 메인 루프 구조를 유지한다.
- ISR에서는 최소 처리만 하고 플래그·큐·링버퍼를 통해 메인 처리로 넘긴다.
- UART RX 링버퍼/FIFO 구조와 overflow 처리를 유지한다.
- 큰 통신 데이터를 한 번에 몰아 전송하지 말고 기존 크기 제한과 분할 흐름을 유지한다.
- MASTER 주도 RS485 polling 구조를 유지한다.
- UART/HMI와 RS485의 프레임 종단문자를 혼동하지 않는다. CRLF를 사용하는 HMI 텍스트 프로토콜은 기존 명령 문자열과 CRLF 호환을 유지하고, RS485의 실제 정의가 LF이면 CRLF로 일괄 변환하지 않는다.
- malloc/free 등 동적 메모리를 새로 사용하지 않는다.
- 오류·중단·STOP·통신 실패·Fault 경로에서 출력과 구동부가 안전상태가 되도록 한다.
- Flash 저장 데이터의 하위 호환을 유지하고 운전 중 erase/write를 하지 않는다.
- MAX3485의 DE와 `/RE` 결선, LOW/RX·HIGH/TX 방향 전환, UART TC 확인 후 RX 복귀 규칙을 유지한다.
- 생성 코드 영역을 수정해야 한다면 CubeMX 재생성 시 보존되는 위치인지 확인하고 USER CODE 영역을 우선한다.

## 검증 및 보고

- 일반 변경은 직접 관련된 테스트와 해당 target 빌드만 수행한다.
- 전체 clean build는 공통 인터페이스, 주변장치, 고위험 안전 변경 또는 최종 배포 검증에만 수행한다.
- 다른 저장소는 프로토콜, 주소, STOP, timeout, retry, 상태 코드 등 저장소 간 계약이 변경될 때만 검토한다.
- 실기 검증이 필요한 항목은 실행하지 않고 남은 검증으로 보고한다.
- 완료 보고에는 변경 파일, 핵심 변경, 실행한 검증, 수행하지 않은 외부 작업과 남은 실기 확인사항만 간결하게 적는다.

## IO 전용 규칙

- USART1 RS485는 PA9 TX, PA10 RX, PA8 `DE_485`이고 USART2 debug는 PA2 TX, PA3 RX이다.
- POTO1~POTO5는 PC4~PC8의 Active Low 입력이다. 외부 ON은 GPIO LOW/논리 1, 외부 OFF는 GPIO HIGH/논리 0으로 처리한다.
- OUT1~OUT5는 PB6~PB10의 Active High 출력이다. GPIO HIGH는 ON, GPIO LOW는 OFF이며 부팅과 `io_all_off()`에서는 모두 LOW/OFF여야 한다.
- DIP0~DIP3는 PC0~PC3의 외부 pull-up Active Low 입력이다. 주소 계산 `(~raw) & 0x0F`를 유지한다.
- 일반 SLAVE 주소는 1~15이고 주소 0은 broadcast 전용이다.
- 7SEG는 LOAD=PB13, SCLK=PB14, SDI=PB15의 GPIO bit-banging 구조를 유지하고 SPI peripheral로 임의 변경하지 않는다.
- IO RUN은 K/V 전체를 검증한 뒤 ACK하며 R1~R5 출력과 L1~L5 입력 대기를 지원한다.
- 동일 sequence·동일 args의 retry에는 ACK를 replay하고 실행을 다시 시작하지 않는다.
- 동일 sequence·다른 args는 `SEQ_CONFLICT`, BUSY 중 다른 RUN은 `RUN_BUSY`로 거부하고 기존 실행을 유지한다.
- DONE/FAIL terminal 상태와 cancelled transaction의 replay 방지 동작을 유지한다.
- STOP으로 취소된 동일 transaction은 `CANCELLED`로 거부한다.
- `ALL_OFF`와 `M_STOP`에서는 모든 출력을 OFF하고 R/L 실행 context와 transaction 상태를 안전하게 정리한다.
