# 월요 논문 세미나 01

[HTML 교재](Weekly-01.html) · [연구 서재](../index.html)

<div id="rl-overview">

<div class="rl-kicker">

RESEARCH NOTES · 주간 논문 · ALPAMAYO-STYLE

</div>

# 월요 논문 세미나 01

2026-12-21 · 그림 중심 읽기 / 수식과 의사코드 / 상세 모드

<div class="rl-question">

핵심 질문 · 상위 Planner가 하위 Actor에게 넘겨야 하는 정보의 표현은 무엇인가?

</div>

## 01 · 원전부터 확인하기

<div class="rl-source-list">

<div class="rl-paper-card rl-hascover">

<a href="https://arxiv.org/pdf/2612.23105v1#page=1" class="rl-cover-link" target="_blank" rel="noopener"></a>

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**What Should a Planner Tell an Action Model?**

원문 PDF 첫 페이지 · CC BY 4.0 · 크기/압축 조정

<a href="https://arxiv.org/pdf/2612.23105v1#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">라이선스</a> · [본문 해설 ↓](#p1)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**From My Robot to Yours: OpenSauce**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2612.17072v2#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#p2)

</div>

</div>

<div class="rl-paper-card rl-hascover">

<a href="https://arxiv.org/pdf/2612.17541v2#page=1" class="rl-cover-link" target="_blank" rel="noopener"></a>

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners**

원문 PDF 첫 페이지 · CC BY 4.0 · 크기/압축 조정

<a href="https://arxiv.org/pdf/2612.17541v2#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">라이선스</a> · [본문 해설 ↓](#p3)

</div>

</div>

</div>

나머지 원전 2편 보기

<div class="rl-source-list">

<div class="rl-paper-card rl-hascover">

<a href="https://arxiv.org/pdf/2612.22942v1#page=1" class="rl-cover-link" target="_blank" rel="noopener"></a>

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Track Action Model**

원문 PDF 첫 페이지 · CC BY 4.0 · 크기/압축 조정

<a href="https://arxiv.org/pdf/2612.22942v1#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">라이선스</a> · [본문 해설 ↓](#p4)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Cheap to Adapt, Easy to Attack**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2612.16507v1#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#p5)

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

Fig.1 · 전체 시스템과 4종 맥락

원문과 비교하며 각 모듈의 연결 순서를 읽는다. 공식 그림·출처·실험의 상세 해설은 아래 본문을 참조.

</div>

</div>

<div class="rl-flow" aria-label="설명용 데이터 흐름">

<div>

**상태관측**<span class="small">이미지·피드백</span>

</div>

<div>

**Planner**<span class="small">목표/맥락</span>

</div>

<div>

**Actor**<span class="small">행동 후보/시퀀스</span>

</div>

<div>

**평가**<span class="small">실행권한과 오류 구분</span>

</div>

</div>

설명용 구조도. 실제 논문 파라미터·입력 조건·학습 방법은 각 원문과 본문을 참고한다.

## 03 · 기술 심화 \| 수식과 텐서 흐름

<div class="rl-equation" role="math">

a\_{t:t+H−1} ∼ πθ(· \| o_t, g, c); context c ≠ verified state

</div>

o_t  
현재 관측과 정렬된 상태.

g  
목표 또는 지시.

c  
상위 계획기의 전달 맥락. 타입과 시간·출처를 명시.

H  
Actor가 출력하는 행동 시간 길이. 실제 제어 주기와 별개.

πθ  
관측과 맥락에 조건부인 학습 정책.

계산 예시 · 의사코드 자세히

같은 RGB 입력에서 지시가 "왼쪽 물체"와 "오른쪽 물체"일 때 g만 바뀐다. 추가 장면 설명 c가 틀리면 정책 출력이 오히려 흔들릴 수 있다. 관측을 고정하고 c의 종류/정확도를 바꾸는 비교는 맥락 효과를 분리하는 교육용 실험이다.

    context = planner(obs, goal)
    proposal = actor(obs, goal, context)
    # 동일한 obs/goal에서 context만 바꾼 대조군을 비교
    check_context_freshness(context)
    record(action_quality, defer, latency)

입출력 및 계산 흐름을 설명하기 위한 의사코드이며 모델 전체의 실제 구현 또는 검증 결과가 아니다.

<div class="rl-caution">

**헷갈리기 쉬운 핵심**  
Planner 목표 선택, Actor의 실제 수행, 독립적인 상태 확인은 분리한다. 논문 수치는 각 논문의 데이터셋과 실험 조건에서 읽는다.

</div>

관련 개념: [Jev 계열 선행연구](Jev.html) · [시각에서 행동까지 · 8시간 워크북](Vision-to-Action-8h.html) · [월요 논문 세미나 02 · 스킬과 계층형 자율화](Weekly-02.html)

[본문으로 이어서 읽기 ↓](#p1)

</div>

<div class="rl-reading-divider">

DETAILED PAPER WALKTHROUGH · 원문 그림, 방법, 실험과 해석

</div>

<div class="shelf-bar">

[← 연구 서재](../index.html)주간 논문 · 2026-12-21

<div>

[기술 실습 ↓](#shelf-tech-lab) · [연관 교재 ↓](#shelf-related-end)

</div>

</div>

<div id="lesson-content" role="main">

<div id="top" class="lesson-hero">

<div class="eyebrow">

RESEARCH RADAR · ISSUE 01 · 2026.12.21

</div>

# 어떤 정보를 주고, 어떻게 안전하게 넘길 것인가?

통제 가능한 설비 자율화 관점의 주간 논문 세미나 5편. 개념 → 논문 구조 → 검증 결과 → 현장 적용 가설.

조사 범위: 2026.12.14–20 (최근 7일, HF 게시일 기준). [HF 주간 목록](https://huggingface.co/papers/week/2026-W51) 및 [14일](https://huggingface.co/papers/date/2026-12-14) · [17일](https://huggingface.co/papers/date/2026-12-17) 일별 목록과 논문별 게시 기록을 대조. 20일 일별 페이지는 접근하지 못했으며 전체 일요일 목록을 확인했다고 보지 않는다. 공개 원문 날짜와 HF 등록일은 아래 따로 기록.

기본 화면에서는 개념, 주요 도식, 결과와 적용 방법을 먼저 읽습니다. 상단 상세 내용을 켜면 방법·심화·확인 문제를 한꺼번에 펼칠 수 있습니다. 각 항목은 따로 펼치거나 접을 수도 있습니다.

</div>

<div class="visual-version">

**그림 중심 개정판 · 2026.12.23** 각 논문의 원문 구조·실험 삽화와 결과를 먼저 읽고 본문 상세 설명으로 이어지도록 개편했습니다. 원문 이미지 재사용 권리가 확인된 논문은 축소 삽입, 나머지는 출처 링크로 대체합니다.

</div>

<div class="lead">

## 한 편만 읽는다면: ① What Should a Planner Tell an Action Model?

상위 시스템이 전체 운전 절차를 알고, 하위 스킬은 필요한 정보만 받아 실행한다는 설계의 핵심을 직접 실험한다. 단순히 VLA 모델을 고르는 것보다 인터페이스를 먼저 설계해야 한다는 근거를 준다.

**이번 주 한 문장:** 자율화 성능은 더 똑똑한 모델 하나보다 올바른 정보 전달, 실행 시점 확인, 재사용 가능한 계약과 독립 검증을 함께 갖출 때 좋아질 가능성이 크다.

</div>

<div id="concepts" class="section block lesson-chapter" chapter-label="개념 정리">

<div class="lesson-kicker">

<span class="num">01장</span> 개념 정리

</div>

## 읽기 전 3분 개념 정리

<div class="q-core">

<span class="small">핵심 질문</span>계획·실행·세계 모델·검증은 어떻게 나누어 생각해야 할까?

</div>

<div class="grid">

<div class="card">

**Planner / System 2**

전체 목적과 순서를 해석하고 지금 할 스킬을 선택한다. 운전 절차가 바뀌어도 하위 스킬을 다시 정의할 필요가 없도록 경계를 설계한다.

</div>

<div class="card">

**Actor / System 1**

현재 센서와 상태, 짧은 하위 목표를 근거로 실행 후보를 산출한다. VLA는 시각·언어·행동을 연결하며, 모든 제어기가 반드시 VLA일 필요는 없다.

</div>

<div class="card">

**World model**

앞으로 어떤 상태가 될지 예측하는 모델. WAM은 미래 상태와 행동을 함께 다룬다. 예측값 자체가 실행 승인이나 안전 증거가 되는 것은 아니다.

</div>

<div class="card">

**Execution boundary**

현재 작업 ID, 관측의 신선도, 상태·제약이 충족됐는지 확인한다. System 0/PLC의 실제 실행·인터록은 별개다. 계층 번호는 프로젝트마다 다를 수 있다.

</div>

</div>

심화 선행 읽기: [Q·K·V 입문](QKV.html) · [Jev 계열 선행연구 지도](Jev.html).

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div class="lesson-kicker">

<span class="num">02장</span> Planner Context

</div>

<span class="tag">01 · 최우선 · System 2 ↔ 1</span>

## What Should a Planner Tell an Action Model?

<div class="rl-source-mini">

**원전 · What Should a Planner Tell an Action Model?**  
<a href="https://arxiv.org/pdf/2612.23105v1#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a> · 위 첫 페이지 캡처와 함께 읽기

</div>

<div class="q-core">

<span class="small">핵심 질문</span>하위 행동 모델에 상위 계획이 가진 어떤 정보를 전달해야 할까?

</div>

arXiv:2612.23105 · 원문 12/14 · HF 12/17 · 프리프린트 · 시뮬레이션 중심

<div class="call">

**쉬운 비유.** 작업자가 어떤 설비를 움직일지 이미 화면에서 확인할 수 있는데, 관리자가 다시 “왼쪽에 기계가 있다”라고 설명하는 것이 도움이 될까? 반대로 화면만 봐서는 모르는 “두 번째 검사까지 이미 완료됐으니 이번에는 오른쪽”이라는 정보는 실행을 바꾼다. 긴 말보다 실행에 필요한 새로운 사실이 중요하다.

</div>

<div class="visual-update">

### 원문 그림과 결과를 따라 읽기

그림 → 실제 논문 결과 → 다른 문제에 옮길 때의 해석. CC BY 도판만 첨부하고, 그 외는 해당 원문 링크로 확인.

<figure class="paper-evidence">
<h4 id="fig.1-전체-시스템과-4종-맥락">Fig.1 · 전체 시스템과 4종 맥락</h4>
<div class="source">
출처: <a href="https://arxiv.org/pdf/2612.23105v1#page=1">Liu et al., arXiv:2612.23105v1, p.1</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>왼쪽 로봇 아이콘이 VLM planner, 오른쪽 실물 그림이 VLA actor다. 상단 두 카메라 장면은 관측 관점, 가운데 화살표는 작업 지시와 추가 맥락. 하단 4개 상자가 인지(L1), 지식(L2), 기억(L3), 예측(L4)이다. 행동 결과는 다음 관측에 반영된다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>상위 모델이 말하는 정보 중 하위가 현재 영상으로 이미 알고 있는 것은 중복될 수 있다. 현재 화면에 없었던 상태나 다음 행동의 결정 단서가 더 중요하지만 정보의 종류에 따라 다르다. 그림은 전체 아이디어이고 그 자체가 성능 증거는 아니다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="fig.2-vlm에서-action-head가-정보를-읽는-3가지-구조">Fig.2 · VLM에서 action head가 정보를 읽는 3가지 구조</h4>
<div class="source">
출처: <a href="https://arxiv.org/pdf/2612.23105v1#page=4">Liu et al., arXiv:2612.23105v1, p.4</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>왼쪽 (a)는 여러 backbone 층에서 action expert가 정보를 받는다. 중앙 (b)는 한 층의 표현에서 읽고, 오른쪽 (c)는 VLM 출력 표현을 MLP action head가 직접 사용한다. 점선 Context 상자가 실험에서 바꾼 입력이다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>동일한 텍스트를 넣더라도 action 정보를 읽는 구조가 서로 다르다. 세 구조는 추가 텍스트가 전달되는 경로를 설명하며, 어느 구조가 무조건 우수하다는 증거는 아니다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="fig.4-입력-맥락만-바꿀-때-vs-맥락에-맞춰-재학습할-때">Fig.4 · 입력 맥락만 바꿀 때 vs 맥락에 맞춰 재학습할 때</h4>
<div class="source">
출처: <a href="https://arxiv.org/pdf/2612.23105v1#page=6">Liu et al., arXiv:2612.23105v1, p.6</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>각 작은 그래프는 다른 benchmark와 맥락 종류. x축 왼쪽은 지시만, 가운데는 시험 시 추가, 오른쪽은 해당 맥락을 포함해 학습. y축은 동일 family의 지시만 기준에서 성공률이 얼마나 변했는가(%p). 속이 빈 점과 채운 점을 비교한다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>추론 시 처음 보는 맥락을 추가하는 것만으로는 상승이 작거나 떨어지지만, RoboMME 등의 관측으로 알 수 없는 기억·행동 정보는 학습 조건에서 크게 도움된다. 단 서로 다른 benchmark/맥락의 상승폭은 하나의 공통 성공률이 아니다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="table-4a-원문-수치를-재시각화-robomme-7개-기억상태-의존-과제">Table 4(a) 원문 수치를 재시각화 · RoboMME 7개 기억/상태 의존 과제</h4>
<p>350 episodes/조건 · 같은 π0.5, Qwen3.5-9B planner 배치 · x축 막대: 0–100 성공률(%)</p>
<div class="chart-row">
<span>지시만 기준</span>
<div class="chart-track" aria-label="17.1%">
<div class="chart-bar" style="width:17.1%;background:#6c839c">

</div>
</div>
<strong>17.1%</strong>
</div>
<div class="chart-row">
<span>정답 맥락 학습 후 planner 맥락 입력</span>
<div class="chart-track" aria-label="15.4%">
<div class="chart-bar" style="width:15.4%;background:#a66c40">

</div>
</div>
<strong>15.4%</strong>
</div>
<div class="chart-row">
<span>배포할 planner 맥락에 맞춰 학습</span>
<div class="chart-track" aria-label="52.0%">
<div class="chart-bar" style="width:52.0%;background:#147e88">

</div>
</div>
<strong>52%</strong>
</div>
<p>+34.9%p: 52.0−17.1. 동일 9B 비교로 크기만의 효과가 아니다. 별도 next-step-only 실험과 혼합하지 않는다.</p>
<p>원문 수치를 설명용으로 재구성 · <a href="https://arxiv.org/pdf/2612.23105v1#page=12">원문 그림·표</a></p>
</figure>

</div>

### 1. 문제와 기존 방식

VLM이 작업을 분해해 VLA를 호출하는 구조에서 전달할 문장의 종류와 포맷이 통제되지 않으면, 성능 향상이 모델 크기 때문인지 설명 내용 때문인지 알 수 없다. 저자는 동일한 행동 데이터에 서로 다른 맥락을 붙이고 조건별 정책을 후학습하여 비교한다.

### 2. 주요 아키텍처: 맥락을 주기적으로 생성

<div class="diagram">

<div class="node">

**Planner 입력**목표 문장  
최근 카메라 장면  
직전 planner 출력

</div>

<div class="node">

**VLM planner**현재 상태·기억·다음 단계  
필요한 맥락 생성

</div>

<div class="node">

**VLA actor**현재 영상·로봇 상태  
기본 지시 + 맥락  
→ action chunk

</div>

</div>

설명용 재구성 · Fig.1 / §5. Planner와 actor의 문맥이 각각 다르다. actor의 움직임 결과가 다음 관측으로 돌아온다.

<div class="tbl">

| 추가 정보         | 예시(교육용)           | 도움이 되는 조건                       |
|-------------------|------------------------|----------------------------------------|
| L1 인지           | “상자가 왼쪽에 있음”   | 이미 영상으로 충분히 볼 수 있으면 중복 |
| L2 지식           | “이 물체는 눌러도 됨”  | 속성/규칙을 관측만으로 파악 못할 때    |
| L3 기억           | “이전 검사 완료는 2회” | 현재 화면에 남지 않는 사건             |
| L4 예측·다음 단계 | “다음 검토 대상은 B”   | 어떤 후보를 고를지 모호할 때           |

</div>

여기서 action chunk란 한 번의 추론에서 여러 시점의 행동을 예측하는 묶음이다. VLA가 이미 볼 수 있는 이미지 설명은 주의(attention)에 들어가더라도 성능 향상으로 직결되지 않는다. 반대로 실제 추론에 필요한 정보가 부족하면 더 좋은 planner context가 유용할 수 있다. 중요한 것은 학습 때 받던 메시지와 배포 때 받는 메시지의 차이도 실험해야 한다는 점이다.

### 3. 숫자로 이해하기: 350 episode/조건

RoboMME의 7개 기억·상태 의존 시뮬레이션 과제에서 π0.5를 비교한 Table 4a. 같은 9B planner 출력을 시험 때 쓰는 두 후학습 조건과 지시만 받는 기준 정책을 구분한다.

<div class="barrow">

지시만

<div class="track">

<div class="fill base" style="width:17.1%">

</div>

</div>

**17.1%**

</div>

<div class="barrow">

정답 텍스트 학습

<div class="track">

<div class="fill base" style="width:15.4%">

</div>

</div>

**15.4%**

</div>

<div class="barrow">

planner 출력 학습

<div class="track">

<div class="fill" style="width:52%">

</div>

</div>

**52.0%**

</div>

+34.9%p는 지시만 받는 기준 대비 차이(상대 증가율이 아님). 별도 next-step-only 실험에서는 π0.5가 16.3%→32.9%로 향상했다. 두 숫자는 서로 다른 실험 배치이므로 52.0%와 직접 우열 비교하면 안 된다. RoboCasa365에서는 전체 맥락이 지시만 받는 방식보다 명확히 우수하지 않았다. 이 연구는 정책을 후학습했으며 아무 frozen VLA에 긴 프롬프트만 추가해도 좋아진다는 결과는 아니다.

### 4. 구체 예시: 동일 화면, 바뀐 작업 절차

가상 설비 검토 보드에 A/B 두 대상이 있고 화면은 완전히 같다. 승인된 recipe v1의 다음 검토는 A, v2는 B로 변경되었다고 하자.

1.  입력 영상은 같아서 영상 설명만으로는 v1/v2를 구분할 수 없다.
2.  상위 시스템은 레시피 버전, 검토 대상, 하위 목표를 전달한다. 전체 운전법을 actor에게 설명할 필요는 없다.
3.  독립 확인부는 작업 ID·유효 시각·현재 버전을 확인한다. 이전 v1 메시지가 늦게 도착하면 보류한다.
4.  하위 모델은 현재 관측과 유효한 다음 목표에 대한 후보만 산출한다. 명령 송신과 별개로 평가한다.

<div class="formula">

context = {subgoal, target_id, recipe_revision, observed_at, evidence_id}

</div>

위 포맷은 논문의 API가 아니라 교육용 가상 인터페이스다. 버전/유효성 확인은 학습 모델 대신 외부에서 수행한다.

<div class="call test">

**첫 실험:** 같은 장면 20쌍으로 지시만, 중복 영상 설명, 짧은 새 맥락 3조건 비교. 동일 모델/후학습 조건으로 후보 선택 정확도와 잘못된 버전에서 보류율, 잘못된 대상 추천률을 기록. 데이터는 합성·읽기 전용이며 장비에 쓰지 않는다.

</div>

<span class="lesson-pill">확인 문제</span>세미나 확인 질문

<div class="lesson-details-body">

Q. 17.1→52.0은 planner가 커져서 얻은 향상인가? A. 같은 9B 배치에서 배포 맥락에 맞게 actor를 후학습한 비교 결과이다. 모델 크기만의 효과가 아니다.

</div>

출처: [원문 Fig.2, Table 4/35](https://arxiv.org/pdf/2612.23105) · [저자 프로젝트](https://choiszt.github.io/context-for-vla/) · [공식 코드](https://github.com/choiszt/context-for-vla) · [HF](https://huggingface.co/papers/2612.23105). 코드 Apache-2.0 표시, 개별 모델/데이터/폐쇄망 연동 조건은 별도 확인.

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

<div class="lesson-kicker">

<span class="num">03장</span> OpenSauce

</div>

<span class="tag">02 · 이기종 설비 · 재사용</span>

## From My Robot to Yours: OpenSauce

<div class="rl-source-mini">

**원전 · From My Robot to Yours: OpenSauce**  
<a href="https://arxiv.org/pdf/2612.17072v2#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

<div class="q-core">

<span class="small">핵심 질문</span>새 장비에서도 이전의 스킬 지식을 다시 쓰려면 무엇을 분리해야 할까?

</div>

arXiv:2612.17072 · 원문 12/11 · HF 12/14 · 프리프린트 · 시뮬레이션 + 실로봇

<div class="call">

**비유.** 요리법을 옮길 때 타이머 버튼 위치까지 레시피에 고정하면 주방이 달라질 때 처음부터 다시 작성해야 한다. “어떤 단계에서 무엇을 확인해야 하는가”는 레시피, “이 오븐의 어느 버튼인가”는 주방 인터페이스에 둔다.

</div>

<div class="visual-update">

### 원문 그림과 결과를 따라 읽기

그림 → 실제 논문 결과 → 다른 문제에 옮길 때의 해석. CC BY 도판만 첨부하고, 그 외는 해당 원문 링크로 확인.

<figure class="paper-evidence">
<h4 id="fig.1-가중치-전이-vs-작업-지식-전이">Fig.1 · 가중치 전이 vs 작업 지식 전이</h4>
<p>원문 삽화는 <a href="https://arxiv.org/pdf/2612.17072v2#page=2">이 번호의 그림 열기</a>에서 직접 확인. 재사용 권리 미확인으로 Git 사본에 이미지를 넣지 않음.</p>
<div class="source">
출처: <a href="https://arxiv.org/pdf/2612.17072v2#page=2">Li et al., OpenSauce, arXiv:2612.17072v2 PDF, p.2</a> · arXiv 비독점 배포 라이선스 · 개인 학습/비평용 발췌; 재배포 권리 미확인
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>상단 (a)는 모델 가중치 기반 적응과 skill+환경 계약을 사용하는 방법 비교. 아래 (b)는 출발 실험실에서 코딩 에이전트가 작업 지식(조건·전략·실패 사례·예시 코드)을 정리하고 수신 연구실에서 새 환경 인터페이스에 맞춰 프로그램을 만드는 흐름. 오른쪽 (c)는 실험 요약.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>최초 개발에서 얻은 지식을 새 환경에 맞는 코드로 재구성한다. VLA 자체를 보편적으로 이식하거나 모든 실시간 제어를 LLM이 한다는 결론은 아니다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="fig.2-원문-실제-artifact-task-skill-environment-mcp-프로그램">Fig.2 · 원문 실제 artifact: Task Skill, Environment MCP, 프로그램</h4>
<p>원문 삽화는 <a href="https://arxiv.org/pdf/2612.17072v2#page=6">이 번호의 그림 열기</a>에서 직접 확인. 재사용 권리 미확인으로 Git 사본에 이미지를 넣지 않음.</p>
<div class="source">
출처: <a href="https://arxiv.org/pdf/2612.17072v2#page=6">Li et al., OpenSauce, arXiv:2612.17072v2 PDF, p.6 (HTML의 Fig.1)</a> · arXiv 비독점 배포 라이선스 · 개인 학습/비평용 발췌; 재배포 권리 미확인
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>왼쪽은 특정 장비 이름 없이 기술한 적용 조건·전략·실패 대책. 중앙은 특정 Panda 환경의 관측/기능/좌표·단위. 오른쪽은 둘을 결합해 적응 과정에서 생성한 프로그램의 일부. 색으로 대응 관계를 읽는다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>설계 문서와 환경 API를 분리한 실제 예다. 그대로 복사할 정형 스키마라기보다는 새로운 장비에서 사람이 확인할 수 있는 계약·작업 지식의 역할 분리가 핵심이다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="fig.3-서로-다른-테스트-환경과-전이-경로">Fig.3 · 서로 다른 테스트 환경과 전이 경로</h4>
<p>원문 삽화는 <a href="https://arxiv.org/pdf/2612.17072v2#page=9">이 번호의 그림 열기</a>에서 직접 확인. 재사용 권리 미확인으로 Git 사본에 이미지를 넣지 않음.</p>
<div class="source">
출처: <a href="https://arxiv.org/pdf/2612.17072v2#page=9">Li et al., OpenSauce, arXiv:2612.17072v2 PDF p.9 Fig.3 (HTML Fig.2)</a> · arXiv 비독점 배포 라이선스 · 개인 학습/비평용 발췌; 재배포 권리 미확인
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>상단 타일에서 다른 시뮬레이터와 환경을 비교한다. 색 화살표는 시뮬→시뮬(노랑), 시뮬→실물(청록), 실물→실물(산호색)이다. 하단 사진은 실물 대상 플랫폼 예시.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>로봇 몸체, 카메라 구성, 작업 영역과 물체가 달라지는 것이 실제 전이 문제다. 그림에 있는 모든 플랫폼으로 일반화 성공이 보장된 것은 아니며, 성능 표의 과제/시험 횟수와 함께 읽어야 한다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="table-2-원문-수치를-재시각화-환경-전이-조건별-성공률">Table 2 원문 수치를 재시각화 · 환경 전이 조건별 성공률</h4>
<p>과제군별 평균 · 동결한 코드로 재시험 · x축 막대: 0–100 성공률(%)</p>
<div class="chart-row">
<span>sim→sim · 무스킬</span>
<div class="chart-track" aria-label="41.1%">
<div class="chart-bar" style="width:41.1%;background:#7c8b9b">

</div>
</div>
<strong>41.1%</strong>
</div>
<div class="chart-row">
<span>sim→sim · OpenSauce</span>
<div class="chart-track" aria-label="93.3%">
<div class="chart-bar" style="width:93.3%;background:#147e88">

</div>
</div>
<strong>93.3%</strong>
</div>
<div class="chart-row">
<span>sim→real · 무스킬</span>
<div class="chart-track" aria-label="30.0%">
<div class="chart-bar" style="width:30.0%;background:#7c8b9b">

</div>
</div>
<strong>30%</strong>
</div>
<div class="chart-row">
<span>sim→real · OpenSauce</span>
<div class="chart-track" aria-label="89.4%">
<div class="chart-bar" style="width:89.4%;background:#147e88">

</div>
</div>
<strong>89.4%</strong>
</div>
<div class="chart-row">
<span>real→real · 무스킬</span>
<div class="chart-track" aria-label="30.0%">
<div class="chart-bar" style="width:30.0%;background:#7c8b9b">

</div>
</div>
<strong>30%</strong>
</div>
<div class="chart-row">
<span>real→real · OpenSauce</span>
<div class="chart-track" aria-label="94.4%">
<div class="chart-bar" style="width:94.4%;background:#147e88">

</div>
</div>
<strong>94.4%</strong>
</div>
<p>환경별 독립 시험 수와 과제군 계산 방식은 Table 2·15 참고. 소스 개발비·현장 안전·유지보수 전체를 직접 측정하지 않았다.</p>
<p>원문 수치를 설명용으로 재구성 · <a href="https://arxiv.org/html/2612.17072v2#S4.T2">원문 그림·표</a></p>
</figure>

</div>

### 1. 주요 문제: 개발 경험이 코드 하나에 갇혀 있음

동일 작업이라도 로봇, 센서, 좌표 및 제공 함수가 달라 기존 코드를 그대로 이식하기 어렵다. OpenSauce는 모델 가중치의 범용성만 추구하는 대신 개발 중 확인한 작업 지식과 플랫폼별 인터페이스를 분리해 재사용한다.

### 2. 아키텍처: Task Skill × Environment MCP

<div class="grid">

<div class="card">

**Task Skill (공통)**

작업 절차, 조건, 유용한 접근과 실패 경험. 소스 개발에서 얻은 지식을 명시적 문서/예시 코드로 추출.

</div>

<div class="card">

**Environment MCP (현장별)**

관측, 제어적 기능, 프레임/단위/제약과 실제 호출 방법을 설명하는 환경 계약. MCP라는 이름을 특정 프로토콜 강제와 혼동하지 않는다.

</div>

</div>

<div class="diagram">

<div class="node">

**소스 개발**시행·관측·피드백  
→ 공통 Skill 추출

</div>

<div class="node">

**새 코딩 에이전트**Skill + 대상 환경 계약  
코드 조정·시험

</div>

<div class="node">

**동결된 프로그램**새 환경에서 독립 시험  
성능 및 개발비 비교

</div>

</div>

설명용 재구성 · §3–4. 에이전트는 대상 프로그램 개발에 참여한다. 주된 평가에서 실행 도중 매 스텝 코딩을 하는 구조는 아니다.

### 3. 실험 결과: 코드 재사용의 평가를 따로

<div class="tbl">

| 전이 조건   | 무스킬 기준 | OpenSauce |
|-------------|-------------|-----------|
| sim → sim   | 41.1%       | 93.3%     |
| sim → real  | 30.0%       | 89.4%     |
| real → real | 30.0%       | 94.4%     |

</div>

Table 2의 과제군별 평균 성공률이다. 새 에이전트가 최초 성공까지 수정한 뒤 코드를 동결하고 독립 시행에서 성공 여부를 센다. 환경마다 시험 수가 다르고, 주된 비교는 같은 에이전트로 처음부터 만드는 방법이다. 현장 인력 투입 전체나 유지보수비 절감을 측정한 것은 아니며 범용 산업 안전을 증명하지는 않는다.

### 4. 우리가 빌려올 구조

<div class="tbl">

| 공통 지식                             | 현장 A                        | 현장 B                            |
|---------------------------------------|-------------------------------|-----------------------------------|
| 작업 결과 확인 후 다음 검토 단계 제안 | 완료 상태와 같은 작업 ID 수신 | 쓰기 요청 접수 여부만 수신        |
| 관측 어댑터 출력                      | 완료 확인됨                   | 결과 미확인                       |
| 동일 recipe 적용                      | 다음 후보 제안 가능           | 보류, 근거 부족                   |
| 별도 출력 어댑터                      | 장치별 단위/좌표 검사 → mock  | 같은 검사, 다른 인터페이스 → mock |

</div>

위 가상 사례는 입력 상태 어댑터와 명령 변환을 분리한다. 공통 레시피가 똑같아도 근거의 의미까지 억지로 동일시하면 안 된다. 쓰기 성공과 실제 실행 완료는 별개다.

<div class="call test">

**검증 방향:** 두 개의 가짜 장비 어댑터와 같은 테스트 기록으로 코딩 에이전트 단독 vs 명시 Skill+계약을 비교. 두 번째 개발자가 원작자 도움 없이 연결하는 데 쓴 시간, 수정한 코드/필드 수, 보류·실패·완료의 혼동을 측정. 초기 문서 작성 비용도 포함한다. 표준 AAS/IDTA 02015·02016 같은 기존 스킬 표현과도 비교하면 차별점이 명확해진다.

</div>

<span class="lesson-pill">확인 문제</span>세미나 확인 질문

<div class="lesson-details-body">

Q. 스킬 파일을 이식하면 장비마다 모델을 학습할 필요가 전혀 없는가? A. 아니다. 해당 실험의 명시적 기술 전이 범위에서 확인한 결과다. 현장별 관측 능력, 물성, 실행 권한에 따라 별도 검증과 모델 연구가 필요하다.

</div>

출처: [원문 §3–4, Table 2, Appendix A/B/F](https://arxiv.org/html/2612.17072v2) · [HF](https://huggingface.co/papers/2612.17072). 원문 프로젝트/실험 코드를 출발점으로 하되 상용 사용 라이선스와 에이전트·도구의 폐쇄망 배치는 미확인.

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

<div class="lesson-kicker">

<span class="num">04장</span> CollaParte / Fermata

</div>

<span class="tag">03 · 스킬 전환 · 시간적 불확실성</span>

## CollaParte / Fermata: 맞는 단계도 제때 실행해야 한다

<div class="rl-source-mini">

**원전 · Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners**  
<a href="https://arxiv.org/pdf/2612.17541v2#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a> · 위 첫 페이지 캡처와 함께 읽기

</div>

<div class="q-core">

<span class="small">핵심 질문</span>상위 단계가 맞아도 잘못된 시점에 움직이는 문제를 어떻게 줄일까?

</div>

Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners · arXiv:2612.17541 · 최초 12/10, v2 12/14 · HF 12/14 · 프리프린트

<div class="call">

**비유.** 릴레이에서 내가 다음 주자라는 사실은 이미 알고 있다. 하지만 상대가 아직 바통을 건네지 않았다면 뛰어가면 안 된다. 그렇다고 모든 주자가 완전히 멈췄다가 출발해야 한다는 뜻도 아니다. 조건이 충족되는 시점이 중요하다.

</div>

<div class="visual-update">

### 원문 그림과 결과를 따라 읽기

그림 → 실제 논문 결과 → 다른 문제에 옮길 때의 해석. CC BY 도판만 첨부하고, 그 외는 해당 원문 링크로 확인.

<figure class="paper-evidence">
<h4 id="figure-1-상대가-늦어지거나-빨라지는-경우">Figure 1 · 상대가 늦어지거나 빨라지는 경우</h4>
<div class="source">
출처: <a href="https://arxiv.org/html/2612.17541v2#S3.F1">Lee et al., CollaParte/Fermata, arXiv:2612.17541v2, HTML Fig.1 / PDF Fig.2, PDF p.4</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>L(왼팔)은 작업 주체, R(오른팔)은 상대다. x축 시간, 세로 행 Original/Pause/Speed 0.5×/1.5×에서 상대의 준비 완료 화살표가 움직인다. Pause의 대기 구간을 보고 주체가 언제 다음 동작으로 가야 하는지 비교한다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>같은 절차라도 상대가 느려지면 다음 단계 시작 시점을 다르게 해야 한다. 연구는 상대의 타이밍 교란이지 실제 PLC 주기나 정지시간 요건이 아니다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="figure-2-10개-협동-조작-과제">Figure 2 · 10개 협동 조작 과제</h4>
<div class="source">
출처: <a href="https://arxiv.org/html/2612.17541v2#S3.F2">Lee et al., CollaParte/Fermata, arXiv:2612.17541v2, HTML Fig.2 / PDF Fig.3, PDF p.5</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>카드별로 양 팔 역할이 다르다. 함께 들기, 물체 건네기, 서로 다른 역할, 받쳐주기가 있고 준비 완료의 의미도 각 과제마다 다르다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>일반적인 시간 delay 하나를 추가하는 것보다 무엇이 준비·완료되었는지 작업별로 정의해야 한다. 이 과제는 조작 시뮬레이션이며 다른 설비 환경에서의 제어 안정성을 검증하지 않았다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="figure-3-실제-rollout-실패-장면">Figure 3 · 실제 rollout 실패 장면</h4>
<div class="source">
출처: <a href="https://arxiv.org/html/2612.17541v2#S4.F4.fig1">Lee et al., CollaParte/Fermata, arXiv:2612.17541v2, HTML Fig.3 / PDF Fig.4, PDF p.7</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>각 행 왼쪽에서 오른쪽으로 시간 흐름. 붉은 테두리는 실패 프레임: 상대가 아직 받기 전 놓기, 협동 도중 지나치게 빠르게 이동해 충돌, 상대가 제시한 물체를 늦게 잡는 상황이다. 오른쪽 숫자는 정상 timing과 교란 조건의 성공률.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>상위 계획이 맞더라도 너무 이른/늦은 실행으로 실패할 수 있다. 대표 실패 장면일 뿐 전체 실패의 빈도는 정량 표를 따로 봐야 한다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="figure-4-대기-시간-증가에-실제-출발이-얼마나-따라가는가">Figure 4 · 대기 시간 증가에 실제 출발이 얼마나 따라가는가</h4>
<div class="source">
출처: <a href="https://arxiv.org/html/2612.17541v2#S4.F4.fig2">Lee et al., CollaParte/Fermata, arXiv:2612.17541v2, HTML Fig.4 / PDF Fig.5, PDF p.7</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>상단 y축 Ratio는 추가 대기에 대해 실제 출발이 늦어진 비율. 이상적으로 1에 가까우면 대기와 같이 늦춘 것이다. 평균 0.11, 0.08, 0.57, 0.69를 비교한다. 하단은 Handover Mic에서 추가 pause 길이별 실제 그리퍼 개방 시점(초), 색은 정책 종류, 점선은 pause 길이다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>Fermata-hold 정책이 대기 조건에 더 적응했다는 증거다. 평균 0.69는 완전히 준비 이후에만 출발한다는 보장도 안전 규격도 아니다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="figure-5-fermata의-세-방식과-action-chunk">Figure 5 · Fermata의 세 방식과 action chunk</h4>
<div class="source">
출처: <a href="https://arxiv.org/html/2612.17541v2#S5.F5">Lee et al., CollaParte/Fermata, arXiv:2612.17541v2, HTML Fig.5 / PDF Fig.6, PDF p.9</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>대기 시점의 원래 학습 chunk에 준비 후 행동이 미리 들어갈 수 있다. (a) hold는 대기 구간을 유지할 자세로 바꾸고 mask는 해당 학습 loss에서 제외하며 gate는 학습 목표를 유지한다. (b) 실행 과정에서 현재 준비 조건 및 별도 판단을 확인한다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>문제는 과거의 행동 순서를 학습한 chunk 자체의 예측과 실제 준비 타이밍의 차이다. 논문 실험은 학습/실행 방식을 비교한 것이지 안전 인증 제어기를 구성한 것은 아니다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="figure-6-실제-yam-양팔-실험-환경">Figure 6 · 실제 YAM 양팔 실험 환경</h4>
<div class="source">
출처: <a href="https://arxiv.org/html/2612.17541v2#S5.F7.fig1">Lee et al., CollaParte/Fermata, arXiv:2612.17541v2, HTML Fig.6 / PDF Fig.7, PDF p.11</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>사진에서 작업 주체와 상대 양팔, 상단 head camera, 개별 wrist camera를 구분한다. 테이블 위 대상과 상대의 준비가 카메라 관측을 구성한다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>8초 pause의 실물 실험 조건을 보여준다. 사람 원격조작 상대, 실내 정해진 테스트 물체, 특정 로봇 조건이므로 대형 현장 설비와 전이 불명확.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="figure-7-실제-로봇-결과-조건별과제별-차이">Figure 7 · 실제 로봇 결과, 조건별·과제별 차이</h4>
<div class="source">
출처: <a href="https://arxiv.org/html/2612.17541v2#S5.F7.fig2">Lee et al., CollaParte/Fermata, arXiv:2612.17541v2, HTML Fig.7 / PDF Fig.8, PDF p.11</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>과제마다 정상과 8초 pause 조건의 success rate를 비교. 막대는 10회씩 두 번의 평균, whisker는 두 회차의 낮은 값과 높은 값이지 일반화 신뢰구간이 아니다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>8초 pause에서 Lift Pot 25→55%, Handover Mic 15→75%, Stack Blocks Three 25→20%로 두 과제 개선, 한 과제 하락이다. 평균 22→50%만 보고 각 과제의 개선을 가정하면 안 된다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="table-34-및-dual-system-수치-재시각화-816초8초-대기">Table 3/4 및 dual system 수치 재시각화 · 8–16초/8초 대기</h4>
<p>각 쌍은 별개 실험 조건; 서로 다른 행간 직접 순위 비교 금지 · x축 막대: 0–100 성공률(%)</p>
<div class="chart-row">
<span>Dual · oracle S2 · 기준</span>
<div class="chart-track" aria-label="13.2%">
<div class="chart-bar" style="width:13.2%;background:#7c8b9b">

</div>
</div>
<strong>13.2%</strong>
</div>
<div class="chart-row">
<span>Dual · hold 학습</span>
<div class="chart-track" aria-label="34.8%">
<div class="chart-bar" style="width:34.8%;background:#147e88">

</div>
</div>
<strong>34.8%</strong>
</div>
<div class="chart-row">
<span>Single · 시뮬 기준</span>
<div class="chart-track" aria-label="9.8%">
<div class="chart-bar" style="width:9.8%;background:#7c8b9b">

</div>
</div>
<strong>9.8%</strong>
</div>
<div class="chart-row">
<span>Single · learned gate</span>
<div class="chart-track" aria-label="34.2%">
<div class="chart-bar" style="width:34.2%;background:#147e88">

</div>
</div>
<strong>34.2%</strong>
</div>
<div class="chart-row">
<span>Single · oracle gate</span>
<div class="chart-track" aria-label="46.4%">
<div class="chart-bar" style="width:46.4%;background:#90a9b0">

</div>
</div>
<strong>46.4%</strong>
</div>
<div class="chart-row">
<span>YAM 실물 · 기준</span>
<div class="chart-track" aria-label="22%">
<div class="chart-bar" style="width:22%;background:#7c8b9b">

</div>
</div>
<strong>22%</strong>
</div>
<div class="chart-row">
<span>YAM 실물 · hold 학습</span>
<div class="chart-track" aria-label="50%">
<div class="chart-bar" style="width:50%;background:#147e88">

</div>
</div>
<strong>50%</strong>
</div>
<p>Dual 조건의 timing 교란 없이 원래 성공 42.2%; 실물은 3과제·조건당 20회, 하나의 과제에서 성능 하락. 정확도만으로 안전을 보장하지 않는다.</p>
<p>원문 수치를 설명용으로 재구성 · <a href="https://arxiv.org/html/2612.17541v2#S5.T3">원문 그림·표</a></p>
</figure>

</div>

### 1. 모델이 배운 시간과 실제 시간이 다르다

협동 로봇 데이터에는 작업자가 언제 움직였는지에 대한 암묵적인 규칙이 섞인다. 상대가 예상보다 늦게 준비하면 정책이 아직 준비되지 않은 미래 동작을 action chunk 안에 포함할 수 있다.

### 2. 문제를 만드는 chunk 구조

설명용 재구성 · §4.5. 길이와 위치는 교육용이며 물리 시간이나 실제 장비 명령을 뜻하지 않는다.

저자들은 원래 시퀀스를 기준으로 기다림 학습 목표를 변경(Fermata-hold), 일부 학습 신호를 조정(Fermata-mask), 실행 시점의 준비 조건을 판단하는 별도 장치(Fermata-gate)를 비교한다. 핵심은 높은 계층의 선택 문제와 낮은 계층의 시간 예측 문제를 따로 확인하는 것이다.

### 3. 결과를 세 실험으로 구분

<div class="tbl">

| 조건                                 | 기준  | 개선                 | 무엇을 검증?                                                                                  |
|--------------------------------------|-------|----------------------|-----------------------------------------------------------------------------------------------|
| dual system, oracle S2, 8–16초 pause | 13.2% | 34.8% (hold 학습)    | 완벽한 상위 단계 변화가 있어도 하위 chunk 자체가 문제. 변형 없는 원래 timing에서는 42.2%였다. |
| single π0.5 simulation, 8–16초 pause | 9.8%  | 34.2% (learned gate) | 타이밍 교란에 대한 별도 조건 판단. 직접 oracle gate는 46.4%.                                  |
| 실제 YAM, 8초 pause, 3개 과제        | 22%   | 50% (hold 학습)      | 원격조작 상대. 과제·조건당 20회; 한 과제는 성능 하락.                                         |

</div>

시뮬레이션은 추론 중 시간이 멈추고, 실제 로봇은 추론 중 자세를 유지한 조건이다. PLC 주기의 응답성이나 일반 설비의 안전 증명과 다르다. 완벽한 oracle 상위 플래너도 단독으로 해결하지 못했다는 사실이 가장 중요한 구조적 관찰이다.

### 4. 설비 관점 예시: waypoint ≠ 무조건 정지

가상의 처리 순서에서 다음 작업을 2번째 tick에 준비한다고 하자. 아래는 실제 제어량이 아니라 다음 검토 후보의 적격 여부만 계산한 예시다.

<div class="tbl">

| 현재 작업에 대한 준비 근거                | 고정 시간 후보 | 근거 확인 후보     |
|-------------------------------------------|----------------|--------------------|
| tick 2에 도착                             | 2              | 2                  |
| tick 5에 늦게 도착                        | 2              | 5                  |
| 이전 작업의 신호 tick 1, 현재 것은 tick 5 | 2              | 5 (이전 신호 무시) |
| 끝까지 없음                               | 2              | 보류               |

</div>

목표는 허용된 중첩 동작까지 차단하는 것이 아니다. 기존 제어기의 전환 조건과 허용 범위를 독립적으로 유지한 상태에서 준비된 스킬 제안과 현재 실행 적격성을 구분한다.

<div class="call test">

**첫 실험:** 타이밍이 다른 동일 기록을 가짜 스킬 호출기로 재생. 조기 제안의 검출, 유효 cue 이후 지연, 보류 사유, 늦게 도착한 오래된 작업 결과를 집계. 상태 변화·타임스탬프 역전·근거 철회 등을 별도 케이스로 추가. 실제 장치 연결 없음.

</div>

<span class="lesson-pill">확인 문제</span>세미나 확인 질문

<div class="lesson-details-body">

Q. 완벽한 상위 플래너가 있으면 타이밍 문제가 해결되는가? A. 그렇지 않다. 하위 모델이 앞으로 할 동작을 현재 waiting chunk에 이미 넣을 수 있다는 반례가 있다.

</div>

출처: [원문 §4.5, §5.4–5.5, Table 3–4 및 dual-system 비교](https://arxiv.org/html/2612.17541v2) · [HF](https://huggingface.co/papers/2612.17541). 실험 코드/모델의 실제 오프라인 배포·라이선스는 별도 확인.

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

<div class="lesson-kicker">

<span class="num">05장</span> Track Action Model

</div>

<span class="tag">04 · 공간인지 · WAM 인접</span>

## Track Action Model (TAM): 점 추적기를 미래 예측 모델로

<div class="rl-source-mini">

**원전 · Track Action Model**  
<a href="https://arxiv.org/pdf/2612.22942v1#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a> · 위 첫 페이지 캡처와 함께 읽기

</div>

**연결해서 읽기**<a href="Vision-to-Action-8h.html#M7" class="shelf-inline">시각에서 행동까지 · 8시간 워크북 ↗</a>

<div class="q-core">

<span class="small">핵심 질문</span>공간 추적에 기반해 미래 움직임과 행동을 어떻게 함께 내다볼까?

</div>

arXiv:2612.22942 · 원문 12/14 · HF 12/15 · 프리프린트 · 합성 학습 + 실로봇

<div class="call">

**쉬운 비유.** 동영상 전체를 보고 공이 어디로 움직였는지 찾는 추적기와, 공을 던지기 전 첫 장면만 보고 앞으로 어디로 갈지 예상하는 예측기는 다르다. 기존 추적기의 3D 기하 정보를 이해하는 능력을 예측으로 확장할 수 있을까?

</div>

<div class="visual-update">

### 원문 그림과 결과를 따라 읽기

그림 → 실제 논문 결과 → 다른 문제에 옮길 때의 해석. CC BY 도판만 첨부하고, 그 외는 해당 원문 링크로 확인.

<figure class="paper-evidence">
<h4 id="figure-1-tam-전체-구조와-action-head-내부">Figure 1 · TAM 전체 구조와 Action Head 내부</h4>
<div class="source">
출처: <a href="https://arxiv.org/html/2612.22942v1#S3.F1">Yang et al., Track Action Model, arXiv:2612.22942v1, Fig.1</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>상단 (a)에서 초기 RGB·점 map·언어가 들어오며, reference와 학습 가능한 미래 자리가 video DiT 안에서 결합한다. 출력 미래 motion latent는 Track Head와 Action Head에 함께 전달된다. 하단 (b)는 대상·목적지·gripper geometry를 토큰화하고 언어/점/시간 attention을 거쳐 gripper·rotation·position의 출력으로 계산한다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>이미 촬영된 뒤 프레임을 추적하는 모델에서 초기 장면으로 미래 특징을 예측하도록 바꾸었다. action head가 학습된 3D 특징을 공유하지만 예측한 점 궤적을 파일로 받아 제어기를 계산하는 직렬 구조는 아니다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="figure-2-합성-장면에서-학습-데이터-만들기">Figure 2 · 합성 장면에서 학습 데이터 만들기</h4>
<div class="source">
출처: <a href="https://arxiv.org/html/2612.22942v1#S3.F2">Yang et al., Track Action Model, arXiv:2612.22942v1, Fig.2</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>각 장면에 3D 표면점 궤적과 시간에 맞춘 로봇 TCP/그리퍼 지시가 표시된다. 하단 40K episode, 18K scene, 2.1K house, 407 object, 58 category는 데이터셋 규모의 서로 다른 기준이다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>한 episode의 관측·미래 표면 이동·로봇 행동을 같은 시간에 맞춰 학습시킨다. 모두 합성 훈련 데이터 규모로 실제 현장 데이터 수는 아니다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="figure-3-zero-shot-실제-실험-장면과-채점-결과">Figure 3 · Zero-shot 실제 실험 장면과 채점 결과</h4>
<div class="source">
출처: <a href="https://arxiv.org/html/2612.22942v1#S3.F3">Yang et al., Track Action Model, arXiv:2612.22942v1, Fig.3</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>왼쪽 4개 일군은 가림, grounding, 얇은 물체, 붓기 등 서로 다른 과제 상황이다. 오른쪽 막대의 y축은 mean episode score(%). 색으로 TAM, MolmoBot, NovaFlow 비교. Grounding은 100·45·0, occlusion은 70·30·20 등의 결과다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>과제군당 10회 동일 초기 조건, 부분 성공에는 절반 점수를 주는 평가다. 100이라는 숫자는 해당 grounding 점수이며 전체 실제 로봇 성공률 100%가 아니다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="figure-4-few-shot-학습의-유사다양-장면-구분">Figure 4 · few-shot 학습의 유사/다양 장면 구분</h4>
<div class="source">
출처: <a href="https://arxiv.org/html/2612.22942v1#S4.F4">Yang et al., Track Action Model, arXiv:2612.22942v1, Fig.4</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 발췌/크기 조정, 그림 저작자 표시
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>왼쪽 두 열은 10-Similar/10-Diverse 학습 조건에서의 대표 demonstration. 오른쪽은 평가용 다른 크기·모양 및 배치의 대표 장면이며 조작 사례를 보여 준다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>훈련 예시 수뿐 아니라 장면의 다양성, 평가 조건이 가능한 일반화 범위를 좌우한다. 이 그림은 few-shot 조건을 설명하며 결과가 얼마나 개선됐는지는 정량 표와 별도로 읽어야 한다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="fig.3-원문-수치를-재시각화-실제-grounding-suite">Fig.3 원문 수치를 재시각화 · 실제 grounding suite</h4>
<p>각 정책 접촉 조건·초기 조건은 원문 참조 · 10 trial/suite · x축 막대: 0–100 평균 점수(%)</p>
<div class="chart-row">
<span>TAM</span>
<div class="chart-track" aria-label="100%">
<div class="chart-bar" style="width:100%;background:#147e88">

</div>
</div>
<strong>100%</strong>
</div>
<div class="chart-row">
<span>MolmoBot</span>
<div class="chart-track" aria-label="45%">
<div class="chart-bar" style="width:45%;background:#7c8b9b">

</div>
</div>
<strong>45%</strong>
</div>
<div class="chart-row">
<span>NovaFlow</span>
<div class="chart-track" aria-label="0%">
<div class="chart-bar" style="width:0%;background:#bcbec3">

</div>
</div>
<strong>0%</strong>
</div>
<p>부분 성공 0.5점을 포함한다. 전체 현장 성공률이 아니라 한 suite의 평균 채점 점수.</p>
<p>원문 수치를 설명용으로 재구성 · <a href="https://arxiv.org/html/2612.22942v1#S3.F3">원문 그림·표</a></p>
</figure>

</div>

### 1. 이전 학습 자료와의 연결

Utonia는 현재 점군의 특징을 얻는 encoder 관점, PointWorld는 행동 조건에 따른 3D 세계 변화 예측 관점이었다. TAM은 3D 추적을 학습한 영상 기반 모델을 이용해서 미래 공간 표현과 행동을 한꺼번에 예측한다. 동일한 개념의 새 이름이 아니라 입력/출력의 역할 차이를 읽어야 한다.

### 2. 주요 아키텍처

<div class="diagram">

<div class="node">

**초기 관측**한 장의 RGB-D  
카메라 보정 → metric point map  
지시 + 로봇 상태

</div>

<div class="node">

**Tracker 기반 예측**초기 점과 정렬된 특징  
미래 프레임 대신 학습된 슬롯  
→ 미래 motion latent

</div>

<div class="node">

**두 출력 head**① 점의 이동량·가시성  
② 로봇 자세·그리퍼 행동

</div>

</div>

설명용 재구성 · Fig.1 / §3. 두 head는 같은 미래 특징을 읽는다. 예측한 점 궤적 파일을 다시 action head에 입력하는 직렬 구조가 아니다.

1.  **3D 기준 만들기:** 깊이 영상과 카메라 보정으로 픽셀을 초기 3차원 위치에 대응시킨다. 미터·센티미터 등 물리 단위를 유지하는 기준이 된다.
2.  **미래 슬롯:** 추적기라면 뒤 프레임이 있어야 하지만 여기서는 실제 미래 영상을 주지 않는다. 학습 가능한 슬롯이 미래 특징을 위한 입력 위치를 제공한다.
3.  **Motion latent:** 지시와 초기 장면에 따라 각 기준점의 향후 변화 정보를 담은 표현을 생성한다. 단순히 언어로 “오른쪽 이동”을 출력하는 것이 아니다.
4.  **두 가지 해석:** track head는 미래 점의 이동과 보이는 정도를, action head는 물체·목적지·로봇 도구의 관계와 초기 로봇 상태를 이용해 행동을 해석한다. 점별 token을 attention으로 모으고 시간적 맥락을 연결한다.
5.  **학습:** 추적기 사전 학습 후 motion 예측, 고정 backbone에서 action head 적합, 이후 공동 학습. 하나의 출력만 맞추는 것과 두 출력의 감독 신호를 함께 쓰는 것을 비교한다.

저자 도식의 개념을 다시 그린 그림; 실제 네트워크 텐서 크기나 계산 순서의 모든 세부를 표시하지 않는다.

### 3. 결과와 한계

<div class="grid">

<div class="card">

**4만**

synthetic MuJoCo demonstration. 초기 영상에 주요 물체가 보이도록 관측을 선정한 조건이 포함됨.

</div>

<div class="card">

**100 vs 45**

실제 grounding suite의 평균 채점 점수(부분 성공 포함, 과제군당 10개 동일 시작 조건); 범용 실세계 성공률로 읽지 않는다.

</div>

<div class="card">

**4.9초**

GH200에서 예측 horizon 전체 1회 추론. 비교 모델의 호출 1회는 최대 0.6초. 전체 추론시간과 첫 행동까지의 지연을 구분.

</div>

</div>

실제 실험은 고정 RGB-D 카메라와 Franka 로봇의 open-loop 실행을 포함한다. 희박한 산업용 LiDAR나 가려진 목표, 먼지, 변화하는 하중에서의 성능을 입증하지 않았다. 사전 학습 및 공동 학습의 GPU 요구량도 소형 서버와 다르다.

### 4. 예시: 같은 위치, 서로 다른 움직임

가상 상태 비교. 화살표는 현재 속도 방향이지 제어 명령이 아니다.

가정으로 주기 10초의 단순 사인파를 고려하자. 중심을 지나는 두 순간의 위치는 같아도 속도 부호가 다르다. 1초 뒤 위치는 각각 +0.59A, -0.59A(진폭 A)일 수 있다. 위치만 받는 결정론적 모델은 같은 입력에서 둘을 구별할 수 없다. 관측 역사나 독립 속도 측정이 필요하다. 이것은 TAM의 입력 부족을 논문의 결과로 단정하는 것이 아니라, 우리 설비의 정보 설계를 검토하는 교육용 반례다.

<div class="call test">

**첫 실험:** 가상 관측으로 동일 snapshot과 timestamped history를 비교한다. 후보 영역 미래 점군을 예측하거나 순위를 제안하되 독립 정답과 비교하고, 같은 추천 비율에서 틀린 추천과 보류를 계산한다. 고정 로프 구간과 길이가 바뀌는 구간은 분리한다. 주기 10초를 실제 고정 파라미터로 사용하지 않는다.

</div>

<span class="lesson-pill">확인 문제</span>세미나 확인 질문

<div class="lesson-details-body">

Q. TAM은 tracking만 하는 모듈인가? A. 아니다. 학습된 미래 특징을 공유해 점의 움직임과 로봇 행동을 예측한다. 이 구조를 점군 인코더와 결합하는 것은 별도 가설이다.

</div>

출처: [원문 Fig.1, §3, §4, App.C/J](https://arxiv.org/html/2612.22942) · [저자 프로젝트](https://cvlab-kaist.github.io/TAM/) · [HF](https://huggingface.co/papers/2612.22942). 원문은 공개 계획을 기술; 실제 다운로드 가능성/라이선스/오프라인 요구 검토는 미완료.

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

<div class="lesson-kicker">

<span class="num">06장</span> 판단 모델의 신뢰성

</div>

<span class="tag">05 · Jev · 신뢰성 / 인접 분야</span>

## Cheap to Adapt, Easy to Attack: 같은 계열 모델은 같은 실수를 할 수 있다

<div class="rl-source-mini">

**원전 · Cheap to Adapt, Easy to Attack**  
<a href="https://arxiv.org/pdf/2612.16507v1#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

<div class="q-core">

<span class="small">핵심 질문</span>공통 기반을 가진 여러 판단 모델의 일치가 독립된 검증 근거일까?

</div>

arXiv:2612.16507 · 원문 12/10 · HF 12/15 · 프리프린트 · 모델 보안 벤치마크

<div class="call">

**쉬운 비유.** 두 명의 검사원이 같은 교재로 교육받았다면 서로 다른 검사원이어도 특정 문제에서 같은 착각을 할 수 있다. 둘이 같은 답을 냈다고 독립적인 증거 두 개를 얻었다고 생각하면 위험하다.

</div>

<div class="visual-update">

### 원문 그림과 결과를 따라 읽기

그림 → 실제 논문 결과 → 다른 문제에 옮길 때의 해석. CC BY 도판만 첨부하고, 그 외는 해당 원문 링크로 확인.

<figure class="paper-evidence">
<h4 id="fig.2-공통-계보가-판단-오류에-미치는-관찰">Fig.2 · 공통 계보가 판단 오류에 미치는 관찰</h4>
<p>원문 삽화는 <a href="https://arxiv.org/html/2612.16507v1#S4.F2">이 번호의 그림 열기</a>에서 직접 확인. 재사용 권리 미확인으로 Git 사본에 이미지를 넣지 않음.</p>
<div class="source">
출처: <a href="https://arxiv.org/html/2612.16507v1#S4.F2">Han et al., Cheap to Adapt, Easy to Attack, arXiv:2612.16507v1, Fig.2</a> · arXiv 비독점 배포 라이선스 · 개인 학습/비평용 발췌; 재배포 권리 미확인
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>상단 heatmap은 연구에서 정한 이미지 변화 이후 처음 맞았던 판단이 뒤집힌 비율(ASR %). (a) 공통 조상 기반, (b) 특화 학습한 형제 모델 관련 비교. 하단 집계와 (d)에서 계보 유형별 차이를 읽는다. 같은 matched target 6개의 요약은 15.4/55.9/62.5%.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>독립적인 판단 근거라고 생각했던 두 모델이 계보가 같을 때 오류를 공유할 수 있다는 방어적 신호다. ASR은 연구 대상의 초기 정답 조건에 한정되며 일반 오판율·Jev 단독 오류율·현장 사고율은 아니다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="fig.3-중간-layer와-최종-판단-표현에서-차이">Fig.3 · 중간 layer와 최종 판단 표현에서 차이</h4>
<p>원문 삽화는 <a href="https://arxiv.org/html/2612.16507v1#S4.F3">이 번호의 그림 열기</a>에서 직접 확인. 재사용 권리 미확인으로 Git 사본에 이미지를 넣지 않음.</p>
<div class="source">
출처: <a href="https://arxiv.org/html/2612.16507v1#S4.F3">Han et al., Cheap to Adapt, Easy to Attack, arXiv:2612.16507v1, Fig.3</a> · arXiv 비독점 배포 라이선스 · 개인 학습/비평용 발췌; 재배포 권리 미확인
</div>
<div class="figure-reading">
<strong>그림을 읽는 순서</strong>
<p>가로축은 중간 언어 층 또는 최종 판정 표현, 세로축은 조건부 오류 비율. 각 점은 세 seed 평균, whisker는 그 범위. 왼쪽 그림의 최종 readout에서 형제 모델 관련 52.7, 조상 기준 12.9를 비교한다.</p>
<strong>무엇을 확인할 수 있고, 무엇은 아직 모르는가?</strong>
<p>최종 출력 단계의 학습에 따른 공통 민감도를 연구상 관찰했다. 이것이 모든 모델이나 모든 입력에서 독립 근거를 잃는다는 법칙은 아니다. 별도 센서·기하조건·현장 검증을 이용해야 한다.</p>
</div>
</figure>

<figure class="paper-evidence">
<h4 id="fig.2dtable-8-원문-수치를-재시각화-계보별-판단-변화">Fig.2(d)·Table 8 원문 수치를 재시각화 · 계보별 판단 변화</h4>
<p>같은 matched target 6개 · 3 seed 평균 · x축 막대: 0–100 조건부 ASR(%)</p>
<div class="chart-row">
<span>조상 기준</span>
<div class="chart-track" aria-label="15.4%">
<div class="chart-bar" style="width:15.4%;background:#6c839c">

</div>
</div>
<strong>15.4%</strong>
</div>
<div class="chart-row">
<span>형제 모델 관련</span>
<div class="chart-track" aria-label="55.9%">
<div class="chart-bar" style="width:55.9%;background:#d19b52">

</div>
</div>
<strong>55.9%</strong>
</div>
<div class="chart-row">
<span>대상 자체 기준</span>
<div class="chart-track" aria-label="62.5%">
<div class="chart-bar" style="width:62.5%;background:#a8aab0">

</div>
</div>
<strong>62.5%</strong>
</div>
<p>원래 맞았던 판단 중 연구에서 정한 이미지 변화 뒤 뒤집힌 비율. 일반 오판율·산업 사고율과 구분한다.</p>
<p>원문 수치를 설명용으로 재구성 · <a href="https://arxiv.org/html/2612.16507v1#S4.F2">원문 그림·표</a></p>
</figure>

</div>

### 1. 문제: 판단 모델은 빠르게 만들 수 있지만 독립적인가?

Typed Decision Model은 선정 논문 후보 중 하나 또는 확률을 반환한다. 최근 공부한 Jev 계열도 관련된 흐름이다. 확률은 입력에 대해 모델이 낸 점수이지, 법적/물리적 안전이나 장비가 실행됐다는 확인을 보장하지 않는다.

### 2. 구조적 관점: 공통 조상 → 여러 특화 모델

설명용 재구성 · 원문 §3–4. 특정 공격 방법이 아니라 공통 계보와 방어 관점을 중심으로 그린 구조.

저자는 이미지와 질문, 제한된 답 선택지를 받아 판단하는 공개 모델 및 상용 API를 연구한다. 여러 모델의 출발 checkpoint와 특화 학습 계보를 나누어 이미지 변화에 따른 판단 오류가 얼마나 공통으로 나타나는지 비교했다. 내부 계층을 분석한 결과 최종 판단 부분에서 계보 차이가 커진다는 관찰도 보고한다.

### 3. 결과: 기준은 처음에 맞았던 결정

<div class="barrow">

공통 조상 기준

<div class="track">

<div class="fill base" style="width:15.4%">

</div>

</div>

**15.4%**

</div>

<div class="barrow">

형제 모델 관련

<div class="track">

<div class="fill" style="width:55.9%">

</div>

</div>

**55.9%**

</div>

<div class="barrow">

대상 자체 기준

<div class="track">

<div class="fill base" style="width:62.5%">

</div>

</div>

**62.5%**

</div>

원문 Fig.2의 공통 대상 6개, 3 seed 평균. ASR은 원래 맞던 결정이 연구에서 설정한 이미지 변화 후 반전되는 비율이다. 대상 자체를 직접 알고 평가하는 조건은 비교 기준일 뿐이다. 저자들은 Jev를 포함한 상용 API도 별도로 평가했다. 55.9%는 Jev 자체의 단독 오류율이 아니다. 특정 도메인의 방어 학습은 도움이 됐지만 다른 도메인의 일관된 개선까지 입증한 것은 아니다. 이 결과는 산업 이미지의 전체 오판율도 아니다.

### 4. 우리에게 주는 방어적 의미

하위 모델 두 개가 같은 backbone에 기반하고 두 모델 다 현재 상태를 “준비됨”이라고 분류해도, 그 결과를 두 독립 센서처럼 취급하면 안 된다. 오류의 원인이 입력·학습에서 공유될 수 있기 때문이다. 안전 기능은 학습 모델 다수결이 아니라 독립 검증과 승인된 제어기 권한으로 분리할 필요가 있다.

<div class="tbl">

| 가상 검사 보드            | 모델 출력 예       | 독립 근거 판단                    |
|---------------------------|--------------------|-----------------------------------|
| A 대상의 최신 상태가 명확 | 두 모델 모두 ready | 현재 ID 및 규칙 확인 후 검토 후보 |
| 영상 일부 가려짐          | 두 모델 모두 ready | 근거 부족 → 보류                  |
| 이웃 B의 신호만 확인      | 두 모델 모두 ready | A 연결 근거 없음 → 보류           |

</div>

이 세 행은 고의적인 모델 공격을 구현하는 방법이 아니라 정상적인 센서 노이즈·가림·대상 연결 오류를 설명하기 위한 가상 방어 검증이다.

<div class="call test">

**첫 실험:** 비식별 합성 장면에서 흐림, 가림, 관측 누락, 다른 대상의 상태 표시를 포함하는 일반적 검증 세트를 만들고, 모델 간 동시 오판률 및 독립 상태 확인 후 보류 비율을 측정. 각 모델의 계보 기록과 ground truth를 보관하고 높은 확신만으로 실행 권한을 주지 않는다.

</div>

<span class="lesson-pill">방법 자세히</span>연결 읽기: Jev에서 또 하나의 검증 관점

<div class="lesson-details-body">

이번 주 HF 신규 선택이 아닌 12/6 공개된 [Can Decision Models Authorize Actions Safely When Visual Relations Change?](https://arxiv.org/html/2612.10068v1#S4.SS4)는 한 조건만 고쳐도 다른 요구사항이 남아 있으면 결정을 유지해야 한다는 진단을 제시한다. 선택된 12개 그룹에서 Jev 1.14는 충분한 수정 후 7그룹에서 올바르게 승인했지만 그중 5그룹은 다른 조건이 남은 비교에서도 승인했다. 선정된 소규모 이미지 진단이지 현장 사고율이 아니다.

</div>

출처: [원문 §3–5, Fig.2, Table 8](https://arxiv.org/html/2612.16507v1) · [HF](https://huggingface.co/papers/2612.16507). 저자 프로젝트/코드 링크는 HF/원문 참고; 본 자료는 재현용 공격 절차를 다루지 않는다. 상용 모델의 폐쇄망 제공 여부 및 개별 모델 평가 조건은 별도 검토.

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

<div id="map" class="section block lesson-chapter" chapter-label="연구 연결">

<div class="lesson-kicker">

<span class="num">07장</span> 연구 연결

</div>

<span class="tag">SYNTHESIS · 제안은 검증과 분리</span>

## 다섯 편을 하나의 설비 자율화 연구로 연결

<div class="q-core">

<span class="small">핵심 질문</span>다섯 편의 발견을 통제 가능한 설비 자율화 인터페이스로 어떻게 옮길까?

</div>

<div class="diagram">

<div class="node">

**System 2+ / Recipe**운전법·순서  
공통 스킬 지식  
Planner Context + OpenSauce

</div>

<div class="node">

**System 1 / Skill**3D 인지 및 예측  
TAM / 기존 알고리즘  
제어 후보 제안

</div>

<div class="node">

**Execution boundary / System 0**Fermata의 교훈  
준비 근거·현재 작업·독립 검증  
기존 PLC 인터록

</div>

</div>

연구용 역할 매핑. 논문 다섯 편을 그대로 결합해 검증된 시스템이라는 뜻이 아니다. Jev 판단 모델은 상위 또는 중간에서 근거를 제공할 수 있지만 독립 안전 기능이 아니다. 범용 Edge 서버는 가능한 배치 옵션 중 하나.

<div class="tbl">

| 논문                  | 가져올 것                            | 직접 가져오지 말 것                         | 최초 검증 산출물                     |
|-----------------------|--------------------------------------|---------------------------------------------|--------------------------------------|
| Planner Context       | 하위가 모르는 새 정보·적절한 맥락    | 긴 프롬프트가 범용 해결이라는 가정          | 동일 장면·다른 recipe 비교표         |
| OpenSauce             | 작업 지식 / 관측·실행 계약 분리      | 무조건 자동 이전                            | 두 fake adapter 이식 실험            |
| Fermata               | 실행 전환 타이밍과 action chunk 확인 | 모든 waypoint 완전 정지                     | 신선한/늦은/잘못된 근거 replay       |
| TAM                   | 3D 기준점과 미래 특징                | 실물 open-loop 이식, RGB-D를 LiDAR와 동일시 | snapshot vs history 예측 비교        |
| Typed Decision Models | 계보·공통 오류·독립 검증             | 모델 다수결=안전                            | 가림·근거 누락 시 동시오류 및 보류율 |

</div>

### 공개·합성 환경에서의 검증 예시

1.  **1주차:** 하위 스킬 입력과 출력의 의미를 도식화한다. 현재 작업 ID, recipe 버전, 관측/수신 시각, 검증된 상태와 예측 상태를 구분한다. 공개·합성 데이터만 사용한다.
2.  **2주차:** 완전히 합성된 두 mock 설비에서 같은 recipe를 사용한다. 먼저 정상 이벤트, 이후 누락·늦은 정보·중복 결과를 비교해 같은 문서로 두 번째 엔지니어가 활용할 수 있는지 측정한다.
3.  **3주차:** 공간인지 연구는 현재 장면에서 유용한 후보를 고르는 baseline을 만든다. 기하 baseline, 학습 모델, 시간정보 ablation을 동일 데이터·동일 평가 기준으로 비교한다. 장치 명령 없이 추천/보류만 채점한다.
4.  **4주차:** 새 모델 채택은 점수뿐 아니라 실패 원인 표시, 계산 지연, 유지 비용, 폐쇄망 내 사용 가능성까지 고려해 결정한다. 별도의 현장 안전 검증과 승인 없이 실장치 적용으로 넘어가지 않는다.

<div class="call">

**토론 질문:** 모델이 바꾸어야 할 것은 판단 방식인가, 전달하는 정보인가, 실행 전에 확인하는 조건인가? 이번 주 논문들은 셋을 한 문제로 뭉치지 말아야 한다는 공통 인사이트를 준다.

</div>

<span class="lesson-pill">방법 자세히</span>선정 범위 및 보류한 후보

<div class="lesson-details-body">

### 선정 범위와 보류한 후보

HF W51에서 해당 주 등록된 논문을 중심으로 5편을 선정했다. 재사용·계층 간 인터페이스·스킬 타이밍·공간 예측·판단 신뢰성의 서로 다른 문제를 분담한다. 360°-JEPA와 AuxGeoWAM도 관련되지만 이번 호는 중복 주제를 줄였다. JEPA는 latent prediction 계열이며 Jev/System One과 다른 개념이다. 모든 선정 논문의 출판 심사/산업 현장 검증은 확인되지 않았다. 원문 결과의 하위 과제/조건·sample size 차이를 고려하고, 코드·가중치·라이선스와 현장 배치 가능성을 별개로 확인해야 한다.

[HF W51](https://huggingface.co/papers/week/2026-W51) · [IDTA 표준 템플릿(기존 재사용 계약 비교용)](https://github.com/admin-shell-io/submodel-templates) · [처음으로](#top)

</div>

</div>

주간 자율화 논문 리포트 · 1호 · 2026년 12월 21일 KST  
연구용 독서 자료. 비교표와 사례는 공개 논문을 바탕으로 설명하며, 가상 수치·모형은 실제 설비 성능 또는 제어 조건이 아니다.

</div>

<div id="shelf-tech-lab" class="section">

<div class="ey">

TECHNICAL LAB · 계산을 직접 따라가기

</div>

## 독립적인 판단과 제어 검증을 구별하는 평가 지표

<div class="math">

False accept = FP / (FP + TN)

</div>

FP: 실제 불가능한 후보를 승인 · TN: 실제 불가능한 후보를 거절. 전체 위험 후보 40개를 가정한다. 승인 오류와 정답률이 서로 다른 이유를 파악한다. 원문 실측값이 아닌 교육용 계산이다.

위험 후보 중 잘못 승인한 수 FP · <span id="shelf-lab-value">2</span>

<div id="shelf-lab-output" class="lab-output" aria-live="polite">

</div>

의사코드 · 계산과 검증 절차

    1. 슬라이더에서 합성 입력 v를 읽는다.
    2. 위 수식과 고정된 정의로 결과를 계산한다.
    3. 입력을 바꿔 어떤 항이 변하고 어떤 항이 고정되는지 확인한다.

실제 학습 모델을 호출하지 않는 교육용 수치 계산이다.

수식·입력·결과는 원리를 설명하기 위한 합성 예제이며 논문 성능이나 실제 장치의 동작을 재현하지 않는다.

</div>

**다음에 연결해서 읽을 자료**<a href="Jev.html" class="shelf-inline">Jev 계열 선행연구 ↗</a><a href="Vision-to-Action-8h.html" class="shelf-inline">시각에서 행동까지 · 8시간 워크북 ↗</a><a href="Weekly-02.html" class="shelf-inline">월요 논문 세미나 02 · 스킬과 계층형 자율화 ↗</a>

<div class="shelf-copyright">

공개 연구 기반 교육자료. 논문의 원문 도판(허가된 CC BY 4.0)은 본문에 출처·변경 사항을 표시했으며 [라이선스 원문](https://creativecommons.org/licenses/by/4.0/)을 따른다. 원문과 자체 재구성 도식 및 가상 예제는 구별된다. 해당 자료는 실제 산업 프로젝트의 구현·실험 결과가 아니다.  
[연구 서재 홈](../index.html)

</div>
