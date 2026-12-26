# 잔심 R40 v171의 구성요소와 출처

[본앱 소스 ZIP](https://github.com/rmdkdkr-png/zanshim-releases/releases/download/r40-v171/zanshim-r40-v171-player-source.zip)에 v171을 빌드할 때 사용한 소스와 자료를 담았습니다. 압축을 풀면 최상위 폴더의 `README.md`에 빌드 방법이, `source/LICENSES/`에 구성요소별 라이선스와 고지가 있습니다. 소스 파일 안의 개별 고지도 함께 확인하세요.

## 화면 필터와 제작자

잔심의 **설정 → 화면 → 도트 표현**에서 두 가지 확대 방식을 고를 수 있습니다. 원작자들이 공개한 방식을 잔심의 OpenGL ES 화면 처리에 맞춰 구현했습니다.

| 메뉴 표시 | 사용한 방식과 원작자 | 화면에서 보이는 차이 |
| --- | --- | --- |
| **픽셀(또렷)** | **zadpos**의 [Sharp-Shimmerless](https://github.com/Woohyun-Kang/Sharp-Shimmerless-Shader) · [원본 셰이더와 저자 표기](https://github.com/Woohyun-Kang/Sharp-Shimmerless-Shader/blob/main/shaders_slang/shaders/sharp-shimmerless.slang) | 픽셀의 네모난 모양을 살리고 경계에 걸친 면적만큼 색을 섞어 움직일 때 일렁임을 줄입니다. |
| **부드럽게** · 기본값 | **Andrea Mazzoleni**의 [Scale2x](https://www.scale2x.it/authors) · **Eric Johnston**의 [EPX](https://www.scale2x.it/scale2xandepx) | 이웃 픽셀의 색을 비교해 계단 모양의 모서리를 부드럽게 만듭니다. |

잔심 쪽 구현은 소스 ZIP의 `source/frontend/src/display_shaders.h`에 있습니다. Sharp-Shimmerless의 원본 소스에는 저자가 `zadpos`, 라이선스가 `Public domain`으로 표기돼 있습니다. LCD 라인, 빛 번짐, 가장자리 어둡게는 확대 방식과 별도로 조절하는 효과입니다.

같은 파일에 **Hyllian**의 xBR-lv2, **Lior Halphon**의 OmniScale과 **hunterk**의 RetroArch GLSL 이식 코드도 들어 있습니다. 두 필터는 v171 설정에서 선택할 수 없습니다. 각각의 고지는 `Hyllian-MIT.txt`와 `Lior-Halphon-MIT.txt`에 있습니다.

## 게임 실행과 음향

아래 파일명은 소스 ZIP의 `source/LICENSES/` 기준입니다. 각 소스에 있는 저작권 표시와 기여자 명단도 함께 보존했습니다.

| 구성요소 | 제작자와 기여자 | 고지 및 관련 파일 |
| --- | --- | --- |
| [Beetle NeoPop](https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_ngp_libretro.info) · NeoPop과 Mednafen 기반 게임 코어 | **neopop_uk**, **Mednafen Team**, **libretro** 기여자 | `Beetle-NeoPop-GPL-2.0.txt`와 수정 소스 `source/core/ss2-core/` |
| Fuse Z80 에뮬레이션 | **Philip Kendall**, **Witold Filipczyk** | 코어의 `mednafen/hw_cpu/z80-fuse/` |
| libretro API와 libretro-common | **The RetroArch Team**과 기여자 | `source/payload/assets/licenses/libretro-api.txt`와 코어의 `libretro-common/` 파일별 고지 |
| Blip_Buffer, T6W28, Stereo_Buffer | **Shay Green** | `LGPL-2.1.txt`, `Beetle-NeoPop-GPL-2.0.txt`와 각 소스의 고지 |
| stb_vorbis | **Sean Barrett**과 아래 기여자 | `stb_vorbis.txt`와 코어의 `stb_vorbis.c` |
| 잔심의 BgmBoard 재생 코드 | **NGP SS2 Plus contributors** | `source/java/src/com/dudu/pocketcore/chip/BgmBoard.java` |

<details>
<summary>stb_vorbis 1.22의 기능 개발, 수정 및 후원</summary>

샘플 단위 탐색 기능에 Dougall Johnson이 기여했습니다. 원본 소스는 오류와 경고 수정에 참여한 다음 분들도 밝히고 있습니다.

Terje Mathisen, Niklas Frykholm, Andy Hill, Casey Muratori, John Bolton, Gargaj, Laurent Gomila, Marc LeBlanc, Ronny Chevalier, Bernhard Wodo, Evan Balster, alxprd, Tom Beaumont, Ingo Leitgeb, Nicolas Guillemot, Phillip Bennefall, Rohit, Thiago Goulart, manxorist, Saga Musix, infatum, Timur Gagiev, Maxwell Koo, Peter Waller, audinowho, Dougall Johnson, David Reid, Clownacy, Pedro J. Estebanez, Remi Verschelde, AnthoFoxo, morlat, Gabriel Ravier.

초기 개발은 RAD Game Tools가, 탐색 기능은 Phillip Bennefall, Marc Andersen, Aaron Baker, Elias Software, Aras Pranckevicius, Sean Barrett이 후원했습니다.

</details>

## 글꼴과 함께 제공하는 자료

- **갈무리**는 **Lee Minseo**의 글꼴입니다. **고운바탕**은 [The Gowun Batang Project Authors](https://github.com/yangheeryu/Gowun-Batang)의 글꼴입니다. 잔심은 두 글꼴의 일부 글자를 추려 사용합니다. `Galmuri-OFL.md`, `GowunBatang-OFL.txt`와 `source/payload/assets/fonts/README.txt`에 라이선스와 가공 내역을 담았습니다.
- **S. Smith**, **David Haywood**, **Fabio Priuli**의 [MAME 변환 코드와 표](https://github.com/mamedev/mame/blob/cd7817b220fdcc67da96dd51710123212174fb81/src/devices/bus/neogeo/prot_cmc.cpp)에 관한 고지는 `SS5-AUDIO-LICENSE.txt`와 `SS5-CMC-BSD.txt`에 보존했습니다. v171은 아케이드판 게임 파일을 요구하지 않습니다.
- libretro-common 호환 헤더 중 `compat/ifaddrs.h`에는 **Berkeley Software Design, Inc.**, `compat/msvc/stdint.h`에는 **Alexander Chemeris**의 고지가 있습니다.
- 이전 구성과 빌드 도구에 관한 **DOSBox Pure** 및 **Android NDK** 고지는 `DOSBox-Pure-GPL.txt`와 `NDK-r27c-NOTICES.txt`에 있습니다.

## 게임 화면과 음성

게임 롬은 배포 파일에 포함되지 않습니다. 사용자가 보유한 네오지오 포켓 컬러판 《사무라이 쇼다운! 2》 세계판 원본을 등록해야 플레이할 수 있습니다.

[한글패치팀](https://github.com/rmdkdkr-png/KrPatch)이 한글 타이틀 로고를 제작했습니다. 앱에는 모드별 조작과 진행을 설명하는 플레이·시연 화면 25장이 들어 있습니다. 원작 게임의 저작권은 SNK에 있습니다.

한글패치는 프로젝트에서 제작한 [KrPatch](https://github.com/rmdkdkr-png/KrPatch)의 IPS v1.01입니다. 모션팩은 동작 사이의 이동량과 자세 선택 정보를 담고 있습니다. 앱에서 사용자가 등록한 원본을 읽어 적용합니다. 추가 무대, 배경음 악보와 효과음도 포함합니다.

## 한국어 음성과 효과음 · elevenlabs.io

쿠로코의 한국어 호명과 심판 음성 일부, 베기 효과음은 [ElevenLabs](https://elevenlabs.io/)로 제작했습니다. `KUROKO-VOICE.txt`는 아수라·유가·모로즈미 타이잔·시키의 한국어 호명 네 건에 대한 고지입니다.

잔심은 비영리 팬 프로젝트입니다. SNK의 공식 제품 또는 제휴 제품이 아닙니다. 원작과 상표의 권리는 각 권리자에게 있습니다. 관련 문의는 이 저장소의 [이슈](https://github.com/rmdkdkr-png/zanshim-releases/issues)로 보내 주세요. 원본 게임 파일은 첨부하지 마세요.
