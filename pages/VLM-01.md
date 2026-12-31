# VLM 01 · 이미지에서 토큰으로

[HTML 교재](VLM-01.html) · [연구 서재](../index.html)

<div id="rl-overview">

<div class="rl-kicker">

RESEARCH NOTES · 비전·언어 · ALPAMAYO-STYLE

</div>

# VLM 01 · 이미지에서 토큰으로

2026-12-22 · 그림 중심 읽기 / 수식과 의사코드 / 상세 모드

<div class="rl-question">

핵심 질문 · 픽셀의 색 정보는 어떻게 언어 의미와 연결되는 벡터가 되는가?

</div>

## 01 · 원전부터 확인하기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**An Image is Worth 16×16 Words: Transformers for Image Recognition at Scale**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2010.11929v2#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a>

</div>

</div>

<div class="rl-paper-card rl-hascover">

<a href="https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=1" class="rl-cover-link" target="_blank" rel="noopener"></a>

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Learning Transferable Visual Models From Natural Language Supervision**

원문 PDF 첫 페이지 · CC BY 4.0 · 크기/압축 조정

<a href="https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">라이선스</a>

</div>

</div>

<div class="rl-paper-card rl-hascover">

<a href="https://arxiv.org/pdf/2304.08485v2#page=1" class="rl-cover-link" target="_blank" rel="noopener"></a>

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Visual Instruction Tuning**

원문 PDF 첫 페이지 · CC BY 4.0 · 크기/압축 조정

<a href="https://arxiv.org/pdf/2304.08485v2#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">라이선스</a>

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

Radford et al., ICML 2021, PMLR 139, 게재본 CC BY 4.0 · 도판 발췌/크기 조정 · 원문 보기 ↗ · CC BY 4.0

원문과 비교하며 각 모듈의 연결 순서를 읽는다. 공식 그림·출처·실험의 상세 해설은 아래 본문을 참조.

</div>

</div>

<div class="rl-flow" aria-label="설명용 데이터 흐름">

<div>

**이미지**<span class="small">H×W×3</span>

</div>

<div>

**패치/ViT**<span class="small">N×D_v</span>

</div>

<div>

**CLIP 정렬**<span class="small">정규화 특징</span>

</div>

<div>

**Projector**<span class="small">LLM 폭 D_l</span>

</div>

</div>

설명용 구조도. 실제 논문 파라미터·입력 조건·학습 방법은 각 원문과 본문을 참고한다.

## 03 · 기술 심화 \| 수식과 텐서 흐름

<div class="rl-equation" role="math">

z_I = f_I(I)/‖f_I(I)‖, z_T = f_T(T)/‖f_T(T)‖; sim(I,T)=z_Iᵀz_T

</div>

I,T  
이미지와 텍스트. CLIP은 대응하는 이미지-문장 쌍으로 비교 학습.

f_I, f_T  
서로 다른 이미지/텍스트 인코더. 출력 전역 특징을 같은 차원에서 비교.

sim  
정규화 후 cosine 유사도와 동일.

τ  
학습 때 logit scale/temperature를 이용해 일치 쌍의 점수를 상대적으로 높인다.

계산 예시 · 의사코드 자세히

간단한 두 벡터 z_I=\[1,0\], z_TA=\[0.8,0.6\], z_TB=\[0,1\]이면 유사도는 0.8, 0.0. CLIP 유사도와 LLM의 토큰 확률은 서로 다른 출력이다.

    img_features = normalize(image_encoder(images))
    text_features = normalize(text_encoder(captions))
    logits = scale * img_features @ text_features.T  # [B,B]
    loss = (cross_entropy(logits, paired_ids) +
            cross_entropy(logits.T, paired_ids)) / 2

입출력 및 계산 흐름을 설명하기 위한 의사코드이며 모델 전체의 실제 구현 또는 검증 결과가 아니다.

<div class="rl-caution">

**헷갈리기 쉬운 핵심**  
CLIP의 전역 벡터와 LLaVA가 참조하는 ViT patch feature \[N,D\]는 다르다. LLM 입력은 이미지 ID가 아닌 연속 projector 출력이다.

</div>

관련 개념: [QKV 입문](QKV.html) · [VLM 02 · 이미지 인코더와 공간 정보](VLM-02.html) · [VLM 03 · 시각·언어 연결과 토큰 압축](VLM-03.html)

[본문으로 이어서 읽기 ↓](#basics)

</div>

<div class="rl-reading-divider">

DETAILED PAPER WALKTHROUGH · 원문 그림, 방법, 실험과 해석

</div>

<div class="shelf-bar">

[← 연구 서재](../index.html)비전·언어 · 2026-12-22

<div>

[기술 실습 ↓](#shelf-tech-lab) · [연관 교재 ↓](#shelf-related-end)

</div>

</div>

<div role="main">

<div id="intro" class="section">

<div class="wrap hero">

<div class="kicker">

<span class="num">VLM·VLA 01</span><span class="time">20분 / 상세 45분</span> 2026.12.22

</div>

# *VLM 입문* 이미지에서 토큰으로

**2026.12.23 그림 중심 개정판.** ViT, CLIP, LLaVA 세 원전의 실제 도판과 실험 수치를 읽는 순서대로 연결했습니다. 저장소 사본은 확인된 재사용 가능 도판만 내장하며 나머지는 원문 링크와 기존 설명용 도식 및 실측 수치 재시각화를 제공합니다.

<div class="lead">

**VLM·VLA 학습 세미나 · 1회 · 2026.12.22**

VLM이 사진을 본다는 것은 무슨 뜻일까? 카메라의 RGB 배열을 언어 모델이 그대로 이해하는 것이 아니라, **시각 인코더가 이미지의 지역과 관계를 벡터로 표현하고 연결 모듈이 언어 모델에 전달하도록 바꾼다**는 것이 이번 수업의 핵심이다.

지난 Q·K·V / KV 캐시 학습의 연장선이다. 이번에는 입력을 ‘문장’에서 ‘이미지+문장’으로 확장한다. 이후 VLM의 여러 연결 방식과 공간 인지, VLA 행동 표현·학습으로 나아가자.

**학습 목표:** 이미지가 어떤 크기의 텐서로 바뀌는지 손으로 추적하고, ViT → CLIP → LLaVA가 각각 해결하는 문제를 구별한다. 마지막으로 텍스트를 내는 VLM과 행동을 내는 VLA를 구분한다. 읽는 시간: 핵심 20분, 상세 45분.

</div>

<div class="toc">

[0 출발점](#basics)[1 ViT](#vit)[2 CLIP](#clip)[3 LLaVA](#llava)[4 행동 연결](#action)[5 로드맵](#roadmap)[논문 출처](#sources)

</div>

상단 상세 내용 스위치로 수식·알고리즘·확인문제를 함께 표시한다. 논문 원문 링크 외에 외부 서비스와 폰트 의존성 없음.

</div>

</div>

<div id="basics" class="section chapter">

<div class="wrap">

<div class="kicker">

<span class="num">0장</span> 출발점

</div>

## 출발점: 언어와 이미지

<div class="q-core">

<span class="small">핵심 질문</span>언어 모델은 이미지를 왜 그대로 읽지 못할까?

</div>

<figure class="fig">
<div class="grid2">
<div>
<div class="flow">
<div class="fbox s2">
<span class="small">텍스트</span><strong>토큰 ID</strong><span>문자열</span>
</div>
<div class="arrow" aria-hidden="true">
→
</div>
<div class="fbox s2">
<span class="small">임베딩</span><strong>벡터 시퀀스</strong><span>[T,Dₗ]</span>
</div>
</div>
</div>
<div>
<div class="flow">
<div class="fbox s1">
<span class="small">이미지</span><strong>시각 인코더</strong><span>RGB → [N,Dᵥ]</span>
</div>
<div class="arrow" aria-hidden="true">
→
</div>
<div class="fbox s0">
<span class="small">연결 모듈</span><strong>벡터 시퀀스</strong><span>[N,Dₗ]</span>
</div>
</div>
</div>
</div>
<figcaption><strong>설명용 재구성.</strong> 서로 다른 형식의 입력을 모델이 사용할 벡터 시퀀스로 바꾼다.</figcaption>
</figure>

<div class="card">

### LLM이 읽는 것은 글자가 아닌 수치 벡터

문장 “빨간 상자가 있다”를 입력하면 tokenizer가 문자열을 어휘의 조각으로 나누고 조각마다 정수 ID를 부여한다. 임베딩 표에서 길이 D의 학습된 벡터를 찾아 Transformer에 넣는다.

- 토큰 ID: 어휘 목록의 주소. ‘빨간’의 ID가 812라도 812 자체는 의미의 좌표가 아니다.
- 토큰 임베딩: 그 주소에 대응하는 여러 실수. Q·K·V 계산의 출발 재료다.
- 문맥화된 벡터: 여러 Transformer 층을 지나 다른 토큰의 정보가 반영된 표현이다.
- LM head: 마지막 위치의 벡터를 어휘별 점수(logits)로 바꾼다. 다음 토큰 선택에 쓰인다.

이미지 데이터는 다르다. 224×224 RGB 사진은 위치별 빨강·초록·파랑의 밝기를 가진 224×224×3 숫자 배열이다. LLM의 어휘표에 대응하는 ID도, 이미 D차원으로 임베딩된 문장 시퀀스도 아니다.

<div class="seminar-table">

| 입력   | 원래 데이터         | Transformer에서 쓰는 표현             |
|--------|---------------------|---------------------------------------|
| 텍스트 | 문자열 → 토큰 ID    | 임베딩된 토큰 벡터 시퀀스             |
| 이미지 | 높이×너비×색상 채널 | 시각 토큰(패치 등의 지역 특징) 시퀀스 |

</div>

이미지를 픽셀별 벡터로 토큰화할 수도 있지만 224×224이면 50,176개 위치다. 모든 위치를 비교하는 attention의 계산량이 크다. ViT는 여러 픽셀을 묶어 시각 토큰을 만든다. 이것이 유일한 방식은 아니다.

</div>

<div class="method">

### 수식·학습 절차·확인

\[N,D\]는 N개의 행, 각 행에 D개 값이 있다는 뜻이다. N은 시퀀스 길이, D는 한 토큰의 표현 차원이다. 196개 토큰과 768차원의 표현을 혼동하면 안 된다. RGB의 3채널도 표현 차원 D와 다르다. CNN에서 얻은 특징맵을 펼쳐 언어 모델에 연결하는 것도 가능하다.

</div>

</div>

</div>

<div id="vit" class="section chapter">

<div class="wrap">

<div class="kicker">

<span class="num">1장</span> ViT

</div>

## Vision Transformer (ViT)

**연결해서 읽기**<a href="VLM-02.html" class="shelf-inline">VLM 02 · 이미지 인코더와 공간 정보 ↗</a>

<div class="q-core">

<span class="small">핵심 질문</span>사진이 시각 토큰 196개로 바뀌는 과정은?

</div>

원문 구조부터 읽기

<figure class="paperfig">
<div class="paperfig-title">
<span class="paperfig-label">Fig. 1</span>
<h3 id="vit가-사진을-transformer-입력으로-바꾸는-전체-구조">ViT가 사진을 Transformer 입력으로 바꾸는 전체 구조</h3>
</div>
<div class="paperfig-link">
<a href="https://arxiv.org/html/2010.11929v2#S3.F1">원문 Fig. 1 직접 열기 ↗</a><span class="small">저장소 사본에서는 재배포 권리가 확인되지 않은 원문 도판은 링크로 연결합니다. 아래 읽는 법과 자체 재구성 도식을 함께 확인하세요.</span>
</div>
<div class="paperfig-guide">
<strong>① 그림을 읽는 순서</strong>
<p>왼쪽 아래 사진의 정사각 패치들을 펼친 뒤 분홍색 Linear Projection으로 각각 특징 벡터를 만든다. 그 위 0~9라는 예시 위치 번호는 patch에 위치 표현이 더해짐을 나타내며, 별표 위치의 분류 토큰을 함께 넣는다. 오른쪽 확대 도식은 Norm → Multi-Head Attention → 잔차 덧셈 → Norm → MLP → 잔차 덧셈을 반복하는 encoder block이다. 마지막 분류 토큰은 MLP Head로 전달된다.</p>
<strong>② 해석과 한계</strong>
<p>이미지는 지역별 벡터의 시퀀스로 처리된다. 기존 교육용 14×14 그리드와 같은 원리지만 Fig. 1의 패치 개수는 개념 설명용이다. 그림은 ImageNet 분류의 head를 보여주며 VLM의 언어 답변 head가 아니다.</p>
</div>
<figcaption>Dosovitskiy et al., ICLR 2021, arXiv v2 · 개인 학습용 원문 발췌 · <a href="https://arxiv.org/html/2010.11929v2#S3.F1">원문 보기 ↗</a></figcaption>
</figure>

<div class="grid2">

<figure class="fig">
<div class="imglab">
224 × 224 RGB <span>가로·세로 각각 14칸</span>
</div>
<div class="patchgrid" aria-label="14×14 가상 패치 그리드">
<span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span class="obj"></span><span class="obj"></span><span class="obj"></span><span class="obj"></span><span class="obj"></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span class="obj"></span><span class="obj"></span><span class="obj"></span><span class="obj"></span><span class="obj"></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span class="obj"></span><span class="sel"></span><span class="obj"></span><span class="obj"></span><span class="obj"></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span class="obj"></span><span class="obj"></span><span class="obj"></span><span class="obj"></span><span class="obj"></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span class="obj"></span><span class="obj"></span><span class="obj"></span><span class="obj"></span><span class="obj"></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span><span class="floor"></span>
</div>
<div class="imglab">
한 칸 = 16 × 16 × 3 = 768
</div>
<figcaption><strong>설명용 재구성.</strong> 노란 영역 한 칸은 한 patch. 임의 가상 이미지이다.</figcaption>
</figure>

<figure class="fig">
<div class="flow">
<div class="fbox s0">
<span class="small">①</span><strong>196개 patch</strong><span>[196,768] RGB</span>
</div>
<div class="arrow" aria-hidden="true">
→
</div>
<div class="fbox s1">
<span class="small">②</span><strong>projection</strong><span>[196,768] 특징</span>
</div>
<div class="arrow" aria-hidden="true">
→
</div>
<div class="fbox s2">
<span class="small">③</span><strong>CLS+위치</strong><span>[197,768]</span>
</div>
<div class="arrow" aria-hidden="true">
→
</div>
<div class="fbox s2">
<span class="small">④</span><strong>12층 encoder</strong><span>[197,768] 문맥</span>
</div>
</div>
<figcaption><strong>설명용 재구성.</strong> ViT-B/16 교육 예시. Patch와 CLS는 별도 위치다.</figcaption>
</figure>

</div>

<div class="card">

### 1.1 이미지 조각을 만든다: Patchify

사진을 작은 모자이크 조각으로 분할한다고 생각하자. 여기서는 교육용 ViT-B/16 예시로 224×224 RGB 사진의 patch 크기를 16×16으로 정한다. LLaVA의 실제 입력 해상도로 가정한 것이 아니다.

<div class="seminar-table">

| 단계                     | 배열 크기         | 의미                                         |
|--------------------------|-------------------|----------------------------------------------|
| RGB 입력                 | \[224,224,3\]     | 50,176 픽셀, RGB 수치 150,528개              |
| patch 쪼개기             | \[14,14,16,16,3\] | 가로·세로 각각 224÷16=14칸                   |
| patch 평탄화             | \[196,768\]       | 조각 196개 × (16×16×3)=768값                 |
| 학습된 patch projection  | \[196,768\]       | Wₚ(768→768)로 픽셀 조합을 특징 표현으로 변환 |
| \[CLS\] 추가 + 위치 표현 | \[197,768\]       | 분류용 학습 토큰 하나, 위치 임베딩 더함      |
| ViT encoder 출력         | \[197,768\]       | 다른 patch와의 관계를 반영한 표현            |

</div>

16×16×3=768과 ViT-Base hidden size 768이 우연히 같다. D는 학습 구성에 따라 다르며 픽셀 벡터를 그대로 사용하는 것이 아니다.

</div>

<div class="card">

### 1.2 위치 정보가 필요하다

Patch를 배열하면 어느 조각이 위쪽/아래쪽에 있었는지 모델이 저절로 아는 것은 아니다. 원 논문 ViT는 학습 가능한 위치 임베딩을 각 patch 임베딩에 더한다. 14×14 그리드의 0번은 왼쪽 위, 195번은 오른쪽 아래다. 위치 표현은 공간 구조를 유지하는 단서이지 카메라 외부 좌표계의 미터 위치가 아니다.

\[CLS\]는 분류 정보가 모이도록 설계한 별도 학습 토큰이다. 특정 patch에 대응하지 않는다. ViT는 CLS의 최종 표현을 분류 head로 넘긴다. 반면 생성형 VLM에서는 여러 지역의 patch 특징을 LLM에 넘길 수 있다.

</div>

<div class="card">

### 1.3 Q·K·V로 조각의 문맥을 만든다

왼쪽 patch에는 빨간 물체의 윤곽, 오른쪽 patch에는 다른 물체, 중간 patch에는 바닥 모양이 담겼다고 하자.

1.  모든 patch가 같은 층의 학습된 Wq, Wk, Wv를 거쳐 Q·K·V를 구한다.
2.  왼쪽 patch의 Q를 다른 위치의 K와 내적하면 어느 patch의 정보를 참조할지 점수가 생긴다.
3.  softmax로 가중치를 정한 뒤 V를 섞어서 자기 표현을 갱신한다. 다른 patch도 각각 자신의 Q로 같은 계산을 한다.

이는 직관을 위한 예시이며 특정 head가 실제 ‘물체 윤곽’만 읽도록 보장되는 것은 아니다. ViT encoder는 일반적으로 양방향 self-attention을 쓴다. 전체 이미지가 동시에 들어오므로 197개 위치 서로의 정보를 참조할 수 있다. LLM의 causal mask와 다르다.

</div>

<div class="card">

### 대표 논문과 결과

원문 실험·정성 사례로 해석하기

<figure class="paperfig">
<div class="paperfig-title">
<span class="paperfig-label">Fig. 7</span>
<h3 id="학습이-실제로-만들어내는-필터-위치-표현-참조-거리">학습이 실제로 만들어내는 필터, 위치 표현, 참조 거리</h3>
</div>
<div class="paperfig-link">
<a href="https://arxiv.org/html/2010.11929v2#S4.F7">원문 Fig. 7 직접 열기 ↗</a><span class="small">저장소 사본에서는 재배포 권리가 확인되지 않은 원문 도판은 링크로 연결합니다. 아래 읽는 법과 자체 재구성 도식을 함께 확인하세요.</span>
</div>
<div class="paperfig-guide">
<strong>① 그림을 읽는 순서</strong>
<p>첫 패널은 ViT-L/32의 RGB patch embedding 주성분 필터 28개이다. 두 번째는 7×7 위치 임베딩에서 기준 위치별 다른 위치와의 cosine 유사도를 행·열로 배열한 것으로 색이 밝을수록 유사하다. 세 번째의 x축은 ViT-L/16 layer 깊이, y축은 attention 가중치로 계산한 평균 거리(pixel)이며 색이 다른 점들은 head들이다. 초기 층에서 가까운 곳과 먼 곳을 보는 head가 공존하고 깊은 층에서는 참조 거리가 커지는 경향을 볼 수 있다.</p>
<strong>② 해석과 한계</strong>
<p>학습이 지역적인 색/경계 표현과 공간 구조를 형성한다는 관찰이다. cosine 유사도는 절대 좌표·거리 오차가 아니며 attention distance도 3D 물리 거리나 정확한 위치 추정을 의미하지 않는다.</p>
</div>
<figcaption>Dosovitskiy et al., ICLR 2021, arXiv v2 · 개인 학습용 원문 발췌 · <a href="https://arxiv.org/html/2010.11929v2#S4.F7">원문 보기 ↗</a></figcaption>
</figure>

<figure class="paperfig">
<div class="paperfig-title">
<span class="paperfig-label">Fig. 6</span>
<h3 id="실제-입력-사진에서-cls-attention을-시각화한-장면">실제 입력 사진에서 CLS attention을 시각화한 장면</h3>
</div>
<div class="paperfig-link">
<a href="https://arxiv.org/html/2010.11929v2#S4.F6">원문 Fig. 6 직접 열기 ↗</a><span class="small">저장소 사본에서는 재배포 권리가 확인되지 않은 원문 도판은 링크로 연결합니다. 아래 읽는 법과 자체 재구성 도식을 함께 확인하세요.</span>
</div>
<div class="paperfig-guide">
<strong>① 그림을 읽는 순서</strong>
<p>왼쪽 열이 실제 입력, 오른쪽 열이 최종 출력 토큰에서 입력 공간으로 이어지는 attention을 시각화한 결과다. 개·비행기·곤충 등에 밝은 반응이 모이는 예를 찾아보자. 부록 D.7의 attention rollout 시각화로 여러 층의 attention을 합성해 나타낸다.</p>
<strong>② 해석과 한계</strong>
<p>모델의 내부 참조가 물체에 집중될 수 있다는 예시지만 밝은 부분이 검출 정답 또는 분할 마스크는 아니다. 특정 물체를 실제로 좌표화하는 기능을 평가한 것도 아니다.</p>
</div>
<figcaption>Dosovitskiy et al., ICLR 2021, arXiv v2 · 개인 학습용 원문 발췌 · <a href="https://arxiv.org/html/2010.11929v2#S4.F6">원문 보기 ↗</a></figcaption>
</figure>

<figure class="paperfig">
<div class="paperfig-title">
<span class="paperfig-label">Fig. 3</span>
<h3 id="사전학습-데이터-크기와-vit-성능의-관계">사전학습 데이터 크기와 ViT 성능의 관계</h3>
</div>
<div class="paperfig-link">
<a href="https://arxiv.org/html/2010.11929v2#S4.F4.fig1">원문 Fig. 3 직접 열기 ↗</a><span class="small">저장소 사본에서는 재배포 권리가 확인되지 않은 원문 도판은 링크로 연결합니다. 아래 읽는 법과 자체 재구성 도식을 함께 확인하세요.</span>
</div>
<div class="paperfig-guide">
<strong>① 그림을 읽는 순서</strong>
<p>x축은 사전학습 데이터 ImageNet → ImageNet-21k → JFT-300M, y축은 ImageNet 전이 top-1 정확도다. 색은 ViT 모델 크기/patch 크기, 회색은 BiT(ResNet). 작은 데이터에서는 큰 ViT의 이점이 없거나 작지만 큰 데이터로 사전학습할 때 큰 모델이 더 좋은 결과를 낸다.</p>
<strong>② 해석과 한계</strong>
<p>ViT가 언제나 CNN보다 좋은 것이 아니라 학습 규모에 영향을 받는다. 분류 정확도의 개선을 작은 산업 물체 인식·현장 데이터 효율·좌표 정확도로 그대로 옮길 수 없다.</p>
</div>
<figcaption>Dosovitskiy et al., ICLR 2021, arXiv v2 · 개인 학습용 원문 발췌 · <a href="https://arxiv.org/html/2010.11929v2#S4.F4.fig1">원문 보기 ↗</a></figcaption>
</figure>

<figure class="paperfig number-chart">
<div class="paperfig-title">
<span class="paperfig-label">결과 재시각화</span>
<h3 id="table-2-imagenet-top-1-정확도">Table 2 · ImageNet top-1 정확도(%)</h3>
</div>
<div class="paper-row">
<span>ViT-H/14 · JFT</span>
<div class="paper-bar">
<em></em>
</div>
<strong>88.55</strong>
</div>
<div class="paper-row">
<span>ViT-L/16 · JFT</span>
<div class="paper-bar">
<em></em>
</div>
<strong>87.76</strong>
</div>
<div class="paper-row">
<span>ViT-L/16 · I21k</span>
<div class="paper-bar">
<em></em>
</div>
<strong>85.3</strong>
</div>
<div class="paper-row">
<span>BiT-L</span>
<div class="paper-bar">
<em></em>
</div>
<strong>87.54</strong>
</div>
<div class="paper-row">
<span>Noisy Student</span>
<div class="paper-bar">
<em></em>
</div>
<strong>88.4</strong>
</div>
<div class="paperfig-guide">
<strong>조건과 의미</strong>
<p>세 번의 fine-tuning 평균, 모델별 데이터/연산 예산이 다름. ViT-L/16 JFT 모델과 I21k 모델의 평균 차이는 2.46%p. 분류 정확도는 공간 위치 정확도가 아니다.</p>
</div>
<figcaption>정확도 % · 원문 Table 2 수치 재시각화 · <a href="https://arxiv.org/html/2010.11929v2#S4.T2">원문 바로가기</a></figcaption>
</figure>

Dosovitskiy et al., An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale, ICLR 2021. Fig. 1은 patch 분할 → linear projection → 위치 임베딩 → Transformer encoder → 분류 head를 제시한다. Table 1에서 ViT-Base는 12층, D=768, 12 heads, 약 86M parameters로 정의된다. 대규모 데이터 사전학습 후 다양한 이미지 분류 벤치마크에 전이할 수 있음을 보였다. 로봇 행동·밀리미터 공간 정확도를 입증한 논문은 아니다.

</div>

<div class="method">

### 수식·학습 절차·확인

ViT-B에서 한 attention head만 계산하자. D=768을 12 heads로 나누면 head 차원 dₕ=64다. 입력 X=\[197,768\]과 투영행렬 Wq,Wk,Wv=\[768,64\]를 사용한다.

- Q=XWq, K=XWk, V=XWv: 각각 \[197,64\].
- QKᵀ / √64: \[197,197\] (query 위치 × key 위치).
- A=softmax(QKᵀ / √64). softmax는 각 query 행에 적용.
- Y=AV: \[197,64\]. 12 heads를 결합하고 출력 projection을 거친다.

실제 encoder block에는 residual, normalization, MLP 등이 포함된다. attention 뒤에도 시퀀스 행 수는 197이다. 각 층에서 표현이 갱신되고 다음 층에서 반복된다.

**해상도와 계산량:** 224×224, P=16이면 patch 196개이나 P=8이면 28×28=784개로 4배다. CLS를 제외한 전역 attention 점수쌍은 196²=38,416에서 784²=614,656으로 16배다. score matrix 항목 수 비교이며 실제 시간·메모리가 정확히 16배가 되는 것은 아니다.

**이해 확인:** 384×384 RGB를 16×16 patch로 나누면? 576개, CLS 포함 577개. 197개 토큰의 QKᵀ 크기는? \[197,197\]. CLS는 특정 patch인가? 아니다.

</div>

</div>

</div>

<div id="clip" class="section chapter">

<div class="wrap">

<div class="kicker">

<span class="num">2장</span> CLIP

</div>

## CLIP

<div class="q-core">

<span class="small">핵심 질문</span>이미지 벡터를 언어의 의미와 어떻게 맞추나?

</div>

원문 구조부터 읽기

<figure class="paperfig">
<div class="paperfig-title">
<span class="paperfig-label">Fig. 1</span>
<h3 id="clip-대조학습에서-zero-shot-분류까지">CLIP 대조학습에서 zero-shot 분류까지</h3>
</div>
<div class="paperfig-images single">

</div>
<div class="paperfig-guide">
<strong>① 그림을 읽는 순서</strong>
<p>왼쪽 학습 단계에서 여러 사진과 각 caption을 별도 encoder에 입력하고 모든 이미지-문장 조합을 비교한다. 파란 대각선 칸은 실제 paired sample이다. 오른쪽 상단은 후보 label을 문장 형태로 바꿔 text encoder로 벡터화하는 단계, 오른쪽 하단은 테스트 이미지를 encode해 그 후보들과 점수를 비교하는 단계다.</p>
<strong>② 해석과 한계</strong>
<p>CLIP의 기본 출력은 어느 후보 문장이 이미지에 더 맞는지에 대한 유사도다. 새로운 label로 zero-shot 평가 가능하지만 문장을 자유 생성하거나 직접 물체 위치를 내는 모델은 아니다.</p>
</div>
<figcaption>Radford et al., ICML 2021, PMLR 139, 게재본 CC BY 4.0 · 도판 발췌/크기 조정 · <a href="https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=2">원문 보기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

<figure class="fig">
<div class="visionbranch">
<div class="cardstack">
<div class="fbox s1">
<span class="small">사진</span><strong>Vision encoder</strong><span>I → vᵢ</span>
</div>
<div class="fbox s2">
<span class="small">문장 후보</span><strong>Text encoder</strong><span>T → tⱼ</span>
</div>
</div>
<div class="fbox s0">
<span class="small">양쪽 벡터 비교</span><strong>유사도 S</strong><span>B×B 대조 행렬</span>
</div>
<div class="fbox ok">
<span class="small">학습 목적</span><strong>대조학습</strong><span>맞는 쌍 점수 ↑</span>
</div>
</div>
<figcaption><strong>설명용 재구성.</strong> 두 encoder가 공통 표현 공간에서 이미지와 문장 쌍을 구별하도록 학습한다.</figcaption>
</figure>

<div class="card">

### 2.1 ViT로 이미지를 표현하는 것과 의미를 정렬하는 것은 다르다

ViT의 특징이 이미지 분류에 유용하다는 것과 이미지의 벡터가 “빨간 상자”라는 자연어의 의미에 맞춰져 있다는 것은 다르다. CLIP은 어떤 이미지와 텍스트가 맞는 쌍인지 구별하는 학습으로 이 간격을 줄였다.

예를 들어 이미지 3장(빨간 상자, 파란 공, 사람)과 문장 3개가 한 batch에 있다. 정답 쌍이 대각선에 놓이도록 이미지 encoder와 텍스트 encoder를 함께 학습한다. 맞는 쌍의 유사도는 높이고 아닌 쌍은 낮춘다.

<div class="seminar-table">

| 교육용 유사도(임의 수치) | 빨간 상자 |  파란 공 |     사람 |
|--------------------------|----------:|---------:|---------:|
| 상자 이미지              |  **0.81** |     0.21 |     0.13 |
| 공 이미지                |      0.14 | **0.85** |     0.20 |
| 사람 이미지              |      0.19 |     0.25 | **0.79** |

</div>

**추론에서는** 새로운 후보 문장을 입력할 수 있다. 사진과 후보 텍스트 “빈 공간”, “물체가 놓인 공간”을 각각 인코딩하고 유사도를 비교한다. 자연어로 후보 개념을 바꿀 수 있다는 점이 중요한 아이디어다.

CLIP이 출력하는 것은 대개 이미지·텍스트 전역 벡터와 유사도이지 자유롭게 생성한 답변 문장이 아니다. region-level 위치 판단, 행동 제어량, 검증된 위험 확률을 자동 제공하지 않는다.

</div>

<div class="card">

### 논문과 결과

원문 실험·정성 사례로 해석하기

<figure class="paperfig">
<div class="paperfig-title">
<span class="paperfig-label">Fig. 4 (arXiv v1)</span>
<h3 id="문장-템플릿을-바꾸면-같은-이미지-인코더의-성능도-달라진다">문장 템플릿을 바꾸면 같은 이미지 인코더의 성능도 달라진다</h3>
</div>
<div class="paperfig-link">
<a href="https://arxiv.org/html/2103.00020v1#S3.F4">원문 Fig. 4 (arXiv v1) 직접 열기 ↗</a><span class="small">저장소 사본에서는 재배포 권리가 확인되지 않은 원문 도판은 링크로 연결합니다. 아래 읽는 법과 자체 재구성 도식을 함께 확인하세요.</span>
</div>
<div class="paperfig-guide">
<strong>① 그림을 읽는 순서</strong>
<p>가로축은 모델 추론 연산량(GFLOPs), 세로축은 36개 데이터셋 평균 점수(%)이다. 파란 곡선은 문맥 없는 클래스명, 초록은 문장 프롬프트 설계와 여러 프롬프트 임베딩 평균을 이용한 방법이다. 거의 같은 연산량에서 후자가 약 5%p 더 높다.</p>
<strong>② 해석과 한계</strong>
<p>좋은 문장 표현의 중요성을 보여준다. 36개 일반 이미지 분류 데이터의 평균이며 산업 객체·설비 상태별 향상을 보장하지 않는다. PMLR 축약 게재본과 Figure 번호가 다르다.</p>
</div>
<figcaption>Radford et al., CLIP arXiv v1 확장판 · 개인 학습용 원문 발췌 · <a href="https://arxiv.org/html/2103.00020v1#S3.F4">원문 보기 ↗</a></figcaption>
</figure>

<figure class="paperfig">
<div class="paperfig-title">
<span class="paperfig-label">Fig. 4 (PMLR) / Fig. 5 (arXiv)</span>
<h3 id="zero-shot이-잘하는-분야와-못하는-분야">zero-shot이 잘하는 분야와 못하는 분야</h3>
</div>
<div class="paperfig-images single">

</div>
<div class="paperfig-guide">
<strong>① 그림을 읽는 순서</strong>
<p>가로축은 zero-shot CLIP 점수에서 지도학습한 ResNet-50 feature linear probe 점수를 뺀 값(%p)이다. 초록은 CLIP이 우세, 파랑은 불리하다. 27개 데이터셋 가운데 16개에서 CLIP이 앞선 반면 EuroSAT(-37.1%p), KITTI Distance(-34.0%p) 등에서는 크게 뒤진다. StanfordCars는 +28.9%p다.</p>
<strong>② 해석과 한계</strong>
<p>새 이름으로 분류할 수 있다고 모든 작업에 강한 것은 아니다. 차량 거리 등 공간·수치 맥락에서 일반 CLIP 분류기만으로 정밀 작업 판단을 대체하지 않는 근거가 된다.</p>
</div>
<figcaption>Radford et al., ICML 2021, PMLR 139, 게재본 CC BY 4.0 · 도판 발췌/크기 조정 · <a href="https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=5">원문 보기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

<figure class="paperfig">
<div class="paperfig-title">
<span class="paperfig-label">Fig. 5 (PMLR) / Fig. 6 (arXiv)</span>
<h3 id="레이블-몇-장으로-학습한-분류기와-zero-shot의-비교">레이블 몇 장으로 학습한 분류기와 zero-shot의 비교</h3>
</div>
<div class="paperfig-images single">

</div>
<div class="paperfig-guide">
<strong>① 그림을 읽는 순서</strong>
<p>가로축은 클래스당 레이블 학습 예제 개수, 세로축은 평균 점수이며 보라색 별은 zero-shot CLIP의 평균이다. 보라색 CLIP feature linear probe 곡선에서 클래스당 4장 학습 결과와 zero-shot 별이 본 실험에서 비슷하다. 비교는 클래스당 적어도 16개 학습 예가 있는 20개 데이터셋이다.</p>
<strong>② 해석과 한계</strong>
<p>zero-shot이 데이터가 부족할 때 좋은 시작점이 될 수 있다는 결과다. 각 작업의 최적 방식은 다르며 few-shot 학습을 하면 반드시 정확도가 오른다는 뜻은 아니다. 이는 언어-이미지 분류 비교이며 배치·행동 결과가 아니다.</p>
</div>
<figcaption>Radford et al., ICML 2021, PMLR 139, 게재본 CC BY 4.0 · 도판 발췌/크기 조정 · <a href="https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=6">원문 보기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

<figure class="paperfig">
<div class="paperfig-title">
<span class="paperfig-label">Fig. 8 (arXiv v1)</span>
<h3 id="동일-clip-표현을-써도-zero-shot과-지도학습-probe는-다르다">동일 CLIP 표현을 써도 zero-shot과 지도학습 probe는 다르다</h3>
</div>
<div class="paperfig-link">
<a href="https://arxiv.org/html/2103.00020v1#S3.F8">원문 Fig. 8 (arXiv v1) 직접 열기 ↗</a><span class="small">저장소 사본에서는 재배포 권리가 확인되지 않은 원문 도판은 링크로 연결합니다. 아래 읽는 법과 자체 재구성 도식을 함께 확인하세요.</span>
</div>
<div class="paperfig-guide">
<strong>① 그림을 읽는 순서</strong>
<p>x축은 CLIP feature 위에 레이블로 학습한 linear probe 성능, y축은 zero-shot 성능이다. 대각선에 가까울수록 둘이 비슷하고 아래에 나타난 점들은 지도 probe가 더 좋다. 상관계수 r=0.82이나 많은 데이터셋은 10~25%p 아래, 3%p 이내는 5개뿐이다.</p>
<strong>② 해석과 한계</strong>
<p>인코더가 쓸 만한 특징을 이미 갖고 있어도 zero-shot 문장 매칭이 그 특징을 충분히 활용하지 못할 수 있다. 같은 frozen backbone을 기준으로 zero-shot과 작은 supervised head를 비교할 실무 근거다.</p>
</div>
<figcaption>Radford et al., CLIP arXiv v1 확장판 · 개인 학습용 원문 발췌 · <a href="https://arxiv.org/html/2103.00020v1#S3.F8">원문 보기 ↗</a></figcaption>
</figure>

<figure class="paperfig number-chart">
<div class="paperfig-title">
<span class="paperfig-label">결과 재시각화</span>
<h3 id="fig.-4-pmlr-상대-성능차p">Fig. 4 (PMLR) · 상대 성능차(%p)</h3>
</div>
<div class="paper-row">
<span>StanfordCars</span>
<div class="paper-bar signed">
<em></em>
</div>
<strong>+28.9</strong>
</div>
<div class="paper-row">
<span>Food101</span>
<div class="paper-bar signed">
<em></em>
</div>
<strong>+22.5</strong>
</div>
<div class="paper-row">
<span>KITTI Distance</span>
<div class="paper-bar signed">
<em></em>
</div>
<strong>-34.0</strong>
</div>
<div class="paper-row">
<span>EuroSAT</span>
<div class="paper-bar signed">
<em></em>
</div>
<strong>-37.1</strong>
</div>
<div class="paperfig-guide">
<strong>조건과 의미</strong>
<p>zero-shot CLIP − ResNet-50 feature supervised linear probe; 대표 네 개 데이터셋만 발췌. 전체 27개에서 16개 우세.</p>
</div>
<figcaption>원문 그래프 값의 부호 있는 재시각화 · <a href="https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=5">원문 바로가기</a></figcaption>
</figure>

Radford et al., Learning Transferable Visual Models From Natural Language Supervision (ICML 2021). 논문은 웹에서 수집한 약 4억 개의 이미지-텍스트 쌍으로 학습한 뒤 다양한 다운스트림 데이터에서 zero-shot 전이를 평가했다. ImageNet 사례에서는 해당 데이터의 레이블 학습 예제 없이 기존 ResNet-50 분류 정확도에 맞먹는 결과를 보고했다. 산업 환경의 통과 기준이나 안전 보장이 아니다.

</div>

<div class="method">

### 수식·학습 절차·확인

정규화한 이미지 벡터 vᵢ와 텍스트 벡터 tⱼ를 비교하여 Sᵢⱼ=τ·(vᵢ·tⱼ)를 계산한다(τ는 학습된 logit scale). batch 크기 B이면 S=\[B,B\]. 이미지→문장과 문장→이미지 방향 각각 cross-entropy를 적용해 평균화한다. 대응되는 쌍이 같은 batch의 다른 쌍보다 높은 점수를 갖도록 하는 것이 목표다.

예제: 사진과 “상자”·“공”의 cosine이 각각 0.8, 0.3이고 교육용 scale이 10이면 logits=\[8,3\]. softmax 후 상대적 분포는 약 \[0.993,0.007\]이다. 하지만 후보 변화에 따라 점수가 달라지고, 실제 오류 확률 0.7%라는 뜻은 아니다.

CLIP의 원래 이미지 분류 추론에는 전역 이미지·텍스트 특징이 사용된다. 이미지 encoder 내부 patch 특징은 별도로 추출할 수 있다. **전역 CLIP embedding과 patch-level ViT feature를 구분**하자. 후자가 LLaVA 같은 구조의 시각 입력을 구성하는 단서가 된다.

**이해 확인:** CLIP 후보 점수 0.99가 사람과 기계가 충돌하지 않을 확률이 99%라는 뜻인가? 아니다. 후보 간 상대 점수와 검증된 위험 확률은 다르다.

</div>

</div>

</div>

<div id="llava" class="section chapter">

<div class="wrap">

<div class="kicker">

<span class="num">3장</span> LLaVA

</div>

## LLaVA

**연결해서 읽기**<a href="VLM-03.html#c3" class="shelf-inline">VLM 03 · 시각·언어 연결과 토큰 압축 ↗</a>

<div class="q-core">

<span class="small">핵심 질문</span>CLIP이 점수를 내는데 LLaVA는 어떻게 사진을 보고 답변 문장을 쓰지?

</div>

원문 구조부터 읽기

<figure class="paperfig">
<div class="paperfig-title">
<span class="paperfig-label">Fig. 1</span>
<h3 id="llava의-시각-토큰과-언어-토큰-연결">LLaVA의 시각 토큰과 언어 토큰 연결</h3>
</div>
<div class="paperfig-images single">

</div>
<div class="paperfig-guide">
<strong>① 그림을 읽는 순서</strong>
<p>아래 왼쪽 Xv 이미지는 CLIP vision encoder를 거쳐 Zv 지역 특징이 된다. trainable Projection W가 이를 LLM embedding 차원의 Hv로 바꾼다. 오른쪽 Xq 질문은 자체 언어 embedding Hq를 만든다. Hv와 Hq가 같은 언어 모델에 들어가 위쪽 Xa 답변 토큰을 생성한다.</p>
<strong>② 해석과 한계</strong>
<p>CLIP 유사도를 직접 출력에 쓰지 않고 시각 인코더의 patch grid 특징을 언어 모델 입력으로 연결한다. Projector가 새로운 관측을 직접 조종 명령으로 바꾸는 것은 아니며 LLM은 답변 토큰을 자기회귀 생성한다.</p>
</div>
<figcaption>Liu et al., NeurIPS 2023, arXiv v2, CC BY 4.0 · 도판 발췌/크기 조정 · <a href="https://arxiv.org/html/2304.08485v2#S4.F1">원문 보기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

<figure class="fig">
<div class="visionbranch">
<div class="cardstack">
<div class="fbox s1">
<span class="small">이미지</span><strong>CLIP vision encoder</strong><span>지역 특징 Zᵥ</span>
</div>
<div class="fbox s2">
<span class="small">질문</span><strong>LM embedding</strong><span>텍스트 임베딩 Hq</span>
</div>
</div>
<div class="cardstack">
<div class="fbox s0">
<span class="small">차원 연결</span><strong>projector W</strong><span>시각 임베딩 Hᵥ</span>
</div>
<div class="fbox s2">
<span class="small">그대로 전달</span><strong>질문 벡터</strong><span>텍스트 임베딩 Hq</span>
</div>
</div>
<div class="fbox s2">
<span class="small">두 입력을 결합</span><strong>Decoder-only LLM</strong><span>다음 텍스트 토큰</span>
</div>
</div>
<div class="tokenstrip">
<span class="vis">V1</span><span class="vis">V2</span><span class="vis">…</span><span class="vis">V196</span><span class="txt">Q1</span><span class="txt">…</span><span class="txt">Q6</span><strong>→</strong><span class="ans">A1</span><span class="ans">A2</span><span class="ans">…</span>
</div>
<p>교육용 예시: 시각 prefix가 먼저 들어간 경우. 특별토큰, 실제 템플릿, 삽입 순서와 attention mask는 구현에 따라 달라진다.</p>
<figcaption><strong>설명용 재구성.</strong> projector 출력 Hᵥ와 질문 Hq를 decoder 입력 시퀀스로 결합한다. LLaVA Fig. 1의 역할 흐름.</figcaption>
</figure>

<div class="card">

### 3.1 핵심은 vision encoder와 LLM 사이의 projector

LLaVA 원 논문은 사전학습한 CLIP ViT-L/14의 grid 특징을 추출하고 학습 가능한 선형 변환으로 언어 임베딩 공간의 차원에 맞췄다. 질문의 텍스트 임베딩과 함께 Vicuna LLM에 입력해 다음 토큰을 생성하게 했다.

CLIP의 시각 특징을 재사용하지만 **CLIP의 text encoder가 문장을 생성하는 것이 아니다.** LLaVA의 생성기는 LLM이다. 시각 토큰은 자연어 어휘 ID가 아니라 projector가 만든 연속 벡터다. 차원이 맞아야 같은 시퀀스에 놓을 수 있지만 그것만으로 의미를 이해하는 것은 아니므로 projector를 학습한다.

</div>

<div class="card">

### 3.2 한 건의 입력부터 끝까지

아래는 교육용 구성이다. 앞의 ViT-B/16 예시에서 196개 patch 벡터와 가상의 LLM hidden dimension Dₗ=4096을 사용한다. **원래 LLaVA는 ViT-L/14를 사용하므로 이 숫자가 정확한 LLaVA 구성값은 아니다.**

<div class="seminar-table">

| 처리 단계                 | 가정한 텐서 크기 | 설명                                         |
|---------------------------|------------------|----------------------------------------------|
| 사진 → vision encoder     | \[196,768\]      | CLS를 제외한 지역 특징                       |
| projector W=\[768,4096\]  | \[196,4096\]     | 언어 모델 벡터 차원으로 변환                 |
| 질문 “무엇이 놓였나?”     | \[6,4096\]       | tokenizer 결과를 6개로 단순화                |
| 이미지·텍스트 prefix 결합 | \[202,4096\]     | 196+6개; 특별토큰·템플릿 생략                |
| decoder layers + LM head  | \[202,V\]        | V는 어휘 크기, 설명상 logits 행렬            |
| generation                | 1개 토큰씩       | 마지막 prefix 위치의 점수에서 다음 토큰 선택 |

</div>

출력 예: “빨간 상자가 놓여 있습니다.” → 생성한 토큰이 입력에 추가되고 다음 토큰을 계산한다. 이 답이 실제 이미지 증거에서 비롯되었는지 또는 질문 힌트·학습 편향에 의존하는지는 별도 검증해야 한다.

</div>

<div class="card">

### 3.3 학습이 두 단계인 이유

<div class="seminar-table">

| 원 논문의 단계  | 데이터 / 목적                                  | 학습 가중치                                     |
|-----------------|------------------------------------------------|-------------------------------------------------|
| 1단계 특징 정렬 | 이미지-텍스트 약 595K쌍; 사진에 대한 캡션 생성 | projector만 업데이트; vision encoder와 LLM 고정 |
| 2단계 지시학습  | LLaVA-Instruct 약 158K 이미지-언어 지시 데이터 | projector와 LLM 업데이트; vision encoder 고정   |

</div>

첫 단계는 기존 LLM에게 이미지를 어떻게 보여 줄 것인지, 두 번째는 질문에 맞는 답을 어떻게 낼 것인지를 학습한다. 원 논문에서 GPT-4는 사진 자체 대신 기존 캡션·객체 위치 등을 참고해 질의응답 데이터를 만드는 데 활용됐다.

</div>

<div class="card">

### 논문과 결과

원문 실험·정성 사례로 해석하기

<figure class="paperfig">
<div class="paperfig-title">
<span class="paperfig-label">Fig. 7</span>
<h3 id="k-시각-언어-정렬-데이터는-왜-필터링했나">595K 시각-언어 정렬 데이터는 왜 필터링했나?</h3>
</div>
<div class="paperfig-images single">

</div>
<div class="paperfig-guide">
<strong>① 그림을 읽는 순서</strong>
<p>x축은 빈도가 높은 순서의 명사구 종류 순위, y축은 등장 빈도를 로그 스케일로 그린 것이다. 파랑 원 CC3M은 명사구 108,182종, 주황 필터링 데이터는 31,423종이다. 출현 빈도가 어느 정도 되는 개념의 커버리지를 유지하면서 전체 이미지-텍스트 수를 약 595K로 줄였다.</p>
<strong>② 해석과 한계</strong>
<p>학습 1단계의 목적은 시각 표현과 언어 공간을 연결하는 것이다. 명사구 종류 수와 이미지-문장 쌍 수를 혼동하지 말자. 이 그래프는 데이터 분포이지 정렬 정확도나 로봇 행동 성능 그래프는 아니다.</p>
</div>
<figcaption>Liu et al., NeurIPS 2023, arXiv v2, CC BY 4.0 · 도판 발췌/크기 조정 · <a href="https://arxiv.org/html/2304.08485v2#A5.F7">원문 보기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

<figure class="paperfig">
<div class="paperfig-title">
<span class="paperfig-label">Table 6 · 실제 실패 사례</span>
<h3 id="라멘냉장고-사진-물체가-보인다고-관계까지-아는-것은-아니다">라멘/냉장고 사진: 물체가 보인다고 관계까지 아는 것은 아니다</h3>
</div>
<div class="paperfig-link">
<a href="https://arxiv.org/html/2304.08485v2#S5.T6">원문 Table 6 · 실제 실패 사례 직접 열기 ↗</a><span class="small">저장소 사본에서는 재배포 권리가 확인되지 않은 원문 도판은 링크로 연결합니다. 아래 읽는 법과 자체 재구성 도식을 함께 확인하세요.</span>
</div>
<div class="paperfig-guide">
<strong>① 그림을 읽는 순서</strong>
<p>왼쪽 사진은 식기와 음식으로 식당명을 알아보는 과제, 오른쪽 사진은 냉장고의 작은 제품 라벨과 맛을 묻는 과제이다. 오른쪽에서 딸기와 요거트가 따로 존재하지만, 논문은 딸기 맛 요거트가 있느냐는 질문에 LLaVA가 있다고 잘못 답한 사례를 보고한다.</p>
<strong>② 해석과 한계</strong>
<p>VLM은 물체를 각각 인지하더라도 속성/관계를 잘못 결합할 수 있다. 작거나 가려진 표식까지 읽어야 하는 현장 문제에서는 해상도, crop, 관측 범위, 불확실성, 별도 검증을 설계해야 한다.</p>
</div>
<figcaption>Liu et al., LLaVA-Bench In-the-Wild Table 6, 외부 제공 이미지 · 개인 학습용 원문 발췌 · <a href="https://arxiv.org/html/2304.08485v2#S5.T6">원문 보기 ↗</a></figcaption>
</figure>

<figure class="paperfig number-chart">
<div class="paperfig-title">
<span class="paperfig-label">결과 재시각화</span>
<h3 id="table-4-llava-benchcoco-전체-상대-점수">Table 4 · LLaVA-Bench(COCO) 전체 상대 점수</h3>
</div>
<div class="paper-row">
<span>Full data</span>
<div class="paper-bar">
<em></em>
</div>
<strong>85.1</strong>
</div>
<div class="paper-row">
<span>Detail + Complex</span>
<div class="paper-bar">
<em></em>
</div>
<strong>81.9</strong>
</div>
<div class="paper-row">
<span>Conv + 일부 Detail/Complex</span>
<div class="paper-bar">
<em></em>
</div>
<strong>80.5</strong>
</div>
<div class="paper-row">
<span>Conversation only</span>
<div class="paper-bar">
<em></em>
</div>
<strong>73.8</strong>
</div>
<div class="paper-row">
<span>No instruction tuning</span>
<div class="paper-bar">
<em></em>
</div>
<strong>21.5</strong>
</div>
<div class="paperfig-guide">
<strong>조건과 의미</strong>
<p>30개 이미지, 90개 질문. 텍스트 설명과 box를 제공한 text-only GPT-4 성능에 대한 상대 점수로, 다른 모델 답변을 GPT-4가 1~10점으로 채점한다. 객관적 정답률이 아니다. 연구의 학습 데이터 유형 ablation.</p>
</div>
<figcaption>상대 점수 · 원문 Table 4의 All 열 · <a href="https://arxiv.org/html/2304.08485v2#S5.T4">원문 바로가기</a></figcaption>
</figure>

<figure class="paperfig number-chart">
<div class="paperfig-title">
<span class="paperfig-label">결과 재시각화</span>
<h3 id="table-5-in-the-wild-전체-상대-점수">Table 5 · In-the-Wild 전체 상대 점수</h3>
</div>
<div class="paper-row">
<span>OpenFlamingo</span>
<div class="paper-bar">
<em></em>
</div>
<strong>19.1</strong>
</div>
<div class="paper-row">
<span>BLIP-2</span>
<div class="paper-bar">
<em></em>
</div>
<strong>38.1</strong>
</div>
<div class="paper-row">
<span>LLaVA</span>
<div class="paper-bar">
<em></em>
</div>
<strong>67.3</strong>
</div>
<div class="paperfig-guide">
<strong>조건과 의미</strong>
<p>24개 이미지, 60개 질문, 첫 3행은 서로 다른 3번의 추론 결과 평균. 원문 표준편차 0.4, 1.0, 2.0. 평가 judge와 이미지 caption 품질에 의존한다.</p>
</div>
<figcaption>상대 점수 · 원문 Table 5의 All 열 · <a href="https://arxiv.org/html/2304.08485v2#S5.T5">원문 바로가기</a></figcaption>
</figure>

<figure class="paperfig number-chart">
<div class="paperfig-title">
<span class="paperfig-label">결과 재시각화</span>
<h3 id="table-8-scienceqa에서-어떤-특징이-더-나았나">Table 8 · ScienceQA에서 어떤 특징이 더 나았나?</h3>
</div>
<div class="paper-row">
<span>마지막 이전 layer</span>
<div class="paper-bar">
<em></em>
</div>
<strong>90.92</strong>
</div>
<div class="paper-row">
<span>마지막 layer</span>
<div class="paper-bar">
<em></em>
</div>
<strong>89.96</strong>
</div>
<div class="paper-row">
<span>Training from scratch</span>
<div class="paper-bar">
<em></em>
</div>
<strong>85.81</strong>
</div>
<div class="paper-row">
<span>7B model</span>
<div class="paper-bar">
<em></em>
</div>
<strong>89.84</strong>
</div>
<div class="paperfig-guide">
<strong>조건과 의미</strong>
<p>ScienceQA 정확도. 마지막 이전 CLIP layer의 grid feature를 이용한 best 90.92%와 마지막 layer 89.96%의 차이는 0.96%p. 다른 데이터에서 일반적으로 항상 이전 layer가 더 좋다고 확정할 수 없다.</p>
</div>
<figcaption>정확도 % · 별도의 ablation (다른 변수를 각각 바꾼 결과) · <a href="https://arxiv.org/html/2304.08485v2#S5.T8">원문 바로가기</a></figcaption>
</figure>

Liu et al., Visual Instruction Tuning (NeurIPS 2023). 당시 합성 멀티모달 지시평가에서 GPT-4 대비 85.1% 상대 점수를 보고했다. **산업 현장 정확도가 85.1%라는 뜻은 아니다.** 이미지 인식 자체뿐 아니라 지시 응답 능력을 학습했다는 점에 주목하자.

</div>

<div class="method">

### 수식·학습 절차·확인

**QKV / KV cache로 연결하기.** 일반 causal decoder에서는 미래 위치를 보지 않는다. 위 교육용 예시는 시각 토큰을 먼저 놓았다. 질문과 답변 위치는 이전 시각 토큰 및 텍스트 토큰을 참고할 수 있다. 반대로 시각 encoder에서는 patch끼리 양방향 참조할 수 있다. 두 모델의 mask를 혼동하면 안 된다.

- Prefill: 이미지 encoder 실행 및 projector 계산을 거쳐 긴 prefix를 LLM에 넣고 층마다 K,V를 계산한다.
- Decode: 추가되는 토큰마다 Q,K,V를 계산한다. 이전 시각·텍스트 prefix의 K,V는 바뀌지 않으므로 cache에서 활용할 수 있다.
- 카메라 이미지가 바뀌면 이전 시각 내용이 그대로 유효하다고 가정하면 안 된다. 새 이미지 토큰 계산 및 prefix 처리가 필요하다. 실제 serving 방식은 모델별로 확인한다.

텍스트 질문 6개보다 시각 토큰 196개가 훨씬 많다. 동영상·고해상도 입력과 여러 frame의 cache를 설계할 때 이런 토큰 수 차이가 중요하다.

**이해 확인:** projector가 픽셀을 직접 읽는가? 아니다. encoder가 만든 벡터를 받아 LLM 공간에 맞춘다. CLIP text encoder가 LLaVA LLM인가? 아니다. 시각 토큰은 tokenizer 어휘 ID인가? 이 경우 연속 벡터다.

</div>

</div>

</div>

<div id="action" class="section chapter">

<div class="wrap">

<div class="kicker">

<span class="num">4장</span> 행동 연결

</div>

## VLM에서 VLA로

<div class="q-core">

<span class="small">핵심 질문</span>VLM이 사진을 설명하면 로봇도 자동으로 정확히 움직일 수 있나?

</div>

<figure class="fig">
<div class="flow">
<div class="fbox s1">
<span class="small">관측</span><strong>센서/공간 특징</strong><span>이미지 + 상태</span>
</div>
<div class="arrow" aria-hidden="true">
→
</div>
<div class="fbox s2">
<span class="small">판단</span><strong>VLM</strong><span>목표·상태 후보</span>
</div>
<div class="arrow" aria-hidden="true">
→
</div>
<div class="fbox s0">
<span class="small">실행 후보</span><strong>VLA / 기존 정책</strong><span>행동 표현</span>
</div>
<div class="arrow" aria-hidden="true">
→
</div>
<div class="fbox ok">
<span class="small">별도 경계</span><strong>검증 + 제어기</strong><span>물리 실행 / 거절</span>
</div>
</div>
<figcaption><strong>설명용 재구성.</strong> 산업 적용은 관측·판단·행동·검증 경계를 분리할 수 있다. 꼭 VLA가 필요한 것은 아니다.</figcaption>
</figure>

<div class="card">

### 같은 관측, 서로 다른 출력

가상 이미지 속 상자 하나와 빈 공간이 있고 지시는 “물체를 빈 공간에 놓아라”라고 하자.

<div class="seminar-table">

| 모델/시스템    | 주요 입력                          | 출력의 예                           | 한계                                 |
|----------------|------------------------------------|-------------------------------------|--------------------------------------|
| ViT 기반 비전  | 이미지                             | 이미지 임베딩 또는 분류·검출 head   | 지시 이해 보장 없음                  |
| CLIP           | 이미지 + 후보 텍스트               | 후보별 유사도                       | 정밀 3D 위치/행동 아님               |
| LLaVA 계열 VLM | 이미지 + 텍스트 질문               | “상자는 왼쪽에 있다”                | 언어 설명과 실제 위치·제어량은 다름  |
| VLA 정책       | 관측 + 지시(모델에 따라 상태·이력) | 행동 토큰, 연속 행동 벡터, chunk 등 | 학습된 robot/action 표현 범위에 의존 |
| 검증/제어기    | 상태, 규칙, 목표·행동 후보         | 허용·거절 / 제한된 실행             | 인식·판단 오류 고려 필요             |

</div>

VLA는 VLM처럼 시각·언어 정보를 활용하지만 **훈련 목표와 출력 표현에 행동이 포함된 모델**이다. 모든 VLA가 LM head에서 자연어를 생성하지 않는다. action tokenizer, action head, diffusion/flow-matching 정책 등으로 운동 명령이나 궤적 후보를 만드는 구조가 있다. 행동 표현과 시간 스케일, 폐루프 제어는 이후 주제다.

</div>

<div class="card">

### 산업 설비에 접목하는 작은 연구부터

먼저 읽기 전용 오프라인 실험으로 문제를 구분한다.

1.  관측: 고정 카메라/공개 또는 합성 이미지, 정상/가림/조명 변화/유사 물체.
2.  판단 후보: VLM에 상태·위치 관계를 질문하고 “확인 불가”를 허용한다. 근거 영역을 별도로 기록한다.
3.  정답과 평가: 독립 라벨·별도 센서 기준으로 검증한다. 객체 개수, 좌우 판정, 가림 처리, 응답 지연을 각각 평가한다.
4.  행동: 별도 시뮬레이션에서 작은 goal→action task를 정의한다. 생성한 텍스트를 PLC에 직접 쓰는 것은 실험 목표가 아니다.

</div>

<div class="method">

### 수식·학습 절차·확인

**최소 실험(제안):** 공개·합성 이미지 60개(정상/일부 가림/조명 악화 각각 20개)로 “물체가 있는가?”, “좌우 어디에 있는가?”, “확인하기 어렵다면 모른다고 답하라”를 묻는다. 이 수는 논문 실험 수치가 아니라 시작점 제안이다.

- 정답이 확실한 이미지: accuracy, confusion matrix.
- 가림/불충분 영역: 확인 불가를 적절히 표시한 비율, 무리하게 답한 횟수.
- 단순 규칙이나 검출 모델과 동일 데이터에서 비교.
- 전처리·encoder·LLM 포함 end-to-end 지연(ms) 분포 기록; 오프라인 배치·라이선스 확인.

관측을 고정한 채 지시를 “왼쪽 빈 공간”과 “오른쪽 빈 공간”으로 바꿔 판단·목표가 달라지는지; 지시를 고정한 채 가림·장애물을 바꿔 거절 여부가 달라지는지 확인한다.

텍스트 정확도 향상과 실제 운동 안정성은 다른 검증이 필요하다. 픽셀 위치에서 물리 좌표로 넘어가려면 카메라 보정, 깊이, 좌표계, 불확실성 문제가 남아 있다.

</div>

</div>

</div>

<div id="roadmap" class="section chapter">

<div class="wrap">

<div class="kicker">

<span class="num">5장</span> 로드맵

</div>

## 읽는 순서와 확인

<div class="q-core">

<span class="small">핵심 질문</span>오늘 무엇을 이해하면 다음 논문으로 넘어가도 될까?

</div>

<figure class="fig">
<div class="flow">
<div class="fbox s1">
<span class="small">01</span><strong>Vision 기본기</strong><span>ViT/CLIP/LLaVA</span>
</div>
<div class="arrow" aria-hidden="true">
→
</div>
<div class="fbox s2">
<span class="small">02~03</span><strong>연결·공간 인지</strong><span>Qwen2-VL 등</span>
</div>
<div class="arrow" aria-hidden="true">
→
</div>
<div class="fbox s0">
<span class="small">04~05</span><strong>행동 모델</strong><span>RT-2/OpenVLA/π0</span>
</div>
<div class="arrow" aria-hidden="true">
→
</div>
<div class="fbox ok">
<span class="small">06</span><strong>세계 모델·계층형</strong><span>검증 및 제어</span>
</div>
</div>
<figcaption><strong>설명용 재구성.</strong> 개념 의존성에 따라 한 단계씩 학습한다.</figcaption>
</figure>

<div class="card">

<div class="seminar-table">

| 학습 순서 | 대표 주제                                    | 설명할 내용                                                |
|-----------|----------------------------------------------|------------------------------------------------------------|
| 01 (오늘) | ViT, CLIP, LLaVA                             | 이미지 토큰에서 언어 출력까지                              |
| 02        | Qwen2-VL, BLIP-2, Flamingo 중 연결 방식 비교 | 해상도와 token 수, projector·Q-former·cross-attention 차이 |
| 03        | 공간 VLM, grounding/좌표 표현                | 언어 답변·2D 위치·3D 물리 좌표 차이와 평가                 |
| 04        | RT-2, OpenVLA 등 기본 VLA                    | 사전학습 VLM에서 action으로 연결하는 학습                  |
| 05        | π0 계열 등 연속/생성형 행동 정책             | diffusion/flow, action chunk, 폐루프                       |
| 06        | WAM/world models, 계층형 제어                | 상태 예측·행동 선택·실행 시점·검증 구분                    |

</div>

**15초씩 설명해 보기**

- ViT: 이미지를 patch로 분할하고 벡터로 표시한다. 위치와 patch 간 attention으로 문맥화한다.
- CLIP: 이미지·텍스트 encoder를 대조학습해 의미를 서로 비교하도록 정렬한다.
- LLaVA: CLIP 지역 특징을 LLM 차원으로 투영해 질문과 함께 입력하고 지시응답을 학습한다.
- VLA: 관측·언어·상태에서 행동 출력을 학습하는 정책이다. 움직임 정확성은 별도 평가·제어 검증이 필요하다.

</div>

<div class="method">

### 수식·학습 절차·확인

**최종 확인 질문**

1.  224×224 RGB에서 16×16 patch 196개가 나오는 이유는?
2.  ViT 전체 attention과 causal decoder의 다음 토큰 생성은 어떻게 다른가?
3.  CLIP은 의미를 정렬하고 LLaVA는 문장을 생성한다. projector의 일은 무엇인가?
4.  VLM이 "왼쪽이 비었다"고 답해도 물리 공간이 충분하다고 단정할 수 없는 이유는?

위 네 가지를 자기 말로 설명한 뒤 Qwen2-VL과 BLIP-2 등으로 넘어가면 된다.

</div>

</div>

</div>

<div id="sources" class="section chapter sources">

<div class="wrap">

<div class="kicker">

<span class="num">참고</span> 1차 출처

</div>

## 원문과 읽을 부분

<div class="card">

1.  Dosovitskiy et al., [An Image is Worth 16x16 Words (arXiv:2010.11929)](https://arxiv.org/abs/2010.11929), ICLR 2021. Fig. 1, §3, Table 1.
2.  Radford et al., [Learning Transferable Visual Models From Natural Language Supervision](https://proceedings.mlr.press/v139/radford21a.html), ICML 2021. Fig. 1, §2, zero-shot 평가.
3.  Liu et al., [Visual Instruction Tuning (arXiv:2304.08485)](https://arxiv.org/abs/2304.08485), NeurIPS 2023. Fig. 1, §4.1–4.2, §5.
4.  Wang et al., [Qwen2-VL: Enhancing Vision-Language Model's Perception of the World at Any Resolution](https://arxiv.org/abs/2409.12191). 다음 학습: dynamic resolution과 위치 표현.

도식은 교육용으로 재구성했다. 교육용 196개 patch, Dₗ=4096, 질문 토큰 수와 유사도는 가정한 값이며 실제 LLaVA 설정이나 실험 성능으로 해석하지 않는다.

</div>

</div>

</div>

</div>

<div class="footer">

VLM · VLA 학습 세미나 \#01 · 공개 논문 기반 · 2026.12.22

</div>

<div id="paperFigureZoom" class="paper-zoom-dialog" role="dialog" aria-label="원문 도판 확대">

</div>

<div id="shelf-tech-lab" class="section">

<div class="ey">

TECHNICAL LAB · 계산을 직접 따라가기

</div>

## 이미지 패치가 시각 토큰이 되는 수학

<div class="math">

N = (W/P) × (H/P), X ∈ ℝᴺˣᴰ

</div>

W,H: 입력 이미지의 너비·높이 픽셀 · P: 패치 한 변(픽셀) · N: 패치 수 · D: 임베딩 폭. 아래는 P=14, W=H, D=1024의 가상 인코더다. CLS는 포함하지 않는다.

입력 이미지 한 변 (px) · <span id="shelf-lab-value">224</span>

<div id="shelf-lab-output" class="lab-output" aria-live="polite">

</div>

의사코드 · 계산과 검증 절차

    1. 슬라이더에서 합성 입력 v를 읽는다.
    2. 위 수식과 고정된 정의로 결과를 계산한다.
    3. 입력을 바꿔 어떤 항이 변하고 어떤 항이 고정되는지 확인한다.

실제 학습 모델을 호출하지 않는 교육용 수치 계산이다.

수식·입력·결과는 원리를 설명하기 위한 합성 예제이며 논문 성능이나 실제 장치의 동작을 재현하지 않는다.

</div>

**다음에 연결해서 읽을 자료**<a href="QKV.html" class="shelf-inline">QKV 입문 ↗</a><a href="VLM-02.html" class="shelf-inline">VLM 02 · 이미지 인코더와 공간 정보 ↗</a><a href="VLM-03.html" class="shelf-inline">VLM 03 · 시각·언어 연결과 토큰 압축 ↗</a><a href="Vision-to-Action-8h.html" class="shelf-inline">시각에서 행동까지 · 8시간 워크북 ↗</a>

<div class="shelf-copyright">

공개 연구 기반 교육자료. 논문의 원문 도판(허가된 CC BY 4.0)은 본문에 출처·변경 사항을 표시했으며 [라이선스 원문](https://creativecommons.org/licenses/by/4.0/)을 따른다. 원문과 자체 재구성 도식 및 가상 예제는 구별된다. 해당 자료는 실제 산업 프로젝트의 구현·실험 결과가 아니다.  
[연구 서재 홈](../index.html)

</div>
