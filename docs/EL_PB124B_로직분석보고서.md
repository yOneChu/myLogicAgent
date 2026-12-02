# `EL_PB124B` 로직 분석 보고서

## 1. 기본 정보 (Header)
- **PID**: `EL_PB124B` (CWT Suspension Sheave `B124B` 블럭 자재 선정 로직)
- **최신 버전 (`VERSION`)**: `126` (`HOUID`: `1313058`, 등록일시: `2026-12-02`)
- **전체 행 수**: `686행` (`NO 1` ~ `NO 686`)

---

## 2. 전체 실행 흐름 (`ADDR` / `GOTO` 구조)

```mermaid
flowchart TD
    INIT["INIT (NO 1~15) : 선행 CALL 7건 및 변수 초기화"]
    RM["RM (NO 526~684) : 교체공사 재사용 프레임 기준 선정"]
    MAIN["MAIN (NO 16~29) : 북미 ASME 기종 선정"]
    STOP1(["종료 : STOP"])
    SL["STOP_LOGIC (NO 30~65) : LUXEN_2 / NEX 계열 선정"]
    STOP2(["종료 : STOP"])
    G1["일반구간 1 (NO 66~315) : GTLX / GTSS 계열 및 중국산 분기"]
    PL["PLASTIC (NO 316~418) : 플라스틱 시브 판별 및 선정"]
    G2["일반구간 2 (NO 419~525) : GY 계열 권상기 및 기타 사양"]
    SH["SHINANSAN (NO 685~686) : 신안산선 네고 자재 치환"]

    INIT -->|교체공사 CWT 프레임 재사용| RM
    INIT -->|일반 신설 및 기타| MAIN
    MAIN -->|조건 일치| STOP1
    MAIN -->|미일치| SL
    SL -->|조건 일치| STOP2
    SL -->|미일치| G1
    G1 -->|조건 일치 시 GOTO SHINANSAN| SH
    G1 -->|미일치| PL
    PL -->|조건 일치 시 GOTO SHINANSAN| SH
    PL -->|미일치| G2
    G2 -->|GOTO SHINANSAN| SH
    RM -->|GOTO SHINANSAN| SH
```

| 순서 | 구간 (`ADDR`) | 행 범위 (`NO`) | 주요 역할 | 분기 (`GOTO`) |
|:---:|---|---|---|---|
| 1 | `INIT` | `1 ~ 15` | 선행 계산 PID 7개 `CALL`, 출력 변수 초기화, 교체공사 분기 | `RM` 또는 `MAIN` |
| 2 | `MAIN` | `16 ~ 29` | 북미(`ASME`) 기종(`WBSS_US`, `WBLX_US`) 자재 선정 | 일치 시 `STOP` |
| 3 | `STOP_LOGIC` | `30 ~ 65` | 북미 미해당 차단, `LUXEN_2` / `NEX_MR` / `NEX_MRL` 자재 선정 | 일치 시 `STOP` |
| 4 | 일반구간 1 (`#`) | `66 ~ 315` | `GTLX` / `GTSS` 계열 표준 자재 및 중국산(`CHINA_PARTS_B124B`) 분기 | 일치 시 `SHINANSAN` |
| 5 | `PLASTIC` | `316 ~ 418` | 플라스틱 시브(`PLASTIC_SHEAVE`) 적용 여부 판별 및 자재 선정 | 일치 시 `SHINANSAN` |
| 6 | 일반구간 2 (`#`) | `419 ~ 525` | `GY` 계열 권상기 및 `!(GTLX,GTSS)` 기타 사양 자재 선정 | `SHINANSAN` |
| 7 | `RM` | `526 ~ 684` | 교체공사 CWT 프레임 재사용 시 외경(`OD_B124B`)/홀수(`HOLE_N_B124B`) 기준 선정 | `SHINANSAN` |
| 8 | `SHINANSAN` | `685 ~ 686` | 신안산선 네고 대상(`SHINANSAN_NEGO=Y`)인 경우 최종 자재 치환 | 종료 |

---

## 3. 구간별 상세 로직 분석

### 3.1 `INIT` 구간 (`NO 1` ~ `NO 15`, 15행)
1. **선행 PID 호출 (`CALL`)**
   - `NO 2`: `CAL_MRLTMP` (`MRLTMP` 산출)
   - `NO 3`: `CAL_APPLICATION_INNOVER_NEO` (`APPLICATION_INNOVER_NEO` 산출)
   - `NO 4`: `CAL_RB_AG` (`RB_AG` 산출)
   - `NO 5`: `EL_PB181A` (`GL_CODE_B181A` 등 `B181A` 관련 코드 참조)
   - `NO 6`: `CAL_LUXEN_G_ECSL` (`LUXEN_G_ECSL` 산출)
   - `NO 7`: `CAL_NEX_PLANB_ECSL` (`NEX_PLANB_ECSL` 산출)
   - `NO 8`: `CAL_CHINA_PARTS` (PLAN-C 중국산 적용 유무 `CHINA_PARTS_B124B` 산출)
2. **출력 변수 선언 및 초기화 (`NO 9` ~ `NO 10`)**
   - `OUTPUT`: `EL_PB124B`, `B124B_SHW` (B181B에서 Subweight 무게 계산용), `HOLE_B124B` (ERR_MEC에서 CWT Frame 조립홀 정합성 검토용)
   - `DWG_B124B=None`, `CHINA_CMT_B124B=N` (중국어 주석 적용 여부 구분인자)
3. **교체공사(재사용) 우선 분기 (`NO 14` ~ `NO 15`)**
   - `EL_ATYP=!(GTSS,GTSS_E,GTLX,GTLX_E)` AND `EL_DREUSE=Y` AND `EL_DCWFRM=!N` AND `EL_DCWFRW=>0` 이면 `RM`으로 이동 (`GOTO=RM`)
   - 그 외에는 `MAIN`으로 이동 (`GOTO=MAIN`)

### 3.2 `MAIN` 구간 (`NO 16` ~ `NO 29`, 14행)
- 북미(`ASME`) 사양인 `WBSS_US`, `WBLX_US` 기종에 대해 권상기(`EL_ETM`), 속도(`EL_ASPD`), 로프 직경/본수(`EL_ERPD`, `EL_ERPW`), 내진 구역(`EL_ASEZO`), CWT BG(`EL_ECWBG`) 등을 조건으로 `12400167G*`, `12400256G*`, `12400735G*` 자재를 선정하고 `GOTO=STOP`으로 종료합니다.

### 3.3 `STOP_LOGIC` 구간 (`NO 30` ~ `NO 65`, 36행)
- `NO 30`: 앞선 `MAIN`에서 처리되지 않은 `?US?` + `?ASME?` 기종은 `EL_PB124B=None`으로 두고 `STOP` 처리합니다.
- `NO 32` ~ `NO 65`: 브랜드(`EL_ABRAND`)가 `LUXEN_2`, `NEX_MR`, `NEX_MRL`이거나 고속/특수 기종(`GTSS_E`, `GTSS`)인 경우를 처리하며, 선정 후 `SHINANSAN`을 거치지 않고 바로 `GOTO=STOP`으로 종료합니다. (`B124B_SHW`, `DWG_B124B`를 함께 산출하는 행 다수)

### 3.4 일반구간 1 (`NO 66` ~ `NO 315`, 250행)
- `NO 67` ~ `NO 68`: `GTSS_R` 기종이면서 기존 설치업체가 `?HD_G?`인 교체공사 케이스를 별도 처리(`GOTO=STOP`)합니다.
- `NO 70` ~ `NO 315`: 주로 `GTLX`, `GTSS`, `GTLX_E`, `GTSS_E` 등 표준 기종 대상입니다.
  - 중국산 적용 여부(`CHINA_PARTS_B124B=N/Y`)에 따라 자재번호와 `CHINA_CMT_B124B`를 분기합니다.
  - 로프 본수/직경, 권상기, CWT 사양(`EL_ECWSD`, `EL_ECWBG`, `EL_ECWW`, `EL_ECWSL`), 각도 계산식(`$ atan( {EL_EPPY}/{EL_EPPX} ) $`) 등을 조합해 `EL_PB124B`, `B124B_SHW`, `HOLE_B124B`를 산출한 뒤 `GOTO=SHINANSAN`으로 이동합니다.

### 3.5 `PLASTIC` 구간 (`NO 316` ~ `NO 418`, 103행)
- `NO 316`: 기본값 `PLASTIC_SHEAVE=N` 설정
- `NO 317`: `EL_ZFDA >= 20220309` AND `EL_ETM`이 `,?GT17?,?GT25?,?GT30?` AND `EL_ASPD <= 120`이면 `PLASTIC_SHEAVE=Y`로 설정
- 이후 `PLASTIC_SHEAVE` 값과 CWT/로프/권상기 조건에 따라 플라스틱 시브 및 일반 시브 자재를 선정하고 `GOTO=SHINANSAN`으로 이동합니다.

### 3.6 일반구간 2 (`NO 419` ~ `NO 525`, 107행)
- `?GY35?`, `GY17VA`, `GY17A` 권상기 및 `!(GTLX,GTSS)` 기종 등에 대한 자재(`12400735G*`, `124100442`, `124100454` 등)를 선정하고 `GOTO=SHINANSAN`으로 이동합니다.

### 3.7 `RM` 구간 (교체공사/재사용, `NO 526` ~ `NO 684`, 159행)
- `INIT`에서 CWT 프레임 재사용(`EL_DREUSE=Y`, `EL_DCWFRM!=N`, `EL_DCWFRW>0`) 조건을 만족할 때 진입합니다.
- 기존 CWT 프레임 폭(`EL_DCWFRW`) 안에 들어갈 수 있도록 시브 외경(`OD_B124B`) 조건(`EL_DCWFRW <= ...`)과 홀 개수(`HOLE_N_B124B`)를 함께 산출하며, 완료 시 `GOTO=SHINANSAN`으로 이동합니다.

### 3.8 `SHINANSAN` 구간 (`NO 685` ~ `NO 686`, 2행)
- `NO 685`: `CALL CAL_SHINANSAN_NEGO`
- `NO 686`: `SHINANSAN_NEGO=Y` AND `EL_PB124B=!N`이면 기존 선정된 자재를 `NEGO_MEC_ASIS={EL_PB124B}`에 백업하고 `CALL CAL_SHINANSAN_MEC`을 호출한 뒤 `EL_PB124B={NEGO_MEC_TOBE}`로 최종 치환합니다.

---

## 4. 주요 사용 변수 요약

| 구분 | 주요 코드/변수명 | 설명 |
|---|---|---|
| **주요 입력 (`SPEC`)** | `EL_ERPW`, `EL_ERPD`, `EL_ERPR` | 로프/벨트 본수, 직경, 로핑비(`2:1`, `4:1` 등) |
| | `EL_ATYP`, `EL_ABRAND`, `EL_ETM` | 기종, 브랜드, 권상기 |
| | `EL_ASPD`, `EL_ACAPA`, `EL_ACD2` | 속도, 용량, 적용코드 |
| | `EL_ECWSD`, `EL_ECWBG`, `EL_ECWSL`, `EL_ECWW`, `EL_ECWTP` | CWT 시브 직경(`EL_ECWSD`), CWT 위치(`EL_ECWTP`) 및 치수 변수 |
| | `EL_DREUSE`, `EL_DCWFRM`, `EL_DCWFRW` | 교체공사 여부, 재사용 CWT 프레임, 프레임 폭 |
| **주요 산출 (`KEY`)** | `EL_PB124B` | 최종 선정된 B124B 자재번호 (`620회`) |
| | `CHINA_CMT_B124B` | 중국어 주석 적용 여부 (`235회`) |
| | `OD_B124B`, `HOLE_N_B124B` | (RM 구간) CWT Suspension Sheave 외경 / 홀 개수 (`각 145회`) |
| | `B124B_SHW` | B181B Subweight 무게 계산용 값 (`136회`) |
| | `HOLE_B124B` | ERR_MEC CWT Frame 조립홀 정합성 검토용 값 (`102회`) |
| | `DWG_B124B` | 도면 관련 구분값 (`15회`) |

---

## 5. 문법 및 정합성 체크 결과
- **`SPEC` 공백 + `CON` 값 존재 오류**: `0건` (정상)
- **`GOTO` 라벨 누락**: `0건` (`SHINANSAN`, `STOP`, `RM`, `MAIN` 모두 `ADDR`에 정상 존재)
- **중복 행**: `NO 524`와 `NO 682`가 `SPEC`/`KEY` 없이 `GOTO=SHINANSAN`만 지정된 완전 중복 행으로 존재합니다.
- **`SPEC`만 존재하고 `CON`이 빈 칸인 경우**: 총 `1,403건`이 존재합니다(예: `NO 178`, `NO 181`, `NO 182`의 `EL_ATYP`, `EL_ASPD`, `EL_ECWBG` 등). 로직 작성 시 사용하지 않는 조건 컬럼의 값을 비워둔 패턴으로 보이나, 문법 규칙상 해당 조건이 의도된 공백인지 `[확인 필요]` 대상입니다.
