# VLM 02 · 이미지 인코더와 공간 정보

[HTML 교재](VLM-02.html) · [연구 서재](../index.html)

<div id="rl-overview">

<div class="rl-kicker">

RESEARCH NOTES · 비전·언어 · ALPAMAYO-STYLE

</div>

# VLM 02 · 이미지 인코더와 공간 정보

2026-12-24 · 그림 중심 읽기 / 수식과 의사코드 / 상세 모드

<div class="rl-question">

핵심 질문 · 이미지의 위치를 어떤 방식으로 토큰 표현에 남기며, 거리와 의미가 왜 다른가?

</div>

## 01 · 원전부터 확인하기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**ViT: An Image is Worth 16×16 Words**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2010.11929v2#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#s2)

</div>

</div>

<div class="rl-paper-card rl-hascover">

<a href="https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=1" class="rl-cover-link" target="_blank" rel="noopener"></a>

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**CLIP: Learning Transferable Visual Models From Natural Language Supervision**

원문 PDF 첫 페이지 · CC BY 4.0 · 크기/압축 조정

<a href="https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">라이선스</a> · [본문 해설 ↓](#s4)

</div>

</div>

</div>

## 02 · 전체 구조와 입출력

원문 그림은 위 원전 링크에서 확인. 아래 흐름은 설명용 자체 구성도이며 원문 도판의 복제가 아니다.

<div class="rl-flow" aria-label="설명용 데이터 흐름">

<div>

**이미지**<span class="small">224×224×3</span>

</div>

<div>

**패치**<span class="small">16×16 또는 14×14</span>

</div>

<div>

**Linear projection**<span class="small">N×D</span>

</div>

<div>

**위치·Attention**<span class="small">맥락화된 특징</span>

</div>

</div>

설명용 구조도. 실제 논문 파라미터·입력 조건·학습 방법은 각 원문과 본문을 참고한다.

## 03 · 기술 심화 \| 수식과 텐서 흐름

<div class="rl-equation" role="math">

x_i = flatten(P_i) W_e + e_i^pos; X∈ℝ^{(N+1)×D}

</div>

P_i  
i번째 이미지 패치. RGB이고 P×P이면 P²×3 입력.

W_e  
패치 projection. \[P²·3,D\].

e_i^pos  
위치 임베딩. 격자 위 토큰의 위치 정보를 벡터에 더한다.

N+1  
CLS를 쓰는 ViT 예시. patch만 쓰는 downstream에서는 CLS 제외 가능.

계산 예시 · 의사코드 자세히

224×224 영상, P=16, RGB, D=768이면 196개 패치, 각각 768개의 입력값, projection \[768,768\]. CLS 포함 X는 \[197,768\]. 배치 차원 추가 시 \[B,197,768\]. 위치가 있다는 사실만으로 미터 단위 좌표가 얻어지지는 않는다.

    patches = split_image(image, patch=16) # [196,16,16,3]
    X = reshape(patches,[196,768]) @ W_e
    X = concatenate([cls_token, X]) + pos_embed
    Z = vision_transformer(X)  # [197, D]

입출력 및 계산 흐름을 설명하기 위한 의사코드이며 모델 전체의 실제 구현 또는 검증 결과가 아니다.

<div class="rl-caution">

**헷갈리기 쉬운 핵심**  
patch 위치와 토큰 간 의미 유사도는 metric geometry가 아니다. 실제 좌표는 카메라 기하, 깊이 관측과 검증 등 별도 정보가 필요하다.

</div>

관련 개념: [VLM 01 · 이미지에서 토큰으로](VLM-01.html) · [VLM 03 · 시각·언어 연결과 토큰 압축](VLM-03.html) · [점군에서 행동으로](PointCloud.html)

[본문으로 이어서 읽기 ↓](#s2)

</div>

<div class="rl-reading-divider">

DETAILED PAPER WALKTHROUGH · 원문 그림, 방법, 실험과 해석

</div>

<div class="shelf-bar">

[← 연구 서재](../index.html)비전·언어 · 2026-12-24

<div>

[기술 실습 ↓](#shelf-tech-lab) · [연관 교재 ↓](#shelf-related-end)

</div>

</div>

<div id="top" class="section hero">

<div class="wrap">

VLM·VLA 학습 세미나 02 · 2026.12.24

# 이미지 인코더는 어떤 정보를 남길까?

ViT의 패치 표현과 CLIP의 의미 정렬, 그리고 정밀한 공간 인지까지의 간극.

<div class="grid3">

<div class="card">

<span class="tag t-s1">전처리</span>

### 관측 정보 손실

같은 표식이 축소 후 어떻게 바뀌는지 작은 숫자로 확인.

</div>

<div class="card">

<span class="tag t-s2">ViT</span>

### 공간 표현

논문 Figure 7의 세 패널을 읽고 QKV로 연결.

</div>

<div class="card">

<span class="tag t-s0">CLIP</span>

### 의미 ≠ 거리

CLIP Figure 4에서 공간 관련 태스크의 약점 확인.

</div>

</div>

**오늘의 한 문장:** 이미지 인코더는 의미와 공간 단서를 벡터로 바꾸지만, 정밀한 위치·거리·접촉을 자동으로 보장하지 않는다.

</div>

</div>

<div id="s1" class="section">

<div class="wrap">

<div class="kicker">

<span class="num">01</span> 목요 학습 세미나

</div>

## 해상도가 달라지면 같은 물체도 다른 입력이 된다

첫 번째 강의에서 이미지가 토큰으로 변환된다는 점을 이해했다. 이번에는 토큰으로 바뀌기 전에 실제로 어떤 정보가 남는지 살펴본다.

<div class="q-core">

<span class="small">핵심 질문</span>모델이 본다는 것과, 정확한 위치·거리·접촉을 안다는 것은 왜 다를까?

</div>

<div class="flow">

<div class="step">

**원본 이미지**센서에서 픽셀

</div>

<span class="arrow">→</span>

<div class="step">

**전처리**resize, crop, normalize

</div>

<span class="arrow">→</span>

<div class="step">

**패치 토큰**위치 + 특징

</div>

<span class="arrow">→</span>

<div class="step">

**인코더**맥락화된 벡터

</div>

</div>

가령 작은 밝은 표식이 보이는 448×448 영상을 224×224로 줄인다고 가정하자. 2×2 픽셀을 평균하는 매우 단순한 축소를 사용한다. 아래 그림은 원본 장면의 4×4 국소 영역만 확대해 본 것이다. 밝은 표식은 모두 2×2 면적이며, 값은 1(흰색)과 0(남색)으로 가정한다.

<div class="pixelrow">

<div class="card">

<div class="label">

A · 정렬

</div>

<div class="pixgrid" style="grid-template-columns:repeat(4,1fr)">

<span class="l" title="1"></span><span class="l" title="1"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="l" title="1"></span><span class="l" title="1"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span>

</div>

<div class="label">

2×2 평균 ↓

</div>

<div class="pixgrid" style="grid-template-columns:repeat(2,1fr)">

<span class="l" title="1.0"></span><span class="p" title="0.0"></span><span class="p" title="0.0"></span><span class="p" title="0.0"></span>

</div>

최대 1.00  
밝기 ≥ 0.5: 1칸  
총 밝기: 1.00

</div>

<div class="card">

<div class="label">

B · 수평 1px 이동

</div>

<div class="pixgrid" style="grid-template-columns:repeat(4,1fr)">

<span class="p" title="0"></span><span class="l" title="1"></span><span class="l" title="1"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="l" title="1"></span><span class="l" title="1"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span>

</div>

<div class="label">

2×2 평균 ↓

</div>

<div class="pixgrid" style="grid-template-columns:repeat(2,1fr)">

<span class="m" title="0.5"></span><span class="m" title="0.5"></span><span class="p" title="0.0"></span><span class="p" title="0.0"></span>

</div>

최대 0.50  
밝기 ≥ 0.5: 2칸  
총 밝기: 1.00

</div>

<div class="card">

<div class="label">

C · 대각 1px 이동

</div>

<div class="pixgrid" style="grid-template-columns:repeat(4,1fr)">

<span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="l" title="1"></span><span class="l" title="1"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="l" title="1"></span><span class="l" title="1"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span><span class="p" title="0"></span>

</div>

<div class="label">

2×2 평균 ↓

</div>

<div class="pixgrid" style="grid-template-columns:repeat(2,1fr)">

<span class="q" title="0.25"></span><span class="q" title="0.25"></span><span class="q" title="0.25"></span><span class="q" title="0.25"></span>

</div>

최대 0.25  
밝기 ≥ 0.5: 0칸  
총 밝기: 1.00

</div>

</div>

**해석:** 세 경우의 평균화된 밝기 합은 1로 같다. 그러나 최대 밝기가 1, 0.5, 0.25로 달라지고, 임의의 밝기 임계값 0.5를 적용하면 표식의 픽셀 수가 1, 2, 0으로 변한다. 위치가 단 1px 달라졌을 뿐인데, 축소 과정에서 표식의 대비가 달라졌다.

<div class="take">

**연구 포인트:** 이 예시는 평균 축소의 수학적 예시이지 CLIP의 실제 검출 결과가 아니다. 실제 전처리는 resize 필터, 비율, crop, 정규화가 다를 수 있다. 어떤 인코더든 입력 단계에서 사라진 센서 관측을 정확하게 복원한다고 가정하면 안 된다.

</div>

상세 · 왜 Crop과 전체 Resize가 다른가?

전체 448×448을 224×224로 줄이면 넓은 문맥을 보지만 작은 특징의 표현이 약해질 수 있다. 관심 영역 224×224 crop을 그대로 입력하면 표식의 픽셀 크기는 유지하지만 주변 관계를 잃는다. 동일한 모델 해상도를 유지하여 둘을 비교해야 resize와 모델 자체의 효과를 분리할 수 있다. 실제 관심 영역은 정답 위치를 미리 알려 주는 oracle crop과 현실적인 검출 crop을 구분해야 한다.

</div>

</div>

<div id="s2" class="section">

<div class="wrap">

<div class="kicker">

<span class="num">02</span> 목요 학습 세미나

</div>

## ViT: 패치 벡터가 공간 표현이 되는 과정

<div class="rl-source-mini">

**원전 · ViT: An Image is Worth 16×16 Words**  
<a href="https://arxiv.org/pdf/2010.11929v2#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

Vision Transformer는 이미지를 한 번에 패치로 나눈 뒤, 각 패치의 특징을 주변과 통합한다.

<div class="grid2">

<div class="card">

### 입력 크기 예시

<div class="fact">

196 + 1

</div>

ViT-B/16, 224×224 RGB에서 16×16 패치는 14×14=196개. 별도 CLS 토큰까지 197개 위치다. 각 패치의 RGB 값은 16×16×3=768개다.

</div>

<div class="card">

### 학습된 선형 변환

<div class="fact">

197 × 768

</div>

ViT-B의 hidden width는 768, 12개 층과 12개 attention head. 이 예에서 입력 패치 수치 768과 은닉 차원 768이 우연히 같지만 의미는 다르다. 같은 차원이어도 학습된 가중치가 픽셀을 새로운 특징 좌표로 바꾼다.

</div>

</div>

<div class="source">

**원문 그림:** [원문에서 실제 패널 보기 ↗](https://arxiv.org/html/2010.11929v2#S3.F1)  
**ViT Figure 1** · 패치 분할→선형 임베딩과 위치 임베딩→Transformer Encoder→분류 헤드. [원문 Figure 1](https://arxiv.org/html/2010.11929v2#S3.F1). 본문의 패치 경로만 읽으면 된다.

</div>

<div class="flow">

<div class="step">

**pᵢ**RGB 768

</div>

<span class="arrow">→</span>

<div class="step">

**pᵢ E**패치 특징 768

</div>

<span class="arrow">+</span>

<div class="step">

**eᵢ**위치 임베딩 768

</div>

<span class="arrow">→</span>

<div class="step">

**zᵢ**문맥화된 특징

</div>

</div>

가령 왼쪽 원통의 가장자리 패치를 보자. 초기 벡터는 그 패치의 색·경계 등 특징을 표현한다. 위치 임베딩을 더하면 어느 위치에서 나온 것인지 단서가 생긴다. Attention을 통과하면서 같은 원통의 반대쪽 경계, 바닥, 옆 원통을 참고하도록 학습될 수 있다. 각 층을 나와도 패치 순서와 은닉 차원은 유지된다. 단, 어떤 좌표를 정확히 기억하는지 또는 거리 단위가 보장되는 것은 아니다.

상세 · QKV와 LLM의 차이

각 패치 벡터에 WQ, WK, WV를 곱하여 Q, K, V를 만든다. Qᵢ·Kⱼ/√d로 관계 점수를 내고 softmax로 가중치를 정해 Vⱼ의 가중합을 구한다. ViT-B의 12개 head는 각 head가 64차원이다(768/12). 표준 ViT 인코더는 LLM의 causal mask처럼 미래 패치를 가릴 필요가 없다. 모든 패치가 전체 이미지의 패치를 참고할 수 있다. LLM 디코더처럼 토큰을 순차 생성하거나, 이전 답변의 KV를 그대로 재사용하는 구조라고 보면 안 된다.

정규화와 MLP, residual이 각 층에 들어가서 표현을 반복 갱신한다. 출력은 197개의 맥락화된 벡터이며, 분류에서는 CLS, 다른 비전 태스크에서는 패치 토큰을 별도로 이용할 수 있다.

</div>

</div>

<div id="s3" class="section">

<div class="wrap">

<div class="kicker">

<span class="num">03</span> 목요 학습 세미나

</div>

## ViT 논문 Figure 7 깊이 읽기

**연결해서 읽기**<a href="VLM-01.html" class="shelf-inline">VLM 01 · 이미지에서 토큰으로 ↗</a>

실제 논문은 위치와 패치 관계가 어떻게 학습됐는지 내부 특징을 관찰했다. 결과는 “어느 정도 공간 구조가 생긴다”를 지지하지만, 거리 추정기를 입증하지는 않는다.

<div class="figgrid">

<div class="source">

**원문 그림:** [원문에서 실제 패널 보기 ↗](https://arxiv.org/html/2010.11929v2#S4.F7)  
**(a) 학습된 patch 필터** ViT-L/32 패치 투영의 주요 성분. 색·방향·텍스처 구조가 보인다.

</div>

<div class="source">

**원문 그림:** [원문에서 실제 패널 보기 ↗](https://arxiv.org/html/2010.11929v2#S4.F7)  
**(b) 위치 임베딩 유사도** ViT-L/32의 7×7 패치 위치. 각 타일 안에서 한 위치와 모든 위치의 cosine 유사도를 나타낸다.

</div>

<div class="source">

**원문 그림:** [원문에서 실제 패널 보기 ↗](https://arxiv.org/html/2010.11929v2#S4.F7)  
**(c) 층별 attention 거리** 가로축 depth, 세로축 픽셀 단위 평균 attention 거리; 점은 이미지 평균한 개별 head.

</div>

</div>

<div class="tablebox">

| 원문 패널                | 어떻게 읽나                                                                                                 | 무엇을 의미하지 않나                                                       |
|--------------------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| \(a\) 필터               | 픽셀을 단순 저장하지 않고 선형 변환이 영상의 기본 구조를 표현한다.                                          | 각 필터가 “물체” 또는 “틈”으로 직접 라벨링되어 있지 않다.                  |
| \(b\) 위치 유사도        | 가까운 패치 및 행·열 구조의 정보가 학습 임베딩 유사도에 반영될 수 있다.                                     | cosine 0.8이 실제 거리 0.8m라는 의미가 아니다.                             |
| \(c\) attention distance | 초기에도 일부 head는 넓은 범위를, 다른 head는 국소를 참고한다. 깊어지며 평균적으로 더 넓은 범위를 참고한다. | attention 가중치는 실제 물체 위치/인과적 중요도/물리적 접촉 증명이 아니다. |

</div>

<div class="modelbox">

**구체 예시** · 두 원통 사이 빈 공간에 해당하는 패치가 양쪽 경계 정보를 합칠 수 있다는 가능성과, 실제 3차원 빈 공간 폭이 20 mm라고 보장하는 것은 서로 다른 수준의 문제다. 깊이 센서·보정·기하 제약 또는 거리 지도/정량학습이 필요하다.

</div>

출처: Dosovitskiy et al., [ViT §4.5, Figure 7](https://arxiv.org/html/2010.11929v2#S4.F7), ICLR 2021, arXiv 최초 2020-10, v2 2021-06. Figure 7의 주요 예시 ViT-L/32를 앞 절 ViT-B/16 설명용 수치와 혼동하지 않는다.

</div>

</div>

<div id="s4" class="section">

<div class="wrap">

<div class="kicker">

<span class="num">04</span> 목요 학습 세미나

</div>

## CLIP: 의미를 맞추는 특징이 왜 강력한가

<div class="rl-source-mini">

**원전 · CLIP: Learning Transferable Visual Models From Natural Language Supervision**  
<a href="https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a> · 위 첫 페이지 캡처와 함께 읽기

</div>

**연결해서 읽기**<a href="VLM-03.html#c2" class="shelf-inline">VLM 03 · 시각·언어 연결과 토큰 압축 ↗</a>

ViT는 구조이고 CLIP은 이미지와 언어를 가까운 표현으로 정렬하는 학습 방법이다. CLIP의 이미지 인코더는 ViT 또는 CNN 계열일 수 있다.

<div class="source">

**원문 그림:** [원문에서 실제 패널 보기 ↗](https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=2)  
**CLIP Figure 1** · (위) 이미지-텍스트 짝 비교 학습, (중간) 클래스 이름을 텍스트 특징으로 변환, (아래) 이미지 특징과 비교해 zero-shot 분류. [원문 p.2](https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=2).

</div>

예를 들어 이미지 3장과 문장 3개를 넣어 정규화된 이미지·문장 임베딩 사이 cosine 유사도를 계산한다. 다음 표는 이해를 위한 **가상 숫자**다. 실제 CLIP 측정값이 아니다.

<div class="tablebox">

| 이미지 특징  | 원통 물체 | 빈 선반  | 사람     |
|--------------|-----------|----------|----------|
| 원통 사진    | **0.83**  | 0.15     | 0.11     |
| 빈 선반 사진 | 0.16      | **0.76** | 0.10     |
| 사람 사진    | 0.08      | 0.19     | **0.79** |

</div>

학습에서는 대각선(실제 짝)이 다른 짝보다 높아지게 두 방향의 cross entropy를 적용한다. zero-shot 분류에서는 정답 클래스에 대응하는 텍스트 특징과 비교한다. 언어가 의미 있는 기준을 제공하기 때문에 새 분류기를 매번 훈련하지 않고도 활용할 수 있다.

<div class="grid2">

<div class="card">

### Global vector

이미지 전체를 하나의 특징으로 표현. “무엇인지” 검색·분류와 이미지-문장 매칭에 강점. 작은 위치 차이나 정확한 수량을 반드시 보존할 필요는 없는 학습 목표다.

</div>

<div class="card">

### Patch token sequence

패치 위치별 특징들의 배열. VLM은 CLIP류 ViT의 중간/마지막 패치 특징을 추출해 LLM에 전달하기도 한다. CLIP의 global 분류 점수와 VLM이 받는 token은 다르다.

</div>

</div>

상세 · normalized embedding과 temperature

이미지 u와 문장 v를 L2 정규화한 후 sᵢⱼ = α · (uᵢ·vⱼ)로 logit을 얻는다. 학습되는 양의 scale α는 softmax의 날카로움을 조절한다. 이 similarity는 특정 태스크의 calibrated probability나 거리(mm)가 아니다. CLIP 원문은 400M 이미지-텍스트 쌍으로 사전학습했다. 논문 공개 당시 실험이며 모든 VLM이 같은 데이터나 CLIP 구조를 사용한다는 뜻은 아니다.

</div>

</div>

<div id="s5" class="section">

<div class="wrap">

<div class="kicker">

<span class="num">05</span> 목요 학습 세미나

</div>

## CLIP 실제 실험에서 드러난 공간 판단의 허점

ImageNet 성능이 높다는 것과 거리·수량 판단 성능이 높다는 것은 별개의 이야기다.

<div class="grid2">

<div class="card">

<div class="fact">

16 / 27

</div>

원문 Figure 4에서 zero-shot CLIP이 ResNet50 feature에 학습한 logistic linear probe보다 높은 점수를 낸 데이터셋 수.

</div>

<div class="card">

<div class="fact">

−34.0pp

</div>

KITTI Distance 비교에서 CLIP이 낮은 점수를 기록했다. 전역 의미 정렬만으로 거리 태스크가 해결된다고 볼 수 없다.

</div>

</div>

<div class="grid2">

<div>

<div class="source">

**원문 그림:** [원문에서 실제 패널 보기 ↗](https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=5)  
**논문 Figure 4** · Δ Score(%) 축은 CLIP과 ResNet50 특징에 학습한 지도형 linear probe의 차이. 양수는 CLIP이 높고 음수는 낮음. [ICML 2021 p.5](https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=5).

</div>

</div>

<div class="card">

### 대표 6개 결과

원문 Figure 4 수치를 직접 재구성. 막대는 차이의 절댓값, 주황색 음수 / 청록색 양수.

<div class="barrow">

**StanfordCars**

<div class="scale">

<div class="bar" style="width:72.2%">

</div>

</div>

**+28.9pp**

</div>

<div class="barrow">

**Food101**

<div class="scale">

<div class="bar" style="width:56.2%">

</div>

</div>

**+22.5pp**

</div>

<div class="barrow">

**ImageNet**

<div class="scale">

<div class="bar" style="width:4.8%">

</div>

</div>

**+1.9pp**

</div>

<div class="barrow">

**CLEVRCounts**

<div class="scale">

<div class="bar neg" style="width:45.5%">

</div>

</div>

**-18.2pp**

</div>

<div class="barrow">

**KITTI Distance**

<div class="scale">

<div class="bar neg" style="width:85.0%">

</div>

</div>

**-34.0pp**

</div>

<div class="barrow">

**EuroSAT**

<div class="scale">

<div class="bar neg" style="width:92.8%">

</div>

</div>

**-37.1pp**

</div>

ImageNet +1.9, CLEVRCounts −18.2, KITTI Distance −34.0. 데이터세트별 자체 평가 점수 차이를 pp로 표현했다. 서로 다른 태스크 점수의 절댓값은 직접 비교 불가.

</div>

</div>

비교는 같은 모델 아키텍처에서 학습 목적만 바꾼 통제된 실험이 아니다. 모델/학습 데이터/학습 조건이 다르고 하나는 zero-shot, 다른 하나는 지도된 linear probe다. 그러므로 “CLIP objective가 거리 추정 실패의 유일한 원인”이라고 결론 내리면 안 된다. 오히려 우리가 새 태스크를 정의했을 때 그 태스크 자체를 평가해야 한다는 근거다.

<div class="take">

**실용적 해석:** “안전한 배치 공간”이라는 자연어 텍스트와 유사도가 높더라도, 실제 충돌 여유, 뒤쪽 가려진 지지, 물체의 정밀 자세를 측정했다는 증거는 아니다. 개별 요소를 정량적으로 검증해야 한다.

</div>

출처: Radford et al., [Learning Transferable Visual Models From Natural Language Supervision, §3.2 Figure 4](https://proceedings.mlr.press/v139/radford21a/radford21a.pdf#page=5), ICML 2021. [공식 코드/체크포인트](https://github.com/openai/CLIP).

</div>

</div>

<div id="s6" class="section">

<div class="wrap">

<div class="kicker">

<span class="num">06</span> 목요 학습 세미나

</div>

## 해상도를 높이는 것과 토큰 수의 비용

세밀하게 볼 수 있는 잠재력은 커지지만, 각 패치의 관계를 계산하는 양도 함께 늘어난다.

<div class="tablebox">

| CLIP ViT-L/14 예시        | 224px  | 336px   | 비율         |
|---------------------------|--------|---------|--------------|
| 패치 격자                 | 16×16  | 24×24   | 가로 1.5×    |
| 패치 토큰 수              | 256    | 576     | 2.25×        |
| CLS 포함                  | 257    | 577     | 2.25× (근사) |
| 패치 간 attention 관계 N² | 65,536 | 331,776 | 5.06×        |

</div>

<div class="grid2">

<div class="card">

### 224 → 256 token

<div class="pixgrid" style="grid-template-columns:repeat(16,1fr);max-width:240px;gap:1px">

<span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span>

</div>

</div>

<div class="card">

### 336 → 576 token

<div class="pixgrid" style="grid-template-columns:repeat(24,1fr);max-width:240px;gap:1px">

<span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span><span class="m"></span>

</div>

</div>

</div>

CLIP 논문 §2.4는 ViT-L/14에 대해 336px 해상도에서 추가 학습 1 epoch를 수행한 모델도 보고했다. 이것은 단순히 같은 224px 가중치에 더 큰 이미지를 넣은 결과와 다르다. 새 해상도에서는 positional embedding 처리와 학습 분포가 영향을 준다.

토큰 관계 개수가 5.06배라는 계산은 full self-attention의 patch-pair 수 예시일 뿐 전체 실행 시간 또는 GPU 메모리의 증가 배율로 보면 안 된다. 선형 투영·MLP·메모리 최적화·batch·후속 압축에 따라 달라진다. LLM에 전달되는 실제 visual token 수는 VLM architecture에 따라 다르다. 다음 강의에서 projector·cross-attention·token 압축을 비교한다.

상세 · 인코더와 LLM KV cache

이미지를 먼저 처리하는 표준 ViT encoder에서 같은 이미지 패치 전체가 한 번에 처리된다. 이후 LLM decoder가 visual token을 문맥으로 받으면 LLM의 각 레이어는 prefill에서 KV를 계산해 저장하고 답변 토큰마다 재사용할 수 있다. 이미지가 바뀌거나 전처리가 바뀌면 시각 표현 및 관련 캐시의 재사용 가능성을 별도 검증해야 한다. 영상의 다음 프레임은 단순한 새 텍스트 토큰이 아니다. 다음 학습에서 이 연결을 더 다룬다.

</div>

</div>

<div id="s7" class="section">

<div class="wrap">

<div class="kicker">

<span class="num">07</span> 목요 학습 세미나

</div>

## 작은 실험으로 실제 공간 정보가 얼마나 남는지 확인

**연결해서 읽기**<a href="PointCloud.html#pc-start" class="shelf-inline">점군에서 행동으로 ↗</a>

고정된 공개 모델과 합성 공개 장면만으로, 해상도와 관측 조건의 영향부터 확인하는 계획이다. 아래는 실제 측정 결과가 아니라 제안하는 평가 프로토콜이다.

<div class="flow">

<div class="step">

**합성 장면**빈 공간·표식·원통

</div>

<span class="arrow">→</span>

<div class="step">

**2종 전처리**전체 resize / crop

</div>

<span class="arrow">→</span>

<div class="step">

**고정 인코더**global / patches

</div>

<span class="arrow">→</span>

<div class="step">

**동일 평가**존재·위치·거리

</div>

</div>

<div class="tablebox">

| 평가축 | 구성                                                                                                    | 해석                                                      |
|--------|---------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| 관측   | 표식 없음, 작은 표식, 큰 표식, 부분 가림, 위치 변화                                                     | 관측하지 못한 경우와 오인 구분                            |
| 전처리 | 같은 224×224 입력으로 전체 resize vs 사전 정의 crop; crop 부재도 표시                                   | 원본 영역 정보나 사전 정답 사용 여부 별도 표기            |
| 특징   | 고정 인코더, global vector vs spatial patch feature에 동일한 학습·검증 집합과 적합 예산; 위치 좌표 보존 | 분류·위치·거리 별도 측정; global과 patch의 head 차이 명시 |
| 평가   | 존재 여부 precision/recall, 픽셀 중심 오차, 독립 거리 GT가 있는 경우 거리 오차, defer 비율              | 같은 coverage에서 비교; 틀린 고신뢰와 판단보류 분리       |
| 데이터 | 원본 scene seed로 train/test 분리. 같은 장면의 resize·crop·노이즈·회전 변형은 한 그룹.                  | 유사 이미지 누출 방지, 장면 단위 재표집                   |

</div>

실제 산업 환경 일반화는 카메라 보정, 센서 해상도, 가림, 광량, 좌표계와 물리적 형상 GT가 별도로 필요하다. 이 소규모 시험은 시각 정보의 한계 진단이지 실제 장비 제어나 안전 보증이 아니다. 충돌 위험 등은 독립적인 기하·물리 및 권한 제한으로 확인한다.

<div class="study">

### 이해 체크

Q1. 448px에서 표식이 잘 보이던데 224px에서는 왜 놓칠 수 있지?

단순 평균 예시처럼 리사이즈에서 대비와 국소 구조가 변한다. 모델에 입력되기 전 정보가 약해진다.

Q2. ViT의 attention이 넓다면 깊이와 거리까지 알 수 있나?

아니다. 패치 간 정보 통합 범위를 나타낼 뿐, 물리적 좌표나 깊이의 정확성을 보장하지 않는다.

Q3. CLIP에서 “원통” 유사도가 높으면 두 원통 사이의 빈 공간 폭도 알 수 있나?

아니다. 의미 정렬과 metric geometry는 다른 목표다. 좌표/깊이 데이터, 별도 추정 head, 검증 등이 필요하다.

Q4. 224→336 입력에서 패치 토큰은 몇 배? 실제 추론도 그 배수인가?

패치 수 2.25배, patch pair 5.06배. 실제 런타임과 메모리는 별도 측정해야 한다.

</div>

### 다음 강의 예고

03 · 이미지를 언어 모델의 입력에 연결하는 방법. LLaVA projector, cross-attention, query 기반 visual compression의 구조를 비교하고 토큰의 위치 정보가 어떻게 전달되거나 사라지는지 이어간다.

선행: [VLM 입문 01 · 이미지에서 토큰으로](VLM-01.html) · 원전 [ViT](https://arxiv.org/html/2010.11929v2) / [CLIP](https://proceedings.mlr.press/v139/radford21a/radford21a.pdf) · [ViT 공개 코드](https://github.com/google-research/vision_transformer) · [CLIP 공개 코드](https://github.com/openai/CLIP).

</div>

</div>

<div id="shelf-tech-lab" class="section">

<div class="ey">

TECHNICAL LAB · 계산을 직접 따라가기

</div>

## 전역 pooling이 공간 위치를 잃을 수 있는 이유

<div class="math">

z̄ = (1/N)Σᵢ zᵢ

</div>

zᵢ: 각 패치의 특징 벡터 · N: 패치 수 · z̄: 평균 특징. 예시는 두 위치의 스칼라 특징 \[v,1−v\]이다. 위치가 뒤바뀌어도 평균은 같다. 실제 모델의 attention pooling이나 CLS는 단순 평균과 다르다.

왼쪽 위치 특징 v · <span id="shelf-lab-value">0.8</span>

<div id="shelf-lab-output" class="lab-output" aria-live="polite">

</div>

의사코드 · 계산과 검증 절차

    1. 슬라이더에서 합성 입력 v를 읽는다.
    2. 위 수식과 고정된 정의로 결과를 계산한다.
    3. 입력을 바꿔 어떤 항이 변하고 어떤 항이 고정되는지 확인한다.

실제 학습 모델을 호출하지 않는 교육용 수치 계산이다.

수식·입력·결과는 원리를 설명하기 위한 합성 예제이며 논문 성능이나 실제 장치의 동작을 재현하지 않는다.

</div>

**다음에 연결해서 읽을 자료**<a href="VLM-01.html" class="shelf-inline">VLM 01 · 이미지에서 토큰으로 ↗</a><a href="VLM-03.html" class="shelf-inline">VLM 03 · 시각·언어 연결과 토큰 압축 ↗</a><a href="PointCloud.html" class="shelf-inline">점군에서 행동으로 ↗</a><a href="Agentic-GS.html" class="shelf-inline">Agentic GS · 가우시안 스플래팅 ↗</a>

<div class="shelf-copyright">

공개 연구 기반 교육자료. 논문의 원문 도판(허가된 CC BY 4.0)은 본문에 출처·변경 사항을 표시했으며 [라이선스 원문](https://creativecommons.org/licenses/by/4.0/)을 따른다. 원문과 자체 재구성 도식 및 가상 예제는 구별된다. 해당 자료는 실제 산업 프로젝트의 구현·실험 결과가 아니다.  
[연구 서재 홈](../index.html)

</div>
