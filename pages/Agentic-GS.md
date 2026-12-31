# Agentic GS · 가우시안 스플래팅

[HTML 교재](Agentic-GS.html) · [연구 서재](../index.html)

<div id="rl-overview">

<div class="rl-kicker">

RESEARCH NOTES · 공간인지·3D · ALPAMAYO-STYLE

</div>

# Agentic GS · 가우시안 스플래팅

2026-12-31 · 그림 중심 읽기 / 수식과 의사코드 / 상세 모드

<div class="rl-question">

핵심 질문 · 3D 가우시안이 화면의 픽셀 기여도로 변환될 때 어떤 계산과 오차가 생기는가?

</div>

## 01 · 원전부터 확인하기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

OFFICIAL SOURCE

</div>

**Agentic GS · RSI-3D 공식 연구 프로젝트**

공식 프로젝트 자료

<a href="https://github.com/RSI-3D/RSI-3D/tree/main/open-research/agentic-gs" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#ch2)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**3D Gaussian Splatting for Real-Time Radiance Field Rendering**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2308.04079#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#ch3)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**FastGS**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2511.04283#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#ch4)

</div>

</div>

</div>

## 02 · 전체 구조와 입출력

원문 그림은 위 원전 링크에서 확인. 아래 흐름은 설명용 자체 구성도이며 원문 도판의 복제가 아니다.

<div class="rl-flow" aria-label="설명용 데이터 흐름">

<div>

**다중 시점 RGB**<span class="small">보정된 카메라</span>

</div>

<div>

**3D Gaussian**<span class="small">μ,Σ,α,색</span>

</div>

<div>

**투영·합성**<span class="small">2D splat</span>

</div>

<div>

**최적화/압축**<span class="small">복원 손실·크기</span>

</div>

</div>

설명용 구조도. 실제 논문 파라미터·입력 조건·학습 방법은 각 원문과 본문을 참고한다.

## 03 · 기술 심화 \| 수식과 텐서 흐름

<div class="rl-equation" role="math">

Σ₂ᴅ ≈ J R Σ₃ᴅ Rᵀ Jᵀ; C = Σᵢ Tᵢ αᵢ cᵢ; Tᵢ=∏ⱼ\<ᵢ(1−αⱼ)

</div>

Σ₃ᴅ  
3×3 공분산, 3D 중심 μ 주변의 방향과 크기.

R,J  
카메라 회전과 국소 투영 Jacobian(2×3).

αᵢ  
가우시안 i의 특정 픽셀 불투명도, \[0,1\].

cᵢ,Tᵢ  
색과 앞쪽 가우시안들의 누적 투과율. 가시 순서에 따라 결과가 달라진다.

계산 예시 · 의사코드 자세히

앞 요소 색 1, α=0.6, 뒤 요소 색 0.2, α=0.5, 배경=0이면 C=0.6×1+(1−0.6)×0.5×0.2=0.64. 뒤로 전달되는 투과율은 0.4×0.5=0.2. 원문의 실제 장면을 재구성한 수치가 아닌 한 픽셀 toy example.

    C, T = 0.0, 1.0
    for g in front_to_back_gaussians:
        alpha = projected_opacity(g, pixel)
        C += T * alpha * color(g, view)
        T *= (1-alpha)
    C += T * background

입출력 및 계산 흐름을 설명하기 위한 의사코드이며 모델 전체의 실제 구현 또는 검증 결과가 아니다.

<div class="rl-caution">

**헷갈리기 쉬운 핵심**  
Fast 0.876초는 공통 GPU 입력 준비 이후의 측정 구간이며 촬영/SfM/입력 준비의 지연은 별도. PSNR 개선은 정량적인 3D 형상 정확도까지 보장하지 않는다.

</div>

관련 개념: [점군에서 행동으로](PointCloud.html) · [VLM 02 · 이미지 인코더와 공간 정보](VLM-02.html) · [GPTQ와 헤시안 행렬](GPTQ-Hessian.html)

[본문으로 이어서 읽기 ↓](#ch3)

</div>

<div class="rl-reading-divider">

DETAILED PAPER WALKTHROUGH · 원문 그림, 방법, 실험과 해석

</div>

<div class="shelf-bar">

[← 연구 서재](../index.html)공간인지·3D · 2026-12-31[연관 교재 ↓](#shelf-related-end)

</div>

<div id="start">

<div role="main">

<span class="small">**발표** 8개 장 · 약 41분</span>

# 장면 하나를 학습하는 데 *0.876초*가 걸린 조건

RSI-3D의 Agentic GS는 카메라 자세가 알려진 사진과 희소 점군을 입력으로 사용한다. Fast는 장면을 맞추는 시간에, Light는 저장 용량에 각각 제약을 둔다.

<div class="cards">

<div>

**준비한다**사진 · 카메라 자세 · 희소 3D 점군

</div>

<div>

**시간을 제한한다**Fast · 0.5초, 1초, 10초 설정

</div>

<div>

**용량을 제한한다**Light · 0.4~10 MB, 11개 목표

</div>

</div>

**읽는 방법**　상단의 ‘상세’를 켜면 수식, 구현 메모와 Python 의사코드가 표시된다. 각 장 번호 또는 실습 ID를 질문에 사용할 수 있다.

</div>

</div>

<span class="small">**01** 배경　*4분*</span>

## 사진에서 새 시점의 영상을 얻기까지

<div class="split">

<div class="panel">

</div>

여러 사진에서 동일한 점을 관찰한 결과로 카메라 자세와 희소 점군을 구한다. 이미 알려진 카메라로 장면을 렌더링하고 관측 사진과의 오차를 줄인다. 이후 새로운 위치의 카메라에 장면을 투영한다.

</div>

**평가 대상**  
관측하지 않은 시점에서 색과 질감이 잘 복원되어도 물체 표면의 좌표가 밀리미터 수준으로 정확하다고 결론내릴 수 없다. 표면 정합에는 독립된 기준 형상과의 거리 평가가 필요하다.

<div class="advanced">

공개 프로토콜은 보정된 COLMAP PINHOLE 또는 SIMPLE_PINHOLE 카메라를 사용한다. 파일명 순서로 0, 8, 16, …번째 사진을 렌더링 평가에 남긴다. 제공된 SfM 해는 전체 뷰로 계산되었을 수 있으므로 이미지 분리와 기하 추정의 독립성은 구별한다.

</div>

[↑ 처음](#start)[다음 장 →](#ch2)

<span class="small">**02** 한눈에　*4분*</span>

## Fast와 Light가 최적화하는 변수

<div class="rl-source-mini">

**원전 · Agentic GS · RSI-3D 공식 연구 프로젝트**  
<a href="https://github.com/RSI-3D/RSI-3D/tree/main/open-research/agentic-gs" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

<div class="flow">

**공통 데이터 · 카메라와 사진, 희소 점군**

<div class="three">

Fast 0.5 s  
평균 0.453초Fast 1 s  
평균 0.876초Fast 10 s  
평균 9.734초

</div>

**1초 설정 코드에서 압축 연구를 별도로 시작***↓***Light · 한 장면 적합 후 크기별 독립 파일 11개**

</div>

Fast의 세 설정은 각 시간 예산에 맞춰 최적화한 구현이다. Light는 1초 설정에서 출발했지만 11개 파일을 만드는 데 1초가 걸린다는 의미는 아니다.

### Agentic이라는 이름의 의미

연구용 에이전트가 이전 실험과 코드를 읽고 훈련 알고리즘을 수정했다. 사용자가 장면 하나를 복원할 때 언어 모델이 매 픽셀의 색을 답하는 구조로 해석하면 안 된다.

<div class="advanced">

동일한 출발 코드와 6시간 연구 예산으로 이력 제공 조건을 비교했다. 이력 없음 27.451 dB, 5개 모델의 선별된 76개 제출 기록 27.835 dB, 2,041개 전체 기록 27.429 dB였다. 조건별 연구 실행은 1회이므로 선별 이력의 일반적 우위를 입증하지는 못한다.

</div>

[↑ 처음](#start)[다음 장 →](#ch3)

<span class="small">**03** 가우시안　*7분*</span>

## 3차원 분포가 화면에 남기는 타원

<div class="rl-source-mini">

**원전 · 3D Gaussian Splatting for Real-Time Radiance Field Rendering**  
<a href="https://arxiv.org/pdf/2308.04079#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

**연결해서 읽기**<a href="PointCloud.html#pc-start" class="shelf-inline">점군에서 행동으로 ↗</a>

<div class="split">

<div class="panel">

<span class="small"></span>

</div>

<div>

청록색 가우시안이 주황색 가우시안 앞에 있다. 장축, 각도, 중앙 불투명도를 조절하면서 뒤쪽 색이 보이는 범위를 확인한다.

장축  
회전  
불투명도

</div>

</div>

화면에 투영된 두 개의 2D 가우시안을 합성한 교육용 예제다. 3DGS에서는 각 요소에 중심, 공간적 분산과 회전, 불투명도, 시선 방향에 따른 색 정보를 저장한다.

<div class="advanced">

카메라 회전 W, 투영 함수의 국소 Jacobian J에 대해 Σ₂ᴅ ≈ J W Σ₃ᴅ Wᵀ Jᵀ이다. 화면 중심으로부터 오프셋 d인 픽셀의 불투명도는 αᵢ = oᵢ exp(−½ dᵀΣ₂ᴅ⁻¹d)로 쓸 수 있다. 앞에서 뒤로 누적할 때 이전 층의 투과율을 곱한다.

</div>

    C, T = 0, 1
    for g in front_to_back:
        alpha = opacity(g) * gaussian_2d(g, pixel)
        C += T * alpha * color(g, view)
        T *= 1 - alpha
    C += T * background

[↑ 처음](#start)[다음 장 →](#ch4)

<span class="small">**04** Fast　*6분*</span>

## 제한된 시간 안에 어느 부분을 갱신하는가?

<div class="rl-source-mini">

**원전 · FastGS**  
<a href="https://arxiv.org/pdf/2511.04283#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

### 준비 단계와 반복 최적화

<div class="cards">

<div>

**초기화**점의 위치와 색, 이웃 거리 기반 스케일을 준비한다.

</div>

<div>

**형상 갱신**관측된 세부 구조와 계산량을 고려해 점 수와 학습 해상도를 조절한다.

</div>

<div>

**외관 보정**형상을 고정한 후 방향에 따른 색 계수를 보정하고 결과를 압축한다.

</div>

</div>

공식 1초 구현은 장면의 텍스처와 계산 부담에 맞춰 목표 가우시안 수를 조정한다. 조건에 따라 스테레오 점을 추가하고 시간 경과에 맞춰 거친 표현에서 세밀한 갱신으로 이동한다. 각 기법이 전체 가속에서 차지하는 비중은 개별 제거 실험 없이 확정할 수 없다.

**관찰**　공개 결과의 평균 가우시안 수는 FastGS Base가 약 35만 개, Fast 1초 설정이 약 93만 개다. 최종 점 개수가 작아져서 학습이 빨라졌다는 설명은 이 결과와 맞지 않는다.

<div class="advanced">

1초 구현의 train.py에는 fit_until=0.905가 지정되어 있다. 장면 규모에 따라 내부 한계를 보정한다. 이는 전체 구간의 관측 평균 0.876초와 다른 값이다. rsi_model.py의 fit은 training, finish_model, radiometry.solve, 양자화 및 부호화 순서로 연결된다.

</div>

    # 공개 구현의 처리 순서를 단순화한 의사코드
    engine = initialize(prepared_gpu_inputs)
    while fitting_budget_remains():
        update_gaussians(engine, elapsed_time)
    finish_geometry(engine)
    solve_directional_appearance(engine)
    return encode(quantize(engine))

[↑ 처음](#start)[다음 장 →](#ch5)

<span class="small">**05** 시간　*5분*</span>

## 130.5배라는 수치의 분모와 분자

**연결해서 읽기**<a href="KV-Cache.html#memory" class="shelf-inline">KV 캐시 특집 ↗</a>

같은 RTX 4090에서 공개된 FastGS Base 재현값은 평균 114.374초, Fast 1초 설정은 0.876초다. 두 평균의 비는 약 130.5다. 측정 시작점은 공통 입력이 GPU에 준비된 시각이다. 완료점은 결과를 호스트 프로세스 소유의 별도 GPU 메모리에 복사하고 동기화한 시각이다.

촬영·SfM·입력 준비를 합한 가상 시간　

<div id="times" class="out">

</div>

준비 시간을 60초로 두면 전체 시간의 비는 약 2.86배다. 슬라이더 값은 동일한 준비 비용을 가정한 시나리오이며 실측 준비 시간은 아니다.

<div class="eq">

전체 시간 비 = (공통 시간 + 114.374) / (공통 시간 + 0.876)

</div>

[↑ 처음](#start)[다음 장 →](#ch6)

<span class="small">**06** 평가　*6분*</span>

## 13개 장면 평균의 비교

공개 문서에 보고된 13개 장면 평균 세 설정을 비교한다. 장면별 수치는 [저자 원자료](https://github.com/RSI-3D/RSI-3D/blob/main/open-research/agentic-gs/reference/reconstruction.csv)에서 확인한다.

<div id="bench" class="out">

</div>

PSNR은 픽셀 오차, SSIM은 국소 구조의 유사도, LPIPS는 학습된 특징 공간의 지각 차이를 반영한다. 평균 PSNR은 10초 설정에서 높지만 LPIPS는 1초 설정이 더 낮다. 단일 지표로 모든 품질을 설명할 수 없다.

**실험 범위**　개발 과정에 사용된 13개 장면, 별도 평가 시점 378개, seed 0, 장면별 동일 가중치다. 완전히 새로운 작업장의 1초 성능을 보장하는 결과로 일반화할 수 없다.

<div class="advanced">

PSNR = 10 log₁₀(MAX²/MSE). 동일한 동적 범위와 동일 가중치를 가정하면 27.399 → 29.125 dB의 차이는 대응하는 MSE 기하평균의 비 10^(−1.726/10) ≈ 0.672다. 전체 픽셀을 합쳐 산출한 산술평균 오차와 구분한다.

</div>

[↑ 처음](#start)[다음 장 →](#ch7)

<span class="small">**07** Light　*5분*</span>

## 같은 장면을 11가지 용량으로 저장한다

Light는 큰 모델부터 가우시안을 단계적으로 제거하고 남은 요소를 다시 최적화한다. 기하와 외관의 정밀도를 조정한 후 각 목표 크기에 맞는 독립 파일을 부호화한다.

목표 크기 선택　

<div id="curve" class="out">

</div>

8 MB와 10 MB 설정에서 PSNR을 비교한다. 실제 평균 크기는 각각 7.814 MB와 9.546 MB다. 용량이 커질 때 모든 지표가 단조롭게 좋아지지는 않는다.

<div class="advanced">

1 MB = 1,000,000 bytes. 가로축은 실제 평균 파일 크기이며 공개 문서에서 2·8·10 MB 목표의 대표 세 값만 선택했다. 전체 11개 값은 원문 참고. Solo17은 별도 압축 연구의 선택 결과이며 하나의 파일 앞부분만 읽어 모든 품질을 복원하는 방식과 구분한다.

</div>

[↑ 처음](#start)[다음 장 →](#ch8)

<span class="small">**08** 정리　*4분*</span>

## 재현 실험을 설계할 때의 기준

촬영 직후 1초 안에 새 장면을 볼 수 있는가?

촬영, 포즈 추정, 로딩과 공통 초기화는 별도다. 전체 지연을 알고 싶다면 촬영 완료부터 첫 렌더링까지 따로 측정한다.

3D 형상 검증에는 무엇이 더 필요한가?

LiDAR 기준 좌표계로 정합한 후 가려짐과 거리별 표면 오차, 반복 촬영 간 편차와 누락률을 함께 측정한다. 평가용 기준점을 정합용 기준점과 분리한다.

### 핵심 논문과 원자료

① [3D Gaussian Splatting](https://arxiv.org/abs/2308.04079) · 공분산, 투영, 가시성 기반 렌더링과 밀도 제어  
② [Mip-Splatting](https://arxiv.org/abs/2311.16493) · 관측 해상도와 필터링  
③ [FastGS](https://arxiv.org/abs/2511.04283) · 훈련 비용과 속도 비교

④ [Agentic GS 공개 연구](https://github.com/RSI-3D/RSI-3D/tree/main/open-research/agentic-gs) · [실험 설계](https://github.com/RSI-3D/RSI-3D/tree/main/open-research/agentic-gs/study) · [측정 규약](https://github.com/RSI-3D/RSI-3D/tree/main/open-research/agentic-gs/docs/PROTOCOL.md) · [1초 구현](https://github.com/RSI-3D/RSI-3D/tree/main/open-research/agentic-gs/variants/1s) · [공개 CSV](https://github.com/RSI-3D/RSI-3D/tree/main/open-research/agentic-gs/reference)

인스타그램 [소개 영상](https://www.instagram.com/reel/DhkRWLSox65/)의 수치를 공개 저장소와 대조했다. 공개 프로젝트 결과와 기초 논문을 구별한다. 표와 그래프는 프로젝트의 공개 수치를 재구성했으며 GPU 학습을 별도로 수행하지 않았다. 수치: RSI-3D Team의 공식 문서에서 선택한 요약값 (CC BY 4.0). [라이선스 범위](https://github.com/RSI-3D/RSI-3D/blob/main/LICENSE.md) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). 원본 코드/데이터는 별도 조건이며 이 교재에서 배포하지 않는다.

[↑ 처음](#start)

**다음에 연결해서 읽을 자료**<a href="PointCloud.html" class="shelf-inline">점군에서 행동으로 ↗</a><a href="VLM-02.html" class="shelf-inline">VLM 02 · 이미지 인코더와 공간 정보 ↗</a><a href="GPTQ-Hessian.html" class="shelf-inline">GPTQ와 헤시안 행렬 ↗</a>

<div class="shelf-copyright">

공개 연구 기반 교육자료. 논문의 원문 도판(허가된 CC BY 4.0)은 본문에 출처·변경 사항을 표시했으며 [라이선스 원문](https://creativecommons.org/licenses/by/4.0/)을 따른다. 원문과 자체 재구성 도식 및 가상 예제는 구별된다. 해당 자료는 실제 산업 프로젝트의 구현·실험 결과가 아니다.  
[연구 서재 홈](../index.html)

</div>
