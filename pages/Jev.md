# Jev 계열 선행연구

[HTML 교재](Jev.html) · [연구 서재](../index.html)

<div id="rl-overview">

<div class="rl-kicker">

RESEARCH NOTES · 판단·행동·미래 예측 · ALPAMAYO-STYLE

</div>

# Jev 계열 선행연구

2026-12-18 · 그림 중심 읽기 / 수식과 의사코드 / 상세 모드

<div class="rl-question">

핵심 질문 · 제한된 답의 확률을 한 번에 계산하는 모델에서 confidence와 calibration을 어떻게 구별할까?

</div>

## 01 · 원전부터 확인하기

<div class="rl-source-list">

<div class="rl-paper-card rl-hascover">

<a href="https://proceedings.mlr.press/v70/guo17a/guo17a.pdf#page=1" class="rl-cover-link" target="_blank" rel="noopener"></a>

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**On Calibration of Modern Neural Networks**

원문 PDF 첫 페이지 · CC BY 4.0 · 크기/압축 조정

<a href="https://proceedings.mlr.press/v70/guo17a/guo17a.pdf#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">라이선스</a> · [본문 해설 ↓](#common)

</div>

</div>

<div class="rl-paper-card rl-hascover">

<a href="https://proceedings.mlr.press/v306/zhu26ba.html" class="rl-cover-link" target="_blank" rel="noopener"></a>

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**FreeRet: MLLMs as Training-Free Retrievers**

원문 PDF 첫 페이지 · CC BY 4.0 · 크기/압축 조정

<a href="https://proceedings.mlr.press/v306/zhu26ba.html" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">라이선스</a> · [본문 해설 ↓](#mjev)

</div>

</div>

<div class="rl-paper-card rl-hascover">

<a href="https://proceedings.mlr.press/v139/schlag21a/schlag21a.pdf#page=1" class="rl-cover-link" target="_blank" rel="noopener"></a>

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Linear Transformers Are Secretly Fast Weight Programmers**

원문 PDF 첫 페이지 · CC BY 4.0 · 크기/압축 조정

<a href="https://proceedings.mlr.press/v139/schlag21a/schlag21a.pdf#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">라이선스</a> · [본문 해설 ↓](#mem)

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

Calibration · Fig. 1 (PDF p.1) 원문 · PMLR 출판본 CC BY 4.0 · 원문 그림 영역 발췌·크기 조정 · 출판권 안내 · CC BY 4.0

원문과 비교하며 각 모듈의 연결 순서를 읽는다. 공식 그림·출처·실험의 상세 해설은 아래 본문을 참조.

</div>

</div>

<div class="rl-flow" aria-label="설명용 데이터 흐름">

<div>

**관측+질문**<span class="small">이미지/상태</span>

</div>

<div>

**후보 집합 C**<span class="small">명시적 선택지</span>

</div>

<div>

**로짓 ℓ**<span class="small">후보별 점수</span>

</div>

<div>

**확률·보류**<span class="small">검증된 판단</span>

</div>

</div>

설명용 구조도. 실제 논문 파라미터·입력 조건·학습 방법은 각 원문과 본문을 참고한다.

## 03 · 기술 심화 \| 수식과 텐서 흐름

<div class="rl-equation" role="math">

p_i = exp(ℓ_i/T) / Σ_j exp(ℓ_j/T); Brier = (1/m)Σ_n(p_n−y_n)²

</div>

ℓ_i  
선택지 i의 score/logit. 공개 구현에 따라 산출 방식이 다름.

T  
temperature. 값이 커지면 분포가 부드러워진다.

p_n,y_n  
이진 사건의 예측 확률과 독립 정답(0/1).

m  
별도 validation/test에서 비교한 샘플 수.

계산 예시 · 의사코드 자세히

세 후보 로짓 \[2,1,0\]에서 T=1이면 \[0.665,0.245,0.090\] 근사. 후보 A를 0.665로 고른다고 물리적으로 66.5% 안전이라는 뜻은 아니다. 실제 정답률과 calibration을 별도 표본에서 측정한다.

    logits = decision_model(observation, candidates)
    p = softmax(logits / temperature)
    choice = argmax(p)
    if observation_is_stale or evidence_insufficient:
        return DEFER
    return typed_decision(choice, probabilities=p)

입출력 및 계산 흐름을 설명하기 위한 의사코드이며 모델 전체의 실제 구현 또는 검증 결과가 아니다.

<div class="rl-caution">

**헷갈리기 쉬운 핵심**  
공개 Jev 계열의 모델·SDK·논문과 독립된 개념을 구분한다. 보정은 실제 해당 과제 분포의 독립 정답으로 검증해야 하며 생성 텍스트 생략이 안전 보증은 아니다.

</div>

관련 개념: [QKV 입문](QKV.html) · [KV 캐시 특집](KV-Cache.html) · [VLM 03 · 시각·언어 연결과 토큰 압축](VLM-03.html)

[본문으로 이어서 읽기 ↓](#common)

</div>

<div class="rl-reading-divider">

DETAILED PAPER WALKTHROUGH · 원문 그림, 방법, 실험과 해석

</div>

<div class="shelf-bar">

[← 연구 서재](../index.html)판단·행동·미래 예측 · 2026-12-18

<div>

[기술 실습 ↓](#shelf-tech-lab) · [연관 교재 ↓](#shelf-related-end)

</div>

</div>

<div id="lesson-content">

<div id="top" role="main">

<div class="lesson-hero">

<div class="eyebrow">

공개 연구 기반 세미나 · 2026.12.18

</div>

# Jev 계열을 읽기 위한 선행 연구 지도

화면을 판별하는 Vev, 후보 위치를 좁히는 MJev-Spatial, 이전 사건을 기억하는 MemJev. 세 모델이 공유하는 출발점과 갈라지는 곳을, 한 건의 입력을 끝까지 따라가며 이해한다.

기본 화면에서는 개념, 주요 도식, 결과와 적용 방법을 먼저 읽습니다. 상단 상세 내용을 켜면 방법·심화·확인 문제를 한꺼번에 펼칠 수 있습니다. 각 항목은 따로 펼치거나 접을 수도 있습니다.

<div class="evnote">

**2026.12.23 그림 중심 개정판**

각 장 시작에 원문 Figure와 그 읽는 순서·해석·적용 한계를 추가했다. 숫자 비교는 원문 값으로 다시 그린 그래프다. 저장소용 사본: 공개 재사용 권리가 확인된 출판본만 그림을 내장하고 나머지는 원문 링크를 제공한다.

</div>

</div>

<div id="map" class="section lesson-chapter" chapter-label="독서 지도">

<div class="lesson-kicker">

<span class="num">01장</span> 독서 지도

</div>

<span class="tag">00 · 독서 지도</span>

## 세 이름을 구분하는 가장 빠른 방법

<div class="q-core">

<span class="small">핵심 질문</span>Vev·MJev·MemJev는 각각 어떤 질문에 답하며 무엇을 출력할까?

</div>

로봇 작업에서 판단 모델을 연결하기 전에, 이 가이드는 **그 그림을 읽으려면 먼저 무엇을 이해해야 하는지**에서 출발한다. 처음엔 공통 뿌리를 읽고, 관심 있는 갈래 하나만 따라가도 된다.

<div class="scroll">

| 갈래                                        | 읽는 순서                                                  | 원래 자료를 다시 열면 보이는 것                                              |
|---------------------------------------------|------------------------------------------------------------|------------------------------------------------------------------------------|
| Vev · 지금 화면에 무엇이 있나?              | Transformer/LLM의 다음 토큰 → VLM → 점수 보정              | 같은 Qwen 계열에서도 답변을 생성하는 대신 정해진 답 토큰만 읽을 수 있는 이유 |
| MJev-Spatial · 정확히 어디인가?             | Q·K 매칭 → FreeRet → 위치를 나누는 3단계 선택              | 점수식에서 왜 V가 빠지고, 왜 이미지를 잘라 다시 넣는지                       |
| MemJev · 전에 본 사건이 지금 무엇을 바꾸나? | Vev → Fast Weight/Gated DeltaNet → RoboMME와 계층형 피드백 | 최근 영상과 누적 상태가 어떻게 만나고, 하위 정책은 왜 그대로인지             |

</div>

**계보를 읽는 법.** **직접 사용:** MemJev는 공개된 Vev 계열의 판단 VLM을 바탕으로 한다. **논문이 밝힌 동기:** MJev-Spatial은 FreeRet의 표현 추출 관찰에서 동기를 얻었다. **설명용 연결:** Pointer Networks와 Qwen2-VL은 이해를 돕는 선행 사례이지, 해당 모델을 그대로 가져다 썼다는 뜻이 아니다. TypeSafe Jev의 API·발표와 모델 내부 구현 추정도 구분한다.

원문 · [TypeSafe Jev 공개 발표](https://typesafe.ai/blog/introducing-system-one-models-and-jev) · [Vev 코드·원리·평가](https://github.com/Xiaooolong/vev#how-it-works) · [MJev-Spatial §3, 그림 2](https://arxiv.org/html/2610.22276v2#S3) · [MemJev §3, 식 2–5·그림 2](https://arxiv.org/html/2611.35688#S3)

[↑ 읽는 순서로](#top)

</div>

<div id="common" class="section lesson-chapter" chapter-label="공통 뿌리">

<div class="lesson-kicker">

<span class="num">02장</span> 공통 뿌리

</div>

<span class="tag">01 · 공통 뿌리</span>

## 어텐션, 다음 토큰, 판단 점수는 어디서 갈라지나?

<div class="rl-source-mini">

**원전 · On Calibration of Modern Neural Networks**  
<a href="https://proceedings.mlr.press/v70/guo17a/guo17a.pdf#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a> · 위 첫 페이지 캡처와 함께 읽기

</div>

**연결해서 읽기**<a href="QKV.html" class="shelf-inline">QKV 입문 ↗</a>

<div class="papev">

<div class="evhead">

원문 그림으로 읽는 논문 · Figure walkthrough

</div>

<figure>
<h4 id="transformer-fig.-1">Transformer · Fig. 1</h4>
<div class="evlink">
<a href="https://arxiv.org/html/1706.03762#S3.F1">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>아래 입력 임베딩과 위치 정보에서 시작해 왼쪽 인코더·오른쪽 디코더의 반복 블록을 따라가자. 맨 위 Linear와 Softmax가 어휘별 출력 확률을 만든다.</p>
<strong>② 해석과 적용 한계</strong>
<p>2017년 원래 번역 모델은 인코더·디코더 구조다. 오늘날 디코더 전용 LLM과 전체 구조가 동일하다는 뜻은 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/1706.03762#S3.F1">Transformer · Fig. 1 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="transformer-fig.-2-좌우">Transformer · Fig. 2 (좌·우)</h4>
<div class="evlink">
<a href="https://arxiv.org/html/1706.03762#S3.F2">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>왼쪽 그림을 아래부터 읽자. Q·K 내적→스케일→마스크→소프트맥스가 참조 비중이고, 마지막 MatMul에서 V를 섞는다. 오른쪽은 여러 헤드 병렬 계산과 합치기다.</p>
<strong>② 해석과 적용 한계</strong>
<p>MJev는 이 마지막 어텐션의 후보 비교용 Q·K 점수에 주목한다. 원래 그림 자체가 후보 분류를 수행하는 모델은 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/1706.03762#S3.F2">Transformer · Fig. 2 (좌·우) 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="qwen2-vl-fig.-3-m-rope">Qwen2-VL · Fig. 3 M-RoPE</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2409.12191#S2.F3">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>왼쪽 영상의 시간(t)과 높이(h)·너비(w)를 위치 인덱스로 표시한다. 오른쪽 텍스트 위치와 달리 이미지·영상 토큰은 공간과 시간 순서의 분리 표현이 필요하다.</p>
<strong>② 해석과 적용 한계</strong>
<p>픽셀 좌표가 그대로 3D 공간 좌표나 물리 거리가 되는 것은 아니다. Qwen2-VL은 Vev의 Qwen3.5 예시와 같은 체크포인트도 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2409.12191#S2.F3">Qwen2-VL · Fig. 3 M-RoPE 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="qwen2-vl-fig.-4-입력-해상도">Qwen2-VL · Fig. 4 입력 해상도</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2409.12191#S3.F4">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>x축 최소 픽셀 수, y축 각 평가 점수. InfoVQA는 일부 범위에서 상승하지만 HallBench, OCRBench, MMMU는 같은 형태가 아니다.</p>
<strong>② 해석과 적용 한계</strong>
<p>큰 이미지가 모든 과제에 무조건 좋지 않다. 표지판 크기와 재인코딩 비용을 같은 데이터로 측정해야 한다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2409.12191#S3.F4">Qwen2-VL · Fig. 4 입력 해상도 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="calibration-fig.-1-pdf-p.1">Calibration · Fig. 1 (PDF p.1)</h4>
<div class="evimg">
<a href="https://proceedings.mlr.press/v70/guo17a/guo17a.pdf#page=1"></a>
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>위는 신뢰도 히스토그램, 아래는 신뢰도 구간(x)과 실제 정확도(y). 대각선은 이상적 보정, 붉은 간격은 과신 또는 과소신을 나타낸다. CIFAR-100에서 오른쪽 ResNet은 분류 오차가 낮으나 높은 신뢰도 구간이 실제 정확도와 차이 난다.</p>
<strong>② 해석과 적용 한계</strong>
<p>정확도가 높아도 확률이 맞는 것은 아니다. 0.8 점수를 실제 안전 확률로 사용하기 전에 대상 도메인 검증·보정이 필요하다.</p>
</div>
<figcaption><a href="https://proceedings.mlr.press/v70/guo17a/guo17a.pdf#page=1">Calibration · Fig. 1 (PDF p.1) 원문</a> · PMLR 출판본 CC BY 4.0 · 원문 그림 영역 발췌·크기 조정 · <a href="https://proceedings.mlr.press/pmlr-license-agreement.html">출판권 안내</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

</div>

<div class="q-core">

<span class="small">핵심 질문</span>언어 생성에서 선택 점수를 얻는 과정에 어떤 공통 원리가 있을까?

</div>

### 선행 연구 ① Transformer: Q는 질문, K는 비교 기준, V는 꺼낼 정보

Q와 K를 내적하면 얼마나 관련 있는지 점수가 나온다. 일반 어텐션은 점수를 정규화하고 V들을 섞어 다음 층의 표현을 만든다. 하지만 관련성 점수 그 자체도 쓸 수 있다. V를 꺼내기 전의 Q·K 점수만 후보 순위로 쓰는 것이 MJev를 읽을 때 필요한 발상이다. ‘K/V 캐시’는 이미 계산한 K·V를 다시 쓰는 저장 방법이고, Q·K 점수를 답으로 읽는 방법과는 별개다.

<figure>
<div class="flow">
<div>
<strong>일반 생성</strong><span>문맥 처리 → 어휘 전체 점수 → 실제 토큰 생성 → 반복</span>
</div>
<div>
<strong>Vev / MemJev의 선택 읽기</strong><span>정해진 답 토큰의 점수만 뽑아 정규화 → 답 생성 없이 반환</span>
</div>
<div>
<strong>MJev의 후보 매칭</strong><span>마지막 어텐션의 Q와 각 후보 K를 비교 → 후보별 점수</span>
</div>
</div>
<figcaption>설명용: 모델에서 어느 출력을 꺼내느냐에 따라 쓰임이 달라진다.</figcaption>
</figure>

### 선행 연구 ② VLM: 사진을 입력할 수 있다는 건 무엇인가

Qwen2-VL 사례를 보면 사진은 먼저 시각 인코더에서 패치 특징이 되고, 인접 특징을 합쳐 시각 토큰으로 바뀐다. 그 다음 텍스트 질문과 같이 디코더에 들어간다. 따라서 정답 토큰을 실제로 생성하지 않아도 화면을 전처리하고 인코딩하고 문맥을 읽는 계산은 남는다. Qwen2-VL은 여기서 비유가 아닌 공개 예시이며, Vev/MJev가 기반으로 하는 Qwen3.5와 같은 체크포인트라고 읽으면 안 된다.

### 선행 연구 ③ Calibration: 0.9라는 점수를 왜 그대로 믿으면 안 되나

잘 보정됐다는 건 0.9 근처를 준 사례를 모아보면 실제로도 대략 90%가 맞았다는 뜻이다. Guo 등의 연구는 높은 분류 정확도와 잘 맞는 확률이 별개라고 보여 주고, 검증 데이터에서 로짓의 온도 조정으로 보정하는 방법을 다룬다. 예를 들어 0.9대 사례 100개 중 70개가 맞으면 과신이다. 운용 환경이나 대상이 바뀌면 이 보정도 다시 확인한다.

**핵심 구분.** 선택지 밖의 문자열을 안 내보내는 것과, 선택한 답이 사실인 것, 그 점수가 실제 신뢰도와 맞는 것은 세 가지 다른 문제다. 보정도 틀린 순위를 자동으로 고치거나 가려진 물체를 보이게 해주지 않는다.

원문 · [Attention Is All You Need §3.2](https://arxiv.org/html/1706.03762#S3.SS2) · [Qwen2-VL §2](https://arxiv.org/html/2409.12191#S2) · [Guo et al., Calibration (2017)](https://proceedings.mlr.press/v70/guo17a.html)

[↑ 읽는 순서로](#top)

</div>

<div id="vev" class="section lesson-chapter" chapter-label="Vev">

<div class="lesson-kicker">

<span class="num">03장</span> Vev

</div>

<span class="tag">02 · 갈래 A / 공개 소프트웨어</span>

## Vev: 답안 칸을 읽는 시각 판단기

<div class="papev">

<div class="evhead">

원문 그림으로 읽는 논문 · Figure walkthrough

</div>

<figure>
<h4 id="vev-공식-readme-데모-이미지-checkout-screenshot">Vev · 공식 README 데모 이미지 (checkout screenshot)</h4>
<div class="evlink">
<a href="https://github.com/Xiaooolong/vev#quick-start">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>가상 결제 화면의 붉은 오류 배너를 보자. 이 한 이미지에 성공 또는 실패인지 닫힌 질문을 주고, 해당 답만 정규화해 읽는 공개 예시다.</p>
<strong>② 해석과 적용 한계</strong>
<p>실제 계정·결제정보가 아닌 저장소의 데모 화면이다. 이런 화면 확인이 실제 결제처리의 완료 신호를 대신하는 것은 아니다. Vev는 원문 논문이 아닌 소프트웨어 개발자 공개 자료다.</p>
</div>
<figcaption><a href="https://github.com/Xiaooolong/vev#quick-start">Vev · 공식 README 데모 이미지 (checkout screenshot) 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="vev-공개-vision-평가-분류-과제별-정확도">Vev 공개 Vision 평가: 분류 과제별 정확도(%)</h4>
<div class="evbar">
<span>UI 스위치 · Qwen3.5-4B</span><span class="evtrack"><em></em></span><strong>90.1%</strong>
</div>
<div class="evbar">
<span>UI 스위치 · vev-4b-v2</span><span class="evtrack"><em></em></span><strong>92%</strong>
</div>
<div class="evbar">
<span>생성 이미지 요소 · Qwen3.5-4B</span><span class="evtrack"><em></em></span><strong>69%</strong>
</div>
<div class="evbar">
<span>생성 이미지 요소 · vev-4b-v2</span><span class="evtrack"><em></em></span><strong>67.3%</strong>
</div>
<div class="evnote">
같은 점수 읽기 방식의 개발자 공개 정확도(800/1027문항). 개선이 과제마다 다르며 Decision Index 공개 점수는 별도 지표다.
</div>
<figcaption><a href="https://github.com/Xiaooolong/vev#images">저자 수치 원문</a> · 자체 재시각화</figcaption>
</figure>

</div>

<div class="q-core">

<span class="small">핵심 질문</span>새 문장을 만들지 않고 정해 놓은 답을 평가하려면 어떻게 해야 할까?

</div>

핵심 선행 개념: **다음 토큰 로짓 + 제한된 답안 정규화 + 보정.** Vev 점수 읽기와 데모를 이해하는 데 필요한 순서다.

<figure>
<div class="flow">
<div>
<strong>상태 준비</strong><span>이미지·텍스트·JSON과 질문 및 선택지</span>
</div>
<div>
<strong>Qwen3.5 기반 VLM</strong><span>사진 토큰과 프롬프트를 읽고 답안 위치의 로짓 계산</span>
</div>
<div>
<strong>제한 정규화</strong><span>Yes/No 또는 A/B/C 등 해당 유형에 허용된 토큰만 선택</span>
</div>
<div>
<strong>응용 로직</strong><span>후보 순위·점수와 관측 조건을 보고 표시/보류. 실행은 별도</span>
</div>
</div>
<figcaption>공개 Vev의 점수 읽기를 재구성한 도식.</figcaption>
</figure>

### 숫자로 따라가기: ‘표지가 확인되나?’

토큰 전체 분포에서 허용 답안 A=있음이 0.36, B=없음이 0.09, 다른 문자열이 0.55였다고 하자. 허용 답안 두 개만 다시 정규화하면 A=0.80, B=0.20이다. 실제 답변을 생성하지 않아도 얻을 수 있지만, 이 0.80은 **주어진 선택지 안에서의 상대 점수**다. 화면이 가려져 둘 다 불확실해도 둘 중 하나를 골라야 하면 점수가 나올 수 있다.

<div class="formula">

제한 정규화(설명 예) = 0.36 ÷ (0.36 + 0.09) = 0.80

</div>

1.  **선행 기술이 재사용되는 곳**  
    LLM 어휘 출력부와 VLM 인코더를 그대로 활용하는 발상이다. 공개 Vev는 Qwen3.5에 LoRA로 답안 점수 읽기에 맞추며 별도 분류 헤드를 추가하지 않는다고 설명한다.
2.  **Vev가 실제로 더한 것**  
    형식이 정해진 질문을 입력으로 받아 답 토큰만 읽고, 여러 질문은 배치로 처리한다. vev-4b-v2에는 8개 full-attention 층에서 상태 토큰을 양방향으로 보는 설정과 일부 입력을 반복 배치하는 방식이 공개돼 있다. 이를 모든 Vev 버전이나 MemJev의 추론 규칙으로 복사하면 안 된다.
3.  **TypeSafe Jev와 같은 것/다른 것**  
    API 모양이 비슷하므로 연동 인터페이스 비교는 가능하다. 하지만 가중치, 학습 목적, 결과·보정이 같다는 뜻은 아니다. Jev의 RLCD는 개발사 발표의 학습 설명이고, Vev의 공개 LoRA와는 별개다.
4.  **데모를 읽는 법**  
    Vev가 붙은 데모는 화면을 나눠 각 영역의 질문에 답하고, 그 바깥의 고정 로직이 행동을 결정한다. 이 구분이 중요한 이유는 관찰 점수가 곧 액션 정책이 아니기 때문이다.

<div class="scroll">

| 저자 공개 평가 예                        | Qwen3.5-4B 기준 | vev-4b-v2 | 해석                                     |
|------------------------------------------|-----------------|-----------|------------------------------------------|
| UI 스위치 상태 (800문항)                 | 90.1%           | 92.0%     | 현재 화면의 닫힌 질문                    |
| 생성 이미지에 특정 요소 존재 (1,027문항) | 69.0%           | 67.3%     | 같은 방식이 모든 과제에서 더 낫지는 않음 |

</div>

개발자 보고의 동일 점수 읽기 비교. 공개 vision suite의 H800 중간값은 101 ms(단문항, 최대 1.6MP, 클라이언트 이미지 인코딩 포함). 설비 주기나 다른 GPU의 성능이 아니다. 공개 코드와 가중치 조건도 다르다: 코드 Apache 2.0, 공개 가중치 CC BY-NC 4.0으로 표기돼 있으므로 실제 산업·상용 적용 가능 여부를 별도로 확인해야 한다.

**일반적인 적용 예.** 입력이 충분히 보이는지, 관측 시점이 새것인지 먼저 확인하고, 모델에는 ‘보임/안 보임/판단 불가’처럼 답의 의미가 겹치지 않는 질문을 준다. ‘확인 안 됨’을 ‘없다’로 바꾸지 않는다. 점수는 별도 검증·로그에 남긴다.

원문 · [Vev 코드·원리·평가](https://github.com/Xiaooolong/vev#how-it-works) · [vev-4b-v2 모델 카드](https://huggingface.co/CountingSheep/vev-4b-v2) · [TypeSafe Jev 공개 발표](https://typesafe.ai/blog/introducing-system-one-models-and-jev) · [Guo et al., Calibration (2017)](https://proceedings.mlr.press/v70/guo17a.html)

<span class="lesson-pill">확인 문제</span>확인: 0.80이 나왔으니 안전 확률 80%인가?

<div class="lesson-details-body">

아니다. 모델이 답안 사이에서 낸 점수다. 무엇을 관측할 수 있었는지, 어떤 데이터에서 보정했는지, 현장 상태가 유효한지는 별개다.

</div>

[↑ 읽는 순서로](#top)

</div>

<div id="mjev" class="section lesson-chapter" chapter-label="MJev-Spatial">

<div class="lesson-kicker">

<span class="num">04장</span> MJev-Spatial

</div>

<span class="tag">03 · 갈래 B / 공간 판단 논문</span>

## MJev-Spatial: 선택지의 내용과 질문을 직접 맞춰보는 모델

<div class="rl-source-mini">

**원전 · FreeRet: MLLMs as Training-Free Retrievers**  
<a href="https://proceedings.mlr.press/v306/zhu26ba.html" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a> · 위 첫 페이지 캡처와 함께 읽기

</div>

**연결해서 읽기**<a href="VLM-03.html#c2" class="shelf-inline">VLM 03 · 시각·언어 연결과 토큰 압축 ↗</a>

<div class="papev">

<div class="evhead">

원문 그림으로 읽는 논문 · Figure walkthrough

</div>

<figure>
<h4 id="freeret-fig.-1-pdf-p.2">FreeRet · Fig. 1 (PDF p.2)</h4>
<div class="evimg">
<a href="https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhu26ba/zhu26ba.pdf#page=2"></a>
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>왼쪽 위의 기존 학습형 검색·랭킹 모델과 왼쪽 아래의 FreeRet을 비교하자. 사전학습 MLLM에서 임베딩 검색과 객관식 재순위를 수행하는 쪽이 FreeRet이다. 오른쪽은 MME-Bench 36개 데이터셋의 성능과 학습 데이터 규모 비교다.</p>
<strong>② 해석과 적용 한계</strong>
<p>검색 모델 비교이며 MJev의 산업 위치 정확도 평가가 아니다.</p>
</div>
<figcaption><a href="https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhu26ba/zhu26ba.pdf#page=2">FreeRet · Fig. 1 (PDF p.2) 원문</a> · PMLR 출판본 CC BY 4.0 · 원문 그림 영역 발췌·크기 조정 · <a href="https://proceedings.mlr.press/pmlr-license-agreement.html">출판권 안내</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

<figure>
<h4 id="freeret-fig.-2-pdf-p.4">FreeRet · Fig. 2 (PDF p.4)</h4>
<div class="evimg">
<a href="https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhu26ba/zhu26ba.pdf#page=4"></a>
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>왼쪽은 인접 층 hidden state 유사도와 LM head 정렬, 오른쪽은 250쌍 동의어의 hidden state 유사도. 마지막 MLP 이후 의미 유사도가 떨어지고 어휘 예측에 가까워지는 관찰이다.</p>
<strong>② 해석과 적용 한계</strong>
<p>말하기 전 표현의 활용이라는 동기를 이해할 수 있지만, 마지막 MLP 제거가 모든 VLM이나 MJev에서 최선이라는 증명은 아니다.</p>
</div>
<figcaption><a href="https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhu26ba/zhu26ba.pdf#page=4">FreeRet · Fig. 2 (PDF p.4) 원문</a> · PMLR 출판본 CC BY 4.0 · 원문 그림 영역 발췌·크기 조정 · <a href="https://proceedings.mlr.press/pmlr-license-agreement.html">출판권 안내</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

<figure>
<h4 id="pointer-networks-fig.-1-ab">Pointer Networks · Fig. 1 (a·b)</h4>
<div class="evlink">
<a href="https://arxiv.org/html/1506.03134#S1.F1">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>(a)의 seq2seq는 고정 어휘 크기의 출력을 만들지만, (b)는 입력에 존재하는 좌표 후보 위치로 선을 연결해 입력 중 하나를 가리킨다.</p>
<strong>② 해석과 적용 한계</strong>
<p>후보 수가 유동적인 문제의 발상이다. RNN 기반 원래 모델을 MJev가 그대로 채택한 것은 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/1506.03134#S1.F1">Pointer Networks · Fig. 1 (a·b) 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="mjev-spatial-fig.-2">MJev-Spatial · Fig. 2</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2610.22276v2#S3.F2">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>위 객관식은 한 번 선택한다. 가운데 거리 질문은 큰 구간을 고른 뒤 세부 구간을 고른다. 아래 pointing은 3×3 선택 후 crop·re-encode를 두 번 반복해 마지막 셀 중심을 반환한다.</p>
<strong>② 해석과 적용 한계</strong>
<p>하나의 후보 채점기를 공유하지만 전체 추론 호출 횟수는 작업마다 다르다. 그림 속 좌표는 픽셀 기반이며 측량 정확도를 보증하지 않는다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2610.22276v2#S3.F2">MJev-Spatial · Fig. 2 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="mjev-spatial-fig.-3-핵심-아키텍처">MJev-Spatial · Fig. 3 핵심 아키텍처</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2610.22276v2#S3.F3">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>입력 이미지와 질문, 왼쪽/오른쪽 후보를 넣고 각 후보 끝 End와 마지막 Decide를 찾는다. End→K, Decide→Q 쪽으로 올라가 기존 최종층 W_K·W_Q를 사용한 내적·정규화로 후보를 선택한다.</p>
<strong>② 해석과 적용 한계</strong>
<p>별도 출력 헤드를 추가하지 않는다는 구조다. 후보 확률 막대는 설명용이고 backbone의 앞선 모든 계산을 제거하지 않는다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2610.22276v2#S3.F3">MJev-Spatial · Fig. 3 핵심 아키텍처 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="mjev-spatial-fig.-6-다중-점-트리-예시">MJev-Spatial · Fig. 6 다중 점 트리 예시</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2610.22276v2#A6.F6">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>왼쪽 원본 꽃 이미지, 중앙 전체 트리, 오른쪽 root pruning 결과를 비교한다. 회색은 방문하지 않은 영역이다. 이 한 사례에서 91→51 노드로 탐색을 줄이고 네 점은 모두 반환했다.</p>
<strong>② 해석과 적용 한계</strong>
<p>한 이미지에서의 예시다. 모든 입력에서 가지치기가 누락 없이 같은 점을 찾는다는 뜻은 아니다. 다중 점 탐색과 단일 점 세 단계 추론을 구분한다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2610.22276v2#A6.F6">MJev-Spatial · Fig. 6 다중 점 트리 예시 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="mjev-spatial-table-5-후보-재평가-입력별-점수">MJev-Spatial Table 5 · 후보 재평가 입력별 점수</h4>
<div class="evbar">
<span>RefSpatial · Crop</span><span class="evtrack"><em></em></span><strong>51점</strong>
</div>
<div class="evbar">
<span>RefSpatial · ViT replay</span><span class="evtrack"><em></em></span><strong>47점</strong>
</div>
<div class="evbar">
<span>RefSpatial · KV replay</span><span class="evtrack"><em></em></span><strong>45.5점</strong>
</div>
<div class="evbar">
<span>Where2Place · Crop</span><span class="evtrack"><em></em></span><strong>59.98점</strong>
</div>
<div class="evbar">
<span>Where2Place · ViT replay</span><span class="evtrack"><em></em></span><strong>59.04점</strong>
</div>
<div class="evbar">
<span>Where2Place · KV replay</span><span class="evtrack"><em></em></span><strong>68.95점</strong>
</div>
<div class="evnote">
동일 72K QA, L32 mean, 3번의 9-way 결정으로 각각 학습한 대안. 같은 baseline 대비 하나의 작업에서 crop이 좋고 다른 작업에서 KV replay가 좋다. 전체 12.3M 모델의 수치가 아니다.
</div>
<figcaption><a href="https://arxiv.org/html/2610.22276v2#S4.T5">저자 수치 원문</a> · 자체 재시각화</figcaption>
</figure>

</div>

<div class="q-core">

<span class="small">핵심 질문</span>공간 후보의 표현과 질문을 직접 비교해 위치를 좁히는 방법은?

</div>

핵심 선행 개념: **Q·K 유사도 → FreeRet의 ‘말하기 전 표현’ → 후보에 대한 계층 분류.**

### FreeRet: 말하기 전에 있는 표현을 꺼내 쓰면?

멀티모달 모델을 검색기로 쓸 때 FreeRet은 제품 사진이나 설명을 비교할 표현을 최종 MLP 이전 등에서 읽는 방식을 연구했다. 맨 끝의 처리가 단어 예측에는 유용해도 검색용 의미 비교에는 불리할 수 있다는 관찰이 MJev의 동기다. 중요한 차이: FreeRet은 학습 없는 검색 방법을 제시하지만, MJev는 후보·구간·영역 정답으로 언어 백본을 학습한다.

### Pointer Networks: 입력에 있는 항목 자체를 출력으로 고르기

후보가 3개인 요청과 12개인 요청을 같은 모델로 받으려면, 고정 어휘를 내보내기보다 입력에 제공된 후보 중 하나에 점수를 주는 관점이 자연스럽다. Pointer Networks는 이 아이디어를 읽기 위한 선행 사례일 뿐이다. 원래 Ptr-Net은 출력 순서를 여러 단계에 걸쳐 생성할 수 있고, MJev는 후보 표현을 만드는 방식과 학습이 다르다.

<figure>
<div class="flow">
<div>
<strong>입력</strong><span>이미지 + 질문 + 이전 단계의 답/크롭 + 후보 문장</span>
</div>
<div>
<strong>언어 층</strong><span>각 후보 끝 마커와 전체 결정 마커에 문맥을 반영</span>
</div>
<div>
<strong>마지막 Q·K 읽기</strong><span>결정 위치의 Q와 각 후보 위치의 K를 헤드별 내적해 평균</span>
</div>
<div>
<strong>후보 정규화</strong><span>현재 후보에만 softmax → 최상위 선택 → 필요하면 다음 단계</span>
</div>
</div>
<figcaption>MJev-Spatial §3.2 요약. 구현의 관계를 설명하기 위해 다시 그렸다.</figcaption>
</figure>

1.  **한 번의 비교: ‘표시 A와 B 중 어느 쪽이 출구 쪽인가?’**  
    ‘A 위치’와 ‘B 위치’는 단순 문자 A/B가 아니라 후보 내용을 담은 표현이다. 결정 마커의 Q가 후보 끝 마커 K 두 개와 비교된다. 예를 들어 점수가 2.0과 0.5면 A가 앞선다. 마지막 층에서 이 점수를 얻을 때 V 가중합·출력·FFN 경로는 필요 없어 제거하지만, 앞선 언어 층의 전체 처리가 사라지는 것은 아니다.
2.  **수를 고를 때: 73개라는 설명용 정답**  
    원문 count 코드북은 0~1023을 32개 묶음으로 나눈다. 1단계에서 64~95에 해당하는 묶음 2를, 2단계에서 잔여 9를 고르면 32×2+9=73으로 복원된다. 거리·각도는 별도 단위와 구간표를 쓰며, 연속량은 보통 최종 구간 중심을 반환한다. 1단계에서 틀린 가지로 가면 가지 안을 정교하게 골라도 회복하기 어렵다.
3.  **점을 고를 때: 우상단 표지 위치**  
    전체 화면을 3×3으로 나눠 우상단을 선택하고 그 부분을 잘라 재인코딩한다. 다시 3×3에서 가운데, 그 다음 오른쪽 아래를 고른 뒤 최종 셀 중심을 원본 픽셀로 되돌린다. 3단계의 공간 표현은 축당 27칸이지만, 실제 위치 오차는 초기에 칸을 제대로 고르는지와 해상도에 달렸다.
4.  **1회 읽기라는 말의 범위**  
    각 분류 단계는 후보 전체를 한 번에 비교한다. 객관식은 한 단계, 숫자는 보통 최대 두 단계, 일반 단일점은 세 단계다. 숫자·점 모두 요청 전체가 한 번의 모델 호출이라고 이해하면 틀린다.

**KV 특집과 직접 연결.** 이 논문은 같은 원본 화면의 ViT 특징·어텐션 K/V 재사용을 새 크롭 인코딩과 실제로 비교했다. 72K 학습 조건에서 RefSpatial은 새 크롭 51.00, ViT replay 47.00, KV replay 45.50이지만, Where2Place에서는 KV replay 68.95가 새 크롭 59.98보다 높았다(표 5). ‘다시 보기에 드는 비용’과 ‘어느 작업에서 다시 봐야 이득인지’를 따로 측정해야 한다.

최종 모델은 저자 실험에서 12개 공개 벤치마크 평균 65.64점, NVIDIA B200에서 평균 질의 지연 160.6 ms를 보고했다. **점 후보가 픽셀 좌표라는 것과 거리·3D 위치를 계측할 수 있다는 것은 다른 주장**이다. 현장에서 미터 좌표를 써야 한다면 센서 기하·캘리브레이션·유효성 검사를 별도로 요구한다.

원문 · [Attention Is All You Need §3.2](https://arxiv.org/html/1706.03762#S3.SS2) · [FreeRet, ICML 2026](https://proceedings.mlr.press/v306/zhu26ba.html) · [Pointer Networks (2015)](https://arxiv.org/abs/1506.03134) · [MJev-Spatial §3, 그림 2](https://arxiv.org/html/2610.22276v2#S3) · [MJev-Spatial §4, 표 2–5](https://arxiv.org/html/2610.22276v2#S4)

<span class="lesson-pill">확인 문제</span>확인: 27×27 셀이면 실제 위치 정확도도 자동으로 높아지나?

<div class="lesson-details-body">

아니다. 27×27은 답을 표현하는 눈금이다. 잘못된 영역을 고르거나 이미지를 충분히 보지 못하면 정밀한 눈금도 틀린 위치를 낸다.

</div>

[↑ 읽는 순서로](#top)

</div>

<div id="mem" class="section lesson-chapter" chapter-label="MemJev">

<div class="lesson-kicker">

<span class="num">05장</span> MemJev

</div>

<span class="tag">04 · 갈래 C / 계층형 로봇 논문</span>

## MemJev: 프레임은 지나가도 다음 판단에 필요한 단서는 남긴다

<div class="rl-source-mini">

**원전 · Linear Transformers Are Secretly Fast Weight Programmers**  
<a href="https://proceedings.mlr.press/v139/schlag21a/schlag21a.pdf#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a> · 위 첫 페이지 캡처와 함께 읽기

</div>

**연결해서 읽기**<a href="KV-Cache.html#llm" class="shelf-inline">KV 캐시 특집 ↗</a>

<div class="papev">

<div class="evhead">

원문 그림으로 읽는 논문 · Figure walkthrough

</div>

<figure>
<h4 id="fast-weight-programmers-fig.-3-pdf-p.7">Fast Weight Programmers · Fig. 3 (PDF p.7)</h4>
<div class="evimg">
<a href="https://proceedings.mlr.press/v139/schlag21a/schlag21a.pdf#page=7"></a>
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>학습 step에 따른 loss 비교다. 반복해서 동일 키가 다른 값과 결합되는 실험에서 새 갱신 규칙의 학습 곡선과 단순 누적 규칙을 비교한다.</p>
<strong>② 해석과 적용 한계</strong>
<p>기억이 단순히 합산되지 않고 읽은 값과 새로운 값의 차이를 반영할 필요를 보여준다. 이 숫자를 MemJev 로봇 성공률로 옮겨서는 안 된다.</p>
</div>
<figcaption><a href="https://proceedings.mlr.press/v139/schlag21a/schlag21a.pdf#page=7">Fast Weight Programmers · Fig. 3 (PDF p.7) 원문</a> · PMLR 출판본 CC BY 4.0 · 원문 그림 영역 발췌·크기 조정 · <a href="https://proceedings.mlr.press/pmlr-license-agreement.html">출판권 안내</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

<figure>
<h4 id="gated-deltanet-fig.-1-pdf-p.7">Gated DeltaNet · Fig. 1 (PDF p.7)</h4>
<div class="evlink">
<a href="https://arxiv.org/pdf/2412.06464#page=7">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>왼쪽 H1은 반복 메모리와 슬라이딩 윈도우 어텐션(SWA)을 함께 쓰고 H2에는 Mamba2도 들어간다. 오른쪽 세부 Block에서는 q,k,v와 입력 의존적인 α·β가 Gated Delta Rule에 연결된다.</p>
<strong>② 해석과 적용 한계</strong>
<p>오래된 정보를 약화하고 새 값을 기록하는 규칙을 보여 주는 선행 연구다. MemJev의 정확한 전체 구조와 이 하이브리드 모델 구성을 동일시하면 안 된다.</p>
</div>
<figcaption><a href="https://arxiv.org/pdf/2412.06464#page=7">Gated DeltaNet · Fig. 1 (PDF p.7) 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="gated-deltanet-fig.-2-pdf-p.8">Gated DeltaNet · Fig. 2 (PDF p.8)</h4>
<div class="evlink">
<a href="https://arxiv.org/pdf/2412.06464#page=8">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>x축 문맥 길이(4K~20K), y축 perplexity(낮을수록 좋음). 6개 언어 데이터셋에서 반복 상태 모델과 attention 혼합 모델의 길이 외삽을 비교한다.</p>
<strong>② 해석과 적용 한계</strong>
<p>언어 문맥 예측 실험으로 로봇 비디오 기억이나 설비 이력의 보존 성능을 직접 측정한 결과는 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/pdf/2412.06464#page=8">Gated DeltaNet · Fig. 2 (PDF p.8) 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="inner-monologue-fig.-1">Inner Monologue · Fig. 1</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2207.05608#S1.F1">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>왼쪽 로봇 계획/사람 질의, 가운데 지각 피드백(실패/성공, 장면 설명), 오른쪽 실제 실험 환경을 읽는다. 실패 피드백 뒤 같은 작업을 다시 선택한다.</p>
<strong>② 해석과 적용 한계</strong>
<p>언어 피드백으로 폐루프 계획을 수정한다. 그림은 MemJev의 잠재 메모리 업데이트와 별개의 접근이다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2207.05608#S1.F1">Inner Monologue · Fig. 1 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="robomme-fig.-2-메모리-인터페이스">RoboMME · Fig. 2 메모리 인터페이스</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2603.04639#S3.F2">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>위의 symbolic/perceptual/recurrent 표현을 비교하고 아래에서 메모리를 context/modulator/expert로 표현해 행동 생성에 전달하는 세 가지 통합 방식을 읽는다.</p>
<strong>② 해석과 적용 한계</strong>
<p>RoboMME는 메모리 기반 정책을 비교하는 시험장이다. MemJev는 이 중 자신만의 상위 결정기로 접근하며 특정 비교군 전체를 대체하지 않는다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2603.04639#S3.F2">RoboMME · Fig. 2 메모리 인터페이스 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="robomme-fig.-16-videounmask">RoboMME · Fig. 16 VideoUnmask</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2603.04639#A5.F16">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>붉은 테두리는 실행 전에 제공되는 영상 관측이다. 초록색 큐브를 컵으로 가린 뒤 현재 영상만 보고는 알 수 없는 목표 컵을 고른다.</p>
<strong>② 해석과 적용 한계</strong>
<p>동일 현재 관측에 다른 이력을 줘 기억 의존 여부를 검사하는 대표 과제다. 실험실 합성 환경은 산업 설비의 실제 데이터가 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2603.04639#A5.F16">RoboMME · Fig. 16 VideoUnmask 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="memjev-fig.-2-핵심-아키텍처">MemJev · Fig. 2 핵심 아키텍처</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2611.35688#S1.F2">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>(a) 과거 영상과 최근 W 프레임에서 시작하고 새 프레임은 S를 갱신한다. (b) 상위 하위목표 질문 및 필요 시 대상 질문이 모델에 들어간다. (c) 후보 점수로 목표와 현재 대상 위치를 선택하고 하위 정책으로 넘긴다.</p>
<strong>② 해석과 적용 한계</strong>
<p>지속 메모리는 계속 갱신하되 질문은 복사본을 읽는 구조다. 운동 궤적을 메모리 모델이 직접 출력하는 것이 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2611.35688#S1.F2">MemJev · Fig. 2 핵심 아키텍처 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="memjev-fig.-3-실제-시뮬-사례-패널-발췌">MemJev · Fig. 3 실제 시뮬 사례 패널 발췌</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2611.35688#S5.F3">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>첫 줄 세 패널은 시범에서 본 목표의 순서, 둘째 줄은 왼쪽부터 Qwen-VL, MemER, MemJev가 선택한 목표의 실행 결과다. 실선/선택 마커와 점선/정답 마커를 비교한다(정확한 오버레이는 원문 전체 Figure 참조).</p>
<strong>② 해석과 적용 한계</strong>
<p>같은 하위 정책이 수행하므로 이 사례에서는 상위 목표 선택이 실패의 핵심이다. 한 그림의 결과를 전체 에피소드 평균으로 일반화하지 않는다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2611.35688#S5.F3">MemJev · Fig. 3 실제 시뮬 사례 패널 발췌 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="memjev-fig.-4-시간에-따라-달라지는-결정-정답률">MemJev · Fig. 4 시간에 따라 달라지는 결정 정답률</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2611.35688#S5.F4">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>x축 시간(s), y축 결정 정답률(%). 파란 MemJev, 주황 Memory frozen, 빨간 No memory를 비교한다. attention window 밖으로 증거가 나간 뒤에도 파란 곡선이 상대적으로 높게 유지된다.</p>
<strong>② 해석과 적용 한계</strong>
<p>최근 창 밖의 단서가 도움이 됨을 지지한다. 고정 메모리로 모든 사건을 완전히 복원하거나 실제 로봇 동작이 성공한다는 뜻은 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2611.35688#S5.F4">MemJev · Fig. 4 시간에 따라 달라지는 결정 정답률 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="memjev-fig.-7-실로봇-실험-플랫폼">MemJev · Fig. 7 실로봇 실험 플랫폼</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2611.35688#A4.F7">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>YAM follower/leader 팔, 손목 카메라와 상부 카메라를 확인한다. 상위 모델의 영상 입력은 상부 카메라를 사용한다.</p>
<strong>② 해석과 적용 한계</strong>
<p>제한된 실험 환경·관측 구성이다. 실제 현장 배치 속도나 센서 적합성은 따로 검증해야 한다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2611.35688#A4.F7">MemJev · Fig. 7 실로봇 실험 플랫폼 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="memjev-fig.-8-첫째-줄-컵-바꾸기-패널-발췌">MemJev · Fig. 8 첫째 줄 컵 바꾸기 패널 발췌</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2611.35688#A4.F8">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>첫째 줄 세 장은 실제 사람의 시연, 둘째 줄은 Qwen-VL, MemER, MemJev의 선택에 따른 로봇 동작이다. 영상에서 컵을 가리고 바꾼 뒤 서로 다른 목표 선택이 나온다.</p>
<strong>② 해석과 적용 한계</strong>
<p>이 장면의 성공은 표 10의 30개 컵 실험을 이해하기 위한 예시다. 공개 논문은 이 과제에 추가 학습한 모델을 실험했다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2611.35688#A4.F8">MemJev · Fig. 8 첫째 줄 컵 바꾸기 패널 발췌 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="memjev-table-1-고정-하위-정책의-16과제-성공률">MemJev Table 1 · 고정 하위 정책의 16과제 성공률</h4>
<div class="evbar">
<span>Qwen-VL</span><span class="evtrack"><em></em></span><strong>33.8%</strong>
</div>
<div class="evbar">
<span>MemER</span><span class="evtrack"><em></em></span><strong>42.5%</strong>
</div>
<div class="evbar">
<span>MemJev</span><span class="evtrack"><em></em></span><strong>57.3%</strong>
</div>
<div class="evbar">
<span>Oracle subgoals</span><span class="evtrack"><em></em></span><strong>81.3%</strong>
</div>
<div class="evnote">
하위 정책 GroundSG는 고정. Oracle은 실제 예측 모델이 아니라 정답 하위목표를 주는 참고치. 전체 정책 성공률로 상위 선택 정확도와 다르다.
</div>
<figcaption><a href="https://arxiv.org/html/2611.35688#S3.T1">저자 수치 원문</a> · 자체 재시각화</figcaption>
</figure>

<figure>
<h4 id="memjev-table-3-기억-개입-실험">MemJev Table 3 · 기억 개입 실험</h4>
<div class="evbar">
<span>Full</span><span class="evtrack"><em></em></span><strong>57.3%</strong>
</div>
<div class="evbar">
<span>No memory</span><span class="evtrack"><em></em></span><strong>26.8%</strong>
</div>
<div class="evbar">
<span>Memory frozen</span><span class="evtrack"><em></em></span><strong>39.5%</strong>
</div>
<div class="evbar">
<span>Swap</span><span class="evtrack"><em></em></span><strong>36.6%</strong>
</div>
<div class="evnote">
마지막 8프레임으로 다시 만들거나, 상태 갱신을 멈추거나, 상태를 교환하는 실험. 기억의 유용성을 지지하지만 모든 오류의 원인이 기억임을 증명하지 않는다.
</div>
<figcaption><a href="https://arxiv.org/html/2611.35688#S5.T3">저자 수치 원문</a> · 자체 재시각화</figcaption>
</figure>

<figure>
<h4 id="memjev-table-6-128프레임에서-질문-간-보존-메모리">MemJev Table 6 · 128프레임에서 질문 간 보존 메모리</h4>
<div class="evbar">
<span>전 프레임 KV 보존</span><span class="evtrack"><em></em></span><strong>362 MB</strong>
</div>
<div class="evbar">
<span>MemJev 상태+최근 8</span><span class="evtrack"><em></em></span><strong>73 MB</strong>
</div>
<div class="evnote">
4B B300, batch 1, warm-up 제외. 양쪽 질문 지연 44ms로 같고 검증 정확도 각각 90.5%, 89.6%. 보존 메모리와 총 GPU peak는 다른 수치다.
</div>
<figcaption><a href="https://arxiv.org/html/2611.35688#A3.T6">저자 수치 원문</a> · 자체 재시각화</figcaption>
</figure>

<figure>
<h4 id="memjev-table-10-실로봇-컵-선택-정답률">MemJev Table 10 · 실로봇 컵 선택 정답률</h4>
<div class="evbar">
<span>Qwen-VL</span><span class="evtrack"><em></em></span><strong>36.7%</strong>
</div>
<div class="evbar">
<span>MemER</span><span class="evtrack"><em></em></span><strong>33.3%</strong>
</div>
<div class="evbar">
<span>MemJev</span><span class="evtrack"><em></em></span><strong>80%</strong>
</div>
<div class="evnote">
컵 바꾸기 30개 선택에서 각각 11,10,24/30. 이는 대상 선택 정답률이며 모든 물리 수행의 성공률은 아니다.
</div>
<figcaption><a href="https://arxiv.org/html/2611.35688#A4.T10">저자 수치 원문</a> · 자체 재시각화</figcaption>
</figure>

</div>

<div class="q-core">

<span class="small">핵심 질문</span>현재 관측에 보이지 않는 과거 정보를 어떻게 유지해 판단에 사용할까?

</div>

핵심 선행 개념: **Vev의 답안 점수 읽기 + Gated DeltaNet의 계속 갱신되는 상태 + 상위 판단과 하위 실행의 분리.**

### 세 가지 선행 연구가 서로 다른 일을 한다

<div class="cards">

<div>

**① Fast Weight Programmers → Gated DeltaNet**

프레임이 올 때마다 영상 전체를 창고에 쌓기보다, 같은 크기의 메모리를 갱신한다. Fast Weight 연구는 덧붙이기만 하면 같은 키에 새 값과 옛 값이 뒤섞일 수 있으므로 ‘현재 읽은 값과 새 값의 차이’를 이용해 고치는 방법을 보여준다. Gated DeltaNet은 이전 정보를 얼마나 약하게 할지와 새 정보를 얼마나 쓸지를 함께 다룬다. MemJev가 사용한 구체적인 반복 갱신 규칙의 선행 연구다.

</div>

<div>

**② Inner Monologue**

이미 시도한 행동의 성공/실패, 주변 상태 같은 피드백을 언어 모델 계획기에 되돌리면 다음 선택을 고칠 수 있다. MemJev와 공통점은 *실행에서 돌아온 근거가 다음 상위 판단에 필요하다*는 점이다. 차이는 이 논문의 명시적인 언어 피드백과 MemJev의 학습된 시각 상태다. PLC처럼 신뢰할 수 있는 완료 신호는 굳이 영상 잠재 기억에 숨길 이유가 없다.

</div>

<div>

**③ RoboMME**

16개 시뮬레이션 조작 과제로 기억을 분해해 보는 시험장이다. 예를 들어 횟수 기억(Counting), 가려진 물체 기억(Permanence), 과거 지시 대상을 다시 찾기(Reference), 본 행동 패턴을 따라가기(Imitation)를 따로 본다. MemJev에서 무엇을 학습하고 어떻게 시험하는지 이해하는 바로 앞 논문이다.

</div>

</div>

<figure>
<div class="flow">
<div>
<strong>① 쓰기 경로</strong><span>새 프레임 → 시각 토큰 → 이전 상태 S에 반복 갱신</span>
</div>
<div>
<strong>② 읽기 경로</strong><span>최근 W프레임 + S의 임시 복사본 + 질문과 후보</span>
</div>
<div>
<strong>③ 후보 선택</strong><span>상위 작업 후보 → 필요할 때만 현재 화면 물체 후보</span>
</div>
<div>
<strong>④ 하위 정책</strong><span>선택한 하위 목표와 위치 + 현재 관측 → 액션 묶음</span>
</div>
</div>
<figcaption>MemJev 그림 2를 읽기 위한 재구성. ②의 질문이 지속 상태에 누적되는 것은 아니다.</figcaption>
</figure>

### 숫자로 보는 ‘기억 쓰기’

설명용으로 기억에 숫자 하나만 있고, 현재 읽힌 값이 0.70이라고 하자. 유지 비율 α가 0.8이면 먼저 0.56이 남는다. 새로 기록하려는 값이 1.00이라면 부족분은 0.44다. 쓰기 비율 β가 0.5면 부족분의 절반인 0.22를 더해 0.78로 고친다. 실제로는 여러 층·헤드마다 키가 읽고 쓰는 방향을 정하는 작은 행렬들이 있고, α·β도 입력 토큰에서 결정된다.

<div class="formula">

한 칸으로 단순화한 예: 0.8 × 0.70 + 0.5 × (1.00 − 0.8 × 0.70) = 0.78

</div>

키 크기를 1로 놓은 교육용 예시다. 실제 연산은 MemJev 식 (4)의 키-값 행렬 갱신이다. 0.78은 판단 확률이나 센서 측정값이 아니다.

### 영상 한 건을 따라가기: 컵을 가린 뒤 서로 바꾸기

1.  **후보 준비:** 전체 명령을 읽고 별도 예측기가 이 에피소드에 필요할 수 있는 하위 목표 후보 목록을 만든다. 아직 순서를 확정하지 않는다. 시연 영상은 시간순으로 메모리를 갱신한다.
2.  **사건 기록:** 처음에 빨간 물체가 왼쪽 컵에 있고, 두 컵을 바꿔 이제 물체가 오른쪽 컵 아래라고 하자. 첫 장면이 최근 프레임 창 밖으로 나가면 어텐션이 원본을 다시 보지 못한다. 이전 사건이 답에 영향을 준다면 오래된 단서는 반복 상태를 통해서만 전달된다. 그 상태가 사건을 정확히 저장했다는 보장은 없다.
3.  **읽기:** 시스템은 하위 목표 후보들에 점수를 매긴다. 새로 선택된 하위 목표가 대상이 필요한 단계라면, 현재 프레임의 별도 포인팅 모델이 후보 위치를 내고 두 번째 선택 질문을 한다. 변경이 없으면 기존에 근거를 붙인 목표를 유지한다. 논문은 질문을 처리할 때 상태 복사본을 사용해 여러 질문이 지속 상태를 오염시키지 않게 한다.
4.  **실행:** ‘컵 들기’와 ‘오른쪽 컵의 현재 이미지 위치’가 결합된 하위 목표를 고정된 하위 정책이 받는다. 그 정책은 현재 관측과 목표를 사용한다. 상위 기억 모듈이 운동을 직접 출력하거나 하위 제어기를 매번 재학습시키는 것이 아니다.

<span class="lesson-pill">방법 자세히</span>학습과 평가: 심화 읽기

<div class="lesson-details-body">

### 학습은 무엇을 강제하나?

시연에서 ‘지금 다음 하위 목표는?’ 같은 **결정 질문**과 ‘조금 전에 먼저 들어 올린 컵은?’ 같은 **기억 질문**을 만든다. 창을 넘는 증거를 직접 보지 못하도록 제한하고 정답을 맞히도록 학습하면, 과거 단서를 상태에 남기는 방향으로 업데이트 규칙이 조정된다. 추론 중 상태 행렬을 갱신하는 것과, 학습 때 LoRA 등의 모델 파라미터를 바꾸는 것은 다른 과정이다.

<div class="scroll">

| 비교                             | 저자 결과                                                                                  | 읽는 법                                                                                                         |
|----------------------------------|--------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| 같은 하위 정책의 시뮬레이션 비교 | Qwen-VL 하위 목표 33.8%, MemER 42.5%, MemJev 57.3%                                         | 16개 RoboMME 과제 평균. 시각 기억과 상위 선택 구조 전체의 비교.                                                 |
| 메모리 개입                      | 최근 8프레임으로 상태를 다시 만들면 26.8%                                                  | 같은 모델에서 오래된 정보를 빼는 테스트. 오래된 단서가 중요함을 지지하지만 기억 내용을 모두 해석한 것은 아니다. |
| 메모리 크기 실험                 | 128프레임: 모든 프레임 KV 유지 362 MB, 반복 상태+최근 창 73 MB. 두 방식 모두 질문당 44 ms. | 저자 4B/B300 실험, 프레임을 미리 읽은 뒤의 질문 지연. 저장 크기 이득과 실행 지연 이득은 다른 문제.              |
| 별도 실로봇 부록                 | 컵 바꾸기 시행에서 24/30 선택 정답(80.0%)                                                  | 저자가 과제용으로 추가 학습한 제한된 컵 실험의 선택 결과. 산업 설비 성능도, RoboMME 시뮬 평균도 아니다.         |

</div>

**KV 캐시와의 핵심 차이.** 토큰별 KV를 모두 남기면 길이에 따라 저장량이 늘지만 원래 계산을 다시 참조하는 방식이다. MemJev의 오래된 상태는 학습된 요약이고 서로 다른 사건의 정보가 섞이거나 사라질 수 있다. 최근 창에는 KV도 함께 쓰므로 두 방식은 대체 관계만은 아니다. 크기가 고정적이라는 것도 같은 창 길이·입력 예산을 가정한 추론 이야기이며, 프레임을 받을 때마다 하는 갱신 비용은 남는다.

원문 · [Fast Weight Programmers](https://proceedings.mlr.press/v139/schlag21a.html) · [Gated DeltaNet](https://arxiv.org/abs/2412.06464) · [Inner Monologue](https://arxiv.org/abs/2207.05608) · [RoboMME](https://arxiv.org/abs/2603.04639) · [MemJev §3·§5, 부록 C·D](https://arxiv.org/html/2611.35688)

</div>

<span class="lesson-pill">확인 문제</span>확인: 완료 여부가 PLC에 남아 있는데도 시각 기억으로 추론해야 할까?

<div class="lesson-details-body">

아니다. 안전·시퀀스에 필요한 완료/승인/시간은 명시적인 상태나 이벤트를 우선한다. 학습된 기억은 영상에서만 얻는 과거 단서에 가치가 있는지 따로 비교한다.

</div>

[↑ 읽는 순서로](#top)

</div>

<div id="transfer" class="section lesson-chapter" chapter-label="설비 예시">

<div class="lesson-kicker">

<span class="num">06장</span> 설비 예시

</div>

<span class="tag">05 · 한 케이스로 비교</span>

## 같은 현재 화면, 다른 이력이라면?

<div class="papev">

<div class="evhead">

원문 그림으로 읽는 논문 · Figure walkthrough

</div>

<figure>
<h4 id="jev-wam-fig.-2">JEV-WAM · Fig. 2</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2612.09104#S3.F2">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>(a) 시연을 EGO로 바꾸고 잡기/놓기 경계로 나눈다. JEV가 현재 영상 및 과제로 다음 구간을 선택하고 WAM은 미래 영상·액션 묶음을 계산한다. (b)(c)는 선택기 학습과 로봇 쌍으로 WAM 학습하는 경로를 분리한다.</p>
<strong>② 해석과 적용 한계</strong>
<p>과거 프레임을 압축하는 MemJev와 달리 현재 따라야 할 시연 구간 선택 문제다. 선택과 행동 생성은 역할이 다르다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2612.09104#S3.F2">JEV-WAM · Fig. 2 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

<figure>
<h4 id="jev-wam-fig.-3-실로봇-실험">JEV-WAM · Fig. 3 실로봇 실험</h4>
<div class="evlink">
<a href="https://arxiv.org/html/2612.09104#S4.F3">원문 그림 직접 보기 ↗</a> · 저장소용 사본에서는 재배포 조건이 확인되지 않은 이미지를 링크로 제공합니다.
</div>
<div class="evnote">
<strong>① 그림 읽는 순서</strong>
<p>회색은 로봇 시연 입력, 파란색은 맨손 시연 입력 성공률. 6개 작업 평균에서 JEV-WAM은 61.7%→55.8%, 예컨대 다른 픽셀 조건 베이스라인은 더 큰 하락을 보인다.</p>
<strong>② 해석과 적용 한계</strong>
<p>90%는 55.8/61.7의 상대 유지 비율이고 사람이 시연하는 조건의 절대 성공률이 아니다. 실험실 작업에 한정된다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2612.09104#S4.F3">JEV-WAM · Fig. 3 실로봇 실험 원문</a> · 원문 발췌·크기 조정, 개인 학습/비평용. 원문 재배포 권리 미확인.</figcaption>
</figure>

</div>

<div class="q-core">

<span class="small">핵심 질문</span>현재 화면은 같지만 과거 작업 이력이 다르면 어떤 결과가 나와야 할까?

</div>

설명용으로 가상 설비 두 건을 만든다. 두 화면에서 표지와 통로는 같은 위치에 있다. 그러나 Site A 로그에는 **해당 시도의 관측 검증 완료**가 있고, Site B에는 **요청 수신만 있고 완료 피드백이 없다.** 과거 영상의 특정 표지를 참조할 수도 있지만 그것은 승인·완료 로그와 다른 증거다.

<div class="scroll">

| 질문                                                  | 어울리는 방식                                             | 무엇이 확인되어야 하나?                                                                                             |
|-------------------------------------------------------|-----------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| 지금 화면에 표지가 읽히는가?                          | Vev식 선택 점수                                           | 정확도·판단 불가율·보정, 밤/반사/가림. 두 화면이 같으면 점수도 비슷할 수 있음.                                      |
| 그 표지가 어느 영역에 있는가?                         | MJev식 후보 순위와 영역 정제                              | 정답 후보 포함률, 포함됐을 때의 선택률, 전체 위치 오차. 실제 거리에는 검증한 좌표계와 센서 근거가 별도 필요.        |
| 이번 단계의 관측 검증을 완료했나?                     | 컨트롤러 응답·시도 ID·시각을 정책 전 입력 어댑터로 정규화 | 수신/실제 완료/상태 미확인을 구분. Site B는 완료가 증명되기 전 보류. 명령 출력 변환은 이 입력 어댑터의 역할이 아님. |
| 지금 가려진 표지 중 앞서 특정 이벤트에 연결됐던 것은? | 명시적 사건 기록 또는 MemJev식 시각 기억으로 비교         | 현재 관측을 동일하게 하고 과거 단서만 바꿔 고른 대상도 바뀌는지 확인. 상태 교환/초기화 및 모름 상태 포함.           |

</div>

**작게 검증하는 순서.** 먼저 읽기 전용 합성 로그로 **현재 화면만 → 화면+정규화 이벤트 → 화면+정규화 이벤트+시각 기억**을 비교한다. 같은 가림과 같은 후보를 쓰고, 현장 승인처럼 명시적으로 확인해야 할 사실은 기억이 대신 판정하지 않게 한다. 평가에는 알려진 정답만 아니라 근거가 빠진 케이스의 보류, 잘못된 진행 추천 수, 지연 p95를 넣는다. 출력 명령 변환·PLC 인터록·사람 승인에 연결하는 검증은 별도다.

### JEV-WAM까지 읽을 경우

MemJev는 시각 기억을 써서 **다음 하위 목표와 대상**을 고르고 고정된 하위 정책에 전달한다. JEV-WAM은 손과 로봇 시연을 공통 EGO 표현으로 연결해 JEV가 **지금 모방할 시연 구간**을 선택하고 WAM 쪽이 그 구간의 물리 행동을 계산한다. 둘 다 역할을 나누지만, ‘구간 선택’과 ‘시각 이력 보존’은 풀고 있는 별개의 문제다. JEPA는 잠재 표현 예측 계열 이름으로, 이름이 비슷해도 Jev와 동의어가 아니다.

곁가지 읽기 · [JEV-WAM 원문](https://arxiv.org/abs/2612.09104)

[↑ 읽는 순서로](#top)

</div>

<div id="route" class="section lesson-chapter" chapter-label="45분 읽기 코스">

<div class="lesson-kicker">

<span class="num">07장</span> 45분 읽기 코스

</div>

<span class="tag">06 · 실제로 읽는 순서</span>

## 논문 전부를 처음부터 읽을 필요는 없다

<div class="q-core">

<span class="small">핵심 질문</span>세 모델을 이해하려면 선행 연구를 어떤 순서로 읽어야 할까?

</div>

<div class="scroll">

| 시간 | 읽을 범위                                                | 읽고 답할 한 가지                                                  |
|------|----------------------------------------------------------|--------------------------------------------------------------------|
| 8분  | Transformer 어텐션 그림 및 Vev README의 How it works     | 일반 어텐션의 Q·K 점수와 어휘의 A/B 점수가 어디서 다른가?          |
| 12분 | FreeRet의 표현 추출 개념 → MJev 그림 2, §3.1–3.2         | 왜 3×3 선택을 반복할 때 새 크롭을 모델에 다시 넣나?                |
| 15분 | Gated DeltaNet 초록과 그림 → MemJev 그림 2, 식 3–5, 표 3 | 예전 단서를 빼면 어떤 질문의 답이 바뀌나?                          |
| 10분 | RoboMME 과제 분류 → MemJev 부록 C.2와 D → 보정 논문 그림 | 실험 점수에 포함된 시간, 메모리, 실패의 정의가 비교 대상과 같은가? |

</div>

**먼저 한 편만 본다면 MemJev 그림 2와 표 3.** 하위 제어를 바꾸지 않은 채, 과거를 읽는 상위 판단만 바꿔서 어떤 차이가 났는지 가장 직접적으로 보여준다.

[↑ 읽는 순서로](#top)

</div>

그림과 숫자 예시는 별도 표시했으며, 제시된 논문 결과는 저자 보고다. 첨부 문서 원본은 변경하지 않았다.

</div>

</div>

<div id="evzoom" class="evzoom">

</div>

<div id="shelf-tech-lab" class="section">

<div class="ey">

TECHNICAL LAB · 계산을 직접 따라가기

</div>

## 선택지 로짓과 확률: 높은 점수가 곧 안전한 판단일까?

<div class="math">

pᵢ = exp(ℓᵢ/T) / Σⱼ exp(ℓⱼ/T)

</div>

ℓᵢ: 선택지 i의 로짓 · T: 온도 · pᵢ: 제한된 후보 안에서 정규화된 값. 로짓 \[2,1,0\]을 가정한다. 온도가 낮으면 분포가 날카로워지지만 실제 정답 빈도와 일치하는 보정은 별도 데이터로 확인해야 한다.

Temperature T · <span id="shelf-lab-value">1</span>

<div id="shelf-lab-output" class="lab-output" aria-live="polite">

</div>

의사코드 · 계산과 검증 절차

    1. 슬라이더에서 합성 입력 v를 읽는다.
    2. 위 수식과 고정된 정의로 결과를 계산한다.
    3. 입력을 바꿔 어떤 항이 변하고 어떤 항이 고정되는지 확인한다.

실제 학습 모델을 호출하지 않는 교육용 수치 계산이다.

수식·입력·결과는 원리를 설명하기 위한 합성 예제이며 논문 성능이나 실제 장치의 동작을 재현하지 않는다.

</div>

**다음에 연결해서 읽을 자료**<a href="QKV.html" class="shelf-inline">QKV 입문 ↗</a><a href="KV-Cache.html" class="shelf-inline">KV 캐시 특집 ↗</a><a href="VLM-03.html" class="shelf-inline">VLM 03 · 시각·언어 연결과 토큰 압축 ↗</a><a href="Weekly-02.html" class="shelf-inline">월요 논문 세미나 02 · 스킬과 계층형 자율화 ↗</a>

<div class="shelf-copyright">

공개 연구 기반 교육자료. 논문의 원문 도판(허가된 CC BY 4.0)은 본문에 출처·변경 사항을 표시했으며 [라이선스 원문](https://creativecommons.org/licenses/by/4.0/)을 따른다. 원문과 자체 재구성 도식 및 가상 예제는 구별된다. 해당 자료는 실제 산업 프로젝트의 구현·실험 결과가 아니다.  
[연구 서재 홈](../index.html)

</div>
