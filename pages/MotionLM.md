# MotionLM · 다중 미래 궤적

[HTML 교재](MotionLM.html) · [연구 서재](../index.html)

<div id="rl-overview">

<div class="rl-kicker">

RESEARCH NOTES · 판단·행동·미래 예측 · ALPAMAYO-STYLE

</div>

# MotionLM · 다중 미래 궤적

2026-12-31 · 그림 중심 읽기 / 수식과 의사코드 / 상세 모드

<div class="rl-question">

핵심 질문 · 미래 위치를 직접 예측하는 대신 왜 변위의 변화량을 토큰으로 생성하고, 다른 미래를 여러 번 샘플링할까?

</div>

## 01 · 원전부터 확인하기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**MotionLM: Multi-Agent Motion Forecasting as Language Modeling**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2309.16534#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#ch1)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

OFFICIAL SOURCE

</div>

**Waymo 공식 연구·실험 소개**

공식 프로젝트 자료

<a href="https://waymo.com/research/motionlm/" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#ch8)

</div>

</div>

</div>

## 02 · 전체 구조와 입출력

원문 그림은 위 원전 링크에서 확인. 아래 흐름은 설명용 자체 구성도이며 원문 도판의 복제가 아니다.

<div class="rl-flow" aria-label="설명용 데이터 흐름">

<div>

**Scene Encoder**<span class="small">도로·신호·과거</span>

</div>

<div>

**Verlet token**<span class="small">양자화된 이동 변화</span>

</div>

<div>

**AR decoder**<span class="small">시점별 \[agents, vocab\]</span>

</div>

<div>

**rollouts**<span class="small">여러 공동 미래</span>

</div>

</div>

설명용 구조도. 실제 논문 파라미터·입력 조건·학습 방법은 각 원문과 본문을 참고한다.

## 03 · 기술 심화 \| 수식과 텐서 흐름

<div class="rl-equation" role="math">

d_t = p_t−p\_{t−1}; Δd_t = d_t−d\_{t−1}; p(a_t^n\|A\_{\<t},S)

</div>

p_t,d_t  
시간 t의 2D 위치와 한 시간 간격 변위.

Δd_t  
변위 변화량. 논문 구현에서는 양자화된 변위 인덱스의 차를 쓰는 wrapper.

a_t^n  
n번째 agent·t번째 시점의 motion token.

A\_{\<t},S  
모든 이전 시점의 motion tokens와 장면 인코딩.

N,T  
샘플 개수 또는 agent 수와 시간 단계를 반드시 축으로 구별. 8초·2 Hz는 16 step.

계산 예시 · 의사코드 자세히

p₀=(0,0), p₁=(4,0), p₂=(8,0.2): d₁=(4,0), d₂=(4,0.2), residual=(0,0.2). 0 residual은 정지가 아니라 같은 변위 유지다. 13×13=169 token 후보는 두 축 잔차 조합.

    scene = scene_encoder(obs)
    for t in range(H):            # 실제 미래 시간 단계
        logits = decoder(scene, all_agents_past_tokens)
        token_t = sample(logits, top_p=0.95)
        append_all_agents(token_t) # 같은 시점 병렬, 이후 시간 순차
    paths = detokenize(all_agents_past_tokens)

입출력 및 계산 흐름을 설명하기 위한 의사코드이며 모델 전체의 실제 구현 또는 검증 결과가 아니다.

<div class="rl-caution">

**헷갈리기 쉬운 핵심**  
다중 future sample을 더 뽑는 것은 동일 분포의 다양한 가능성을 탐색하는 것. 특정 행동을 통제했을 때의 결과를 알려주는 action-conditioned planning 모델과 역할이 다르다.

</div>

관련 개념: [시각에서 행동까지 · 8시간 워크북](Vision-to-Action-8h.html) · [QKV 입문](QKV.html) · [KV 캐시 특집](KV-Cache.html)

[본문으로 이어서 읽기 ↓](#ch4)

</div>

<div class="rl-reading-divider">

DETAILED PAPER WALKTHROUGH · 원문 그림, 방법, 실험과 해석

</div>

<div class="shelf-bar">

[← 연구 서재](../index.html)판단·행동·미래 예측 · 2026-12-31[연관 교재 ↓](#shelf-related-end)

</div>

<div id="start">

<div role="main">

<span class="small">**발표** 8개 장 · 약 46분</span>

# 두 차량의 움직임으로 *여러 미래*를 예측한다

Waymo의 MotionLM은 과거 궤적과 도로 구조에서 다음 0.5초의 움직임을 예측한다. 같은 장면에서 출발해 서로 다른 미래가 만들어지는 과정을 추적한다.

<div class="cards">

<div>

**장면을 읽는다**도로와 신호, 이동체의 과거 위치를 인코딩한다.

</div>

<div>

**변화를 뽑는다**차량마다 169개 토큰의 확률을 계산한다.

</div>

<div>

**미래를 복원한다**16단계의 토큰을 누적해 8초 경로를 얻는다.

</div>

</div>

**읽는 방법**　상단의 ‘상세’를 켜면 수식, 구현 메모와 Python 의사코드가 표시된다. 각 장 번호 또는 실습 ID를 질문에 사용할 수 있다.

</div>

</div>

<span class="small">**01** 배경　*4분*</span>

## 누가 먼저 교차로를 통과하는가?

<div class="rl-source-mini">

**원전 · MotionLM: Multi-Agent Motion Forecasting as Language Modeling**  
<a href="https://arxiv.org/pdf/2309.16534#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

<div id="P20" class="section">

<div class="tag">

[P20](#P20)

</div>

### MotionLM · Multi-Agent Motion Forecasting as Language Modeling

<span class="small">Seff 외 · Waymo · ICCV 2023　[논문 ↗](https://arxiv.org/abs/2309.16534)　[PDF ↗](https://arxiv.org/pdf/2309.16534)　[연구 페이지 ↗](https://waymo.com/research/motionlm/)</span>

**연구 질문**　교차로에서 A가 먼저 지나가면 B가 감속할 수 있다. B가 먼저 통과하면 A의 반응이 바뀔 수 있다. 각 차량의 경로를 개별 예측한 후 조합하면 서로 다른 가정을 섞게 될 수 있다. 두 차량이 함께 존재하는 미래 장면을 하나의 표본으로 생성하려면 어떻게 해야 하는가?

<div class="flow">

**장면 S　도로 구조 · 신호 · 주변 이동체의 과거 궤적***장면 인코더 → 대상별 좌표계에 맞춘 문맥*

<div class="three">

표본 1  
A 선행 · B 양보표본 2  
B 선행 · A 양보표본 3  
두 차량 감속

</div>

*각 표본 내부에서 두 궤적을 시간 순서에 따라 함께 생성***유사한 공동 궤적을 집계 → 대표 궤적과 모드별 가중치**

</div>

**Language Modeling의 의미**　문장 대신 궤적을 이산 기호의 열로 표현하고 다음 기호의 조건부 확률을 학습한다. 자연어 지시나 영상 입력은 필수가 아니다. 위의 선행·양보는 생성된 궤적을 사람이 해석한 예시다.

**원문 읽기**　Fig. 2의 인코더와 디코더를 확인한다. §3.2.2와 부록 A에서 토큰 정의를 읽고 §3.1의 식 (1)·(2)와 Fig. 8의 마스크를 연결한다. Fig. 3의 복수 미래와 Table 6의 표본 수 실험을 비교한다.

</div>

[↑ 처음](#start)[다음 장 →](#ch2)

<span class="small">**02** 한눈에　*5분*</span>

## 한 장면에서 세 경로가 갈라지는 지점

<div class="split">

<div class="panel">

</div>

세 선은 한 차량의 가능한 경로를 나타낸다. 각 표본에는 다른 차량의 미래도 함께 포함된다. 동일한 장면 특징에서 서로 다른 토큰을 뽑으면 이후 확률분포를 계산할 때 참조하는 이력이 달라진다.

</div>

**축을 구분하는 기준**  
표본 3개, 차량 2대, 시점 16개라면 토큰 배열은 \[3, 2, 16\]이다. 한 표본 안에 공존하는 차량과 서로 다른 표본의 차량은 구분해야 한다.

<div class="advanced">

부록 B의 장면 인코더와 궤적 디코더는 각각 4개 층, 특징 폭 256, attention head 4개를 사용한다. 92개 latent query로 장면 정보를 요약한다. 어휘 크기 169와 특징 폭 256은 서로 독립적이다.

</div>

[↑ 처음](#start)[다음 장 →](#ch3)

<span class="small">**03** 토큰　*7분*</span>

## 변위가 일정하면 변화량은 0이다

**연결해서 읽기**<a href="Vision-to-Action-8h.html#ML" class="shelf-inline">시각에서 행동까지 · 8시간 워크북 ↗</a>

<div id="ML1" class="section">

<div class="tag">

[ML1](#ML1)

</div>

### 1　좌표열에서 궤적 토큰을 추출하는 과정

**① 좌표계 고정**　현재 시각을 0으로 두고 각 대상의 위치와 진행 방향을 기준으로 미래 좌표를 변환한다. 전역 좌표 p와 초기 방향 ψ₀에 대해 qₜ = R(−ψ₀)(pₜ − p₀)이다. 예측 중 매번 기준축을 다시 설정하지 않는다.

**② 변위 양자화**　시간 간격은 0.5초다. 각 축의 구간 변위를 \[−18, 18\] m에서 128개 구간으로 이산화한다. x와 y의 변위 인덱스 쌍을 그대로 쓰면 128² = 16,384개 조합이 필요하다.

**③ Verlet 방식의 차분**　양자화한 변위 인덱스를 bₜ라 두면 예측할 값은 직전 인덱스에서의 변화 kₜ = bₜ − bₜ₋₁이다. 각 축에 13개 값을 두므로 최종 어휘는 13² = 169개다. 작은 변화량으로 높은 이동 속도도 표현할 수 있다. 큰 급변은 표현 범위 밖으로 나갈 수 있다.

변위 dₜ = qₜ − qₜ₋₁  
변위 차분 dₜ − dₜ₋₁ = qₜ − 2qₜ₋₁ + qₜ₋₂

연속 좌표에서 위 차분을 Δt²로 나누면 가속도의 유한차분 근사가 된다. 토큰 자체의 단위는 인덱스 변화량이다. 구간당 4 m씩 이동 중이면 변화량 0을 두 번 복원한 결과는 4 m, 8 m이다. 정지하려면 변위 자체가 0에 도달해야 한다.

**④ 복원 오차 최소화**　훈련용 정답을 추출할 때는 직전 *복원 위치*에서 가능한 토큰을 적용해 다음 실제 좌표에 가장 가까운 것을 고른다. 직전 실제 좌표 기준의 변위를 매번 독립적으로 반올림하는 방식과 달리 이전 오차를 다음 단계에 반영할 수 있다. 이 greedy 탐색은 실행 중 최고 확률 토큰을 고르는 greedy decoding과 목적이 다르다.

**계산 예제의 규약**　논문의 구간 수·범위와 차분 원리를 사용한다. 구간 중심, 시작 인덱스, 동률 처리와 ID 순서는 교육용 가정이다. 폭 h=36/128=0.28125 m, 중심 D(b)=−18+(b+0.5)h, k∈{−6,…,+6}이다. ID=13(kₓ+6)+(kᵧ+6)으로 정의하면 변화 없음은 ID 84다. 원문의 zero action은 변화량 0을 뜻하며 정수 ID가 반드시 0이라는 의미는 아니다.

</div>

[↑ 처음](#start)[다음 장 →](#ch4)

<span class="small">**04** 복원　*6분*</span>

## 169개 후보에서 오차가 작은 토큰 찾기

<div id="ML1a" class="section lab">

<div class="tag">

[ML1a](#ML1a)

</div>

### 실습 A　좌표 → 변화량 → 토큰 ID → 복원 좌표

초기 위치 (0,0), 직전 변위 인덱스 (77,63)에서 시작한다. 각 행은 직전 행의 복원 결과를 입력으로 사용한다. 목표 좌표를 바꾸면 169개 조합 중 유효한 후보를 모두 비교한다.

<div class="controls">

첫 x 목표 (m) 첫 y 목표 (m)

</div>

<div id="mcalc" class="out" aria-live="polite">

</div>

첫 x 목표를 7 m로 늘린다. 이전 인덱스가 77이므로 허용되는 최대 인덱스는 83이다. 이때 표현 가능한 최대 x 변위는 약 5.48 m다. 전체 표현 한계와 직전 상태에서 한 단계에 도달할 수 있는 범위는 다르다.

    q_hat, b = zeros(2), previous_delta_indices
    for q_true in future_local_positions:
        choices = []
        for k in product(range(-6, 7), repeat=2):
            b_next = b + array(k)
            if not valid(b_next): continue
            q_next = q_hat + bin_center(b_next)
            choices.append((norm(q_next - q_true), k, b_next, q_next))
        error, k, b, q_hat = min(choices, key=lambda x: x[0])
        labels.append(13 * (k[0]+6) + k[1]+6)

</div>

[↑ 처음](#start)[다음 장 →](#ch5)

<span class="small">**05** 학습　*6분*</span>

## 같은 시점의 정보는 어디까지 보이는가?

**연결해서 읽기**<a href="QKV.html" class="shelf-inline">QKV 입문 ↗</a>

<div id="ML2" class="section">

<div class="tag">

[ML2](#ML2)

</div>

### 2　두 차량은 동시에, 시간은 순차적으로

장면 S, 시각 t의 모든 대상 토큰 Aₜ=(aₜᴬ,aₜᴮ), 이전 전체 이력 A\<t를 정의한다.

<div class="eq">

P(A₁,…,Aₜ ∣ S) = ∏ᵤ₌₁…ₜ P(Aᵤ ∣ A\<u, S)  
P(Aᵤ ∣ A\<u, S) = ∏ₙ P(aᵤⁿ ∣ A\<u, S)

</div>

같은 시점의 토큰들은 과거와 장면을 조건으로 독립이라고 가정한다. 두 차량은 서로의 과거를 참조하므로 전체 궤적은 의존적일 수 있다. 같은 시각의 A를 먼저 뽑아 B에게 보여 주면 이 분해와 달라진다.

<div class="wide">

| 예측 시각 | 두 차량이 함께 보는 생성 이력 | 동시에 출력 |
|-----------|-------------------------------|-------------|
| 0.5초     | 없음 · S에 관측 이력 포함     | A₁, B₁      |
| 1.0초     | A₁, B₁                        | A₂, B₂      |
| 1.5초     | A₁, B₁, A₂, B₂                | A₃, B₃      |

</div>

**학습**　각 토큰에 값·시간·대상 ID 임베딩을 더한다. 장면은 cross-attention으로, 토큰 이력은 시간 마스크가 있는 self-attention으로 읽는다. Teacher forcing은 이전 정답을 제공하며 손실은 각 대상과 시점의 −log P(정답 토큰)를 집계한 값이다. 한 장면의 정답 미래는 하나여도 데이터 전체의 유사 조건에서 서로 다른 결과가 관측되면 여러 토큰에 확률 질량을 할당할 수 있다.

**실행**　직전까지 생성한 표본이 다음 분포의 조건이다. 2 Hz × 8초 = 16단계이며 두 차량이면 한 장면에 토큰 32개다. R=3회라면 총 96개를 생성하되 시간 의존성의 깊이는 16단계다. 7성분 로봇 명령의 7열은 한 순간의 7성분이다. 여기서 16열은 미래의 16개 시점이다.

**KV 캐시와의 관계**　Fig. 2에서는 인코딩한 장면을 rollout 배치로 확장한다. KV 캐시는 과거 계산을 재사용하기 위한 구현 선택이다. 난수는 디코더의 출력 확률표에 적용한다. 아래 코드는 논문의 확률 분해를 나타내며 특정 캐시 구현을 가정하지 않는다.

    S = scene_encoder(road, lights, tracks)  # 대상별 문맥
    C = expand_rollouts(S, R=3)
    history = empty_tokens(3, 2, 0)          # R, N, T
    for t in range(16):
        logits = decoder(C, history)         # [3,2,169] 현재 시점
        probs = top_p(softmax(logits, -1), p=0.95)
        ids = categorical(probs)             # [3,2] 행별 독립 표본
        history = append_time(history, ids)  # 모든 대상 동시 갱신
    paths = decode_positions(history)        # [3,2,16,2] 마지막 축 x,y

</div>

[↑ 처음](#start)[다음 장 →](#ch6)

<span class="small">**06** 샘플링　*9분*</span>

## 같은 장면에서 미래를 다시 뽑는다

**연결해서 읽기**<a href="Vision-to-Action-8h.html#M7" class="shelf-inline">시각에서 행동까지 · 8시간 워크북 ↗</a>

<div id="ML3" class="section">

<div class="tag">

[ML3](#ML3)

</div>

### 3　확률분포에서 미래 장면을 생성하는 방법

부록 B.4의 nucleus sampling은 p=0.95를 사용한다. 각 확률표를 내림차순으로 정렬한 뒤 누적합이 p 이상이 되는 가장 작은 접두 집합을 남기고 합이 1이 되도록 다시 정규화한다. 남은 토큰 개수는 매번 달라진다.

예를 들어 (0.60, 0.25, 0.12, 0.03)에서는 앞 두 항까지 0.85, 세 항까지 0.97이다. 세 항을 남기면 약 (0.619, 0.258, 0.124)가 된다. 0.70을 뽑으면 두 번째 토큰을 선택한다. 95%는 개별 토큰의 신뢰도나 최종 궤적의 성공률이 아니다.

**조건부 예측**　§3.3에서는 한 대상의 경로를 지정하고 다른 대상만 생성한다. 지정된 미래 경로 전체를 상대에게 먼저 보여 주지 않는다. 시각 t에 고정한 A의 값은 B의 t+1부터 영향을 줄 수 있다. 관측 데이터의 숨은 교란이 남을 수 있으므로 이런 실험만으로 실제 개입 효과가 입증되지는 않는다.

</div>

<div id="ML3a" class="section lab">

<div class="tag">

[ML3a](#ML3a)

</div>

### 실습 B　두 차량의 공동 미래를 0.5초씩 생성하기

두 차량은 서로 직교하는 도로에서 교차점까지 20 m를 남겨 두고 접근한다. 그래프는 각 도로의 진행 방향을 따라 측정한 위치다. 0 m를 먼저 넘는 차량이 선행한다. 동일한 장면에서 생성한 모든 표본을 옅은 선으로, 선택한 한 쌍을 진한 선으로 표시한다.

<div class="controls">

표본 수 R top-p 생성 조건

</div>

<div class="controls">

강조 표본

</div>

<div id="mplot" class="out" aria-live="polite">

</div>

**관찰 순서**　처음부터 → 0.5초씩 두 번 진행한다. A 고정 조건을 바꿔도 첫 단계 B의 분포는 그대로이며 다음 단계부터 달라질 수 있다. 8초까지 실행한 뒤 p=0.5와 0.95를 비교한다. 같은 난수열을 재사용하며 ‘새 난수’만 시드를 변경한다.

**실습의 한계**　실제 모델의 가중치 없이 이전 상대 위치에 따라 감속을 선호하도록 만든 1차원 규칙 기반 분포를 쓴다. 토큰 −1, 0, +1은 한 구간 변위를 −0.5, 0, +0.5 m만큼 변경한다. 변위는 \[0, 6\] m로 제한한다. 실습 A의 169개 어휘를 그대로 사용하지 않는다. 통과 순서 집계는 교육용이며 논문의 군집화와 다르다.

</div>

[↑ 처음](#start)[다음 장 →](#ch7)

<span class="small">**07** 평가　*5분*</span>

## 가장 가까운 표본과 가장 유력한 미래

<div id="ML4" class="section">

<div class="tag">

[ML4](#ML4)

</div>

### 4　표본에서 대표 미래를 추출하고 평가하기

**Rollout과 mode**　128개 표본이 모두 별개의 시나리오를 나타내지는 않는다. 여러 표본이 조금씩 다른 좌표로 동일한 양보 행동을 나타낼 수 있다. 논문은 여러 독립 모델에서 얻은 표본을 합치고, 모든 대상이 대응하는 거리 조건을 만족하도록 확장한 NMS 기반 초기화와 k-means 집계로 대표 공동 경로와 모드 확률을 추정한다. A와 B를 따로 군집화하면 누가 누구에게 양보했는지 사라질 수 있다.

예를 들어 100회 중 62회에 A가 먼저 통과했다면 해당 생성 설정에서 선행 빈도는 62%다. 이는 실제 도로에서의 보정된 확률이나 A가 선행해야 한다는 제어 명령과 다르다.

<div class="wide">

| 모델당 표본 수 | minADE ↓ (m) | minFDE ↓ (m) | 공동 mAP ↑ |
|----------------|--------------|--------------|------------|
| 1              | 1.9827       | 4.7958       | 0.0578     |
| 16             | 1.1254       | 2.5893       | 0.1457     |
| 128            | 1.0456       | 2.4131       | 0.1625     |
| 512            | 1.0345       | 2.3886       | 0.1687     |

</div>

원문 Table 6 · WOMD interactive validation · 단일 모델 결과의 8개 replica 평균. 앙상블 열과 구분한다.

minADE는 후보 중 가장 낮은 평균 경로 오차, minFDE는 가장 낮은 종점 오차를 본다. 공동 mAP는 공동 경로의 일치 판정과 신뢰도 순위를 반영한다. 1→16의 mAP 증가는 0.0879, 128→512는 0.0062다. 표본 수 증가에 따른 이득이 일정하지 않다. 최적 후보 오차는 사후 정답과 대조한 지표이므로 온라인에서 그 후보를 골라낼 수 있다는 보장은 없다.

**계획과의 연결**　MotionLM은 관측된 장면에서 가능한 운동을 예측한다. VLA는 지시를 수행할 행동을, 행동 조건부 세계 모델은 해당 입력을 적용한 결과를 산출한다. 예를 들어 로봇의 관절 속도 지령과 말단 위치는 서로 다른 물리량이다. 지령을 바꾼 결과를 예측하려면 지령 및 적용 지연과 관측 변화를 정렬한 데이터가 필요하다. 예측 궤적의 토큰을 그대로 제어기에 보낼 수 없다.

</div>

[↑ 처음](#start)[다음 장 →](#ch8)

<span class="small">**08** 정리　*4분*</span>

## 다음 논문과 연결하기

<div class="rl-source-mini">

**원전 · Waymo 공식 연구·실험 소개**  
<a href="https://waymo.com/research/motionlm/" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

<div id="ML5" class="section">

<div class="tag">

[ML5](#ML5)

</div>

### 5　핵심 논문을 읽는 순서

기초는 [Transformer](https://arxiv.org/abs/1706.03762)와 [자기회귀 디코딩](#ch5)이다. 시간이 제한되면 Wayformer의 입력 구조 → [MotionLM](#P20)의 식 (1)·(2) → Nucleus Sampling 순서로 읽는다. 아래 연도는 arXiv 최초 공개 기준이다.

[**Nucleus Sampling ↗**](https://arxiv.org/abs/1904.09751)　Holtzman 외 · 2019  
누적확률로 후보 집합을 제한하는 원리. ML3의 예제에서 p를 0.8로 바꾸면 남는 항은 두 개다. 언어 생성 연구에서 도입한 방법이 궤적 디코딩에 어떻게 적용되는지 비교한다.

[**Scene Transformer ↗**](https://arxiv.org/abs/2106.08417)　Ngiam 외 · 2021  
장면 단위 다중 에이전트 예측과 마스킹을 다룬다. 일부 미래를 공개하는 마스크와 MotionLM의 이전 시점까지만 허용하는 마스크를 비교한다.

[**MultiPath++ ↗**](https://arxiv.org/abs/2111.14973)　Varadarajan 외 · 2021  
다양한 예측을 대표 경로로 집계하는 단계를 읽는다. 개별 경로의 중복을 제거하는 기준을 두 대상 모두에 적용해야 하는 이유를 정리한다.

[**Wayformer ↗**](https://arxiv.org/abs/2207.05844)　Nayakanti 외 · 2022  
도로, 신호, 이동체 이력을 결합하는 attention 설계를 비교한다. MotionLM은 early fusion 계열을 장면 인코더로 활용한다. 디코더가 읽는 장면 문맥의 생성 과정을 추적한다.

[**SMART ↗**](https://arxiv.org/abs/2405.15677)　Wu 외 · 2024  
후속 비교 읽기. 지도와 에이전트의 토큰 표현을 다루며 다중 에이전트의 다음 토큰 예측을 확장한다. MotionLM의 균등 격자 차분과 다른 표현 설계가 계산량과 복원 오차에 미치는 영향을 질문한다.

</div>

<div id="MLQ" class="section quiz">

<div class="tag">

[MLQ](#MLQ)

</div>

### 이해 점검 · 궤적, 표본, 제어

한 구간의 변위가 (3, 1) m이다. 변화량 0을 세 번 생성하면?

변위가 유지되므로 시작점으로부터의 이동량은 (9, 3) m이다. 이 계산은 변위가 이미 복원되었다고 가정한다.

R=64, N=2, T=16이면 2,048번 순차 생성하는가?

생성 토큰은 2,048개지만 각 시간의 128개 토큰은 병렬 계산할 수 있다. 시간축의 순차 단계는 16개다.

토큰 생성 확률이 가장 높은 궤적을 실행하면 되는가?

예측은 관찰된 행동의 분포이고 제어는 목적과 제약에 따른 선택이다. 실행 가능성과 충돌 위험은 별도로 평가한다. [예측 평가](#ch7)을 참조한다.

</div>

[↑ 처음](#start)

**다음에 연결해서 읽을 자료**<a href="Vision-to-Action-8h.html" class="shelf-inline">시각에서 행동까지 · 8시간 워크북 ↗</a><a href="QKV.html" class="shelf-inline">QKV 입문 ↗</a><a href="KV-Cache.html" class="shelf-inline">KV 캐시 특집 ↗</a><a href="Placement.html" class="shelf-inline">안정적인 물체 배치 · 논문 10편 ↗</a>

<div class="shelf-copyright">

공개 연구 기반 교육자료. 논문의 원문 도판(허가된 CC BY 4.0)은 본문에 출처·변경 사항을 표시했으며 [라이선스 원문](https://creativecommons.org/licenses/by/4.0/)을 따른다. 원문과 자체 재구성 도식 및 가상 예제는 구별된다. 해당 자료는 실제 산업 프로젝트의 구현·실험 결과가 아니다.  
[연구 서재 홈](../index.html)

</div>
