# 구현중에 쓴것입니다
## XDT (X Data Transfer) — Learn.md

Windows 전용 PC 전체 이전(migration) 도구. "Windows이기만 하면, 데이터를 다른 컴퓨터로 그대로 옮긴다"가 목표입니다.

>  이 문서는 정직하게 씁니다: **된 것은 됐다고, 안 된 것은 안 됐다고** 명시합니다.
> 특히 "다른 하드웨어에서 Windows 부팅"은 아직 구현되지 않았습니다 — 아래 로드맵 참고.

---

## 1. 지금 실제로 되는 것

| 기능 | 상태 | command |
|---|---|---|
| XDT 컨테이너 포맷 (헤더/섹션테이블/푸터, CRC 무결성) | ✅ 완료, 테스트됨 | `create`, `verify` |
| 파일/디렉터리 메타데이터 캡처 (NTFS ACL, 타임스탬프, 속성) | ✅ 완료 | `export`의 일부 |
| Alternate Data Stream (ADS) 이름/크기 + 콘텐츠 캡처 | ✅ 완료 | `export`의 일부 |
| Symlink / Junction 대상 경로 캡처 | ✅ 완료 | `export`의 일부 |
| 파일 콘텐츠 청킹 + 저장 (무압축, CRC32 검증) | ✅ 완료, 테스트됨 | `export`, `test-chunkindex` |
| 복원 엔진: 디렉터리/파일/ADS/Symlink/Junction/ACL/타임스탬프 복원 | ✅ 완료 | `import` |
| Registry 하이브 캡처 (SYSTEM/SOFTWARE/SAM/SECURITY/HKCU) | ✅ 기본 구현 | `export --registry` |
| VSS(실행 중 파일 잠금 우회) | ❌ 미구현 | — |
| Recovery Environment(오프라인 재부팅 복원) | ❌ 미구현 | — |
| 다른 하드웨어에서 Windows 부팅(BCD/드라이버 적응) | ❌ 미구현 | — |
| GUI | ❌ 미구현 | — |

**"복원률"과 직결되는 핵심 — 콘텐츠 왕복 무결성 — 은 실제로 테스트했습니다:**
`test-chunkindex`가 여러 청크로 나뉜 파일을 다시 조립해서 원본과 바이트 단위로
비교하고, 각 청크의 CRC32까지 검증합니다. `test-filetable`은 파일/디렉터리/
심볼릭 링크 메타데이터(ACL, ADS, reparse target 포함)의 직렬화/역직렬화
왕복을 검증합니다.

---

## 2. 빌드 (Windows + MSVC 필수)

이 프로젝트는 Windows 전용 API(Win32, ACL, VSS, Registry)를 쓰므로 실제
빌드는 Windows에서 해야 합니다. Visual Studio 2022 (또는 Build Tools)가 필요합니다.

```powershell
git clone <이 저장소>
cd xdt
cmake -B build -G "Visual Studio 17 2022"
cmake --build build --config Release
```

빌드 결과: `build\Release\XDT.exe`

> 소스 자체는 Windows가 아닌 환경(Linux g++)에서도 컴파일은 되도록
> `#ifdef _WIN32`로 가드해뒀습니다 — 포맷/직렬화 로직만 사전 검증하기 위함이며,
> 실제 드라이브 캡처/복원은 Windows에서만 동작합니다.

---

## 3. 명령어

### `XDT.exe create <output.xdt>`
포맷 자체가 옳게 동작하는지 확인하는 더미 XDT 생성 (SYSTEM/DRIVE_TABLE 섹션만).

### `XDT.exe verify <input.xdt>`
8단계 무결성 검증(magic, endianness, header/footer/section CRC, 파일 크기,
clean-shutdown 플래그) 후 요약 정보 출력.

### `XDT.exe export <root> <output.xdt> [--registry]`
실제 드라이브를 캡처합니다.

```powershell
XDT.exe export C:\ computer.xdt --registry
```

- 관리자 권한 PowerShell/cmd에서 실행 권장 (ACL/Registry 캡처를 위해 필요).
- `--registry`를 주면 SYSTEM/SOFTWARE/SAM/SECURITY/HKCU 하이브까지 캡처합니다
  (SAM/SECURITY는 관리자 권한이어도 실패할 수 있음 — 실패 시 로그만 남기고 계속 진행).
- 다른 프로세스가 배타적으로 잠근 파일은 콘텐츠 캡처가 실패할 수 있습니다
  (메타데이터는 남고, 콘텐츠만 스킵됨). VSS 연동 전까지는 알려진 한계입니다.

### `XDT.exe import <input.xdt> <targetRoot>`
XDT를 임의의 대상 디렉터리에 복원합니다.

```powershell
XDT.exe import computer.xdt D:\restored\
```

- **실행 중인 C:\를 덮어쓰지 않습니다.** targetRoot는 아무 빈 폴더/드라이브나
  가능합니다 — 지금 단계에서 "다른 컴퓨터의 C:\에 그대로 복원해 부팅"까지는
  아직 연결돼 있지 않기 때문입니다 (6번 로드맵 참고).
- 각 파일 청크마다 CRC32를 재검증합니다. 불일치가 있으면 `chunkCrcFailures`
  카운트와 함께 로그를 남기고, 그래도 최대한 복원을 계속 진행합니다
  (원본이 일부 손상돼도 나머지는 살리는 쪽을 우선).
- Symlink 생성은 관리자 권한 또는 개발자 모드(Windows 10 1703+)가 필요할 수
  있습니다. Junction은 별도 권한 없이 생성됩니다.

### `XDT.exe test-filetable <output.xdt>` / `test-chunkindex <output.xdt>`
Win32 없이도 돌아가는 회귀 테스트. 포맷 로직 자체(직렬화/역직렬화/청크 왕복)를
검증합니다. CI에 넣기 좋습니다.

---

## 4. 아키텍처

```
include/xdt/
  format.h            컨테이너 바이너리 레이아웃 (헤더/섹션테이블/푸터)
  crc32.h             무의존성 CRC32
  writer.h            섹션 스트리밍 기록 + .tmp 트랜잭션
  reader.h            8단계 무결성 검증 + 섹션/구간 읽기
  file_table.h        FILE_TABLE 레코드 (메타데이터, self-describing 가변 길이)
  chunk.h             CHUNK_INDEX 레코드 (파일별 청크 참조)
  enumerator.h        Win32 드라이브 열거 (ACL/ADS/reparse 캡처)
  exporter.h          enumerator + chunking을 묶은 Export 파이프라인
  importer.h          복원 엔진 (Phase 8)
  registry.h          Registry 하이브 캡처 (Phase 6)
  reparse_internal.h  symlink/junction 온디스크 구조체 (내부 공용)

src/xdt/*.cpp          위 각 헤더의 구현
src/main.cpp           CLI 진입점
```

**XDT 파일 레이아웃:**

```
[HEADER] [SYSTEM] [DRIVE_TABLE] [FILE_TABLE] [METADATA] [REGISTRY] [ENVIRONMENT] [CHUNK_DATA] [CHUNK_INDEX] [FOOTER]
```

각 섹션은 헤더의 섹션 테이블에 오프셋/크기/CRC32로 기록됩니다. Writer는 한
번에 섹션 하나만 스트리밍 기록할 수 있어(메모리에 전체를 안 올리기 위해),
Export는 2-패스로 동작합니다: FILE_TABLE을 쓰면서 콘텐츠 대상 목록을 수집하고,
그 다음 CHUNK_DATA를 쓰면서 청크 인덱스를 메모리에 누적한 뒤, 마지막으로
CHUNK_INDEX를 씁니다.

---

## 5. 압축에 대해

요구사항에 따라 압축률보다 복원 정확성을 우선했습니다. 지금은
`CompressionMethod::None`(무압축 저장)만 실제로 씁니다 — 압축 알고리즘의
버그가 복원 실패로 이어지는 경로를 원천 차단하기 위한 의도적 선택입니다.
포맷에는 `CompressionMethod::Zstd`/`LZ4` 자리가 이미 마련돼 있어서, 나중에
압축을 붙여도 파일 포맷 자체는 바꿀 필요가 없습니다 (ChunkRef가 이미
compressionMethod 필드를 가짐).

---

## 6. 로드맵 — 정직하게 남은 것

아래 항목들은 일부러 미룬 것입니다. 이유는 각각 다릅니다.

### PHASE 5 — VSS (실행 중 파일 잠금 우회)
현재 `export`는 잠긴 파일의 콘텐츠를 스킵합니다(메타데이터는 캡처됨). VSS
스냅샷(`IVssBackupComponents` COM API)을 붙이면 이 문제가 해결됩니다.
구현 자체는 가능하지만 비동기 writer 대기, 스냅샷 생명주기 관리 등
난이도가 있어 실제 Windows에서 반복 테스트가 필요합니다.

### PHASE 6 심화 — Registry 재구성
지금은 "있는 그대로 캡처"만 합니다. 스펙 11항이 요구하는 "새 하드웨어에
필요한 시스템 구성 재구성"(예: 하드웨어 종속 드라이버 키 정리)은 아직
없습니다. 또한 로그인하지 않은 다른 사용자 계정의 NTUSER.DAT도 다루지 않습니다.

### PHASE 7 — Recovery Environment
WinPE/WinRE 기반 오프라인 복원 환경입니다. 이건 C++ 코드만으로 되는 게
아니라 Windows ADK(`copype.cmd`, `MakeWinPEMedia` 등)로 부팅 가능한 이미지를
직접 빌드하는 별도 파이프라인이 필요합니다. `importer.cpp`의 복원 엔진 자체는
이 환경 안에서 재사용 가능하도록 설계했습니다(디스크 마운트 여부와
무관하게 targetRoot 하나만 받음).

### PHASE 9 — 다른 하드웨어에서 부팅
가장 위험도가 높은 부분입니다. BCD 조작(`bcdboot`/BCD WMI provider),
드라이버 주입(DISM API), Storage controller 호환성 문제를 다뤄야 하는데,
실제 다른 하드웨어(또는 최소 VM 2대)에서 여러 번 검증하지 않고 "됩니다"라고
코드를 드리는 건 무책임하다고 판단해 포함하지 않았습니다. 잘못하면 대상
PC가 부팅 불능이 될 수 있는 영역이라, 디스크 이미지 백업을 먼저 만들어두고
테스트 VM에서 단계적으로 검증하는 방식을 권장합니다.

### PHASE 10 — GUI
CLI만 있습니다. Win32/GDI+ 또는 WinUI로 씌우는 건 지금까지의 엔진(exporter/
importer)을 그대로 호출하는 얇은 레이어라 상대적으로 안전하게 나중에
추가할 수 있습니다.

### 알려진 스케일링 한계
CHUNK_INDEX/FILE_TABLE 조회용 맵을 지금은 메모리에 전부 올립니다. 파일이
수천만 개인 드라이브에서는 메모리 사용량이 커질 수 있습니다 — 필요해지면
스트리밍/디스크 기반 인덱스로 개선 가능합니다.

---

## 7. 다음에 이어서 할 일 (제안 순서)

1. VSS 연동 (Phase 5) — export의 "잠긴 파일 스킵" 문제 해결, 복원률에 가장 직접적 영향
2. Zstd 압축 옵션 추가 (포맷은 이미 준비됨, `CompressionMethod::Zstd` 구현만 추가)
3. Recovery Environment용 WinPE 이미지 빌드 스크립트 + `importer` 연동
4. Registry 재구성 로직 (Phase 6 심화)
5. 다른 하드웨어 부팅 어댑테이션 (Phase 9) — 반드시 테스트 VM 2대 이상에서 검증하며 진행
