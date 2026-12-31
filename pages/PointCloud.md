# 점군에서 행동으로

[HTML 교재](PointCloud.html) · [연구 서재](../index.html)

<div id="rl-overview">

<div class="rl-kicker">

RESEARCH NOTES · 공간인지·3D · ALPAMAYO-STYLE

</div>

# 점군에서 행동으로

2026-12-13 · 그림 중심 읽기 / 수식과 의사코드 / 상세 모드

<div class="rl-question">

핵심 질문 · 점군 특징과 공간 관계를 행동 또는 미래 예측에 연결하려면 출력 텐서를 어떻게 설계할까?

</div>

## 01 · 원전부터 확인하기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Utonia: Toward One Encoder for All Point Clouds**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2603.03283v2#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#utonia)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Concerto: Joint 2D-3D Self-Supervised Learning Emerges Spatial Representations**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2510.23607v2#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#concerto)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**PointACT**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2605.21414v1#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#pointact)

</div>

</div>

</div>

나머지 원전 1편 보기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**PointWorld**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2601.03782v1#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#pointworld)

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

Utonia · Zhang 외 · arXiv:2603.03283v2 · Fig. 2 · CC BY 4.0. 원문 그림 · CC BY 4.0 · 표시용 크기 조정/JPEG 변환, 의미 변경 없음.

원문과 비교하며 각 모듈의 연결 순서를 읽는다. 공식 그림·출처·실험의 상세 해설은 아래 본문을 참조.

</div>

</div>

<div class="rl-flow" aria-label="설명용 데이터 흐름">

<div>

**점군 P**<span class="small">N×(3+F)</span>

</div>

<div>

**3D backbone**<span class="small">N×D 또는 voxel</span>

</div>

<div>

**task head**<span class="small">후보 점·자세</span>

</div>

<div>

**policy/world model**<span class="small">행동·미래 특징</span>

</div>

</div>

설명용 구조도. 실제 논문 파라미터·입력 조건·학습 방법은 각 원문과 본문을 참고한다.

## 03 · 기술 심화 \| 수식과 텐서 흐름

<div class="rl-equation" role="math">

P={p_i}; z_i=Fθ(p_i, ℕ(i)), z_global=pool({z_i})

</div>

p_i  
점의 xyz와 선택적 색/센서 특징.

ℕ(i)  
공간적 이웃. 거리·격자·attention 등 실제 구현에 따라 정의.

z_i  
점/패치 수준 공간 특징. global pooling은 위치별 정보를 잃을 수 있음.

head  
출력 요구(분할, 후보 점, 행동 등)에 맞게 별도 학습하는 모듈.

계산 예시 · 의사코드 자세히

N=1024 점, D=128 특징이면 점별 행렬 \[1024,128\]. global pooling \[1,128\]만으로는 어떤 점이 위험한 위치인지 복원하기 어려울 수 있다. 후보 point별 score head는 \[1024,1\]을 반환할 수 있다(설명용 구조).

    Z = point_encoder(P)               # [N,D] illustrative
    score = pointwise_head(Z)           # [N,1]
    valid = observed_region_mask(P)
    ids = rank(score, valid)[:K]
    # 목표 후보는 point index뿐 아니라 좌표계/가시성/유효시각과 함께 기록

입출력 및 계산 흐름을 설명하기 위한 의사코드이며 모델 전체의 실제 구현 또는 검증 결과가 아니다.

<div class="rl-caution">

**헷갈리기 쉬운 핵심**  
Utonia/Concerto 같은 encoder와 PointACT 정책, PointWorld 행동 조건부 예측기는 각각 다른 입력·출력 역할이다. 동일 성능·센서·기하 정확도를 가정하지 않는다.

</div>

관련 개념: [VLM 02 · 이미지 인코더와 공간 정보](VLM-02.html) · [Agentic GS · 가우시안 스플래팅](Agentic-GS.html) · [안정적인 물체 배치 · 논문 10편](Placement.html)

[본문으로 이어서 읽기 ↓](#compare)

</div>

<div class="rl-reading-divider">

DETAILED PAPER WALKTHROUGH · 원문 그림, 방법, 실험과 해석

</div>

<div class="shelf-bar">

[← 연구 서재](../index.html)공간인지·3D · 2026-12-13

<div>

[기술 실습 ↓](#shelf-tech-lab) · [연관 교재 ↓](#shelf-related-end)

</div>

</div>

<div id="lesson-content" role="main">

<div id="top" class="lesson-hero">

<div class="eyebrow">

그림으로 읽는 논문 4편 · 2026.12.13

</div>

# 점군을 읽고, 행동으로 잇는 법

가상의 로봇 작업대에서 3D 센서가 장면을 스캔했는데, 목표 물체 A가 다른 물체에 가려졌다. 여기서 AI에게 물을 수 있는 질문은 세 가지다.

기본 화면에서는 개념, 주요 도식, 결과와 적용 방법을 먼저 읽습니다. 상단 상세 내용을 켜면 방법·심화·확인 문제를 한꺼번에 펼칠 수 있습니다. 각 항목은 따로 펼치거나 접을 수도 있습니다.

</div>

<div id="pc-start" class="section lesson-chapter" chapter-label="네 가지 질문">

<div class="lesson-kicker">

<span class="num">01장</span> 네 가지 질문

</div>

## 점군 모델은 세 가지 역할로 나뉜다

<div class="q-core">

<span class="small">핵심 질문</span>3D 인코더, 행동 정책, 월드 모델은 같은 일을 하는 모델인가?

</div>

<figure>
<div class="flow">
<div>
<strong>현재 읽기</strong><span>Utonia · Concerto</span>
</div>
<div>
<strong>행동 만들기</strong><span>PointACT</span>
</div>
<div>
<strong>결과 내다보기</strong><span>PointWorld</span>
</div>
</div>
<figcaption>그림가이드의 설명용 모식도를 다시 구성했습니다.</figcaption>
</figure>

<div class="lesson-table">

| 질문                         | 모델의 역할                                                                                   |
|------------------------------|-----------------------------------------------------------------------------------------------|
| **지금 뭐가 보이지?**        | **Utonia · Concerto**는 점들의 위치와 주변 모양을 정리한다. 이게 **인코더**다.                |
| **다음에 뭘 하지?**          | **PointACT**는 지시와 3D 장면을 보고 로봇이 취할 움직임을 만든다. 이게 **행동 정책**이다.     |
| **그렇게 하면 어떻게 될까?** | **PointWorld**는 후보 행동을 줬을 때 장면이 어떻게 움직일지 예측한다. 이게 **월드 모델**이다. |

</div>

<div class="call">

**핵심:** 네 모델은 순위표를 놓고 경쟁하는 같은 종류의 모델이 아니다. **보는 일, 행동을 고르는 일, 행동의 결과를 내다보는 일**에서 각각 참고할 수 있다.

</div>

이 자료의 로봇 작업 장면과 사례는 이해를 위한 모식도다. 논문은 공개 원문 기준이며, 네 모델을 실제 현장 설비에서 직접 시험하지 않았다.

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

그림 중심 개정판: 원문 장면·아키텍처·실험 그래프를 바로 아래 논문별로 배치했습니다. CC BY 그림만 저장했으며, 재배포 권리가 미확인된 그림은 원문 링크와 확인 설명 및 숫자 재구성으로 대체했습니다.

</div>

<div id="utonia" class="section lesson-chapter" chapter-label="Utonia">

<div class="lesson-kicker">

<span class="num">02장</span> Utonia

</div>

<div class="eyebrow">

01 · 공간 인코더 · Zhang 외, ICML 2026

</div>

## Utonia: 점무더기를 읽을 줄 아는 눈

<div class="rl-source-mini">

**원전 · Utonia: Toward One Encoder for All Point Clouds**  
<a href="https://arxiv.org/pdf/2603.03283v2#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

<div class="q-core">

<span class="small">핵심 질문</span>밀도가 다른 점군에서도 비슷한 기하 표현을 학습할 수 있을까?

</div>

멀리서 본 철판은 점이 드문드문 찍히고, 가까이서 보면 촘촘하다. Utonia는 **점의 밀도가 달라도 비슷한 형상을 비슷하게 표현**하도록 여러 종류의 점군을 함께 학습한다.

<figure>
<div class="flow">
<div>
<strong>점들의 위치</strong><span>카메라 없이도 입력</span>
</div>
<div>
<strong>Utonia</strong><span>국소 모양 + 전체 구조</span>
</div>
<div>
<strong>공간 특징</strong><span>헤드가 읽을 숫자 묶음</span>
</div>
</div>
<figcaption>그림가이드의 설명용 모식도를 다시 구성했습니다.</figcaption>
</figure>

<div class="source-walkthrough">

### 원문 그림과 실험으로 읽기

원문 Figure 번호를 그대로 두고 입력→중간 모듈→출력을 따라가며 설명한다. 사진·점군·특징 색은 각각 무엇을 보여주는지, 실제로 측정한 지표와 무엇이 다른지 구분한다.

<figure class="source-figure">
<h4 id="fig.-2-실외-자동차와-작은-자동차-모형-서로-다른-크기의-특징-비교">Fig. 2 · 실외 자동차와 작은 자동차 모형: 서로 다른 크기의 특징 비교</h4>
<a href="https://arxiv.org/html/2603.03283v2#S1.F2" target="_blank" rel="noopener"></a>
<p>위쪽 쿼리(작은 자동차)와 야외 차량 점군을 먼저 보자. 가운데 Concerto와 아래 Utonia의 특징 유사도 시각화에서 작은 모형과 멀리 보이는 실제 자동차의 대응을 비교한다. Utonia의 목적은 관측 granularity를 맞춰 다른 도메인에서도 유사한 형태를 비슷하게 표현하는 것이다. 색은 시각화된 특징/유사도이며 실제 거리나 의미 클래스 정답이 아니다.</p>
<figcaption>Utonia · Zhang 외 · arXiv:2603.03283v2 · Fig. 2 · CC BY 4.0. <a href="https://arxiv.org/html/2603.03283v2#S1.F2" target="_blank" rel="noopener">원문 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">CC BY 4.0</a> · 표시용 크기 조정/JPEG 변환, 의미 변경 없음.</figcaption>
</figure>

<figure class="source-figure">
<h4 id="fig.-4-백본-학습-구조-도메인-통합-rope-다양한-출력-과제">Fig. 4 · 백본 학습 구조: 도메인 통합, RoPE, 다양한 출력 과제</h4>
<a href="https://arxiv.org/html/2603.03283v2#S2.F4" target="_blank" rel="noopener"></a>
<p>위쪽은 특정 도메인 데이터 → PTv3 기반 Concerto → 인식 과제다. 아래쪽 Utonia는 실내·실외·물체 데이터를 한 학습 과정으로 결합하고, 좌표 granularity 정렬과 도메인 사전 가정 제거를 거쳐 RoPE 강화 PTv3로 보낸다. RoPE는 점 좌표에 따른 위치 관계 단서를 주고, 출력 특징을 인식·열린 세계 인식·조작·VLM 추론에 이어 붙인다. 이는 공통 특징 학습 구조이지 센서에서 액션을 직접 생성하는 하나의 정책이 아니다.</p>
<figcaption>Utonia · Zhang 외 · arXiv:2603.03283v2 · Fig. 4 · CC BY 4.0. <a href="https://arxiv.org/html/2603.03283v2#S2.F4" target="_blank" rel="noopener">원문 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">CC BY 4.0</a> · 표시용 크기 조정/JPEG 변환, 의미 변경 없음.</figcaption>
</figure>

<figure class="source-figure">
<h4 id="fig.-5-복잡한-조작-장면의-실제-점군-특징">Fig. 5 · 복잡한 조작 장면의 실제 점군 특징</h4>
<a href="https://arxiv.org/html/2603.03283v2#S4.F6.4" target="_blank" rel="noopener"></a>
<p>위 행은 RGB를 담은 관측 점군, 아래 행은 그 점에서 추출한 특징을 색으로 시각화한 결과다. 물체와 받침면이 구분되고 일부 가림에도 유사 특징이 유지되는지 보자. 색이 유사하면 모델 특징이 비슷하다는 뜻이며 실제 접촉 가능성·안전한 집기 점이라는 정답과는 다르다. 누락된 부분을 자동으로 안전한 공간으로 간주하면 안 된다.</p>
<figcaption>Utonia · Zhang 외 · arXiv:2603.03283v2 · Fig. 5 · CC BY 4.0. <a href="https://arxiv.org/html/2603.03283v2#S4.F6.4" target="_blank" rel="noopener">원문 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">CC BY 4.0</a> · 표시용 크기 조정/JPEG 변환, 의미 변경 없음.</figcaption>
</figure>

<figure class="source-figure">
<h4 id="fig.-6-열린-세계-물체-부품-분할-비교">Fig. 6 · 열린 세계 물체 부품 분할 비교</h4>
<a href="https://arxiv.org/html/2603.03283v2#S4.F6.7" target="_blank" rel="noopener"></a>
<p>왼쪽 두 패널은 Sonata/Utonia 점 특징 PCA, 오른쪽 두 패널은 분할 결과다. 팔·몸통·장식처럼 국소 부품이 나뉘는 경계의 일관성을 비교한다. 단일 예시는 일반 부품 분할 개선의 정성 증거이며 설비 특유의 반사와 가림까지 검증하지 않는다.</p>
<figcaption>Utonia · Zhang 외 · arXiv:2603.03283v2 · Fig. 6 · CC BY 4.0. <a href="https://arxiv.org/html/2603.03283v2#S4.F6.7" target="_blank" rel="noopener">원문 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">CC BY 4.0</a> · 표시용 크기 조정/JPEG 변환, 의미 변경 없음.</figcaption>
</figure>

<figure class="source-figure result-chart">
<h4 id="table-4-실외-점군-frozen-encoder-선형-헤드">Table 4 · 실외 점군: frozen encoder + 선형 헤드</h4>
<p>mIoU (%) · 높을수록 좋음</p>
<h5 id="nuscenes">nuScenes</h5>
<div class="result-row">
<span>Concerto</span>
<div class="result-track">
<em></em>
</div>
<strong>74.2</strong>
</div>
<div class="result-row">
<span>Utonia</span>
<div class="result-track">
<em></em>
</div>
<strong>75.5</strong>
</div>
<h5 id="waymo">Waymo</h5>
<div class="result-row">
<span>Concerto</span>
<div class="result-track">
<em></em>
</div>
<strong>62.2</strong>
</div>
<div class="result-row">
<span>Utonia</span>
<div class="result-track">
<em></em>
</div>
<strong>63.8</strong>
</div>
<h5 id="semantickitti">SemanticKITTI</h5>
<div class="result-row">
<span>Concerto</span>
<div class="result-track">
<em></em>
</div>
<strong>66.6</strong>
</div>
<div class="result-row">
<span>Utonia</span>
<div class="result-track">
<em></em>
</div>
<strong>67.7</strong>
</div>
<p>차량 LiDAR 평가. 동일 linear probing 조건으로 비교. 분할 평균 IoU가 1~2%p 개선됐다는 뜻이지 절대 위치오차나 판정 성공률이 아니다.</p>
<figcaption>원문 수치를 새 그래프로 재구성 · <a href="https://arxiv.org/html/2603.03283v2#S3.T4.fig2" target="_blank" rel="noopener">원문 표/그래프</a></figcaption>
</figure>

<figure class="source-figure result-chart">
<h4 id="table-6-입력-누락-frozen-encoder-선형-헤드">Table 6 · 입력 누락: frozen encoder + 선형 헤드</h4>
<p>mIoU (%) · 높을수록 좋음</p>
<h5 id="nuscenes-색-없음">nuScenes 색 없음</h5>
<div class="result-row">
<span>Concerto</span>
<div class="result-track">
<em></em>
</div>
<strong>42.7</strong>
</div>
<div class="result-row">
<span>Utonia</span>
<div class="result-track">
<em></em>
</div>
<strong>74.5</strong>
</div>
<h5 id="nuscenes-법선-없음">nuScenes 법선 없음</h5>
<div class="result-row">
<span>Concerto</span>
<div class="result-track">
<em></em>
</div>
<strong>43.6</strong>
</div>
<div class="result-row">
<span>Utonia</span>
<div class="result-track">
<em></em>
</div>
<strong>75.7</strong>
</div>
<p>해당 논문에서 색/법선을 누락한 조건을 각각 실험했다. 둘을 동시에 제거하는 조건과 다르다. 센서에서 얻은 실제 입력 품질에 맞춘 비교가 필요하다.</p>
<figcaption>원문 수치를 새 그래프로 재구성 · <a href="https://arxiv.org/html/2603.03283v2#S3.T6.fig2" target="_blank" rel="noopener">원문 표/그래프</a></figcaption>
</figure>

<figure class="source-figure result-chart">
<h4 id="table-9-조작-정책-연결-실험">Table 9 · 조작 정책 연결 실험</h4>
<p>test success rate (%) · 높을수록 좋음</p>
<h5 id="모의-vla">모의 VLA</h5>
<div class="result-row">
<span>Sonata</span>
<div class="result-track">
<em></em>
</div>
<strong>74.7</strong>
</div>
<div class="result-row">
<span>Concerto</span>
<div class="result-track">
<em></em>
</div>
<strong>80</strong>
</div>
<div class="result-row">
<span>Utonia</span>
<div class="result-track">
<em></em>
</div>
<strong>82.1</strong>
</div>
<p>GraspVLA 설정의 단안 카메라 기반 시뮬레이션 비교. 실제 공장 센서가 아니라 이 모델의 공간 특징이 행동 학습에도 도움이 될 가능성을 보여주는 결과.</p>
<figcaption>원문 수치를 새 그래프로 재구성 · <a href="https://arxiv.org/html/2603.03283v2#S4.T9.fig1" target="_blank" rel="noopener">원문 표/그래프</a></figcaption>
</figure>

</div>

### 안에서는 무슨 일을 하나?

점 하나만 보면 벽인지 모서리인지 모른다. 주변의 작은 무리를 먼저 보고, 범위를 넓혀 장면 전체에서 그 무리가 놓인 위치를 본다. 결과는 ‘벽’이라는 이름이 아니라, **점이나 영역에 붙는 숫자 묶음**이다. 여기에 작은 판독기(**헤드**)를 붙이면 작업대 경계나 배치 후보를 구분하도록 학습시킬 수 있다.

### 논문이 실제로 보여준 것

차량용 실외 LiDAR, 실내 RGB-D, CAD 등을 섞어 사전학습했다. 공개 가중치로 RGB·법선 없이도 입력할 수 있다. 특징을 행동 모델에 넣은 실험도 있지만, 그 실험은 **RGB-D 탁상 조작 시뮬레이션**이다. 산업 설비에서의 정확도나 제어 성능은 알 수 없다.

<div class="call">

**일반적인 작업대 예시:** 같은 장면이 센서 위치나 점 밀도가 달라져도 비슷한 후보를 내는지 검증할 첫 백본. 다만 점이 적어서 **관측하지 못한 곳은 미확인**으로 남겨둔다.

</div>

원문: [Utonia 본문 §4.2 및 부록 A.3](https://arxiv.org/html/2603.03283) · [공개 가중치·입력 안내](https://huggingface.co/Pointcept/Utonia)

<span class="lesson-pill">확인 문제</span> Utonia가 점군 특징을 행동 모델에 넣은 실험을 했다고 하자. 산업용 LiDAR에서 바로 제어 정책으로 쓸 수 있다는 뜻일까?

<div class="lesson-details-body">

아니다. 행동 연결 검증은 RGB-D 탁상 조작 시뮬레이션 조건이다. 점 밀도, 가림, 현장 기준 좌표와 출력 헤드의 성능은 독립적으로 확인해야 한다.

</div>

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="concerto" class="section lesson-chapter" chapter-label="Concerto">

<div class="lesson-kicker">

<span class="num">03장</span> Concerto

</div>

<div class="eyebrow">

02 · 공간 인코더 · Zhang 외, NeurIPS 2025

</div>

## Concerto: 사진과 점군을 같이 보고 배운 눈

<div class="rl-source-mini">

**원전 · Concerto: Joint 2D-3D Self-Supervised Learning Emerges Spatial Representations**  
<a href="https://arxiv.org/pdf/2510.23607v2#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

**연결해서 읽기**<a href="VLM-02.html" class="shelf-inline">VLM 02 · 이미지 인코더와 공간 정보 ↗</a>

<div class="q-core">

<span class="small">핵심 질문</span>학습할 때 사진을 함께 본 모델이 추론할 때 점만 읽을 수 있을까?

</div>

같은 장면을 사진으로 보면 표면의 무늬가, 점군으로 보면 깊이와 형태가 잘 드러난다. Concerto는 **학습할 때 두 관점이 같은 장면을 가리킨다는 사실**을 이용한다.

<figure>
<div class="flow">
<div>
<strong>학습할 때</strong><span>사진 특징 + 점군</span>
</div>
<div>
<strong>Concerto</strong><span>같은 공간의 특징 정렬</span>
</div>
<div>
<strong>사용할 때</strong><span>실외 점군 → 공간 특징</span>
</div>
</div>
<figcaption>그림가이드의 설명용 모식도를 다시 구성했습니다.</figcaption>
</figure>

<div class="source-walkthrough">

### 원문 그림과 실험으로 읽기

원문 Figure 번호를 그대로 두고 입력→중간 모듈→출력을 따라가며 설명한다. 사진·점군·특징 색은 각각 무엇을 보여주는지, 실제로 측정한 지표와 무엇이 다른지 구분한다.

<figure class="source-figure">
<h4 id="fig.-3-핵심-구조-3d-내부-자기증류와-2d3d-특징-정렬">Fig. 3 · 핵심 구조: 3D 내부 자기증류와 2D–3D 특징 정렬</h4>
<a href="https://arxiv.org/html/2510.23607v2#S3.F3" target="_blank" rel="noopener"></a>
<p>왼쪽 (a)에서 같은 점군의 여러 관측을 Point Encoder가 일관되게 표현하도록 자기증류한다. 아래 Image Encoder는 영상 패치 특징 sᵧ를 추출한다. 중앙 Predictor는 카메라 파라미터 z로 점과 패치 대응을 만들고, 점 특징에서 예측한 이미지 특징 ŝᵧ를 D(sᵧ, ŝᵧ)로 정렬한다. 오른쪽 (b)는 이 정렬을 그림으로 펼친 부분이다. 학습의 손실이 두 가지인 것이 핵심; 운영 단계에서 사진이 항상 필수라는 뜻은 아니다.</p>
<figcaption>Concerto · Zhang 외 · arXiv:2510.23607v2 · Fig. 3 · CC BY 4.0. <a href="https://arxiv.org/html/2510.23607v2#S3.F3" target="_blank" rel="noopener">원문 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">CC BY 4.0</a> · 표시용 크기 조정/JPEG 변환, 의미 변경 없음.</figcaption>
</figure>

<figure class="source-figure">
<h4 id="fig.-4-영상에서-복원한-점군과-2d3d-특징의-실제-비교">Fig. 4 · 영상에서 복원한 점군과 2D/3D 특징의 실제 비교</h4>
<a href="https://arxiv.org/html/2510.23607v2#S4.F4" target="_blank" rel="noopener"></a>
<p>위부터 영상에서 들어올린 3D 장면, 원본 프레임, DINOv2 PCA 색, Concerto PCA 색이다. 동일한 방의 가구와 바닥 경계가 얼마나 연속적으로 표현되는지 비교하자. 점 특징에 대한 PCA 시각화로, 색은 클래스 이름이나 확률이 아니고 픽셀별 오차를 측정한 결과도 아니다.</p>
<figcaption>Concerto · Zhang 외 · arXiv:2510.23607v2 · Fig. 4 · CC BY 4.0. <a href="https://arxiv.org/html/2510.23607v2#S4.F4" target="_blank" rel="noopener">원문 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">CC BY 4.0</a> · 표시용 크기 조정/JPEG 변환, 의미 변경 없음.</figcaption>
</figure>

<figure class="source-figure">
<h4 id="fig.-5-완성된-장면과-불완전한-장면-비교">Fig. 5 · 완성된 장면과 불완전한 장면 비교</h4>
<a href="https://arxiv.org/html/2510.23607v2#Ax1.F5" target="_blank" rel="noopener"></a>
<p>위의 두 행은 비교적 완전히 관측된 장면의 원본과 특징 색, 아래 두 행은 일부가 빠진 점군에 대한 결과다. 빈 영역의 주변에서도 특징이 일관되게 구분되는 것이 관찰된다. 그러나 빈 점은 미관측 정보다. 특징의 일관성만으로 비어 있다고 판정하면 안 된다.</p>
<figcaption>Concerto · Zhang 외 · arXiv:2510.23607v2 · Fig. 5 · CC BY 4.0. <a href="https://arxiv.org/html/2510.23607v2#Ax1.F5" target="_blank" rel="noopener">원문 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">CC BY 4.0</a> · 표시용 크기 조정/JPEG 변환, 의미 변경 없음.</figcaption>
</figure>

<figure class="source-figure">
<h4 id="fig.-7-언어-정렬-헤드로-공간의-물체를-찾는-예">Fig. 7 · 언어 정렬 헤드로 공간의 물체를 찾는 예</h4>
<a href="https://arxiv.org/html/2510.23607v2#A2.F7" target="_blank" rel="noopener"></a>
<p>왼쪽 Raw/PCA는 집 전체 점군 지도와 특징 색, 나머지는 chair/sink/sofa/bed 검색의 열지도다. 붉은 점선은 관심 영역의 예를 보여준다. 별도의 선형 정렬로 언어에 대응하는 위치를 찾을 수 있지만 기본 인코더가 자체적으로 질문에 답하거나 제어 명령을 생성하지는 않는다.</p>
<figcaption>Concerto · Zhang 외 · arXiv:2510.23607v2 · Fig. 7 · CC BY 4.0. <a href="https://arxiv.org/html/2510.23607v2#A2.F7" target="_blank" rel="noopener">원문 그림</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">CC BY 4.0</a> · 표시용 크기 조정/JPEG 변환, 의미 변경 없음.</figcaption>
</figure>

<figure class="source-figure result-chart">
<h4 id="table-1-2d3d-결합의-효과">Table 1 · 2D/3D 결합의 효과</h4>
<p>mIoU (%) · linear probing</p>
<h5 id="scannet-val">ScanNet val</h5>
<div class="result-row">
<span>DINOv2</span>
<div class="result-track">
<em></em>
</div>
<strong>63.09</strong>
</div>
<div class="result-row">
<span>Sonata</span>
<div class="result-track">
<em></em>
</div>
<strong>72.52</strong>
</div>
<div class="result-row">
<span>단순 연결</span>
<div class="result-track">
<em></em>
</div>
<strong>75.91</strong>
</div>
<div class="result-row">
<span>Concerto</span>
<div class="result-track">
<em></em>
</div>
<strong>77.32</strong>
</div>
<h5 id="scannet200-val">ScanNet200 val</h5>
<div class="result-row">
<span>DINOv2</span>
<div class="result-track">
<em></em>
</div>
<strong>27.42</strong>
</div>
<div class="result-row">
<span>Sonata</span>
<div class="result-track">
<em></em>
</div>
<strong>29.25</strong>
</div>
<div class="result-row">
<span>단순 연결</span>
<div class="result-track">
<em></em>
</div>
<strong>36.67</strong>
</div>
<div class="result-row">
<span>Concerto</span>
<div class="result-track">
<em></em>
</div>
<strong>37.41</strong>
</div>
<p>인코더를 동결한 상태에서 작은 선형 판독기를 훈련. 두 모달리티를 별도 학습 후 연결한 것보다 공동 학습이 더 높았다. pretraining에 해당 데이터의 train/val/test split 사용이 논문에 명시돼 있어 완전 미관측 환경 일반화와 구분한다.</p>
<figcaption>원문 수치를 새 그래프로 재구성 · <a href="https://arxiv.org/html/2510.23607v2#S1.T1" target="_blank" rel="noopener">원문 표/그래프</a></figcaption>
</figure>

</div>

### 카메라가 계속 필요한가?

**훈련에 카메라를 쓰는 것**과 **현장에서 카메라가 꼭 필요한 것**은 다르다. 모델은 사진에서 얻은 특징과 3D 특징을 맞추며 학습한다. 공개된 실외 체크포인트는 카메라 색 없이 점군으로 비교해볼 수 있다. 별도 장치를 붙여 텍스트와 3D 특징을 연결한 실험도 있지만, 기본 모델이 질문에 답하거나 행동을 내는 건 아니다.

### 논문이 실제로 보여준 것

대표 검증은 ScanNet 같은 3D 장면 인식이다. 예를 들어 실내 점들을 어떤 종류의 물체/영역에 속하는지 나누는 과제다. 공개 실외 가중치가 있다는 사실은 **다른 환경의 센서 노이즈·가림에서도 성능이 확인됐다**는 뜻은 아니다.

<div class="call">

**일반적인 작업대 예시:** Utonia와 같은 센서·헤드·후보 목록으로 비교하자. 점만 넣었을 때 ‘물체 표면’과 ‘주변 구조물’을 얼마나 잘 나누는지가 궁금한 거지, 실내 점수로 승자를 정하는 게 아니다.

</div>

원문: [Concerto §3–4](https://arxiv.org/html/2510.23607) · [실외 체크포인트 및 모델 카드](https://huggingface.co/Pointcept/Concerto)

<span class="lesson-pill">확인 문제</span> 사진과 점군을 함께 배운 체크포인트를 사용하면 추론 중에도 항상 사진이 필요할까?

<div class="lesson-details-body">

학습에서 모달리티 정렬을 이용하는 것과 운영에서 필요한 모달리티는 다르다. 공개 체크포인트의 실제 입력 인터페이스와 누락 모달리티 조건을 확인한다.

</div>

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="pointact" class="section lesson-chapter" chapter-label="PointACT">

<div class="lesson-kicker">

<span class="num">04장</span> PointACT

</div>

<div class="eyebrow">

03 · 행동 정책 · Chen 외, RSS 2026

</div>

## PointACT: 행동할 때 3D를 다시 들여다본다

<div class="rl-source-mini">

**원전 · PointACT**  
<a href="https://arxiv.org/pdf/2605.21414v1#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

<div class="q-core">

<span class="small">핵심 질문</span>3D 특징을 활용한 행동 정책은 공간 인코더와 어떻게 다를까?

</div>

“양말을 서랍에 넣어”라는 지시를 이해하는 것과, **서랍 턱에 걸리지 않게 손을 넣는 것**은 다르다. PointACT는 움직임을 만들면서 장면 전체와 손 근처의 형상을 함께 본다.

<figure>
<div class="flow">
<div>
<strong>사진 · 지시 · 점군</strong><span>어디에서 무얼 하나?</span>
</div>
<div>
<strong>PointACT</strong><span>전체 장면 + 손 근처</span>
</div>
<div>
<strong>다음 행동</strong><span>관절 위치 또는 손끝 자세</span>
</div>
</div>
<figcaption>그림가이드의 설명용 모식도를 다시 구성했습니다.</figcaption>
</figure>

<div class="source-walkthrough">

### 원문 그림과 실험으로 읽기

원문 Figure 번호를 그대로 두고 입력→중간 모듈→출력을 따라가며 설명한다. 사진·점군·특징 색은 각각 무엇을 보여주는지, 실제로 측정한 지표와 무엇이 다른지 구분한다.

<figure class="source-figure">
<h4 id="fig.-2-동결-vlm-학습-가능한-point-action-expert">Fig. 2 · 동결 VLM + 학습 가능한 Point Action Expert</h4>
<p>원문 이미지는 재배포 권리 미확인으로 Git 사본에 저장하지 않았습니다. 아래 링크에서 동일한 패널을 열어 설명과 함께 읽으세요. <a href="https://arxiv.org/html/2605.21414v1#S3.F2" target="_blank" rel="noopener">원문 Figure 바로 열기 ↗</a></p>
<p>왼쪽 위: RGB 영상과 지시가 동결 VLM의 영상/언어 토큰으로 바뀐다. 아래: 상태·행동 토큰과 점군의 다중 해상도 토큰이 Point Action Expert에 들어간다. 오른쪽 Window Self-Attention에서 행동 토큰을 국소 점 창에 복제하여 주변 형상과 상호작용시키고 pooling으로 다시 합친다. 층을 거치며 점군을 downsample하여 넓은 문맥도 읽는다. 학습되는 행동 expert가 약 300M이며 VLM 전체 모델이 300M은 아니다. Action Decoder가 다음 keypoint 행동을 예측한다.</p>
<figcaption>PointACT · Chen, Pacaud, Schmid · arXiv:2605.21414v1 · Fig. 2 · arXiv perpetual non-exclusive · 재배포 허가 미확인. <a href="https://arxiv.org/html/2605.21414v1#S3.F2" target="_blank" rel="noopener">원문 그림</a> · 개인 학습 사본에만 원문 발췌.</figcaption>
</figure>

<figure class="source-figure">
<h4 id="fig.-4-실패-장면-국소-구조를-봐도-예측이-틀릴-수-있음">Fig. 4 · 실패 장면: 국소 구조를 봐도 예측이 틀릴 수 있음</h4>
<p>원문 이미지는 재배포 권리 미확인으로 Git 사본에 저장하지 않았습니다. 아래 링크에서 동일한 패널을 열어 설명과 함께 읽으세요. <a href="https://arxiv.org/html/2605.21414v1#S4.F4" target="_blank" rel="noopener">원문 Figure 바로 열기 ↗</a></p>
<p>빨간 점은 예측한 다음 keypoint를 정면 영상에 투영한 위치다. (a) 냉장고 닫기는 가림 조건에서 성공/실패의 차이를 보여준다. (b) 액자, (c) 쓰레기 쓸기, (d) 물주기는 연속 시점의 예측 위치가 다음 동작에 맞지 않을 수 있음을 보여준다. 성공률 평균만 보지 말고 오검출·가림·상태 변화에서 목표점이 얼마나 튀는지 따로 평가해야 한다.</p>
<figcaption>PointACT · Chen, Pacaud, Schmid · arXiv:2605.21414v1 · Fig. 4 · arXiv perpetual non-exclusive · 재배포 허가 미확인. <a href="https://arxiv.org/html/2605.21414v1#S4.F4" target="_blank" rel="noopener">원문 그림</a> · 개인 학습 사본에만 원문 발췌.</figcaption>
</figure>

<figure class="source-figure">
<h4 id="fig.-6b-실제-ur5-실험-rgb-d-카메라-손끝-도구-물체">Fig. 6(b) · 실제 UR5 실험: RGB-D 카메라, 손끝 도구, 물체</h4>
<p>원문 이미지는 재배포 권리 미확인으로 Git 사본에 저장하지 않았습니다. 아래 링크에서 동일한 패널을 열어 설명과 함께 읽으세요. <a href="https://arxiv.org/html/2605.21414v1#S5.F6.sf2" target="_blank" rel="noopener">원문 Figure 바로 열기 ↗</a></p>
<p>실험 사진의 UR5 6축 팔, RG6 그리퍼, 고정 Orbbec Femto Mega RGB-D 센서와 탁상 물체를 보자. 약 1m×1m 작업공간이며 입력은 RGB·깊이 점군·8D 손끝 상태, 행동은 다음 keypoint의 8D 절대 손끝 자세로 정했다. 이 사진은 로봇팔과 관측 배치 증거이지 고정 산업 LiDAR와 중장비 실행 성능의 증거는 아니다.</p>
<figcaption>PointACT · Chen, Pacaud, Schmid · arXiv:2605.21414v1 · Fig. 6(b) · arXiv perpetual non-exclusive · 재배포 허가 미확인. <a href="https://arxiv.org/html/2605.21414v1#S5.F6.sf2" target="_blank" rel="noopener">원문 그림</a> · 개인 학습 사본에만 원문 발췌.</figcaption>
</figure>

<figure class="source-figure result-chart">
<h4 id="table-ii-rlbench-10-task-시뮬레이션">Table II · RLBench 10-task 시뮬레이션</h4>
<p>평균 성공률 (%)</p>
<h5 id="episodestask-재현-비교">100 episodes/task 재현 비교</h5>
<div class="result-row">
<span>EO1</span>
<div class="result-track">
<em></em>
</div>
<strong>73.2</strong>
</div>
<div class="result-row">
<span>ACT3D</span>
<div class="result-track">
<em></em>
</div>
<strong>64.5</strong>
</div>
<div class="result-row">
<span>PointACT</span>
<div class="result-track">
<em></em>
</div>
<strong>82.3</strong>
</div>
<p>세 방법은 저자 실험 100회/태스크. 다른 비교법은 20회/태스크 타 논문 수치여서 이 그래프에서는 제외했다. PointACT가 EO1보다 +9.1%p이지만 sweep to dustpan은 59% vs EO1 95%로 역전된다.</p>
<figcaption>원문 수치를 새 그래프로 재구성 · <a href="https://arxiv.org/html/2605.21414v1#S4.T2" target="_blank" rel="noopener">원문 표/그래프</a></figcaption>
</figure>

<figure class="source-figure result-chart">
<h4 id="table-vivii-실제-로봇팔">Table VI/VII · 실제 로봇팔</h4>
<p>완전 성공 횟수 (%) · 각 10회</p>
<h5 id="so-100-양말-넣기">SO-100 양말 넣기</h5>
<div class="result-row">
<span>π0</span>
<div class="result-track">
<em></em>
</div>
<strong>20</strong>
</div>
<div class="result-row">
<span>GR00T-N1.5</span>
<div class="result-track">
<em></em>
</div>
<strong>50</strong>
</div>
<div class="result-row">
<span>PointACT</span>
<div class="result-track">
<em></em>
</div>
<strong>90</strong>
</div>
<h5 id="ur5-서랍-닫기">UR5 서랍 닫기</h5>
<div class="result-row">
<span>π0</span>
<div class="result-track">
<em></em>
</div>
<strong>90</strong>
</div>
<div class="result-row">
<span>GR00T-N1.5</span>
<div class="result-track">
<em></em>
</div>
<strong>90</strong>
</div>
<div class="result-row">
<span>3DLotus</span>
<div class="result-track">
<em></em>
</div>
<strong>20</strong>
</div>
<div class="result-row">
<span>PointACT</span>
<div class="result-track">
<em></em>
</div>
<strong>70</strong>
</div>
<h5 id="ur5-두-과일-배치">UR5 두 과일 배치</h5>
<div class="result-row">
<span>π0</span>
<div class="result-track">
<em></em>
</div>
<strong>0</strong>
</div>
<div class="result-row">
<span>GR00T-N1.5</span>
<div class="result-track">
<em></em>
</div>
<strong>0</strong>
</div>
<div class="result-row">
<span>3DLotus</span>
<div class="result-track">
<em></em>
</div>
<strong>0</strong>
</div>
<div class="result-row">
<span>PointACT</span>
<div class="result-track">
<em></em>
</div>
<strong>40</strong>
</div>
<p>Table VI 및 VII의 완전 성공 횟수만 이용하여 10회 대비 %로 재구성. 괄호 부분점수는 포함하지 않았다. 10회는 작고 UR5는 서랍 닫기에서 열세다. 실환경 검증 기준을 따로 설정해야 한다.</p>
<figcaption>원문 수치를 새 그래프로 재구성 · <a href="https://arxiv.org/html/2605.21414v1#S5.T6" target="_blank" rel="noopener">원문 표/그래프</a> · <a href="https://arxiv.org/html/2605.21414v1#S5.T7" target="_blank" rel="noopener">추가 원문 표</a></figcaption>
</figure>

</div>

### 인코더와 뭐가 다른가?

인코더가 장면을 읽어 숫자로 정리한다면, PointACT는 그 특징을 **행동을 만드는 과정에 반복해서 참고**한다. 사진·지시에서 얻은 정보와 깊이 카메라에서 만든 점군을 함께 활용한다. 어떤 실험에서는 다음 관절 위치들을, 다른 실험에서는 손끝이 갈 다음 자세를 낸다.

### 논문이 실제로 보여준 것

LIBERO·RLBench 시뮬뿐 아니라 **SO-100·UR5 실물 로봇팔**도 실험했다. SO-100의 ‘서랍에 양말 넣기’는 PointACT 9/10, π₀ 2/10이었다. 반대로 UR5 ‘서랍 닫기’는 PointACT 7/10, π₀ 9/10이었다. 둘 다 논문의 소규모 탁상 시험으로, 모든 과제를 이기거나 산업용 LiDAR에서 검증된 게 아니다.

<div class="call">

**일반적인 작업대 예시:** ‘작업 장면 전체’와 ‘후보 지점 바로 주변’을 동시에 보는 방식. 처음엔 관절이나 속도 대신 **“A보다 B를 먼저 검토”** 정도의 추천만 만들고 기존 제어기는 그대로 둔다.

</div>

원문: [PointACT §III, §V-A/B, 표 VI–VII](https://arxiv.org/html/2605.21414). 앞선 채팅에서 실물 시험을 빠뜨렸던 부분을 이 자료에 바로잡았다.

<span class="lesson-pill">확인 문제</span> 공간 인코더와 행동 정책을 구분하려면 출력에서 무엇을 보면 될까?

<div class="lesson-details-body">

인코더는 점·영역의 특징을 만든다. 정책은 지시와 현재 상태를 조건으로 다음 행동을 산출한다. 학습된 행동 출력과 기존 설비 명령·실행 권한을 동일시하면 안 된다.

</div>

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="pointworld" class="section lesson-chapter" chapter-label="PointWorld">

<div class="lesson-kicker">

<span class="num">05장</span> PointWorld

</div>

<div class="eyebrow">

04 · 행동 조건부 월드 모델 · Huang 외, CVPR 2026

</div>

## PointWorld: ‘이렇게 하면?’을 미리 돌려본다

<div class="rl-source-mini">

**원전 · PointWorld**  
<a href="https://arxiv.org/pdf/2601.03782v1#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

**연결해서 읽기**<a href="MotionLM.html" class="shelf-inline">MotionLM · 다중 미래 궤적 ↗</a>

<div class="q-core">

<span class="small">핵심 질문</span>행동을 선택하기 전에 그 행동이 장면을 어떻게 바꿀지 예측할 수 있을까?

</div>

컵을 오른쪽으로 밀면 어떤 점은 오른쪽으로 움직이고, 책상 점은 그대로다. 각 점이 얼마나 어디로 움직일지를 화살표로 그린 것이 **3D 포인트 플로우**다.

<figure>

<figcaption>PointWorld의 직관: 후보 행동을 넣으면 컵을 나타내는 점은 움직이고 바닥의 점은 그대로일 수 있다. 설명용 재구성.</figcaption>
</figure>

<div class="source-walkthrough">

### 원문 그림과 실험으로 읽기

원문 Figure 번호를 그대로 두고 입력→중간 모듈→출력을 따라가며 설명한다. 사진·점군·특징 색은 각각 무엇을 보여주는지, 실제로 측정한 지표와 무엇이 다른지 구분한다.

<figure class="source-figure">
<h4 id="fig.-2-행동도-3d-점-흐름으로-표현하는-월드-모델">Fig. 2 · 행동도 3D 점 흐름으로 표현하는 월드 모델</h4>
<p>원문 이미지는 재배포 권리 미확인으로 Git 사본에 저장하지 않았습니다. 아래 링크에서 동일한 패널을 열어 설명과 함께 읽으세요. <a href="https://arxiv.org/html/2601.03782v1#S1.F2" target="_blank" rel="noopener">원문 Figure 바로 열기 ↗</a></p>
<p>왼쪽 위 Joint Actions를 로봇 URDF 기구학으로 변환해 자홍색 Robot Flows를 만든다. RGB-D로 얻은 scene point와 합쳐 동일한 점군 공간을 구성한다. 아래 그림에서 scene 점은 동결 DINOv3 특징, 로봇 점은 시간 임베딩을 더한 뒤 PTv3 backbone을 통과하여 장면 전체의 미래 point flow를 출력한다. 이때 model input은 후보 행동까지 포함한다. 모델이 원하는 관절 명령을 스스로 선택하는 것이 아니며 MPC 같은 계획기가 후보를 비교한다.</p>
<figcaption>PointWorld · Huang 외 · arXiv:2601.03782v1 · Fig. 2 · arXiv perpetual non-exclusive · 재배포 허가 미확인. <a href="https://arxiv.org/html/2601.03782v1#S1.F2" target="_blank" rel="noopener">원문 그림</a> · 개인 학습 사본에만 원문 발췌.</figcaption>
</figure>

<figure class="source-figure">
<h4 id="fig.-6-처음-보지-못한-롤아웃-모델-예측-및-실제-미래">Fig. 6 · 처음 보지 못한 롤아웃: 모델 예측 및 실제 미래</h4>
<p>원문 이미지는 재배포 권리 미확인으로 Git 사본에 저장하지 않았습니다. 아래 링크에서 동일한 패널을 열어 설명과 함께 읽으세요. <a href="https://arxiv.org/html/2601.03782v1#S4.F6" target="_blank" rel="noopener">원문 Figure 바로 열기 ↗</a></p>
<p>각 행의 왼쪽은 입력 사진들, 가운데는 첫/마지막 예측 상태, 오른쪽은 마지막 실제 정답이다. DROID와 BEHAVIOR 데이터의 다양한 장면에서 10단계 point flow를 예측한다. 정답의 초록점은 2D 추적 중 가려져 관측되지 않은 영역이다. 예측이 때로 더 그럴듯해도 정답 자체가 불완전하므로 그 영역은 검증 불가로 남겨야 한다. 그림은 1.5cm 격자 다운샘플 뒤 가독성을 위해 재확대한 시각화이며 그 자체가 정밀 제어 오차 측정은 아니다.</p>
<figcaption>PointWorld · Huang 외 · arXiv:2601.03782v1 · Fig. 6 · arXiv perpetual non-exclusive · 재배포 허가 미확인. <a href="https://arxiv.org/html/2601.03782v1#S4.F6" target="_blank" rel="noopener">원문 그림</a> · 개인 학습 사본에만 원문 발췌.</figcaption>
</figure>

<figure class="source-figure">
<h4 id="fig.-8-그래프-실제-로봇의-작업별-성공률">Fig. 8 (그래프) · 실제 로봇의 작업별 성공률</h4>
<p>원문 이미지는 재배포 권리 미확인으로 Git 사본에 저장하지 않았습니다. 아래 링크에서 동일한 패널을 열어 설명과 함께 읽으세요. <a href="https://arxiv.org/html/2601.03782v1#S5.F8" target="_blank" rel="noopener">원문 Figure 바로 열기 ↗</a></p>
<p>막대 높이는 작업별 성공률이고 밀기(상자 70%, 책 20%), 변형(스카프 80%, 베개 40%), 관절형(전자레인지 30%, 서랍 90%), 도구(먼지털이 60%, 빗자루 60%)의 차이를 보여준다. 수동 물체 마스크와 목표점 지정, 공통 MPC를 사용한 zero-shot 작업이다. 책 밀기처럼 어려운 조건에서 성능이 낮고 작업별 시행 횟수는 이 그림에 명기되지 않으므로 신뢰구간을 계산하지 않는다.</p>
<figcaption>PointWorld · Huang 외 · arXiv:2601.03782v1 · Fig. 8 (그래프) · arXiv perpetual non-exclusive · 재배포 허가 미확인. <a href="https://arxiv.org/html/2601.03782v1#S5.F8" target="_blank" rel="noopener">원문 그림</a> · 개인 학습 사본에만 원문 발췌.</figcaption>
</figure>

<figure class="source-figure">
<h4 id="fig.-8-실물-사진-작업별-로봇의-실행-장면">Fig. 8 (실물 사진) · 작업별 로봇의 실행 장면</h4>
<p>원문 이미지는 재배포 권리 미확인으로 Git 사본에 저장하지 않았습니다. 아래 링크에서 동일한 패널을 열어 설명과 함께 읽으세요. <a href="https://arxiv.org/html/2601.03782v1#S5.F8" target="_blank" rel="noopener">원문 Figure 바로 열기 ↗</a></p>
<p>사진 위쪽은 강체 밀기와 변형 물체, 아래쪽은 문·서랍과 도구 활용 사례다. 화살표는 의도한 움직임의 방향을 보여준다. §5.4에서 MPC는 후보 흐름을 30 step(세 번의 autoregressive forward) 예측하고 수동 지정 비용으로 최적화한다. 단일 네트워크에 학습 데이터만 넣으면 모든 작업이 알아서 되는 end-to-end 정책은 아니다.</p>
<figcaption>PointWorld · Huang 외 · arXiv:2601.03782v1 · Fig. 8 (실물 사진) · arXiv perpetual non-exclusive · 재배포 허가 미확인. <a href="https://arxiv.org/html/2601.03782v1#S5.F8" target="_blank" rel="noopener">원문 그림</a> · 개인 학습 사본에만 원문 발췌.</figcaption>
</figure>

<figure class="source-figure">
<h4 id="fig.-9-데이터와-모델-크기에-따른-이동점-예측-오차">Fig. 9 · 데이터와 모델 크기에 따른 이동점 예측 오차</h4>
<p>원문 이미지는 재배포 권리 미확인으로 Git 사본에 저장하지 않았습니다. 아래 링크에서 동일한 패널을 열어 설명과 함께 읽으세요. <a href="https://arxiv.org/html/2601.03782v1#S5.F9" target="_blank" rel="noopener">원문 Figure 바로 열기 ↗</a></p>
<p>왼쪽 x축은 학습 데이터 비율 5~100%, 오른쪽 x축은 모델 파라미터 50M~1B, y축은 이동점 L2 오차로 작을수록 좋다. 범위 내에서 대체로 감소하지만, 해당 데이터의 예측 오차 개선이며 다른 센서/물성에서의 정확성이나 최악 지연 보장은 아니다. Table 1에서 PTv3 50M 59.6ms→1B 123.65ms처럼 큰 모델은 더 느렸다.</p>
<figcaption>PointWorld · Huang 외 · arXiv:2601.03782v1 · Fig. 9 · arXiv perpetual non-exclusive · 재배포 허가 미확인. <a href="https://arxiv.org/html/2601.03782v1#S5.F9" target="_blank" rel="noopener">원문 그림</a> · 개인 학습 사본에만 원문 발췌.</figcaption>
</figure>

<figure class="source-figure result-chart">
<h4 id="fig.-8-실제-mpc-조작-결과">Fig. 8 · 실제 MPC 조작 결과</h4>
<p>성공률 (%) · 논문 그래프 재구성</p>
<h5 id="밀기">밀기</h5>
<div class="result-row">
<span>Tissue box</span>
<div class="result-track">
<em></em>
</div>
<strong>70</strong>
</div>
<div class="result-row">
<span>Book</span>
<div class="result-track">
<em></em>
</div>
<strong>20</strong>
</div>
<h5 id="변형">변형</h5>
<div class="result-row">
<span>Scarf</span>
<div class="result-track">
<em></em>
</div>
<strong>80</strong>
</div>
<div class="result-row">
<span>Pillow</span>
<div class="result-track">
<em></em>
</div>
<strong>40</strong>
</div>
<h5 id="관절형">관절형</h5>
<div class="result-row">
<span>Microwave</span>
<div class="result-track">
<em></em>
</div>
<strong>30</strong>
</div>
<div class="result-row">
<span>Drawer</span>
<div class="result-track">
<em></em>
</div>
<strong>90</strong>
</div>
<h5 id="도구">도구</h5>
<div class="result-row">
<span>Duster</span>
<div class="result-track">
<em></em>
</div>
<strong>60</strong>
</div>
<div class="result-row">
<span>Broom</span>
<div class="result-track">
<em></em>
</div>
<strong>60</strong>
</div>
<p>수동 마스크/목표점과 학습된 월드 모델 + MPC가 결합한 실험. 시행 횟수가 그림에 명시되지 않아 불확실성을 계량하지 않음.</p>
<figcaption>원문 수치를 새 그래프로 재구성 · <a href="https://arxiv.org/html/2601.03782v1#S5.F8" target="_blank" rel="noopener">원문 표/그래프</a></figcaption>
</figure>

<figure class="source-figure result-chart">
<h4 id="table-1-ptv3의-크기와-추론-시간">Table 1 · PTv3의 크기와 추론 시간</h4>
<p>latency (ms) · 작을수록 빠름</p>
<h5 id="backbone-비교">backbone 비교</h5>
<div class="result-row">
<span>PTv3-50M</span>
<div class="result-track">
<em></em>
</div>
<strong>59.6</strong>
</div>
<div class="result-row">
<span>PTv3-132M</span>
<div class="result-track">
<em></em>
</div>
<strong>69.6</strong>
</div>
<div class="result-row">
<span>PTv3-411M</span>
<div class="result-track">
<em></em>
</div>
<strong>102.47</strong>
</div>
<div class="result-row">
<span>PTv3-1B</span>
<div class="result-track">
<em></em>
</div>
<strong>123.65</strong>
</div>
<p>모델 forward latency 비교. end-to-end MPC·센서·구동 시간은 포함한다고 볼 수 없다. 이동점 L2 오차의 해당 표 값은 같은 순서로 0.0331, 0.0324, 0.0315, 0.0312. 지연-정확도 교환관계를 별도로 확인해야 한다.</p>
<figcaption>원문 수치를 새 그래프로 재구성 · <a href="https://arxiv.org/html/2601.03782v1#S5.T1" target="_blank" rel="noopener">원문 표/그래프</a></figcaption>
</figure>

</div>

### 무엇을 넣고 무엇이 나오나?

**현재 3D 장면 + 로봇이 움직일 후보**를 넣으면, 앞으로 장면의 점들이 어떻게 움직일지 예측한다. 로봇 쪽 행동도 그리퍼 위 점들이 어떻게 움직이는지로 표현한다. **‘PointACT가 무엇을 할지 만들고, PointWorld는 그 행동을 했을 때 뭘 볼지 예측한다’**고 기억하면 된다.

### 예측을 어떻게 행동에 쓰나?

여러 후보를 넣어 보고 목표에 가까워질 것 같은 후보를 고른 다음, 실제로 움직여 다시 관측한다. 이것이 논문에서 사용한 **MPC(모델 예측 제어)**의 큰 그림이다. 예측기와 선택기는 다른 역할이다. 저자들은 실데이터와 시뮬레이션을 섞어 학습했고 RGB-D 기반 실물 로봇으로 밀기·물체 조작 등을 보여줬다. 산업용 센서 실증은 아니다.

<div class="call">

**일반적인 작업대 예시:** 간단한 물체 이동 모델로 ‘이 행동을 하면 물체가 목표 쪽으로 이동할까?’를 예측하는 예를 생각해 본다. 관측이 부족하거나 허용 범위가 확인되지 않으면 **예측이 좋아 보여도 보류**한다. 논문의 가중치를 바로 이식하는 것보다 이 구조가 현실적이다.

</div>

원문: [PointWorld §3 및 §5.4](https://arxiv.org/html/2601.03782) · [저자 프로젝트와 실험 영상](https://point-world.github.io/). 아래 그림은 설명용이며, 실제 점군이나 예측 결과가 아니다.

<span class="lesson-pill">확인 문제</span> 현재 관측에서 컵이 오른쪽으로 이동할 수 있다고 모델이 예측했다면, 그 행동이 반드시 안전하다는 뜻일까?

<div class="lesson-details-body">

아니다. 예측이 그럴듯해도 관측 누락, 동역학 차이, 금지 구역 등은 별도 검증한다. 예측 결과는 후보 검토 근거이지 실행 허가가 아니다.

</div>

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="compare" class="section lesson-chapter" chapter-label="모델 비교">

<div class="lesson-kicker">

<span class="num">06장</span> 모델 비교

</div>

<div class="eyebrow">

비교 · 같은 장면, 다른 질문

</div>

## 가상의 작업 장면에서 네 모델에 물으면

**연결해서 읽기**<a href="Placement.html#concepts" class="shelf-inline">안정적인 물체 배치 · 논문 10편 ↗</a>

<div class="q-core">

<span class="small">핵심 질문</span>같은 장면을 네 모델에 넣으면 서로 다른 어떤 정보를 받을까?

</div>

예시 상황: 로봇팔이 원래 배치 지점 A를 가리고, B 주변의 물체 표면은 보인다. 다음 예시는 네 논문의 원리를 빌린 것으로, 논문에서 이 가상 작업대에 직접 적용했다는 의미는 아니다.

<div class="lesson-table">

| 모델           | 질문                                                       | 답의 형태                                        |
|----------------|------------------------------------------------------------|--------------------------------------------------|
| **Utonia**     | 센서 점이 성겨져도 B 주변 모양을 알아볼 수 있을까?         | 각 점·영역의 특징 벡터                           |
| **Concerto**   | 사진과 함께 배운 정보가 B의 표면·경계를 읽는 데 도움 될까? | 같은 종류의 특징 벡터. 무엇을 배워 왔는지가 다름 |
| **PointACT**   | 이 작업을 하려면 로봇을 다음에 어디로 움직일까?            | 논문에서는 로봇팔의 다음 움직임                  |
| **PointWorld** | B 쪽으로 움직인다면 장면과 물체가 어떻게 움직일까?         | 행동을 가정했을 때의 미래 3D 점 이동             |

</div>

### 헷갈리기 쉬운 말 네 개

- **점군**은 센서가 읽은 3D 점의 집합. 원시 XYZ는 ‘어디에 점이 찍혔나’를 알려준다.
- **백본 / 헤드:** 백본이 여러 일에 쓸 공간 특징을 만들고, 헤드가 그것을 이번 일의 답(예: 후보 순위)으로 바꾼다.
- **VLM / VLA:** VLM은 시각과 언어를 다룬다. VLA는 시각·지시를 바탕으로 행동을 출력하도록 학습한다.
- **월드 모델:** 지금 상태와 행동 후보를 받으면 ‘다음 상태’를 예측한다. 정책처럼 정답 행동을 곧장 출력하는 모델과 역할이 다르다.

<div class="call">

**한 문장 요약:** Utonia·Concerto는 **눈**, PointACT는 **움직임을 만드는 쪽**, PointWorld는 **움직이기 전의 예행연습**이다.

</div>

<span class="lesson-pill">확인 문제</span> 현재 점군에서 가려진 곳을 보고 모델이 확신에 찬 후보를 낸다면?

<div class="lesson-details-body">

직접 관측 증거가 부족한 영역은 확인되지 않았다고 표시한다. 후보 평가와 독립 기하 검증, 보류를 분리해 기록한다.

</div>

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

<div id="apply" class="section lesson-chapter" chapter-label="적용과 검증">

<div class="lesson-kicker">

<span class="num">07장</span> 적용과 검증

</div>

<div class="eyebrow">

적용 · 처음에 검증할 것

</div>

## 로봇 시스템: 제안과 실행을 구분하기

<div class="q-core">

<span class="small">핵심 질문</span>어떤 작은 실험부터 시작하면 모델 추천을 제어권과 분리할 수 있을까?

</div>

네 가지를 한꺼번에 붙일 필요는 없다. **점군 특징이 더 나은 공간 판단을 만드는지** 먼저 따로 검증해야, 모델을 붙여서 좋아진 이유를 알 수 있다.

<figure>
<div class="flow">
<div>
<strong>점군을 읽는다</strong><span>특징 + 관측 가능 여부</span>
</div>
<div>
<strong>후보를 추천한다</strong><span>기하·권한 조건 검토</span>
</div>
<div>
<strong>기존 제어에 맡긴다</strong><span>승인 범위 밖이면 보류</span>
</div>
</div>
<figcaption>그림가이드의 설명용 모식도를 다시 구성했습니다.</figcaption>
</figure>

### 1. 선택지는 그대로 두고 보는 눈만 바꾼다

같은 녹화 장면과 후보 지점을 사용한다. ① 높이맵·기하 규칙 ② 사전학습 없는 같은 구조 ③ Utonia 동결 + 작은 후보 순위 모델을 비교한다. 여력이 생기면 Concerto 실외 체크포인트를 추가한다. ‘동결’은 백본은 그대로 두고 작은 판독기만 배우게 한다는 뜻이다.

### 2. 정답률보다 ‘잘못된 추천’도 따로 센다

서로 다른 장면에 시험해보자. **같은 비율로 추천하도록 맞췄을 때 잘못 추천한 비율**, A가 가려졌을 때 제대로 보류한 횟수, 입력 변환을 포함한 처리 지연을 본다. 이 시험은 녹화/시뮬레이터에서 하고 실제 설비에는 지령을 보내지 않는다.

### 3. 예측은 다음 실험으로 둔다

후보를 보는 데는 성공하지만 ‘물체가 어떻게 이동할지’가 병목이면 PointWorld의 구조를 참고한다. **후보 행동별 미래 물체 궤적**을 물리 모델과 비교하고, 그 예측이 있어야만 좋아지는 판단이 실제로 있는지 본다.

<div class="call">

**로봇 연구와 연결:** 어느 모델을 쓰든 위쪽으로 넘기는 것은 ‘후보 위치 · 관측 근거 · 유효 시각 · 보류 사유’. 다른 설비로 갈 때 모델이나 센서를 바꿔도 이 형식을 유지할 수 있는지가 핵심이다.

</div>

실험 예시는 공개·합성 데이터에 한정한다. 공개 모델을 반입할 때는 코드와 가중치의 조건을 별도로 확인한다. [Pointcept 배포 조건](https://github.com/Pointcept/PointTransformerV3/blob/main/NOTICE).

<a href="#top" class="lesson-top">↑ 목차로 돌아가기</a>

</div>

</div>

<div id="sourceZoom" role="dialog" aria-label="원문 그림 확대" style="display:none;position:fixed;inset:0;z-index:9999;background:#172a3cde;overflow:auto;padding:16px">

</div>

<div id="shelf-tech-lab" class="section">

<div class="ey">

TECHNICAL LAB · 계산을 직접 따라가기

</div>

## 점군 전역 평균이 형상을 완전히 표현하지 못하는 이유

<div class="math">

μ = (1/N)Σᵢ pᵢ, σ² = (1/N)Σᵢ(pᵢ−μ)²

</div>

pᵢ: 점의 1차원 좌표(설명용) · μ: 중심 · σ²: 점의 분산. 두 점 \[−a,+a\]의 중심은 항상 0이지만 간격은 변한다. 실제 3D 인코더는 이 예보다 복잡한 이웃/위치 특징을 학습한다.

대칭점의 거리 규모 a · <span id="shelf-lab-value">1</span>

<div id="shelf-lab-output" class="lab-output" aria-live="polite">

</div>

의사코드 · 계산과 검증 절차

    1. 슬라이더에서 합성 입력 v를 읽는다.
    2. 위 수식과 고정된 정의로 결과를 계산한다.
    3. 입력을 바꿔 어떤 항이 변하고 어떤 항이 고정되는지 확인한다.

실제 학습 모델을 호출하지 않는 교육용 수치 계산이다.

수식·입력·결과는 원리를 설명하기 위한 합성 예제이며 논문 성능이나 실제 장치의 동작을 재현하지 않는다.

</div>

**다음에 연결해서 읽을 자료**<a href="VLM-02.html" class="shelf-inline">VLM 02 · 이미지 인코더와 공간 정보 ↗</a><a href="Agentic-GS.html" class="shelf-inline">Agentic GS · 가우시안 스플래팅 ↗</a><a href="Placement.html" class="shelf-inline">안정적인 물체 배치 · 논문 10편 ↗</a><a href="MotionLM.html" class="shelf-inline">MotionLM · 다중 미래 궤적 ↗</a>

<div class="shelf-copyright">

공개 연구 기반 교육자료. 논문의 원문 도판(허가된 CC BY 4.0)은 본문에 출처·변경 사항을 표시했으며 [라이선스 원문](https://creativecommons.org/licenses/by/4.0/)을 따른다. 원문과 자체 재구성 도식 및 가상 예제는 구별된다. 해당 자료는 실제 산업 프로젝트의 구현·실험 결과가 아니다.  
[연구 서재 홈](../index.html)

</div>
