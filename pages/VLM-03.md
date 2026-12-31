# VLM 03 · 시각·언어 연결과 토큰 압축

[HTML 교재](VLM-03.html) · [연구 서재](../index.html)

<div id="rl-overview">

<div class="rl-kicker">

RESEARCH NOTES · 비전·언어 · ALPAMAYO-STYLE

</div>

# VLM 03 · 시각·언어 연결과 토큰 압축

2026-12-31 · 그림 중심 읽기 / 수식과 의사코드 / 상세 모드

<div class="rl-question">

핵심 질문 · 많은 visual token의 폭을 바꾸는 것과 수를 줄이는 것은 무엇이 다른가?

</div>

## 01 · 원전부터 확인하기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Improved Baselines with Visual Instruction Tuning (LLaVA-1.5)**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2310.03744v2#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#c3)

</div>

</div>

<div class="rl-paper-card rl-hascover">

<a href="https://proceedings.mlr.press/v202/li23q/li23q.pdf#page=1" class="rl-cover-link" target="_blank" rel="noopener"></a>

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models**

원문 PDF 첫 페이지 · CC BY 4.0 · 크기/압축 조정

<a href="https://proceedings.mlr.press/v202/li23q/li23q.pdf#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">라이선스</a> · [본문 해설 ↓](#c4)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Qwen2-VL**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2409.12191v2#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#c5)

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

원문 Figure · Liu et al. Fig. 1 오른쪽 구조 패널 — 아래의 사진은 ViT→MLP로 전달되고, 오른쪽 질문은 tokenizer와 embedding을 거친다. 두 토큰 열(주황·노랑)이 위의 Vicuna-13B로 합류한다. 이 그림은 13B 모델이며 아래 계산은 7B 설정이다. 원문에서 확대. CC BY 4.0, 크기 조정.

원문과 비교하며 각 모듈의 연결 순서를 읽는다. 공식 그림·출처·실험의 상세 해설은 아래 본문을 참조.

</div>

</div>

<div class="rl-flow" aria-label="설명용 데이터 흐름">

<div>

**Vision tokens**<span class="small">N_v×D_v</span>

</div>

<div>

**Projector/Query**<span class="small">차원 변환·요약</span>

</div>

<div>

**Visual prefix**<span class="small">N_l×D_l</span>

</div>

<div>

**LLM**<span class="small">언어/행동 출력</span>

</div>

</div>

설명용 구조도. 실제 논문 파라미터·입력 조건·학습 방법은 각 원문과 본문을 참고한다.

## 03 · 기술 심화 \| 수식과 텐서 흐름

<div class="rl-equation" role="math">

Z = Attn(Q_learn,K_v,V_v) ∈ ℝ^{N_q×D_q}; Y=Z W_p∈ℝ^{N_q×D_l}

</div>

N_v,D_v  
비전 토큰 수와 특징 폭.

Q_learn  
Q-Former의 학습 가능한 N_q개 query. 사용자 질문과 별개.

K_v,V_v  
이미지 표현을 key/value 공간으로 투영한 결과.

W_p  
LLM 입력 폭으로 맞추는 projection. 차원 정렬과 토큰 압축은 서로 독립.

계산 예시 · 의사코드 자세히

LLaVA-1.5는 336/14=24, 576 patch tokens를 MLP로 \[576,4096\]에 대응시키는 7B 예시. BLIP-2는 학습 query 32개로 요약한 뒤 projection. Qwen2-VL 2×2 merge는 576→144 positions. 동일 decoder 가정에서 token 수는 KV 저장 비용과 연결되지만 실제 모델 성능·지연은 별도.

    V = vision_encoder(image)            # [N_v,D_v]
    # A: token마다 차원만 투영
    Y_full = MLP(V)                       # [N_v,D_l]
    # B: 학습 query로 읽기
    Z = q_former(learned_queries, V)      # [N_q,D_q]
    Y_query = project(Z)                  # [N_q,D_l]
    output = llm(concat(Y_query,text_tokens))

입출력 및 계산 흐름을 설명하기 위한 의사코드이며 모델 전체의 실제 구현 또는 검증 결과가 아니다.

<div class="rl-caution">

**헷갈리기 쉬운 핵심**  
세 모델은 서로 다른 학습과 architecture를 사용한다. 한 모델의 query 수를 다른 모델에 그대로 대입하거나 공간 정확도를 보장한다고 해석하지 않는다.

</div>

관련 개념: [VLM 02 · 이미지 인코더와 공간 정보](VLM-02.html) · [QKV 입문](QKV.html) · [KV 캐시 특집](KV-Cache.html)

[본문으로 이어서 읽기 ↓](#c4)

</div>

<div class="rl-reading-divider">

DETAILED PAPER WALKTHROUGH · 원문 그림, 방법, 실험과 해석

</div>

<div class="shelf-bar">

[← 연구 서재](../index.html)비전·언어 · 2026-12-31[연관 교재 ↓](#shelf-related-end)

</div>

<div role="main">

<div class="hero">

<div class="eyebrow">

THURSDAY STUDY · VISUAL LANGUAGE MODELS

</div>

# VLM 입문 03 \| 시각·언어를 연결하는 방법

**목요 학습 세미나 · 003 · 2026.12.31 · 예상 학습 35~45분**

<div class="cards">

<div>

**576 → 576**패치별 projector

</div>

<div>

**257 → 32**학습된 Query 압축

</div>

<div>

**256 → 64**지역 2×2 병합

</div>

</div>

수치는 각 논문의 서로 다른 입력 조건이며 동일 모델 성능 비교가 아니다. 모바일에서 도식·원문 그림은 가로로 스크롤하여 읽을 수 있다.

</div>

<div id="c1" class="section chapter">

<div class="kicker">

LESSON 003 · CHAPTER 01

</div>

## 01. 핵심 질문: 이미지 벡터가 LLM 안에서 어떻게 쓰이는가?

2강에서는 이미지가 여러 패치로 분해되고 ViT를 통과하면서 각 패치가 주변 패치와 관계를 반영한 벡터로 바뀐다는 것을 살펴봤다. CLIP은 이미지와 문자열을 의미적으로 가깝게 정렬할 수 있다. 그런데 이미지 인코더의 출력과 LLM의 입력은 차원도 다르고, 그 의미 체계도 다르다. LLM이 이미지를 이해하려면 **연결 모듈(connector)** 이 필요하다.

이번 시간에는 세 가지 해법을 비교한다. LLaVA-1.5는 패치 특징을 각각 LLM 공간으로 옮긴다. BLIP-2는 학습된 Query로 필요한 정보를 요약한다. Qwen2-VL은 이미지 크기에 따라 토큰 수를 유동적으로 정하고 인접 패치들을 합친다. 마지막으로 Flamingo의 외부 시각 메모리 cross-attention과 구분한다. 논문은 최신 순위가 아니라 서로 다른 구조적 선택을 이해하기 위해 골랐다.

<figure class="fig">
<div class="visual">

</div>
<figcaption>설명용 합성 장면. 녹색 원은 가상의 배치 후보이며 실제 물리적으로 안전하다는 의미가 아니다.</figcaption>
</figure>

예를 들어 사진에서 두 물체 사이 틈에 또 다른 물체를 놓을 수 있는지 판단한다고 하자. 똑같은 사진이라도 모델에 전달되는 정보의 표현 방식은 다를 수 있다. 작은 표식이나 좁은 틈에 대한 특징이 요약 단계에서 사라진다면 LLM이 아무리 커도 원래 픽셀을 직접 복원할 수는 없다. 반대로 높은 해상도를 통째로 넘긴다고 정확한 실제 거리나 안전성을 알게 되는 것도 아니다.

**이번 강의에서 구분할 네 가지**

- **Feature dimension (D):** 토큰 하나가 갖는 숫자 개수. 학습된 벡터의 표현 공간이다.
- **Token count (N):** 벡터가 몇 개 있는지. 입력 시퀀스 길이, 연산량 및 캐시 크기와 연결된다.
- **Alignment:** 두 표현 체계를 학습으로 맞추는 과정. 숫자 개수가 같다고 자동으로 의미가 통하지 않는다.
- **Grounding:** 언어 표현이 실제 관측의 위치·물체와 맞닿는 성질. metric 3D 위치나 물리 검증과는 별개다.

</div>

<div id="c2" class="section chapter">

<div class="kicker">

LESSON 003 · CHAPTER 02

</div>

## 02. 연결 모듈의 기초: 차원 변환과 토큰 압축은 다르다

**연결해서 읽기**<a href="VLM-02.html" class="shelf-inline">VLM 02 · 이미지 인코더와 공간 정보 ↗</a>

<figure class="fig">
<div class="visual">

</div>
<figcaption>설명 도식. connector는 token 수 N과 feature 폭 D 중 하나 또는 둘 모두를 변화시킨다.</figcaption>
</figure>

시각 인코더의 출력 행렬을 X ∈ ℝ^(N×Dᵥ) 라고 하자. 한 행이 패치 하나의 contextual feature이다. LLM의 hidden size가 Dₗ 이면 LLM에 직접 넣는 벡터는 Dₗ 차원이 필요하다.

가령 실제 이미지를 축소한 설명용 모델에서 X가 4×3이고 LLM의 hidden size가 2라면 3×2 행렬 W를 곱하는 것으로 4×2 행렬 Z를 만들 수 있다.

    X = [[2,0,1],      W = [[1,0],      Z = X W = [[3,1],
         [0,2,1],           [0,1],                 [1,3],
         [1,1,0],           [1,1]]                 [1,1],
         [0,0,2]]                                  [2,2]]

토큰 4개가 각각 변환됐고 개수는 그대로다. 학습된 W는 단순히 기존 숫자를 잘라내는 것이 아니라 어떤 특징의 조합을 다음 모델이 활용하기 쉬운 형태로 바꾼다. 이 연산만으로 토큰 간 상호작용이 새롭게 생기지는 않는다. 다만 X는 이미 ViT attention을 거친 벡터이므로 다른 패치의 문맥이 반영되어 있다.

이에 비해 4개 행을 1개로 평균하면 \[1.75,1.75\]라는 요약 벡터가 만들어진다. 토큰 수는 줄지만 어느 패치가 어떤 특징을 가졌는지 구별하기 어려워진다. 학습 가능한 압축은 단순 평균보다 유연하지만, 필요한 정보의 보존은 학습 목적과 데이터로 검증해야 한다.

<figure class="fig">
<div class="visual">

</div>
<figcaption>설명용 행렬 모양 도식. 위 계산의 4개 행은 그대로 전달되거나 평균으로 하나가 된다.</figcaption>
</figure>

**Q, K, V를 다시 생각해 보자.** Attention에서 Q는 현재 토큰이 참고할 정보를 찾는 벡터, K는 참고할 토큰이 제공하는 탐색 표현, V는 실제로 합쳐질 내용에 해당한다. Self-attention은 Q/K/V 모두 같은 시퀀스에서 유도된다. Cross-attention은 Q가 한 시퀀스에서, K/V는 다른 시퀀스에서 유도된다. 어느 경우도 Q가 사람이 정한 명시적 질문 문장일 필요는 없다.

상세 수식 \| 차원과 attention

하나의 head를 가정하면 Q ∈ ℝ^(N_q×d), K ∈ ℝ^(N_k×d), V ∈ ℝ^(N_k×d_v). Attention 행렬 A = softmax(QKᵀ / √d)는 N_q×N_k이며 각 행의 합이 1이다. 출력 AV는 N_q×d_v. **출력 행 수는 K/V가 아니라 Q의 수에 의해 결정**된다. 실제 multi-head attention은 head별 projection, concat 및 output projection을 적용한다. 이후 residual + normalization + FFN과 여러 층을 통과하며 표현이 고도화된다.

</div>

<div id="c3" class="section chapter">

<div class="kicker">

LESSON 003 · CHAPTER 03

</div>

## 03. LLaVA-1.5: 패치를 유지하며 의미 공간을 연결

<div class="rl-source-mini">

**원전 · Improved Baselines with Visual Instruction Tuning (LLaVA-1.5)**  
<a href="https://arxiv.org/pdf/2310.03744v2#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

**논문 1.** Liu et al., *Improved Baselines with Visual Instruction Tuning*, CVPR 2024, arXiv:2310.03744v2 (2024-05-15). [원문](https://arxiv.org/html/2310.03744v2) · [CVPR](https://openaccess.thecvf.com/content/CVPR2024/html/Liu_Improved_Baselines_with_Visual_Instruction_Tuning_CVPR_2024_paper.html) · [코드](https://github.com/haotian-liu/LLaVA)

핵심은 연결 모듈을 굳이 복잡하게 만들지 않아도 충분히 강한 VLM을 학습할 수 있다는 것이다. 기존 LLaVA의 linear connector를 두 층 MLP로 바꾸고, 학습 데이터에 VQA와 응답 형식 등을 더했다.

<figure class="fig">
<div class="visual">
<a href="https://arxiv.org/html/2310.03744v2#S1.F1" class="zoom" target="_blank" rel="noopener"></a>
</div>
<figcaption><strong>원문 Figure · Liu et al. Fig. 1 오른쪽 구조 패널</strong> — 아래의 사진은 ViT→MLP로 전달되고, 오른쪽 질문은 tokenizer와 embedding을 거친다. 두 토큰 열(주황·노랑)이 위의 Vicuna-13B로 합류한다. 이 그림은 13B 모델이며 아래 계산은 7B 설정이다. <a href="https://arxiv.org/html/2310.03744v2#S1.F1">원문에서 확대</a>. CC BY 4.0, 크기 조정.</figcaption>
</figure>

**실제 7B 체크포인트의 입력부터 출력까지.** 336×336 RGB 이미지가 CLIP ViT-L/14에 들어간다고 하자. 14×14 픽셀 패치이므로 가로 24, 세로 24, 총 576개이다. ViT 내부는 CLS까지 577개 벡터를 만든다. LLaVA-1.5-7B의 설정은 끝에서 두 번째 vision layer(layer −2)의 patch features를 사용한다. 따라서 CLS를 제외한 576×1024 행렬이 연결 모듈의 입력이다. 이는 CLIP의 최종 전역 contrastive embedding(768차원)과 다르다.

<figure class="fig">
<div class="visual">

</div>
<figcaption>실제 LLaVA-1.5-7B 체크포인트 설정에 기반한 설명 도식. 128 위치 중 1 image placeholder 대체 → 총 703 위치.</figcaption>
</figure>

MLP는 각 행에 동일하게 적용된다. 입력 1024차원을 LLM 폭 4096으로 변환하고 GELU 및 두 번째 projection을 거쳐 4096차원을 출력한다. 576개 벡터가 576개로 유지된다. 이 행들은 어휘 ID가 아니라 **연속적인 embedding**이다. 이미지 자리표시자는 576개의 시각 임베딩으로 치환되고, 언어 임베딩과 동일한 시퀀스에 들어간다. 가령 텍스트 토큰 127개와 이미지 자리표시자 1개인 128개 위치가 들어오면, 128−1+576=703개 위치를 처리한다(패딩/잘림 전의 단일 이미지 예).

LLM의 각 층은 causal self-attention을 수행한다. 이미지 뒤에 오는 질문 또는 출력 토큰은 앞에 배치된 시각 임베딩을 참고할 수 있다. 입력에는 서로 다른 종류의 벡터가 들어가지만, 최종 LM head를 통과한 출력은 다음 어휘 토큰에 대한 점수이다. 사진의 모든 패치가 각각 단어로 번역되는 것이 아니다.

**학습 과정.** Stage 1에서 frozen vision encoder와 LLM을 잇는 connector를 이미지-텍스트 쌍으로 학습한다. Stage 2에서 vision encoder를 동결하고 connector와 LLM을 visual instruction tuning한다. 사진과 질문으로부터 답변을 만들고 정답 답변 토큰의 next-token prediction loss를 줄인다. 연결 모듈이 학습되었다고 해서 별도의 픽셀별 정답이나 3D 좌표가 자동으로 지도되는 것은 아니다.

### 원문 실험으로 파악하기: MLP가 정말 좋은가?

**Table 2 — 7B, 이미지 224 설정에서 연속된 두 행을 비교.** 다음 수치는 원문 표를 발췌하여 다시 구성했다.

<div class="table-wrap">

| 조건                           |  GQA |    MME | MM-Vet |
|--------------------------------|-----:|-------:|-------:|
| Row 2: VQAv2 + 형식 프롬프트   | 46.8 | 1323.8 |   26.3 |
| Row 3: 위 설정 + MLP connector | 47.3 | 1355.2 |   27.8 |

</div>

<figure class="fig">
<div class="visual">
<div class="smallplots">

</div>
</div>
<figcaption>원문 Table 2 row 2–3 수치 재구성. 각 그래프는 0부터 시작하고 축 범위가 다르다. 색은 기준/MLP 변경. <a href="https://arxiv.org/html/2310.03744v2#S3.T2">원문 표</a>.</figcaption>
</figure>

GQA는 이미지 기반 질문 답변, MME는 여러 perception/cognition 과제를 묶은 점수, MM-Vet은 복합적인 시각 언어 응답 능력 평가다. 척도가 서로 다르므로 한 축에서 숫자를 비교하지 않는다. 이 설정에서 MLP로 바뀔 때 세 점수가 모두 조금 상승했다. 다만 Table 2 전체에는 학습 데이터·프롬프트·해상도·모델 규모가 단계별로 변화한다. 전체 점수 상승을 MLP 하나의 효과라 할 수 없고, 오차 범위도 이 표에서 확인되지 않는다.

**Table 2 Row 5→6:** 같은 7B의 입력 224→336으로 늘리면 GQA 50.3→51.4, MME 1426.5→1450, MM-Vet 30.8→30.3이다. 해상도를 키우는 것이 모든 평가를 개선하지는 않는다.

<figure class="fig">
<div class="visual">
<a href="https://arxiv.org/html/2310.03744v2#S3.F2" class="zoom" target="_blank" rel="noopener"></a>
</div>
<figcaption><strong>원문 Figure · Liu et al. Fig. 2</strong> — 상단은 원본을 격자로 나눠 각각 인코딩하고, 하단은 축소한 전역 이미지도 따로 인코딩한다. 두 종류의 특징을 LLM에 함께 전달한다. 별도 HD 구성이지 기본 7B의 단일 336px 경로가 아니다. <a href="https://arxiv.org/html/2310.03744v2#S3.F2">원문에서 확대</a>. CC BY 4.0, 크기 조정.</figcaption>
</figure>

원문 Table 1에서도 같은 사진의 옷 색깔을 물었을 때, 답변 형식 지시를 추가한 예는 한 단어로 응답했고 일반 지시는 문장으로 응답했다. 이것은 학습 데이터와 제시 형식이 행동에도 영향을 준다는 의미다. 텍스트 답변의 형식이 맞아도 근거가 정확하거나 물리적으로 타당하다는 보장은 없다.

상세 \| 실제 설정 검증 링크와 캐시 예고

[7B 모델 설정](https://huggingface.co/liuhaotian/llava-v1.5-7b/raw/main/config.json) · [CLIP vision config](https://huggingface.co/openai/clip-vit-large-patch14-336/raw/main/config.json) · [patch feature selector](https://github.com/haotian-liu/LLaVA/blob/main/llava/model/multimodal_encoder/clip_encoder.py) · [MLP builder](https://github.com/haotian-liu/LLaVA/blob/main/llava/model/multimodal_projector/builder.py) · [embedding 삽입](https://github.com/haotian-liu/LLaVA/blob/main/llava/model/llava_arch.py). 동일한 decoder를 가정하면 visual positions의 K/V도 각 decoder layer에 저장될 수 있다. 메모리 계산과 바뀐 이미지의 재계산 여부는 4강에서 다룬다.

</div>

<div id="c4" class="section chapter">

<div class="kicker">

LESSON 003 · CHAPTER 04

</div>

## 04. BLIP-2: 입력 이미지에서 학습된 Query로 추출

<div class="rl-source-mini">

**원전 · BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models**  
<a href="https://proceedings.mlr.press/v202/li23q/li23q.pdf#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a> · 위 첫 페이지 캡처와 함께 읽기

</div>

**연결해서 읽기**<a href="QKV.html" class="shelf-inline">QKV 입문 ↗</a>

**논문 2.** Li, Li, Savarese, Hoi, *BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models*, ICML 2023, arXiv:2301.12597v3 (2023-06-15). [원문](https://arxiv.org/html/2301.12597v3) · [학회 PDF](https://proceedings.mlr.press/v202/li23q/li23q.pdf) · [LAVIS](https://github.com/salesforce/LAVIS/tree/main/projects/blip2)

어떻게 수백 개의 이미지 벡터를 32개로 줄일 수 있을까? BLIP-2는 Q-Former(Querying Transformer)라는 연결 모듈을 학습한다. 이때 Q는 고정된 위치의 이미지 패치나 사용자가 입력한 문장이 아니다. **32개의 학습 가능한 query 벡터가 입력 이미지의 K/V를 cross-attention으로 읽으면서 각각 요약 feature를 만든다.**

<figure class="fig">
<div class="visual">
<a href="https://arxiv.org/html/2301.12597v3#S3.F2" class="zoom" target="_blank" rel="noopener"></a>
</div>
<figcaption><strong>원문 Figure · Li et al. Fig. 2</strong> — 왼쪽 파란 인코더는 동결, 주황 self-attention과 cross-attention 경로에서 learned query가 이미지와 상호작용한다. 오른쪽 mask는 ITM/ITG/ITC의 query-text 접근 범위를 구분한다. 회색은 masking, 흰색은 허용. <a href="https://arxiv.org/html/2301.12597v3#S3.F2">원문에서 확대</a>. CC BY 4.0, 크기 조정.</figcaption>
</figure>

원문 Fig. 2에는 Q-Former 안에서 query끼리 self-attention하고 이미지 특징을 cross-attention하는 구조, 그리고 세 학습 objective별 attention mask가 그려져 있다. 학습 가능한 query는 이미지마다 같은 초기 파라미터를 사용하지만, 이미지 정보와 상호작용한 출력은 입력마다 달라진다. 실제 예시는 ViT-L/14 257×1024 feature를 32×768 feature로 축약한다. 257개는 224px 입력의 16×16 패치와 CLS에 해당하는 예이다. Cross-attention 결과는 query 수만큼만 남고 이후 FC는 각 행 폭을 LLM에 맞춘다.

<figure class="fig">
<div class="visual">

</div>
<figcaption>설명용 cross-attention 도식. 각 query가 여러 K/V를 읽는다. 실제 query는 물체 이름에 고정되지 않으며, 아래 숫자 예제로 가중합을 확인한다.</figcaption>
</figure>

**작은 숫자 예제.** 아래 행렬은 학습 결과가 아니라 softmax 이후 가중치를 가정한 예다. 4개 패치 feature를 각각 왼쪽 단서 \[2,0\], 오른쪽 단서 \[0,2\], 작은 표식 \[1,3\], 배경 \[0,0\]으로 단순화한다.

<div class="table-wrap">

| query | 왼쪽 | 오른쪽 | 표식 | 배경 | AV 출력        |
|-------|-----:|-------:|-----:|-----:|----------------|
| q₁    | 0.60 |   0.10 | 0.25 | 0.05 | \[1.45, 0.95\] |
| q₂    | 0.10 |   0.50 | 0.35 | 0.05 | \[0.55, 2.05\] |

</div>

q₁은 왼쪽 feature를 많이 가져오고 q₂는 오른쪽/표식 feature를 크게 가져온다. 각각의 행의 합은 1이다. 결과가 2개가 되었어도 모든 공간 세부 정보가 동일하게 보존되는 것은 아니다. 실제 학습된 query 역할에 “왼쪽”, “오른쪽”을 명시적으로 할당하지 않는다. 여기서는 직관을 위해 예를 든 것이다.

<figure class="fig">
<div class="visual">
<a href="https://arxiv.org/html/2301.12597v3#S3.F3" class="zoom" target="_blank" rel="noopener"></a>
</div>
<figcaption><strong>원문 Figure · Li et al. Fig. 3</strong> — 위쪽 OPT는 projected queries와 text embeddings가 decoder로, 아래쪽 FlanT5는 visual prompt + prefix text가 encoder로 입력된다. 눈송이는 동결된 모듈 표시다. <a href="https://arxiv.org/html/2301.12597v3#S3.F3">원문에서 확대</a>. CC BY 4.0, 크기 조정.</figcaption>
</figure>

**두 단계의 학습이 필요한 이유.** 첫 번째 단계는 Q-Former의 visual representation을 언어와 연관되도록 만드는 것이다. 이미지-텍스트 대조학습(ITC), 이미지 기반 텍스트 생성(ITG), 이미지-텍스트 정합 판별(ITM)이 서로 다른 mask를 사용한다. 두 번째 단계는 Q-Former 출력에 FC를 붙여 frozen LLM이 받아들일 수 있는 visual prompt를 만들고 이미지 조건부 언어 생성 loss로 학습한다. Decoder-only OPT와 encoder-decoder FlanT5를 모두 실험했다. Fig. 3의 위쪽은 visual prompt가 decoder 입력으로 들어가고, 아래쪽은 visual prompt와 prefix text가 encoder 입력으로 들어가는 구조다. **두 모델의 decoder cache 구조나 비용을 동일하다고 가정해서는 안 된다.**

### 원문 실험으로 파악하기: 32개 요약 토큰으로 충분한가?

원문 Table 2의 zero-shot VQA 결과에서 일부 비교를 발췌했다. VQAv2 test-dev와 OK-VQA test는 서로 다른 벤치마크다.

<div class="table-wrap">

| 모델                      | 학습 대상 파라미터 | 전체 파라미터 | VQAv2 test-dev | OK-VQA test |
|---------------------------|-------------------:|--------------:|---------------:|------------:|
| Flamingo80B               |              10.2B |           80B |           56.3 |        50.6 |
| BLIP-2 ViT-L + OPT 2.7B   |               104M |          3.1B |           49.7 |        30.2 |
| BLIP-2 ViT-g + FlanT5 XXL |               108M |         12.1B |           65.0 |        45.9 |

</div>

<figure class="fig">
<div class="visual">

</div>
<figcaption>원문 Table 2 수치 재구성. 학습 조건 및 규모가 달라 32개 query만의 효과는 아니다. <a href="https://arxiv.org/html/2301.12597v3#S4.T2">원문 표</a>.</figcaption>
</figure>

BLIP-2 최고 모델은 VQAv2에서 Flamingo80B보다 8.7 percentage points 높지만, OK-VQA에서는 4.7 points 낮다. LLM, encoder, 학습 데이터·방식도 다른 비교이므로 Q-Former 압축 하나 때문이라 단정할 수 없다. 학습 대상 파라미터가 줄어도 전체 12.1B 파라미터를 추론해야 한다. Table 1과 서로 다른 집계 조건의 수치도 구분해 읽어야 한다.

<figure class="fig">
<div class="visual">
<a href="https://proceedings.mlr.press/v202/li23q/li23q.pdf#page=7" class="zoom" target="_blank" rel="noopener"></a>
</div>
<figcaption><strong>원문 Figure · Li et al. Fig. 5 (PDF p. 7, 그래프 부분)</strong> — 가로축은 두 번째 단계 학습 iteration, 세로축은 zero-shot VQAv2 accuracy. 빨강은 첫 단계 representation learning 포함, 파랑은 제외. 왼쪽 OPT 6.7B는 파랑이 학습 중 하락하고 오른쪽 FlanT5-XL도 일관되게 낮다. 저자 실험이며 정확한 값은 원문 그래프 참고. <a href="https://proceedings.mlr.press/v202/li23q/li23q.pdf#page=7">원문에서 확대</a>. CC BY 4.0, 크기 조정.</figcaption>
</figure>

Fig. 5는 첫 번째 representation learning 단계 생략 시 zero-shot VQA가 낮아지는 실험이다. 요약 토큰을 만드는 것만으로는 부족하고 어떤 특징을 전달할지 학습해야 함을 뒷받침한다. [Fig. 5 원문](https://arxiv.org/html/2301.12597v3#S4.F5). Fig. 4의 qualitative examples는 사진을 조건으로 한 질문 응답, 시각적 상식 및 이야기 생성 사례이다. [Fig. 4 원문](https://arxiv.org/html/2301.12597v3#S3.F4). 원문 사례를 보며 모델 답변이 이미지에서 직접 보이는 사실인지, 외부 지식을 추론한 것인지 구별해 읽자. 정확한 거리나 물체의 지지력을 계산한 결과는 아니다.

상세 \| Q-Former의 mask와 Flamingo의 차이

ITC는 query와 text가 서로 직접 보지 못하게 하여 이미지-텍스트 짝의 유사도를 비교한다. ITM은 양방향 상호작용으로 짝의 정합성을 판별한다. ITG에서는 query가 이미지에서 정보를 읽고 text가 이전 text와 query 정보를 읽도록 causal mask를 구성한다. 세 가지 목적은 동일한 Q-Former를 다른 방식으로 학습한다. 학습이 완료되어 decoder-only LLM에 visual prompt를 삽입한 뒤의 LLM self-attention은 이 upstream cross-attention과 별개다.

비교 참고: Flamingo (NeurIPS 2022, [arXiv:2204.14198 Fig. 3](https://arxiv.org/html/2204.14198v2#S2.F3))는 Perceiver Resampler로 visual features를 64개 latent로 요약하고, frozen LM 층 사이에 학습된 gated cross-attention을 추가한다. 언어 hidden state가 Q, 별도로 남아 있는 시각 latent가 K/V가 된다. Visual prompt를 그대로 decoder 시퀀스에 붙이는 방식과 달리 별도의 attention 경로를 사용한다. [원문 §2](https://arxiv.org/html/2204.14198v2#S2). BLIP-2의 upstream Q-Former와 Flamingo의 decoder 쪽 cross-attention을 혼동하지 말자.

</div>

<div id="c5" class="section chapter">

<div class="kicker">

LESSON 003 · CHAPTER 05

</div>

## 05. Qwen2-VL: 공간 위치를 유지하며 토큰 수 조절

<div class="rl-source-mini">

**원전 · Qwen2-VL**  
<a href="https://arxiv.org/pdf/2409.12191v2#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

**연결해서 읽기**<a href="KV-Cache.html#qwen" class="shelf-inline">KV 캐시 특집 ↗</a>

**논문 3.** Wang et al., *Qwen2-VL: Enhancing Vision-Language Model’s Perception of the World at Any Resolution*, arXiv:2409.12191v2 (2024-10-03), 공개 arXiv 기술 보고서 버전 기준. [원문](https://arxiv.org/html/2409.12191v2) · [코드 및 체크포인트](https://github.com/QwenLM/Qwen2-VL)

이 모델은 한 장의 사진을 항상 같은 개수의 토큰으로 요약하지 않는다. 이미지 비율과 해상도에 따라 ViT 출력 행 수가 달라지도록 학습했고, 인접한 2×2개 feature를 MLP로 하나로 합친다.

<figure class="fig">
<div class="visual">

</div>
<figcaption>Qwen2-VL §2.1 재구성(작은 그리드로 비례만 표현). 2×2 이웃을 1개로 변환; 원문 <a href="https://arxiv.org/html/2409.12191v2#S2">§2.1</a>.</figcaption>
</figure>

224×224 이미지, patch size 14라는 원문 예시를 사용하면 16×16=256개 패치에 대해 2×2 병합을 적용해 8×8=64개 visual feature가 된다. 앞뒤 특수 token을 포함하면 원문은 LLM으로 66개 위치가 전달된다고 설명한다. 336×336은 같은 계산에서 24×24→12×12=144개 visual feature + 두 개의 boundary token =146 위치이다. 실제 전처리는 입력 비율, 최소·최대 픽셀과 배수 조건을 따른다. 이 계산은 정적 이미지 한 장이며 영상의 시간 단위 patch나 여러 이미지 입력은 다르다.

LLaVA의 per-patch projection은 N을 바꾸지 않고 D를 바꾼다. BLIP-2는 지정된 query 개수로 N을 제한한다. Qwen2-VL은 2×2 공간 이웃의 feature를 묶어 N을 약 1/4로 낮추고, 해상도 자체의 변화에 따라 최종 N이 달라진다. 이때 합쳐진 feature가 4개 원래 patch의 정보를 자유롭게 복원할 수 있다는 뜻은 아니다.

**M-RoPE는 왜 필요한가?** 이미지에 붙은 시각 토큰을 1차원 순서로만 구별하는 대신, 시간(t), 높이(h), 폭(w)을 표현하는 rotary position embedding의 성분을 구성한다. 그림의 행·열과 영상 시간에 대응하는 position ID를 attention에 반영한다. 이미지에서는 시간 ID가 동일하고, 행과 열의 ID는 각 위치에 따라 다르다. 텍스트는 세 성분의 ID를 동일하게 설정한다. [원문 Fig. 3](https://arxiv.org/html/2409.12191v2#S2.F3)에서 text/image/video별 ID를 비교해 보자.

<figure class="fig">
<div class="visual">

</div>
<figcaption>원문 Fig. 3의 위치 ID 원리를 설명하기 위한 독자 도식. 원문의 구체적 시작 offset은 생략. <a href="https://arxiv.org/html/2409.12191v2#S2.F3">원문 Figure</a>.</figcaption>
</figure>

M-RoPE는 이미지 격자 내 위치 및 영상 순서를 알려주는 표현이다. 카메라 내부 파라미터, 깊이, LiDAR 외부 정합, 실제 물체 위치·속도를 보장하지 않는다. 3D 좌표 산출에는 관측 정보와 적절한 학습·추정·검증이 필요하다.

### 원문 실험으로 파악하기: 많이 넣을수록 좋은가?

원문 Table 7의 Qwen2-VL-7B 동일 모델에서 fixed image tokens와 dynamic을 비교했다. 고정 방식도 원본 비율을 유지하면서 토큰 수를 맞췄으며, dynamic은 min_pixels 100×28×28, max_pixels 16384×28×28로 제한했다.

<div class="table-wrap">

| 전략 | 평균 image tokens | InfoVQA val | RealWorldQA | OCRBench |  MMMU |
|------|------------------:|------------:|------------:|---------:|------:|
| 고정 |                64 |       28.85 |       56.47 |      572 | 53.33 |
| 고정 |               576 |       65.72 |       65.88 |      828 | 52.78 |
| 고정 |              1600 |       74.99 |       69.54 |      824 | 52.89 |
| 고정 |              3136 |       77.27 |       70.59 |      786 | 53.44 |
| 유동 |              1924 |       75.89 |       70.07 |      866 | 53.44 |

</div>

<figure class="fig">
<div class="visual">

</div>
<figcaption>원문 Table 7 숫자를 별도 척도로 재구성. 왼쪽 label은 평균 토큰 수, 파랑은 dynamic. <a href="https://arxiv.org/html/2409.12191v2#S3.T7">원문 표</a>.</figcaption>
</figure>

InfoVQA는 표·인포그래픽을 읽는 질문의 성능, OCRBench는 여러 문자 인식 및 이해 평가를 합산한 점수다. 두 척도를 같은 그래프에 섞지 않았다. Dynamic은 평균 1924개로 3136개 고정 대비 약 38.6% 적은 토큰을 쓰면서 InfoVQA가 1.38점 낮고, OCRBench는 80점 높았다. 하지만 1600개 고정과 비교하면 평균 토큰 수가 더 많다. Dynamic이 언제나 더 적은 연산이나 더 높은 정확도를 보장하는 것은 아니다. 원문 Fig. 4는 작은 이미지를 다양한 최소 해상도로 키워 평가한 결과로 과도한 확대 시 OCRBench가 하락하고 MMMU 변화는 비교적 작다. [Fig. 4](https://arxiv.org/html/2409.12191v2#S3.F4) · [Table 7](https://arxiv.org/html/2409.12191v2#S3.T7).

M-RoPE 단독 비교는 별도 실험이다. Table 8은 Qwen2-1.5B와 ViT-L backbone에서 1D-RoPE→M-RoPE를 사용했을 때 NextQA 43.9→46.0, STAR 55.5→57.9, RealWorldQA 54.5→53.7을 보고한다. 특히 영상 평가에 도움이 되었지만 모든 태스크가 좋아진 것은 아니다. [Table 8](https://arxiv.org/html/2409.12191v2#S3.T8).

실제 qualitative examples로 [Fig. 2](https://arxiv.org/html/2409.12191v2#S1.F2)의 서로 다른 이미지 크기와 구조, [Fig. 7](https://arxiv.org/html/2409.12191v2#A1.F7)의 box 출력 사례를 살펴보면 연결 구조 다음에 모델이 좌표를 언어 또는 구조화된 형태로 예측하는 능력이 왜 필요한지도 이해할 수 있다. 이 원문의 재사용 권리는 확인되지 않아 그림을 직접 삽입하지 않고 링크와 자체 도식으로 설명했다.

</div>

<div id="c6" class="section chapter">

<div class="kicker">

LESSON 003 · CHAPTER 06

</div>

## 06. 정리: 세 모델의 차이는 어느 부분에 있는가?

<div class="table-wrap">

| 비교         | LLaVA-1.5                   | BLIP-2                        | Qwen2-VL                              |
|--------------|-----------------------------|-------------------------------|---------------------------------------|
| 핵심 모듈    | 패치별 MLP                  | Q-Former + FC                 | 인접 2×2 merge + MLP                  |
| 토큰 수 변화 | 576→576 (336px)             | 257→32 (원문 예)              | 256→64 (224px, 경계 토큰 제외)        |
| LLM과 연결   | 연속 visual embeddings 삽입 | soft visual prompt            | 연속 visual embeddings 삽입           |
| 강점         | 세밀한 grid 특징 유지 가능  | 고정된 요약 수, 효율적 전이   | 크기·비율 적응과 격자 위치 표현       |
| 주의         | 긴 visual sequence          | query 병목에서 정보 소실 가능 | 해상도·병합·위치 표현이 정밀도 보장 X |

</div>

<figure class="fig">
<div class="visual">

</div>
<figcaption>세 구조의 개념 비교. 토큰 수에 대한 산식은 각 방법의 교육적 요약이며 실제 해상도·경계 토큰 조건을 본문에서 확인.</figcaption>
</figure>

수치는 서로 다른 원문 조건으로 모델 간 직접적인 효율/정확도 순위가 아니다. 설계를 비교할 때는 같은 이미지 해상도, 출력 과제, LLM, 학습 데이터, token budget, 하드웨어를 고정하거나 명시해야 한다.

**Cross-attention이 있으면 무조건 VLM인가?** 아니다. Cross-attention은 두 시퀀스를 연결하는 일반 연산이다. 텍스트끼리도, 서로 다른 카메라 feature 사이에도, robot state를 query로 하는 vision feature 사이에도 쓸 수 있다. 의미를 연결하는 학습 목표와 출력 목적이 다르다.

**토큰이 줄면 정확도는 반드시 낮아질까?** 그렇지 않다. 불필요한 특징을 제거하면 오히려 일반화가 개선될 수 있다. 그러나 학습에서 드문 작은 단서 또는 국소 경계가 소실될 수 있다. 결과적으로 전체 평균 점수보다는 실제 태스크가 요구하는 단서를 보존하는지가 중요하다.

### 짧은 연결 \| 다음에 배울 RT-1의 TokenLearner

RT-1은 후속 VLA 수업에서 깊게 살펴볼 것이다. [RT-1 Fig. 3](https://arxiv.org/abs/2212.06817)은 이미지 feature에 language conditioning(FiLM)을 적용하고 TokenLearner로 위치 feature 81개를 8개로 줄인다. 6 frames이면 48개의 visual tokens이다. FiLM은 특징에 대한 조건부 affine 조절이고, TokenLearner가 수를 줄이는 별도 모듈이다. 이 구조도 “어떤 시각 단서를 행동으로 전달할 것인가”라는 오늘의 질문과 연결된다. RT-2의 언어·행동 출력 토큰, RT-X의 데이터 전이는 이후 실제 Figure와 실험 중심으로 이어간다.

</div>

<div id="c7" class="section chapter">

<div class="kicker">

LESSON 003 · CHAPTER 07

</div>

## 07. 가상 로봇 작업 장면의 판단과 연구 실습: 보존해야 하는 정보를 먼저 정의

<figure class="fig">
<div class="visual">

</div>
<figcaption>합성 연구용 구조 제안. VLM의 판단을 곧바로 제어 명령으로 사용하지 않는다.</figcaption>
</figure>

합성 예시에서 카메라가 들어오는 장면을 보고 배치 후보 A/B 중 어느 쪽에 추가 검증이 필요한지 물을 수 있다. 먼저 VLM은 물체, 지지 구조, 인접 물체, 시야 가림 등의 단서를 표시한다. 하지만 RGB에서 글로 “왼쪽 틈이 더 큼”이라고 답했다고 해서 3D에서 안전한 삽입 경로나 안정성을 확인한 것은 아니다. 같은 2D 형태라도 거리가 다를 수 있고, 내부 지지가 가려져 있거나 좌우 물체의 높이·폭이 다를 수 있다.

연구용 시스템은 VLM을 **후보의 의미적 선택·공간적 관심 구역 제안**에 쓰고, calibrated point cloud나 depth/pose, 상태 추정과 검증 모듈에서 실제 거리·충돌·지지 상태를 확인하는 방안이 적절하다. 일반화와 데이터가 충분하면 learned scoring을 실험할 수 있지만 안전 인터록과 실행 권한은 모델과 분리한다. 이미 물체의 위치와 형상이 정확하게 알려져 있고 기하 규칙으로 충분하다면 VLM이 필요하지 않을 수도 있다.

**작은 오프라인 검증 실험(제안, 미실행)**

- 합성 장면: 동일한 2~3개 물체에서 표시 표식 크기, 가림, 틈 너비를 독립적으로 조절한다. 공개·합성 자료만 사용한다. 좌우 물체 순서, 색상, 카메라 위치를 변경하고 테스트 조합을 훈련/튜닝에서 홀드아웃한다.
- 비교 A: 전체 이미지 원본, B: 저해상도 resize, C: 같은 token budget의 관심 영역 crop. 한 모델 안에서만 먼저 비교한다. Connector의 구조 효과를 보려면 별도의 통제 학습이 필요하므로 서로 다른 모델 점수를 바로 연결 모듈 탓으로 해석하지 않는다.
- 질문을 고정한다: 어느 구역에 표식이 있는가, 두 후보 중 관측 근거상 어느 쪽이 더 넓어 보이는가, 가려진 영역 때문에 판단을 보류해야 하는가. 실제 물리 안정성은 독립된 geometry/physics 평가로 별도 기록.
- 결과는 선택 정확도·작은 표식 recall·거짓 안전 판정·판단 보류율을 함께 집계한다. Token 수뿐 아니라 전처리, vision encoder, LLM prefill, decode의 시간을 분리한다. 평균 정확도만 그리지 말고 틈 너비와 표식 크기를 축으로 실패 영역을 그린다.

<figure class="fig">
<div class="visual">
<section class="interactive">
<h3 id="토큰-수-계산-실습-합성">토큰 수 계산 실습 (합성)</h3>
<p>정사각형 이미지를 가정하고 입력 해상도를 바꿔 보자. 패치 14, 병합 2×2, 경계 토큰 제외(28의 배수).</p>
한 변 픽셀: <strong>336</strong>
<div class="grid3">
<div class="numcard">
ViT 패치 <strong>576</strong>
</div>
<div class="numcard">
2×2 병합 <strong>144</strong>
</div>
<div class="numcard">
고정 query <strong>32</strong>
</div>
</div>
<p>개념 비교만을 위한 계산. LLaVA-1.5의 기본 입력은 336px 고정이고 BLIP-2/Qwen2-VL는 서로 다른 인코더·전처리 구조를 가진다.</p>
</section>
</div>
<figcaption>입력에 따른 token count를 직접 바꾸는 계산 실습. 모델 추론 또는 비교 벤치마크가 아니다.</figcaption>
</figure>

상세 \| 시각 토큰과 GPU 메모리의 관계 (4강 예고)

동일한 decoder-only full attention LLM에서 batch=1, 32 layers, 32 KV heads, head dimension=128, FP16의 경우 시퀀스 위치 하나의 K/V 저장량은 32 × 2(K,V) × 32 × 128 × 2bytes = 524,288 bytes = 0.5 MiB다. 따라서 576 visual positions는 288 MiB, 같은 decoder에 요약한 32개를 가상으로 입력하면 16 MiB다. 이 값은 원시 decoder K/V만 계산한 교육용 비교이며 실제 BLIP-2의 cache 측정값, 전체 VRAM 또는 latency가 아니다. GQA는 KV head 수를 사용하고, 양자화·cache paging·precision·batch·attention 종류에 따라 실제 메모리는 달라진다. 4강에서 입력 문장 append / 생성 토큰 / 이미지 교체의 차이를 각 transformer layer의 Q/K/V 흐름과 함께 다룬다.

</div>

<div id="c8" class="section chapter">

<div class="kicker">

LESSON 003 · CHAPTER 08

</div>

## 08. 이해 확인과 다음 강의

Q1. 576×1024 → 576×4096에서는 토큰 수가 줄었나?

아니다. 576개 그대로이고 feature dimension만 바뀌었다. 단지 embedding 차원을 맞춘다고 의미 정렬이 완료되는 것도 아니므로 connector를 학습해야 한다.

Q2. 32개의 Q-Former query는 현재 사용자 질문인가?

아니다. 학습 가능한 query parameter에 입력 이미지의 정보가 반영된 것이다. 생성 중 decoder 각 층의 Q와도 별개다.

Q3. Qwen2-VL의 2×2 병합과 M-RoPE를 쓰면 실제 위치를 mm 단위로 알 수 있을까?

아니다. 2×2 병합은 feature 수를 줄이고 M-RoPE는 위치 관계를 표현하지만 카메라의 실제 투영·깊이·좌표 정합을 보증하지 않는다.

Q4. 시각 토큰을 576개에서 144개로 줄이면 VLM 전체 응답 속도가 4배 빨라질까?

반드시 그렇지 않다. 같은 decoder의 visual K/V 부분은 선형으로 줄어들 수 있지만 vision encoder, 텍스트 위치, prefill, autoregressive decode, 메모리 접근 등도 영향을 준다. 별도로 측정해야 한다.

**결론.** VLM은 이미지에서 한 번에 답을 읽는 모델이라기보다, 시각 특징을 다른 표현 체계로 연결하거나 요약한 뒤 언어 모델이 그 정보를 참고하도록 학습된 모델이다. 연결 방식이 다르면 정보의 접근 방식과 연산 비용도 다르다. 결국 무엇을 보존할 것인가가 연구에서 중요한 질문이다.

**4강 예고:** 입력은 한 번에 들어가는데 출력은 어떻게 하나씩 만들어지는가? 이미 생성한 토큰의 K/V를 각 층에서 어떻게 재사용하는지, 같은 이미지를 두고 질문을 추가할 때와 새로운 이미지로 교체할 때 어떤 연산이 달라지는지 살펴본다. 이후 공간 grounding·instruction tuning을 거쳐 RT-1→RT-2→RT-X와 연속 행동 생성으로 확장한다.

### 출처 및 읽기 순서

1.  [LLaVA-1.5 논문, Figure 1/2 및 Table 1/2](https://arxiv.org/html/2310.03744v2). CVPR 2024. arXiv v2 CC BY 4.0. 원문 저자 도식 일부 및 표 재구성.
2.  [BLIP-2 논문, Figure 2/3/4/5 및 Table 2](https://arxiv.org/html/2301.12597v3). ICML 2023. arXiv v3 CC BY 4.0. 원문 저자 도식 일부 및 표 재구성.
3.  [Qwen2-VL 논문, Figure 2/3/4 및 Table 7/8](https://arxiv.org/html/2409.12191v2). 2024 technical report. arXiv non-exclusive license, 원문 그림 링크·자체 도식과 표/수치 재구성.
4.  [Flamingo 원문 §2 / Fig. 3](https://arxiv.org/html/2204.14198v2), NeurIPS 2022. 보충 비교.
5.  [RT-1 원문](https://arxiv.org/abs/2212.06817), RSS 2023. 다음 VLA 강의 연결.
6.  [Hugging Face KV cache explanation](https://huggingface.co/docs/transformers/main/en/cache_explanation). 캐시 수식의 배경. 2026-12-31 확인.
7.  [1~2강 Git 목차](../index.html#vision).

숫자와 이미지 출처는 각 본문과 캡션에 표시했다. 합성 장면·숫자 예시·실험 설계는 설명을 위한 것이며, 실제 모델 추론 또는 실제 현장에서 실행한 시험 결과가 아니다. 원문 그림은 CC BY 4.0 조건에 따라 출처를 명시하고 화면 크기에 맞게 리사이즈하였다. 모델 체크포인트 이용 조건은 논문 그림 라이선스와 별도로 확인해야 한다.

</div>

2026.12.31 · 목요 VLM/VLA 학습 세미나 · 원문과 설명용 도식 구분

</div>

**다음에 연결해서 읽을 자료**<a href="VLM-02.html" class="shelf-inline">VLM 02 · 이미지 인코더와 공간 정보 ↗</a><a href="QKV.html" class="shelf-inline">QKV 입문 ↗</a><a href="KV-Cache.html" class="shelf-inline">KV 캐시 특집 ↗</a><a href="Vision-to-Action-8h.html" class="shelf-inline">시각에서 행동까지 · 8시간 워크북 ↗</a>

<div class="shelf-copyright">

공개 연구 기반 교육자료. 논문의 원문 도판(허가된 CC BY 4.0)은 본문에 출처·변경 사항을 표시했으며 [라이선스 원문](https://creativecommons.org/licenses/by/4.0/)을 따른다. 원문과 자체 재구성 도식 및 가상 예제는 구별된다. 해당 자료는 실제 산업 프로젝트의 구현·실험 결과가 아니다.  
[연구 서재 홈](../index.html)

</div>
