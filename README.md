# [MSX2] 드래곤 슬레이어6 영웅전설 한글패치

MSX2 **드래곤 슬레이어 영웅전설**(ドラゴンスレイヤー英雄伝説) 한글패치입니다.

- 블로그 소개글: https://dwyn.tistory.com/16
- 최신 버전 다운로드: [Releases](../../releases/latest)
- 버그 제보: [Issues → 버그 제보](../../issues/new/choose)
<!-- - 후원: https://litt.ly/dwyn -->

## 작업 사항 및 변경 이력

주요 작업 사항, 추가 기능, 변경 이력 등 자세한 내용은 **[블로그](https://dwyn.tistory.com/16)** 글을 참조해 주세요.

본 한글패치의 정보를 공유하실 때는 블로그 패치 글로 링크를 걸어 주세요.

## 적용 방법

1. [Releases](../../releases/latest)에서 패치 파일(`.zip`)을 받아 압축을 풉니다.
2. 같은 폴더에 직접 가지고 계신 **원본 디스크 이미지 4장**(프로그램, 시나리오 1~3)을 넣습니다. 파일 이름은 상관없고, zip으로 묶인 그대로도 됩니다.
3. 실행합니다. (파이썬 3.8 이상 필요, 추가 라이브러리 없음)
   - 에뮬레이터용 롬: `make_rom.cmd` → `DS6_KOR.rom` (롬 형식 **ASCII16**, 세이브는 FM-PAC SRAM, MSX turbo R 기종이면 자동으로 R800)
   - MiSTer(MSX 코어)용 VHD: MiSTer 공식 [sdcreate.zip](https://github.com/MiSTer-devel/MSX-old_MiSTer/raw/master/Utils/sdcreate.zip)을 같은 폴더에 넣고 `make_vhd.cmd` → `DS6_KOR_MiSTer.vhd`
     (예전에 쓰던 VHD를 `user.vhd`로 같은 폴더에 두면 그 안의 세이브를 옮겨 줍니다. MiSTer에서는 OSD Slot2 = MegaRAM ASCII-16K 2MB)

에뮬레이터(openMSX·blueMSX)·turbo R·MiSTer별 자세한 순서는 압축 파일 안 `사용법.txt`를 봐 주세요.

### 체크섬 확인

패치는 **일본판 MSX2 디스크 이미지**(TOSEC `Dragon Slayer 6 - The Legend of Heroes (1990)(Falcom)(ja)(Disk 1~4 of 5)`)에 적용해야 합니다. 유저 디스크는 필요 없습니다.

| 구분 | CRC32 | MD5 | SHA1 |
|---|---|---|---|
| 원본 프로그램 디스크 (Disk 1 of 5, 737,280바이트) | `2319FA5E` | `5A94F1D1AB10DB08CCCC37FA35DD2C14` | `278A012C211B75FB428BB27EEF11851CE3F2FA0F` |
| 원본 시나리오 디스크 1 (Disk 2 of 5, 737,280바이트) | `60A6A823` | `2B8786D9F6AF7E79C1C181608A831DD2` | `4BBAC5594AA434FAFB9AEE11C09C5B9924382E9E` |
| 원본 시나리오 디스크 2 (Disk 3 of 5, 737,280바이트) | `B3FE52EE` | `637B4D5C25116525D6A8F763058A70EB` | `CFD131929DF6ED4208E88CCA6F60BB2ADFA0E343` |
| 원본 시나리오 디스크 3 (Disk 4 of 5, 737,280바이트) | `E826DB6F` | `3AC64F40CAF5AB77A208936593FC272C` | `79AB473619B0B5224A15C5C8C374CECEDA3C5CF8` |
| 패치 후 롬 (v0.92, 2,097,152바이트) | `1041EE4D` | `9DB745A0815D71AC06F4AAD8C715825D` | `618F48C339CB8EE14494F0D2A2AFD52E96942888` |

> 이 저장소에는 패치 파일만 있습니다. 게임 이미지, 패치를 적용한 롬, MSX BIOS·MSX-DOS는 배포하지 않으며, 요청에도 응하지 않습니다.
