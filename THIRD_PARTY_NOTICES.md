# 잔심 R40 v171의 구성요소와 출처

[본앱 소스 ZIP](https://github.com/rmdkdkr-png/zanshim-releases/releases/download/r40-v171/zanshim-r40-v171-player-source.zip)에 v171을 빌드할 때 사용한 소스와 자료를 담았습니다. 압축을 풀면 최상위 폴더의 `README.md`에 빌드 방법이, `source/LICENSES/`에 아래 라이선스 전문과 고지가 있습니다. 소스 파일 안의 개별 고지도 함께 확인하세요.

| 구성요소 | 소스 ZIP의 `source/LICENSES/` 안에서 확인할 파일 |
| --- | --- |
| Beetle NeoPop·Mednafen 기반 게임 코어 | `Beetle-NeoPop-GPL-2.0.txt` |
| Blip_Buffer, T6W28, Stereo_Buffer | `LGPL-2.1.txt`, `Beetle-NeoPop-GPL-2.0.txt` 및 각 소스의 고지 |
| Hyllian과 Lior Halphon의 화면 필터 | `Hyllian-MIT.txt`, `Lior-Halphon-MIT.txt` |
| Sean Barrett의 Vorbis 디코더 | `stb_vorbis.txt` |
| 갈무리·고운바탕 글꼴 | `Galmuri-OFL.md`, `GowunBatang-OFL.txt` |
| 음원·그래픽 변환 코드 | `SS5-AUDIO-LICENSE.txt`, `SS5-CMC-BSD.txt` |
| DOSBox Pure 및 Android NDK | `DOSBox-Pure-GPL.txt`, `NDK-r27c-NOTICES.txt` |
| 쿠로코의 한국어 호명 | `KUROKO-VOICE.txt` |

수정한 게임 코어는 `source/core/`에 있습니다. libretro-common은 소스별 고지를 따르며, libretro API 고지는 `source/payload/assets/licenses/libretro-api.txt`에 있습니다.

## 게임 화면과 음성

게임 롬은 배포 파일에 포함되지 않습니다. 사용자가 보유한 네오지오 포켓 컬러판 《사무라이 쇼다운! 2》 세계판 원본을 등록해야 플레이할 수 있습니다.

[한글패치팀](https://github.com/rmdkdkr-png/KrPatch)이 한글 타이틀 로고를 제작했습니다. 앱에는 모드별 조작과 진행을 설명하는 플레이·시연 화면 25장이 들어 있습니다. 원작 게임의 저작권은 SNK에 있습니다.

한글패치는 프로젝트에서 제작한 [KrPatch](https://github.com/rmdkdkr-png/KrPatch)의 IPS v1.01입니다. 모션팩은 동작 사이의 이동량과 자세 선택 정보를 담고 있습니다. 앱에서 사용자가 등록한 원본을 읽어 적용합니다. 추가 무대, 배경음 악보와 효과음도 포함합니다.

## 한국어 음성과 효과음 · elevenlabs.io

쿠로코의 한국어 호명과 심판 음성 일부, 베기 효과음은 [ElevenLabs](https://elevenlabs.io/)로 제작했습니다. `KUROKO-VOICE.txt`는 아수라·유가·모로즈미 타이잔·시키의 한국어 호명 네 건에 대한 고지입니다.

잔심은 비영리 팬 프로젝트입니다. SNK의 공식 제품 또는 제휴 제품이 아닙니다. 원작과 상표의 권리는 각 권리자에게 있습니다. 관련 문의는 이 저장소의 [이슈](https://github.com/rmdkdkr-png/zanshim-releases/issues)로 보내 주세요. 원본 게임 파일은 첨부하지 마세요.
