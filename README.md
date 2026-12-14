# 석션 파이프 단독 최적화

압축을 푼 pipe_optimizer 폴더에서 명령을 실행합니다. 원본 프로젝트, 학습 모델, 학습용 JSON, 네트워크 서비스가 필요하지 않습니다. Python 3.12에서 확인했습니다.

## 실행

기본 환경은 Python과 NumPy, SciPy입니다. 필요한 경우 python -m pip install -r requirements.txt 로 설치합니다. GPU 사용 시 NVIDIA 드라이버와 CUDA 지원 PyTorch가 추가로 필요합니다. 테스트 환경은 RTX 3070 및 PyTorch 2.12.1+cu126입니다. CPU 모드는 torch를 불러오지 않습니다.

~~~powershell
python -m pipeopt --maps fbm100_008 --targets 2250 3500 --device cpu
python -m pipeopt --maps fbm100_001 fbm100_008 --targets 2275 3500 --device cuda --batch 4096 --out output/gpu
python -m pipeopt --fresh --maps fbm100_008 --targets 2200 --out output/fresh
python -m unittest discover
python benchmark.py
~~~

--maps를 생략하면 100개 맵을 처리합니다. --targets 기본값은 2500mm, --batch 기본값은 512, --starts 기본값은 목표별 근접 경로 2개입니다. --device auto는 CUDA 감지 시 GPU를 사용합니다. --device cuda는 CUDA가 없으면 오류로 알립니다. benchmark.py는 CUDA 환경 전용입니다. --out은 실행별로 구분하세요.

## 계산 방법

1. data/maps.json은 포트, 방향과 맵 파일 목록입니다. data/maps의 NPZ는 5mm 격자, 200×200, Y축 위쪽입니다. data/routes.json과 candidates는 이전 구역 탐색과 단축 결과입니다. 일치하는 맵과 포트만 캐시를 사용합니다. --fresh는 기존 경로를 읽지 않고 직교 격자에서 직접 초기 후보를 만듭니다. 새 맵은 동일 형식으로 목록에 등록합니다.
2. pipeopt/batch.py가 반대 방향 직선 두 개 또는 세 직선의 변위를 조합해 끝점과 방향을 고정한 채 여러 구간을 분산 조절합니다. GPU 또는 NumPy에서 원래 경로의 4mm 샘플과 직선별 누적 이동을 합산해 후보별 장애물·벽 여유 부족량을 계산합니다. 상위 후보를 남기므로 전역 최적 보장은 없습니다.
3. CPU가 최종 경로를 1mm 간격으로 다시 평가합니다. 단일 R30~60, 5도 단위, 직선 20mm 이상, 반원 내부 예외, 비인접 중심선 간격 2R, 목표 100~105%를 검사합니다. GPU는 후보 선별만 담당합니다. 최종 1mm 검증은 연속 CAD 공차 인증을 대체하지 않습니다.
4. 정확한 기존 Windows 탐색 흐름은 python -m pipeopt.design --rebuild --maps fbm100_008 --targets 2250 --out output/full 로 별도 실행합니다. 이 선택 모드는 .NET Framework 4.8 csc.exe와 C# 소스를 사용합니다. Python 전용 모드는 굽힘 순서를 고정해 조정하므로 구역 확장, 원호 구조 변경, 반복 재탐색을 수행하는 기존 모드와 성공률이 다를 수 있습니다.

## 결과 확인

- design.html에서 균형, 최장, 최단, 저항, 트랩 후보를 전환합니다. examples는 RTX 3070으로 생성한 두 맵의 결과입니다.
- plan.csv는 목표별 추천 R, targets.csv는 R별 판정, limits.csv는 확보 최단 및 최장, routes.json은 경로와 세부 지표입니다. timing.json은 내부 실행 시간입니다.
- lower_mm은 맵과 포트가 일치하면 기존 장애물 기반 하한을 사용하고 신규 맵은 양끝 직선과 직선거리 기반 하한을 사용합니다. 최장 및 최단은 발견한 유효 후보 기준입니다.
- ratio는 마찰과 굽힘 손실의 합을 목표 길이 직관 마찰손실로 나눈 값입니다. increase_pct는 증가율입니다. 기본 물 1.5 L/min, 내경 5.35mm이며 --fluid data/model.json으로 바꿀 수 있습니다. 트랩 깊이는 저점 양옆 봉우리 중 낮은 쪽까지의 높이입니다. 냉매 및 오일 회수 실증 모델은 포함되지 않습니다.

## 성능

RTX 3070에서 두 맵 001, 008과 목표 2275, 3500mm, batch 4096으로 105887개를 선별했습니다. 내부 전체 시간은 CPU 12.33초, CUDA 6.62초였습니다. 동일 입력의 routes.json SHA-256이 일치했습니다. 이 시간에는 검증과 보고서 생성이 포함되고 Python 인터프리터 실행 전 대기시간은 포함되지 않습니다. 작은 배치에서는 CUDA 초기화 때문에 CPU가 빠를 수 있습니다. benchmark.json은 008번 R30의 준비된 2636개 샘플을 사용하며 워밍업 후 3회 중앙값입니다. 이 측정은 후보 생성과 최종 검증을 제외한 선별 연산에 한정됩니다.
