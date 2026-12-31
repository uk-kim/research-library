# QKV 입문

[HTML 교재](QKV.html) · [연구 서재](../index.html)

<div id="rl-overview">

<div class="rl-kicker">

RESEARCH NOTES · 기초·모델 효율 · ALPAMAYO-STYLE

</div>

# QKV 입문

2026-12-22 · 그림 중심 읽기 / 수식과 의사코드 / 상세 모드

<div class="rl-question">

핵심 질문 · 토큰의 관계가 어디에서 새로운 벡터로 바뀌는가?

</div>

## 01 · 원전부터 확인하기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Attention Is All You Need**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/1706.03762#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#three)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Qwen2-VL**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2409.12191#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#cache)

</div>

</div>

</div>

## 02 · 전체 구조와 입출력

원문 그림은 위 원전 링크에서 확인. 아래 흐름은 설명용 자체 구성도이며 원문 도판의 복제가 아니다.

<div class="rl-flow" aria-label="설명용 데이터 흐름">

<div>

**입력 X**<span class="small">N × d_model</span>

</div>

<div>

**Q, K, V**<span class="small">N × d_k / d_v</span>

</div>

<div>

**Attention**<span class="small">N × N 관계 행렬</span>

</div>

<div>

**출력 Z**<span class="small">N × d_v</span>

</div>

</div>

설명용 구조도. 실제 논문 파라미터·입력 조건·학습 방법은 각 원문과 본문을 참고한다.

## 03 · 기술 심화 \| 수식과 텐서 흐름

<div class="rl-equation" role="math">

A = softmax(QKᵀ/√dₖ + M), Z = AV

</div>

X  
토큰별 임베딩 행렬. N개 토큰, 폭 d_model.

W_Q, W_K, W_V  
학습되는 선형 투영 행렬. XW_Q, XW_K, XW_V로 Q·K·V를 만든다.

dₖ  
키/질의의 헤드 폭. √dₖ로 내적의 규모를 조정.

M  
마스크. causal 모델에서는 미래 위치에 −∞를 더한다.

Aᵢⱼ  
i번째 Q가 j번째 V를 읽는 정규화된 가중치. 인과적 영향량 그 자체는 아니다.

계산 예시 · 의사코드 자세히

N=3, dₖ=dᵥ=2라면 Q,K,V는 각각 3×2, QKᵀ는 3×3. 마지막 행의 가중치가 \[0.2,0.5,0.3\]이고 V 행이 \[1,0\],\[0,2\],\[2,1\]이면 출력은 \[0.8,1.3\]. 이 출력이 다음 블록의 입력으로 변환된다.

    Q, K, V = X @ Wq, X @ Wk, X @ Wv  # [N, d_k] / [N, d_v]
    scores = Q @ K.T / sqrt(d_k)          # [N, N]
    A = softmax(scores + causal_mask, axis=-1)
    Z = A @ V                            # [N, d_v]
    Y = transformer_block_output(X, Z)   # residual/MLP 등 실제 구성에 따름

입출력 및 계산 흐름을 설명하기 위한 의사코드이며 모델 전체의 실제 구현 또는 검증 결과가 아니다.

<div class="rl-caution">

**헷갈리기 쉬운 핵심**  
Q·K·V는 토큰별로 생성되며 전체 시퀀스의 상호 참조를 연산한다. 각 헤드는 개별 가중치를 학습한다. QKV와 LM head의 역할을 혼동하지 말자.

</div>

관련 개념: [KV 캐시 특집](KV-Cache.html) · [VLM 01 · 이미지에서 토큰으로](VLM-01.html) · [VLM 03 · 시각·언어 연결과 토큰 압축](VLM-03.html)

[본문으로 이어서 읽기 ↓](#calculate)

</div>

<div class="rl-reading-divider">

DETAILED PAPER WALKTHROUGH · 원문 그림, 방법, 실험과 해석

</div>

<div class="shelf-bar">

[← 연구 서재](../index.html)기초·모델 효율 · 2026-12-22

<div>

[기술 실습 ↓](#shelf-tech-lab) · [연관 교재 ↓](#shelf-related-end)

</div>

</div>

<div id="lesson-content">

<div id="top" role="main">

<div class="lesson-hero">

<span class="flag">KV 캐시 프리퀄 · 한 문장으로 배우는 기초편 · 2026.12.22 보완</span>

# K와 V는 왜 따로 있어야 할까?

단어가 숫자 벡터가 되는 단계부터, 모델이 **무엇을 찾아야 할지(Q)**, **어디가 관련 있는지(K)**, **찾은 곳에서 무엇을 가져올지(V)**를 나누는 이유까지. 계산은 작게, 흐름은 끝까지.

기본 화면에서는 개념, 주요 도식, 결과와 적용 방법을 먼저 읽습니다. 상단 상세 내용을 켜면 방법·심화·확인 문제를 한꺼번에 펼칠 수 있습니다. 각 항목은 따로 펼치거나 접을 수도 있습니다.

<div class="vb-intro">

**그림 중심 개정 · 2026.12.23**

원문 Figure 번호·실험 결과에 연결한 해설을 추가했다. 자체 설명용 토큰 계산 예제는 논문의 실제 결과와 구분한다. 재사용 권리가 확인된 출판물만 이미지 내장; 나머지는 원문 링크와 재구성 수치·본문 도식으로 연결한다.

</div>

</div>

<div id="need" class="section lesson-chapter" chapter-label="왜 Q·K·V인가">

<div class="lesson-kicker">

<span class="num">01장</span> 왜 Q·K·V인가

</div>

<span class="tag">01 · 수식 없이 먼저</span>

## “크다”만 보면 무엇이 큰지 모른다

<div class="q-core">

<span class="small">핵심 질문</span>모델은 ‘크다’가 무엇을 가리키는지 어떻게 판단할까?

</div>

“로봇팔 흔들림 크다”라는 짧은 현장 메모를 보자. **크다**의 앞에 ‘흔들림’이 있으면 흔들림이 크다는 뜻이고, ‘소음’이 있으면 소음이 크다는 뜻이다. 모델은 ‘크다’ 위치를 읽을 때 주변에서 의미를 보태야 한다. **어텐션**은 가능한 위치 각각을 얼마나 참고할지 계산해 그 정보를 가져오는 방법이다.

<figure>
<div class="flow">
<div>
<strong>Q · 검색 조건</strong><span>‘크다’ 위치에서 지금 어떤 정보가 필요한가?</span>
</div>
<div>
<strong>K · 분류표</strong><span>각 위치는 어떤 질문에 관련 있는가?</span>
</div>
<div>
<strong>V · 꺼낼 내용</strong><span>관련 있는 위치를 찾았다면, 어떤 정보를 얼마나 가져올까?</span>
</div>
</div>
<figcaption>도서관 비유. Q는 검색어, K는 검색에 쓰는 색인, V는 가져올 책의 내용이다.</figcaption>
</figure>

<div class="note">

**K와 V를 나누는 이유:** *잘 찾게 해주는 정보*와 *찾았을 때 전달할 정보*가 꼭 같지는 않다. ‘진동 관련’이라는 분류표가 알맞은 책을 찾게 해주지만, 진동의 원인이나 조치는 책 내용에 있다. K와 V는 같은 입력 위치에서 나오되 서로 다른 숫자 변환으로 만들어진다.

</div>

모델 안에 실제로 ‘흔들림을 찾아라’라는 문장이 생기거나 ‘관련/조치’ 칸이 정의되는 건 아니다. 이해를 위한 비유이고, 실제로는 학습된 숫자들이다.

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="vector" class="section lesson-chapter" chapter-label="토큰과 벡터">

<div class="lesson-kicker">

<span class="num">02장</span> 토큰과 벡터

</div>

<span class="tag">02 · 출발점</span>

## 글자 → 토큰 → ID → 벡터

<div class="q-core">

<span class="small">핵심 질문</span>글자가 모델이 계산할 수 있는 숫자로 바뀌는 과정은?

</div>

<figure>
<div class="flow">
<div>
<strong>① 토큰화</strong><span>문자열을 모델의 어휘 조각으로 나눈다.</span>
</div>
<div>
<strong>② ID로 바꾸기</strong><span>각 조각의 사전 번호를 찾는다.</span>
</div>
<div>
<strong>③ 벡터 얻기</strong><span>임베딩 표에서 해당 번호의 숫자 배열을 꺼낸다.</span>
</div>
<div>
<strong>④ 층의 입력</strong><span>순서 정보도 별도로 사용하고, 뒤 층은 앞 층이 문맥을 반영한 벡터를 받는다.</span>
</div>
</div>
<figcaption>첫 입력 쪽 설명. 실제 토큰 분할, 차원, 위치 표시 방식은 모델마다 다르다.</figcaption>
</figure>

예를 들어 ‘로봇팔’의 ID가 41, ‘흔들림’이 205라는 가상의 사전이 있다고 하자. 205가 41보다 크다고 ‘흔들림’의 의미가 더 강한 건 아니다. ID는 **주소**일 뿐이다. 모델이 계산하는 것은 그곳에서 꺼낸 **벡터**, 즉 여러 숫자를 묶은 것이다. 벡터는 `[1, 0, 1]`처럼 생겼지만 실제 차원이 훨씬 크고, 각 칸에 사람이 읽을 수 있는 고정 이름이 붙어 있지는 않다.

<div class="tokens" aria-label="세 토큰의 교육용 벡터">

1 · 로봇팔 → \[1, 0, 1\]2 · 흔들림 → \[0, 1, 1\]<span class="hot">3 · 크다 → \[1, 1, 1\]</span>

</div>

위는 다음 계산에 쓸 ‘어느 한 층의 입력 벡터’를 직접 정해놓은 가정이다. 실제 한국어 토큰 분할이나 임베딩을 추출한 결과가 아니다. 예제에서는 위치 처리·정규화 등은 생략한다.

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="three" class="section lesson-chapter" chapter-label="Q·K·V 만들기">

<div class="lesson-kicker">

<span class="num">03장</span> Q·K·V 만들기

</div>

<span class="tag">03 · 숫자를 세 번 다르게 읽기</span>

## 입력 벡터 하나에서 Q·K·V 세 개가 나온다

<div class="rl-source-mini">

**원전 · Attention Is All You Need**  
<a href="https://arxiv.org/pdf/1706.03762#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

<div class="q-core">

<span class="small">핵심 질문</span>같은 입력 벡터로부터 어떻게 서로 다른 Q, K, V가 만들어질까?

</div>

‘크다’ 위치의 입력 벡터를 **x = \[1, 1, 1\]**이라고 하자. 어텐션 층에는 같은 x를 세 가지 역할로 바꾸는 서로 다른 숫자표가 있다. 그 표가 행렬 W이고, 벡터에 행렬을 곱하는 것을 **투영**이라고 한다. 어렵게 보이면 ‘같은 입력을 세 가지 렌즈로 바라본다’고 생각하면 된다.

<div class="formula">

Q = x × W<sub>Q</sub>　　K = x × W<sub>K</sub>　　V = x × W<sub>V</sub>

</div>

행렬의 한 열에는 입력 숫자를 얼마씩 더하고 뺄지 적혀 있다. 예를 들어 W<sub>Q</sub>의 열이 `[1,0,0]`과 `[1,−1,0]`이라면, x를 두 열에 각각 곱해 더해서 Q = `[1,0]`을 얻는다. **같은 층에서는 모든 토큰에 같은 W 세 개**를 사용한다. 토큰마다 새 행렬을 만드는 것이 아니라, 입력 x가 다르니 결과가 다르다. 학습은 이 행렬들이 유용한 정보를 찾아 쓰도록 숫자를 바꿔가는 과정이다.

<div class="tablewrap">

| 위치   | 입력 x      | Q         | K        | V        |
|--------|-------------|-----------|----------|----------|
| 로봇팔 | \[1, 0, 1\] | \[1, 1\]  | \[0, 1\] | \[2, 0\] |
| 흔들림 | \[0, 1, 1\] | \[0, −1\] | \[2, 0\] | \[0, 4\] |
| 크다   | \[1, 1, 1\] | \[1, 0\]  | \[1, 1\] | \[1, 1\] |

</div>

<span class="lesson-pill">방법 자세히</span>선택 읽기: 가상의 W까지 직접 계산해보기

<div class="lesson-details-body">

행 벡터 x에 아래 3×2 행렬을 각각 곱한다. 예를 들어 ‘흔들림’의 x = \[0, 1, 1\]에 W<sub>K</sub>를 곱하면 두 번째 행 \[1, 0\]과 세 번째 행 \[1, 0\]을 더해 \[2, 0\]을 얻는다.

    W_Q = [[ 1, 1], [ 0,-1], [0,0]]
    W_K = [[-1, 1], [ 1, 0], [1,0]]
    W_V = [[ 1,-3], [-1, 1], [1,3]]

의미를 학습한 실제 가중치가 아니라, 역할과 산수만 보이게 고른 행렬이다.

</div>

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="calculate" class="section lesson-chapter" chapter-label="가중합 실습">

<div class="lesson-kicker">

<span class="num">04장</span> 가중합 실습

</div>

<span class="tag">04 · 이 자료의 핵심 실습</span>

## ‘크다’의 Q는 앞의 두 토큰을 얼마나 참고할까?

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 2 · 종이에 계산한 Q·K·V가 실제 아키텍처에서 어디에 있나
</div>
<div class="vb-link">
<a href="https://arxiv.org/html/1706.03762v7#S3.F2">원문 그림 직접 보기 ↗</a> · 재배포 라이선스가 확인되지 않은 이미지이므로 저장소에는 내장하지 않음. 본문의 설명용 도식·원문 기반 수치로 오프라인 학습 가능.
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>왼쪽은 아래에서 위로 읽는다. Q와 K의 내적(MatMul) → 스케일링 → 필요하면 마스크 → Softmax → 오른쪽에서 올라오는 V와 두 번째 MatMul. 오른쪽 그림은 이 계산을 여러 헤드에서 병렬로 하고 결과를 Concat한 뒤 Linear로 다시 섞는 구조다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>우리의 작은 QKV 숫자 예제와 같은 길이다. 헤드마다 서로 다른 선형 변환을 학습한다. V는 관련도를 결정하는 K와 달리 가중합할 내용이다. 그림의 Mask(opt.)는 여러 종류 어텐션을 한 도식으로 일반화한 표현이다. 자기회귀 디코더에서는 인과 마스크가 필요하다.</p>
</div>
<figcaption>Vaswani et al. (NeurIPS 2017), Attention Is All You Need · <a href="https://arxiv.org/html/1706.03762v7#S3.F2">원문 번호 및 그림</a> · 비독점 arXiv 라이선스: 개인 학습용 발췌만 내장; Git은 원문 링크 및 자체 재구성</figcaption>
</figure>

<div class="q-core">

<span class="small">핵심 질문</span>Q와 K가 정한 비중은 V에 어떤 영향을 줄까?

</div>

어텐션은 **한 위치의 Q**로 볼 수 있는 위치 각각의 **K**와 점수를 낸 다음, 그 순서를 이용해 **V**를 섞는다. 이번에는 ‘크다’의 Q = \[1,0\]만 꺼내 계산한다.

### ① Q와 K를 비교한다: 내적

같은 자리에 있는 숫자끼리 곱해서 더한다. 예를 들어 ‘흔들림’의 K = \[2,0\]이면 `1×2 + 0×0 = 2`. 아래처럼 세 위치에 대해 반복한다. 원 논문의 형태대로 Q와 K에 들어 있는 차원 수 2의 제곱근으로 나눈다. 계산에 넣는 숫자가 지나치게 커지는 것을 줄이기 위한 단계다.

<div class="tablewrap worked">

| 비교할 K        | 내적          | ÷ √2  | 다음 단계의 비중 |
|-----------------|---------------|-------|------------------|
| 로봇팔 \[0, 1\] | 1×0 + 0×1 = 0 | 0.000 | 14.0%            |
| 흔들림 \[2, 0\] | 1×2 + 0×0 = 2 | 1.414 | 57.6%            |
| 크다 \[1, 1\]   | 1×1 + 0×1 = 1 | 0.707 | 28.4%            |

</div>

### ② 점수를 합이 1인 비중으로 바꾼다: softmax

0, 1.414, 0.707 그대로는 합이 1이 아니다. softmax는 각 값에 지수 함수를 적용한 뒤 그 합으로 나눈다. 이 예에서는 대략 `[1.00, 4.11, 2.03] ÷ 7.14`다. 높은 점수를 더 큰 비중으로 바꾸되 ‘하나만 고르고 끝’은 아니다.

<figure>
<div class="bars">
<span>로봇팔</span>
<div class="rail" aria-hidden="true">
<span style="width:14%"></span>
</div>
<strong>14.0%</strong><span>흔들림</span>
<div class="rail" aria-hidden="true">
<span style="width:57.6%"></span>
</div>
<strong>57.6%</strong><span>크다</span>
<div class="rail" aria-hidden="true">
<span style="width:28.4%"></span>
</div>
<strong>28.4%</strong>
</div>
<figcaption>‘크다’ 위치가 이 층의 한 헤드에서 세 위치의 V를 섞는 비중. 정답 확률이나 문장 전체의 설명이 아니다.</figcaption>
</figure>

### ③ 비중은 그대로 두고, 이번엔 V를 섞는다

<div class="formula">

0.140 × \[2,0\] + 0.576 × \[0,4\] + 0.284 × \[1,1\] ≈ \[0.564, 2.588\]

</div>

이것이 ‘크다’ 위치에 대해 이 헤드가 내는 **문맥 정보 벡터**다. 단어도, 점수 57.6%도, 로봇팔의 흔들림 계측값도 아니다. 이후 다른 헤드의 결과와 합치고, 원래 입력을 이어주는 경로와 추가 변환을 통해 다음 층으로 넘긴다.

<div class="note mist">

**K가 같고 V만 달라지면?** ‘흔들림’의 V를 \[0,4\]에서 \[0,8\]로 바꾼 가상 비교에서는, K와 Q가 그대로라 세 비중은 그대로다. 하지만 결과의 두 번째 칸은 2.588에서 약 4.892로 바뀐다. **K는 얼마나 가져올지, V는 무엇이 들어올지**의 차이다. 실제 모델에서 이 둘을 독립적으로 조작한다는 뜻은 아니다.

</div>

<span class="lesson-pill">방법 자세히</span>선택 읽기: 방금 계산을 논문 기호에 대응시키기

<div class="lesson-details-body">

`softmax(QKᵀ / √d`<sub>`k`</sub>`) V`. 행렬로 한 번에 적으면 여러 위치의 Q로 같은 계산을 한다. 행 하나가 ‘어느 위치가’, 열 하나가 ‘어느 위치를’ 보는 경우다. 본문의 예시는 그중 ‘크다’에 해당하는 한 행만 계산했다.

</div>

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="layer" class="section lesson-chapter" chapter-label="Transformer 층">

<div class="lesson-kicker">

<span class="num">05장</span> Transformer 층

</div>

<span class="tag">05 · 실제 LLM을 볼 때</span>

## 토큰마다, 여러 헤드와 여러 층에서 반복한다

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 1 · 원조 Transformer의 전체 구조
</div>
<div class="vb-link">
<a href="https://arxiv.org/html/1706.03762v7#S3.F1">원문 그림 직접 보기 ↗</a> · 재배포 라이선스가 확인되지 않은 이미지이므로 저장소에는 내장하지 않음. 본문의 설명용 도식·원문 기반 수치로 오프라인 학습 가능.
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>아래에서 위로 읽자. 왼쪽 입력 임베딩 → 인코더 N회 반복, 오른쪽은 출력 임베딩(한 칸 이동) → 마스크 자기어텐션 → 왼쪽 인코더에서 온 K,V를 참조하는 교차어텐션 → FFN → Linear/Softmax. Add &amp; Norm은 잔차 연결과 정규화다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>원 논문은 번역용 encoder-decoder 구조다. 오늘날 decoder-only LLM에서는 인코더와 교차어텐션 없이 인과 자기어텐션 블록을 여러 번 통과한다. 따라서 모든 블록을 그대로 LLM으로 이해하면 안 된다. LM Head의 확률은 어텐션 가중치와 별개다.</p>
</div>
<figcaption>Vaswani et al. (NeurIPS 2017), Attention Is All You Need · <a href="https://arxiv.org/html/1706.03762v7#S3.F1">원문 번호 및 그림</a> · 비독점 arXiv 라이선스: 개인 학습용 발췌만 내장; Git은 원문 링크 및 자체 재구성</figcaption>
</figure>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 4 · 학습 후 실제 어텐션의 연결을 들여다보기
</div>
<div class="vb-link">
<a href="https://arxiv.org/html/1706.03762v7#Sx1.F4">원문 그림 직접 보기 ↗</a> · 재배포 라이선스가 확인되지 않은 이미지이므로 저장소에는 내장하지 않음. 본문의 설명용 도식·원문 기반 수치로 오프라인 학습 가능.
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>인코더 6층 중 5층의 어텐션 시각화다. 첫 그림은 head 5 전체 연결, 두 번째는 단어 its에서 나오는 head 5·6의 연결만 보인 것이다. 특정 앞 단어에 집중하는 선과 다른 단어들에 약하게 연결되는 선을 비교한다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>헤드들이 문장 안의 관계를 다르게 포착했다는 정성적 사례다. 원조 인코더라 미래 위치를 볼 수 있다. 디코더 인과 마스크 예시가 아니며, 어텐션 선이 굵다고 모델의 유일한 판단 근거라고 해석하지 않는다.</p>
</div>
<figcaption>Vaswani et al. (NeurIPS 2017), Attention Is All You Need · <a href="https://arxiv.org/html/1706.03762v7#Sx1.F4">원문 번호 및 그림</a> · 비독점 arXiv 라이선스: 개인 학습용 발췌만 내장; Git은 원문 링크 및 자체 재구성</figcaption>
</figure>

<div class="vb-chart">

#### Table 3(A) · 같은 계산량 조건에서 attention head 수 비교

<div class="vb-bar">

1 head<span class="vb-track"></span>**24.9 BLEU**

</div>

<div class="vb-bar">

4 heads<span class="vb-track"></span>**25.5 BLEU**

</div>

<div class="vb-bar">

8 heads<span class="vb-track"></span>**25.8 BLEU**

</div>

<div class="vb-bar">

16 heads<span class="vb-track"></span>**25.8 BLEU**

</div>

<div class="vb-bar">

32 heads<span class="vb-track"></span>**25.4 BLEU**

</div>

[원문 수치](https://arxiv.org/html/1706.03762v7#S6.T3) · 자체 재시각화. WMT 영어→독일어 개발셋 newstest2013. BLEU 높을수록 좋다. 헤드 수를 늘리면서 각 헤드 차원을 달리하여 계산량을 유지한 실험. 무조건 헤드가 많을수록 좋은 것은 아니다. KV 캐시 속도나 현대 LLM 정확도 비교 아님.

</div>

<div class="q-core">

<span class="small">핵심 질문</span>각 토큰은 어떤 정보를 어디까지 읽고 다음 층으로 보낼까?

</div>

<div class="cards">

<div>

**Self-attention**

Q·K·V가 같은 입력 시퀀스에서 나온다. 같은 문장 안을 본다는 뜻이지, Q=K=V라는 뜻은 아니다.

</div>

<div>

**멀티헤드**

같은 위치도 여러 관점의 어텐션을 가진다. 이 가이드는 그중 한 헤드만 계산했다. 특정 헤드가 항상 ‘문법’만 본다고 단정할 수 없다.

</div>

<div>

**여러 층**

앞 층에서 섞인 문맥이 다음 층의 입력이 되므로, 같은 단어라도 문장과 층이 다르면 그 위치의 Q·K·V가 달라질 수 있다.

</div>

</div>

### 왜 처음 읽는 토큰이 뒤를 미리 보지 못하나?

일반적인 자기회귀 디코더는 **미래 가리기(causal mask)**를 쓴다. ‘로봇팔’ 위치는 자기 자신만, ‘흔들림’은 앞의 ‘로봇팔’과 자신을, ‘크다’는 세 위치 전부를 볼 수 있다. 이때 마지막 위치까지 처리한 표현으로 *다음* 토큰을 예측한다. 이미 입력으로 들어온 ‘크다’의 Q는 그 위치의 문맥을 만드는 데 쓰인 것이다. 아직 뽑지 않은 다음 토큰이 자기 Q를 앞서 만드는 게 아니다.

<div class="tablewrap">

| Q를 만드는 위치 | 로봇팔 K·V | 흔들림 K·V | 크다 K·V |
|-----------------|------------|------------|----------|
| 로봇팔          | 읽음       | 가림       | 가림     |
| 흔들림          | 읽음       | 읽음       | 가림     |
| 크다            | 읽음       | 읽음       | 읽음     |

</div>

이 표는 전역 causal self-attention의 예다. VLM의 시각 인코더나 양방향 인코더가 같은 방식으로 가려야 한다는 뜻은 아니다.

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="token-trace" class="section lesson-chapter" chapter-label="다층 토큰 흐름">

<div class="lesson-kicker">

<span class="num">06장</span> 다층 토큰 흐름

</div>

<span class="tag trace-kicker">추가 설명 · 한 번의 생성, 두 개 층, 다음 생성까지</span>

## 토큰이 하나씩 늘어날 때, KV 캐시는 정확히 어디에서 쓰이나?

<div class="q-core">

<span class="small">핵심 질문</span>새 토큰 하나가 더해질 때 각 층에서 무엇을 계산하고 무엇을 재사용할까?

</div>

**전체 입력은 병렬로 처리하고, 출력은 토큰 하나씩 생성한다.** 그런데 과거 토큰의 K·V가 왜 바뀌지 않는지, 한 층의 출력이 다음 층에서 어떻게 사용되는지까지 연결해야 캐시가 이해된다. 여기서는 일반적인 전역 causal self-attention 기반 디코더 LLM을 2개 블록·한 헤드로 단순화한다. 단어 하나를 토큰 하나로 취급하고, 수치와 생성 결과는 설명용 예시다.

<div class="trace-step">

### 01. 세 토큰이 들어오면: Q, K, V는 총 9개

<div class="trace-tokens">

A · 로봇팔이B · 크게C · 흔들린다

</div>

한 층의 입력 벡터가 3개라면 해당 층의 서로 다른 학습된 행렬 W<sub>Q</sub>, W<sub>K</sub>, W<sub>V</sub>를 각각 적용한다. Q·K·V는 서로 다른 역할의 벡터지, 세 개의 별도 문장이 아니다.

<div class="trace-scroll">

| 입력 | Q (비교 요청) | K (비교 기준) | V (섞을 정보) |
|------|---------------|---------------|---------------|
| A    | Q<sub>A</sub> | K<sub>A</sub> | V<sub>A</sub> |
| B    | Q<sub>B</sub> | K<sub>B</sub> | V<sub>B</sub> |
| C    | Q<sub>C</sub> | K<sub>C</sub> | V<sub>C</sub> |

</div>

**C 위치의 Q가 주체**라는 말은 C 위치의 출력 벡터를 업데이트한다는 뜻이다. Q<sub>C</sub>와 모든 허용된 K를 내적하고 (스케일링 후 softmax), 그 가중치로 V를 섞는다.

<div class="trace-math">

C의 점수 → softmax → \[0.60, 0.10, 0.30\]  
C의 Attention 출력 = 0.60 × V<sub>A</sub> + 0.10 × V<sub>B</sub> + 0.30 × V<sub>C</sub>

</div>

비율은 가상 값이다. 가중합 결과도 벡터다. 개별 차원이 문자 그대로 '로봇팔'이나 '속도'를 뜻하거나 이 비중이 최종 판단의 인과적 기여도인 것은 아니다.

</div>

<div class="trace-step">

### 02. Causal Mask: 동시에 계산해도 미래를 보지는 않는다

**연결해서 읽기**<a href="KV-Cache.html#token-trace" class="shelf-inline">KV 캐시 특집 ↗</a>

각 행은 업데이트할 토큰의 Q, 각 열은 참고할 K·V 위치다. ✓는 허용, ×는 가림이다. 학습에서 A까지의 결과로 B를 예측하도록 하는데, A 위치가 이미 B를 읽으면 정답을 미리 보는 셈이다. 그래서 가려진 점수는 softmax 전에 −∞로 처리해 가중치를 0으로 만든다.

<div class="trace-scroll">

| Q ＼ KV | A   | B   | C   |
|---------|-----|-----|-----|
| A       | ✓   | ×   | ×   |
| B       | ✓   | ✓   | ×   |
| C       | ✓   | ✓   | ✓   |

</div>

이 규칙은 모든 디코더 층에서 반복된다. 두 번째 층도 첫 번째 층의 A 출력에서 B·C·미래 D 정보를 받을 수 없다. 따라서 뒤에 D를 덧붙여도 기존 A·B·C의 과거 출력과 K·V는 변하지 않는다. 이것이 재사용의 근거다.

</div>

<div class="trace-step">

### 03. 한 Transformer 블록을 통과하면 무엇이 나올까?

**연결해서 읽기**<a href="KV-Cache.html#token-trace" class="shelf-inline">KV 캐시 특집 ↗</a>

<div class="trace-grid">

<div class="trace-box">

**입력**3개 토큰 × 4,096차원  
각 위치의 입력 벡터

</div>

<div class="trace-box">

**블록 내부**QKV → Attention 가중합 → 출력 투영 → 잔차·정규화·FFN 등

</div>

<div class="trace-box">

**출력**3개 토큰 × 4,096차원  
문맥이 반영된 벡터

</div>

</div>

토큰 수와 모델의 hidden dimension은 유지되지만 숫자들이 달라진다. 다음 블록은 이 출력에서 자기 층의 Q·K·V를 새로 만든다. 32층 모델이라면 32번의 층별 갱신을 하는 셈이다. Q/K/V 개별 차원과 헤드 수, 정규화 위치는 실제 모델 구조에 따라 다를 수 있다.

</div>

<div class="trace-step">

### 04. Prefill: 입력 A B C를 두 층에 한꺼번에 통과시킨다

<div class="trace-tokens">

A₀B₀C₀

</div>

<div class="trace-arrow">

↓ 최초 임베딩·위치 정보

</div>

<div class="trace-box">

**Transformer 1층**세 위치의 QKV를 병렬 계산하고 인과 마스크를 적용한다.<span class="cache-row">1층 캐시 = (K,V)₁\[A, B, C\]</span>

</div>

<div class="trace-arrow">

↓ A₁ · B₁ · C₁ (세 출력 벡터)

</div>

<div class="trace-box">

**Transformer 2층**A₁·B₁·C₁에서 2층 QKV를 새로 계산한다.<span class="cache-row">2층 캐시 = (K,V)₂\[A, B, C\]</span>

</div>

<div class="trace-arrow">

↓ A₂ · B₂ · C₂ (세 최종 벡터)

</div>

<div class="trace-box">

**LM Head → D 생성**첫 답을 생성할 때 마지막 위치 C₂를 사용해 어휘 점수를 구한다.

</div>

LM Head(Language Model Head)는 가령 4,096차원 벡터에 100,000개 어휘 각각의 점수를 출력하는 학습된 선형 변환이다. 점수(logits)를 softmax로 확률로 바꿀 수 있고, 생성 전략에 따라 다음 토큰을 선택한다.

<div class="trace-prob">

따라서****55%**그러나****15%**즉****10%**기타 합****20%**

</div>

D = '따라서'로 선택했다고 가정한다. 아직 D는 Transformer를 통과하지 않았으므로 캐시에는 A·B·C만 있다. 확률은 설명용이며 실제 모델은 단어보다 잘게 토큰화할 수 있다.

</div>

<div class="trace-step">

### 05. Decode: 새 토큰 D만 계산하지만 모든 층을 거친다

<div class="trace-tokens">

ABC<span class="new">D · 따라서</span>

</div>

<div class="trace-scroll">

| Q ＼ KV | A   | B   | C   | D   |
|---------|-----|-----|-----|-----|
| A       | ✓   | ×   | ×   | ×   |
| B       | ✓   | ✓   | ×   | ×   |
| C       | ✓   | ✓   | ✓   | ×   |
| D       | ✓   | ✓   | ✓   | ✓   |

</div>

전체 마스크를 그려 보면 앞의 3행은 그대로다. 실제 캐시 추론은 새 D행만 계산하므로 과거 Q가 필요 없고, 기존 K·V는 다시 계산하지 않아도 된다.

<div class="trace-tokens">

<span class="new">D₀ · 새 입력 임베딩</span>

</div>

<div class="trace-arrow">

↓

</div>

<div class="trace-box">

**1층 · D₀에서 새 Q₁(D), K₁(D), V₁(D) 계산**Q₁(D)가 1층의 K₁(A,B,C,D)와 비교 → 1층의 V₁(A,B,C,D)를 가중합 → D₁ 출력.<span class="cache-row">1층 캐시: 기존 \[A B C\] + 새 **D**</span>

</div>

<div class="trace-arrow">

↓ D₁ (다음 블록으로 전달되는 새 벡터 하나)

</div>

<div class="trace-box">

**2층 · D₁에서 새 Q₂(D), K₂(D), V₂(D) 계산**Q₂(D)가 *2층*의 K₂(A,B,C,D)와 비교 → 2층 V₂(A,B,C,D)를 가중합 → D₂ 출력.<span class="cache-row">2층 캐시: 기존 \[A B C\] + 새 **D**</span>

</div>

<div class="trace-arrow">

↓ D₂

</div>

<div class="trace-box">

**LM Head → E 생성**다음 토큰 E = '이동'을 선택했다고 하자. 아직 E의 KV는 없다.

</div>

<div class="trace-key">

**캐시는 층마다 별도다.** 2층에서 1층 K·V를 가져오는 것이 아니다. 1층 출력 D₁이 2층으로 넘어가고 2층은 자기 K·V 캐시를 읽는다. 과거 Q는 과거 행의 Attention 연산에 이미 사용되었으므로 저장할 필요가 없다.

</div>

</div>

<div class="trace-step">

### 06. 같은 흐름을 끝까지 반복하는 자기회귀 생성

<div class="trace-scroll">

| 이번에 처리     | 연산 완료 후 각 층 캐시 | LM Head가 선택 |
|-----------------|-------------------------|----------------|
| A B C (Prefill) | A B C                   | D · 따라서     |
| D (Decode)      | A B C D                 | E · 이동       |
| E (Decode)      | A B C D E               | F · 속도를     |
| F (Decode)      | A B C D E F             | G · 줄인다     |

</div>

매번 선택된 토큰을 다음 스텝의 입력으로 넣고 EOS(종료 토큰)나 기타 종료 조건에 도달할 때 멈춘다. 처음에 두 문장 전체를 입력했다면 모두 prefill에서 병렬로 계산한다. 모델이 답변을 생성하면서 문장을 끝내고 새 문장으로 넘어갈 때는 계속 한 토큰씩 생성한다. 문장 경계에서 캐시가 자동으로 초기화되는 것은 아니다.

<div class="trace-grid">

<div class="trace-box">

**캐시가 없으면**A B C → A B C D → A B C D E를 매번 모든 층에서 다시 계산

</div>

<div class="trace-box">

**캐시가 있으면**A B C를 prefill한 뒤 D → E만 각각 새로 계산. 과거 KV를 계속 읽음

</div>

</div>

별도의 새로운 사용자 질문에서도 이전 시퀀스와 같은 접두부(prefix)를 엔진이 보존한 경우 해당 부분을 재사용할 수 있다. 신규 질문 토큰은 함께 prefill한다. 과거 문맥을 중간에서 수정하거나 캐시가 제거되면 필요한 부분은 다시 계산해야 한다.

</div>

<div class="trace-key">

**결론:** 새 토큰은 모든 레이어를 통과하며 각 레이어의 과거 K·V에 Attention을 한다. 새 토큰의 K·V만 만들어 기존 캐시에 덧붙인다. 기존 토큰에 대한 투영·Attention·FFN을 반복하지 않으므로 계산량을 줄이지만, 과거 KV 읽기와 새 Attention 연산은 남고 캐시는 토큰 길이만큼 커진다.

</div>

VLM의 시각 인코더에도 반드시 동일한 인과 마스크가 적용되는 것은 아니다. 위 설명은 디코더의 일반적인 전역 인과 Attention으로 한정한다. VLA는 이런 문맥 표현을 행동 토큰 또는 별도 연속 행동 head·action expert에 연결할 수 있지만 구체적 구조는 모델마다 다르다. 설비 제어에는 별도 검증과 승인 경계가 필요하다.

참고: [Attention Is All You Need §3.2](https://arxiv.org/html/1706.03762#S3.SS2) · [Hugging Face KV cache 설명](https://huggingface.co/docs/transformers/main/cache_explanation). 위 도식은 입문용 재구성이다.

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="cache" class="section lesson-chapter" chapter-label="KV 캐시">

<div class="lesson-kicker">

<span class="num">07장</span> KV 캐시

</div>

<span class="tag">06 · 기존 캐시 자료로 돌아가기 전</span>

## 왜 Q는 쌓아두지 않고 K와 V를 쌓을까?

<div class="rl-source-mini">

**원전 · Qwen2-VL**  
<a href="https://arxiv.org/pdf/2409.12191#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 3 · VLM도 토큰을 쓰지만 위치가 다르다
</div>
<div class="vb-link">
<a href="https://arxiv.org/html/2409.12191v2#S2.F3">원문 그림 직접 보기 ↗</a> · 재배포 라이선스가 확인되지 않은 이미지이므로 저장소에는 내장하지 않음. 본문의 설명용 도식·원문 기반 수치로 오프라인 학습 가능.
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>왼쪽 개 사진 영상에서 시간·높이·너비 인덱스를 세 개의 숫자로 나타낸다. 오른쪽 이어지는 텍스트는 세 축의 위치가 동일하게 증가한다. M-RoPE가 이 위치 정보를 어텐션의 Q/K에 반영한다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>시각 토큰과 텍스트 토큰이 함께 디코더에 들어간다. 새 영상은 위치 숫자가 같아도 내용이 달라질 수 있다. 이전 KV를 그대로 쓰는 근거가 되지 않는다. 이 그림은 위치 표현이며 캐시 재사용 평가 그림은 아니다.</p>
</div>
<figcaption>Wang et al. (2024; ICLR 2025), Qwen2-VL · <a href="https://arxiv.org/html/2409.12191v2#S2.F3">원문 번호 및 그림</a> · 비독점 arXiv 라이선스: 개인 학습용 발췌만 내장; Git은 원문 링크 및 자체 재구성</figcaption>
</figure>

<div class="q-core">

<span class="small">핵심 질문</span>앞서 읽은 K·V는 왜 재사용하고 Q는 다시 계산할까?

</div>

교실에서 앞사람들이 이미 써 둔 색인(K)과 메모(V)가 있다. 새로운 사람이 와서 그 자료를 살펴볼 때 필요한 것은 **새 사람의 질문 Q**와 **앞사람들의 K·V**다. 앞사람이 예전에 어떤 질문 Q를 했는지 다시 읽을 필요는 없다. 그들의 질문으로 계산한 결과는 이미 해당 위치의 처리에 쓰였다.

<figure>
<div class="flow">
<div>
<strong>1. 입력 3개 처리</strong><span>각 층에 로봇팔·흔들림·크다의 K·V를 저장하고 첫 출력 토큰을 뽑는다.</span>
</div>
<div>
<strong>2. 첫 출력 토큰을 다시 입력</strong><span>그 위치의 새 Q·K·V만 계산한다. 이 Q가 이전 K 및 자기 K로 비중을 내고 V를 읽는다.</span>
</div>
<div>
<strong>3. 계속 생성</strong><span>방금 만든 K·V도 뒤를 위해 보관한다. 오래된 K·V를 매번 새로 만들진 않는다.</span>
</div>
</div>
<figcaption>한 층의 설명을 전체 디코더 층에서 반복한다. 과거 K·V는 다시 계산하지 않아도 읽어야 하므로, 문맥이 길어져도 모든 비용이 고정된다는 뜻은 아니다.</figcaption>
</figure>

<div class="note">

**왜 과거 K·V가 그대로인가?** 미래 가리기 때문에 앞 위치는 나중에 붙는 토큰을 볼 수 없다. 같은 모델·같은 시작 문맥이면 뒤에만 더 붙여도 앞 위치의 표현을 그대로 재사용할 수 있다. 반대로 *중간을 고쳐 쓰면*, 그 앞까지는 후보지만 바꾼 곳과 그 뒤의 표현은 일반적으로 새 문맥에 맞춰 다시 계산해야 한다.

</div>

### VLM에서는 시각 토큰도 같은가?

**연결해서 읽기**<a href="VLM-03.html#c2" class="shelf-inline">VLM 03 · 시각·언어 연결과 토큰 압축 ↗</a>

Qwen2-VL처럼 이미지에서 뽑은 시각 토큰을 언어 디코더에 넣는 구조를 보자. 디코더는 그 시각 토큰 위치의 K·V를 만들고, 뒤의 질문이나 답변 위치의 Q가 그 K·V를 읽을 수 있다. **사진을 처음에 토큰으로 바꾼 시각 인코더 계산**과 **디코더의 K·V 계산**은 서로 다르다. 예를 들어 고정 작업 규칙은 그대로인데 새 카메라 화면이 들어오면, 지원 엔진에서 규칙의 일치한 앞부분은 재사용 후보지만 새 화면의 시각 입력 처리는 필요하다.

복습할 질문: 기존 KV 특집의 PagedAttention은 K·V를 **어디에 놓는지**, Qwen2-VL은 디코더가 **무엇을 입력으로 읽는지**, CacheBlend는 문서가 중간에서 반복될 때 **어떤 K·V를 다시 만드는지**를 다룬다.

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="check" class="section lesson-chapter" chapter-label="확인 문제">

<div class="lesson-kicker">

<span class="num">08장</span> 확인 문제

</div>

<span class="tag">07 · 1분 확인</span>

## 이 세 문장이 답해지면 KV 캐시로 넘어가도 된다

<div class="q-core">

<span class="small">핵심 질문</span>Q, K, V와 캐시의 관계를 직접 설명할 수 있을까?

</div>

<span class="lesson-pill">확인 문제</span>Q가 달라지고 과거 K·V는 같다면 결과가 바뀔까?

<div class="lesson-details-body">

바뀔 수 있다. 새 Q는 같은 K에도 다른 비중을 주므로 같은 V를 다르게 섞는다. 책은 같아도 질문이 달라지면 같은 자료에서 다른 내용을 골라 읽는 것과 같다.

</div>

<span class="lesson-pill">확인 문제</span>캐시에 들어 있는 V는 확정된 답 문장인가?

<div class="lesson-details-body">

아니다. 입력 위치별·어텐션 층별로 계산한 숫자 벡터다. 새 Q에 따라 그중 어떤 비중을 쓸지 다시 정한다.

</div>

<span class="lesson-pill">확인 문제</span>‘크다’가 ‘흔들림’에 57.6%를 주었다. 모델이 그 단어 때문에 최종 답을 냈다고 봐도 될까?

<div class="lesson-details-body">

아니다. 교육용 예제의 한 층·한 헤드·한 위치의 V 혼합 비중이다. 다른 헤드와 층, 잔차 경로, 후속 변환도 최종 답에 영향을 준다.

</div>

원문 읽기 · [Attention Is All You Need, 어텐션 §3.2](https://arxiv.org/html/1706.03762#S3.SS2) · [임베딩 §3.4](https://arxiv.org/html/1706.03762#S3.SS4) · [Hugging Face, KV 캐시](https://huggingface.co/docs/transformers/main/cache_explanation) · [Qwen2-VL, 모델 구조 §2](https://arxiv.org/html/2409.12191#S2)

[↑ 처음으로](#top)

</div>

독립 HTML 입문 자료 · 숫자·문장·도식은 이해를 위한 예시이며, 실제 모델 추론을 재현한 결과는 아닙니다.

</div>

</div>

<div id="vb-zoom" class="vb-zoom" role="dialog" aria-label="그림 확대">

</div>

<div id="shelf-tech-lab" class="section">

<div class="ey">

TECHNICAL LAB · 계산을 직접 따라가기

</div>

## Q와 K의 내적이 V의 혼합 비율로 바뀌는 과정

<div class="math">

Attention(Q,K,V) = softmax(QKᵀ/√dₖ)V

</div>

Q: 현재 위치의 질의 벡터 · K: 각 참고 위치의 키 · V: 전달할 값 벡터 · dₖ: 키 벡터 폭. 아래는 dₖ=2, Q=\[q,1\], K₁=\[1,0\], K₂=\[0,1\], V₁=\[2,0\], V₂=\[0,4\]인 합성 예시다.

질의 첫 좌표 q · <span id="shelf-lab-value">1</span>

<div id="shelf-lab-output" class="lab-output" aria-live="polite">

</div>

의사코드 · 계산과 검증 절차

    1. 슬라이더에서 합성 입력 v를 읽는다.
    2. 위 수식과 고정된 정의로 결과를 계산한다.
    3. 입력을 바꿔 어떤 항이 변하고 어떤 항이 고정되는지 확인한다.

실제 학습 모델을 호출하지 않는 교육용 수치 계산이다.

수식·입력·결과는 원리를 설명하기 위한 합성 예제이며 논문 성능이나 실제 장치의 동작을 재현하지 않는다.

</div>

**다음에 연결해서 읽을 자료**<a href="KV-Cache.html" class="shelf-inline">KV 캐시 특집 ↗</a><a href="VLM-01.html" class="shelf-inline">VLM 01 · 이미지에서 토큰으로 ↗</a><a href="VLM-03.html" class="shelf-inline">VLM 03 · 시각·언어 연결과 토큰 압축 ↗</a>

<div class="shelf-copyright">

공개 연구 기반 교육자료. 논문의 원문 도판(허가된 CC BY 4.0)은 본문에 출처·변경 사항을 표시했으며 [라이선스 원문](https://creativecommons.org/licenses/by/4.0/)을 따른다. 원문과 자체 재구성 도식 및 가상 예제는 구별된다. 해당 자료는 실제 산업 프로젝트의 구현·실험 결과가 아니다.  
[연구 서재 홈](../index.html)

</div>
