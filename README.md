# BangSSong (방쏭)

가볍고 깔끔한 음악 재생기입니다.

**100% 무료 · 가정용·상업용 모두 사용 가능 · 광고 없음 · 정보 수집 없음**

새 버전 확인 때만 GitHub에 접속하며, 설정에서 끌 수 있습니다.

## 다운로드

오른쪽 **Releases**에서 최신 버전을 받으세요. 안내 페이지: https://banx.kr/bt/bssong/

| 운영체제 | 파일 |
|---|---|
| Windows 10 / 11 (64비트) | `BangSSong-Setup.exe` |
| macOS (Apple 실리콘) | `BangSSong.dmg` |

- 코드 서명이 없어서 Windows에서 처음 실행할 때 "Windows의 PC 보호" 창이 뜰 수 있습니다. **[추가 정보] → [실행]**을 누르세요.
- Apple 공증을 받지 않아 macOS에서 처음 실행하면 "BangSSong을(를) 열 수 없음" 창이 뜹니다. **[완료]**를 누른 뒤(휴지통으로 이동하지 마세요) **시스템 설정 → 개인정보 보호 및 보안** 아래쪽의 **[그래도 열기]**를 누르고 암호를 입력하세요. 한 번만 하면 됩니다. Intel 맥은 지원하지 않습니다.

## 주요 기능

- 작은 세로형 화면: 앨범아트·곡 정보·조작부 + 재생 목록 / 라이브러리 / 저장 목록 / 가사 / 이퀄라이저 탭
- 미니 플레이어 (항상 위)
- 라이브러리: 음악 폴더를 등록하면 아티스트·앨범·장르별 정리와 검색
- 재생 목록 저장·불러오기, M3U 읽기·쓰기
- 가사: 같은 이름의 .lrc 파일이나 태그의 가사, 시간 정보가 있으면 따라가며 표시
- 10밴드 이퀄라이저(프리셋·프리앰프), ReplayGain 음량 맞춤
- 재생 속도(0.5~2배)와 음높이(±12반음) 조절
- 곡 사이를 끊김 없이 잇기, 또는 1~10초 크로스페이드
- MIDI·노래방(KAR) 파일을 내장 신시사이저로 재생, 노래방 가사 표시
- 변환해서 내보내기: MP3·M4A·Opus·FLAC·WAV (이퀄라이저·속도·음높이 적용 선택)
- 섞기·반복, 끌어 놓기, 미디어 키, 파일 연결 설정
- 다시 실행하면 마지막 재생 목록과 위치를 이어서

## 지원 형식

- 오디오: MP3, FLAC, WAV, M4A, AAC, MP4, OGG, OGA, OPUS, WEBM
- MIDI: MID, MIDI, KAR, RMI
- 재생 목록·가사: M3U, M3U8, LRC
- WMA, APE, ALAC, DSD는 재생하지 않습니다.

## 단축키 (맥은 Ctrl 대신 ⌘)

| 키 | 동작 | 키 | 동작 |
|---|---|---|---|
| `Space` | 재생 / 일시정지 | `Ctrl`+`←` `→` | 이전 / 다음 곡 |
| `←` `→` | 5초 이동 (`Shift` 30초) | `↑` `↓` | 음량 |
| `[` `]` | 재생 속도 | `-` `=` | 음높이 반음씩 |
| `0` | 속도·음높이 원래대로 | `M` | 음소거 |
| `S` | 섞기 | `R` | 반복 (끔 → 전체 → 한 곡) |
| `1` ~ `5` | 탭 전환 | `Ctrl`+`F` | 라이브러리 검색 |
| `Ctrl`+`O` | 파일 열기 | `Ctrl`+`Shift`+`O` | 폴더 열기 |
| `Ctrl`+`Shift`+`M` | 미니 플레이어 | `Ctrl`+`,` | 설정 |

## 라이선스

BangSSong은 개인·가정·기업·학교 등 어디서든 무료로 사용할 수 있습니다.
원본 그대로 무료 재배포는 가능하지만 판매나 변조 배포는 할 수 없습니다. 전문은 [LICENSE.txt](LICENSE.txt)를 보세요.

### 포함된 오픈소스

- **Electron** — MIT License (https://github.com/electron/electron)
- **Chromium** — BSD 계열 라이선스, **FFmpeg** — Electron에 포함된 LGPL 빌드 (설치 폴더의 LICENSES.chromium.html)
- **music-metadata** — MIT License (https://github.com/borewit/music-metadata)
- **spessasynth_lib · spessasynth_core** (MIDI 신시사이저) — Apache License 2.0 (https://github.com/spessasus/spessasynth_lib)
- **fflate** — MIT License, **stb-vorbis** — Apache License 2.0
- **GeneralUser GS v2.0.3** 사운드폰트 — S. Christian Collins (https://www.schristiancollins.com/generaluser)
- **wasm-media-encoders** — MIT License (https://github.com/arseneyr/wasm-media-encoders)
- **LAME 3.100** MP3 인코더 — GNU LGPL 2 ([LGPL-2.0.txt](LGPL-2.0.txt))
  - 소스 코드: https://lame.sourceforge.io
  - 설치 폴더의 `resources/lame/lame-mp3.wasm`을 직접 빌드한 LAME으로 바꿔 쓸 수 있습니다.
- **mp4-muxer** — MIT License (https://github.com/Vanilagy/mp4-muxer)
