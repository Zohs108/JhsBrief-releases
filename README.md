# JhsBrief 배포

JhsBrief 배포 파일을 내려받는 곳입니다.

> 정식 버전이 아닌 **시험 배포 버전(0.0.31)** 입니다.

## 최신 버전

### v0.0.31

Windows용과 Mac용을 함께 올립니다. 링크 오른쪽 위의 복사 버튼을 눌러 주소를 복사해서 브라우저 주소창에 붙여 넣으면 바로 다운로드됩니다.

**릴리스 페이지 링크**

```
https://github.com/Zohs108/JhsBrief-releases/releases/tag/v0.0.31
```

#### Windows (x64)

**바로 다운로드 링크 (zip, 약 345MB)**

```
https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.31/JhsBrief-0.0.31-win-x64.zip
```

설치와 실행 방법은 zip을 푼 폴더의 `사용안내.txt`를 보세요. 짧은 경로(예: `C:\JhsBrief`)에 풀고, OneDrive 폴더는 피하세요.

업데이트할 때는 프로그램을 끈 뒤 `app` 폴더, `JhsBrief.exe`, `사용안내.txt`를 교체하세요. `data`와 `workspace`는 그대로 둡니다.

#### Mac (Apple 실리콘, M 시리즈)

**바로 다운로드 링크 (zip, 약 307MB)**

```
https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.31/JhsBrief-0.0.31-mac-arm64.zip
```

zip을 풀고 `JhsBrief.app`을 "응용 프로그램" 폴더로 옮겨 실행합니다. Intel 맥은 지원하지 않습니다. 처음 열 때 한 번 "시스템 설정 > 개인정보 보호 및 보안"에서 [그래도 열기]를 눌러야 합니다. 자세한 방법은 zip 안의 `사용안내.txt`를 보세요.

업데이트할 때는 프로그램을 끈 뒤 응용 프로그램 폴더의 `JhsBrief.app`을 새것으로 바꾸세요. 홈 폴더의 `JhsBrief` 폴더(데이터)는 그대로 둡니다.

## 업무팩 (시험용, v0.0.31 릴리스에 함께 올림)

기준정보·재고·물류·제조 업무를 더하는 업무팩 6개입니다. **프로그램 0.0.31 이상이 필요합니다**(먼저 프로그램을 업데이트하세요). 팩을 설치하면 양식·리포트·데이터셋·업무 흐름 지도(프로세스)가 함께 만들어집니다. 업무 흐름 카드의 동작(결재가 끝나면 품목·재고·입출고·실적에 자동 반영, 작업일지를 지우면 되돌림)은 프로그램 0.0.30부터 동작합니다.

> 이 업무팩들은 **서명이 없는 시험 배포본**입니다. 설치할 때 "서명이 없습니다" 주의가 나오며, 이 페이지에서 받은 파일인지 확인한 뒤 설치하세요. 정식 배포 때는 서명한 파일로 바꿉니다.

| 파일 | 내용 | 필요한 것 |
|---|---|---|
| `common-code-1.0.1.jbpack` | 공통코드(단위·반품 사유·재고 조정 사유·도크 같은 코드 등록·관리 화면) | - |
| `common-item-1.3.2.jbpack` | 품목(품목 분류 화면, 품목 등록·일괄 등록 양식, 품목 목록 리포트) | 공통코드 |
| `common-partner-1.2.1.jbpack` | 거래처(거래처 등록·일괄 등록 양식, 거래처 목록 리포트) | - |
| `common-stock-1.5.2.jbpack` | 재고(창고·위치, 맞춤 검사, 재고 입력 양식, 재고 조정·재고 실사 프로세스와 양식, 재고 현황·수불 원장·할당 리포트) | 품목, 공통코드 |
| `logistics-1.5.5.jbpack` | 물류(입고·내부 출고·외부 출고 프로세스와 양식, 입고 실적·출고 실적 등 리포트, 출고 지시·반품 화면, PDA 현장 화면) | 품목, 거래처, 재고, 공통코드 |
| `manufacturing-1.5.4.jbpack` | 제조(BOM·작업지시·불량 사유 화면, 생산 프로세스와 양식, 생산실적 등 리포트, 태블릿 현장 화면) | 품목, 재고, 공통코드 |

**설치·업그레이드 방법** (관리자, 프로그램을 설치한 PC에서)

1. 프로그램을 0.0.31로 업데이트합니다(이보다 낮으면 새 팩이 설치되지 않습니다).
2. [설정] > 기능에서 **업무팩**을 켭니다.
3. **0.0.28부터**: [시스템] > **업무팩 관리** > [릴리스에서 설치] > [목록 불러오기]에서 필요한 팩을 고르고 [받아서 검사]를 누릅니다(기대는 팩은 함께 받습니다). 검사 결과를 보고 "서명 없는 업무팩…확인했습니다"를 체크한 뒤 [설치]를 누릅니다.
4. 또는 아래 링크로 `.jbpack`을 받아(각 `.sha256`으로 확인 가능) [업무팩 올리기]에서 한 번에(또는 위 표 순서대로) 올립니다. 이미 설치한 팩은 같은 방법으로 올리면 새 판으로 바뀝니다. 쓰고 있는 팩은 모두 함께 올리는 것이 좋습니다.
5. 위 띠의 [지금 다시 시작]으로 프로그램을 다시 시작하면 메뉴에 기준정보·재고·물류·제조가 생깁니다.
6. 팩이 만든 업무 흐름 지도(프로세스)는 0.0.28부터 설치할 때 바로 게시되어 해당 업무 메뉴에 보입니다(필요 없으면 [프로세스 관리]에서 [게시 내리기]).
7. 초기 데이터(품목·거래처·기초 재고·이전 시스템 이력 등)는 [데이터 관리] > **데이터 가져오기**에서 엑셀 양식을 내려받아 채워 올립니다.
8. PDA·태블릿 같은 현장 기기는 사내망 공유를 켠 뒤 브라우저에서 `http://<이 PC 주소>:<포트>/#/f`를 열고 같은 계정으로 로그인합니다.

**바로 다운로드 링크**

```
https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.31/common-code-1.0.1.jbpack
```
```
https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.31/common-item-1.3.2.jbpack
```
```
https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.31/common-partner-1.2.1.jbpack
```
```
https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.31/common-stock-1.5.2.jbpack
```
```
https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.31/logistics-1.5.5.jbpack
```
```
https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.31/manufacturing-1.5.4.jbpack
```

## 소개 영상

프로세스 작성, 양식으로 데이터 입력, 리포트로 데이터 조회를 Claude와 함께 쉽게 하는 모습을 보여 주는 약 3분 소개 영상입니다(1920×1080, 한국어 음성·자막, 약 54MB). 프로그램 설치와 상관없이 따로 받아 볼 수 있습니다. 영상과 샘플 데이터는 v0.0.23 릴리스에 올라가 있습니다. 창고 입고·출고 업무를 예시로, Claude에게 요청한 내용과 실제 화면을 보여 줍니다. 화면의 데이터는 모두 가상 샘플입니다.

**바로 다운로드 링크 (mp4)**

```
https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.23/JhsBrief-intro-video.mp4
```

## 샘플 데이터

영상의 예시를 직접 따라 해 볼 수 있는 샘플 묶음입니다(zip 약 0.6MB, 풀면 약 6.2MB). 모든 값은 가상 데이터입니다. 자세한 순서는 묶음 안 `README.md`에 있습니다.

**업무팩 따라 하기 (`business_pack/`, 프로그램 0.0.26 이상)** — 업무팩 영상의 자전거 조립 공장(새봄자전거) 예시

- `import/`: 데이터 가져오기용 엑셀 10개(품목 분류·품목·거래처·창고·위치·불량 사유·BOM·기초 재고·입고 이력·출고 이력·생산 실적 이력). 업무팩 6개를 설치한 뒤 "데이터 관리 > 데이터 가져오기"에서 번호 순서대로 올립니다.
- `legacy/`: 이전 시스템 엑셀 원본(기준정보, 2026-12-22 현재 재고, 2026년 입고·출고·생산 이력). 참고용입니다.
- `forms/inspection_incoming.xlsx`: 수입 검사 작업일지 엑셀 양식(새 프로세스 만들기 예시).

**외부 DB·작업일지 따라 하기** — 소개 영상의 창고 입고·출고 예시

- `worklog_sample.duckdb`: 샘플 데이터베이스(DuckDB 파일, 암호 없음). 2026년 1년 치 입고·출고 기록. "데이터 관리 > 외부 DB 연결"에서 DB 종류 **DuckDB 파일**로 연결합니다.
- `forms/`: 하차·입고(검수)·적치·출고 작업일지 엑셀 양식 4개. "양식 > 양식 등록"에서 올리면 입력 칸을 자동으로 찾습니다.

**인터페이스 따라 하기 (프로그램 0.0.27 이상)** — 같은 DuckDB 파일의 가상 ERP 품목 표 `erp_item`

- 인터페이스 엔진으로 ERP 품목을 업무팩 품목에 받고, 받은 행에 플래그(`if_yn` Y/E·처리 시각·이유)를 되씁니다. 플래그를 쓰므로 `worklog_sample.duckdb`를 복사한 사본에 연결하세요.

**여러 단계 BOM 예시** — 같은 DuckDB 파일의 `bom_item`·`bom_line`·`bom_stock`·`bom_tree`

- 3단계(밸런스 자전거)·4단계(접이식 자전거)·5단계(전기 산악 자전거) BOM과 필요한 원자재 재고입니다.

압축은 프로그램 데이터 폴더 밖에 풀어 주세요(그 안의 파일은 연결할 수 없습니다).

**바로 다운로드 링크 (zip)**

```
https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.31/JhsBrief-sample-data.zip
```

## 이전 버전

| 버전 | 배포일 | 다운로드 링크 |
|---|---|---|
| v0.0.30 | 2026-12-24 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.30/JhsBrief-0.0.30-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.30/JhsBrief-0.0.30-mac-arm64.zip` |
| v0.0.29 | 2026-12-24 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.29/JhsBrief-0.0.29-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.29/JhsBrief-0.0.29-mac-arm64.zip` |
| v0.0.28 | 2026-12-24 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.28/JhsBrief-0.0.28-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.28/JhsBrief-0.0.28-mac-arm64.zip` |
| v0.0.27 | 2026-12-24 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.27/JhsBrief-0.0.27-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.27/JhsBrief-0.0.27-mac-arm64.zip` |
| v0.0.26 | 2026-12-24 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.26/JhsBrief-0.0.26-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.26/JhsBrief-0.0.26-mac-arm64.zip` |
| v0.0.25 | 2026-12-23 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.25/JhsBrief-0.0.25-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.25/JhsBrief-0.0.25-mac-arm64.zip` |
| v0.0.24 | 2026-12-21 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.24/JhsBrief-0.0.24-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.24/JhsBrief-0.0.24-mac-arm64.zip` |
| v0.0.23 | 2026-12-20 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.23/JhsBrief-0.0.23-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.23/JhsBrief-0.0.23-mac-arm64.zip` |
| v0.0.22 | 2026-12-16 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.22/JhsBrief-0.0.22-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.22/JhsBrief-0.0.22-mac-arm64.zip` |
| v0.0.21 | 2026-12-16 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.21/JhsBrief-0.0.21-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.21/JhsBrief-0.0.21-mac-arm64.zip` |
| v0.0.20 | 2026-12-13 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.20/JhsBrief-0.0.20-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.20/JhsBrief-0.0.20-mac-arm64.zip` |
| v0.0.19 | 2026-12-13 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.19/JhsBrief-0.0.19-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.19/JhsBrief-0.0.19-mac-arm64.zip` |
| v0.0.18 | 2026-12-12 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.18/JhsBrief-0.0.18-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.18/JhsBrief-0.0.18-mac-arm64.zip` |
| v0.0.17 | 2026-12-12 | Windows: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.17/JhsBrief-0.0.17-win-x64.zip`<br>Mac: `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.17/JhsBrief-0.0.17-mac-arm64.zip` |
| v0.0.16 | 2026-12-07 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.16/JhsBrief-0.0.16-win-x64.zip` |
| v0.0.15 | 2026-12-05 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.15/JhsBrief-0.0.15-win-x64.zip` |
| v0.0.14 | 2026-12-04 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.14/JhsBrief-0.0.14-win-x64.zip` |
| v0.0.13 | 2026-12-04 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.13/JhsBrief-0.0.13-win-x64.zip` |
| v0.0.12 | 2026-12-03 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.12/JhsBrief-0.0.12-win-x64.zip` |
| v0.0.11 | 2026-12-02 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.11/JhsBrief-0.0.11-win-x64.zip` |
| v0.0.10 | 2026-12-02 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.10/JhsBrief-0.0.10-win-x64.zip` |
| v0.0.9 | 2026-12-02 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.9/JhsBrief-0.0.9-win-x64.zip` |
| v0.0.8 | 2026-12-02 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.8/JhsBrief-0.0.8-win-x64.zip` |
| v0.0.7 | 2026-12-01 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.7/JhsBrief-0.0.7-win-x64.zip` |
| v0.0.6 | 2026-11-30 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.6/JhsBrief-0.0.6-win-x64.zip` |
| v0.0.5 | 2026-11-27 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.5/JhsBrief-0.0.5-win-x64.zip` |
| v0.0.4 | 2026-11-27 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.4/JhsBrief-0.0.4-win-x64.zip` |
| v0.0.3 | 2026-11-26 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.3/JhsBrief-0.0.3-win-x64.zip` |
| v0.0.2 | 2026-11-25 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.2/JhsBrief-0.0.2-win-x64.zip` |
| v0.0.1 | 2026-11-24 | `https://github.com/Zohs108/JhsBrief-releases/releases/download/v0.0.1/JhsBrief-0.0.1-win-x64.zip` |

## 모든 버전 보기

```
https://github.com/Zohs108/JhsBrief-releases/releases
```

