# KV 캐시 특집

[HTML 교재](KV-Cache.html) · [연구 서재](../index.html)

<div id="rl-overview">

<div class="rl-kicker">

RESEARCH NOTES · 기초·모델 효율 · ALPAMAYO-STYLE

</div>

# KV 캐시 특집

2026-12-22 · 그림 중심 읽기 / 수식과 의사코드 / 상세 모드

<div class="rl-question">

핵심 질문 · 새 토큰 하나를 생성할 때 무엇은 이미 계산되어 있고 무엇은 다시 계산해야 하는가?

</div>

## 01 · 원전부터 확인하기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Efficient Memory Management for Large Language Model Serving with PagedAttention**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2309.06180#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#paged)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Qwen2-VL**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2409.12191#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#qwen)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2405.16444v3#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#blend)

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

Kwon et al. (SOSP 2023), Efficient Memory Management for Large Language Model Serving with PagedAttention · 원문 번호 및 그림 · CC BY 4.0 · 크기·포맷 조정

원문과 비교하며 각 모듈의 연결 순서를 읽는다. 공식 그림·출처·실험의 상세 해설은 아래 본문을 참조.

</div>

</div>

<div class="rl-flow" aria-label="설명용 데이터 흐름">

<div>

**Prefill**<span class="small">N개 토큰 병렬</span>

</div>

<div>

**레이어별 저장**<span class="small">K_l,V_l</span>

</div>

<div>

**Decode**<span class="small">새 토큰 1개</span>

</div>

<div>

**LM head**<span class="small">다음 토큰 분포</span>

</div>

</div>

설명용 구조도. 실제 논문 파라미터·입력 조건·학습 방법은 각 원문과 본문을 참고한다.

## 03 · 기술 심화 \| 수식과 텐서 흐름

<div class="rl-equation" role="math">

K_l←concat(K_l,k_new), V_l←concat(V_l,v_new); o_new = softmax(q_new K_lᵀ/√dₕ)V_l

</div>

l  
Transformer 레이어 index. 서로 다른 레이어는 같은 캐시를 공유하지 않는다.

K_l,V_l  
해당 레이어의 과거 토큰 키와 값. 예: \[B,H_kv,N,d_h\].

q_new  
이번 decode 단계의 새 토큰 질의. Q head 수는 KV head 수와 다를 수 있다(GQA).

N  
이미 저장한 토큰의 길이. new token은 모든 레이어를 차례로 거친다.

계산 예시 · 의사코드 자세히

32층·8 KV heads·128 width·BF16·batch=1이면 한 토큰당 32×2×8×128×2=131,072 B=128 KiB. 576개 시각 위치는 72 MiB, 144개 위치는 18 MiB. 원시 KV 크기 비교이지 모델 전체 VRAM이나 4배 지연 감소를 뜻하지 않는다.

    for layer in layers:
        q, k, v = project(h_new)
        cache[layer].K = concat_time(cache[layer].K, k)
        cache[layer].V = concat_time(cache[layer].V, v)
        h_new = layer.new_position(h_new, q, cache[layer])
    logits = lm_head(h_new)

입출력 및 계산 흐름을 설명하기 위한 의사코드이며 모델 전체의 실제 구현 또는 검증 결과가 아니다.

<div class="rl-caution">

**헷갈리기 쉬운 핵심**  
캐시가 정확히 재사용되려면 같은 접두부와 위치·모델 조건이 필요하다. 기존 이미지가 달라졌다면 동일 토큰 수·placeholder만으로 캐시 일치를 보장할 수 없다.

</div>

관련 개념: [QKV 입문](QKV.html) · [VLM 03 · 시각·언어 연결과 토큰 압축](VLM-03.html) · [시각에서 행동까지 · 8시간 워크북](Vision-to-Action-8h.html)

[본문으로 이어서 읽기 ↓](#token-trace)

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

<div id="lesson-content" role="main">

<div class="lesson-hero">

<div id="top" class="eyebrow">

기획 특집 01 · 논문 세미나 심화판 · 2026.12.22 보완

</div>

# KV 캐시: 어제 본 화면을 기억하는 걸까?

LLM은 이미 읽은 토큰의 중간 계산을 저장한다. VLM도 그럴 수 있지만, **새 화면을 읽는 일까지 사라지는 것은 아니다.**

기본 화면에서는 개념, 주요 도식, 결과와 적용 방법을 먼저 읽습니다. 상단 상세 내용을 켜면 방법·심화·확인 문제를 한꺼번에 펼칠 수 있습니다. 각 항목은 따로 펼치거나 접을 수도 있습니다.

<div class="vb-intro">

**그림 중심 개정 · 2026.12.23**

원문 Figure 번호·실험 결과에 연결한 해설을 추가했다. 자체 설명용 토큰 계산 예제는 논문의 실제 결과와 구분한다. 재사용 권리가 확인된 출판물만 이미지 내장; 나머지는 원문 링크와 재구성 수치·본문 도식으로 연결한다.

</div>

</div>

<div id="llm" class="section lesson-chapter" chapter-label="LLM의 캐시">

<div class="lesson-kicker">

<span class="num">01장</span> LLM의 캐시

</div>

## 1. LLM: 답을 저장하는 게 아니라, 읽어 둔 흔적을 저장한다

<div class="q-core">

<span class="small">핵심 질문</span>모델은 답 자체가 아니라 어떤 중간 계산을 기억할까?

</div>

매뉴얼을 보며 보고서를 쓴다고 생각해보자. 한 단어 쓸 때마다 매뉴얼 전체를 다시 읽는 대신, 이미 읽은 내용의 **찾아보기 표(K, Key)**와 **꺼내 쓸 메모(V, Value)**를 만들어 둔다. 다음 단어를 만들 때는 그때 필요한 질문(Q, Query)으로 찾아보기 표를 대조하고 관련 메모를 섞는다. 실제로 저장되는 건 문장이나 답안이 아니라 **각 어텐션 층의 숫자 배열**이다. [Hugging Face 설명](https://huggingface.co/docs/transformers/main/cache_explanation)

<figure>
<div class="flow">
<div>
<strong>① 입력 읽기 · Prefill</strong>시스템 지시와 질문의 토큰을 처리하고 층마다 K·V를 저장.
</div>
<div>
<strong>② 답 쓰기 · Decode</strong>새 토큰의 Q·K·V를 계산. Q로 이전 K를 비교해 V를 읽고, 새 K·V도 추가.
</div>
<div>
<strong>③ 다음 요청 · Prefix cache</strong>지원하는 서버라면, 이전 요청과 일치하는 앞부분의 K·V를 다시 쓸 수 있음.
</div>
</div>
<figcaption>설명용 도식. ②는 한 응답 안의 재사용이고, ③은 요청 사이에서 할 수 있는 별도 최적화다.</figcaption>
</figure>

중요한 차이: 캐시가 있어도 새 토큰이 과거 문맥을 *참조하는 연산*은 남는다. 일반적인 전역 어텐션에선 문맥이 길수록 읽을 K·V가 늘어난다. Prefix cache의 직접 효과는 재요청의 입력 계산과 첫 토큰 대기 시간을 줄이는 것이지, 같은 길이의 답변을 쓰는 작업을 없애는 게 아니다. [vLLM 공식 문서](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/)

<div class="deep">

### Q·K·V를 숫자 2개로 따라가기

제어 규칙 두 개를 읽었다고 해보자. 모델 안에서 지금 필요한 질문 Q가 ‘장애물’에 더 맞아, 과거 위치 두 개의 점수가 각각 2와 0이 나왔다고 가정한다. softmax는 이 점수를 합이 1인 가중치 **약 0.88과 0.12**로 바꾼다. 두 위치의 V가 설명용 숫자 10과 2라면, 이 어텐션 출력은 **0.88×10 + 0.12×2 ≈ 9.05**다. 실제 V는 긴 벡터고 이 숫자가 정답이나 위험 확률은 아니다.

다음 토큰이 ‘상태 확인’에 대해 묻게 되면 **새 Q와 가중치**가 생긴다. 하지만 이미 읽은 위치의 K·V는 또 만들 필요가 없다. 그래서 ‘어떤 답이 맞는지 기억했다’가 아니라 ‘다른 질문에도 재사용할 수 있는 중간 표현을 보관했다’가 정확하다.

</div>

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="token-trace" class="section lesson-chapter" chapter-label="다층 토큰 흐름">

<div class="lesson-kicker">

<span class="num">02장</span> 다층 토큰 흐름

</div>

<span class="tag trace-kicker">추가 설명 · 한 번의 생성, 두 개 층, 다음 생성까지</span>

## 토큰이 하나씩 늘어날 때, KV 캐시는 정확히 어디에서 쓰이나?

**연결해서 읽기**<a href="QKV.html" class="shelf-inline">QKV 입문 ↗</a>

<div class="q-core">

<span class="small">핵심 질문</span>Prefill과 반복 Decode에서 새 토큰과 과거 K·V는 어떻게 만날까?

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

<div id="vlm" class="section lesson-chapter" chapter-label="VLM의 캐시">

<div class="lesson-kicker">

<span class="num">03장</span> VLM의 캐시

</div>

## 2. VLM: 이미지 처리와 디코더 캐시는 다른 위치에 있다

**연결해서 읽기**<a href="VLM-03.html#c5" class="shelf-inline">VLM 03 · 시각·언어 연결과 토큰 압축 ↗</a>

<div class="q-core">

<span class="small">핵심 질문</span>영상 토큰과 텍스트 토큰을 함께 다룰 때 어떤 부분을 다시 계산할까?

</div>

Qwen2-VL 같은 구조에선 이미지나 영상이 시각 인코더를 거쳐 **시각 토큰**으로 바뀌고, 디코더가 텍스트와 함께 처리한다. 이때 ① 이미지 전처리/인코더 출력 재사용과 ② 디코더의 KV 재사용은 별개다. 동일 사진을 다른 위치에 넣으면 인코더 출력을 재사용할 수 있는 구현이라도, 앞 문맥이 달라진 디코더 KV는 그대로 붙여 쓸 수 없다. 모델·엔진마다 지원은 다르다. [Qwen2-VL](https://arxiv.org/abs/2409.12191) · [vLLM-Omni 캐시 설계](https://docs.vllm.ai/projects/vllm-omni/en/latest/design/feature/prefix_caching/)

<figure>
<div class="strip">
<span class="hit">고정 규칙 R1</span><span class="hit">스킬 목록</span><span>10:00 프레임 A</span><span>질문</span>
</div>
<div class="strip">
<span class="hit">고정 규칙 R1</span><span class="hit">스킬 목록</span><span class="fresh">10:01 프레임 B</span><span class="fresh">같은 질문</span>
</div>
<figcaption>초록은 동일한 시작 구간(재사용 후보), 노랑은 변경 지점 이후. 질문 문자열이 같아도 프레임 뒤에 있으면 해당 요청의 새 문맥으로 처리한다. 실제 재사용 토큰은 엔진의 블록 경계와 캐시 보존 여부에 따름.</figcaption>
</figure>

<div class="note">

**바뀌는 입력은 뒤로.** 카메라 번호나 같은 URL은 ‘같은 장면’의 증거가 아니다. 지원 엔진은 이미지 내용의 해시 등으로 입력을 구분한다. 움직이는 카메라·새 프레임에는 같은 식별자를 반복 지정하지 않는다. 반대로 같은 캡처를 다시 묻는 경우에는 계산을 재사용할 수 있지만, 그 사진이 *지금도 유효하다*는 보장은 별도다. [vLLM 이미지 해시 설계](https://docs.vllm.ai/en/stable/design/prefix_caching/)

</div>

또 다른 구조에선 디코더가 이미지 토큰을 한 줄로 섞지 않고 별도의 시각 특징을 교차 어텐션으로 볼 수 있다. 이 경우 무엇을 저장할지 구조를 먼저 확인한다. LiDAR 인코더를 붙일 때도 같은 질문이 필요하다. **점군 특징을 저장하는가, 디코더 KV를 저장하는가, 아니면 아예 수치 상태로 넘기는가?**

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="memory" class="section lesson-chapter" chapter-label="GPU 메모리">

<div class="lesson-kicker">

<span class="num">04장</span> GPU 메모리

</div>

## 3. 속도를 얻는 대신 GPU 메모리를 쓴다

**연결해서 읽기**<a href="GPTQ-Hessian.html" class="shelf-inline">GPTQ와 헤시안 행렬 ↗</a>

<div class="q-core">

<span class="small">핵심 질문</span>계산을 아끼는 대신 필요한 KV 저장 공간은 얼마나 커질까?

</div>

전역 어텐션이고 KV가 압축되지 않은 디코더, 단일 시퀀스의 단순 추정:

<div class="note">

`KV 바이트 ≈ 2(K+V) × 층 수 × KV 헤드 수 × 헤드 차원 × 토큰 수 × 값당 바이트`

</div>

예시: 32층 × KV 헤드 8개 × 차원 128 × FP16(2바이트)이면 **토큰당 128 KiB**, 8,192토큰이면 **1 GiB**. 시각 토큰이 1,024개 늘면 같은 가정에서 128 MiB가 더 든다. 모델 가중치·작업 공간·서버 할당 여유를 뺀 **KV만의 예시**이며, 실제 시각 토큰 수는 모델·해상도·프레임 수에 따라 다르다.

<div class="cards">

<div>

**KV 헤드 줄이기**  
GQA처럼 여러 Q 헤드가 K·V를 공유하는 구조라면, 계산식에는 Q가 아니라 KV 헤드 수를 넣는다.

</div>

<div>

**덜 저장하기**  
KV 양자화는 숫자를 더 작은 표현으로 저장한다. 품질과 지연은 별도 검증. 윈도우형 층은 저장 범위가 제한될 수 있다.

</div>

<div>

**잘 나눠 담기**  
페이지 방식은 KV를 블록 단위로 배치해 공간 낭비를 줄인다. 토큰 자체를 압축하는 기법과 다르다.

</div>

</div>

실제 캐시 전략과 CPU로 옮기는 방식의 장단점: [Transformers 공식 문서](https://huggingface.co/docs/transformers/kv_cache).

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="papers" class="section lesson-chapter" chapter-label="세 논문의 관계">

<div class="lesson-kicker">

<span class="num">05장</span> 세 논문의 관계

</div>

<div class="eyebrow">

세미나 길잡이 · 각 편 8~12분

</div>

## 4. 같은 KV를 다루지만, 서로 다른 문제를 푼다

<div class="q-core">

<span class="small">핵심 질문</span>서빙, 이미지 토큰화, 문서 캐시 재사용은 어떻게 다른 문제일까?

</div>

<div class="cards">

<div>

**서버 메모리가 먼저 막힌다**  
[① PagedAttention](#paged)  
KV를 어디에, 어떻게 배치할지.

</div>

<div>

**카메라를 넣으니 입력이 커진다**  
[② Qwen2-VL](#qwen)  
어떤 이미지를 몇 개의 토큰으로 읽을지.

</div>

<div>

**매뉴얼을 요청마다 다시 읽는다**  
[③ CacheBlend](#blend)  
입력 중간에 다시 나타난 문서의 계산을 어떻게 재사용할지.

</div>

</div>

한 편만 본다면 Qwen2-VL부터. 카메라 해상도와 시각 토큰이 왜 설비 판단의 지연 및 성능과 연결되는지 가장 직접적으로 보여준다.

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="paged" class="section lesson-chapter" chapter-label="PagedAttention">

<div class="lesson-kicker">

<span class="num">06장</span> PagedAttention

</div>

<div class="eyebrow">

논문 01 · 서빙 시스템 · SOSP 2023

</div>

## PagedAttention: 길이가 미정인 메모를 보관하는 법

<div class="rl-source-mini">

**원전 · Efficient Memory Management for Large Language Model Serving with PagedAttention**  
<a href="https://arxiv.org/pdf/2309.06180#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 3 · 기존 메모리 할당이 낭비하는 부분
</div>
<div class="vb-grid">
<a href="https://arxiv.org/html/2309.06180v1#S2.F3" class="vb-panel" data-zoom="" title="그림 확대"><span class="small">패널 1 · 눌러 확대</span></a>
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>왼쪽 A 요청과 오른쪽 B 요청의 토큰 슬롯을 본다. 이미 채운 영역 외에 미래 사용을 위해 예약한 슬롯, 끝내 쓰이지 않는 내부 단편화, 요청 사이의 빈 외부 단편화가 따로 표시된다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>문제는 KV를 보관하는 메모리 배치다. 답을 다시 사용하는 것이 아니라, 더 많은 요청의 KV를 동시에 담을 수 있게 만든다는 것이 PagedAttention의 출발점이다.</p>
</div>
<figcaption>Kwon et al. (SOSP 2023), Efficient Memory Management for Large Language Model Serving with PagedAttention · <a href="https://arxiv.org/html/2309.06180v1#S2.F3">원문 번호 및 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0 · 크기·포맷 조정</a></figcaption>
</figure>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 5 · 블록이 떨어져 있어도 한 번의 Attention
</div>
<div class="vb-grid">
<a href="https://arxiv.org/html/2309.06180v1#S4.F5" class="vb-panel" data-zoom="" title="그림 확대"><span class="small">패널 1 · 눌러 확대</span></a>
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>왼쪽 query forth에서 오른쪽 Block 0·1·2로 향하는 화살표를 따라간다. 실제 메모리 블록은 연속된 배열일 필요가 없다. 입력 순서에 해당하는 K와 V는 블록 매핑을 통해 찾는다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>같은 수학적 어텐션을 비연속 메모리에서 실행하는 방법. 페이지마다 다른 독립 답을 만든 뒤 평균 내는 것이 아니다.</p>
</div>
<figcaption>Kwon et al. (SOSP 2023), Efficient Memory Management for Large Language Model Serving with PagedAttention · <a href="https://arxiv.org/html/2309.06180v1#S4.F5">원문 번호 및 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0 · 크기·포맷 조정</a></figcaption>
</figure>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 6 · 논리 순서를 물리 주소로 번역
</div>
<div class="vb-grid">
<a href="https://arxiv.org/html/2309.06180v1#S4.F6" class="vb-panel" data-zoom="" title="그림 확대"><span class="small">패널 1 · 눌러 확대</span></a>
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>왼쪽은 요청 텍스트를 순서대로 채운 논리 블록(4토큰 예시). 가운데 Block Table에서 대응 번호를 찾고, 오른쪽 GPU DRAM의 Block 7→1→3 같은 비연속 실제 블록을 참조한다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>요청이 길어질수록 빈 블록만 새로 할당한다. 토큰 순서와 위치 의미는 메모리 주소와 독립적이다. 4토큰은 도식용이며 실제 최적 블록 크기와 동일하다는 뜻이 아니다.</p>
</div>
<figcaption>Kwon et al. (SOSP 2023), Efficient Memory Management for Large Language Model Serving with PagedAttention · <a href="https://arxiv.org/html/2309.06180v1#S4.F6">원문 번호 및 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0 · 크기·포맷 조정</a></figcaption>
</figure>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 8 · 여러 후보 응답의 공통 프롬프트 공유
</div>
<div class="vb-grid">
<a href="https://arxiv.org/html/2309.06180v1#S4.F8" class="vb-panel" data-zoom="" title="그림 확대"><span class="small">패널 1 · 눌러 확대</span></a>
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>왼쪽 후보 A1과 오른쪽 A2가 물리 Block 7을 함께 참조한다. 분기 뒤 서로 다른 토큰을 쓰는 블록만 Copy-on-write로 별도 할당한다. 참조 수 2→1 표시를 확인한다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>절약하는 것은 공통 앞부분의 중복 메모리다. 서로 다른 prefix나 이미지가 같다고 간주해서는 안 된다.</p>
</div>
<figcaption>Kwon et al. (SOSP 2023), Efficient Memory Management for Large Language Model Serving with PagedAttention · <a href="https://arxiv.org/html/2309.06180v1#S4.F8">원문 번호 및 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0 · 크기·포맷 조정</a></figcaption>
</figure>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 12 · 실제 서빙 그래프 6개로 검증
</div>
<div class="vb-grid">
<a href="https://arxiv.org/html/2309.06180v1#S5.F12" class="vb-panel" data-zoom="" title="그림 확대"><span class="small">패널 1 · 눌러 확대</span></a><a href="https://arxiv.org/html/2309.06180v1#S5.F12" class="vb-panel" data-zoom="" title="그림 확대"><span class="small">패널 2 · 눌러 확대</span></a>
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>가로축은 초당 요청 수(req/s), 세로축은 평균 정규화 지연(s/token; 각 요청의 전체 시간÷출력 토큰 수 후 평균)이다. 위 ShareGPT, 아래 Alpaca, 열별 OPT-13B(1 GPU), 66B(4), 175B(8). 파란 vLLM 곡선이 오른쪽으로 더 늦게 급상승하는지 같은 높이에서 비교한다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>논문은 비슷한 지연에서 2–4배 수준의 서빙 처리량 개선을 보고한다. ShareGPT에서 Orca(Oracle) 대비 1.7–2.7배 높은 요청률을 유지했다는 별도 결과다. 같은 요청 하나가 무조건 2–4배 빨리 끝나거나 제어 주기가 빨라진다는 뜻은 아니다. 데이터/모델/GPU와 스케줄러가 함께 영향을 준다.</p>
</div>
<figcaption>Kwon et al. (SOSP 2023), Efficient Memory Management for Large Language Model Serving with PagedAttention · <a href="https://arxiv.org/html/2309.06180v1#S5.F12">원문 번호 및 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0 · 크기·포맷 조정</a></figcaption>
</figure>

<div class="vb-chart">

#### Figure 13(a) 해설 · 같은 요청률에서 동시 처리 규모

<div class="vb-bar">

Orca (Max) 상대 기준<span class="vb-track"></span>**1×**

</div>

<div class="vb-bar">

vLLM (vs Orca Max)<span class="vb-track"></span>**4.3×**

</div>

[원문 수치](https://arxiv.org/html/2309.06180v1#S5.F13) · 자체 재시각화. OPT-13B, ShareGPT, 2 req/s. 논문 §6.2의 동시 처리량 상대 비교(4.3배), 절대 요청 수 아님. 같은 조건에서 Orca(Oracle) 대비 2.2배 동시 처리.

</div>

<div class="q-core">

<span class="small">핵심 질문</span>미리 알 수 없는 답변 길이를 GPU 메모리에서 어떻게 효율적으로 관리할까?

</div>

**한 문장:** 요청마다 GPU 메모리에 한 덩어리를 미리 예약하는 대신, 필요한 만큼 블록을 추가하고 위치는 표로 추적한다.

### 무엇이 문제인가?

답변이 언제 끝날지 모르는데, 요청마다 최대 길이로 넓은 칸을 잡아두면 빈자리가 곧바로 남는다. 끝난 요청이 자리를 비워도 남은 빈자리가 여러 곳에 나뉘어 있으면, 하나의 큰 연속 구간이 필요한 다음 요청은 못 들어갈 수 있다. 큰 책상 한 장 대신 비어 있는 서랍을 어디서든 하나씩 배정하는 게 비유다.

<figure>
<div class="strip">
<span class="hit">A의 첫 블록</span><span>B의 첫 블록</span><span class="hit">A의 두 번째 블록</span><span class="fresh">다음 요청에 쓸 빈 블록</span>
</div>
<div class="strip">
<span>요청 A가 읽는 순서: 물리 0 → 물리 2</span><span>요청 B: 물리 1</span>
</div>
<figcaption>설명용 재구성. 저장 위치가 듬성듬성이어도 요청별 블록 표가 논리적인 토큰 순서를 알려준다.</figcaption>
</figure>

### 입력 → 작동 → 결과

1.  **입력:** 모델에 여러 텍스트 요청이 들어오고 토큰이 하나씩 생성된다.
2.  **작동:** 한 블록이 차면 다음 빈 블록을 할당한다. 어텐션 커널이 블록 표를 따라가 KV를 읽는다. 여러 후보 답변이 같은 앞부분을 공유할 때는 가능한 블록을 가리켜 두고, 쓰기 때문에 갈라질 때 필요한 블록만 복사할 수 있다.
3.  **결과:** KV 자체를 의도적으로 근사하거나 줄이지 않고, 빈 공간과 중복을 줄여 같은 GPU에 더 많은 요청을 함께 넣을 수 있다. 마지막 부분 블록에는 빈 칸이 남을 수 있다.

<div class="deep">

아키텍처 해부 · 논문 그림 4~9 / §4

### 요청 하나가 처음 들어올 때부터, 답이 갈라질 때까지

<figure>

<figcaption>스케줄러는 실행 순서, 블록 매니저는 저장 주소, GPU 커널은 저장된 KV의 읽기와 계산을 맡는다 · 원문을 바탕으로 다시 그린 설명용 도식</figcaption>
</figure>

**세 가지를 구분하면 쉽다.** 스케줄러는 이번 계산에 묶어 넣을 요청을 고른다. 블록 매니저는 각 요청의 KV가 어느 GPU 공간에 있는지 관리한다. PagedAttention 커널은 그 주소들을 찾아가, 떨어져 보관된 KV를 대상으로 어텐션을 계산한다. *KV를 계산하는 모델을 새로 학습하는 게 아니라, 계산한 KV를 보관하고 읽는 방법을 바꾸는 것*이다.

<span class="lesson-pill">방법 자세히</span>논문 방법·계산 따라가기

<div class="lesson-details-body">

#### 손으로 따라가기: 4칸짜리 블록과 프롬프트 7토큰

1.  **Prefill 직후:** 논리 블록 0에 P1~P4, 논리 블록 1에 P5~P7을 넣는다. 예를 들어 실제 GPU의 7번과 1번 블록을 가져오면 주소 표는 `[7, 1]`이다. 1번 블록에 한 칸이 남는다. 프롬프트 마지막 위치의 출력으로 첫 답 토큰 G1을 뽑지만, 이 시점의 KV 표에는 프롬프트의 7개 위치가 들어 있다.
2.  **G1을 디코더에 다시 넣음:** G1의 K·V를 1번의 빈 칸에 추가하고 G1의 Q로 이전 입력과 현재 위치를 참조해 G2를 예측한다. 읽는 물리 주소는 7과 1이지만 모델이 보는 논리 순서는 P1→…→P7→G1이다.
3.  **G2를 처리:** 빈 칸이 없어서 물리 3번을 배정받고 표가 `[7, 1, 3]`이 된다. 이전 KV 전체를 더 넓은 연속 공간에 옮기지 않는다. 요청이 끝나면 더 이상 참조되지 않는 블록을 풀에 돌려준다.
4.  **답변 두 갈래를 만들 때:** 둘 다 같은 프롬프트라면 물리 7과 1을 함께 가리킨다. 아직 한 칸 남은 공유 블록에 서로 다른 생성 토큰을 써야 하면, 한쪽이 그 블록을 복사해 자기 사본에 쓴다. 이미 꽉 찬 공통 블록까지 복사할 필요는 없다. 이것이 `copy-on-write`다.

#### 가장 중요한 해석: ‘페이지별로 읽는다’ ≠ ‘페이지별로 따로 판단한다’

새 Q와 각 블록의 K를 비교하되, 개념적으로 점수 정규화의 기준은 **현재 위치에서 볼 수 있는 토큰 전체**다. 예컨대 두 블록의 가장 강한 원점수가 3과 1이라면 앞쪽이 더 큰 가중치를 얻는다. 블록마다 따로 확률 총합을 1로 만들고 합치면 둘을 똑같은 비중으로 취급하게 되어 원래 어텐션이 아니다. 메모리 배치는 바뀌어도 어텐션이 참조할 정보는 임의로 버리지 않는다.

논리적 Q·K 비교 → 전체 유효 위치 기준 softmax → 각 위치 V의 가중합

**용도 판단:** 블록이 크면 블록 읽기가 효율적일 수 있지만 마지막 빈칸이 더 낭비된다. 하나의 요청에서만 지연이 크다면 개선이 작을 수 있고, 많은 요청이 같은 GPU에 몰릴 때 더 중요하다. 디코더 문맥을 줄이는 기술이나 요청 간 prefix cache와는 다른 문제다. [설계·예제 §4](https://arxiv.org/html/2309.06180#S4) · [블록 크기 비교 §7](https://arxiv.org/html/2309.06180#S7)

**발표할 때:** “모델이 보는 순서는 그대로고, GPU에서 놓는 자리가 유연해진다. 그래서 한 답변이 반드시 빨라진다기보다 한 서버에 요청을 더 잘 담는다.”

</div>

</div>

### 논문이 실제로 확인한 것

Google Cloud A100에서 OPT 및 LLaMA 계열의 텍스트 서빙을 돌렸다. ShareGPT·Alpaca의 텍스트 길이를 바탕으로 도착 부하를 합성했고, FasterTransformer와 저자들이 재구현한 Orca 계열을 비교했다. 초록의 대표 결과는 비슷한 지연 수준에서 처리량 **2~4배**. 구체적으로 ShareGPT 조건에선 출력 길이를 미리 아는 가상 비교군 Orca Oracle보다 **1.7~2.7배**의 요청률을 유지했다. 이 범위는 모든 모델·부하의 보장값이 아니다. [원문 §6·그림 12](https://arxiv.org/html/2309.06180#S6)

<div class="note">

**가져올 실험:** 설비 한 대가 짧게 묻는 경우와 여러 설비가 동시에 묻는 경우를 분리한다. 요청 하나의 평균보다, 동시 입력이 늘 때 **p95 지연, OOM, 지연 예산 내 완료율**이 악화되는지 먼저 본다. 서버 교체 비교라면 엔진 전체 차이임을 명시하고, 페이징만의 효과라고 부르지 않는다.

</div>

[방법 §4](https://arxiv.org/html/2309.06180#S4) · [저자 공개 코드 vLLM](https://github.com/vllm-project/vllm)

<span class="lesson-pill">확인 문제</span>세미나 질문: 한 장비가 가끔 한 문장씩만 요청해도 이 논문만큼 빨라질까?

<div class="lesson-details-body">

그렇게 볼 근거는 없다. 핵심 이득은 KV가 메모리를 압박해 동시 처리 수가 제한될 때 크다. 단건은 인코딩·입력 읽기·토큰 생성 중 실제 병목부터 봐야 한다.

</div>

[↑ 논문 목차](#papers)

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="qwen" class="section lesson-chapter" chapter-label="Qwen2-VL">

<div class="lesson-kicker">

<span class="num">07장</span> Qwen2-VL

</div>

<div class="eyebrow">

논문 02 · 비전 언어 모델 · 2024

</div>

## Qwen2-VL: 카메라 화면이 LLM 입력이 되는 과정

<div class="rl-source-mini">

**원전 · Qwen2-VL**  
<a href="https://arxiv.org/pdf/2409.12191#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 3 · 멀티모달 위치 정보 M-RoPE 구조
</div>
<div class="vb-link">
<a href="https://arxiv.org/html/2409.12191v2#S2.F3">원문 그림 직접 보기 ↗</a> · 재배포 라이선스가 확인되지 않은 이미지이므로 저장소에는 내장하지 않음. 본문의 설명용 도식·원문 기반 수치로 오프라인 학습 가능.
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>왼쪽 개의 연속 프레임에서 각 패치/시각 토큰에 t,h,w 세 번호를 준다. 같은 사진에서는 t가 유지되고 h,w가 바뀐다. 이후 텍스트의 세 축은 같은 값을 가지며 직전 최대 ID 이후부터 증가한다. 오른쪽은 이를 회전 위치 임베딩으로 적용한다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>공간과 시간의 순서를 언어 토큰과 함께 표현하는 설계이므로 위치 정보가 KV의 문맥 조건에도 영향을 준다. 세 번호가 같은 시각 토큰이라도 새 이미지 내용이 바뀌면 캐시가 유효하다고 볼 수 없다.</p>
</div>
<figcaption>Wang et al. (2024; ICLR 2025), Qwen2-VL · <a href="https://arxiv.org/html/2409.12191v2#S2.F3">원문 번호 및 그림</a> · 비독점 arXiv 라이선스: 개인 학습용 발췌만 내장; Git은 원문 링크 및 자체 재구성</figcaption>
</figure>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 4 · 이미지 해상도를 높이면 항상 좋아질까?
</div>
<div class="vb-link">
<a href="https://arxiv.org/html/2409.12191v2#S3.F4">원문 그림 직접 보기 ↗</a> · 재배포 라이선스가 확인되지 않은 이미지이므로 저장소에는 내장하지 않음. 본문의 설명용 도식·원문 기반 수치로 오프라인 학습 가능.
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>가로축은 작은 이미지에 적용하는 최소 픽셀 기준(56×56부터 1120×1120), 세로축은 각 벤치마크 점수다. InfoVQA 빨강은 증가하지만 OCRBench 초록은 280×280 부근 이후 하락하며 MMMU 보라는 크게 향상되지 않는다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>저자들은 OCR의 작은 원본을 과도하게 확대하면 학습 분포에서 벗어날 수 있다고 해석한다. 해상도/토큰 증가가 센서에 없던 내용을 복원한다는 뜻은 아니다. 본 그림은 시각 이해 성능이지 KV 캐시 재사용 가속 측정이 아니다.</p>
</div>
<figcaption>Wang et al. (2024; ICLR 2025), Qwen2-VL · <a href="https://arxiv.org/html/2409.12191v2#S3.F4">원문 번호 및 그림</a> · 비독점 arXiv 라이선스: 개인 학습용 발췌만 내장; Git은 원문 링크 및 자체 재구성</figcaption>
</figure>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 24 · 실제 시각 grounding 입력과 출력
</div>
<div class="vb-link">
<a href="https://arxiv.org/html/2409.12191v2#A1.F24">원문 그림 직접 보기 ↗</a> · 재배포 라이선스가 확인되지 않은 이미지이므로 저장소에는 내장하지 않음. 본문의 설명용 도식·원문 기반 수치로 오프라인 학습 가능.
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>왼쪽 주차장 사진이 입력, 오른쪽은 논문이 예시로 보여 주는 빨간 차량의 시각화된 위치 출력이다. 두 장에서 같은 대상의 위치를 좁혀 주는 표시를 비교한다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>한 정성적 성공 사례일 뿐이다. 산업 현장 mm 단위 정확도, 가려진 물체 감지, 안전 구역 판정을 검증한 결과가 아니다. 출력 위치를 목표 후보로 쓰더라도 독립 기하 검증이 필요하다.</p>
</div>
<figcaption>Wang et al. (2024; ICLR 2025), Qwen2-VL · <a href="https://arxiv.org/html/2409.12191v2#A1.F24">원문 번호 및 그림</a> · 비독점 arXiv 라이선스: 개인 학습용 발췌만 내장; Git은 원문 링크 및 자체 재구성</figcaption>
</figure>

<div class="vb-chart">

#### Table 7 · OCRBench 점수(평균 이미지 토큰 수)

<div class="vb-bar">

고정 64<span class="vb-track"></span>**572**

</div>

<div class="vb-bar">

고정 576<span class="vb-track"></span>**828**

</div>

<div class="vb-bar">

고정 1,600<span class="vb-track"></span>**824**

</div>

<div class="vb-bar">

고정 3,136<span class="vb-track"></span>**786**

</div>

<div class="vb-bar">

동적 평균 1,924<span class="vb-track"></span>**866**

</div>

[원문 수치](https://arxiv.org/html/2409.12191v2#S3.T7) · 자체 재시각화. Qwen2-VL-7B의 동일 모델에서 해상도·시각 토큰 수만 변경한 벤치마크. 점수 축 0–1000. 동적 설정이 모든 벤치마크 최고라는 의미는 아님(예: InfoVQA 75.89 vs 고정 3,136의 77.27).

</div>

<div class="scrolltable">

| 입력 전략 | 평균 시각 토큰 | InfoVQA | RealWorldQA | OCRBench | MMMU  |
|-----------|----------------|---------|-------------|----------|-------|
| 고정      | 64             | 28.85   | 56.47       | 572      | 53.33 |
| 고정      | 576            | 65.72   | 65.88       | 828      | 52.78 |
| 고정      | 1600           | 74.99   | 69.54       | 824      | 52.89 |
| 고정      | 3136           | 77.27   | 70.59       | 786      | 53.44 |
| 동적      | 1924           | 75.89   | 70.07       | 866      | 53.44 |

</div>

<div class="q-core">

<span class="small">핵심 질문</span>카메라 한 장의 해상도와 위치 정보는 어떻게 시각 토큰이 될까?

</div>

**한 문장:** 사진 크기를 모두 같게 만들지 않고 상황에 따라 시각 토큰을 다르게 써서, 작은 글자나 자세한 장면을 읽을 여지를 남긴다.

### 무엇이 문제인가?

전체 현장 사진과 계기 숫자를 같은 크기로 읽으면, 한쪽은 해상도가 너무 작고 다른 쪽은 불필요하게 비쌀 수 있다. 지도를 볼 때 대형 지도은 한 장으로 펼치고, 작은 표지의 글자를 볼 때만 확대하는 것과 비슷하다.

<figure>
<div class="flow">
<div>
<strong>① 이미지/영상</strong>크기·프레임 수를 정한다. 인코더에 들어가는 이미지 자체가 달라질 수 있다.
</div>
<div>
<strong>② 시각 인코더 + 토큰 병합</strong>작은 패치에서 특징을 뽑고, 인접 특징을 모아 디코더가 읽을 시각 토큰을 만든다.
</div>
<div>
<strong>③ 텍스트와 함께 읽기</strong>시각 토큰과 질문을 함께 처리. M-RoPE로 텍스트 순서와 이미지 좌표, 영상 시간축 위치를 구분한다.
</div>
</div>
<figcaption>설명용 재구성. ②의 인코더 계산과 ③의 디코더 KV는 별개의 비용이며, 이 논문은 캐시 알고리즘 논문이 아니다.</figcaption>
</figure>

### 작게 숫자로 따라가기

원문 예시의 224×224 이미지라면, 패치 한 변이 14픽셀일 때 16×16 = 256개. 인접한 2×2 패치를 하나로 합치면 64개, 이미지 시작·끝 표식을 포함해 LLM에 들어가기 전 **66토큰**이다. 이는 논문의 특정 입력 예시로, 실제 서비스의 모든 이미지가 66토큰이라는 뜻은 아니다. [원문 §2.1](https://arxiv.org/html/2409.12191#S2.SS1)

<div class="deep">

아키텍처 해부 · 논문 그림 2~3 / §2

### 카메라 한 장이 모델 안에서 무엇으로 변하는가?

<figure>

<figcaption>이미지·영상과 텍스트는 서로 다른 경로에서 토큰이 된 뒤 Qwen2 디코더에 함께 들어간다 · 원문을 바탕으로 다시 그린 설명용 도식</figcaption>
</figure>

<span class="lesson-pill">방법 자세히</span>논문 방법·계산 따라가기

<div class="lesson-details-body">

#### 예시: “화면 오른쪽 하단에 작업 방해물이 보이나?”

1.  **전처리:** 선택한 크기와 프레임으로 이미지를 모델 입력에 맞춘다. ‘해상도 자유’는 크기 상한이 없다는 뜻이 아니다. 픽셀/토큰 예산이 있고, 실제로 디코더에 들어온 토큰 수를 기록해야 한다.
2.  **패치와 ViT:** 이미지의 작은 구획을 특징 벡터로 바꾸고, 시각 트랜스포머가 다른 구획과 관계를 읽어 문맥이 섞인 벡터로 만든다. 단순히 오른쪽 아래 픽셀의 색을 읽는 게 아니라 주변 형상과 함께 본다. ViT의 2D-RoPE는 이 시각 입력 안에서 패치의 행·열 위치를 반영한다.
3.  **인접 특징 병합:** 인코더 뒤의 MLP가 인접한 2×2 특징을 하나의 시각 토큰으로 만든다. 224×224 입력이면 16×16 패치 → 병합 후 8×8 = 64개 시각 토큰, 시작·끝 표시까지 66개다. 설명용으로 한 변이 2배인 448×448을 *그대로 처리한다면* 같은 산수로 256개 시각 토큰 + 표시 2개다. 두 배 해상도가 이 예에선 약 네 배의 공간 토큰을 뜻한다.
4.  **위치 정보와 함께 디코더에 입력:** 텍스트와 시각 토큰을 섞어 Qwen2에 넣는다. 이미지 안의 ‘오른쪽’과 영상의 ‘나중’을 1차원 줄번호 하나로 똑같이 취급하지 않는다. 디코더 M-RoPE의 세 축은 시간·높이·너비다. 텍스트는 예를 들어 한 위치를 `(7,7,7)`처럼 세 축에 동일하게 부여한다. 정지 이미지 안에서는 시간 축을 고정한 채 `(t,h,w)`의 행·열을 변화시키고, 영상은 시간 묶음이 넘어가면 시간축도 바뀐다. 좌표는 이해를 위한 기호이며 설비의 미터 좌표가 아니다.
5.  **응답 생성:** 디코더는 시각·텍스트 토큰을 포함한 문맥의 KV를 쓰며 다음 텍스트를 생성한다. 관찰이 불분명하면 추천 단계를 보류시키는 것은 응용 쪽의 정책이다. 모델 구조만으로는 보류나 확률의 신뢰도가 보장되지 않는다.

#### 영상은 사진 1장을 여러 번 넣는 것과 어떻게 다른가?

논문은 깊이 2의 3D 패치 임베딩으로 인접 프레임을 시간 방향에서도 같이 묶는다. 한 장짜리 이미지도 일관된 경로로 처리하려고 동일 프레임 두 장으로 취급한다. 이 결합은 입력의 시간 샘플링 해상도를 바꾼다. 따라서 카메라의 실제 촬영 시각, 모델이 채택한 프레임 시각, 디코더의 위치 번호는 서로 다른 개념이다. 짧은 변화는 선택한 프레임에 아예 안 찍힐 수 있고, 캐시나 큰 모델로도 그 관측을 복원하지 못한다.

#### ‘같은 화면’이라는 말의 세 가지 의미

<div class="scrolltable">

| 요청 변화                               | 가능한 재사용                                                     | 다시 할 일                                  |
|-----------------------------------------|-------------------------------------------------------------------|---------------------------------------------|
| 같은 캡처와 같은 전처리, 뒤 질문만 변경 | 지원 엔진이면 인코더 출력과 질문 이전의 일치된 디코더 prefix 후보 | 새 질문의 prefill과 답 생성                 |
| 같은 이미지지만 앞 작업 규칙이 변경     | 동일 입력의 인코더 출력은 별개로 재사용 후보                      | 앞 문맥이 달라진 지점 뒤의 디코더 KV 재처리 |
| 새 캡처·크롭·해상도 변경                | 변경 입력보다 앞에 있는 고정 텍스트만 exact-prefix 후보           | 새 시각 입력 처리와 변경된 문맥 계산        |

</div>

위 표는 **캐시 기능이 있는 구현**을 가정한다. 데이터의 신선도는 별도: 오래된 프레임을 똑같이 보내면 계산이 재사용될 수 있지만 최신 상태로 간주할 수는 없다. [원문 §2](https://arxiv.org/html/2409.12191#S2) · [vLLM 멀티모달 키 설계](https://docs.vllm.ai/en/stable/design/prefix_caching/)

**발표할 때:** “시각 인코더가 화면을 읽는 비용과 디코더가 그 내용을 문맥으로 읽는 비용은 다르다. 새 화면이 들어왔는데 텍스트 prefix가 적중했다고 해서 카메라 비용까지 사라지지 않는다.”

</div>

</div>

### 논문이 실제로 확인한 것

<div class="cards">

<div>

**고정 576 이미지 토큰**  
InfoVQA 검증 65.72 · OCRBench 828

</div>

<div>

**고정 3,136 이미지 토큰**  
InfoVQA 검증 77.27 · OCRBench 786

</div>

<div>

**동적 평균 1,924 이미지 토큰**  
InfoVQA 검증 75.89 · OCRBench 866

</div>

</div>

세 값은 Qwen2-VL-7B 저자 비교의 **벤치마크별 점수**다. 동적 설정은 여기서 OCRBench가 높았지만 InfoVQA는 고정 3,136이 더 높았다. 토큰 수를 늘리면 항상 이긴다거나, 이 점수 차이가 설비 탐지율 향상을 뜻하지 않는다. [원문 §3.3.1·표 7](https://arxiv.org/html/2409.12191#S3.SS3)

<div class="note">

**가져올 실험:** 공개/합성 장면에 작은 장애물과 가려진 영역을 만들어, ① 저해상도 전체 보기 ② 전체 보기 + 관심영역 확대 ③ 큰 해상도 전체 보기의 세 조건을 비교한다. **작은 대상 누락률, 관측 부족 시 보류율, 인코더 시간, 시각 토큰 수**를 함께 본다. 가상 설비의 하중 위치는 별도 계측 좌표로 검증하고, VLM 설명을 그대로 거리나 좌표값으로 취급하지 않는다.

</div>

[원문](https://arxiv.org/html/2409.12191) · [저자 공개 코드](https://github.com/QwenLM/Qwen2-VL)

<span class="lesson-pill">확인 문제</span>세미나 질문: 같은 프레임에서 자른 위치나 해상도를 바꾸면 캐시를 그대로 써도 될까?

<div class="lesson-details-body">

다른 시각 입력이다. 바뀐 전처리 결과를 같은 입력으로 취급하면 안 된다. 측정할 때도 프레임 ID와 함께 크롭·해상도 등 입력 설정을 기록한다.

</div>

[↑ 논문 목차](#papers)

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="blend" class="section lesson-chapter" chapter-label="CacheBlend">

<div class="lesson-kicker">

<span class="num">08장</span> CacheBlend

</div>

<div class="eyebrow">

논문 03 · RAG 추론 최적화 · EuroSys 2025

</div>

## CacheBlend: 매뉴얼 조각을 다시 쓰되, 앞뒤 맥락은 맞춘다

<div class="rl-source-mini">

**원전 · CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion**  
<a href="https://arxiv.org/pdf/2405.16444v3#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 1 · 네 가지 KV 처리법 한눈에 보기
</div>
<div class="vb-grid">
<a href="https://arxiv.org/html/2405.16444v3#S1.F1" class="vb-panel" data-zoom="" title="그림 확대"><span class="small">패널 1 · 눌러 확대</span></a>
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>위에서부터 전체 재계산, 공통 prefix만 재사용, 독립 chunk의 KV를 전부 이어 붙이기, CacheBlend의 일부 token 재계산이다. 네 번째 줄의 재계산 표시를 먼저 확인한다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>단순 재사용(세 번째)은 계산은 빠르지만 chunk 간 문맥이 빠진다. 네 번째는 그 상호작용을 일부 복구해 품질을 보전하려는 근사 최적화다.</p>
</div>
<figcaption>Yao et al. (EuroSys 2025), CacheBlend · <a href="https://arxiv.org/html/2405.16444v3#S1.F1">원문 번호 및 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0 · 크기·포맷 조정</a></figcaption>
</figure>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 4 · 왜 독립 문서 KV의 단순 결합이 깨지는가
</div>
<div class="vb-grid">
<a href="https://arxiv.org/html/2405.16444v3#S3.F4" class="vb-panel" data-zoom="" title="그림 확대"><span class="small">패널 1 · 눌러 확대</span></a>
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>왼쪽 위·아래 attention matrix의 노란 영역(앞 문서와 뒤 문서 사이 어텐션)을 비교한다. 위 전체 재계산에서는 연결이 관측되지만 아래 독립 결합에는 연결이 없다. 오른쪽 forward attention 분포도 달라진다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>논문의 두 선수 통계 비교 사례에서 각 문서의 정보를 비교할 때 문제가 된다. 여기서 cross-attention은 서로 다른 문서 조각 사이의 자기어텐션 상호작용을 뜻하며, 원조 encoder-decoder의 별도 모듈과 혼동하지 않는다.</p>
</div>
<figcaption>Yao et al. (EuroSys 2025), CacheBlend · <a href="https://arxiv.org/html/2405.16444v3#S3.F4">원문 번호 및 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0 · 크기·포맷 조정</a></figcaption>
</figure>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 9 · 어느 토큰을 다시 계산할지 층마다 좁히기
</div>
<div class="vb-grid">
<a href="https://arxiv.org/html/2405.16444v3#S4.F9" class="vb-panel" data-zoom="" title="그림 확대"><span class="small">패널 1 · 눌러 확대</span></a>
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>왼쪽 Layer 1에서 전체 계산과 기존 KV의 차이(검은 막대)를 본다. Layer 2에서는 선택된 세 토큰만 계산하고, Layer 3에서 두 토큰으로 좁힌다. 회색은 재계산, 흰색은 재사용이다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>이전 층에서 변동이 큰 토큰을 다음 층 후보로 삼는다. 각 층의 KV가 모두 동일하다고 가정하는 방법이 아니다. 후보 제외 후 변화가 다시 커지는 경우를 완전히 배제하는 보장은 없다.</p>
</div>
<figcaption>Yao et al. (EuroSys 2025), CacheBlend · <a href="https://arxiv.org/html/2405.16444v3#S4.F9">원문 번호 및 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0 · 크기·포맷 조정</a></figcaption>
</figure>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 6 · 많이 달라진 토큰부터 다시 계산하는 근거
</div>
<div class="vb-grid">
<a href="https://arxiv.org/html/2405.16444v3#S4.F6" class="vb-panel" data-zoom="" title="그림 확대"><span class="small">패널 1 · 눌러 확대</span></a>
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>가로축은 재계산 비율(%), 세로축은 forward attention deviation(원본 재계산과의 차이). Mistral-7B·Yi-34B·Llama-70B 모두 처음 몇 %에서 큰 폭으로 감소한 뒤 완만해진다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>고변화 토큰이 어텐션 차이의 큰 부분을 설명한다는 측정이다. 모든 문장이나 업무에 같은 비율을 쓰라는 뜻은 아니며 attention 편차가 최종 정답률을 보장하지 않는다.</p>
</div>
<figcaption>Yao et al. (EuroSys 2025), CacheBlend · <a href="https://arxiv.org/html/2405.16444v3#S4.F6">원문 번호 및 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0 · 크기·포맷 조정</a></figcaption>
</figure>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 12 · 실제 품질과 첫 토큰 시간(TTFT)의 절충
</div>
<div class="vb-grid">
<a href="https://arxiv.org/html/2405.16444v3#S6.F12" class="vb-panel" data-zoom="" title="그림 확대"><span class="small">패널 1 · 눌러 확대</span></a>
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>가로축 TTFT(초), 세로축 QA F1 또는 요약 Rouge-L 점수. 세 모델×네 데이터셋의 각 패널 안에서 빨간 사각형(CacheBlend)이 파란 전체 재계산/Prefix와 비슷한 높이이면서 왼쪽에 있는지 본다. 갈색×(Full KV reuse)는 더 왼쪽일 수 있지만 점수가 낮다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>2.2–3.3배 TTFT 개선, 본 비교에서 품질 차이 0.02 이내(논문 §7). 512토큰 조각 6개를 검색한 실험이며 Mistral-7B·Yi-34B·Llama-70B, A40 GPU와 NVMe 환경이다. 끝 토큰까지의 전체 응답시간이나 현장 실시간 판단 안전성을 의미하지 않는다.</p>
</div>
<figcaption>Yao et al. (EuroSys 2025), CacheBlend · <a href="https://arxiv.org/html/2405.16444v3#S6.F12">원문 번호 및 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0 · 크기·포맷 조정</a></figcaption>
</figure>

<figure class="vb-wrap">
<div class="vb-label">
원문 Figure · 그림으로 읽기
</div>
<div class="vb-title">
Fig. 16 · 재계산 비율에 따라 달라지는 정답 점수
</div>
<div class="vb-grid">
<a href="https://arxiv.org/html/2405.16444v3#S7.F16" class="vb-panel" data-zoom="" title="그림 확대"><span class="small">패널 1 · 눌러 확대</span></a>
</div>
<div class="vb-explain">
<strong>① 그림을 이렇게 읽자</strong>
<p>가로축 재계산 비율, 세로축 F1/Rouge-L. 빨간 점들은 CacheBlend의 측정 비율, 오렌지×는 0% 전체 재사용, 파란 점/삼각형은 Prefix/전체 재계산이다. 점들이 100% 재계산의 점수 높이에 가까워지는 구간을 본다.</p>
<strong>② 실제로 무엇을 말해 주나?</strong>
<p>Yi-34B의 네 데이터셋에서 5–18% 재계산 시 전체 재계산 대비 품질 손실 최대 0.002였다는 별도 결과다. 실제 업무 문맥에서 평가해 비율을 선택해야 하며 15%를 보편 안전 기준으로 쓰지 않는다.</p>
</div>
<figcaption>Yao et al. (EuroSys 2025), CacheBlend · <a href="https://arxiv.org/html/2405.16444v3#S7.F16">원문 번호 및 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0 · 크기·포맷 조정</a></figcaption>
</figure>

<div class="vb-chart">

#### Figure 12·§7 · TTFT 상대 단축 범위

<div class="vb-bar">

관측 최소<span class="vb-track"></span>**2.2×**

</div>

<div class="vb-bar">

관측 최대<span class="vb-track"></span>**3.3×**

</div>

[원문 수치](https://arxiv.org/html/2405.16444v3#S6.F12) · 자체 재시각화. 실험 내 모델 및 데이터셋별 전체 KV 재계산 대비 첫 토큰 시간 단축의 범위. 개별 작업 평균을 새로 계산한 값 아님.

</div>

<div class="q-core">

<span class="small">핵심 질문</span>이전에 계산한 문서 KV를 새 문맥에서 다시 쓰려면 무엇을 보정해야 할까?

</div>

**한 문장:** 요청의 맨 앞이 아닌 문서 조각의 KV도 가져오되, 문서들이 서로 영향을 주는 부분은 골라 다시 계산한다.

### 왜 똑같은 문서인데 바로 붙여 쓰면 안 되나?

예를 들어 공통 매뉴얼 B에 “예외가 아니면 진행”이라고 쓰여 있다. 이전 문서 A₁은 예외가 없다고 했지만, 이번 A₂는 특정 설비가 예외라고 한다. B의 글자는 같아도 그 앞에 무엇을 읽었는지에 따라 디코더의 내부 표현이 달라질 수 있다. 일반적인 Prefix cache에서는 달라진 지점 이후 B의 KV까지 자동으로 그대로 복사하지 않는다.

<figure>
<div class="strip">
<span class="hit">공통 지시</span><span>A₁: 예외 없음</span><span>B: 공통 매뉴얼</span>
</div>
<div class="strip">
<span class="hit">공통 지시</span><span class="fresh">A₂: 예외 있음</span><span class="fresh">같은 B, 달라진 앞 문맥</span>
</div>
<figcaption>설명용 재구성. CacheBlend가 어떤 토큰을 다시 계산할지는 규칙 문장의 의미를 사람이 표시하듯 고르는 게 아니라, KV의 변화량을 이용해 근사적으로 정한다.</figcaption>
</figure>

### 입력 → 작동 → 결과

1.  **입력:** 검색으로 가져온 반복 문서 조각, 문서별 사전 계산 KV, 새 질문.
2.  **작동:** 새 위치를 반영하고, 전체 문맥에서 달라질 가능성이 큰 토큰 일부를 다시 계산한다. 다음 층의 KV를 메모리로 읽어 오는 일과 현재 층의 재계산을 겹칠 수 있게 구성했다.
3.  **결과:** 단순 이어붙이기보다 문서 간 참조를 더 잘 보존하면서, 모든 토큰을 처음부터 읽는 비용을 줄이려는 접근이다. **완전히 같은 출력이나 판단을 보장하는 방법은 아니다.**

<div class="deep">

아키텍처 해부 · 논문 그림 3~4, 7~11 / §3~5

### 문서 조각의 KV를 재사용하려면, 왜 일부를 고쳐야 하나?

<figure>

<figcaption>검색된 텍스트에서 조각별 KV를 찾고, 불러오는 동안 다른 층의 필요한 토큰을 다시 계산한다 · 원문을 바탕으로 다시 그린 설명용 도식</figcaption>
</figure>

<span class="lesson-pill">방법 자세히</span>논문 방법·계산 따라가기

<div class="lesson-details-body">

#### 같은 문장이 다른 문맥을 갖는 예시

질문: “장비 A는 재개 조건을 충족했나?” 검색 조각 A: “A의 상태 확인 데이터가 아직 들어오지 않았다.” 공통 조각 B: “상태 확인이 끝난 장비만 재개 후보로 올린다.” 다른 질문에서는 A가 “상태 확인 완료”였다고 하자. B의 토큰 문자열은 같지만, 정상적인 full prefill에서 B의 각 토큰은 그 앞에 있는 A를 볼 수 있다. 이 영향은 층을 지나며 B의 표현과 K·V에 섞인다. **위치를 맞추는 것과 의미 문맥을 다시 반영하는 것은 두 문제**다.

<div class="scrolltable">

| 선택지             | 무슨 계산을 하나                                   | 예시에서 읽히는 정보                                                        |
|--------------------|----------------------------------------------------|-----------------------------------------------------------------------------|
| Full recompute     | 현재 A+B 전체의 KV를 처음부터 계산                 | B 내부 표현에도 A 문맥이 반영되는 기준선                                    |
| Exact prefix cache | 정확히 같은 앞부분만 그대로 사용하고 나머지는 계산 | A가 바뀌면 그 뒤 B도 현재 문맥으로 계산. 일치가 드물면 비용 절감 작음       |
| 조각 KV 단순 결합  | 따로 계산한 A와 B의 KV를 위치 보정 후 사용         | 답 토큰은 A와 B를 각각 보지만, B를 읽을 때의 A→B 문맥 반영은 부족할 수 있음 |
| CacheBlend         | 가져온 KV 중 바뀜이 큰 위치를 선별해 층별로 갱신   | 일부 문맥 반영을 복구하되 full recompute와 동일하다고 가정하지 않음         |

</div>

#### 층을 따라가 보기: 변화가 큰 토큰만 점점 추린다

1.  **키로 조각 검색:** RAG가 찾은 조각 목록과 대응하는 저장 KV를 조회한다. 어떤 장치에 있는지 확인하고, 로딩 컨트롤러가 프로파일을 참고해 재계산량을 정한다.
2.  **첫 층의 넓은 비교:** 결합 문맥에서 앞쪽 처리를 해 보고 변화를 크게 보이는 위치 후보를 고른다. **HKVD**는 새 문맥을 반영할 때 기존 KV와 차이가 큰 토큰이다. 후보는 사람이 정한 핵심 단어나 안전 중요도 목록이 아니다.
3.  **후속 층에서 좁히기:** 전 층에서 고른 후보를 다시 계산하고, 그중 변화가 큰 후보를 다음 층으로 보낸다. 논문이 이 방식을 택한 근거는 인접 층 사이에서 토큰별 변화 순위가 비슷했던 관찰이다. 모든 층에서 모든 토큰을 검사하면 절약하려던 계산을 되풀이하게 된다.
4.  **병렬화:** 한 층을 고치는 동안 다음 층 KV를 읽어 들인다. 처음과 마지막의 비용, 의존 관계를 빼고 보면 정상 상태의 한 단계는 둘을 더한 시간보다 느린 쪽에 가깝다. 예를 들어 읽기 8ms와 계산 5ms이면 설명용으로 순차 13ms vs 잘 겹칠 때 약 8ms다. GPU 메모리와 저장장치, 큐 대기 때문에 실제 총 시간은 이 단순 모델과 다르다.

**선별 비율은 성능 보증이 아니다.** 논문의 약 15%는 저자 조건의 실험에서 나온 선택이지, 다른 모델·센서·매뉴얼에서도 충분하다는 의미가 아니다. 희귀한 예외 규정을 놓치는지는 요약 점수와 다른 검증이 필요하다. 처음에는 전체 재계산을 기준으로 두고, exact prefix가 충분하지 않을 때만 시도할 이유가 생긴다. [후보 선별 §4](https://arxiv.org/html/2405.16444#S4) · [로딩과 결합 §5](https://arxiv.org/html/2405.16444#S5) · [실험 §7](https://arxiv.org/html/2405.16444#S7)

**발표할 때:** “문서를 따로 읽고 나중에 자료를 붙이면, 앞 장을 알고 다시 읽어야 바뀌는 부분이 있다. CacheBlend는 그 부분을 근사적으로 골라 일부만 다시 읽는다.”

</div>

</div>

### 논문이 실제로 확인한 것

Mistral-7B·Yi-34B·Llama-70B, 2WikiMQA·Musique·SAMSum·MultiNews로 질문응답·요약을 평가했다. 그림 12에서 전체 KV 재계산과 비교해 첫 토큰까지 걸린 시간을 **기준의 약 30~45%**로 줄였다(논문 표기 2.2~3.3배 개선). 품질 지표에서는 전체 재계산·prefix caching 대비 일부 설정에서 **0.01~0.03**의 점수 차이를 보고했다. 텍스트 벤치마크의 평균 결과로, 낮은 빈도의 치명적 오답까지 없음을 보여 주지는 않는다. [원문 §7·그림 12](https://arxiv.org/html/2405.16444#S7)

<div class="note">

**가져올 실험:** 같은 공통 매뉴얼을 두고 앞에 들어오는 설비별 예외·규정 버전을 바꾼다. ① 전체 재계산 ② 정확히 일치하는 prefix만 재사용 ③ CacheBlend식 부분 재계산을 비교한다. 첫 토큰 시간과 함께 **규칙 위반인데 ‘진행’이라고 답한 횟수**를 센다. 현장 영상의 유사 구간을 억지로 재사용하거나 행동 승인에 연결할 근거는 아니다.

</div>

[방법 §4](https://arxiv.org/html/2405.16444#S4) · [저자 공개 코드 LMCache](https://github.com/LMCache/LMCache)

<span class="lesson-pill">확인 문제</span>세미나 질문: 반복되는 문서가 전부 맨 앞의 고정 매뉴얼이라면?

<div class="lesson-details-body">

먼저 정확한 prefix 재사용으로 충분한지 본다. CacheBlend는 순서가 달라지거나 입력 중간에 반복 문서가 자주 등장할 때 검토할 가치가 있다.

</div>

[↑ 논문 목차](#papers)

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="field" class="section lesson-chapter" chapter-label="설비 적용">

<div class="lesson-kicker">

<span class="num">09장</span> 설비 적용

</div>

## 5. 설비 자율화: 고정 지식은 캐시하고, 현장 상태는 매번 확인

<div class="q-core">

<span class="small">핵심 질문</span>공통 규칙과 새로 관측된 상태를 언제 분리해야 할까?

</div>

<figure>
<div class="flow">
<div>
<strong>재사용 후보</strong>버전이 고정된 설비 규칙, 스킬 목록, 출력 형식. 입력 앞에 배치.
</div>
<div>
<strong>매번 관측</strong>새 카메라·LiDAR 프레임, 작업 위치, PLC 상태와 관측 시각.
</div>
<div>
<strong>별도로 검증</strong>추천·보류·인계 결과를 유효시간과 승인된 규칙으로 재확인. PLC 인터록은 그대로.
</div>
</div>
<figcaption>연구 적용 제안. KV 캐시는 모델의 계산 시간을 줄이는 장치이지, 현장 상태의 진실이나 제어 권한을 보장하는 장치가 아니다.</figcaption>
</figure>

가상의 로봇 작업셀라면 **‘다음 스킬 추천 vs 보류’**처럼 출력이 짧은 상위 판단부터 볼 만하다. 같은 모델의 출력 길이가 짧다면 긴 규칙을 반복해서 읽는 비용이 클 수 있다. 반면 프레임 인코딩이 지연 대부분이라면 텍스트 캐시로 얻는 이득은 작다. Jev처럼 선택지를 점수화하는 구조나 WAM처럼 액션을 병렬·반복 계산하는 구조에는 LLM의 토큰별 decode 절감을 그대로 적용하면 안 된다. 모델이 실제로 반복하는 연산부터 계측한다.

### 가장 작은 비교 실험 · 읽기 전용 재생

1.  **먼저 기준선:** 공개·합성 장면과 가상 PLC 상태로 같은 프롬프트를 캐시 끔/켬으로 비교한다. 모델·해상도·프레임·샘플링·하드웨어는 고정하고 첫 요청과 워밍업 후 요청을 나눠 측정한다.
2.  **세 입력 쌍:** 같은 프레임 재질문, 프레임만 변경(장애물 추가), 규칙 버전만 변경(허용 범위 변경). 마지막 두 경우는 최신 입력을 따른 결정이 캐시 끔과 같은지 확인한다. 관측이 늦으면 모델 대신 별도 검증 단계에서 보류 처리한다.
3.  **볼 숫자:** 인코더 시간, TTFT(첫 토큰), 전체 응답 p50/p95, 최대 VRAM, 실제 재사용 토큰 수, 추천·보류 판정의 일치율. 입력 변경에서 옛 판정이 남으면 속도 이득을 채택하지 않는다. 정상 판단 유지와 필요한 지연 개선이 둘 다 있어야 다음 단계.

실험은 제안이며 실제 설비나 모델로 벤치마크한 결과가 아니다. ‘최근 몇 초의 상태를 기억’하는 요구라면 관측 시각이 붙은 상태 저장소가 우선이고, KV 캐시는 그 대체재가 아니다.

<div class="deep">

### 같은 설비 요청을 세 논문에 각각 넣어보면

가상의 로봇 작업셀 판단 요청에 **고정 규칙 R7 + 새 카메라 컷 + 가상 상태값 + 검색한 장비 예외문서**가 있다고 하자. 세 논문은 이 요청의 서로 다른 곳에 관여한다.

<div class="scrolltable">

| 관찰                                                  | 먼저 볼 논문·비교                                         | 판단 기준                                                           |
|-------------------------------------------------------|-----------------------------------------------------------|---------------------------------------------------------------------|
| 단건은 괜찮지만 4개 장비가 몰리면 p95와 대기열이 급증 | PagedAttention: 정해둔 부하에서 동시 처리량과 메모리 비교 | 동시 부하일 때만 이점이 큰가? 실제 마감 내 완료율이 좋아지는가?     |
| 카메라를 붙이자 입력 전처리·인코더 구간이 대부분      | Qwen2-VL: 전경+후보 영역 크롭 vs 전체 고해상도            | 작은 대상 누락 또는 근거 부족 보류가 나빠지지 않는가?               |
| 긴 예외문서가 중간에 반복되지만 배열이 자주 바뀜      | CacheBlend: 전체 재계산·exact prefix·선택 재계산 비교     | TTFT가 줄어도 오래된 규칙을 인용하거나 금지 상태를 허용하지 않는가? |

</div>

**추천 순서:** 처음엔 최적화부터 고르지 말고 입력 준비, 시각 인코더, prefill, 첫 토큰, 전체 응답 시간을 나눠 기록한다. 시스템 전체는 별도의 규칙 검증과 관측 유효시간으로 결과를 걸러야 한다. 고정 규칙을 앞쪽에 일관되게 배치하는 것부터 시험하고, 실제 병목이 남는 곳에만 더 복잡한 방식을 붙인다.

</div>

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="quiz" class="section lesson-chapter" chapter-label="확인 문제">

<div class="lesson-kicker">

<span class="num">10장</span> 확인 문제

</div>

## 6. 제대로 이해했는지 30초 확인

<div class="q-core">

<span class="small">핵심 질문</span>캐시 적중과 최신 관측의 신뢰성을 구분할 수 있을까?

</div>

<span class="lesson-pill">방법 자세히</span>같은 매뉴얼이지만 카메라가 새 프레임을 보내면?

<div class="lesson-details-body">

정확히 일치하는 앞쪽 매뉴얼은 재사용 후보. 새 프레임과 그 뒤의 토큰은 새 문맥으로 처리한다.

</div>

<span class="lesson-pill">확인 문제</span>캐시가 많이 적중하면 안전성도 높아질까?

<div class="lesson-details-body">

아니다. 적중은 계산을 덜 했다는 뜻. 장애물·시각·설비 상태와 행동 허용 여부를 따로 확인해야 한다.

</div>

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

기초 특집 · 주간 신착 목록과 별개 · 도식과 수치 예시는 설명용 재구성

</div>

<div id="vb-zoom" class="vb-zoom" role="dialog" aria-label="그림 확대">

</div>

<div id="shelf-tech-lab" class="section">

<div class="ey">

TECHNICAL LAB · 계산을 직접 따라가기

</div>

## 토큰이 늘어날 때 KV 캐시의 용량

<div class="math">

M = B × L × 2 × Hₖᵥ × N × dₕ × s

</div>

B: 배치 크기 · L: 층 수 · 2: K와 V · Hₖᵥ: KV 헤드 수 · N: 저장된 토큰 수 · dₕ: 헤드 차원 · s: 값의 바이트 수. 예시는 B=1, L=32, Hₖᵥ=8, dₕ=128, BF16(s=2)이다. 할당기·메타데이터·모델 가중치는 제외한다.

컨텍스트 토큰 수 N · <span id="shelf-lab-value">2048</span>

<div id="shelf-lab-output" class="lab-output" aria-live="polite">

</div>

의사코드 · 계산과 검증 절차

    1. 슬라이더에서 합성 입력 v를 읽는다.
    2. 위 수식과 고정된 정의로 결과를 계산한다.
    3. 입력을 바꿔 어떤 항이 변하고 어떤 항이 고정되는지 확인한다.

실제 학습 모델을 호출하지 않는 교육용 수치 계산이다.

수식·입력·결과는 원리를 설명하기 위한 합성 예제이며 논문 성능이나 실제 장치의 동작을 재현하지 않는다.

</div>

**다음에 연결해서 읽을 자료**<a href="QKV.html" class="shelf-inline">QKV 입문 ↗</a><a href="VLM-03.html" class="shelf-inline">VLM 03 · 시각·언어 연결과 토큰 압축 ↗</a><a href="Vision-to-Action-8h.html" class="shelf-inline">시각에서 행동까지 · 8시간 워크북 ↗</a><a href="GPTQ-Hessian.html" class="shelf-inline">GPTQ와 헤시안 행렬 ↗</a>

<div class="shelf-copyright">

공개 연구 기반 교육자료. 논문의 원문 도판(허가된 CC BY 4.0)은 본문에 출처·변경 사항을 표시했으며 [라이선스 원문](https://creativecommons.org/licenses/by/4.0/)을 따른다. 원문과 자체 재구성 도식 및 가상 예제는 구별된다. 해당 자료는 실제 산업 프로젝트의 구현·실험 결과가 아니다.  
[연구 서재 홈](../index.html)

</div>
