# NUMBER1SHOT 효과음 라이브러리 v1 (2026-11-14)

## core/ — 확정 기본 세트 (2026-11-14 사용자 선정)
타구음은 golf/ 7개 전부 사용.

| 파일 | 용도 | 원본 | 길이(초) |
|---|---|---|---|
| core/transition.wav | 전환(장면·챕터) | ui/whoosh_5.wav | 0.13 |
| core/card_in.wav | 카드 진입 | ui/swipe_3.wav | 0.6 |
| core/card_place.wav | 카드 놓기 | ui/swipe_6.wav | 0.25 |
| core/pop.wav | 숫자·라벨 등장 | ui/pop_2.wav | 0.1 |
| core/pop_light.wav | 가벼운 강조 | ui/pop_6.wav | 0.21 |
| core/click.wav | 체크·선택 | ui/click_2.wav | 0.01 |
| core/toggle.wav | 켜기·끄기 | ui/click_5.wav | 0.12 |
| core/tick.wav | 카운트업(반복) | ui/tick_2.wav | 0.02 |
| core/roll.wav | 숫자 굴러가기 | ui/tick_5.wav | 1.0 |
| core/good.wav | 정답·좋은 소식 | ui/ding_3.wav | 0.32 |
| core/wrong.wav | 오답·흔한 실수 | ui/buzzer_4.wav | 0.1 |
| core/question.wav | 질문 던질 때 | ui/question_2.wav | 0.33 |
| core/impact_soft.wav | 강조(무겁게) | ui/impact_5.wav | 0.47 |
| core/impact.wav | 큰 숫자·반전 | ui/impact_2.wav | 0.35 |
| core/gavel.wav | 규칙·판정 | ui/gavel_1.wav | 0.22 |
| core/graph_up.wav | 그래프 상승 | ui/graphup_3.wav | 0.21 |
| core/graph_down.wav | 그래프 하락 | ui/graphdown_3.wav | 0.21 |

## core/ 추가 11개 (2026-11-24, 사용자 "다 넣어놓고 적절히 사용")
| 파일 | 용도 | 길이(초) | 원본·라이선스 |
|---|---|---|---|
| core/whoosh_air_1.wav | 긴 전환(챕터·큰 장면) | 0.81 | opengameart.org/content/air-whoosh (pyranostudios, CC0) 1번째 구간 |
| core/whoosh_air_2.wav | 긴 전환(변형) | 1.03 | 같은 파일 2번째 구간 |
| core/whoosh_wind.wav | 바람형 전환·필드 장면 진입 | 1.3 | opengameart.org/content/wind-whoosh-loop (SketchMan3, CC0) 1.0~2.3초 + 음량 곡선 |
| core/riser_1s.wav | 공개 직전 긴장(끝이 공개 시점) | 1.0 | 코드 합성(자체 제작, 소음 대역 상승 + 사인 110→880Hz) |
| core/riser_2s.wav | 긴 긴장(순위 1위·반전 직전) | 2.0 | 코드 합성(자체 제작) |
| core/riser_reverse.wav | 짧은 빨아들임(컷 직전) | 0.46 | ui/impact_5.wav 역재생 (Kenney CC0) |
| core/shutter.wav | 카메라 셔터·캡처·사진 등장 | 0.87 | opengameart.org/content/camera (themightyglider, CC0) |
| core/typing.wav | 타이핑(글자가 찍히는 자막) | 1.6 | opengameart.org/content/keyboard-soundpack-1-typing-and-single-keystrokes (unicaegames, CC0) human_vel-010 앞 1.6초 |
| core/typing_fast.wav | 빠른 타이핑(HUD·검색) | 1.5 | 같은 팩 generated-005_fast 앞 1.5초 |
| core/key.wav | 키 한 번(글자 하나·입력 확정) | 0.19 | 같은 팩 keypress-001 |
| core/glitch.wav | 에러·HUD 오류·화면 깨짐 | 0.52 | Kenney Interface Sounds glitch_001~004 이어붙임 (CC0) |

- 44.1kHz 스테레오 16bit, 피크 약 -3dBFS. 라이저 3종은 **파일 끝 = 공개 시점**이 되게 배치(끝에서 길이만큼 앞당김).
- 시작 배수(추정, 첫 적용작에서 청취 후 확정): whoosh_air·wind 0.30 / riser 0.26 / riser_reverse 0.30 / shutter 0.34 / typing·typing_fast 0.20 / key 0.24 / glitch 0.26
- 쓰지 않는 것: myinstants.com 파일(라이선스 표시 없음, 게임·밈 원저작물 발췌) — 2026-11-24 결정

## golf/ — 타구음 7개 (사용자 제공)
| 파일 | 길이(초) | 타격 시점(ms) |
|---|---|---|
| DRIVER_01.wav | 1.13 | 265 |
| IRON_01.wav | 0.83 | 151 |
| IRON_02.wav | 0.90 | 191 |
| IRON_03.wav | 0.95 | 195 |
| WEDGE_58_01.wav | 0.92 | 187 |
| WEDGE_58_02.wav | 0.93 | 193 |
| WOOD_01.wav | 1.12 | 212 |

타격 시점 = 파일 시작부터 가장 센 지점까지. 영상의 임팩트 프레임에서 이 값만큼 앞당겨 배치.

## ui/ — 편집용 53개 (Kenney, CC0)
| 파일 | 용도 | 길이(초) | 원본 |
|---|---|---|---|
| whoosh_1.wav | 장면·챕터 전환 | 0.11 | kenney-foley-sounds/woosh1.ogg |
| whoosh_2.wav | 장면·챕터 전환 | 0.13 | kenney-foley-sounds/woosh2.ogg |
| whoosh_3.wav | 장면·챕터 전환 | 0.2 | kenney-foley-sounds/woosh3.ogg |
| whoosh_4.wav | 장면·챕터 전환 | 0.14 | kenney-foley-sounds/woosh4.ogg |
| whoosh_5.wav | 장면·챕터 전환 | 0.13 | kenney-foley-sounds/woosh5.ogg |
| swipe_1.wav | 카드·자막 박스 진입 | 0.15 | kenney-casino-audio/card-slide-1.ogg |
| swipe_2.wav | 카드·자막 박스 진입 | 0.57 | kenney-casino-audio/card-slide-2.ogg |
| swipe_3.wav | 카드·자막 박스 진입 | 0.6 | kenney-casino-audio/card-slide-3.ogg |
| swipe_4.wav | 카드·자막 박스 진입 | 0.46 | kenney-casino-audio/card-slide-4.ogg |
| swipe_5.wav | 카드가 자리 잡을 때 | 0.21 | kenney-casino-audio/card-place-1.ogg |
| swipe_6.wav | 카드가 자리 잡을 때 | 0.25 | kenney-casino-audio/card-place-2.ogg |
| pop_1.wav | 숫자·라벨 등장 | 0.07 | kenney-interface-sounds/drop_001.ogg |
| pop_2.wav | 숫자·라벨 등장 | 0.1 | kenney-interface-sounds/drop_002.ogg |
| pop_3.wav | 숫자·라벨 등장 | 0.1 | kenney-interface-sounds/drop_003.ogg |
| pop_4.wav | 숫자·라벨 등장 | 0.09 | kenney-interface-sounds/pluck_001.ogg |
| pop_5.wav | 숫자·라벨 등장 | 0.11 | kenney-interface-sounds/pluck_002.ogg |
| pop_6.wav | 가벼운 강조 | 0.21 | kenney-interface-sounds/glass_001.ogg |
| pop_7.wav | 가벼운 강조 | 0.11 | kenney-interface-sounds/glass_002.ogg |
| click_1.wav | 체크·선택 | 0.04 | kenney-interface-sounds/click_001.ogg |
| click_2.wav | 체크·선택 | 0.01 | kenney-interface-sounds/click_002.ogg |
| click_3.wav | 체크·선택 | 0.04 | kenney-interface-sounds/select_001.ogg |
| click_4.wav | 체크·선택 | 0.04 | kenney-interface-sounds/select_002.ogg |
| click_5.wav | 켜기·끄기 | 0.12 | kenney-interface-sounds/toggle_001.ogg |
| tick_1.wav | 카운트업(반복해서 사용) | 0.03 | kenney-interface-sounds/tick_001.ogg |
| tick_2.wav | 카운트업(반복해서 사용) | 0.02 | kenney-interface-sounds/tick_002.ogg |
| tick_3.wav | 카운트업(반복해서 사용) | 0.06 | kenney-interface-sounds/tick_004.ogg |
| tick_4.wav | 숫자 굴러가기 | 0.98 | kenney-interface-sounds/scroll_001.ogg |
| tick_5.wav | 숫자 굴러가기 | 1.0 | kenney-interface-sounds/scroll_002.ogg |
| ding_1.wav | 정답·좋은 소식 | 0.29 | kenney-interface-sounds/confirmation_001.ogg |
| ding_2.wav | 정답·좋은 소식 | 0.53 | kenney-interface-sounds/confirmation_002.ogg |
| ding_3.wav | 정답·좋은 소식 | 0.32 | kenney-interface-sounds/confirmation_003.ogg |
| ding_4.wav | 정답·좋은 소식 | 0.49 | kenney-interface-sounds/confirmation_004.ogg |
| ding_5.wav | 차분한 알림 | 0.12 | kenney-interface-sounds/bong_001.ogg |
| buzzer_1.wav | 오답·흔한 실수 | 0.16 | kenney-interface-sounds/error_001.ogg |
| buzzer_2.wav | 오답·흔한 실수 | 0.17 | kenney-interface-sounds/error_002.ogg |
| buzzer_3.wav | 오답·흔한 실수 | 0.32 | kenney-interface-sounds/error_003.ogg |
| buzzer_4.wav | 오답·흔한 실수 | 0.1 | kenney-interface-sounds/error_004.ogg |
| question_1.wav | 질문 던질 때 | 0.49 | kenney-interface-sounds/question_001.ogg |
| question_2.wav | 질문 던질 때 | 0.33 | kenney-interface-sounds/question_002.ogg |
| impact_1.wav | 큰 숫자·반전 | 0.4 | kenney-impact-sounds/impactPunch_heavy_000.ogg |
| impact_2.wav | 큰 숫자·반전 | 0.35 | kenney-impact-sounds/impactPunch_heavy_001.ogg |
| impact_3.wav | 큰 숫자·반전 | 0.3 | kenney-impact-sounds/impactPunch_heavy_002.ogg |
| impact_4.wav | 강조(무겁게) | 0.42 | kenney-impact-sounds/impactSoft_heavy_000.ogg |
| impact_5.wav | 강조(무겁게) | 0.47 | kenney-impact-sounds/impactSoft_heavy_001.ogg |
| gavel_1.wav | 규칙·판정(의사봉 대용) | 0.22 | kenney-impact-sounds/impactWood_heavy_000.ogg |
| gavel_2.wav | 규칙·판정(의사봉 대용) | 0.22 | kenney-impact-sounds/impactWood_heavy_001.ogg |
| gavel_3.wav | 규칙·판정(의사봉 대용) | 0.31 | kenney-impact-sounds/impactWood_heavy_002.ogg |
| graphup_1.wav | 그래프 상승·확대 | 0.26 | kenney-interface-sounds/maximize_001.ogg |
| graphup_2.wav | 그래프 상승·확대 | 0.26 | kenney-interface-sounds/maximize_002.ogg |
| graphup_3.wav | 그래프 상승·확대 | 0.21 | kenney-interface-sounds/maximize_003.ogg |
| graphdown_1.wav | 그래프 하락·축소 | 0.26 | kenney-interface-sounds/minimize_001.ogg |
| graphdown_2.wav | 그래프 하락·축소 | 0.26 | kenney-interface-sounds/minimize_002.ogg |
| graphdown_3.wav | 그래프 하락·축소 | 0.21 | kenney-interface-sounds/minimize_003.ogg |

Kenney 원본: series-ai/jam-ready-assets (CC0, 출처 표기 불필요). 48kHz, 앞 무음 제거, 피크 -1dBFS.
