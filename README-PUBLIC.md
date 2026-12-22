# LUNA PEDAL 1.1 — 공개 배포판 (Windows x64)

압축을 개인용 버전과 다른 폴더에 풀고 `LUNA PEDAL.exe`를 실행하세요. 동봉한 settings.json은 공개 배포용 기본 배치입니다. 개인 장치명과 모델 경로는 포함하지 않습니다.

- `assets/`: 선택 사항입니다. 자신이 사용할 권한이 있는 이미지를 넣고 앱에서 불러올 수 있습니다. 페달 전면 이미지는 동봉하지 않습니다. 기존 About 이미지(`assets/about.png`)만 포함합니다.
- `NAM/`: 직접 준비한 `.nam` 모델을 넣고 NAM AMP 슬롯에서 불러오세요. NAM 모델과 Cab IR은 동봉하지 않습니다.
- 기본 패널 이름과 비주얼은 LUNA PEDAL 공개판용입니다. 타사 제품의 공식 소프트웨어가 아닙니다.
- `ThirdPartyNotices/` 또는 소스의 `deps/`: 동봉한 서드파티 고지입니다. 이 패키징 작업은 공개 배포 권리나 상표 사용 가능 여부에 대한 법적 확인을 대체하지 않습니다.
- 소스 빌드: CMake 3.24 이상 및 C++20 Windows 도구 체인에서 `cmake -S . -B build` 후 `cmake --build build --config Release --target GTFX`.
