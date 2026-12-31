# [MSX2] 드래곤 슬레이어6 영웅전설 한글패치

> **패치 파일은 블로그에서 배포합니다.**
> **▶ 다운로드: https://dwyn.tistory.com/16**

MSX2 **드래곤 슬레이어 영웅전설**(ドラゴンスレイヤー英雄伝説) 한글패치입니다.

- 블로그 소개글: https://dwyn.tistory.com/16
- 최신 버전 다운로드: [블로그](https://dwyn.tistory.com/16)
- 버그 제보: [Issues → 버그 제보](../../issues/new/choose)
<!-- - 후원: https://litt.ly/dwyn -->

## 작업 사항 및 변경 이력

주요 작업 사항, 추가 기능, 변경 이력 등 자세한 내용은 **[블로그](https://dwyn.tistory.com/16)** 글을 참조해 주세요.

본 한글패치의 정보를 공유하실 때는 블로그 패치 글로 링크를 걸어 주세요.

### v0.92 (2026.12.20)

- **MSX turbo R 대응**: turbo R에서 켜면 CPU를 R800으로 바꿔 빠르게 돌아갑니다. 걸을 때 화면이 2배 넘게 자주 그려져 더 부드럽습니다(게임 속도는 같음).
- **부팅할 때 VDP 속도를 직접 재서 화면 그리는 방식을 고릅니다.** 고속 VDP가 있는 MiSTer 옛 MSX 코어에서는 고속 방식, 고속 VDP가 없는 새 MSX 코어·에뮬레이터·실기에서는 일반 방식으로 그립니다.
- 게임 안 **「기타 → 디버그」** 추가: 지금 기종·CPU 속도·화면 방식·VDP 속도를 보여 줍니다.
- v0.9 세이브는 그대로 이어서 쓸 수 있습니다.

## 적용 방법

1. [블로그](https://dwyn.tistory.com/16)에서 패치 파일(`.zip`)을 받아 압축을 풉니다.
2. 같은 폴더에 직접 가지고 계신 **원본 디스크 이미지 4장**(프로그램, 시나리오 1~3)을 넣습니다. 파일 이름은 상관없고, zip으로 묶인 그대로도 됩니다.
3. 실행합니다. (파이썬 3.8 이상 필요, 추가 라이브러리 없음)
   - 에뮬레이터용 롬: `make_rom.cmd` → `DS6_KOR.rom` (롬 형식 **ASCII16**, 세이브는 FM-PAC SRAM)
   - MiSTer(MSX 코어)용 VHD: MiSTer 공식 [sdcreate.zip](https://github.com/MiSTer-devel/MSX-old_MiSTer/raw/master/Utils/sdcreate.zip)을 같은 폴더에 넣고 `make_vhd.cmd` → `DS6_KOR_MiSTer.vhd`
     (예전에 쓰던 VHD를 `user.vhd`로 같은 폴더에 두면 그 안의 세이브를 옮겨 줍니다.)

openMSX 메뉴 순서, 명령줄 사용법 등은 압축 파일 안 `사용법.txt`에도 있습니다.

## MiSTer에서 하기 — 옛 MSX 코어를 권장합니다 (2026.12.20 기준)

2026년 12월에 MiSTer의 MSX 코어가 바뀌었습니다.

| | 옛 MSX 코어 | 새 MSX 코어 |
|---|---|---|
| 정체 | 1chipMSX(OCM)를 옮긴 코어 | 예전 「MSX1」 코어가 이름을 이어받은 것, 기종 팩(.msx)을 골라 씀 |
| 받는 곳 | [MSX-old_MiSTer](https://github.com/MiSTer-devel/MSX-old_MiSTer) (보관 저장소) `_releases/MSX_20260603.rbf` | [MSX_MiSTer](https://github.com/MiSTer-devel/MSX_MiSTer) (업데이트로 받는 코어) |
| VHD 넣는 폴더 | `games/MSX` | `games/MSX1` |
| 구동 순서 | VHD 마운트 + Slot2 = MegaRAM ASCII-16K 2MB → 리셋 | Load ROM PACK → 1chipMSX 팩, Load SD card → VHD → 리셋 |
| 세이브 기록(저장 뒤 리셋) | OSD(F12) **「Reset」** 또는 MiSTer **USER 버튼**(짧게) | OSD(F12) **「Reset and close OSD」** (USER 버튼은 안 됨: 메모리가 지워져 세이브가 기록되지 않음) |
| 고속 VDP | **됨** | 안 됨 (코어에 아직 구현되지 않음) |
| 이 패치의 화면 | **고속 모드** (캐릭터 이동과 화면 스크롤 모두 부드러움) | 일반 모드 (CPU는 빠르지만 화면은 순정 MSX2 수준) |

이 패치의 자랑인 **「화면 스크롤까지 부드러운 고속 모드」는 고속 VDP가 있어야 동작합니다.**
새 코어는 1chipMSX 기종을 고르면 CPU는 빨라지지만 VDP(화면 칩)가 순정 MSX2와 같은 속도라 고속 모드를 쓸 수 없습니다.
**가장 부드럽게 즐기시려면 옛 MSX 코어를 쓰세요.**

게임 안 「기타 → 디버그」로 잰 값입니다. (VDP 숫자는 1/60초 동안 VDP가 복사 명령을 몇 번 끝내는지, 클수록 빠름)

| 환경 | 기종 표시 | CPU | 화면 방식 | VDP | 부팅 측정 VDP |
|---|---|---|---|---|---|
| **MiSTer 옛 코어 (실기)** | 1chipMSX | Z80 8.74MHz | **고속** | **60** | 60 |
| MiSTer 새 코어 + 1chipMSX 팩 (실기) | 1chipMSX | Z80 8.74MHz | 원작/표준 | 14 | 14 |
| 에뮬레이터 MSX2 (Philips NMS 8250) | MSX2 | Z80 3.60MHz | 원작/표준 | 13 | 13 |
| 에뮬레이터 MSX turbo R (FS-A1ST) | MSX turbo R | R800 9.18MHz | 원작/표준 | 13 | 13 |

| 옛 코어: 고속 / VDP 60 | 새 코어: 원작 / VDP 14 |
|---|---|
| ![옛 코어 디버그 화면](images/dbg_mister_old_screen.jpg) | ![새 코어 디버그 화면](images/dbg_mister_new_screen.jpg) |

- 옛 코어의 VDP는 순정의 약 4.6배 빠릅니다. 새 코어는 순정과 같습니다.
- CPU 8.74MHz는 Z80 기준으로 바꾼 값입니다(패치가 켜는 8.06MHz에 명령마다 붙는 대기가 없어 높게 나옴). 새 코어도 CPU 속도는 옛 코어와 같습니다.
- 화면 방식 「원작」은 설정의 이동 속도가 「빠르게」일 때, 「표준」은 「보통」 이하일 때 나옵니다.
- 패치는 부팅할 때 VDP 속도를 직접 재서(30 이상이면 고속) 화면 방식을 고르므로, 어느 코어에서든 알아서 맞는 방식으로 돌아갑니다.

### 옛 MSX 코어 (권장)

1. [MSX-old_MiSTer](https://github.com/MiSTer-devel/MSX-old_MiSTer)의 `_releases/MSX_20260603.rbf`를 SD 카드 `_Computer` 폴더에 넣습니다.
2. `DS6_KOR_MiSTer.vhd`를 SD 카드 `games/MSX/`에 복사합니다.
3. 옛 MSX 코어를 켜고 OSD(F12)에서 VHD 마운트 = `DS6_KOR_MiSTer.vhd`, **Slot2 = MegaRAM ASCII-16K 2MB**로 두고 리셋합니다.
4. 저장: 게임에서 「기타 → SAVE」 → 저장 매체 「디스크」로 저장한 뒤, **OSD(F12) 「Reset」 또는 MiSTer USER 버튼(짧게)**으로 리셋하면 「Writing save to DS6SAVE.DAT ...」가 나오며 VHD에 기록됩니다. (USER 버튼을 1.5초 넘게 누르면 메모리가 지워져 기록되지 않습니다)

### 새 MSX 코어

1. 새 코어 안내(update_msx_packs)대로 기종 팩을 만듭니다.
2. `DS6_KOR_MiSTer.vhd`를 SD 카드 `games/MSX1/`에 복사합니다.
3. OSD(F12) → **Load ROM PACK** → `1chipMSX.msx`, **Load SD card** → `DS6_KOR_MiSTer.vhd` → 리셋.
4. Slot1·Slot2는 비워 둬도 게임과 세이브 불러오기가 됩니다(실기 확인).
5. 저장: 게임에서 「기타 → SAVE」 → 저장 매체 「디스크」로 저장한 뒤, **OSD(F12) → 「Reset and close OSD」**로 리셋하면 VHD에 기록됩니다(실기 확인).
   **MiSTer USER 버튼으로 리셋하면 안 됩니다.** 새 코어의 USER 버튼은 메모리를 처음 켠 상태로 다시 채우는 리셋이라, 기록하려던 세이브가 사라집니다.

일반 MSX2·turbo R 기종 팩에 `DS6_KOR.rom`을 직접 꽂는 방법은 코어의 매퍼 목록에 이 롬이 없어 「Not find CRC32 in DB」로 켜지지 않습니다.

## 에뮬레이터에서 하기 — blueMSX + turbo R 권장

에뮬레이터에서는 **MSX turbo R 기종**을 권장합니다. 롬이 알아서 R800으로 바꿔, 걸을 때 화면이 일반 MSX2보다 눈에 띄게 부드럽습니다.
(화면 전체 스크롤은 turbo R의 VDP도 일반 MSX2와 같은 속도라 그대로입니다.)

| 에뮬레이터 turbo R: R800 9.18MHz | 에뮬레이터 MSX2: Z80 3.60MHz |
|---|---|
| ![turbo R 디버그 화면](images/dbg_emu_turbor.jpg) | ![MSX2 디버그 화면](images/dbg_emu_msx2.jpg) |

아래는 blueMSX 2.8.2(한국어 화면) 기준입니다. blueMSX에는 turbo R 기종(MSXturboR)이 들어 있습니다.

**1) 옵션 → 에뮬레이션**

![옵션 메뉴](images/bm01_options_menu.jpg)

**2) MSX 머신을 「MSXturboR」로 고르고 확인**

![MSX 머신 목록](images/bm03_machine_list.jpg)

![MSXturboR 선택](images/bm02_machine.jpg)

**3) 파일 → 카트리지 슬롯 1 → 삽입**

![카트리지 슬롯 1 삽입](images/bm04_cart1_menu.jpg)

**4) DS6_KOR.rom 을 고르면 롬 형식이 「Konami SCC」 등 엉뚱한 것으로 잡힙니다. 그대로 열면 켜지지 않습니다.**

![롬 형식이 잘못 잡힘](images/bm05_file_scc.jpg)

**5) 롬 형식 목록에서 「ASCII 16」 을 고릅니다.** (「ASCII 16 (SRAM)」 아님)

![ASCII 16 선택](images/bm06_romtype_list.jpg)

**6) 롬 형식이 「ASCII 16」인지 확인하고 열기**

![ASCII 16 확인 후 열기](images/bm07_file_ascii16.jpg)

**7) 세이브용 FM-PAC: 파일 → 카트리지 슬롯 2 → 특수 카트리지 삽입 → FM-PAC 카트리지**

![FM-PAC 넣기](images/bm08_fmpac_menu.jpg)

**8) 게임이 켜집니다.** 저장은 게임에서 「기타 → SAVE」 → 저장 매체 「SRAM」 (FM-PAC에 저장됨)

![타이틀 화면](images/bm09_title.jpg)

## 체크섬 확인

패치는 **일본판 MSX2 디스크 이미지**(TOSEC `Dragon Slayer 6 - The Legend of Heroes (1990)(Falcom)(ja)(Disk 1~4 of 5)`)에 적용해야 합니다. 유저 디스크는 필요 없습니다.

| 구분 | CRC32 | MD5 | SHA1 |
|---|---|---|---|
| 원본 프로그램 디스크 (Disk 1 of 5, 737,280바이트) | `2319FA5E` | `5A94F1D1AB10DB08CCCC37FA35DD2C14` | `278A012C211B75FB428BB27EEF11851CE3F2FA0F` |
| 원본 시나리오 디스크 1 (Disk 2 of 5, 737,280바이트) | `60A6A823` | `2B8786D9F6AF7E79C1C181608A831DD2` | `4BBAC5594AA434FAFB9AEE11C09C5B9924382E9E` |
| 원본 시나리오 디스크 2 (Disk 3 of 5, 737,280바이트) | `B3FE52EE` | `637B4D5C25116525D6A8F763058A70EB` | `CFD131929DF6ED4208E88CCA6F60BB2ADFA0E343` |
| 원본 시나리오 디스크 3 (Disk 4 of 5, 737,280바이트) | `E826DB6F` | `3AC64F40CAF5AB77A208936593FC272C` | `79AB473619B0B5224A15C5C8C374CECEDA3C5CF8` |
| 패치 후 롬 (v0.92, 2,097,152바이트) | `97872192` | `434194D5C40C677A116059B02788AAC7` | `8FA22552DFA660C859BABFAE9AAFA92DD2C47DE6` |

> 패치 파일은 블로그에서만 배포합니다. 게임 이미지, 패치를 적용한 롬, MSX BIOS·MSX-DOS는 배포하지 않으며, 요청에도 응하지 않습니다.
