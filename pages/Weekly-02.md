# 월요 논문 세미나 02 · 스킬과 계층형 자율화

[HTML 교재](Weekly-02.html) · [연구 서재](../index.html)

<div id="rl-overview">

<div class="rl-kicker">

RESEARCH NOTES · 주간 논문 · ALPAMAYO-STYLE

</div>

# 월요 논문 세미나 02 · 스킬과 계층형 자율화

2026-12-28 · 그림 중심 읽기 / 수식과 의사코드 / 상세 모드

<div class="rl-question">

핵심 질문 · 스킬 학습과 World Action Model의 미래 정보, 추론 지연은 어떤 관계로 연결되는가?

</div>

## 01 · 원전부터 확인하기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**MimicNow**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2612.39768v1#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#sec1)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**WAM Beats VLA**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2612.41454#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#sec2)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**HomeBody**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2612.36163v1#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#sec3)

</div>

</div>

</div>

나머지 원전 4편 보기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**YanLing**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2612.41243v1#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#sec4)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**JevBot**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2612.38446#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#sec5)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**SwiftWAM**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2612.29342#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#sec6)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Hidden Positives**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2612.33656#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#sec7)

</div>

</div>

</div>

## 02 · 전체 구조와 입출력

<div id="rl-figure-preview" class="rl-original-preview" hidden="">

<div class="rl-figure-target">

</div>

<div>

<div class="rl-kicker">

ORIGINAL FIGURE · 원문 도판 먼저 보기

</div>

Fig. 2. 전체 학습 구조. 가운데 learned world model이 빠른 실패 검색과 짧은 가상 rollout에 사용되고 실제 물리 simulator가 교사 역할을 한다.원문 그림 열기 · CC BY 4.0 · 출처: arXiv:2612.39768 (크기 및 압축 조정)

원문과 비교하며 각 모듈의 연결 순서를 읽는다. 공식 그림·출처·실험의 상세 해설은 아래 본문을 참조.

</div>

</div>

<div class="rl-flow" aria-label="설명용 데이터 흐름">

<div>

**관측 o_t**<span class="small">시각·상태</span>

</div>

<div>

**표현 z_t**<span class="small">시각 또는 미래 감독 학습</span>

</div>

<div>

**Action expert**<span class="small">행동 후보</span>

</div>

<div>

**독립 검증**<span class="small">동작·시간·관측 갱신</span>

</div>

</div>

설명용 구조도. 실제 논문 파라미터·입력 조건·학습 방법은 각 원문과 본문을 참고한다.

## 03 · 기술 심화 \| 수식과 텐서 흐름

<div class="rl-equation" role="math">

L_train = L_action + λ L_future (일반적 예시); t_age = t_use−t_capture

</div>

L_action  
예시 행동 감독 손실. 모델별 학습 목적과 정확한 정의는 원문 비교.

L_future  
미래 상태 또는 영상 등 보조 감독 손실의 예시. 모든 WAM이 추론에서 영상 생성하는 것은 아니다.

λ  
보조 학습 항의 가중치(일반 예제).

t_age  
관측이 실제 사용될 때의 나이; 추론 연산 시간과 다른 값.

계산 예시 · 의사코드 자세히

센서 프레임 t=1000 ms를 t=1140 ms에 사용하면 관측 나이는 140 ms. 모델 실행 15 ms만 보고 실제 정보가 항상 최신이라고 결론낼 수 없다. WAM/VLA 비교에서도 동일한 action expert와 데이터 조건을 분리해서 본다.

    obs = read_observation_with_timestamp()
    features = encoder(obs)
    action = action_expert(features, goal)
    age = now() - obs.capture_time
    log(age, inference_latency, action_status)
    if stale(obs): defer_or_reobserve()

입출력 및 계산 흐름을 설명하기 위한 의사코드이며 모델 전체의 실제 구현 또는 검증 결과가 아니다.

<div class="rl-caution">

**헷갈리기 쉬운 핵심**  
미래 감독 학습과 추론 중 미래 rollout은 서로 다른 설계다. 1회 GPU inference 시간과 전체 sense→decision→execute의 지연을 구분한다.

</div>

관련 개념: [월요 논문 세미나 01](Weekly-01.html) · [Jev 계열 선행연구](Jev.html) · [시각에서 행동까지 · 8시간 워크북](Vision-to-Action-8h.html)

[본문으로 이어서 읽기 ↓](#sec2)

</div>

<div class="rl-reading-divider">

DETAILED PAPER WALKTHROUGH · 원문 그림, 방법, 실험과 해석

</div>

<div class="shelf-bar">

[← 연구 서재](../index.html)주간 논문 · 2026-12-28

<div>

[기술 실습 ↓](#shelf-tech-lab) · [연관 교재 ↓](#shelf-related-end)

</div>

</div>

<div role="main">

<div class="hero">

# 연구 노트 002 \| 가르치기 쉬운 자율화, 통제 가능한 실행

**2026.12.28 · 주간 논문 세미나** · 조사 범위: 2026.12.21~27 Hugging Face Daily Papers 게시 목록. 21~25일 일별 페이지 72/108/108/84/82개 논문 링크 확인(중복 제거한 일별 링크 수), 26~27일 조회는 25일 페이지로 돌아가 별도 목록 미제공. [주간 목록](https://huggingface.co/papers/week/2026-W52)도 확인했다. 공개일과 HF 게시일은 다르다. 아래는 선별한 4편과 별도로 요청받은 3편, 그리고 기술 특집이다. 최신 논문은 arXiv 공개본 기준으로 심사 게재 여부를 확정하지 않는다.

> **한 편만 읽는다면 MimicNow.** 이미 가진 정상 동작을 더 많이 학습시키는 게 아니라, 실패가 나는 어려운 부분을 적극적으로 찾아 그곳에 학습 시간을 집중한다. World model을 실행 안전 판정기로 착각하지 않으면서도 학습에 활용한다는 점이 인상적이다.
>
> 두 번째는 WAM vs VLA 비교 논문. 똑같은 action expert와 데이터 조건으로 비교했는데, 오히려 조립·삽입에서는 WAM이 진 경우도 있다. 우리가 실제 문제에서 무엇을 입증해야 할지 바로 보인다.

</div>

<div class="section card">

## 0. 한 장으로 연결하기

<figure class="diagram">
<div class="flow">
<div class="step">
<strong>01</strong>목표·관측
</div>
<div class="step">
<strong>02</strong>공간 기억 / 상황 판단
</div>
<div class="step">
<strong>03</strong>스킬·목표 선택
</div>
<div class="step">
<strong>04</strong>실행·물리 상태 확인
</div>
<div class="step">
<strong>05</strong>다시 관측
</div>
</div>
<figcaption>설명용 재구성 · 왼쪽에서 오른쪽 / 모바일에서는 위에서 아래로 읽기</figcaption>
</figure>

이번 주의 공통점은 모델 자체 크기가 아니라 **어떤 상태를 기억하고, 어떤 역할을 학습시키고, 언제 무엇을 확인할지**를 분리한다는 것이다. HomeBody와 JevBot은 선택 및 실행의 경계, MimicNow와 YanLing은 스킬을 가르치는 방법, WAM 비교와 SwiftWAM은 동작을 학습하고 갱신하는 방법, Hidden Positives는 평가가 실제로 무엇을 정답으로 삼아야 할지에 해당한다. Looped Transformer는 별개의 계산 구조 특집이다.

| 읽는 순서 | 자료                                    | 어디에 쓸까                           |
|-----------|-----------------------------------------|---------------------------------------|
| 1         | MimicNow (선정 논문)                    | 실패 중심 스킬 학습                   |
| 2         | WAM vs VLA (HF 12/25, 원문 12/24)       | 월드모델 학습이 실제 도움이 되는지    |
| 3         | HomeBody (선정 논문)                    | 지도 + 의미 기억, 스킬 오케스트레이션 |
| 4         | YanLing (선정 논문)                     | 접촉 이벤트, 데모를 재사용하는 스킬   |
| 5         | JevBot (HF 12/24, 원문 12/23)           | 텍스트 없이 다음 상태 선택            |
| 6         | SwiftWAM (HF 12/22, 원문 12/17)         | 실시간 관측으로 계획 갱신             |
| 7         | Hidden Positives (HF 12/22, 원문 12/20) | 여러 합리적 해의 평가                 |
| 특집      | Inkling 2 Mini + 선행연구               | 반복 계산과 모델 메모리               |

</div>

<div class="section card">

## 1. MimicNow \| 잘 안 되는 동작부터 가르친다

<div class="rl-source-mini">

**원전 · MimicNow**  
<a href="https://arxiv.org/pdf/2612.39768v1#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

[원문](https://arxiv.org/html/2612.39768v1) · [공식 코드](https://github.com/wangyenjen/MimicNow) · 사용자 지정. 원문 12/23 공개. 핵심 질문: 129,514개의 긴 동작 목록을 같은 15분 동안 골고루 돌리는 것이 가장 좋은 방법일까?

### 문제와 직관

정상 작업 1,000개 중 990개를 이미 성공하고 10개에서 문제가 난다고 가정하자. 정상 작업에도 계속 동일한 훈련 시간을 쓰면 어려운 10개를 충분히 배우기 어렵다. 그러나 실제 물리 시뮬레이터를 모든 참조 궤적에 반복 적용하는 비용도 크다. 학습된 근사 동역학 모델로 위험 후보를 빠르게 좁히고, 정말 실패하는지는 시뮬레이터가 다시 확인하면 어떨까?

<figure class="sourcefig">
<a href="https://arxiv.org/html/2612.39768v1#S2.F2" title="원문 Figure"></a>
<figcaption>Fig. 2. 전체 학습 구조. 가운데 learned world model이 빠른 실패 검색과 짧은 가상 rollout에 사용되고 실제 물리 simulator가 교사 역할을 한다.<br />
<a href="https://arxiv.org/html/2612.39768v1#S2.F2">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2612.39768 (크기 및 압축 조정)</figcaption>
</figure>

<figure class="diagram">
<div class="flow">
<div class="step">
<strong>01</strong>참조 궤적·현재 상태·이전 행동
</div>
<div class="step">
<strong>02</strong>월드모델로 실패 후보 검색
</div>
<div class="step">
<strong>03</strong>물리 시뮬레이터에서 검증·실패 상태 기록
</div>
<div class="step">
<strong>04</strong>Thompson sampling 집중 학습
</div>
<div class="step">
<strong>05</strong>새 정책으로 반복
</div>
</div>
<figcaption>설명용 재구성 · 왼쪽에서 오른쪽 / 모바일에서는 위에서 아래로 읽기</figcaption>
</figure>

**입력**: 관절 및 몸 상태/최근 이력, 따라야 할 참조 움직임, 행동. **예측**: 근사 세계모델이 실현될 상태 변화와 실패 후보를 계산. **출력**: 참조 궤적을 추종하는 제어 정책. World model은 고정된 3D 재구성이나 텍스트 모델이 아니다. 정책이 달라지면 실패 분포도 달라지고 근사 모델도 추가 훈련한다.

### 세 가지 핵심 메커니즘

1.  World-model screening: 전체 참조를 빠르게 검색해 위험할 가능성이 있는 구간을 표본 pool에 넣는다. 실제 실패 확인은 물리 시뮬레이션이 한다. Thompson sampling은 후보별 관측 실패 이력을 반영하면서 아직 불확실한 후보도 탐색한다. 가장 큰 스코어 하나만 반복 선택하는 게 아니다.
2.  Carried-state reset: 참조 궤적 중간에서 초기화할 때 실제 누적 오차 상태와 직전 행동을 유지한다. 실패의 원인이 앞에서 쌓인 편차라면 이상적인 참조 상태로 초기화하는 순간 그 원인이 사라진다.
3.  Reliable-region barrier: 짧은 모델 rollout으로 actor를 개선하되, 신체 부위가 지나치게 가까워지는 영역에 학습용 제약을 둔다. 근사 모델에서 관통이 가능해 보이는 허점을 정책이 이용하지 않게 하는 목적이다. 이 penalty는 인증된 인터록이 아니다.

<figure class="sourcefig">
<a href="https://arxiv.org/html/2612.39768v1#S4.F3" title="원문 Figure"></a>
<figcaption>Fig. 3. 7초에 이상적인 참조 상태로 reset하면 8초 실패의 원인인 누적 오차가 지워진다. 실제 진행 상태를 carry하면 같은 실패 구간을 다시 학습할 수 있다.<br />
<a href="https://arxiv.org/html/2612.39768v1#S4.F3">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2612.39768 (크기 및 압축 조정)</figcaption>
</figure>

<figure class="sourcefig">
<a href="https://arxiv.org/html/2612.39768v1#S4.F4" title="원문 Figure"></a>
<figcaption>Fig. 4. 학습 세계모델이 한쪽 다리의 접촉/관통을 제대로 재현하지 못하는 모습과 거리 기반 barrier. 실제 simulator와 근사의 차이를 보여 준다.<br />
<a href="https://arxiv.org/html/2612.39768v1#S4.F4">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2612.39768 (크기 및 압축 조정)</figcaption>
</figure>

### 결과는 무엇을 말하는가

| Table I 및 XIII: 5090 1대, 900초 | 실패 클립 수 평균 ± SD | 실패 0인 run |
|----------------------------------|-----------------------:|-------------:|
| SuperMimic                       |           495.8 ± 86.2 |          0/5 |
| BlinkMimic 2                     |             18.0 ± 3.9 |          0/5 |
| MimicNow, screening 제거         |             18.8 ± 4.5 |          0/5 |
| MimicNow, barrier 제거           |             17.2 ± 6.3 |          0/5 |
| MimicNow 전체                    |                      0 |        10/10 |

<figure class="sourcefig">
<a href="https://arxiv.org/html/2612.39768v1#S5.F7" title="원문 Figure"></a>
<figcaption>Fig. 7(a). x축: 표시된 후보 비율, y축: 5개 run에서 simulator가 찾은 332개 실패의 재현율. 12.6%를 표시해 97%를 포착하지만 precision은 약 0.4%다. 오른쪽 패널은 행동을 교란했을 때 예측 민감도 및 정책/모델 변경의 효과다.<br />
<a href="https://arxiv.org/html/2612.39768v1#S5.F7">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2612.39768 (크기 및 압축 조정)</figcaption>
</figure>

<figure class="sourcefig">
<a href="https://arxiv.org/html/2612.39768v1#S5.F8" title="원문 Figure"></a>
<figcaption>Fig. 8. 실제 Unitree G1의 대표 동작 시연. 프레임 순서에 따라 움직임과 회복을 볼 수 있으나 실제 성공률은 정량 평가되지 않았다.<br />
<a href="https://arxiv.org/html/2612.39768v1#S5.F8">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2612.39768 (크기 및 압축 조정)</figcaption>
</figure>

같은 900초에서 screening 제거 시 학습 iteration은 약 30% 더 많았지만 실패는 남았다. 무엇을 학습할지를 고르는 편이 무조건 더 많이 계산하는 것보다 중요할 수 있다. Table XI의 전체 평가에는 초기 겹침 클립의 보정도 포함: 평가만 보정을 제거하면 같은 10개 checkpoint에서 4개 클립의 총 11회 실패(5/10 run만 실패 0). 따라서 보정된 시뮬레이션 참조 세트에서의 10/10 성공이지 현장 작업 100%는 아니다. 참조 수집/모델 구축/설비 전용 작업 정의 비용도 15분이라는 숫자와 구분해야 한다.

<div class="detail">

### 상세: 왜 예측 오차가 작다고 안전한 것이 아닐까?

Table XVI, 32-step rollout에서 모델 gradient와 물리 finite difference gradient의 cosine similarity는 부위 간 여유 \>5cm에서 .600, 1~5cm에서 .419, 접촉 중 .272. 즉 상태 값이 비슷하게 예측되는 것과 행동 변화에 대한 올바른 미분이 서로 다른 문제다. Fig. 7의 높은 recall도 매우 낮은 precision의 후보 필터로 이해해야 한다(약 250개 표시 중 1개 실제 실패). 위험 여부를 직접 결정하는 모델로 사용하면 지나치게 많은 오탐이 생긴다.

**작게 해볼 실험:** 공개/합성 시뮬레이션에서 예를 들어 원통을 두 지지체 위에 내려놓는 후보의 간격·허용 지지 이동을 독립적으로 바꾼다. 균등 샘플링 vs 저비용 기하/역학 선별 vs 학습 모델 선별+동일 simulator 검증. 비교 기준은 같은 wall-clock 예산에서 찾은 실패 수/분, 유형별 recall, 비선정 후보의 랜덤 audit. 기존 해석적 방법이 충분하면 월드모델 추가는 유보한다. 학습 과정에서 후보 선별이 좋아졌다는 것과 실제 장비의 승인 조건은 별개다.

이해 확인 · 실패 97%를 찾았다는 것은 분류 정확도가 97%라는 뜻인가?

아니다. 알려진 실제 실패 중 97%를 후보로 포함했다는 recall이다. 후보 중 실제 실패인 비율은 약 0.4%였다.

</div>

</div>

<div class="section card">

## 2. WAM Beats VLA \| 월드모델 학습의 효과를 분리해서 비교

<div class="rl-source-mini">

**원전 · WAM Beats VLA**  
<a href="https://arxiv.org/pdf/2612.41454#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

[원문](https://arxiv.org/html/2612.41454v1) · [HF 12/25](https://huggingface.co/papers/2612.41454) · [코드](https://github.com/iPPLab/WAM-vs-VLA). 원문 12/24. 이번 주 HF 선택 중 가장 중요한 실험 설계.

### 문제와 구조

VLA는 영상과 명령에서 행동을 예측한다. WAM은 미래 세계 상태의 표현을 학습하면서 행동도 예측한다. 보통 비교 논문은 다른 backbone, action head, 훈련 데이터까지 전부 달라 어떤 요소가 성능을 만든 것인지 모호하다. 이 논문은 동일한 구조의 638M action expert와 robot demonstrations, 훈련 스케줄을 양쪽에 적용한다. 다만 VLM backbone과 비디오 backbone은 서로 다르므로 완전한 단일변수 비교라고 단정할 수는 없다.

<figure class="diagram">
<div class="flow">
<div class="step">
<strong>01</strong>현재 영상·언어
</div>
<div class="step">
<strong>02</strong>Q-VLA: Qwen3-VL-8B
</div>
<div class="step">
<strong>03</strong>638M Flow action expert
</div>
<div class="step">
<strong>04</strong>행동 chunk
</div>
</div>
<figcaption>설명용 재구성 · 왼쪽에서 오른쪽 / 모바일에서는 위에서 아래로 읽기</figcaption>
</figure>

<figure class="diagram">
<div class="flow">
<div class="step">
<strong>01</strong>현재 영상·언어
</div>
<div class="step">
<strong>02</strong>W-WAM: Wan2.2-TI2V-5B + frozen UMT5-XXL text encoder
</div>
<div class="step">
<strong>03</strong>동일 설계 action expert + 학습 때 미래 프레임 감독
</div>
<div class="step">
<strong>04</strong>행동 chunk
</div>
</div>
<figcaption>설명용 재구성 · 왼쪽에서 오른쪽 / 모바일에서는 위에서 아래로 읽기</figcaption>
</figure>

기본 W-WAM은 **추론 때 미래 영상을 출력하지 않는다.** 미래 예측 supervision을 학습에 사용하고 실행 시 현재 입력으로 직접 행동을 낸다. Joint 변형은 미래 영상 토큰에도 action expert가 attention하도록 학습·추론 모두에서 사용한다. [원문 방법 §3](https://arxiv.org/html/2612.41454v1#S3)과 [Fig. 2](https://arxiv.org/html/2612.41454v1#S4.F2)를 함께 보자.

| 시뮬레이션 성공률 % (Table 1~5) | W-WAM | Q-VLA |
|---------------------------------|------:|------:|
| LIBERO 40 task × 50             | 97.30 | 96.25 |
| RoboTwin 50 task × 100 × 2 조건 | 91.91 | 89.06 |
| RoboCasa 1,200 trials           | 60.25 | 57.25 |
| LIBERO-Plus                     | 71.05 | 64.62 |
| LIBERO-Pro                      | 43.55 | 34.47 |

<figure class="bars">
<div class="bargroup">
<strong>LIBERO-Plus</strong>
<div>
<span>W-WAM</span><em></em><strong>71.05%</strong>
</div>
<div>
<span>Q-VLA</span><em></em><strong>64.62%</strong>
</div>
</div>
<div class="bargroup">
<strong>LIBERO-Pro</strong>
<div>
<span>W-WAM</span><em></em><strong>43.55%</strong>
</div>
<div>
<span>Q-VLA</span><em></em><strong>34.47%</strong>
</div>
</div>
<figcaption>성공률(%) · 같은 원문 조건에서의 비교 · 설명용 재구성</figcaption>
</figure>

*Table 4~5 기반 설명용 그래프: 파란색 W-WAM·회색 Q-VLA, 가로축 0~100% 성공률. 분포 교란 조건에서 격차가 커졌으나 절대 성공률은 특히 Pro에서 낮다.*

Fig. 2의 114개 task별 결과는 WAM 62승/20무/32패. 평균이 더 높다고 모든 조작에 이기는 것은 아니다. LIBERO-Plus의 배경 변경은 Q-VLA 79.37 vs W-WAM 39.41로 반대다. Fig. 4는 실제 Franka initial scene: 받침 뒤집기/바구니 담기/블록 적층/원통 삽입, 그리고 여러 혼동 물체를 추가한 조건이다. [원문 실험 장면 Fig. 4](https://arxiv.org/html/2612.41454v1#S4.F4).

| 실물 Franka Table 6, 각각 25회 |  W-WAM |  Q-VLA |
|--------------------------------|-------:|-------:|
| 받침 뒤집기                    |  25/25 |  16/25 |
| 바구니에 담기                  |  23/25 |  20/25 |
| 블록 쌓기                      |  17/25 |  19/25 |
| 원통 삽입                      |  13/25 |  17/25 |
| 전체                           | 78/100 | 72/100 |

<figure class="bars">
<div class="bargroup">
<strong>블록 적층</strong>
<div>
<span>W-WAM</span><em></em><strong>68%</strong>
</div>
<div>
<span>Q-VLA</span><em></em><strong>76%</strong>
</div>
</div>
<div class="bargroup">
<strong>원통 삽입</strong>
<div>
<span>W-WAM</span><em></em><strong>52%</strong>
</div>
<div>
<span>Q-VLA</span><em></em><strong>68%</strong>
</div>
</div>
<figcaption>성공률(%) · 같은 원문 조건에서의 비교 · 설명용 재구성</figcaption>
</figure>

*Table 6 기반 실제 조작의 역전 사례. 외부 비교 모델 π0.5의 전체 93/100도 별도로 보고됐다. Table 7 혼동 물체(각 120 trials pooled) 전체 성공은 WAM 40%, VLA 26.7%.*

<div class="detail">

### 상세: 학습 supervision이 핵심인가?

저자들 ablation에서 미래 영상 supervision을 빼면 6개 설정 모두 Q-VLA보다 낮고 다시 넣으면 10.65~16.00%p 개선. Joint 변형은 기본 W-WAM보다 0.50~4.67%p 개선한다. 같은 action architecture에서도 관측→행동뿐 아니라 다음 장면을 맞히는 목적이 표현을 개선할 수 있다는 증거다. 그러나 정확한 동역학/접촉 힘이나 안전한 최적 pose를 보장하지 않고, 서로 다른 backbone 사전학습 데이터/규모 차이도 남는다. 원통 삽입·블록 적층 같은 현장의 근접 접촉 문제는 별도 검증이 필수다.

**실험 제안:** 동일 공개/합성 상태, 동일 action head, 동일 demo, 동일 wall-time에서 행동만 학습 vs 추가 미래 상태 loss vs 미래 상태를 직접 보면서 추론. 최종 성공 외에 접촉/이동 사건별 ranking 및 추론 지연을 비교한다. 영상 예측이 멋진 것보다 판단이나 행동이 유의미하게 좋아지는지 확인하는 게 논문 가설이다.

이해 확인 · 이 논문에서 WAM을 실행하려면 매번 미래 영상을 생성해야 하나?

기본 W-WAM은 아니다. 학습 때 미래 영상 감독을 받고 추론은 행동만 생성한다.

</div>

</div>

<div class="section card">

## 3. HomeBody \| 공간 지도와 의미 기억을 가진 상위 에이전트

<div class="rl-source-mini">

**원전 · HomeBody**  
<a href="https://arxiv.org/pdf/2612.36163v1#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

[원문](https://arxiv.org/html/2612.36163v1) · [프로젝트](https://tml.stanford.edu/homebody/) · 선정 논문. 원문 12/22 공개.

### 직관: 주소와 물건 위치는 서로 다르다

집 안에서 물컵을 책상에 옮기려면 “물컵이 어디 있으며 어느 장소에 놓아야 한다”는 의미 기억과 “어디어디를 지나야 안전하게 갈 수 있다”는 좌표 기반 지도 둘 다 필요하다. HomeBody는 VLM이 처음부터 매 관절을 제어하는 것이 아니라 공간 기억·상태·센서 관측을 보고 이미 구현한 스킬을 고르게 한다.

<figure class="diagram">
<div class="flow">
<div class="step">
<strong>01</strong>RGB 영상·LiDAR와 자기 자세
</div>
<div class="step">
<strong>02</strong>탐색 → 기하 지도 + scene memory
</div>
<div class="step">
<strong>03</strong>VLM이 목표·스킬 선택
</div>
<div class="step">
<strong>04</strong>pick/place/navigation 등 로컬 스킬
</div>
<div class="step">
<strong>05</strong>실행 결과·재계획
</div>
</div>
<figcaption>설명용 재구성 · 왼쪽에서 오른쪽 / 모바일에서는 위에서 아래로 읽기</figcaption>
</figure>

[Fig. 2 실제 아키텍처](https://arxiv.org/html/2612.36163v1#S1.F2)의 읽는 순서: scene context와 observation → VLM → 스킬과 target → 실행 결과를 다시 입력. [Fig. 3~4](https://arxiv.org/html/2612.36163v1#S3.F3)는 탐색 영상과 LiDAR로 환경을 재구성하고 실제 카메라 영상과 시뮬레이션 시점을 맞춰 비교한다. [Fig. 5](https://arxiv.org/html/2612.36163v1#S3.F5)는 G1의 구체적인 픽업 동작 및 공간 목표를 보여 준다. 원문은 비독점 배포 라이선스이므로 그림을 복사하지 않고 직접 연결한다.

### 데이터와 결과

25개의 3-object 작업을 20개 BEHAVIOR-1K 장면에서 평가했다. Fig. 6은 서로 다른 방과 물체를 보여 주며 Fig. 7의 ablation은 이 작업에서 지도와 의미 기억을 함께 제공하는 이유를 보여 준다.

| Fig. 7, 25개 sim tasks, Opus 5.5   |            결과 |
|------------------------------------|----------------:|
| 맵+scene memory                    |     19/25 (76%) |
| 둘 중 하나 또는 둘 다 없음         | 최대 3/25 (12%) |
| 두 정보 모두 있을 때만 성공        |           15/25 |
| 전체 스킬 호출 도구 사용 횟수 평균 |            16.7 |

| Table III: 독립 스킬 | Simulation | 실제 G1 |
|----------------------|-----------:|--------:|
| Pick                 |      36/39 |   18/21 |
| Place                |      38/39 |   18/21 |
| Navigation 위치 오차 |    17.3 cm | 12.1 cm |

전체 임무 성공과 독립 스킬 검사는 다른 분모다. Table II의 별도 새 물체 다단계 30회에서는 HomeBody 11/30, 비교 VLM+Ψ0 0/30. 개별 수행 능력과 여러 단계의 조합 일반화 차이를 볼 수 있다. 실제 G1은 대표 연속 작업 [Fig. 10](https://arxiv.org/html/2612.36163v1#S4.F10)도 시연하지만 실제 모든 작업을 일반화한 성공률이 아니다.

### 의미: 상위 판단과 하위 실행의 경계

System 2 역할을 갖는 VLM은 판단을 하고, System 1과 0에 해당하는 reusable skills 및 로컬 controller가 행동을 만든다고 볼 수 있다(우리의 해석이지 논문의 시스템 0/1/2 공식 명칭은 아님). Table I의 고성능 VLM도 평균 응답 시간이 수 초~수십 초여서 실시간 제어기와 동급으로 생각하면 안 된다. 폐쇄망에서 외부 API 의존 없이 같은 모델/지도 구축이 가능한지도 별도 확인이 필요하다.

**실험:** 동일 장면과 다섯 가지 중간 작업을 주고 1) 현재 센서만 2) 좌표 맵만 3) 의미 기억만 4) 둘 다 비교. 성공률·스킬 호출 수·복구 횟수·잘못된 target 선택을 측정한다. 실행 권한이 없는 읽기 전용 오프라인 상태에서 먼저 평가한다.

이해 확인 · 왜 semantic memory 하나로 충분하지 않을까?

이전 영상에서 물건의 의미와 위치 단서를 기억해도 설비까지 이동 가능한 기하 경로 및 좌표 검증은 별개다.

</div>

<div class="section card">

## 4. YanLing \| 영상으로부터 접촉을 가르치고, 상태를 확인한 후 다음 단계로

<div class="rl-source-mini">

**원전 · YanLing**  
<a href="https://arxiv.org/pdf/2612.41243v1#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

[원문](https://arxiv.org/html/2612.41243v1) · 선정 논문. 원문 12/24 공개. MimicNow는 많은 기존 참조 궤적의 효율적 추종에 초점이 있고 여기서는 영상·문장으로부터 재사용 가능한 접촉 작업을 구성한다.

<figure class="sourcefig">
<a href="https://arxiv.org/html/2612.41243v1#S0.F1" title="원문 Figure"></a>
<figcaption>Fig. 1. 사람의 손·발 동작, 시뮬레이션 로봇, 실제 G1을 나란히 보여 준다. 동일 접촉 이벤트가 서로 다른 신체 형상에서도 유지되어야 한다.<br />
<a href="https://arxiv.org/html/2612.41243v1#S0.F1">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2612.41243 (크기 및 압축 조정)</figcaption>
</figure>

<figure class="sourcefig">
<a href="https://arxiv.org/html/2612.41243v1#S3.F2" title="원문 Figure"></a>
<figcaption>Fig. 2. 언어로 데모 검색/생성 → 인체와 물체 4D 재구성 → G1 접촉 재배치 → 데이터 증강 → 학습 정책의 실행.<br />
<a href="https://arxiv.org/html/2612.41243v1#S3.F2">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2612.41243 (크기 및 압축 조정)</figcaption>
</figure>

<figure class="diagram">
<div class="flow">
<div class="step">
<strong>01</strong>작업 문장 + 사람 영상
</div>
<div class="step">
<strong>02</strong>몸·손·물체 pose와 contact anchor
</div>
<div class="step">
<strong>03</strong>robot morphology에 맞춰 retarget·증강
</div>
<div class="step">
<strong>04</strong>object-conditioned dynamics + actor
</div>
<div class="step">
<strong>05</strong>관측과 접촉 조건의 폐루프 제어
</div>
</div>
<figcaption>설명용 재구성 · 왼쪽에서 오른쪽 / 모바일에서는 위에서 아래로 읽기</figcaption>
</figure>

“페달을 밟고 뚜껑을 연 뒤 종이를 놓는다”를 예로 들자. 사람과 로봇의 다리 길이나 관절 범위는 다르지만 페달 표면의 어느 점을 누르고 언제 손을 펴야 하는지는 같은 물체 기준으로 표현할 수 있다. Contact anchor는 물체 좌표계의 위치·상대 동작과 유효 구간을 정의한다. 사람 joint command를 복사하는 게 아니라 작업을 다른 신체 구조로 다시 푼다.

<figure class="sourcefig">
<a href="https://arxiv.org/html/2612.41243v1#S3.F4" title="원문 Figure"></a>
<figcaption>Fig. 4. 접촉 구간을 표시한 인간 관측을 로봇의 도달 자세·손가락·지지 조건으로 재구성한다. 접촉과 전체 균형이 함께 필요하다.<br />
<a href="https://arxiv.org/html/2612.41243v1#S3.F4">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2612.41243 (크기 및 압축 조정)</figcaption>
</figure>

<figure class="sourcefig">
<a href="https://arxiv.org/html/2612.41243v1#S3.F6" title="원문 Figure"></a>
<figcaption>Fig. 6. 기존 actor에 움직이는 물체의 상태를 조건으로 추가해 행동을 갱신한다. 물리 simulator rollout으로 dynamics와 정책을 훈련한다.<br />
<a href="https://arxiv.org/html/2612.41243v1#S3.F6">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2612.41243 (크기 및 압축 조정)</figcaption>
</figure>

### 실제 접촉 실험을 읽기

<figure class="sourcefig">
<a href="https://arxiv.org/html/2612.41243v1#S4.F10" title="원문 Figure"></a>
<figcaption>Fig. 10. 51개 참조 각각에 네 방향 4cm 위치 변화, 동일 reference motion으로 비교. y축 peak lid angle, 1 rad 넘는 경우를 기준으로 한다.<br />
<a href="https://arxiv.org/html/2612.41243v1#S4.F10">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2612.41243 (크기 및 압축 조정)</figcaption>
</figure>

| Fig. 10, 204개 시뮬레이션에서 최대 뚜껑각 \>1 rad |            성공 |
|---------------------------------------------------|----------------:|
| 물체 feedback 제거한 actor                        |  44/204 (21.6%) |
| 물체 feedback 사용                                | 200/204 (98.0%) |

훈련 위치 jitter는 축별 ±2.5cm. 4cm 이동 평가에서는 물체를 관측하면서 몸을 조정하는 것이 유효했다. 이 성공 정의는 뚜껑이 충분히 열린 것, 즉 종이가 실제로 버려진 임무 완료와 다르다.

| Table 13, 실제 G1, 각 10회 | 성공 |
|----------------------------|-----:|
| 냉장고 문 열기             | 6/10 |
| 캔 꺼내기                  | 4/10 |
| 종이 넣기                  | 7/10 |

<figure class="sourcefig">
<a href="https://arxiv.org/html/2612.41243v1#S5.F14" title="원문 Figure"></a>
<figcaption>Fig. 14. simulator와 G1의 대표 접촉 순서. 문 회전, 선반 이탈, 페달→뚜껑→손 펴기의 이벤트를 시간 축으로 비교한다.<br />
<a href="https://arxiv.org/html/2612.41243v1#S5.F14">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2612.41243 (크기 및 압축 조정)</figcaption>
</figure>

### 핵심 인사이트: 명령 완료 ≠ 물리 상태 확인

| Table 11, 동일 51-start replay | 인터록 없음 손 열림 |           인터록 있음 손 열림 |
|--------------------------------|--------------------:|------------------------------:|
| 뚜껑 막힘                      |               51/51 |                          0/51 |
| 뚜껑 자유                      |               51/51 | 50/51 (뚜껑 열리는 50회 모두) |

손을 펴라는 명령을 냈고 controller가 정상 응답했더라도 뚜껑이 실제로 열렸는지는 다른 질문이다. 원문 release interlock은 예정 release 시점 이후 최근 3개 lid angle을 검사한다. 이것은 특정 시뮬레이션 검증이고 센서 장애를 포괄하는 안전 인증은 아니다.

<figure class="sourcefig">
<a href="https://arxiv.org/html/2612.41243v1#S5.F13" title="원문 Figure"></a>
<figcaption>Fig. 13. 실물 피드백 센서와 모델의 연결도. 제어 주기와 sensor measurement age를 각각 기록한다.<br />
<a href="https://arxiv.org/html/2612.41243v1#S5.F13">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2612.41243 (크기 및 압축 조정)</figcaption>
</figure>

| 실측 중앙값            |     시간 |
|------------------------|---------:|
| 제어 interval          | 19.95 ms |
| pedal 정보 사용 시 age |   178 ms |
| lid 정보 사용 시 age   |   189 ms |

Table 22에서 gate가 켜진 상태로 동일 51개 시뮬레이션 시작을 비교하면 fresh hinge와 측정 지연 재생 모두 lid·hand opening 50/51이지만, 전체 완료는 35/51→31/51이다. 가장 빠른 loop도 오래된 데이터로 의사결정을 할 수 있다. 이 51개는 훈련/선택에 사용된 reference replay로 독립 일반화를 입증하지 않는다.

<div class="detail">

### 상세: 현장에 가르칠 것은 관절 궤적만이 아니다

합성 2단계 작업에서 정상 확인 / 기구 막힘인데 ACK 수신 / 지연된 측정 / 동일 stale 측정 반복 / 확인 누락을 replay하고, 명령 ID·ACK·센서 취득 시각/sequence·판단에서 사용한 시각·물리 이벤트 순서·최종 결과를 각각 기록한다. 잘못된 조기 전이뿐 아니라 과도한 보류와 시간 비용도 측정한다. 논문 임계값을 실제 설비에 그대로 복사하지 않는다. 모델은 목표 선택/예측/스킬 보완을 하고 실제 승인·안전 장치는 독립적으로 유지한다.

이해 확인 · 19.95ms 제어 주기가 있으면 20ms 안의 최신 센서를 쓰는 것인가?

아니다. 이 장치에선 뚜껑 센서 정보가 사용될 때 이미 중앙값 189ms 오래된 측정이었다.

</div>

</div>

<div class="section card">

## 5. JevBot \| 텍스트로 생각하지 않고 다음 Keyframe을 고른다

<div class="rl-source-mini">

**원전 · JevBot**  
<a href="https://arxiv.org/pdf/2612.38446#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

**연결해서 읽기**<a href="Jev.html#vev" class="shelf-inline">Jev 계열 선행연구 ↗</a>

[원문](https://arxiv.org/html/2612.38446v1) · [HF 12/24](https://huggingface.co/papers/2612.38446) · [코드](https://github.com/AIGeeksGroup/JevBot). 12/23 공개.

### 구조와 입력 예시

기존 robot-use agent는 매 단계 카메라 이미지를 읽고 긴 추론 텍스트를 생성한 뒤 좌표를 출력할 수 있다. JevBot은 이미지 네 장, 로봇 측정 상태, 최근 keyframe 3개, 작업 질문을 넣고 Matilda 계열 decision model에서 8가지 범주형 질문을 한 번의 forward pass로 답한다.

<figure class="diagram">
<div class="flow">
<div class="step">
<strong>01</strong>4 views · measured pose · last 3 keyframes · instruction
</div>
<div class="step">
<strong>02</strong>decision model 1 forward
</div>
<div class="step">
<strong>03</strong>x/y/z/roll/pitch/yaw/gripper/collision flag
</div>
<div class="step">
<strong>04</strong>별도 motion planner·controller
</div>
<div class="step">
<strong>05</strong>다음 측정
</div>
</div>
<figcaption>설명용 재구성 · 왼쪽에서 오른쪽 / 모바일에서는 위에서 아래로 읽기</figcaption>
</figure>

[Fig. 2](https://arxiv.org/html/2612.38446v1#S0.F2) 각 행은 다음 keyframe 변수의 bin 확률이다(예: x 위치 200 bins, 일부만 그림에 표시). 명령 토큰을 순차적으로 길게 생성하지 않는 과정이 직관적으로 나타난다. [Fig. 3](https://arxiv.org/html/2612.38446v1#S2.F3)은 demonstration keyframe supervised learning 뒤 simulator rollout의 성공/실패 보상으로 RURL을 수행하는 구조. 논문 구현의 collision-ignore 선택지는 실제 산업 배치에서는 채택할 권한이 아니다. 그림 재사용 조건이 비상업 CC BY-NC-SA여서 링크와 독자적 설명용 도식을 사용한다.

예시(설명용): “물체를 가까운 받침에 놓아라” → 현 좌표와 카메라를 기반으로 x=5cm bin, y=-2cm bin, z=10cm bin, 각도 3개, gripper 유지, 충돌 회피 조건을 선택 → planner가 실행 가능한 경로를 검증 → 새 snapshot. 구체 수치는 논문 실측이 아니다.

| Table 6, A800 median, simulator/planning 제외 | 생성 tokens/round | 초/round |
|-----------------------------------------------|------------------:|---------:|
| PEAR xhigh                                    |              2445 |      217 |
| PEAR low                                      |               618 |     54.5 |
| Fast-RUA                                      |                54 |     8.21 |
| JevBot                                        |                 0 |    0.331 |

RLBench-18 성공은 supervised 53.6%, RURL 후 59.1%. 실물 RM75용 디지털 트윈의 합성 데모 6,240개로 적응했으며 물리 training data 없이 100/120회의 실제 시험 성공(큐브 24, 당근 26, 바나나 22, 고추 28, 각각 30회). [Fig. 5 장면](https://arxiv.org/html/2612.38446v1#S4.F5)과 성공/실패 사례를 확인한다. 0.331초는 결정 모델의 실행 시간이지 전체 동작 latency가 아니다; 일부 다른 3D keyframe 모델은 더 빠르다(Table 7). 새로운 설비와 모든 작업에 곧바로 쓸 수 있다는 뜻도 아니다.

**실험:** 자유 텍스트 명령형, 고정 선택식 다음 작업 목표, 기존 규칙 기반 판단을 같은 합성 입력으로 비교. 작업 선택 precision, illegal proposal 비율, supervisor reject/defer 비용, 목표 결정 p95를 별도로 기록. 스킬과 PLC 경계를 명확하게, 거부 가능한 bounded target만 출력하도록 설계한다.

이해 확인 · 8가지 선택으로 controller가 없어지는가?

아니오. 예측 keyframe을 실행할 별도 planner/controller가 필요하다.

</div>

<div class="section card">

## 6. SwiftWAM \| 현재 관측은 최신, 시각적 계획은 이전 것일 수 있다

<div class="rl-source-mini">

**원전 · SwiftWAM**  
<a href="https://arxiv.org/pdf/2612.29342#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

[원문](https://arxiv.org/html/2612.29342v1) · [HF 12/22](https://huggingface.co/papers/2612.29342). 원문 12/17.

### 멀리 보는 계획을 매 step 다시 계산하는 비용

가까운 미래는 밀집해서 예측하고 먼 미래는 듬성듬성 예측하면 당장 필요한 동작과 장기적인 계획의 계산량을 분리할 수 있다. SwiftWAM은 frozen feature encoder를 사용해 미래 visual latent를 예측하고, 작은 inverse dynamics model(IDM)이 현재 상태와 가까운 계획에서 행동을 만든다. IDM은 언어 없이 시각적 계획과 손목 관측 등으로 움직임을 결정하고, 언어는 WM 계획에 반영된다.

<figure class="diagram">
<div class="flow">
<div class="step">
<strong>01</strong>최근 관측·언어
</div>
<div class="step">
<strong>02</strong>World model: 근미래 +1…+8 / 먼 +16…+64
</div>
<div class="step">
<strong>03</strong>cached near-term plan
</div>
<div class="step">
<strong>04</strong>현재 관측 + 빠른 flow IDM
</div>
<div class="step">
<strong>05</strong>action
</div>
</div>
<figcaption>설명용 재구성 · 왼쪽에서 오른쪽 / 모바일에서는 위에서 아래로 읽기</figcaption>
</figure>

[Fig. 2](https://arxiv.org/html/2612.29342v1#S3.F2) (a) future feature 추론과 action expert, (b) rolling noise schedule로 horizon마다 정보 갱신, (c) async에서 WM과 IDM의 실행 시간을 겹치게 하는 방식이다. 동기 방식은 매 결정마다 WM이 끝나길 기다리고, 비동기는 기존 plan을 활용해 현재 관측으로 IDM이 행동을 생성한다. 다음 plan이 언제 계산됐는지 별도로 알아야 한다.

| Table 5, RTX4090 B=1, p50 frame-to-action request | 실행 설정                    |   ms |
|---------------------------------------------------|------------------------------|-----:|
| 0.89B Async                                       | BF16, 3 IDM, 4-step /7.5Hz   | 51.8 |
| 0.63B Async                                       | FP8+compile, 2-step /15Hz    | 13.3 |
| 0.63B Async                                       | TRT FP8, dedup, 1-step /30Hz |  7.5 |

[Fig. 4](https://arxiv.org/html/2612.29342v1#S4.F4)의 COBOT MAGIC 양팔 실제 실험은 세 가지 다단계 작업과 동적으로 목표가 바뀌는 예다. 시험 총 69회, 조건별 7~32회. 빠른 결정 latency는 실제 로봇 전체 센서 획득→명령 적용 시간, plan age 또는 actuator 응답 시간과 같지 않다. 실험에 FP8·컴파일·TensorRT 및 액션 처리 방식이 같이 변하므로 30Hz가 단순한 모델 크기 감소 효과만은 아니다. 재현 시 GPU 및 모델 의존성과 전체 파이프라인을 확인해야 한다.

<div class="detail">

### 상세: 오래된 계획과 새 관측을 조합할 때

예: t=0에 계획을 만들어 물체 A를 향해 가다가 t=100ms에 A 위치가 바뀌었다. IDM은 t=100ms 관측으로 이전 계획을 따라가는 대신 다음 plan 계산을 기다려야 할 수도 있다. 근미래 latent의 품질/갱신 조건이 중요하다. 원 논문의 Fig. 7와 oracle future ablation은 visual planning 성능 병목을 설명한다. 공개 저장소만으로 모든 훈련 pipeline 재현 가능 여부는 확정하지 않았다.

**실험:** 합성 입력에서 같은 동작 모듈에 plan update 5Hz/10Hz, state 20Hz, 인위 delay와 stale plan을 넣고 decision latency, plan age, 잘못된 action proposal, 복구 시간을 본다. 빠른 모델 출력만 측정하면 안 된다.

이해 확인 · 7.5ms마다 새 세계모델 계획을 만들었다는 의미인가?

아니다. 비동기 decision 경로를 측정한 p50 지연으로, world model 계획 갱신 시간과 구분한다.

</div>

</div>

<div class="section card">

## 7. Hidden Positives \| 정답이 하나가 아닐 때 평가가 왜곡된다

<div class="rl-source-mini">

**원전 · Hidden Positives**  
<a href="https://arxiv.org/pdf/2612.33656#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

[원문](https://arxiv.org/html/2612.33656v1) · [HF 논문](https://huggingface.co/papers/2612.33656). HF 12/22, 원문 12/20. 주제 밖이지만 평가 방법의 인사이트가 직접적이다.

검색 모델이 “문자열에서 날짜를 만드는 코드”를 찾을 때 두 함수 모두 적절해도 데이터셋에 하나만 정답이라고 붙어 있으면 다른 함수는 오답으로 처벌받는다. [Table 4](https://arxiv.org/html/2612.33656v1#S2.T4)의 파이썬 날짜 변환 예는 서로 다른 구현이 같은 질문을 해결할 수 있다는 관찰이다.

<figure class="diagram">
<div class="flow">
<div class="step">
<strong>01</strong>11,861 기존 query-code 쌍
</div>
<div class="step">
<strong>02</strong>기존 라벨과 모델 판정 비교
</div>
<div class="step">
<strong>03</strong>0→1 불일치 1,543개
</div>
<div class="step">
<strong>04</strong>사람 검토 1,437개 적합
</div>
<div class="step">
<strong>05</strong>정답 라벨 보완·평가
</div>
</div>
<figcaption>설명용 재구성 · 왼쪽에서 오른쪽 / 모바일에서는 위에서 아래로 읽기</figcaption>
</figure>

| Table 3, 기존 0/GPT 1인 1,543개 검사 |     적합 확인 |
|--------------------------------------|--------------:|
| Qwen3-32B                            | 1,291 (83.7%) |
| Claude Opus 4.6                      | 1,424 (92.3%) |
| 사람 검토                            | 1,437 (93.1%) |

이 93.1%는 모든 GPT 판정 정확도가 아니다. 기존 negative였는데 GPT가 positive라고 한 불일치 집단에 대한 수작업 audit 결과다. 원문 Table 1과 3의 분모를 구분하자. 실제 정답 집합 전부가 완전에 가깝다는 보장도 아니다.

**우리 문제와 연결:** 여러 개의 안전한 placement pose가 있다면 가장 이상적인 pose 하나와의 distance만 평가하면 합리적인 다른 해를 틀렸다고 할 수 있다. 합성 장면에 서로 멀리 떨어진 안전 후보 두 곳을 만들고 ① single ground truth pose distance ② 물리 simulator의 상태/충돌/정착 기준으로 success set ③ 위험별 ranking regret 비교. 사람/독립 simulator가 정한 판정 조건으로 숨은 정답을 검토하며 모델이 스스로 정답을 정의하지 않게 해야 한다.

이해 확인 · 93.1%가 전체 test set의 정확도인가?

아니다. 불일치로 선별한 1,543개만 사람이 다시 평가한 결과다.

</div>

<div class="section card">

## 8. 기술 특집 \| Looped Transformer: 층을 더 저장하는 대신 같은 층을 다시 계산

**연결해서 읽기**<a href="QKV.html" class="shelf-inline">QKV 입문 ↗</a>

관련 개념. 이번 주 HF 신간이 아닌 선행 기술 특집. [Inkling 2 Mini 공식 기술 보고 2026.11.20](https://thinkingmachines.ai/news/inkling-2-mini/) · [Universal Transformers (ICLR 2019)](https://arxiv.org/abs/1807.03819) · [Hopping Too Late (EMNLP 2024)](https://arxiv.org/html/2406.12775v1) · [Reasoning with Latent Thoughts (ICLR 2025)](https://arxiv.org/html/2502.17416v1)

### 우리가 이해한 Transformer와 무엇이 달라졌나

기존 LLM에서 토큰 입력 → 여러 층에서 QKV를 만들고 서로 attention → 표현을 개선 → 마지막 벡터로 LM head 예측. 보통 층마다 각자의 학습된 파라미터가 있다. Looped Transformer는 같은 블록을 여러 번 통과하며 표현을 개선한다. 오토리그레시브 토큰 생성(새 토큰 추가)과 깊이 방향의 반복 계산을 구분하자.

<figure class="diagram">
<div class="flow">
<div class="step">
<strong>01</strong>토큰 embedding
</div>
<div class="step">
<strong>02</strong>앞 6층
</div>
<div class="step">
<strong>03</strong>중앙 12층 · 1회
</div>
<div class="step">
<strong>04</strong>같은 중앙 12층 · 2회
</div>
<div class="step">
<strong>05</strong>같은 중앙 12층 · 3회
</div>
<div class="step">
<strong>06</strong>뒤 6층 → LM Head
</div>
</div>
<figcaption>설명용 재구성 · 왼쪽에서 오른쪽 / 모바일에서는 위에서 아래로 읽기</figcaption>
</figure>

Inkling 2 Mini는 6 prelude + 12 middle + 6 tail, 저장된 고유 층 24, middle을 3회 적용해 토큰당 48번 layer application이다. 반복 사이에는 이전 중앙 표현 및 prelude 입력을 attention residual과 learned gate로 연결한다. 그냥 동일한 입력을 똑같이 세 번 처리하는 구조가 아니다. 별도 variable-loop research model은 pass 수를 달리하는 실험용이며 제품 모델은 고정 3 pass.

<div class="loop">

**12개 중앙층 공유**

<div class="looprow">

pass 1pass 2pass 3

</div>

동일 W, 다른 hidden state: x₁ → x₂ → x₃ → x₄

24개 물리층, 48회 계산. 가중치 ≠ 계산 ≠ KV cache.

</div>

| 항목            | 서로 다른 48층 (가상) | 6+12×3+6 (실제 3-pass 구조)          |
|-----------------|-----------------------|--------------------------------------|
| 고유 층 수      | 48                    | 24                                   |
| layer 적용 횟수 | 48                    | 48                                   |
| 가중치 저장     | 48개 층               | 24개 층 (층 크기/구조 동일 가정)     |
| compute·지연    | 48회 계산             | 48회 계산 + 연결 등                  |
| KV-cache        | 각 계산 층·이력       | pass별 hidden이 다름; 자동 공유 아님 |

예를 들어 같은 W_K를 써도 첫 번째 block 입력 x₁과 다음 pass의 x₂는 다르다. K₁=x₁W_K, K₂=x₂W_K다. V도 동일 논리. 가중치 백업은 줄어도 대화 토큰별 각 pass의 KV-cache를 어떻게 관리하는지는 구현에 따라 달라진다. 이것을 이전에 공부한 causal KV-cache 재사용과 혼동하면 안 된다. 26.4B total·3.4B active MoE라는 모델 크기도 3-pass weight activations/token 5.4B와 별개. ~20GB 경량 run은 expert pruning/저비트 양자화가 추가된 MacBook Pro M5 Pro 48GB 데모로, 반복 구조만의 효과가 아니다.

### 왜 반복하면 추론에 이점이 생길까?

<figure class="sourcefig">
<a href="https://arxiv.org/html/2406.12775v1#S1.F1" title="원문 Figure"></a>
<figcaption>Hopping Too Late Fig. 1. 먼저 중간 개체를 찾아야 다음 질문을 해결하는 다단계 추론에서 첫 hop이 뒤늦게 표현되면 남은 층의 계산이 부족할 수 있다는 발견.<br />
<a href="https://arxiv.org/html/2406.12775v1#S1.F1">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2406.12775 (크기 및 압축 조정)</figcaption>
</figure>

예시: A→B→C 매핑을 읽고 A의 최종 연결을 찾는다. 첫 계산에서 A→B, 다음 계산에서 B→C를 찾아갈 수 있다. 사람에게 받은 답안을 다시 보여주지 않고 숨은 표현을 추가 계산하는 것이다. EMNLP 논문 Table 4는 잘못 답했던 문제에서 질문별 적합한 source-target 층 back-patching을 찾으면 모델과 token 위치에 따라 약 32~58%가 해결됐음을 보인다(v1 Table 4 기준). 이는 선택된 개입으로 효과를 분석한 것이지 배포 가능한 자동 loop 성공률이 아니다.

<figure class="sourcefig">
<a href="https://arxiv.org/html/2502.17416v1#S1.F1" title="원문 Figure"></a>
<figcaption>Reasoning with Latent Thoughts Fig. 1. 일반 층 적층과 같은 weight block 반복 및 중간 층 반복 비교.<br />
<a href="https://arxiv.org/html/2502.17416v1#S1.F1">원문 그림 열기</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 출처: arXiv:2502.17416 (크기 및 압축 조정)</figcaption>
</figure>

| Reasoning with Latent Thoughts Table 3 | 24고유층 | 12고유층 ×2 |
|----------------------------------------|---------:|------------:|
| Pile 검증 perplexity (낮을수록 좋음)   |     7.40 |        7.90 |
| closed-book QA                         |     11.2 |         9.3 |
| math word problems                     |     29.3 |        34.3 |
| reasoning primitives                   |     47.5 |        51.2 |

같은 nominal 24층 FLOPs 비교에서 반복 모델의 수학과 문맥 추론 성능이 향상되고 암기 질문은 떨어진다. 모든 benchmark가 개선되지는 않는다. Universal Transformer는 더 오래된 방식으로 깊이 방향 recurrence와 시퀀스 위치별 adaptive halting을 제안했다. [Fig. 1~3](https://arxiv.org/html/1807.03819v1)에서 각 입력 위치가 필요한 만큼 표현을 수정하는 개념을 본다.

### Inkling의 실제 연구 결과

[공식 No-CoT 및 N-Hop Lookup 그래프](https://thinkingmachines.ai/news/inkling-2-mini/#looping)에서 5지선다 구간은 임의 추측 20%. variable-loop 모델은 더 많은 pass에서 더 긴 연결을 잘 따라가지만 일반 과제에서는 증가분이 포화되고 암기 QA는 거의 같다. 1-pass에서 3-pass로 no-CoT 50% horizon 16→37 human seconds. 이는 사람이 해당 문제를 푸는 시간으로 문제 난도를 나타낸 것이지 모델의 latency 16→37초가 아니다. 4-hop 특정 수치는 원문 그래프 데이터에서 정밀 추출하지 않아 적지 않았다.

### 실용적 연구 가설

연산 자원이 제한된 환경에서 거대한 VLM을 억지로 구동하기보다 작은 shared block의 추론 계산을 가변적으로 쓰는 방식 가능성을 공부하자. 단, 기존 VLM을 사후에 임의 반복한다고 동일 효과가 보장되지 않고 반복 구조에 맞춘 학습과 측정이 필요하다. 1/3/5 pass에 대해 동일 관측·후보로 정답률/불확실 후보에서의 품질, GPU peak memory, p50/p95 지연, KV 사용량을 비교. 저수준 빠른 제어에는 별도 확정된 시간 예산을 유지.

이해 확인 · 파라미터를 절반으로 줄이면 inference 시간과 KV-cache도 절반이 되는가?

아니다. 동일 weight를 더 많이 적용할 수 있고 각 pass에서 hidden과 K/V가 달라질 수 있다. 모델 파일, 활성화, 캐시, 실제 compute는 독립적으로 측정해야 한다.

</div>

<div class="section card">

## 9. 세미나 결론 \| 다음 연구에 가져올 것

| 연구               | 직접 가져올 개념                | 우리 쪽에서 검증할 한 가지                       |
|--------------------|---------------------------------|--------------------------------------------------|
| MimicNow           | 실패 후보에 학습 자원 집중      | 같은 예산에서 실제 실패 발견/분                  |
| WAM vs VLA         | 미래 상태 supervision의 효과    | 동일 action head에서 안정/충돌 성공 및 추론 지연 |
| HomeBody           | 기하 지도와 의미 기억의 분리    | 정보 종류 ablation                               |
| YanLing            | 접촉 이벤트와 상태 확인         | ACK와 물리 상태 전이 분리                        |
| JevBot             | 다음 상태를 선택형으로 제안     | 목표 후보 품질과 거부 가능성                     |
| SwiftWAM           | 계획과 빠른 제어 갱신 속도 분리 | 관측/plan age 및 action latency                  |
| Hidden Positives   | 복수의 타당한 정답              | 실행 검증 가능한 success set                     |
| Looped Transformer | 파라미터 공유 + 추가 계산       | 메모리/추론 품질/시간 tradeoff                   |

**추천 순서:** 먼저 상태와 성공/실패 사건을 정의하고 규칙+검증으로 기본 문제를 풀어 본다. 그 후 실패에 집중해서 배우고, 월드모델이 추가로 해결하는 실제 실패가 있는지 비교한다. 최상위 에이전트 추론이 좋아지는 것과 실제 장비 안전·승인 권한은 같은 문제가 아니다. 산업 현장의 사양, 고유 로그·코드·설비 자료는 본 공개 논문 기반 자료에 포함하지 않았다.

이번 주 추가 후보: [Delta3R](https://arxiv.org/html/2612.31363v1) (RGB 3D streaming memory, LiDAR 직접 입력 아님), [WorldRUA](https://arxiv.org/html/2612.38306v1) (지속 3D 모델로 행동 rehearsal), [EmbodiGrade](https://arxiv.org/html/2612.34004v1) (sim-real 모델 평가 순위). 향후 필요한 주제의 후속 자료 후보, 이번 8장 상세 해설과 구분.

자료 표 및 그림은 각 원문의 명시된 조건을 다시 확인했다. CC BY 4.0 논문 그림은 출처 링크를 붙여 크기/압축만 조정한 원본을 사용했으며 비독점 배포나 용도 제한 라이선스인 논문 그림은 직접 링크 및 설명용 재구성으로 제공한다. 연구 해석과 합성 실험 예시는 저자의 결론이 아니라 적용 가설이며 본 리포트에서 새 실험을 수행한 것은 아니다.

</div>

2026.12.28 · 공개 연구 기반 개인 학습 자료

</div>

<div id="shelf-tech-lab" class="section">

<div class="ey">

TECHNICAL LAB · 계산을 직접 따라가기

</div>

## 프레임 지연·정책 호출 주기·제어 주기는 다르다

<div class="math">

f = 1000 / Δt (Δt: ms)

</div>

Δt: 한 경로의 지연 시간(ms) · f: 순수 직렬 호출 처리율의 산술 상한(Hz). 실제 장치의 센서 대기, 스케줄링, 통신, 제어기 갱신은 별도다. 논문 측정값이 아닌 설명용 계산이다.

가상 단일 호출 지연 (ms) · <span id="shelf-lab-value">20</span>

<div id="shelf-lab-output" class="lab-output" aria-live="polite">

</div>

의사코드 · 계산과 검증 절차

    1. 슬라이더에서 합성 입력 v를 읽는다.
    2. 위 수식과 고정된 정의로 결과를 계산한다.
    3. 입력을 바꿔 어떤 항이 변하고 어떤 항이 고정되는지 확인한다.

실제 학습 모델을 호출하지 않는 교육용 수치 계산이다.

수식·입력·결과는 원리를 설명하기 위한 합성 예제이며 논문 성능이나 실제 장치의 동작을 재현하지 않는다.

</div>

**다음에 연결해서 읽을 자료**<a href="Weekly-01.html" class="shelf-inline">월요 논문 세미나 01 ↗</a><a href="Jev.html" class="shelf-inline">Jev 계열 선행연구 ↗</a><a href="Vision-to-Action-8h.html" class="shelf-inline">시각에서 행동까지 · 8시간 워크북 ↗</a><a href="MotionLM.html" class="shelf-inline">MotionLM · 다중 미래 궤적 ↗</a>

<div class="shelf-copyright">

공개 연구 기반 교육자료. 논문의 원문 도판(허가된 CC BY 4.0)은 본문에 출처·변경 사항을 표시했으며 [라이선스 원문](https://creativecommons.org/licenses/by/4.0/)을 따른다. 원문과 자체 재구성 도식 및 가상 예제는 구별된다. 해당 자료는 실제 산업 프로젝트의 구현·실험 결과가 아니다.  
[연구 서재 홈](../index.html)

</div>
