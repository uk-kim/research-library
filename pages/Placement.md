# 안정적인 물체 배치 · 논문 10편

[HTML 교재](Placement.html) · [연구 서재](../index.html)

<div id="rl-overview">

<div class="rl-kicker">

RESEARCH NOTES · 판단·행동·미래 예측 · ALPAMAYO-STYLE

</div>

# 안정적인 물체 배치 · 논문 10편

2026-12-23 · 그림 중심 읽기 / 수식과 의사코드 / 상세 모드

<div class="rl-question">

핵심 질문 · 공간에 놓기 적합한 자세 후보와 실제 안정성·접촉·공간 간섭은 어떻게 구분할까?

</div>

## 01 · 원전부터 확인하기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Visual Stability Prediction and Its Application to Manipulation**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/1609.04861#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#p1)

</div>

</div>

<div class="rl-paper-card rl-hascover">

<a href="https://proceedings.mlr.press/v164/cheng22a.html" class="rl-cover-link" target="_blank" rel="noopener"></a>

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Learning to Regrasp by Learning to Place**

원문 PDF 첫 페이지 · CC BY 4.0 · 크기/압축 조정

<a href="https://proceedings.mlr.press/v164/cheng22a.html" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">라이선스</a> · [본문 해설 ↓](#p2)

</div>

</div>

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**Stable Object Placement Planning from Contact Point Robustness**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2410.12483#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#p3)

</div>

</div>

</div>

나머지 원전 2편 보기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**AnyPlace**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2502.04531#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#p4)

</div>

</div>

<div class="rl-paper-card rl-hascover">

<a href="https://arxiv.org/pdf/2303.12700v2#page=1" class="rl-cover-link" target="_blank" rel="noopener"></a>

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**ReorientDiff**

원문 PDF 첫 페이지 · CC BY 4.0 · 크기/압축 조정

<a href="https://arxiv.org/pdf/2303.12700v2#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">라이선스</a> · [본문 해설 ↓](#follow-reorient)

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

Cheng, Mo & Shao (CoRL 2021; PMLR 2022) · 원문 · 학회 게재본 · CC BY 4.0 · 크기 조정

원문과 비교하며 각 모듈의 연결 순서를 읽는다. 공식 그림·출처·실험의 상세 해설은 아래 본문을 참조.

</div>

</div>

<div class="rl-flow" aria-label="설명용 데이터 흐름">

<div>

**Scene + Object**<span class="small">점군/메시</span>

</div>

<div>

**Pose T∈SE(3)**<span class="small">위치+회전 후보</span>

</div>

<div>

**Geometry / score**<span class="small">거리·접촉·안정</span>

</div>

<div>

**독립 평가**<span class="small">실행 여부 확인</span>

</div>

</div>

설명용 구조도. 실제 논문 파라미터·입력 조건·학습 방법은 각 원문과 본문을 참고한다.

## 03 · 기술 심화 \| 수식과 텐서 흐름

<div class="rl-equation" role="math">

x_i=R p_i+t, d(x_i)=SDF_env(x_i), T=(R,t)∈SE(3)

</div>

p_i  
물체 좌표계의 표면점.

R∈SO(3)  
회전 행렬; RᵀR=I, det(R)=1.

t  
세계좌표계 이동 벡터(3×1).

d  
환경 표면까지의 signed distance. 부호 관례를 명시한다.

score  
논문마다 출력 의미가 다름. Learning to Regrasp의 Stable/In Contact/Contact Points는 역할과 학습 목적 구분.

계산 예시 · 의사코드 자세히

p=\[1,0,0\] m, z축 90° 회전 R, t=\[0,2,0\] m이면 x=\[0,3,0\] m. 기하 거리값이 양수인 후보라고 해서 낙하·전도·접촉력 조건까지 해결된 것은 아니다.

    for pose in proposed_poses:
        points = transform(object_points, pose.R, pose.t)
        signed_distances = environment_sdf(points)
        geometry_ok = evaluate_visibility_and_clearance(signed_distances)
        stability_score = learned_score(scene, pose)  # if applicable
        report_separately(geometry_ok, stability_score)

입출력 및 계산 흐름을 설명하기 위한 의사코드이며 모델 전체의 실제 구현 또는 검증 결과가 아니다.

<div class="rl-caution">

**헷갈리기 쉬운 핵심**  
정적 거리는 접촉이나 침투를 판단하는 단서다. 안정성, 접근 경로, 물리적 정착을 독립적으로 평가해야 하며 논문마다 실험 가정이 다르다. 연구 고유 미발표 설계는 공개하지 않는다.

</div>

관련 개념: [점군에서 행동으로](PointCloud.html) · [VLM 03 · 시각·언어 연결과 토큰 압축](VLM-03.html) · [시각에서 행동까지 · 8시간 워크북](Vision-to-Action-8h.html)

[본문으로 이어서 읽기 ↓](#concepts)

</div>

<div class="rl-reading-divider">

DETAILED PAPER WALKTHROUGH · 원문 그림, 방법, 실험과 해석

</div>

<div class="shelf-bar">

[← 연구 서재](../index.html)판단·행동·미래 예측 · 2026-12-23

<div>

[기술 실습 ↓](#shelf-tech-lab) · [연관 교재 ↓](#shelf-related-end)

</div>

</div>

<div role="main">

<div>

<span class="kicker">SPATIAL INTELLIGENCE · SPECIAL STUDY · 2026.12.23 · VISUAL EDITION · 후속 6편 증보</span>

# 물체를 어디에, 어떻게 안정적으로 놓을 것인가?

**연구 세미나 · 2026.12.23 \| Physical Understanding → Spatial Affordance → Placement Planning**

이 자료는 지정 논문 1편과 후속 대표 연구 3편을 연결해, 공간에 물체를 넣거나 내려놓기 전에 그 위치가 적절한지 판단하는 모델을 설계하는 데 초점을 둔다. 논문 결과와 설명용 가상 예제, 설명용 예시을 구분했다.

<div class="fig-read">

**개정판 · 논문 그림 중심 세미나**

네 논문의 실제 아키텍처, 실물 장면, 정성·정량 결과를 그림 번호별로 연결했습니다. 그림을 눌러 확대하고, 각 그림 바로 아래 해설을 따라 읽으세요. 수치 그래프의 재구성과 원문 이미지를 구분했습니다. 저장소용 사본은 재사용 권리가 확인된 게재본 핵심 그림만 내장하고 나머지는 원문 링크로 제공합니다.

</div>

<div class="fig-read">

**증보판 · 2026-12-23**

앞선 4편과 오늘 토론을 유지하고, [후속 6편](#followup-studies) (RPDiff, TAX-DPD, ReorientDiff, NSM, ContactSDF, Causal Diffusion Planner) 및 [미분 가능한 스코어와 World Model 통합 가설](#discussion-extension)을 추가했습니다.

</div>

</div>

<div id="sec-opening" class="section">

## 00 · 왜 이 네 편인가?

> **한 편만 읽는다면 AnyPlace(2025).** 전체 장면의 위치 탐색과 국소 점군의 정밀 배치 문제를 분리한다. 다만 실제 안정성을 보장하려면 Contact Point Robustness의 물리 검증 관점이 반드시 필요하다.

단순 객체 검출은 “어디에 물체가 있는가?”에 답한다. 이 연구는 “아직 물체가 없는 위치에 그것을 놓았을 때 어떤 일이 생기는가?”에 답해야 한다. 이는 **가상의 미래 배치에 대한 판단(counterfactual)** 문제다. 최종 위치가 비어 있어도 접근 중 부딪히거나, 내려놓은 이후 굴러가거나, 주변 구조물이 무너질 수 있다.

<div class="scroll">

| 선정 논문                                                                                                                                                  | 연구의 역할           | 채택 이유                                                            |
|------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|----------------------------------------------------------------------|
| [Visual Stability Prediction and Its Application to Manipulation](https://arxiv.org/abs/1609.04861), Li et al., 2016 preprint / AAAI Spring Symposium 2017 | 후보 평가             | 놓기 전 합성 영상으로 안정/불안정을 예측하는 원형                    |
| [Learning to Regrasp by Learning to Place](https://proceedings.mlr.press/v164/cheng22a.html), Cheng et al., CoRL 2021 / proceedings 2022                   | 후보 생성·평가        | 부분 점군에서 물체와 지지 환경의 상대적인 6D 배치 후보를 직접 예측   |
| [Stable Object Placement Planning from Contact Point Robustness](https://arxiv.org/html/2410.12483), Nadeau & Kelly, IEEE T-RO 2025                        | 물리적 후보 탐색·검증 | 접촉·마찰·무게중심을 고려해 실제 안정한 자세를 찾는 방법             |
| [AnyPlace](https://proceedings.mlr.press/v305/zhao25b.html), Zhao et al., CoRL 2025                                                                        | 거친 위치 → 정밀 자세 | VLM으로 복수의 위치 후보, 점군 모델로 정밀 상대 변환, 삽입·적층·걸기 |

</div>

<figure>
<div class="flow">
<div class="flowbox s2">
<span class="stepnum">01</span><strong>후보 위치 평가</strong><span>놓았을 때 안정할까? · Li</span>
</div>
<div class="flowbox s1">
<span class="stepnum">02</span><strong>점군 기반 후보 생성</strong><span>가능한 자세가 여러 개인가? · Cheng</span>
</div>
<div class="flowbox s0">
<span class="stepnum">03</span><strong>물리 평형 검증</strong><span>접촉과 지지 조건이 충분할까? · Nadeau</span>
</div>
<div class="flowbox s2">
<span class="stepnum">04</span><strong>거친 위치 → 정밀 자세</strong><span>어디에, 어떻게 놓을까? · AnyPlace</span>
</div>
</div>
<figcaption>개념 지도 · 논문 4편의 서로 다른 역할. 순서대로 결합한 실증 모델이 아님.</figcaption>
</figure>

네 편은 성능 순위가 아니라 **서로 다른 문제를 담당하는 모듈**로 선정했다. 학습형 모델 3편과 수학·물리 기반 방법 1편을 함께 보는 이유는, 학습의 일반화와 물리적 설명 가능성을 동시에 얻기 위해서다. 공간이 비었는지, 실제 설치가 가능한지, 놓은 뒤 안정한지는 별개다.

</div>

<div id="sec-concepts" class="section">

## 01 · 먼저 알아둘 개념: 위치와 자세, 공간과 안정성

**연결해서 읽기**<a href="PointCloud.html#pc-start" class="shelf-inline">점군에서 행동으로 ↗</a>

**Pose**는 좌표만이 아니라 물체의 방향까지 말한다. 6-DoF는 x,y,z 이동 3개 + roll,pitch,yaw 회전 자유도 3개이다. 같은 중심점이어도 방향이 바뀌면 간섭·접촉 조건이 달라진다. 원통형 물체는 정합에는 회전 대칭이 존재할 수 있지만, 굴림 여부와 접근 방향은 물리적으로 중요하다.

<figure>

<figcaption>설명용 평면도. 점선은 오차·여유 개념을 나타낸다. 실제 측정값 아님. 최종 물체 외곽뿐 아니라 이동 중 공구 외곽, 접근·이탈까지 확인한다.</figcaption>
</figure>

<div class="scroll">

| 질문                       | 입력·검사                                  | 실패 사례                             |
|----------------------------|--------------------------------------------|---------------------------------------|
| ① 공간이 충분한가?         | 점군/occupancy, 물체 3D 외형, 주변 간격    | 비어 보이지만 관측되지 않은 영역      |
| ② 최종 자세가 가능한가?    | 물체 형상 변환, 충돌 검사, 허용 접촉       | 모서리가 주변 물체와 겹침             |
| ③ 놓은 뒤 안정한가?        | 지지면, 질량·무게중심, 접촉 법선·마찰      | 충분한 공간에도 굴러가거나 전도       |
| ④ 실제 접근할 수 있는가?   | 전체 경로, 물체·그리퍼/설비의 swept volume | 끝점은 안전하지만 중간에 충돌         |
| ⑤ 결과를 확인할 수 있는가? | 새로운 센서 취득, 실제 위치·자세·정지 여부 | 모델의 계획과 실제 물체 위치가 달라짐 |

</div>

### 가상 숫자 사례: 크기가 맞는 것과 여유가 충분한 것은 다르다

80×50 mm 직육면체를 중앙에 놓되 회전이 제한된 상황을 가정한다. A 공간 100×70 mm, B 공간 120×90 mm. 명목상 한쪽 여유는 각각 10, 20 mm이다. 예시로 센서/정합·제어 오차의 보수적 합 7 mm와 별도 여유 5 mm가 필요하다면, A는 10−12=−2 mm로 거절, B는 20−12=8 mm로 기하 후보가 된다. 실제 오차·여유 기준은 설비별 독립 계측과 위험 분석으로 결정해야 한다.

또 다른 단면 예: 80 mm 물체와 90 mm 입구는 한쪽 5 mm 여유가 있지만, 파지한 상태의 공구 포함 외곽이 100 mm라면 지정된 직선 접근은 불가능하다. 외곽이 80 mm여도 ±6 mm 횡방향 오차를 허용해야 한다면 보장할 수 없다. 이 결과가 다른 파지 방식이나 경로까지 불가능하다는 뜻은 아니다. 풀어놓은 뒤 공구가 안전하게 빠져나올 수 있는지도 확인해야 한다.

B가 합격한 것은 **기하 조건의 일부**뿐이다. 바닥이 받쳐 주는지, 경로가 확보되는지, 관측이 충분한지 확인하기 전에는 실행하지 않는다. 미관측(voxel unknown)을 free로 간주하지 말 것.

상세 내용: 좌표 변환과 판단 대상

물체의 점 q가 물체 좌표계에 있을 때 후보 자세는 q′ = Rq + t 로 세계 좌표에 나타낼 수 있다. 장면 점군 P_scene에서 서로 다른 후보 T_i=(R_i,t_i)에 대해 물체 점군을 변환하고, 점유·여유·접촉을 평가한다. 물체 모델을 보지 못한 뒷면까지 복원했다고 가정하면 위험하다. 등록 오차·물체 모델 오차·미관측 영역은 별도로 표시한다.

형상 겹침 검사에는 점군의 거리만으로 부족할 수 있다. 빈 셀의 관측 여부, 표면 뒤쪽의 실제 체적, 공구/운반장치의 부피까지 고려한 occupancy/mesh나 보수적 형상 모델을 써야 한다.

</div>

<div id="sec-p1" class="section">

## 02 · Visual Stability Prediction: 놓기 전 모습으로 미래를 판단

<div class="rl-source-mini">

**원전 · Visual Stability Prediction and Its Application to Manipulation**  
<a href="https://arxiv.org/pdf/1609.04861#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

**Wenbin Li, Aleš Leonardis, Mario Fritz · arXiv v2 2016 · AAAI 2017 Spring Symposium.** [원문 PDF (Fig. 2, 4, 6, Table II, VI)](https://arxiv.org/pdf/1609.04861) · [저자 연구소 출판 목록](https://www.mpi-inf.mpg.de/departments/computer-vision-and-machine-learning/people/alumni-and-former-members/wenbin-li)

### 핵심 질문: 사진만 보고 탑이 무너질지 알 수 있을까?

사람이 나무 블록 탑을 보고 위험한 위치를 느끼는 것처럼, CNN이 지지와 돌출의 패턴을 배울 수 있는지 실험했다. **실행 시 물리 엔진을 돌리지 않고**, 시뮬레이션을 교사로 사용해 분류 모델을 얻는다.

<div class="paper-gallery">

원문 그림으로 읽는 논문 · Figure walkthrough

<figure class="paper-evidence">
<h4 id="fig.-1-먼저-볼-장면-후보를-예측하고-실제-적층">Fig. 1 · 먼저 볼 장면: 후보를 예측하고 실제 적층</h4>
<div class="orig-link">
<a href="https://arxiv.org/pdf/1609.04861v2#page=1">원문 Fig. 1 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>위쪽 네 장은 서로 다른 블록 위치의 안정/불안정 예측이다. 초록 표시 후보를 고른 뒤 아래 Baxter 사진처럼 실제로 블록을 놓는다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>이 논문은 물체를 어느 좌표에 둘지 직접 회귀하지 않는다. 이미 만들어 둔 후보 이미지를 분류해 실행 대상으로 고르는 구조다.</p>
</div>
<figcaption><a href="https://arxiv.org/pdf/1609.04861v2#page=1">Li et al. (2016 arXiv v2) · 원문</a> · arXiv v2: 원문 발췌, 개인 학습·비평용. 재배포 권리 미확인.</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-2-학습과-추론의-경계">Fig. 2 · 학습과 추론의 경계</h4>
<div class="orig-link">
<a href="https://arxiv.org/pdf/1609.04861v2#page=3">원문 Fig. 2 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>위의 Training 영역에서 하나의 합성 장면이 두 갈래로 간다. Physics Engine은 안정성 정답을 만들고 Rendering Engine은 사진을 만든다. 두 정보를 합쳐 분류기를 학습한다. 아래 Test에서는 렌더링된 이미지만 분류기로 넣는다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>추론마다 물리 엔진을 실행하지 않는 것이 핵심. 하지만 학습 시 시뮬레이터의 물성·장면 가정에 의존한다.</p>
</div>
<figcaption><a href="https://arxiv.org/pdf/1609.04861v2#page=3">Li et al. (2016 arXiv v2) · 원문</a> · arXiv v2: 원문 발췌, 개인 학습·비평용. 재배포 권리 미확인.</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="table-i-데이터가-왜-어려워지는가">Table I · 데이터가 왜 어려워지는가</h4>
<div class="orig-link">
<a href="https://arxiv.org/pdf/1609.04861v2#page=4">원문 Table I 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>(a)~(d) 블록 4·6·10·14개, (e)~(f) 단층/다층, (g)~(h) 동일/가변 크기다. 블록이 서로 가려지는 다층에서 실제 지지관계가 이미지 한 장으로 모호해진다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>형상 다양성과 센서가 보지 못하는 접촉부를 독립적으로 시험해야 한다. 단순 블록 데이터 결과를 임의 물체에 일반화하면 안 된다.</p>
</div>
<figcaption><a href="https://arxiv.org/pdf/1609.04861v2#page=4">Li et al. (2016 arXiv v2) · 원문</a> · arXiv v2: 원문 발췌, 개인 학습·비평용. 재배포 권리 미확인.</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-3-cnn과-cam-모델이-주목한-영역">Fig. 3 · CNN과 CAM: 모델이 주목한 영역</h4>
<div class="orig-link">
<a href="https://arxiv.org/pdf/1609.04861v2#page=6">원문 Fig. 3 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>왼쪽은 사진→VGG 계열 합성곱 특징맵→GAP(공간 평균)→안정/불안정 분류. 오른쪽 열들은 입력 블록 그림, CAM 열지도, 시뮬레이션 상의 초기/후속 움직임을 대비한다. 밝은 영역은 분류에 기여한 위치를 나타낸다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>CAM은 접촉력이나 안전 여유를 계산한 값이 아니다. 일부 실패 사례가 존재하므로 열지도를 인과 근거로 쓰면 안 된다.</p>
</div>
<figcaption><a href="https://arxiv.org/pdf/1609.04861v2#page=6">Li et al. (2016 arXiv v2) · 원문</a> · arXiv v2: 원문 발췌, 개인 학습·비평용. 재배포 권리 미확인.</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-6-실제-후보-만드는-과정">Fig. 6 · 실제 후보 만드는 과정</h4>
<div class="orig-link">
<a href="https://arxiv.org/pdf/1609.04861v2#page=7">원문 Fig. 6 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>윗부분에서 배경 차분으로 구조물 실루엣을 얻고 놓을 수평면을 찾는다. 아래 흑백 이미지 5개 세로 방향과 9개 가로 방향의 후보를 생성한다. 후보마다 분류기 예측 후 검증한다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>스스로 장면의 모든 6D 자세를 찾는 기술은 아님. 가려진 공간과 끼워넣기 경로를 별도로 검사해야 한다.</p>
</div>
<figcaption><a href="https://arxiv.org/pdf/1609.04861v2#page=7">Li et al. (2016 arXiv v2) · 원문</a> · arXiv v2: 원문 발췌, 개인 학습·비평용. 재배포 권리 미확인.</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="table-vi-실제-테스트-사진과-결과">Table VI · 실제 테스트 사진과 결과</h4>
<div class="orig-link">
<a href="https://arxiv.org/pdf/1609.04861v2#page=8">원문 Table VI 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>6개 장면의 실제 배치 형태를 먼저 보고, 각 H/V 행의 Pred(분류 정확도)와 Mani(실제 조작 성공률)를 구분한다. 마지막 장면은 분류기가 모두 불안정하다고 판단해 실행하지 않았다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>84개 후보 전체 분류 정확도 78.6%. Mani의 분모는 실제로 안정하다고 판명된 모든 후보이며 시도 후보 수와 다르다. 최대 세 번 시도 중 한 번 성공이면 성공이다.</p>
</div>
<figcaption><a href="https://arxiv.org/pdf/1609.04861v2#page=8">Li et al. (2016 arXiv v2) · 원문</a> · arXiv v2: 원문 발췌, 개인 학습·비평용. 재배포 권리 미확인.</figcaption>
</figure>

<figure class="paper-evidence quantitative">
<h4 id="table-ii-같은-크기-블록-2d3d-복잡도별-안정-분류">Table II · 같은 크기 블록, 2D/3D 복잡도별 안정 분류</h4>
<div class="result-bar">
<span>4개 · 2D</span>
<div class="bartrack">
<em></em>
</div>
<strong>93%</strong>
</div>
<div class="result-bar">
<span>4개 · 3D</span>
<div class="bartrack">
<em></em>
</div>
<strong>99.2%</strong>
</div>
<div class="result-bar">
<span>14개 · 2D</span>
<div class="bartrack">
<em></em>
</div>
<strong>71.2%</strong>
</div>
<div class="result-bar">
<span>14개 · 3D</span>
<div class="bartrack">
<em></em>
</div>
<strong>57%</strong>
</div>
<figcaption>원문 수치를 재시각화. 합성 장면 분류 정확도, 실제 로봇 성공률과 다름.</figcaption>
</figure>

</div>

<figure>
<div class="flow">
<div class="flowbox s2">
<span class="stepnum">01</span><strong>합성 블록 장면</strong><span>Bullet로 변위 라벨</span>
</div>
<div class="flowbox s1">
<span class="stepnum">02</span><strong>VGG 안정 분류 학습</strong><span>영상→안정/불안정</span>
</div>
<div class="flowbox s2">
<span class="stepnum">03</span><strong>현재 영상 + 후보 합성</strong><span>배경 제거, 두 방향 14후보/장면</span>
</div>
<div class="flowbox s0">
<span class="stepnum">04</span><strong>후보별 안정성 판단</strong><span>통과 후보 → 적층 루틴</span>
</div>
</div>
<figcaption>Fig. 2·4·6의 아이디어를 재구성. 시뮬레이션은 학습 라벨 생성용, 로봇 추론 시 분류기로 판단.</figcaption>
</figure>

- 학습에서는 블록 탑 영상을 렌더링하고, Bullet을 이용해 각 탑의 실제로 움직인 결과를 안정성 라벨로 만든다.
- 실제 카메라의 장면과 배경을 분리해 이진 실루엣을 생성한다. 가장 높은 수평 지지부를 검출해 놓을 블록의 수평/수직 자세와 위치를 가상으로 합성한다.
- 이미지 후보마다 VGG 기반 안정성 분류 결과를 얻는다. 통과한 자세에 대해 로봇이 정해진 적층 루틴을 수행한다.

**예시:** 같은 탑 사진에 새로운 블록을 가운데, 왼쪽 끝, 오른쪽 끝의 세 위치에 합성한다. 중간 후보의 실루엣은 지지면 안에 있고, 오른쪽 끝은 돌출이 크다. 모델 점수가 0.91, 0.61, 0.12라고 가정하면 후보를 순서화할 수 있다(설명용 수치). 하지만 돌출만으로 실제 무게중심, 마찰, 깊이 방향을 알 수는 없다.

### 실험 수치가 말하는 것

<div class="scroll">

| 평가 조건                                |          결과 | 해석                                       |
|------------------------------------------|--------------:|--------------------------------------------|
| 동일 크기 4블록, 단일층                  |         93.0% | 합성 분류                                  |
| 동일 크기 14블록, 다층                   |         57.0% | 복잡한 가림/관계에서 급격히 저하           |
| 단순 장면 학습 → 복잡 장면 평가 / 역방향 | 69.9% / 86.9% | 복잡한 구성을 학습하는 중요성              |
| 실세계 6장면 × 14후보 = 84               |         78.6% | 직접 측정한 안정 라벨과 비교한 분류 정확도 |

</div>

Table VI의 실물 조작률은 안정 후보 전체를 분모로, 통과 후보를 최대 3회 시도해 성공하면 포함한다. 분류 정확도와 조작 성공률은 다르다. 6번째 장면은 모델이 모두 불안정이라고 예측해 시도하지 않았다. 즉 모델이 보수적으로 아무것도 제안하지 않을 수도 있다.

상세 내용: 데이터와 모델, 무엇을 학습했는가?

원문 arXiv v2 §III: 4/6/10/14개 블록, 단일·다층, 크기 변화를 조합한 16개 그룹 × 1,000장면, 총 16,000장면. 그룹별 절반으로 학습/테스트를 나눴다. Bullet 시뮬레이션 2초, 1,000Hz, 중력과 표면 마찰을 사용했다. 어느 블록의 변위가 기준을 초과하면 불안정이라는 이진 라벨을 얻는다(동일한 임계값을 우리 장비에 사용하라는 의미는 아니다).

LeNet/AlexNet/VGG 비교 후 ImageNet 사전학습 VGG를 미세조정했고, 실제 RGB 직접 전이는 무작위 추측 수준인 예비 결과 때문에 실루엣 표현을 채택했다. 논문이 입증한 것은 제한된 블록 환경의 시각적 물리 직관이지 범용 3D 안정성 보증이 아니다. 실제 적용은 가장 높은 수평면, 두 방향, 이미 알려진 깊이에 한정한다.

**현장 연결:** 물체를 정해진 방향으로 내려놓고 장면이 거의 평면으로 표현되는 문제라면, 위에서 본 높이맵·실루엣에 후보 형태를 합성해 이진/순위 분류기를 만드는 가벼운 실험이 가능하다. 센서별 시각 특성은 달라지므로 정답은 외형이 아니라 독립적인 물리/기하 검증을 기준으로 만든다.

</div>

<div id="sec-p2" class="section">

## 03 · Learning to Regrasp by Learning to Place: 점군으로 가능한 자세를 생성

<div class="rl-source-mini">

**원전 · Learning to Regrasp by Learning to Place**  
<a href="https://proceedings.mlr.press/v164/cheng22a.html" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a> · 위 첫 페이지 캡처와 함께 읽기

</div>

**Cheng, Mo, Shao · CoRL 2021 / PMLR 2022.** [논문 §4.2, §5.1, Fig. 3, Table 1–2](https://arxiv.org/html/2109.08817) · [학회](https://proceedings.mlr.press/v164/cheng22a.html) · [저자 코드](https://github.com/touristCheng/Learning2Regrasp)

### 핵심 질문: 점군 두 개만 보고 물체가 안정하게 맞물릴 자세를 여러 개 찾을 수 있을까?

앞 논문의 후보 위치는 사람이 정의한 격자로 시작한다. 이 논문은 **놓을 물체와 주변 지지물의 부분 점군**을 넣고 여러 6D 자세를 생성하는 네트워크를 배운다. 원래 목적은 다시 잡기(regrasp)지만, 그 내부의 배치 모듈이 배치 문제에 직접 유용하다.

<div class="paper-gallery">

원문 그림으로 읽는 논문 · Figure walkthrough

<figure class="paper-evidence">
<h4 id="fig.-3-핵심-아키텍처-제안-네트워크-분류접촉점-네트워크">Fig. 3 · 핵심 아키텍처: 제안 네트워크 + 분류·접촉점 네트워크</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2109.08817v2#S4.F3" class="paper-img-link" title="원문 열기"></a>
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>왼쪽의 파란 환경 점군과 초록 물체 점군을 각각 PointNet++로 인코딩한다. Gaussian z를 다른 값으로 넣을 때마다 MLP가 다른 상대 자세를 낸다. 오른쪽은 후보 자세로 물체를 변환해 환경과 결합한 점군을 입력하고 안정 여부·접촉 여부·접촉점 보정을 예측한다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>후보 생성과 후보 검증의 분업이다. 점군 입력의 실제 축척/좌표계가 맞아야 하고 확률 점수를 물리적 인증으로 보지 않는다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2109.08817v2#S4.F3">Cheng, Mo &amp; Shao (CoRL 2021; PMLR 2022) · 원문</a> · <a href="https://proceedings.mlr.press/v164/cheng22a.html">학회 게재본</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 크기 조정</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-4-한-장면에-여러-답-실제-예측-점군">Fig. 4 · 한 장면에 여러 답: 실제 예측 점군</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2109.08817v2#S5.F4" class="paper-img-link" title="원문 열기"></a>
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>파란 점들은 주변 지지 구조, 초록 점들은 제안한 물체 자세다. 같은 물체·환경이라도 각 열에서 방향과 접촉 위치가 다르다. 0.61, 0.74, 0.87, 0.92 등 숫자는 모델의 안정 점수다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>정답 하나의 오차가 아니라 다양한 유효 후보와 순위가 중요하다. 0.92는 해당 자세의 현장 성공 확률이 검증되었다는 뜻이 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2109.08817v2#S5.F4">Cheng, Mo &amp; Shao (CoRL 2021; PMLR 2022) · 원문</a> · <a href="https://proceedings.mlr.press/v164/cheng22a.html">학회 게재본</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 크기 조정</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-5-실물-재파지-점군-후보와-실행-장면">Fig. 5 · 실물 재파지: 점군 후보와 실행 장면</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2109.08817v2#S5.F5" class="paper-img-link" title="원문 열기"></a>
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>왼쪽 관측 물체, 중앙의 다양한 점군 후보와 선택된 자세, 오른쪽 실제 로봇의 연속 동작 사진을 함께 본다. 놓았다가 더 좋은 방향으로 다시 집을 수 있도록 지지 구조를 이용한다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>로봇 시연은 실행 가능성을 보여주지만 그림에 나온 장면 수만으로 전체 성공률을 계산할 수 없다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2109.08817v2#S5.F5">Cheng, Mo &amp; Shao (CoRL 2021; PMLR 2022) · 원문</a> · <a href="https://proceedings.mlr.press/v164/cheng22a.html">학회 게재본</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 크기 조정</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-6-점수-문턱을-올리면-어떻게-되는가">Fig. 6 · 점수 문턱을 올리면 어떻게 되는가</h4>
<div class="orig-link">
<a href="https://arxiv.org/html/2109.08817v2#S7.F6">원문 Fig. 6 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>가로축은 물체·지지체 조합, 세로축은 검증된 배치 정확도(0~1). 각 색은 안정 점수 문턱 0.6, 0.7, 0.8을 뜻한다. 예를 들어 mug-fork는 다른 조합보다 정확도가 낮고 문턱 변경 효과가 작다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>문턱을 올려도 후보 수가 줄 수 있다. 정확도뿐 아니라 후보 남김 비율과 보류율도 함께 기록해야 한다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2109.08817v2#S7.F6">Cheng, Mo &amp; Shao (CoRL 2021; PMLR 2022) · 원문</a> · PMLR 게재본: CC BY 4.0. 해당 원문 버전 Figure 링크 제공.</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-9-놓칠-수-있는-접촉-관계">Fig. 9 · 놓칠 수 있는 접촉 관계</h4>
<div class="orig-link">
<a href="https://arxiv.org/html/2109.08817v2#S7.F9">원문 Fig. 9 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>세 패널의 붉은 사각형은 점군 기반 추정에서 문제가 생긴 부분을 강조한다. 형태가 맞닿고 지지될 위치가 작거나 관측이 희박하면 후보가 정확해 보여도 접촉이 어긋날 수 있다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>점군 해상도·가림·분할오류·실제 접촉 여유를 독립 실험한다. 단순 시각화와 실제 안정성을 동일시하지 않는다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2109.08817v2#S7.F9">Cheng, Mo &amp; Shao (CoRL 2021; PMLR 2022) · 원문</a> · PMLR 게재본: CC BY 4.0. 해당 원문 버전 Figure 링크 제공.</figcaption>
</figure>

<figure class="paper-evidence quantitative">
<h4 id="table-1-합성-배치-정확도8개-조합-평균">Table 1 · 합성 배치 정확도(8개 조합 평균)</h4>
<div class="result-bar">
<span>Random</span>
<div class="bartrack">
<em></em>
</div>
<strong>2%</strong>
</div>
<div class="result-bar">
<span>기존 특징 기반</span>
<div class="bartrack">
<em></em>
</div>
<strong>8.9%</strong>
</div>
<div class="result-bar">
<span>기존+heuristic</span>
<div class="bartrack">
<em></em>
</div>
<strong>28.1%</strong>
</div>
<div class="result-bar">
<span>제안법</span>
<div class="bartrack">
<em></em>
</div>
<strong>84.5%</strong>
</div>
<figcaption>원문 수치를 재시각화. 같은 논문의 합성 시험 조건이며 로봇 실제 성공률은 별도.</figcaption>
</figure>

</div>

<figure>
<div class="flow">
<div class="flowbox s2">
<span class="stepnum">01</span><strong>물체 점군 + 환경 점군</strong><span>각 1,024×3</span>
</div>
<div class="flowbox s1">
<span class="stepnum">02</span><strong>PointNet++ × 2</strong><span>128 + 128 + 64 = 320</span>
</div>
<div class="flowbox s1">
<span class="stepnum">03</span><strong>MLP·무작위 샘플</strong><span>128개 6D 후보</span>
</div>
<div class="flowbox s0">
<span class="stepnum">04</span><strong>점군 변환·병합</strong><span>2,048×4, 접촉·안정 평가</span>
</div>
<div class="flowbox s0">
<span class="stepnum">05</span><strong>CEM 정밀화</strong><span>실행/재파지 계획에 후보 전달</span>
</div>
</div>
<figcaption>Fig. 3 기반 자체 도식. 모델은 장면을 비추는 좌표 내에서 각 후보의 형상 관계를 평가한다.</figcaption>
</figure>

**입력부터 출력까지 실제 차원:** 물체 1,024×3, 장면 1,024×3 → PointNet++ 두 개 → 128차원씩 특징 추출. 3차원 무작위 벡터를 64차원으로 임베딩해 총 320차원 결합 특징 → MLP → 이동 3개와 axis-angle 회전 3개. 무작위 벡터를 여러 번 바꿔 다양한 후보를 제안한다.

제안된 자세로 물체 점군을 실제로 변환한 뒤 주변 점군과 합친다. 2,048×4 배열: x,y,z와 물체/환경 구분값 1/0. 별도 PointNet++ 평가 모델은 안정성, 접촉 여부, 접촉점까지의 오프셋을 함께 학습한다. 최종적으로 CEM(Cross Entropy Method: 후보를 다시 선택하고 좁혀 가는 탐색)으로 높은 평가값을 주는 자세를 정밀화한다.

**가상 예제:** 휘어진 공구를 받침에 놓는 후보 4개가 있다고 하자. 안착, 걸침, 한쪽 편심, 충돌 자세를 생성한다. 모델이 접촉 위치까지 학습하면 단순한 장면 특징으로 분류하는 것보다 어느 표면이 맞닿는지 판단에 필요한 정보를 제공할 수 있다. 그러나 접촉점 예측값을 실측 힘으로 해석하면 안 된다.

### 실험 수치 읽기

8개 물체-지지물 조합별 평균의 시뮬레이션 평가(Table 1). 후보 128개를 제안/세밀화하고 분류 점수 0.8 이상을 대상으로 물리 시뮬레이션에서 실제 안정성을 확인했다.

<div class="scroll">

| 방법                      | 평균 안정 배치 정확도 |
|---------------------------|----------------------:|
| 무작위 후보               |                  2.0% |
| 기존 수제 특징 분류       |                  8.9% |
| 휴리스틱 후보 + 기존 분류 |                 28.1% |
| 논문 모델                 |                 84.5% |

</div>

이는 해당 조건에서 필터링한 후보의 안정성을 시뮬레이션으로 평가한 값이다. **현장 성공률 또는 안전 보장 확률이 아니다.** Table 2의 다른 안정 자세 개수 평균도 9.552 → 28.098로 증가했다(논문 정의: 이동 차이 3cm와 회전 차이 30° 조건). 데이터는 50 물체, 30 지지물, 학습 249쌍/평가 38쌍, 약 백만 학습 포즈와 1.5만 평가 포즈. 학습/테스트 물체와 지지 물체를 분리했다.

상세 내용: 제안 모델과 평가 모델을 분리하는 이유

제안 모델의 학습은 예측 자세 집합과 시뮬레이션 안정 자세 집합 사이의 양방향 최근접 거리를 줄인다. 이는 좋은 후보뿐 아니라 다양한 안정 모드를 포함하도록 유도한다. 평가 모델은 안정 분류, 접촉 분류, 접촉점 오프셋·분산 손실을 함께 사용한다. CEM은 주변에 후보를 샘플링하고 높은 점수를 받은 일부 후보로 분포를 갱신하여 6D 변환을 개선한다. 이 모듈은 안정성 판단에 집중하고 실제 파지/경로는 별도의 시스템이 담당한다.

코드 저장소에는 MIT 코드, checkpoints, 학습·평가 스크립트, 데이터 다운로드 안내가 있다. 실제 자체 환경에서 실행 검증하지 않았고, 데이터·외부 종속성의 라이선스와 오래된 Python 3.8 환경 호환성은 확인 후 사용한다.

**현장 연결:** LiDAR 점군을 사용한다면 처음부터 범용 VLA를 학습할 필요가 없다. 물체 외형/현재 장면과 후보 자세가 주어진 상태에서 작은 점군 분류 모델을 학습하여 후보를 순위화해 볼 수 있다. 고정 물체 치수가 정확히 알려져 있으면 후보 생성은 단순 기하로 시작하고 분류기의 추가 가치만 분리해서 검증한다.

### 후보 제안과 평가

원 논문은 생성 모델이 자세 후보를 제안하고 Stable 분류 점수로 후보를 평가한다. 접촉 유무와 침투량은 동일한 값이 아니다.

</div>

<div id="sec-p3" class="section">

## 04 · Contact Point Robustness: 안정성은 공간뿐 아니라 힘의 문제

<div class="rl-source-mini">

**원전 · Stable Object Placement Planning from Contact Point Robustness**  
<a href="https://arxiv.org/pdf/2410.12483#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

**Philippe Nadeau, Jonathan Kelly · IEEE Transactions on Robotics 2025.** [논문 §IV–VII, Alg. 1, Table II](https://arxiv.org/html/2410.12483) · [저자 연구실](https://papers.starslab.ca/stable-placement-planning/)

### 핵심 질문: 안정할 것 같은 자세를 무작위로 먼저 찾는 대신, 좋은 접촉 위치부터 찾을 수 있을까?

이 논문은 AI 신경망 대신 표면의 **정적 강건성(static robustness)** 개념을 만든다. 각 표면 점에 법선 방향으로 힘을 가할 때, 어느 정도에서 기존 구조가 미끄러지거나 전도될 수 있는지 빠르게 추정한다. 강건한 점을 우선 골라 접촉을 만족하는 자세를 만들고, 이후 전체 구조의 안정성을 검증한다.

<div class="paper-gallery">

원문 그림으로 읽는 논문 · Figure walkthrough

<figure class="paper-evidence">
<h4 id="fig.-1-실제-구조물과-강건성-지도">Fig. 1 · 실제 구조물과 강건성 지도</h4>
<div class="orig-link">
<a href="https://arxiv.org/html/2410.12483v3#S1.F1">원문 Fig. 1 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>왼쪽은 로봇이 목재 블록을 복잡하게 쌓은 모습, 오른쪽은 같은 종류 구조를 표면 위치별 힘 저항값으로 색칠한 지도다. 밝은 색은 더 큰 허용 외력, 어두운 색은 더 작은 값이다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>일반적인 점군 점유 지도와 다르다. 위치마다 힘을 견디는 정도가 다르므로 접촉점을 고르는 척도로 쓴다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2410.12483v3#S1.F1">Nadeau &amp; Kelly (T-RO 2025; arXiv v3) · 원문</a> · arXiv v3: 원문 발췌, 개인 학습·비평용. 재배포 권리 미확인.</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-4-미끄럼과-전도-중-약한-쪽으로-결정">Fig. 4 · 미끄럼과 전도 중 약한 쪽으로 결정</h4>
<div class="orig-link">
<a href="https://arxiv.org/html/2410.12483v3#S4.F4">원문 Fig. 4 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>왼쪽 지도는 미끄럼 저항, 중앙은 전도 저항, 오른쪽은 각 표면점에서 둘 중 작은 값으로 결합한 정적 강건성이다. 검은 표면은 논문 모델에서 무한대로 표시된 값이며 실제 파손 한계가 무한이라는 뜻이 아니다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>최종 후보를 평가할 때 두 위험을 평균 내면 안 된다. 둘 중 한 실패가 발생하면 안정성이 무너진다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2410.12483v3#S4.F4">Nadeau &amp; Kelly (T-RO 2025; arXiv v3) · 원문</a> · arXiv v3: 원문 발췌, 개인 학습·비평용. 재배포 권리 미확인.</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-9-시뮬레이션-6개-구조-쉽고-어려운-환경">Fig. 9 · 시뮬레이션 6개 구조: 쉽고 어려운 환경</h4>
<div class="orig-link">
<a href="https://arxiv.org/html/2410.12483v3#S5.F9">원문 Fig. 9 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>Cube, Stack, Table, Pyramids, Sawteeth, Canyon 순서로 복잡하고 비평면인 지지 형태를 만든다. 표면색은 그 위치에서 허용할 수 있는 법선 방향 외력의 상대적 크기다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>높이맵은 쌓기 좋은 평면에 유리하나 Sawteeth·Canyon처럼 여러 방향 접촉이 중요한 장면에서 실패할 수 있다. 아래 Table I 비교와 연결해 읽자.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2410.12483v3#S5.F9">Nadeau &amp; Kelly (T-RO 2025; arXiv v3) · 원문</a> · arXiv v3: 원문 발췌, 개인 학습·비평용. 재배포 권리 미확인.</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-11-실물-10개-장면과-계획의-대응">Fig. 11 · 실물 10개 장면과 계획의 대응</h4>
<div class="orig-link">
<a href="https://arxiv.org/html/2410.12483v3#S7.F11">원문 Fig. 11 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>각 장면에서 위는 계산된 강건성 지도, 아래는 실제 목재 블록 배치 결과. 번호는 놓은 순서다. 실물에서는 파지와 이동이 실패하기도 했고 연구자가 이후 시험을 위해 수동 배치한 부분도 있다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>계획한 50개 중 33개만 전체 자동 실행을 마쳤다. 33개가 모두 정착했다는 결과와 50개 전체 성공률 66%는 다르다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2410.12483v3#S7.F11">Nadeau &amp; Kelly (T-RO 2025; arXiv v3) · 원문</a> · arXiv v3: 원문 발췌, 개인 학습·비평용. 재배포 권리 미확인.</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-13-메시-정밀도와-계산시간">Fig. 13 · 메시 정밀도와 계산시간</h4>
<div class="orig-link">
<a href="https://arxiv.org/html/2410.12483v3#S8.F13">원문 Fig. 13 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>가로축은 메시 정점 수, 세로축은 시간(초). 원 점은 자세 계획, 사각 점은 SR 지도 계산이다. 정점이 늘어날수록 지도 계산은 더 가파르게 증가한다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>정점 수 증가의 비용은 실제 그래프 조건에 한정된다. 정밀도와 처리시간을 별도로 검증하고 사전 계산 가능 영역을 분리하는 것이 현실적이다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2410.12483v3#S8.F13">Nadeau &amp; Kelly (T-RO 2025; arXiv v3) · 원문</a> · arXiv v3: 원문 발췌, 개인 학습·비평용. 재배포 권리 미확인.</figcaption>
</figure>

<figure class="paper-evidence quantitative">
<h4 id="table-i-평균-배치-계획-시간-작을수록-빠름">Table I · 평균 배치 계획 시간 (작을수록 빠름)</h4>
<div class="result-bar">
<span>Sim-Random</span>
<div class="bartrack">
<em></em>
</div>
<strong>41.4 s</strong>
</div>
<div class="result-bar">
<span>Sim-Above</span>
<div class="bartrack">
<em></em>
</div>
<strong>18.55 s</strong>
</div>
<div class="result-bar">
<span>Heightmap</span>
<div class="bartrack">
<em></em>
</div>
<strong>10.83 s</strong>
</div>
<div class="result-bar">
<span>Ours-Uniform</span>
<div class="bartrack">
<em></em>
</div>
<strong>29.38 s</strong>
</div>
<div class="result-bar">
<span>Ours-SR</span>
<div class="bartrack">
<em></em>
</div>
<strong>1.36 s</strong>
</div>
<figcaption>원문 6개 장면 평균. SR 100% 계획 성공, Uniform 95.3%, HM 66.7%; 실패 처리 및 실험 환경은 논문 참조.</figcaption>
</figure>

</div>

<figure>
<div class="flow">
<div class="flowbox s2">
<span class="stepnum">01</span><strong>알려진 물체 조립체</strong><span>메시·질량·마찰·무게중심</span>
</div>
<div class="flowbox s1">
<span class="stepnum">02</span><strong>표면점 강건성 지도</strong><span>미끄럼/전도 저항</span>
</div>
<div class="flowbox s1">
<span class="stepnum">03</span><strong>접촉점 먼저 선택</strong><span>거리, 법선, 무게중심 매칭</span>
</div>
<div class="flowbox s0">
<span class="stepnum">04</span><strong>자세 계산</strong><span>R,t → 비침투·반력 검증</span>
</div>
<div class="flowbox s0">
<span class="stepnum">05</span><strong>계획 후보 반환</strong><span>실제 공구 경로는 별도</span>
</div>
</div>
<figcaption>Algorithm 1을 재구성. 물리 조건에 기반한 탐색으로 후보 공간을 줄인다.</figcaption>
</figure>

- 알려진 조립체(물체들)의 형상, 위치, 질량, 무게중심, 마찰 정보를 입력한다. 표면점의 힘 허용 정도를 계산한다.
- 장면에서 두 접촉점을 강건성에 비례해 뽑는다. 놓을 물체에서 거리·법선 조건이 맞고 무게중심에 유리한 두 점을 선택한다.
- 대응점을 맞춰 배치 자세 T를 구성한다. 형상 겹침, 접촉 반력, 힘 평형을 거쳐 유효한 자세를 반환한다.
- 최종 자세의 실행 경로는 별도로 검증한다. 논문 실험에서는 RRTConnect를 사용했다.

**직관:** 같은 빈 공간이라도 튼튼한 고정 받침과 움직이기 쉬운 기존 물체 위는 안정성이 다르다. 단순한 단일 직육면체에서, 질량 2kg, 지지 경계로부터 중심 거리 0.03m, 수평 힘 높이 0.10m인 경우 전도 한계의 직관적 계산은 (2×9.81×0.03)/0.10 ≈ 5.9N이다. 마찰계수 0.4면 평면 미끄럼 한계는 7.8N. 작은 쪽인 5.9N이 먼저 전도되는 조건이다. 이 예는 단순 정역학 모델이며 논문의 여러 물체 강건성 계산을 그대로 재현한 것이 아니다.

### 실험과 한계

- 6장면·6알고리즘, 1,500회 이상 시뮬레이션 비교. 강건성 기반 탐색은 동일 알고리즘의 균등 샘플링보다 약 20배, 높이맵 탐색(HM)보다 약 8배 빨리 유효한 배치를 발견했다. 시간은 해당 실험의 valid pose 탐색 기준.
- 실제 10개 조립 실험, 총 50개 배치. 각 단계에 도달한 사례에 대한 조건부 성공률: 배치 계획 50/50 → 파지 41/50 → 경로 37/41 → 배치 실행 33/37 → 안정 유지 33/33. 전체 연쇄 성공은 **33/50 = 66%**이며, 실패 건은 사람이 놓아 이후 실험을 지속했다. §VIII-B는 물체 최종 자세가 유효해도 그리퍼 손가락이 주변에 충돌하는 사례를 설명한다. 즉 100%의 배치 계획이 100%의 작업 성공을 의미하지 않는다.

<figure>
<div class="bars">
<div class="barrow">
<span>배치 계획</span>
<div class="bartrack">
<em></em>
</div>
<strong>50/50</strong>
</div>
<div class="barrow">
<span>파지</span>
<div class="bartrack">
<em></em>
</div>
<strong>41/50</strong>
</div>
<div class="barrow">
<span>경로 계획</span>
<div class="bartrack">
<em></em>
</div>
<strong>37/50</strong>
</div>
<div class="barrow">
<span>실행</span>
<div class="bartrack">
<em></em>
</div>
<strong>33/50</strong>
</div>
<div class="barrow">
<span>정착</span>
<div class="bartrack">
<em></em>
</div>
<strong>33/50</strong>
</div>
</div>
<figcaption>Table II를 전체 50배치 기준으로 다시 표시. 중간 실패는 사람이 처리해 이후 시도를 계속했다. 33/33 안정 유지 ≠ 전체 100% 성공.</figcaption>
</figure>

상세 내용: 강건성의 식과 알고리즘 가정

§IV에서 위치 p, 힘 방향 e에 대한 미끄럼 저항 r_slip과 전도 저항 r_top을 별도로 계산한 후 r=min(r_slip,r_top)으로 평가한다. 강건성 값은 N 단위의 힘에 관한 휴리스틱이고 다물체에서 정확한 해임을 보장하지 않는다. §V의 샘플링은 각 점의 min(r,Q)를 정규화해 강한 접촉을 우선하되 반복하면서 편향을 줄인다. 자세를 만들고 물체들이 서로 침투하지 않는지 확인한 후, QR 기반 반력 계산으로 인장 조건을 점검하고 QP 기반 힘 평형 검증을 한다.

실물은 수작업 목재 물체, 마찰 0.5 가정 등으로 실험했다. 정적 강건성은 운동 중 충격·모멘텀·설비 흔들림의 일반적 보증이 아니다. 메시, 질량·무게중심, 마찰이 알려져야 적용하기 쉽고, 이들이 불확실하면 여러 보수적 시나리오를 평가해야 한다.

**현장 연결:** 무거운 원통이나 불규칙 물체를 쌓을 때 고정 받침/허용된 접촉 위치를 먼저 찾고, 지지가 부족하거나 굴러갈 수 있는 후보를 탈락시키는 모델링이 특히 유용하다. 세밀한 접촉 모델이 없어도 단순 지지/금지 구역 규칙을 우선 적용하고, 실제 물성 추정과 정적/동적 검증을 분리한다.

</div>

<div id="sec-p4" class="section">

## 05 · AnyPlace: VLM으로 어디에, 점군으로 정확히 어떻게

<div class="rl-source-mini">

**원전 · AnyPlace**  
<a href="https://arxiv.org/pdf/2502.04531#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

**연결해서 읽기**<a href="VLM-03.html#c3" class="shelf-inline">VLM 03 · 시각·언어 연결과 토큰 압축 ↗</a>

**Zhao et al. · CoRL 2025.** [논문 §3–5, Fig. 2, Table 1–2](https://arxiv.org/html/2502.04531) · [PMLR](https://proceedings.mlr.press/v305/zhao25b.html) · [프로젝트 페이지](https://any-place.github.io/)

### 핵심 질문: 전체 장면의 넓은 탐색 공간을 줄이고, 국소적인 정밀 배치를 일반화할 수 있을까?

이 논문은 위치와 자세를 결정하는 두 종류의 문제를 분리한다. 예를 들어 여러 슬롯 중 가능한 위치는 VLM이 찾지만, 슬롯에 들어갈 물체의 자세와 미세한 변환은 3D 점군이 결정한다.

<div class="paper-gallery">

원문 그림으로 읽는 논문 · Figure walkthrough

<figure class="paper-evidence">
<h4 id="fig.-1-전체-실물-작업과-여러-배치-결과">Fig. 1 · 전체 실물 작업과 여러 배치 결과</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2502.04531v2#S0.F1" class="paper-img-link" title="원문 열기"></a>
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>위쪽은 언어로 목표 지정→후보 위치 발견→점군 모델의 정밀 후보→로봇 실현 순서. 아래 실물 장면은 서로 다른 삽입·쌓기·걸기 요청을 처리하는 예시다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>한 가지 정답이 아닌 여러 위치가 유효할 수 있다. 그림의 16가지 설정은 각각 반복 시험된 성공률이 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2502.04531v2#S0.F1">Zhao et al. (CoRL 2025; PMLR v305) · 원문</a> · <a href="https://proceedings.mlr.press/v305/zhao25b.html">학회 게재본</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 크기 조정</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-2-핵심-아키텍처-vlm과-3d-모듈의-인터페이스">Fig. 2 · 핵심 아키텍처: VLM과 3D 모듈의 인터페이스</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2502.04531v2#S3.F2" class="paper-img-link" title="원문 열기"></a>
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>왼쪽: RGBD+문장→SAM-2로 물체 분할, Molmo로 후보 2D 위치 획득. 가운데: 깊이를 통해 두 점군(놓을 물체·후보 위치 주변)을 만들고 ROI를 잘라낸다. 오른쪽: 점군 Transformer에서 두 형상 정보를 self/cross attention으로 교환한 뒤 diffusion decoder로 상대 6D 자세를 여러 번 보정한다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>VLM은 대략적 후보 영역을 주는 상위 판단 모델, diffusion은 실제 정밀 자세를 주는 하위 모델이다. 이후 접근 경로·충돌 검사·놓기 제어는 별개.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2502.04531v2#S3.F2">Zhao et al. (CoRL 2025; PMLR v305) · 원문</a> · <a href="https://proceedings.mlr.press/v305/zhao25b.html">학회 게재본</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 크기 조정</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-3-합성-학습-데이터와-시뮬레이션-작업">Fig. 3 · 합성 학습 데이터와 시뮬레이션 작업</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2502.04531v2#S4.F3" class="paper-img-link" title="원문 열기"></a>
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>왼쪽은 서로 다른 모양과 크기의 인공 물체·받침 구조. 오른쪽은 시뮬레이터에서 삽입, 걸기, 적층을 수행하는 장면이다. 데이터는 형상·상대 자세를 다양화하여 만든다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>완전히 합성 데이터로 저수준 모델을 학습했지만 VLM은 기존 사전학습 모델을 쓴다. 실제 산업환경으로의 전이 성능을 보장하지 않는다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2502.04531v2#S4.F3">Zhao et al. (CoRL 2025; PMLR v305) · 원문</a> · <a href="https://proceedings.mlr.press/v305/zhao25b.html">학회 게재본</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 크기 조정</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-4-여러-답을-얼마나-잘-찾는가-좌우-그래프">Fig. 4 · 여러 답을 얼마나 잘 찾는가 (좌/우 그래프)</h4>
<div class="paper-img-grid two">
<a href="https://arxiv.org/html/2502.04531v2#S5.F4" class="paper-img-link" title="원문 열기"></a><a href="https://arxiv.org/html/2502.04531v2#S5.F4" class="paper-img-link" title="원문 열기"></a>
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>가로축은 생성 시도 수, 세로축은 전체 유효 배치 유형 중 발견한 비율(coverage). 왼쪽은 vial insertion, 오른쪽은 hanging. 빨간 AnyPlace는 적은 시도에서 빠르게 높은 영역에 올라간다. 파란 NSM·주황 RPDiff·초록 EBM과 비교한다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>coverage는 정답 모드 발견 비율이지 매 제안이 성공할 확률이나 한 번의 실제 삽입 성공률이 아니다. 여러 후보 확보 능력과 오탐을 별도 측정해야 한다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2502.04531v2#S5.F4">Zhao et al. (CoRL 2025; PMLR v305) · 원문</a> · <a href="https://proceedings.mlr.press/v305/zhao25b.html">학회 게재본</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 크기 조정</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-5-정밀도-위치와-각도-오차">Fig. 5 · 정밀도: 위치와 각도 오차</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2502.04531v2#S5.F5.fig1" class="paper-img-link" title="원문 열기"></a>
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>왼쪽 열은 거리 오차(m), 오른쪽은 각도 오차(rad); 여러 모델의 multi-task 학습 결과를 비교한다. 막대가 0 근처에 많이 모일수록 가까운 유효 자세를 찾았다. 분포의 꼬리도 함께 본다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>가까운 유효 자세와의 차이이므로 정확한 삽입 여유나 실제 작업 성공을 직접 의미하지 않는다. 최악 오차·불확실성을 별도로 확인한다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2502.04531v2#S5.F5.fig1">Zhao et al. (CoRL 2025; PMLR v305) · 원문</a> · <a href="https://proceedings.mlr.press/v305/zhao25b.html">학회 게재본</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 크기 조정</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-6-점군-예측과-실제-작업">Fig. 6 · 점군 예측과 실제 작업</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2502.04531v2#S5.F6" class="paper-img-link" title="원문 열기"></a>
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>(A) 위는 예측 상대 자세를 시각화한 점군, 아래는 로봇 실행 모습이다. (B)는 바이얼 랙·고리에 대한 여러 예측 가능한 배치 모드를 나타낸다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>실물 관측의 노이즈를 포함한 사례지만 전체 인식-계획-실행의 현장 안정성 검증은 아니다. 작은 여유와 경로 제약은 별도로 다뤄야 한다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2502.04531v2#S5.F6">Zhao et al. (CoRL 2025; PMLR v305) · 원문</a> · <a href="https://proceedings.mlr.press/v305/zhao25b.html">학회 게재본</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 크기 조정</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-a4-실패-장면부터-보면-한계가-확실해진다">Fig. A4 · 실패 장면부터 보면 한계가 확실해진다</h4>
<div class="orig-link">
<a href="https://arxiv.org/html/2502.04531v2#A4.F4">원문 Fig. A4 직접 보기 ↗</a><br />
저장소용 사본: 원문 이미지 재배포 권리 미확인 또는 부록 권리 별도 확인 필요. 개인 학습 HTML에서 이미지 확인.
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>세 패널은 ring hanging, battery stacking, peg insertion. 검정 점군은 배치 대상 자세다. 경계가 겹치거나 정렬이 어긋난 예시가 보인다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>잘못된 ROI·형상 가림·정밀도가 실패로 연결될 수 있다. VLM/learned prediction은 제안 역할에 두고 기하·안정·경로 검증을 통과한 것만 실행한다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2502.04531v2#A4.F4">Zhao et al. (CoRL 2025; PMLR v305) · 원문</a> · PMLR 게재본: CC BY 4.0. 해당 원문 버전 Figure 링크 제공.</figcaption>
</figure>

<figure class="paper-evidence quantitative">
<h4 id="table-1-바이얼-삽입-성공률합성-single-task-학습">Table 1 · 바이얼 삽입 성공률(합성, single-task 학습)</h4>
<div class="result-bar">
<span>NSM</span>
<div class="bartrack">
<em></em>
</div>
<strong>18.7%</strong>
</div>
<div class="result-bar">
<span>RPDiff</span>
<div class="bartrack">
<em></em>
</div>
<strong>16.51%</strong>
</div>
<div class="result-bar">
<span>AnyPlace-EBM</span>
<div class="bartrack">
<em></em>
</div>
<strong>65.64%</strong>
</div>
<div class="result-bar">
<span>AnyPlace</span>
<div class="bartrack">
<em></em>
</div>
<strong>92.74%</strong>
</div>
<figcaption>원문 수치를 재시각화. 합성 single-task 조건이며 실물 coverage 80%와 분모·의미가 다르다.</figcaption>
</figure>

</div>

<figure>
<div class="flow">
<div class="flowbox s2">
<span class="stepnum">01</span><strong>RGB-D + 언어</strong><span>장면·목표 물체</span>
</div>
<div class="flowbox s2">
<span class="stepnum">02</span><strong>Molmo + 분할</strong><span>대략적 이미지 위치·복수 모드</span>
</div>
<div class="flowbox s1">
<span class="stepnum">03</span><strong>후보 주변 3D crop</strong><span>물체/지지점 점군 한 쌍</span>
</div>
<div class="flowbox s1">
<span class="stepnum">04</span><strong>Self/Cross attention</strong><span>두 형상의 관계 특징</span>
</div>
<div class="flowbox s1">
<span class="stepnum">05</span><strong>Diffusion decoder</strong><span>6D 상대 변환을 반복 보정</span>
</div>
<div class="flowbox s0">
<span class="stepnum">06</span><strong>파지·경로·실행</strong><span>별도 실행 계획</span>
</div>
</div>
<figcaption>AnyPlace Fig. 2를 재구성. VLM은 위치를 제안하고 국소 점군 모델이 자세를 정밀화한다.</figcaption>
</figure>

- RGB-D + “이 물체를 빈 홀더에 놓아라” → Molmo가 영상상의 후보 점을 제안, SAM-2 계열 분할로 물체를 구분한다.
- 2D 후보 주변을 깊이와 물체 외형에 맞춰 3D로 crop한다. 놓을 물체 점군 P_c, 지지물 국소 점군 P_b_crop을 저수준 모델에 입력한다.
- 각 점군의 self-attention은 각각의 형상을 인코딩하고, cross-attention은 서로의 대응 관계를 결합한다. pooled embedding과 시간 단계로 diffusion decoder를 조건화하여 여러 차례 자세를 개선한다.
- 결과는 상대 이동·회전 변환이며 픽셀 위치가 아니다. 시뮬레이션 실행 파이프라인은 AnyGrasp + cuRobo로 파지/충돌 없는 움직임을 별도 계획한다.

**가상 예제:** 3개 빈 슬롯이 있다. VLM 후보 1·2·3은 각각 슬롯 중앙의 픽셀 위치다. 깊이 정보로 각 슬롯의 국소 3D 점군을 자른다. 저수준 모델은 각 슬롯에 맞는 이동 (dx,dy,dz), 회전 R을 예측한다. 예컨대 후보 1은 정합 여유 부족, 2는 충돌, 3은 넉넉한 여유로 판단될 수 있다. 3번이 좋더라도 물리 안정성과 관측 범위, 접근 가능성을 별도 확인해야 한다.

### 실험: 학습 데이터를 실제로 쓰지 않아도 가능한가?

Blender의 절차적 형상 생성과 Isaac Sim의 배치 자세로 합성 학습: 13개 범주의 물체 1,489개와 5,370개 배치 자세. 세 종류(적층, 삽입, 걸기).

<div class="scroll">

| 단일 작업 학습, 시뮬레이션 Table 1 | RPDiff | AnyPlace |
|------------------------------------|-------:|---------:|
| 적층                               | 80.34% |   80.16% |
| peg 삽입                           | 22.94% |   30.95% |
| 컵 걸기                            | 92.02% |   94.80% |
| vial 다중 슬롯 삽입                | 16.51% |   92.74% |

</div>

특히 다중 슬롯에서는 위치 후보를 분리한 설계의 효용이 크다. 그러나 단일 peg 삽입 30.95%는 실제 개발에서 정밀한 삽입의 어려움을 놓치지 말아야 하는 이유다. 실물 평가(Table 2)의 세 작업은 각 10회, 서로 다른 유효 위치의 커버리지 80/80/67%, 논문 전체의 평균 성공·커버리지 요약은 76%. **16개 실물 구성 검증은 16개 모두 반복 시험 성공률이라는 뜻이 아니다.** 실물 실험은 고정된 파지와 IK의 단순화 실행을 사용했다.

상세 내용: Diffusion은 어떻게 자세를 만드는가?

각 점군 특징을 self-attention으로 뽑고, cross-attention으로 물체와 지지 영역의 관계를 모델링한다. 디코더는 초기 무작위 변환을 점진적으로 보정하는 형태로 이동·회전 변화를 출력한다. 여러 단계의 rigid transform을 합성하여 최종 T를 얻으며, 이동 L1·회전 geodesic·변환 점군 Chamfer 손실을 함께 사용한다. 정밀한 3D 형상 관계를 학습하지만 접촉 힘 제어를 대신하지 않는다.

§7은 입력 점군의 희소성·노이즈·가려짐 때문에 정렬이 틀리거나 물체가 넘어지는 실패를 설명한다. 현장에는 저속 접근, 접촉/정지 확인, 별도 안전 제어가 필요하다. 공개 논문·프로젝트는 확인했으나 코드와 가중치의 재현 가능성/조건은 이번 검토에서 독립적인 실행으로 확인하지 않았다.

**현장 연결:** 언어로 “어느 구역에 어떤 물체를 놓을지” 후보 구역이 이미 지정되는 공정이라면 VLM 없이도 시작할 수 있다. 좌표 기반 ROI와 국소 점군부터 구현하고, 더 복잡하고 가변적인 작업 규칙이 있을 때 VLM을 상위 후보 제안기로 추가하는 것이 합리적이다.

</div>

<div id="sec-mapping" class="section">

## 06 · 네 논문의 방법론 비교

<div class="scroll">

| 구분         | Visual Stability       | Learning to Regrasp   | Contact Robustness             | AnyPlace                     |
|--------------|------------------------|-----------------------|--------------------------------|------------------------------|
| 주 입력      | 합성/실영상 실루엣     | 물체+지지물 부분 점군 | 알려진 메시·물성               | RGB-D+언어, 국소 점군        |
| 후보 방식    | 사전 정의 격자·두 방향 | 학습 모델 6D 샘플     | 강건한 접촉점을 선택           | VLM 점 → 국소 정밀 diffusion |
| 평가         | 시각 분류기            | 안정+접촉 다중 작업   | 물리적 정적 평형               | 배치 변환·실행 결과          |
| 최종 출력    | 후보 안정 점수         | 다양한 6D 안정 후보   | 물리 검증된 후보 자세(가정 내) | 6D 상대 변환                 |
| 가장 큰 장점 | 단순·빠른 개념증명     | 학습형 점군 구조      | 물리 설명과 제한조건           | 복합 장면/다중 위치          |
| 주의         | 깊이, 물성 미관측      | 부분 점군과 sim-real  | 질량·마찰·형상 정확도          | 작은 간격·접촉·경로          |

</div>

### 배치 평가의 해석

배치 후보를 생성하는 것, 충돌이나 안정성을 평가하는 것, 실행 가능성을 별도로 확인하는 것은 서로 다른 문제다. 시각·기하·물리 정보를 구분해서 읽는다.

</div>

<div id="sec-experiment" class="section">

## 07 · 논문 평가 지표 읽기

공간이 닫힌 용기·박스와 같은 체적이라면 별도 참고로 [Wang & Hauser, Stable Bin Packing, ICRA 2019](https://motion.cs.illinois.edu/papers/ICRA2019-Wang-BinPacking.pdf)의 containment, 비간섭, 안정성, 로봇 운동 가능성 체크를 읽어 보자. 실물 스캔 형상을 사용한 물리 시뮬레이션 성과이므로 실물 로봇 성공률로 읽지 않는다. 네 핵심 논문의 범위를 유지하되 좁은 공간에 맞춘 기하 baseline의 참고로 추가한다.

공개 벤치마크를 비교할 때 후보 생성, 판정, 실행의 성능을 분리하고 독립적인 정답과 동일한 비교 조건을 사용해야 한다.

<div class="scroll">

| 지표             | 산식/의미                            | 주의                                      |
|------------------|--------------------------------------|-------------------------------------------|
| False accept     | 위험 후보 중 승인한 비율             | 놓기 전에 위험 후보 분류, 별도 독립 검증  |
| False reject     | 실제 가능한 후보 중 거절 비율        | 보류/미관측은 분리 보고                   |
| Top-K hit        | K개 추천 중 1개라도 실제 가능한 비율 | 대상 구역·물체 홀드아웃                   |
| 승인 커버리지    | 전체 장면 중 하나라도 추천한 비율    | 같은 커버리지에서 위험 승인 비교          |
| Pose 오차        | 3D 위치 오차(mm), 회전 오차(°)       | 대칭 물체의 동치 자세 별도 처리           |
| 안정성           | 지정 시간 동안 변위·회전·주변 이동   | 합성/실장비 별도, 위험 분석으로 기준 선정 |
| 경로·최종 성공률 | 충돌 없음, 도달, 놓은 뒤 확인        | 조건부 단계별 비율과 전체 비율 모두       |
| 지연             | 관측→후보→검증 완료 p50/p95/max      | 센서, 점군·전처리·통신까지 포함           |

</div>

**검증 설계 예시:** 실제 가능한 후보 60개, 위험 후보 40개 중 50개 승인(안전 48, 위험 2), 50개 거절이라면 위험 승인율 2/40=5%, 승인 후보의 위험 비율 2/50=4%, 안전 후보의 거절율 12/60=20%다. 이는 교육용 예로 안전 기준을 의미하지 않는다. 위험 허용 한도나 필요 표본 수는 별도의 위험 검토에 따라 정하고, 시뮬레이션 무사고를 산업 현장 안전성 보장으로 해석하지 않는다.

### 이해 체크 · 논문 세미나 마무리

Q1. 물체 크기보다 큰 빈 공간이면 안정적인가?

아니다. 지지, 굴림·전도, 물성, 여유, 접근 경로, 미관측 영역이 추가 조건이다.

Q2. AnyPlace의 VLM이 6D 로봇 자세를 직접 정하는가?

아니다. 대략적인 영상상 위치를 제안하고, 별도 점군 기반 diffusion 모델이 상대 변환을 예측한다.

Q3. 안정 점수 0.9는 현장에서 안전할 확률 90%인가?

아니다. 분포 변화와 확률 보정, 독립 물리 검증이 필요하며 점수는 하드 제약을 대신할 수 없다.

Q4. 처음부터 복잡한 VLA 모델을 개발해야 하는가?

아니다. 좌표·형상·점유·허용 접촉을 정의한 baseline과 작은 후보 순위 모델을 먼저 검증하고, 병목이 확인되면 VLM이나 상위 정책을 추가한다.

</div>

<div id="sec-sources" class="section">

## 원문과 읽는 순서

1.  Li et al., [Visual Stability Prediction and Its Application to Manipulation, arXiv 1609.04861v2](https://arxiv.org/pdf/1609.04861). Fig. 2/4/6과 Table II/VI.
2.  Cheng et al., [Learning to Regrasp by Learning to Place](https://arxiv.org/html/2109.08817), [학회](https://proceedings.mlr.press/v164/cheng22a.html), [코드](https://github.com/touristCheng/Learning2Regrasp). Fig. 3, §4.2, Table 1/2.
3.  Nadeau & Kelly, [Stable Object Placement Planning from Contact Point Robustness](https://arxiv.org/html/2410.12483), [프로젝트](https://papers.starslab.ca/stable-placement-planning/). Fig. 4, Alg. 1, Table II.
4.  Zhao et al., [AnyPlace](https://arxiv.org/html/2502.04531), [CoRL 출판](https://proceedings.mlr.press/v305/zhao25b.html), [프로젝트](https://any-place.github.io/). Fig. 2/3/5, Table 1/2, §7.

권장 순서: **02 → 05 → 03 → 04 → 06·07**. 개념 이해 후 최신 구조를 먼저 보고, 점군 학습과 물리 검증을 각각 깊게 읽자. 이 자료의 모든 아키텍처 그림·가상 계산은 설명용 재구성이다. 성능 수치는 명시된 논문 조건에서만 비교하며, 직접 재현하거나 실설비에 적용한 결과는 아니다.

</div>

<div id="followup-studies" class="section">

## 09 · 추가 연구 세미나 (6편) \| 다중해, 미분 가능 평가, 미래 상태

**연결해서 읽기**<a href="MotionLM.html" class="shelf-inline">MotionLM · 다중 미래 궤적 ↗</a>

<div class="fig-read">

**이번 후속 연구의 질문**

앞선 4편에서 확인한 “후보 생성 → 평가 → 최적화”를 그대로 유지하되, (i) 다수의 유효한 자세를 coarse-to-fine으로 생성, (ii) 접촉/침투/안정성을 학습된 미분 가능 점수로 구분, (iii) 최종 자세뿐 아니라 실제 행동 후 미래 상태를 평가하는 쪽으로 확장할 수 있는가? 이 질문을 기준으로 서로 다른 역할을 보여주는 6편을 추가 선정하였다. 최신성만으로 고르지 않고 토론과 구조가 직접 연결되는 연구를 우선했다.

</div>

<div class="scroll">

| 논문                                         | 선정한 이유                                              | 서로 다른 연구 역할                     |
|----------------------------------------------|----------------------------------------------------------|-----------------------------------------|
| RPDiff (2023)                                | 다봉·반복 상대 자세 정밀화의 대표 선행 연구              | 학습 ΔT + 최종 score ranking            |
| TAX-DPD (2026)                               | GMM 다중해와 coarse-to-fine point diffusion을 이용       | 장면 후보의 분포, 정밀 point prediction |
| ReorientDiff (2024 ICRA)                     | 디퓨전 중 학습된 feasibility gradient를 적용한 선행 사례 | 스코어의 미분으로 보정 방향 유도        |
| Neural Shape Mating (2022)                   | 부분 점군의 SDF 디코딩과 두 물체의 맞물림 학습           | 암묵 형상 표현·접합 평가의 학습         |
| ContactSDF (RA-L 2025)                       | 접촉 SDF와 미래 시간 전이를 미분 가능하게 구성           | 다접촉 모델·미래 상태 예측              |
| Non-Prehensile Multi-Object Placement (2026) | 하나의 행동에 여러 미래 결과, 유도/샘플링 비교           | action-conditioned 미래와 목표 비용     |

</div>

**한 편만 먼저 읽는다면 TAX-DPD**: 실제 정밀 삽입과 다봉 GMM + 국소 diffusion이 핵심. 이어서 ReorientDiff를 읽어 score gradient가 denoising에 어떻게 들어갈 수 있는지, ContactSDF로 목표가 단순 기하학적 정렬에서 접촉 예측으로 확장되는지를 확인하자. RPDiff는 이들의 선행 개념을 이해하는 연결다리다.

<div class="flow">

<a href="#follow-rpdiff" class="flowbox s2"><strong>05 · RPDiff</strong><span>원문 그림·실험 해설 ↗</span></a><a href="#follow-tax" class="flowbox s2"><strong>06 · TAX-DPD</strong><span>원문 그림·실험 해설 ↗</span></a><a href="#follow-reorient" class="flowbox s2"><strong>07 · ReorientDiff</strong><span>원문 그림·실험 해설 ↗</span></a><a href="#follow-nsm" class="flowbox s2"><strong>08 · Neural Shape Mating</strong><span>원문 그림·실험 해설 ↗</span></a><a href="#follow-contactsdf" class="flowbox s2"><strong>09 · ContactSDF</strong><span>원문 그림·실험 해설 ↗</span></a><a href="#follow-push" class="flowbox s2"><strong>10 · Causal Diffusion Planner</strong><span>원문 그림·실험 해설 ↗</span></a>

</div>

후속 논문 05 / 10

### ⑤ RPDiff \| Relational Pose Diffusion (CoRL 2023)

**왜 추가했나?** 오늘 토론에서 제기한 “다봉 분포를 단일 가우시안으로 근사하면 답이 뭉개질 수 있다”, “초기 후보를 잡고 반복적으로 coarse-to-fine 정밀화한다”라는 두 질문을 직접 다룬 연구다. AnyPlace의 선행 기준 중 하나. [CoRL 학회 논문](https://proceedings.mlr.press/v229/simeonov23a.html) · [공개 코드](https://github.com/anthonysimeonov/rpdiff) · [공식 데모](https://anthonysimeonov.github.io/rpdiff-multi-modal/) \| arXiv 2307.04751 v1, 2023-07-10, CC BY 4.0.

입력: 물체와 장면 점군 각 1,024점. 물체/환경 구분 one-hot을 추가하고 scene self-attention, 물체와 scene cross-attention, timestep embedding을 통해 위치·회전의 상대 변환 ΔT를 회귀한다. 장면 환경을 고정하면서 초기 상태 K개를 생성하고 각각 반복 보정한다. 출력은 K개의 최종 SE(3) 변환이다.

    초기 후보 Tᵏ ← 장면 영역 내 무작위 위치·방향
    반복: Pᵏ = Tᵏ Pobj → crop(Pscene 주변) → fθ(Pᵏ, crop, timestep) → ΔT
    Tᵏ ← Noiseᵢ · ΔT · Tᵏ  (노이즈는 점차 0으로)
    최종 후보마다 hφ(Pᵏ, Pscene) → 성공점수 → 순위/필터

학습 시 정답 배치에서 노이즈를 만들어 한 단계 복원하도록 하는 위치·회전·점군 거리 손실과 별도 BCE 성공 분류기를 사용한다. 추론 중 classifier gradient를 통한 최적화가 아니라 학습된 ΔT와 annealed noise로 자세를 갱신하며, 점수는 마지막에 K개를 순위화한다. 성공 분류기의 음성은 정답을 perturbation한 것으로, 다른 유효 해를 음성으로 오분류할 위험이 있다.

<figure class="paper-evidence">
<h4 id="fig.-2-책장에-여러-책을-놓는-자세를-반복-정밀화">Fig. 2 · 책장에 여러 책을 놓는 자세를 반복 정밀화</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2307.04751v1#S2.F2" class="paper-img-link"></a>
</div>
<div class="fig-read">
<strong>그림 읽는 순서</strong>
<p>(A) 상단: 색이 다른 책은 동시에 꽂는 여러 책이 아니라 같은 책의 서로 다른 가상 후보 자세들이다. 무작위 초기 자세에서 반복 보정할수록 열려 있는 슬롯 주변으로 모인다. (B) 하단: 정답 배치에 위치·회전 perturbation을 가해 노이즈 예제를 만들고, 모델에 한 단계 복원 변환을 학습시킨다. (C) 현재 가상 책 주변 장면 점군을 잘라내어 상대 자세를 추정한다.</p>
<strong>해석 및 한계</strong>
<p>한 단계의 모델 출력은 전체 배치 위치가 아니라 현재 위치·방향을 변환할 ΔT다. 같은 네트워크를 여러 번 호출하며 물체의 가상 점군을 갱신한다. 가까운 슬롯을 찾는 local refinement이므로 모든 후보를 단일 평균으로 만들 필요가 없다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2307.04751v1#S2.F2">Simeonov et al., 2023, 원문 그림</a> · <a href="https://proceedings.mlr.press/v229/simeonov23a.html">PMLR</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 크기 조정</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-a6-노이즈와-보정-횟수가-복수-최적해에-미치는-영향">Fig. A6 · 노이즈와 보정 횟수가 복수 최적해에 미치는 영향</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2307.04751v1#A7.F6" class="paper-img-link"></a>
</div>
<div class="fig-read">
<strong>그림 읽는 순서</strong>
<p>행마다 A값으로 학습 timestep과 추론 iteration의 대응을 다르게 정했다. 위는 추가 무작위 변환 없이, 아래는 점차 줄어드는 외부 노이즈를 사용한 예다. A=1에서는 노이즈 없이 두 슬롯만 발견한 예가, 노이즈를 넣으면 네 슬롯을 발견한다.</p>
<strong>해석 및 한계</strong>
<p>처음부터 작은 보정만 오래 실행하면 잘못된 국소해에 수렴할 수 있고 너무 큰 보정 위주면 여러 해가 하나로 뭉칠 수 있다. 분산을 적절히 줄이는 이유다. 이 그림은 연구자가 제시한 특정 사례이며 모든 환경의 정량 성능은 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2307.04751v1#A7.F6">Simeonov et al., 2023, 원문 그림</a> · <a href="https://proceedings.mlr.press/v229/simeonov23a.html">PMLR</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 크기 조정</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-4-실제-로봇-캔-적층책-삽입컵-걸기">Fig. 4 · 실제 로봇: 캔 적층·책 삽입·컵 걸기</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2307.04751v1#S5.F4" class="paper-img-link"></a>
</div>
<div class="fig-read">
<strong>그림 읽는 순서</strong>
<p>(A) 캔을 서로 다른 위치에 쌓거나 둔다. (B) 책을 열린 슬롯에 삽입한다. (C) 컵을 걸 수 있는 여러 위치를 찾는다. 각 작은 인셋은 작업 전 관측, 이어지는 사진은 실행 예시다.</p>
<strong>해석 및 한계</strong>
<p>모델이 최종 pose를 제안해도 파지/IK/경로 계획과 사전 배치 offset이 별도다. Appendix A8에서 다양성을 촬영하기 위한 실행 후보 사람 선택을 명시한다. 실물 사례를 전체 무인 성공률로 해석하면 안 된다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2307.04751v1#S5.F4">Simeonov et al., 2023, 원문 그림</a> · <a href="https://proceedings.mlr.press/v229/simeonov23a.html">PMLR</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 크기 조정</figcaption>
</figure>

<figure class="paper-evidence quantitative">
<h4 id="원문-table-1-시뮬레이션-재배치-성공률">원문 Table 1: 시뮬레이션 재배치 성공률 (%)</h4>
<div class="scroll">
<table>
<thead>
<tr class="header">
<th>방법</th>
<th>쉬운 걸기</th>
<th>중간 걸기</th>
<th>책장</th>
<th>복수 걸기</th>
<th>캔 적층</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>C2F-QA</td>
<td>31</td>
<td>31</td>
<td>57</td>
<td>26</td>
<td>51</td>
</tr>
<tr class="even">
<td>NSM-base + CVAE</td>
<td>–</td>
<td>39</td>
<td>17</td>
<td>27</td>
<td>19</td>
</tr>
<tr class="odd">
<td>RPDiff</td>
<td>92</td>
<td>83</td>
<td>94</td>
<td>86</td>
<td>85</td>
</tr>
</tbody>
</table>
</div>
<figcaption>원문 Table 1의 비교 일부 재구성. NSM-base는 원 NSM의 SDF 및 discriminator를 제외한 구성이라고 명시되므로 원 NSM 전체와 직접 비교해서는 안 된다. 논문 실험의 시뮬레이션 성공률이지 실물 산업 성능이 아니다.</figcaption>
</figure>

<figure class="paper-evidence quantitative">
<h4 id="원문-fig.3b-책장-삽입-scene-crop을-변경하면">원문 Fig.3(b) · 책장 삽입: scene crop을 변경하면?</h4>
<div class="result-bar">
<span>전체 장면</span>
<div class="bartrack">
<em></em>
</div>
<strong>62%</strong>
</div>
<div class="result-bar">
<span>고정 crop</span>
<div class="bartrack">
<em></em>
</div>
<strong>92%</strong>
</div>
<div class="result-bar">
<span>가변 crop</span>
<div class="bartrack">
<em></em>
</div>
<strong>94%</strong>
</div>
<figcaption>같은 모델 계열 내 시뮬레이션 비교. 크롭을 크고 작게 하는 전략이 전체 장면보다 유리했다. 처음부터 너무 작게 자르면 좋은 슬롯을 놓칠 수 있다.</figcaption>
</figure>

**실험 읽기.** §5.2에서 GT 자세와 3.5cm 위치·5° 회전 이내를 적중으로 정의하고 K=32에서 가능한 모드의 평균 절반 이상을 찾았다. Appendix A7: 최종 분류기 사용/미사용 시 평균 성공률 88/83%, 추가 노이즈 사용/미사용 평균 (성공률, recall)은 (88%,44%)/(83%,36%). 서로 다른 비교이므로 합산하지 않는다. 이 수치의 위치 허용치는 정밀 산업 끼워넣기 허용오차가 아니다. [Appendix A7](https://arxiv.org/html/2307.04751v1#A7).

**연구 인사이트.** ① 여러 시작점을 생성해 각각 정밀화한다는 아이디어가 이미 실제 로봇 배치 연구의 주요 설계로 쓰인다. ② 학습된 pose-diffusion을 먼저 baseline으로 사용하고, 같은 후보 수에서 최종 score ranking만 하는 경우와 score/SDF gradient를 정밀화에 넣는 경우를 비교하자. ③ 이 연구는 기하 형태를 학습하지만 명시적 접촉 물리나 시간에 따른 상태 전이를 예측하지 않는다(§7/A8). 컵 손잡이가 후크를 조금만 빗나가도 지지가 실패할 수 있으므로 접촉/SDF/미래 상태 검증이 후속 연구의 빈자리다.

후속 논문 06 / 10

### TAX-DPD (2026) \| 다중 해를 유지하고 점 단위로 정밀하게 배치하기

**Disentangled Point Diffusion for Precise Object Placement** · Lyuxing He, Eric Cai, Shobhit Aggarwal, Jianjun Wang, David Held (CMU / ABB). 저자 프로젝트는 ICRA 2026으로 표기; 원문 [arXiv v1, 2026-04-13](https://arxiv.org/abs/2604.11793). [프로젝트 시연](https://3dgp-icra2026.github.io/) · [공식 코드](https://github.com/lyuxinghe/TAX-DPD) (공개 저장소 확인, 설치/학습/평가 설명과 사전학습 가중치는 README 로드맵에 기재; 이 조사에서 재현하지 않음).

> **왜 이 논문인가?** 우리가 논의한 단일 Gaussian CEM의 모드 소실 문제를 전역 GMM으로 피하고, 정밀화를 별도 diffusion으로 수행한다. 특히 AnyPlace·RPDiff처럼 6D 상대 자세를 직접 생성하는 대신, 목표 점군 자체를 생성한 뒤 강체 자세를 역산하는 전략을 비교한다. 시뮬레이션뿐 아니라 mm 수준의 산업용 커넥터 삽입을 실제 로봇으로 검증했다는 점도 중요하다.

**쉬운 예:** 책장에 책을 넣는다고 하자. 빈칸이 왼쪽과 오른쪽 두 곳이라면 중앙 한 곳을 목표로 평균 내면 곤란하다. 먼저 두 빈칸을 각기 유효한 모드로 남기고, 선택한 빈칸 근처에서 책의 각 점이 정확히 어디로 가야 하는지 추론한 다음, 그 점들의 대응으로 강체의 위치·회전을 계산한다.

<figure class="paper-evidence">
<h4 id="fig.-2-전역-gmm-국소-분리-diffusion-아키텍처">Fig. 2 · 전역 GMM + 국소 분리 diffusion 아키텍처</h4>
<p><a href="https://arxiv.org/html/2604.11793v1#S3.F2">원문 Fig. 2 · 전역 GMM + 국소 분리 diffusion 아키텍처 직접 보기 ↗</a> (그림 재배포 권리 미확인으로 링크 제공)</p>
<div class="fig-read">
<strong>그림을 읽는 순서 / 해석</strong>
<p>왼쪽 파란 물체 점군과 주황 장면 점군을 각각 인코딩한 뒤, scene token이 object token을 cross-attention으로 참조한다. GMM decoder가 장면 점마다 가중치 wᵢ와 3D offset rᵢ를 출력한다. 초록 가중치/잔차 시각화에서 고르는 중심 ĝ는 목표의 대략적 질량중심이 아니라 기하학적 점군 centroid이다. 오른쪽에서는 현재 추정한 배치와 장면을 합쳐 reconstruction embedding을 만들고, 초기 물체 및 변형량의 embedding을 함께 DiT에 넣는다. shape decoder(파랑)와 frame decoder(빨강)가 점군 외형·자세와 이동 중심을 따로 정밀화하며, 합쳐진 추정 점군을 다음 denoising step에 다시 입력한다. 반복이 한 번의 transformer layer 통과로 끝나는 것이 아니다.</p>
</div>
<figcaption>출처: <a href="https://arxiv.org/html/2604.11793v1#S3.F2">He et al., 2026, 원문 Fig. 2</a> · 크기 조정; 원문 arXiv 비독점 배포 라이선스. 개인 학습·분석 외 재배포 권리 미확인.</figcaption>
</figure>

#### 입력 → 출력: 2단계 스케일 분해

1.  **Global initialization.** 물체 분할 점군 Pₒ, 나머지 장면 점군 Pₛ 입력. 한 번의 feed-forward 추론으로 각 장면점 pᵢ에 3D 잔차 rᵢ, 혼합 가중치 wᵢ를 부여한다. Gaussian 중심 μᵢ=pᵢ+rᵢ, 분산은 고정. 학습은 목표 centroid가 이 혼합 분포 안에서 높은 확률을 갖도록 음의 로그우도를 최소화한다. 추론 때는 가중치에 따라 *각 Gaussian의 평균 중 하나를 범주형 샘플링*한다. Gaussian 내부 난수를 연속으로 뽑는다는 뜻은 아니다. 장면 포인트가 1024개라면 최대 1024개의 중심 후보를 표현한다(동일 모드에 여러 점이 수렴할 수 있음).
2.  **Local disentangled point diffusion.** ĝ 기준으로 이동한 입력 점군에서 목표 점군을 평균이 0인 물체 형상 φ (Nₒ×3, 강체에서는 회전/비강체에서는 변형)와 국소 중심 ρ (3)로 분리한다. P\*<sub>world</sub>=ĝ+ρ+φ. 둘에 같은 noise schedule의 Gaussian 잡음을 별도로 주고, 형상에는 회전 잡음도 추가하여 정답 배치를 복원하는 방법을 학습한다. DiT가 장면 토큰을 참고하고 2개 head에서 φ,ρ를 반복 복원한다. Table V 기준 DiT 5개 블록, head 4개, hidden 128, diffusion step 100. Table VI 기준 책/선반 예에서 물체 512점, 환경 1024점이다(모든 과제 동일한 수는 아님).
3.  **강체 변환 T 추정.** 입력점과 목표점이 인덱스별 대응이 있으므로 RANSAC-SVD로 하나의 SE(3) 변환으로 투영한다. 각 점을 독립 복원하는 방식은 강체 규칙을 자동 보장하지 않기 때문이다. 이어서 로봇의 pre-insertion target과 motion planner를 거쳐 실행한다. 목표 점군 예측 그 자체는 궤적이나 release 후 물리 상태의 예측이 아니다.

**SE(3) diffusion과의 차이:** 직접 R,t를 denoise하면 처음부터 모든 점이 같은 강체 변환을 따르는 장점이 있다. 하지만 새로운 물체 형상·좌표 기준이 달라질 때 저차원 자세 표현만으로 미세한 맞물림 관계를 학습하는 것이 어렵다는 것이 저자 가설이다. TAX-DPD는 점 대응을 먼저 얻으므로 경계와 접촉부의 국소 형상을 더 세밀하게 다룰 수 있지만, 출력 점의 강체 불일치·이상치를 후처리해야 한다. 국소 초기 프레임은 학습 때 정답 centroid에 잡음을 더해 만들고, 실제 추론 시 GMM이 다른 모드나 국소 복원 영역 밖을 선택하면 그대로 실패할 수 있다.

#### 실험 수치로 가설 검토하기

PyBullet RPDiff 다섯 과제(컵 걸기 3종, 책 꽂기, 캔 쌓기)에서 각 과제별 100회씩 미학습 형상·배치로 시험했다. 성공은 삽입 controller 실행 후 최종 simulator 상태로 판단한다. 논문 표의 결과를 비율→%로 변환했다.

<div class="scroll">

| 비교                                | 평균 성공률 | 해석                                                  |
|-------------------------------------|-------------|-------------------------------------------------------|
| TAX3D                               | 48%         | 점 단위 diffusion baseline                            |
| RPDiff (classifier 재순위 없음)     | 83%         | 일반 생성 후보 그대로                                 |
| RPDiff (원 논문 방식)               | 88%         | classifier로 후보 선택                                |
| 분리 diffusion 제거                 | 72%         | 위치를 형상과 함께 직접 생성                          |
| Dense GMM 제거                      | 83%         | 장면 centroid로 초기점 고정                           |
| 동일 모델의 SE(3) diffusion variant | 93%         | 형상 diffusion을 회전 diffusion으로 교체              |
| **TAX-DPD 전체**                    | **97%**     | 분리 복원 + 전역 GMM; classifier 재순위 없는 one-shot |

</div>

<figure class="paper-evidence">
<h4 id="table-i-다섯-rpdiff-과제-평균-성공률-재구성">Table I · 다섯 RPDiff 과제 평균 성공률 (재구성)</h4>
<figcaption>원문 <a href="https://arxiv.org/html/2604.11793v1#S4.T1">Table I</a>의 수치만 새로 그린 도식이다. 막대가 길수록 평균 성공률이 높다. 동일 아키텍처 내 제거/교체 실험은 갈색, 전체 제안법은 청록색으로 표시했다.</figcaption>
</figure>

출처: [원문 Table I](https://arxiv.org/html/2604.11793v1#S4.T1) 수치 재구성. 비교군 RPDiff는 원 논문의 보고값을 인용한 것으로 완전히 동일하게 재학습한 독립 재현은 아니다.

<div class="scroll">

| Table II                  | 고정 컵 OneMug | 다양한 미학습 형상 ManyMugs |
|---------------------------|----------------|-----------------------------|
| 동일 구조 SE(3) diffusion | 97%            | 89%                         |
| Point diffusion           | 98%            | 95%                         |

</div>

같은 컵이면 큰 차이가 없지만, 미학습 컵·랙 기하의 변화가 크면 point diffusion의 차이가 6%p로 커진다. 이 비교가 '점 공간이 회전 좌표보다 항상 우월하다'는 결론보다 정확하다. [원문 Table II](https://arxiv.org/html/2604.11793v1#S5.T2).

<figure class="paper-evidence">
<h4 id="fig.-4-후보-샘플-수에-따른-coverageprecision">Fig. 4 · 후보 샘플 수에 따른 Coverage–Precision</h4>
<p><a href="https://arxiv.org/html/2604.11793v1#S5.F4">원문 Fig. 4 · 후보 샘플 수에 따른 Coverage–Precision 직접 보기 ↗</a> (그림 재배포 권리 미확인으로 링크 제공)</p>
<div class="fig-read">
<strong>그림을 읽는 순서 / 해석</strong>
<p>가로축 coverage는 가능한 정답 중 하나라도 K개 후보에 가까운 정답의 비율, 세로축 precision은 K개 예측 중 유효 정답에 가까운 후보의 비율이다. 따라서 precision은 mm 거리 오차가 아니고 성공률과도 별개다. K가 4→256 증가하면 파란 제안법은 대체로 오른쪽으로 이동하면서 높은 precision을 유지하는 반면, 보라 w/o GMM은 0.7대에 머문다. 주황 RPDiff와 초록 TAX3D도 각각 표시했다. 핵심은 “후보를 많이 뽑는 것” 뿐 아니라 초기 분포가 여러 가능 영역에 제대로 질량을 분산하면서 각 후보를 정밀하게 해야 한다는 점이다.</p>
</div>
<figcaption>출처: <a href="https://arxiv.org/html/2604.11793v1#S5.F4">He et al., 2026, 원문 Fig. 4</a> · 크기 조정; 원문 arXiv 비독점 배포 라이선스. 개인 학습·분석 외 재배포 권리 미확인.</figcaption>
</figure>

#### 실로봇 증거: 커넥터 끼우기

Yaskawa GP4 6-DOF 로봇에 손목·측면 카메라, NIST Assembly Task Board 1 커넥터. 삽입면을 근거리로 얻고 물체/장면은 수동 정의된 3D bounding box로 crop했다. 성공 시연은 커넥터 유형별 20개(16 train/4 validation). 새 시험은 과제마다 20회, 무작위 초기 파지 변화(회전 ±10°, x ±5mm, z +5mm)에서 수행했다. 최종 삽입의 정렬·끼워짐 성공을 사람 관찰로 판정.

<figure class="paper-evidence">
<h4 id="fig.-5c-ssd-삽입-전후-실제-로봇-장면">Fig. 5(c) · SSD 삽입 전후 실제 로봇 장면</h4>
<p><a href="https://arxiv.org/html/2604.11793v1#S5.F5.sf3">원문 Fig. 5(c) · SSD 삽입 전후 실제 로봇 장면 직접 보기 ↗</a> (그림 재배포 권리 미확인으로 링크 제공)</p>
<div class="fig-read">
<strong>그림을 읽는 순서 / 해석</strong>
<p>Fig. 5(c) SSD 삽입 예에서 위는 삽입 시작 전, 아래는 삽입 후 실제로 꽂혀 있는 장면이다. 이 그림은 성공 시연의 예라 모든 회차가 성공했다는 뜻은 아니다. 실제 20회 중 17회 성공했다. 높이가 긴 SSD는 작은 회전 오차가 그리퍼 위치의 더 큰 오차로 연결되기 때문에 단순 translation 정확도만으로 판단할 수 없다.</p>
</div>
<figcaption>출처: <a href="https://arxiv.org/html/2604.11793v1#S5.F5.sf3">He et al., 2026, 원문 Fig. 5(c)</a> · 크기 조정; 원문 arXiv 비독점 배포 라이선스. 개인 학습·분석 외 재배포 권리 미확인.</figcaption>
</figure>

<div class="scroll">

| 실제 삽입 20회씩        | TAX-Pose    | TAX-DPD      | 평균 위치 오차 (mm) 기존→제안         | 회전 오차 (°) 기존→제안 |
|-------------------------|-------------|--------------|---------------------------------------|-------------------------|
| Waterproof 단일         | 16/20 (80%) | 20/20 (100%) | 1.04→0.72                             | 1.64→1.18               |
| DSUB-25 단일            | 16/20 (80%) | 16/20 (80%)  | 0.93→1.00                             | 3.16→1.36               |
| SSD 단일                | 0/20 (0%)   | 17/20 (85%)  | 16.18→2.75                            | 13.81→2.77              |
| Waterproof 두 유효 슬롯 | 미보고      | 18/20 (90%)  | 하나의 canonical target이 없어 미보고 |                         |

</div>

출처: [원문 Table III](https://arxiv.org/html/2604.11793v1#S5.T3)·[Appendix S4](https://arxiv.org/html/2604.11793v1#A4). 위치·각도 오차는 예측 그리퍼 목표 pose 측정이며 공장 내 반복정밀도 보장값이 아니다. DSUB-25는 성공률 동률이고 위치 오차도 악화되어 모든 조건 우월은 아니다.

#### 해석과 한계

원문에서 검증한 범위와 새로운 적용 환경은 구분해야 한다. 공개 결과만으로 다른 과제의 정확도나 안전을 보장할 수 없다.

후속 논문 07 / 10

<div id="followup-reorientdiff" class="paper-gallery">

### ReorientDiff (ICRA 2024) · Diffusion의 각 단계에서 평가 모델 gradient로 자세를 개선한다

<div class="rl-source-mini">

**원전 · ReorientDiff**  
<a href="https://arxiv.org/pdf/2303.12700v2#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a> · 위 첫 페이지 캡처와 함께 읽기

</div>

토론과의 직접 연결 · 미래 실행 가능성 + 미분 가능한 스코어링 + 역확산 정밀화

**선정 이유:** 이번 토론에서 제안한 방식과 특히 가까운 선행 사례다. 후보를 모두 생성한 뒤 평가만 하는 방식이 아니라 *후보 자세가 만들어지는 과정 자체에서 평가 모델의 기울기를 활용*한다. 단, 목표는 배치의 정적 접촉/SDF가 아니라 중간 자세를 거친 재파지와 목표 배치다.

Utkarsh A. Mishra, Yongxin Chen, Georgia Tech. [공식 연구실 발표 정보(ICRA 2024)](https://flair.ae.gatech.edu/project/reorientdiff/) · [arXiv v2 (2023-09-15)](https://arxiv.org/abs/2303.12700v2) · [저자 프로젝트](https://umishra.me/ReorientDiff/). 수치·그림은 CC BY 4.0인 arXiv v2 기준.

<figure class="paper-evidence">
<h4 id="fig.-1-목표-자세를-직접-만들기-어려운-이유">Fig. 1 · 목표 자세를 직접 만들기 어려운 이유</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2303.12700v2#S1.F1" class="paper-img-link" target="_blank" rel="noopener"></a>
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>파란 물통과 드릴을 가운데 선반에 특정 방향으로 놓는다. 왼쪽에서 현재 자세로 흡착한 뒤 중간 위치에 놓고, 물체가 중력의 영향을 받아 정착하면, 새로운 잡는 방향으로 다시 집어 선반에 배치한다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>중간 자세 자체가 안정적인지가 아니라, 놓은 뒤 형상이 어떻게 정착하고 다음 잡기와 최종 배치가 가능한지가 중요하다. 그림은 시뮬레이션 장면이며 산업 장비의 실증이 아니다.</p>
</div>
<figcaption>출처: Mishra &amp; Chen, ReorientDiff (arXiv:2303.12700v2, 2023), <a href="https://arxiv.org/html/2303.12700v2#S1.F1">Fig. 1</a> · <a href="https://arxiv.org/pdf/2303.12700v2#page=2">PDF 2쪽</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 도판 영역 발췌 및 JPEG 크기 조정.</figcaption>
</figure>

#### 01 \| 문제를 어떻게 쪼갰나

현재 자세에서 곧바로 목표 자세로 옮길 수 없는 경우, 중간 자세 q를 선택한다. q로 놓을 수 있는지뿐 아니라 해제 후 다음 파지가 가능하고 목표 위치까지 옮길 수 있는지를 동시에 고려한다. 현재 상태의 안정만 볼 때와 다른 문제다. 예를 들어 드릴을 옆으로 눕히면 정착은 잘하더라도 다음 흡착 위치가 가려질 수 있다. 두 단계의 가능성을 모두 고려하는 것이 핵심이다.

<figure class="paper-evidence">
<h4 id="fig.-2-두-가지-guidance를-반복적으로-결합하는-구조">Fig. 2 · 두 가지 guidance를 반복적으로 결합하는 구조</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2303.12700v2#S2.F2" class="paper-img-link" target="_blank" rel="noopener"></a>
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>아래 (b)에서는 RGB-D 장면과 문장을 CLIP·공간 인코더에 넣어 장면-태스크 임베딩 Φ를 만든다. 목표 물체와 선반 목표 자세를 예측하여 현재 잡기 후보 η₁, 최종 놓기를 위한 잡기 후보 η₂를 만든다. Transformer score network는 noisy pose qₖ와 단계 k를 받아 Φ를 cross-attention으로 반영한다. 위 (a)는 역확산에서 분포 기반 보정(CFG)과 두 feasibility score의 gradient 보정을 매 단계 결합하는 흐름이다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>학습된 prior에서 유효할 법한 여러 위치를 뽑더라도 사용할 로봇·잡는 자세가 다르면 가능 여부가 달라진다. Diffusion과 평가 모델이 분리되어 있어 추론 때 다른 η를 넣어 후보 분포를 다시 유도할 수 있다.</p>
</div>
<figcaption>출처: Mishra &amp; Chen, ReorientDiff (arXiv:2303.12700v2, 2023), <a href="https://arxiv.org/html/2303.12700v2#S2.F2">Fig. 2</a> · <a href="https://arxiv.org/pdf/2303.12700v2#page=3">PDF 3쪽</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 도판 영역 발췌 및 JPEG 크기 조정.</figcaption>
</figure>

#### 02 \| 입력과 출력, 학습 데이터

<div class="scroll">

| 모듈                       | 입력                                                    | 출력과 학습                                                                                                           |
|----------------------------|---------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| Scene-task encoder         | 상부 RGB 영상, 높이맵, 언어 지시                        | CLIP 사전학습 특징(동결)과 공간 표현 결합 → Φ, 목표 물체 분할 및 최종 위치/자세 예측                                  |
| Grasp sampler              | 분할된 높이맵에서 구축한 점군/표면 법선, 목표 물체 메시 | 흡착으로 잡기 위한 η₁, η₂ 표본. 목표 물체의 메시가 알려져 있다고 가정한다.                                            |
| Conditional pose diffusion | 장면-태스크 Φ, noisy pose qₖ, 단계 k                    | 노이즈 예측 ε; 성공한 재배향 자세로만 확산모델 학습, 여러 모드의 자세 prior 모델링                                    |
| Feasibility M₁ / M₂        | 각각 ηᵢ, 제안 중간 자세 q, Φ                            | ① 현재→중간 놓기 성공 점수 ② 중간 자세에서 놓은 후 다음 파지 및 최종 배치가 가능할 점수. 이진 성공 레이블을 학습한다. |

</div>

PyBullet과 OMPL 기반 경로 계획으로 다양한 YCB 물체 및 목표를 다루어 약 4만 후보 자세를 샘플링했다. 두 단계의 충돌 없는 이동 및 성공 여부를 데이터화하고, 판정기(M₁, M₂)에는 성공/실패 레이블, diffusion에는 성공 자세를 활용했다. 두 점수는 동역학을 별도 궤적으로 예측하지 않고 시뮬레이션의 실행 결과를 점수에 간접적으로 반영한다. 논문에서 명시한 데이터/학습 절차를 넘어서는 최적화 설정과 자세 파라미터의 구체적인 차원은 확인하지 못했다.

#### 03 \| 점수의 미분을 어디에 사용하나? (V-A, V-B)

**CFG(Classifier-free guidance)**는 같은 확산모델의 조건 입력 유무에 따른 노이즈 예측 차이를 이용한다. 외부 물리 평가 모델이 없는 상태에서도 장면·작업 조건에 맞게 q를 유도한다. 반면 **feasibility gradient guidance**는 별도 학습된 M₁/M₂가 예측한 성공 가능성을 높이도록 역확산의 방향을 매 단계 수정한다. 서로 동일한 개념이 아니다.

    ε̃ₖ = εθ(qₖ, Φ) + w_c [εθ(qₖ, Φ) − εθ(qₖ, ∅)]    # CFG, 식(6)
    q̂₀ᵏ = (qₖ − √(1−ᾱₖ) ε̃ₖ) / √ᾱₖ                  # 현재 단계 clean pose 예측, 식(9)
    E = ∑ᵢ wᵢ [1 − Mᵢ(y | ηᵢ, q̂₀ᵏ, Φ)]²
    gₖ = −βₖ ∇qₖ E
    εₖ = ε̃ₖ − √(1−ᾱₖ) gₖ                              # feasibility guidance, V-B
    qₖ₋₁ = DDIM(qₖ, εₖ, k)                             # 다음 denoising 단계

중요한 점은 noisy pose 자체를 물리 점수 모델에 곧바로 넣는 것이 아니라, 그 단계에서 예상한 clean pose q̂₀ᵏ를 두 모델로 평가하고 qₖ에 대한 gradient를 구한다는 것이다(원문 수식 기준; 가중치를 추론에서 갱신하는 학습 과정 아님). 이렇게 얻은 방향이 DDIM 역확산의 다음 단계에 반영된다. 최종 출력 자세만 마지막에 몇 번 gradient ascent하는 방식과 다르다.

직관적 설명(가상 점수): 후보 A는 첫 이동 0.98, 다음 이동 0.15; 후보 B는 0.85, 0.90으로 두 단계가 고르게 좋다고 하자. w₁=w₂=1인 위 비용 E는 A 약 0.723, B 약 0.033이다. 따라서 B 주변으로 샘플을 유도한다. 논문의 실제 측정값이나 두 단계의 성공 확률을 곱한 값은 아니다.

<figure class="paper-evidence">
<h4 id="fig.-4-역확산의-단계별-결과-여러-후보가-어떻게-좁혀지는가">Fig. 4 · 역확산의 단계별 결과: 여러 후보가 어떻게 좁혀지는가</h4>
<div class="paper-img-grid">
<a href="https://arxiv.org/html/2303.12700v2#S5.F4" class="paper-img-link" target="_blank" rel="noopener"></a>
</div>
<div class="fig-read">
<strong>① 그림은 이렇게 읽자</strong>
<p>각 열의 k=20,12,4,0은 서로 다른 denoising 단계이며 시간 순서로 보자. 위쪽 행은 feasibility-guided, 아래쪽 행은 CFG만 적용한 비교다. 여러 개의 색상 겹침은 샘플된 자세들이다. Guided 쪽은 그림에서 더 뚜렷한 후보 집합을 생성하며 저자는 feasible pose 쪽으로 분산이 감소한다고 해석한다.</p>
<strong>② 그래서 무엇을 알 수 있나?</strong>
<p>점마다 놓는 방향과 위치가 다른 분포를 모델링하는 방식이다. 한 번 이동하는 로봇 궤적의 영상이 아니다. 여기서 다양한 후보가 한 점으로 지나치게 몰리는지, 실제 가능한 모드가 얼마나 유지되는지는 별개 검증이 필요하다.</p>
</div>
<figcaption>출처: Mishra &amp; Chen, ReorientDiff (arXiv:2303.12700v2, 2023), <a href="https://arxiv.org/html/2303.12700v2#S5.F4">Fig. 4</a> · <a href="https://arxiv.org/pdf/2303.12700v2#page=6">PDF 6쪽</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · 원문 도판 영역 발췌 및 JPEG 크기 조정.</figcaption>
</figure>

#### 04 \| 실제 실험 수치 (시뮬레이션)

<div class="scroll">

| 방법                                     | 중간 자세 성공 (%) | 최종 놓기 성공 (%) | 전체 작업 성공 (%) | 계획 시간(s) |
|------------------------------------------|--------------------|--------------------|--------------------|--------------|
| Random                                   | 43.4               | 40.8               | 40.0               | 미제시       |
| ReorientBot (rejection sampling)         | 97.9               | 95.1               | 93.2               | 2.5          |
| ReorientDiff, CFG만                      | 97.4               | 92.3               | 90.8               | 0.30         |
| ReorientDiff, CFG + feasibility guidance | 98.9               | 96.5               | 95.2               | 1.05         |

</div>

<figure class="paper-evidence quantitative">
<h4 id="table-i-전체-작업의-성공률-guidance-적용-효과">Table I · 전체 작업의 성공률, guidance 적용 효과</h4>
<div class="result-bar">
<span>Random</span>
<div class="bartrack">
<em></em>
</div>
<strong>40%</strong>
</div>
<div class="result-bar">
<span>ReorientBot</span>
<div class="bartrack">
<em></em>
</div>
<strong>93.2%</strong>
</div>
<div class="result-bar">
<span>CFG만</span>
<div class="bartrack">
<em></em>
</div>
<strong>90.8%</strong>
</div>
<div class="result-bar">
<span>CFG + gradient</span>
<div class="bartrack">
<em></em>
</div>
<strong>95.2%</strong>
</div>
<figcaption>자체 재시각화 · <a href="https://arxiv.org/html/2303.12700v2#S6.T1">원문 Table I</a>, <a href="https://arxiv.org/html/2303.12700v2#S6.T3">시간 Table III</a>. 100개 초과 설정, 세 random seed 중 한 번 성공 시 인정. 40개 표본 중 top-10 선택. 최종 목표 자세와 놓은 뒤 물체 자세 차이로 평가. sim 결과이며 단일 시도 정확도나 현장 성공률이 아니다.</figcaption>
</figure>

동일 diffusion 기준 feasibility gradient 추가로 전체 성공률 +4.4%p, 계획시간 0.30→1.05초(약 3.5배)다. ReorientBot 대비 +2.0%p, 시간 2.5→1.05초. 또 K=10으로 줄이면 93.9%, K=20이면 95.2%였다([Table II](https://arxiv.org/html/2303.12700v2#S6.T2)). 따라서 정밀/성공률과 추론 시간을 함께 비교하는 것이 중요하다. 선반 높이 분류에는 사후 반올림이 적용되어 있어 일반적인 미세 공차 삽입 성공과는 구분한다. 저자는 중간 자세 성공 지표가 baseline과 다른 의미일 수 있다고 명시했다.

#### 해석과 한계

원문에서 검증한 범위와 새로운 적용 환경은 구분해야 한다. 공개 결과만으로 다른 과제의 정확도나 안전을 보장할 수 없다.

</div>

후속 논문 08 / 10

<div id="nsm-followup" class="follow-paper">

### Neural Shape Mating (NSM, CVPR 2022) · SDF를 보조 학습시키면 자세 추정이 좋아지는가?

**선정 이유:** 지금 논의한 「점군에서 형상을 디코딩하고 SDF로 평가하면 어떨까?」의 가장 가까운 선행 연구 중 하나다. 다만 NSM은 **SDF를 추론 중 침투 비용으로 최적화한 논문은 아니다.** 형상 재구성 능력이 좋은 특징을 학습하게 만드는 보조 태스크로 사용했다. 따라서 이 모델을 그대로 가져오는 것보다 SDF의 역할을 분리해 확장하는 것이 핵심이다.

논문: [arXiv:2205.14886v1 (2022-05-30)](https://arxiv.org/abs/2205.14886) · [CVPR 2022 출판본](https://openaccess.thecvf.com/content/CVPR2022/html/Chen_Neural_Shape_Mating_Self-Supervised_Object_Assembly_With_Adversarial_Shape_Priors_CVPR_2022_paper.html) · [공식 코드](https://github.com/pairlab/NSM)

#### 1. 무엇을 하는 모델인가?

서로 잘 맞는 두 물체 조각 A와 B가 무작위 위치·자세에 있다. 각각의 점군에서 두 조각의 접합부를 알아내고, 물체 전체를 복원하는 각 조각의 회전·이동(두 개 SE(3) Pose)을 직접 예측한다. ICP가 같은 표면을 포개는 문제라면, NSM은 서로 다른 두 물체의 표면 일부를 맞추어 조립하는 문제다. 물체를 한 곳에 놓는 우리 과제와 달리, 이 논문은 원래 한 물체였던 두 조각을 맞추는 정적인 형상 적합 문제에 집중한다.

<figure class="paper-evidence">
<h4 id="fig.-2-점군-특징-자세-예측-sdf-형상-판별">Fig. 2 · 점군 특징 → 자세 예측 / SDF / 형상 판별</h4>
<div class="orig-link">
<a href="https://arxiv.org/html/2205.14886v1#S4.F2">원문 Figure 2 직접 보기 ↗</a><br />
저장소용 사본: 원문 그림 재배포 권리 미확인, 아래 읽기 안내 및 수치 재시각화 제공.
</div>
<div class="fig-read">
<p><strong>읽는 순서:</strong> 왼쪽 E(DGCNN)는 두 조각의 점별 특징을 1,024차원으로 만든다. 위쪽 T(Transformer)는 각 조각 내부 self-attention과 상대 조각에 대한 cross-attention으로 어떤 표면끼리 맞는지 탐색한다. 특징을 풀링한 뒤 R(regressor)이 각 조각의 회전과 이동을 출력한다. 두 변환을 적용해 오른쪽처럼 하나의 점군 Ppred를 구성한다.</p>
<p>아래 녹색 F는 각 조각의 전역 특징과 임의의 query 좌표 p=(x,y,z)를 받아 signed distance 스칼라를 예측한다. 오른쪽 D는 예측 조립 결과와 정답 조립 결과를 구별하는 학습용 discriminator다. 빨간 loss 기호가 학습 경로다. 추론에서 SDF나 D를 합산하여 자세 후보를 반복 최적화하는 구조가 아니다.</p>
</div>
<figcaption>Chen et al., CVPR 2022 · <a href="https://arxiv.org/html/2205.14886v1#S4.F2">Fig. 2 원문</a> · 원문 그림 링크.</figcaption>
</figure>

#### 2. 학습은 세 갈래, 추론은 한 갈래

| 구성                      | 학습 역할                                                              | 추론 역할                                                              |
|---------------------------|------------------------------------------------------------------------|------------------------------------------------------------------------|
| Pose head                 | 합성 정답 회전·이동에 맞게 학습                                        | 두 pose를 한 번 직접 출력                                              |
| Implicit SDF head         | 각 조각의 거리장을 회귀하여 encoder가 형상을 잘 표현하도록 보조 학습   | 원 논문의 자세 산출 규칙에서 침투 손실·후보별 보정값으로 사용하지 않음 |
| Adversarial discriminator | 예측 조립체와 정답 조립체 구별. 생성기는 고정된 판별자를 속이도록 학습 | 후보를 반복 점수화하는 CEM/gradient 모듈이 아님                        |

학습 데이터는 11개 범주 1,246개 mesh를 5종 절단 함수(평면·포물·사인·계단·펄스)로 가공해 약 201,590쌍(속 찬 조각 104,350, 속 빈 조각 97,240)을 합성했다. 각 조각에서 표면 1,024점을 샘플링하고 경계 근처 40,000개 query의 정답 SDF를 Fast Winding Numbers로 생성한다. 합성 모델이어서 조립 전 두 조각의 실제 변환을 알고 있다. 학습은 이 정답 pose와 SDF, 형상 판별을 번갈아 사용한다. 이는 인간 시연 없이 데이터를 생성한다는 뜻이지 정답 없는 학습이라는 뜻이 아니다. [§5](https://arxiv.org/html/2205.14886v1#S5) · [Appendix D, Table 4](https://arxiv.org/html/2205.14886v1#A4)

<figure class="paper-evidence">
<h4 id="fig.-4-실제-비교-그림-동일-물체-두-조각의-조립">Fig. 4 · 실제 비교 그림 · 동일 물체 두 조각의 조립</h4>
<div class="orig-link">
<a href="https://arxiv.org/html/2205.14886v1#S4.F4">원문 Figure 4 직접 보기 ↗</a><br />
저장소용 사본: 원문 그림 재배포 권리 미확인, 아래 읽기 안내 및 수치 재시각화 제공.
</div>
<div class="fig-read">
<p><strong>읽는 순서:</strong> 가장 왼쪽 파란/노란 점군이 입력 조각이다. 두 번째 Ground Truth가 원래 붙어 있던 위치다. ICP와 DCP는 노란 조각을 파란 조각 위에 포개는 결과가 나타난다. NSM은 가방의 두 조각을 연결한다. 이는 합성 조각의 기하학적 비교이지 실물 로봇의 삽입 성공 사진이 아니다.</p>
</div>
<figcaption>Chen et al., CVPR 2022 · <a href="https://arxiv.org/html/2205.14886v1#S4.F4">Fig. 4 원문</a> · 원문 그림 링크.</figcaption>
</figure>

#### 3. 실험 해석 · SDF 보조학습 효과를 수치로 확인

논문 Table 1에서 동일 합성 solid shape split(80% 학습/10% 검증/10% 시험)의 회전 MAE는 GNN Assembly 30.42°, NSM 7.61°이다. 회전 오차 약 4배 감소. translation MAE는 각각 125.08×10⁻³, 110.44×10⁻³으로 감소는 상대적으로 작다. 이 숫자는 longest bounding-box length를 1로 정규화한 좌표의 오차이며 mm가 아니다. Shell setting 회전 MAE는 GNN 38.49°, NSM 14.52°이다.

<figure class="paper-evidence">
<h4 id="table-3-합성-solid-조각의-ablation-회전-mae-낮을수록-좋음">Table 3 · 합성 solid 조각의 Ablation (회전 MAE, ° / 낮을수록 좋음)</h4>
<div class="fig-read">
<div style="display:grid;gap:8px;max-width:710px">
<div>
완전 NSM 7.61°
<div style="height:17px;width:8.95%;min-width:4px;background:#316d9b">

</div>
</div>
<div>
SDF loss 제거 11.42°
<div style="height:17px;width:13.42%;background:#d58a22">

</div>
</div>
<div>
판별자 loss 제거 15.04°
<div style="height:17px;width:17.68%;background:#d58a22">

</div>
</div>
<div>
Pose loss 제거 85.09°
<div style="height:17px;width:100%;background:#a85959">

</div>
</div>
</div>
<p>같은 학습·시험 데이터에서 SDF 보조 loss만 제외하면 회전 MAE 11.42°로 증가한다. 완전형 대비 50.1% 악화다. 즉 직접 자세를 학습하면서 형상 복원도 보조하면 성능이 개선됨을 뒷받침한다. Pose loss를 없애면 85.09°이므로 SDF와 판별기만으로 정답 조립을 배웠다는 근거는 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2205.14886v1#S6.T3">Table 3 원문</a>의 보고 수치를 독립 막대그래프로 재구성.</figcaption>
</figure>

일반화는 미학습 box/bag 범주에서 회전 MAE 13.74°(GNN 46.52°), 미학습 포물 절단에서 13.46°(GNN 43.91°)이다(Table 2). 잡음 평가는 평균 0, 표준편차 0.05의 Gaussian noise를 합성 점군에 더해 학습과 시험했다(Fig. 5). 논문 한계는 전체 점군을 가정하고 두 조각만 다루며, 여러 가능한 해가 있어도 하나만 출력한다는 점. 실제 센서의 가림·접촉·마찰 및 로봇 실물 삽입/배치 실험은 이 수치로 증명되지 않는다. [§6](https://arxiv.org/html/2205.14886v1#S6) · [Appendix F](https://arxiv.org/html/2205.14886v1#A6).

#### 해석과 한계

원문에서 검증한 범위와 새로운 적용 환경은 구분해야 한다. 공개 결과만으로 다른 과제의 정확도나 안전을 보장할 수 없다.

</div>

후속 논문 09 / 10

### ContactSDF (2025) · 거리장에서 미래 상태 예측으로

후속 연구 · SDF / 접촉 동역학 / 미분 가능 World Model의 구조적 예시

**선정 이유.** 지금까지는 후보 배치 자세 T를 주고 좋은지 점수를 매기는 모델을 읽었다. 그러나 접촉이 생기는 순간, 운동 방향이 바뀌거나 물체가 미끄러지는 일이 발생한다. ContactSDF는 SDF를 단순한 충돌 손실로 끝내지 않고 접촉 조건을 만족하는 **다음 상태를 예측하는 방법**까지 확장한다. 단, 범용 Vision World Model이 아닌 알려진 형상 위에서 성립하는 물리적 근사 모델이다.

Wen Yang & Wanxin Jin, IEEE Robotics and Automation Letters 10(5), 4212–4219, 2025년 3월 5일 온라인 출판 (5월호), DOI [10.1109/LRA.2025.3548503](https://doi.org/10.1109/LRA.2025.3548503). 설명의 도표·수식은 [arXiv v2 (2025.03.19)](https://arxiv.org/abs/2408.09612v2) 기준. v1은 2024.08.18. 논문 게재 확인. [저자 프로젝트 페이지](https://yangwen-1102.github.io/contactsdf.github.io/) · [공개 실험 코드](https://github.com/asu-iris/ContactSDF)(MuJoCo/CasADi 및 6개 테스트, 저장소 라이선스 별도 확인 필요).

<figure class="paper-evidence">
<h4 id="fig.-1-모델-구조와-실제-로봇의-연속-재배향">Fig. 1 · 모델 구조와 실제 로봇의 연속 재배향</h4>
<p><a href="https://arxiv.org/html/2408.09612v2#S0.F1">원문 Fig. 1 열기 ↗</a> · 원문 라이선스는 비독점 arXiv 배포. 재배포 권리를 확인하지 못해 그림 대신 원문 링크를 제공한다.</p>
<div class="fig-read">
<strong>① 그림 읽는 순서</strong>
<p>왼쪽 상단: 기존 방식은 물체 형상 G와 상태 q로 접촉 거리 φ와 접촉 Jacobian J를 구한다. 아래에서는 제어 입력 u를 받아 다시 제약 최적화를 풀어 다음 상태 q⁺를 구한다. 오른쪽의 ContactSDF는 위·아래 두 연산을 C-SDF와 D-SDF로 바꾼다. 사진의 물체는 AprilTag를 붙인 큐브다. 그래프 검은색 목표 yaw가 90° 간격으로 갱신될 때 파란색 실측 yaw가 추종한다.</p>
<strong>② 해석과 한계</strong>
<p>접촉·마찰을 고려한 예측 모델을 미분 가능한 형태로 만들고 반복 평가하는 것이 핵심이다. 실물 연속 회전은 단일 사례이며 다양한 물체 삽입이나 안전 검증 결과는 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2408.09612v2#S0.F1">Yang &amp; Jin, arXiv v2 원문</a> · 원문 그림 발췌·개인 학습용.</figcaption>
</figure>

#### 무엇을 입력하고 무엇을 출력할까?

<figure>
<div class="flow">
<div class="flowbox s2">
<strong>형상 G + 상태 q</strong><span>볼록 물체 형상·로봇 관절·물체 위치/회전</span>
</div>
<div class="flowbox s1">
<strong>C-SDF</strong><span>거리 φ와 접촉점·Jacobian J 추정</span>
</div>
<div class="flowbox s1">
<strong>D-SDF + 행동 u</strong><span>마찰과 중력·입력에 맞는 다음 속도 v⁺ 근사</span>
</div>
<div class="flowbox s0">
<strong>다음 상태 q⁺</strong><span>위치·자세 적분 후 반복 예측, MPC 점수 계산</span>
</div>
</div>
<figcaption>원리를 재구성한 설명 도식. 원문의 C-SDF 및 D-SDF는 서로 다른 공간의 함수이다.</figcaption>
</figure>

현재 상태 q는 로봇 및 물체의 상태다. Allegro 실험의 예를 들면 물체의 위치 3 + 쿼터니언 4 + 로봇 관절 16 = 총 23차원이며, u는 저수준 PD 제어기에 주는 16차원 관절 변위 명령이다. **네트워크가 점군을 디코딩하는 것이 아니라**, 물체의 다음 위치·자세/로봇 관절을 상태로 예측한다.

#### 1. C-SDF: 기하학 거리장에서 접촉 정보를 구한다

물체를 안에 있는 모든 점이 nᵢᵀx+bᵢ≤0을 만족하는 지지 평면 집합으로 표현한다. 한 점 x가 어떤 평면 바깥에 있는지 계산해서 가장 큰 값을 취하면 바깥쪽 거리의 근사가 된다. 원문 식 (7)–(10)에서는 내부값을 0으로 자른 근사를 logsumexp로 매끈하게 하고, 그 기울기로 가까운 점의 방향을 구한다. 이때 σ는 매끈함과 정확도의 균형을 결정한다.

    d(x) ≈ max(0, maxᵢ(nᵢᵀx+bᵢ))
    C(x) = log(1+Σᵢ exp(σ(nᵢᵀx+bᵢ))) / σ
    x* ≈ x − C(x) ∇ₓC(x)

위에서 x\*는 표면상 최근접점을 근사적으로 계산하는 결과이며 일반 형상에서 정확한 투영은 아니다. 예를 들어 한 평면에서 바깥 5mm인 점은 약 5mm의 거리값과 바깥 방향 기울기를 가진다. 내부에 5mm 침투한 점은 원래 truncated 거리 함수에서 0이므로 같은 방법으로 침투 깊이를 바로 복원할 수 없다. 배치 연구에서 원하는 음수 침투 깊이는 signed mesh field 혹은 별도 학습 field로 분리하는 편이 맞다.

<figure class="paper-evidence">
<h4 id="fig.-2-물체-주변에서-연속적인-거리와-방향을-얻는-방법">Fig. 2 · 물체 주변에서 연속적인 거리와 방향을 얻는 방법</h4>
<p><a href="https://arxiv.org/html/2408.09612v2#S3.F2">원문 Fig. 2 열기 ↗</a> · 원문 라이선스는 비독점 arXiv 배포. 재배포 권리를 확인하지 못해 그림 대신 원문 링크를 제공한다.</p>
<div class="fig-read">
<strong>① 그림 읽는 순서</strong>
<p>(a) 로봇과 바닥 표면의 점을 회색 볼록 물체에 질의한다. (b)는 실제 거리장, (c)는 지지 평면과의 최대 거리를 이용한 근사, (d)(e)는 logsumexp로 부드럽게 만든 근사(각각 큰 σ, 작은 σ)다. 등고선이 바뀌는 모서리를 비교하자.</p>
<strong>② 해석과 한계</strong>
<p>이 C-SDF는 내부를 0으로 자르는 truncated 거리장의 근사다. 음수 침투 깊이까지 표현하는 일반 SDF와 다르다. 배치 점수에는 별도로 음·양 부호를 유지하는 거리장이 필요하다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2408.09612v2#S3.F2">Yang &amp; Jin, arXiv v2 원문</a> · 원문 그림 발췌·개인 학습용.</figcaption>
</figure>

#### 2. D-SDF: 미래 속도를 직접 계산하는 두 번째 거리장

일반적인 접촉 동역학은 마찰과 비침투 조건을 만족하는 속도를 찾기 위한 최적화(QP)를 매 스텝 풀어야 한다. 논문은 그 문제를 질량·강성을 포함하는 Q로 정규화한 공간 z=hQ<sup>1/2</sup>v의 거리장으로 바꾼다. q에서 구한 접촉점마다 다음 순간 비침투/마찰 제약을 정의하고, 그 제약이 만드는 볼록 영역 C(q)에 입력으로 의도한 자유 속도 z<sub>query</sub>를 투영하는 것이다. 식 (11)–(18)의 핵심은:

    Jᵢⱼ(q)v + φᵢ/h ≥ 0     // 접촉 및 마찰의 선형화 제약
    z_query = Q^(−1/2) b(u)  // 제약이 없을 때의 의도된 움직임
    D(z_query) ≈ dist(z_query, C(q))
    z⁺ ≈ z_query − D(z_query) ∇D(z_query)
    v⁺ = Q^(−1/2) z⁺ / h
    q⁺ = integrate(q, h·v⁺)

**직관:** 물체 앞에 손가락이 가로막는 벽처럼 존재하는 경우, 자유 속도가 그 방향으로 밀고 들어가더라도 허용 영역의 거리장 기울기가 움직임을 다른 방향으로 조정한다. 한 번의 명시적인 계산으로 다음 상태를 근사하므로 접촉 조건을 매번 별도 QP로 해결할 필요가 없다. 그러나 근사 투영이므로 실제 물리 제약의 정확한 만족을 보장하지 않는다. D-SDF 기울기는 속도 관련 z 공간에서의 방향이고 C-SDF 기울기는 3D 기하 공간 방향이다.

#### 3. 학습과 제어: 서로 다른 두 최적화

- **학습:** 실제 또는 시뮬레이터에서 (q<sub>k</sub>, u<sub>k</sub>, q<sub>k+1</sub>) 관측을 모은다. q<sub>k+1</sub> 예측 오차를 줄이도록 물체의 정규화 질량행렬 M, 로봇 강성 K, 질량 m, 마찰계수 μ, 평활화 σ 등 물리 모델 파라미터 θ를 보정한다. 손실은 Σ \|\|F<sub>θ</sub>(q,u)−q<sup>real</sup><sub>next</sub>\|\|² (식 20–21). 일반화된 신경 SDF/Transformer를 처음부터 학습하는 것이 아니다.
- **추론/제어:** 현재 상태에서 후보 행동 시퀀스 u<sub>0:H−1</sub>가 만든 미래 상태를 F<sub>θ</sub>로 반복 생성하고, 접촉·목표 위치·회전 오차·제어 비용을 최적화한다. 첫 행동을 실행한 뒤 실제 관측으로 다시 계획하는 폐루프 MPC이다. 계산 절약을 위해 논문의 구현은 한 짧은 MPC horizon 내 접촉 제약 C(q)를 현재 시점의 C(q₀)에 고정한다. 모델 파라미터 θ의 업데이트와 행동 u 최적화는 다르다.

#### 4. 실험 결과: 계산시간을 줄였지만 물리 오차가 무조건 줄지는 않는다

MuJoCo에서 3개 공으로 cube, foambrick, stick을 변위·회전·뒤집기. 각 물체별 7회 임의 목표 평가(회전 5, 뒤집기 2), 동일한 비용함수 및 학습 θ로 QPModel-MPC와 비교. Table II의 결과(평균±논문의 편차 표기).

<div class="scroll">

| 물체      | 위치오차 mm (제안 / QP)  | 회전오차 rad (제안 / QP) | 한 MPC 계산 ms (제안 / QP) |
|-----------|--------------------------|--------------------------|----------------------------|
| Cube      | 13.62±3.14 / 26.11±28.24 | 0.11±0.11 / 0.24±0.35    | 31.77±9.13 / 80.76±14.19   |
| Foambrick | 8.93±2.31 / 8.59±3.17    | 0.24±0.02 / 0.19±0.05    | 24.95±8.00 / 51.64±15.81   |
| Stick     | 22.06±5.90 / 30.54±8.72  | 0.26±0.19 / 0.37±0.22    | 52.81±5.99 / 91.94±10.56   |

</div>

<figure>
<h4 id="table-ii-한-mpc-계산-시간-비교-ms-낮을수록-좋음">Table II · 한 MPC 계산 시간 비교 (ms, 낮을수록 좋음)</h4>
<div class="result-bar">
<span>Cube · ContactSDF</span>
<div class="bartrack">
<em></em>
</div>
<strong>31.77</strong>
</div>
<div class="result-bar">
<span>Cube · QP</span>
<div class="bartrack">
<em></em>
</div>
<strong>80.76</strong>
</div>
<div class="result-bar">
<span>Foambrick · ContactSDF</span>
<div class="bartrack">
<em></em>
</div>
<strong>24.95</strong>
</div>
<div class="result-bar">
<span>Foambrick · QP</span>
<div class="bartrack">
<em></em>
</div>
<strong>51.64</strong>
</div>
<div class="result-bar">
<span>Stick · ContactSDF</span>
<div class="bartrack">
<em></em>
</div>
<strong>52.81</strong>
</div>
<div class="result-bar">
<span>Stick · QP</span>
<div class="bartrack">
<em></em>
</div>
<strong>91.94</strong>
</div>
<figcaption>원문 Table II 숫자를 독립 재시각화. 가로 스케일 0–100ms이며 평균값. i9-13900K PC, MuJoCo, CasADi 환경. 다른 장비의 총 처리 지연으로 해석하지 않는다.</figcaption>
</figure>

속도는 세 물체 모두 개선되었으나 Foambrick에서는 QP 기준이 더 정확하다(위치 8.59 vs 8.93mm, 각도 0.19 vs 0.24rad). 이는 빠르고 매끈한 근사 모델이 실제 물리 정확도를 항상 개선하지 않음을 보여준다.

실물은 56mm 정육면체를 Allegro 손바닥 위에서 회전시키는 단일 물체 실험이다. 카메라 AprilTag 상태 추정 30Hz, 관절 PD 333Hz, MPC 예측 간격 h=0.1s, horizon 3, 100스텝 rollout, 400스텝마다 파라미터 업데이트. 원문 Table VI에서 ±90° 각 목표별 5회, 최종 평균 각도 오차는 CCW 0.11±0.05rad, CW 0.19±0.15rad; MPC 주기는 각각 47.2±12.8Hz / 49.5±11.3Hz. 이는 MPC 반복 빈도이며 새로운 RGBD 관측이 매 주기 제공된다는 뜻은 아니다.

<figure class="paper-evidence">
<h4 id="fig.-10-실제-로봇-상호작용으로-모델-보정">Fig. 10 · 실제 로봇 상호작용으로 모델 보정</h4>
<p><a href="https://arxiv.org/html/2408.09612v2#S7.F10">원문 Fig. 10 열기 ↗</a> · 원문 라이선스는 비독점 arXiv 배포. 재배포 권리를 확인하지 못해 그림 대신 원문 링크를 제공한다.</p>
<div class="fig-read">
<strong>① 그림 읽는 순서</strong>
<p>가로축 환경 스텝은 ×100 단위. 파란 선은 정규화된 rollout 비용(왼쪽 축), 빨간 선은 정규화된 1-step 상태 예측 손실(오른쪽 축)이다. 학습 진행에 따라 모두 감소하는 경향이지만 중간 변동도 보인다.</p>
<strong>② 해석과 한계</strong>
<p>약 2,000 steps에서 감소·수렴 경향을 보고했다. 이는 이미 물체 형상과 상태를 아는 한 큐브 회전 과제에 대한 물리 모델 파라미터 보정이다. 영상이나 점군에서 범용 모델을 처음부터 훈련했다는 말이 아니다.</p>
</div>
<figcaption><a href="https://arxiv.org/html/2408.09612v2#S7.F10">Yang &amp; Jin, arXiv v2 원문</a> · 원문 그림 발췌·개인 학습용.</figcaption>
</figure>

#### 해석과 한계

원문에서 검증한 범위와 새로운 적용 환경은 구분해야 한다. 공개 결과만으로 다른 과제의 정확도나 안전을 보장할 수 없다.

후속 논문 10 / 10

### 후속 연구 · 행동이 바뀌면 미래도 바뀌도록: Causal Diffusion Planner <span class="small">2026 · 사전 공개 논문</span>

**Pharand, Ramesh, Chiu, Pant, Smith (2026.10.8), [arXiv:2610.12684v1](https://arxiv.org/abs/2610.12684)** — [원문 HTML](https://arxiv.org/html/2610.12684v1). 논문이 안내하는 [익명 프로젝트 링크](https://anonymous.4open.science/r/Causal_Diffusion_Planner-0181)는 조사 시 응답 시간 초과로 코드 상태와 재현 가능성을 확인하지 못했다. 정식 게재·검증 여부 미확인.

**왜 선정?** 이 글은 로봇 팔의 grasp/place가 아니라 이동 로봇이 바닥의 물체를 밀어 목표 영역에 놓는 문제다. 하지만 바로 우리의 관심인 “행동 후보 → 예측된 물체의 미래 → 미분 가능한 평가 → 행동 수정”을 명시적으로 구현했다. 특히 물체의 미래가 여러 가지일 때, 동일 행동으로부터 여러 결과를 만들어 평가하는 구조가 핵심이다. 정적 최종 자세를 분류하는 Cheng의 접근에서 미래 궤적을 고려하는 방향으로 확장하는 좋은 참고 사례다.

#### 1. 문제 및 입력/출력 — 2D 상태 기반, 로봇 팔의 6D 배치와 다름

- 로봇 입력: 현재 위치와 방향 (SE(2)), 주변 장애물/이미 놓은 상자/목표/밀기 방향의 장면 조건 c. 모든 diffusion 모델에는 주변 물체 정보를 로봇 기준 국소 영역으로 입력한다.
- 물체 상태: 이동 로봇 장면에서는 물체 중심 위치 (x,y). Push-T 벤치마크에서는 T자 블록의 8개 2D keypoint와 원형 pusher의 2D 상태. 카메라 RGB나 LiDAR 점군을 바로 입력하는 모델은 아님.
- 출력: 앞으로 일정 구간의 로봇 궤적 τ<sup>R</sup>와 이에 대응하는 물체 궤적 τ<sup>O</sup>. 목표 상자 영역 내에 물체가 들어가고 로봇이 접촉하지 않아야 배치 완료로 판단. 이미 배치된 상자를 건드리면 에피소드를 종료한다. 상위 TSP planner가 할당·순서를 정하고, 각 하위 목표에 대해 궤적 실행 후 다시 계획한다.

#### 2. 핵심 아키텍처 — 한 번의 노이즈 제거에 두 단계

Joint(기존 비교 모델)는 로봇과 물체의 noisy 궤적을 한 번에 denoise한다. 새 방법은 두 확률을 분리한다.

**p(τ<sup>R</sup>,τ<sup>O</sup>\|c) = p(τ<sup>R</sup>\|c) · p(τ<sup>O</sup>\|τ<sup>R</sup>,c)**

첫 번째는 행동 후보 prior, 두 번째는 그 행동을 수행할 때의 미래 상태 conditional이다. 한 번의 denoising step 안에서 robot phase가 먼저 clean robot 궤적을 추정하고, 그 추정값을 object phase에 넣어 미래 물체 궤적을 추정한다. 두 phase는 같은 DiT 형태의 Transformer decoder를 공유하며, 시간축 attention과 동일 시점의 궤적 사이 attention을 사용한다. Object phase에서는 clean robot token이 noisy object token을 보지 않게 attention mask를 적용한다. 높은 noise 단계의 로봇 추정치는 신뢰하기 어려워 schedule의 신호량 ᾱ<sub>t</sub>로 conditioning을 약화시키고, noise가 줄수록 로봇 계획을 더 반영한다. v-prediction을 쓰므로 초기 clean estimate 계산에서 분모가 0에 가까워지는 문제도 줄인다.

<figure class="paper-evidence">
<h4 id="fig.-2-joint-좌-vs-causal-중앙우-한-단계에서의-구조">Fig. 2 · Joint (좌) vs Causal (중앙·우), 한 단계에서의 구조</h4>
<div class="paper-img-grid">
<p><a href="https://arxiv.org/html/2610.12684v1#S4.F2">원문에서 그림 열기 ↗</a> · 재사용 권리 미확인으로 Git 판에는 원본 그림을 직접 넣지 않음.</p>
</div>
<div class="fig-read">
<strong>그림을 읽는 순서:</strong> 왼쪽에서는 noisy robot/object와 scene context가 Transformer 한 번을 통과해 두 궤적을 동시에 추정한다. 중앙의 초록색 Robot Process가 먼저 clean 로봇 궤적을 내고, 검은 연결선으로 분홍색 Object Process의 조건이 된다. 우측 작은 순환도의 보라색 화살표 Δ는 평가 결과에서 로봇 denoising 방향으로 되돌아가는 보정이다. T→0은 diffusion noise step 축이지 실제 로봇의 시간축이 아니다.<br />
<strong>해석 및 한계:</strong> 예측이 행동에 종속된다는 구조적 차이. 독립적인 물리 법칙을 증명하거나 행동을 바꾸면 실제 물체가 항상 예측대로 움직인다는 보장은 아니다.
</div>
<figcaption><a href="https://arxiv.org/html/2610.12684v1#S4.F2">원문 그림 · Fig.2</a> / 2610.12684v1. 개인 교육용 발췌·압축; 원저자는 Pharand et al. (2026). arXiv 비독점 배포 라이선스로 Git 원본 파일은 제외.</figcaption>
</figure>

#### 3. 학습과 추론을 분리해서 이해하기

1.  **학습:** 이동 로봇용 데이터는 약 500개의 사람 원격조작 episode(2cm 허용오차), 배치물을 건드린 episode는 제거. Push-T는 공개 pusht_keypoints 데이터. DDIM/DDPM 계열 노이즈 복원 목적을 학습한다. 장면 목표 정보는 조건 c에 들어가지만, 학습 시의 denoising objective가 최종 오차/충돌 위험을 직접 최적화하는 것은 아니다. 예측 방식은 v-prediction, 추론 역확산은 deterministic DDIM. 학습된 궤적 분포가 prior 역할을 한다.
2.  **추론 한 단계:** noisy robot τ<sub>t</sub><sup>R</sup> → clean robot 추정 τ̂<sub>0</sub><sup>R</sup> → 이를 조건으로 noisy object τ<sub>t</sub><sup>O</sup> → clean object 추정 τ̂<sub>0</sub><sup>O</sup> → 목적함수 C 평가. clean estimate는 그 시점의 최종 궤적 예측값이며, 실제 미래 관측은 아니다.
3.  **Gradient guidance (DPS):** 모델 가중치 θ는 고정하고 C를 낮추는 방향을 noisy robot 궤적에 역전파한다. 원문 식 (2)는 ∂C/∂τ<sub>t</sub><sup>R</sup> = (∂C/∂τ̂<sub>0</sub><sup>O</sup>)(∂τ̂<sub>0</sub><sup>O</sup>/∂τ̂<sub>0</sub><sup>R</sup>)(∂τ̂<sub>0</sub><sup>R</sup>/∂τ<sub>t</sub><sup>R</sup>)이다. 실제 식에서는 robot collision·retreat처럼 로봇 궤적을 직접 평가하는 비용도 반영된다. 원문의 Eq.(6)은 비용별 gradient를 정규화·가중하고 작은 비용항을 끄는 방식. 지정된 guidance 구간에서 DDIM 업데이트 후 Δ를 빼서 다음 샘플을 만든다. 이것이 “미래 예측으로 행동을 바꾼다”는 의미다.
4.  **Monte Carlo DPS (K=16):** 같은 clean 로봇 궤적을 고정한 채 물체 clean estimate를 서로 다른 noise로 다시 섞었다가 현재 step 수준에서 한 번에 복원해 여러 예상 결과를 생성한다. 각각의 C<sub>k</sub>를 평가하고 w<sub>k</sub> ∝ exp(−C<sub>k</sub>/λ)로 gradient를 합친다(식 4~5, soft-min). 여러 가능한 미래가 평균에서 뭉개지는 문제를 피하되 저비용 미래를 더 중시하는 **낙관적** 목적함수다. 모든 미래를 안전하게 만드는 방식은 아니다.
5.  **Best-of-N (N=16):** gradient 없이 서로 다른 초기 noise에서 완전히 복원한 16개 후보 궤적 쌍을 동일한 비용함수로 평가해 최저 비용을 선택한다. CEM처럼 상위 후보 분포를 다시 학습하지 않고 초기 다양성으로 국소점 고착을 줄인다. K(한 행동의 여러 미래)와 N(여러 계획 샘플)은 의미가 다르다.

원문 [IV-B, Eq.(2)](https://arxiv.org/html/2610.12684v1#S4.SS2), [IV-C, Eq.(3)-(5)](https://arxiv.org/html/2610.12684v1#S4.SS3), [IV-D, Eq.(6)](https://arxiv.org/html/2610.12684v1#S4.SS4).

#### 4. 실제로 어떤 비용을 평가하나? — Table I

| 비용항                                   | 의미                                                                                | 우리 배치 과제와 연결                               |
|------------------------------------------|-------------------------------------------------------------------------------------|-----------------------------------------------------|
| C<sub>place</sub>                        | 목표점 종단 위치 오차. overshoot를 undershoot보다 25배 더 페널티; 옆 방향 오차 제곱 | 삽입 초과 / 덜 삽입 비용 비대칭                     |
| C<sub>pred</sub>                         | 끝 구간 속도가 계속된다고 가정하여 예상 착지 위치 계산                              | 해제 후 물체/스웨이 정착 예측                       |
| C<sub>coll(o)</sub>, C<sub>coll(r)</sub> | 예상 물체 궤적·로봇 궤적의 여유 위반에 barrier                                      | 물체·그리퍼 각각의 접근/이탈 collision 및 clearance |
| C<sub>retreat</sub>                      | 잘못 접근했거나 목표 배치 후 로봇이 물체를 너무 가까이 유지하는 것 방지             | 놓고 빠져나가는 동작 검증                           |

[Table I 원문](https://arxiv.org/html/2610.12684v1#S4.T1). 단순 2D hand-designed 비용이다. SDF 네트워크나 learned stability evaluator를 사용한 것은 아니다. C<sub>pred</sub>도 별도 미래 학습 모델이 아니라 비용항의 속도 기반 lookahead로 구분한다.

#### 5. 정량 결과 — diffusion gradient보다 여러 후보가 나은 조건도 있다

| Push-T (75회/방법)               | 완료율    | 접촉 없는 곳에서 물체가 움직인 비율↓ |
|----------------------------------|-----------|--------------------------------------|
| Diffusion Forcing 100 DDIM, N=16 | 44.0%     | 29.3%                                |
| Joint 100 DDIM, N=16             | 40.0%     | 18.3%                                |
| Causal 100 DDIM, N=32            | **54.7%** | 11.6%                                |
| Causal 50 DDIM, N=8              | 53.3%     | **10.8%**                            |

[Table II](https://arxiv.org/html/2610.12684v1#S5.T2) — 3 seeds × 25 episodes, 최대 300 환경 step 내 IoU 95% 이상 도달을 성공 기준으로 한다. 서로 다른 N은 각 모델별 최고 성공률을 고른 값이므로 동일 compute 비교는 아니다. 예측한 비접촉 step에 비물리적 물체 움직임이 생기는 비율(CC)은 개선되나 여전히 10%대. 실제 변위 예측 오차 OME에서는 Diffusion Forcing 2.64, Causal50 2.96으로 Causal이 모든 지표를 이기는 것은 아니다.

| Table III, 2cm 허용오차     | U-shape BPF ↑ | Pallet ↑ | Cross-dock ↑ | 재계획 지연(ms)↓ |
|-----------------------------|---------------|----------|--------------|------------------|
| Diffusion Policy            | 21.8          | 33.7     | 29.8         | 716              |
| Causal MC DPS (K=16)        | 26.7          | 45.9     | 48.6         | 4,163            |
| Joint Best-of-16 (100 DDIM) | 38.9          | 61.8     | 55.8         | 5,088            |
| Causal Best-of-16 (50 DDIM) | **40.8**      | 60.8     | **60.7**     | 2,812            |

[Table III](https://arxiv.org/html/2610.12684v1#S5.T3). BPF는 첫 실패까지 배치한 상자의 비율 평균(%), 전체 episode 완수율과는 다르다. 각 환경·허용오차 조건의 셀은 3 seeds × 50 episodes = 150회. Causal Best-of-16의 BPF는 Joint Best-of-16과 모두 중첩되는 95% 신뢰구간을 가져 우월성은 모호하다. 2,812ms 대 5,088ms는 전체 환경·두 허용오차 평균 재계획 지연(약 1.8배 차이)이고 두 방식은 DDIM 단계 수·object 없는 재계획 생략이 다르다. 엣지에서 실시간이라는 증거는 아니다. 전체 과제 성공률은 Causal Best-of-16에서도 7~37%에 불과하다. 비용이 같아도 gradient만 사용하면 초기 샘플 근방에 갇힐 수 있다는 저자 해석이 있다.

<figure class="paper-evidence">
<h4 id="정량-수치-재구성-table-iii-세-가지-평가-환경-2cm">정량 수치 재구성 · Table III, 세 가지 평가 환경 (2cm)</h4>
<p>각 행별 150 episode, BPF (%), 막대 길이 0–100%. 좁은 허용오차에서 후보 추가 sampling이 gradient-only보다 잘 작동한 사례다.</p>
<div style="overflow:auto">

</div>
<figcaption>원문 <a href="https://arxiv.org/html/2610.12684v1#S5.T3">Table III</a> 수치로 직접 그린 그래프; 신뢰구간 생략. 원본 도표가 아니다.</figcaption>
</figure>

<figure class="paper-evidence">
<h4 id="fig.-1-실제-이동-로봇의-학습에-없던-형상-밀기">Fig. 1 · 실제 이동 로봇의 학습에 없던 형상 밀기</h4>
<div class="paper-img-grid">
<p><a href="https://arxiv.org/html/2610.12684v1#S1.F1">원문에서 그림 열기 ↗</a> · 재사용 권리 미확인으로 Git 판에는 원본 그림을 직접 넣지 않음.</p>
</div>
<div class="fig-read">
<strong>그림을 읽는 순서:</strong> 그림에서 로봇은 바닥 물체를 잡는 것이 아니라 앞 범퍼로 밀어 목표 영역에 이동시킨다. 천장 카메라가 로봇과 물체에 붙인 AprilTag를 추적하여 자세 입력을 제공한다.<br />
<strong>해석 및 한계:</strong> 고정 외부 인식 시스템과 상태 추정이 준비된 2D 밀기 환경의 결과다. 부분 LiDAR 점군에서 충돌·안정·하중까지 추정하는 3D 배치 검증은 아니다.
</div>
<figcaption><a href="https://arxiv.org/html/2610.12684v1#S1.F1">원문 그림 · Fig.1</a> / 2610.12684v1. 개인 교육용 발췌·압축; 원저자는 Pharand et al. (2026). arXiv 비독점 배포 라이선스로 Git 원본 파일은 제외.</figcaption>
</figure>

#### 6. 하드웨어와 실패를 어떻게 해석할까?

Cross-Dock 환경 일부를 TurtleBot 3 Burger로 재현. 학습 때 보지 않은 형상 4개(삼각 프리즘·원통·오각형·별)를 3cm 허용오차로 배치하는 10 trial씩의 비교였다. 고정 상부 카메라 20Hz AprilTag 추적, 저수준 위치 제어기는 30Hz. Causal MC-DPS 평균 BPF 85.0%, Diffusion Policy 37.5%; 4개/시행 기준 34/40 대 15/40에 해당(논문 비율에서 산술 환산). **4개 모두 배치 성공은 6/10(60%) vs 0/10**. 이것은 Best-of-16의 하드웨어 결과가 아니다. 원문 [V-B OOD Robot Demo](https://arxiv.org/html/2610.12684v1#S5.SS2.SSS0.Px7). 실기 테스트는 4개 목표 슬롯이라 simulation의 환경보다 제약이 약했고, 모양/질량이 달라도 중심/밀기축에 의존하는 비용은 그대로 적용됐다. 카메라 20Hz와 제어 30Hz는 모델 재계획 주기를 의미하지 않는다.

<figure class="paper-evidence">
<h4 id="fig.-3a-물체가-이미-배치한-상자를-밀어버리는-실패">Fig. 3(a) · 물체가 이미 배치한 상자를 밀어버리는 실패</h4>
<div class="paper-img-grid">
<p><a href="https://arxiv.org/html/2610.12684v1#S5.F3.sf1">원문에서 그림 열기 ↗</a> · 재사용 권리 미확인으로 Git 판에는 원본 그림을 직접 넣지 않음.</p>
</div>
<div class="fig-read">
<strong>그림을 읽는 순서:</strong> t=0 → t=1 → t=2의 연속 장면에서 밀던 물체가 이전에 배치된 상자를 건드리는 경우다. t=2가 빨간 FAIL로 표시된다. 이 연구의 조건에서는 이전 배치물을 건드리는 순간 해당 시행이 실패한다. 다른 패널인 Fig. 3(b)는 반대로 로봇 본체가 이전 배치물에 충돌하는 실패다.<br />
<strong>해석 및 한계:</strong> 최종 목표 도달만 평가하면 중간 충돌을 놓친다. 우리 문제에서도 물체와 공구의 경로 충돌·접촉·최종 정착을 구분해서 채점해야 한다.
</div>
<figcaption><a href="https://arxiv.org/html/2610.12684v1#S5.F3.sf1">원문 그림 · Fig.3(a)</a> / 2610.12684v1. 개인 교육용 발췌·압축; 원저자는 Pharand et al. (2026). arXiv 비독점 배포 라이선스로 Git 원본 파일은 제외.</figcaption>
</figure>

Table III에서 Best-of-16 주요 실패는 물체가 이전 배치를 건드림(~33% episode), DPS와 baseline 주요 실패는 로봇이 이전 배치를 건드림(~45%). 정적 최종 목표 만족 여부만으로는 작업을 완수하지 못한다.

#### 해석과 한계

원문에서 검증한 범위와 새로운 적용 환경은 구분해야 한다. 공개 결과만으로 다른 과제의 정확도나 안전을 보장할 수 없다.

</div>

<div id="sec-discussion-followup" class="section">

## 10 · 배치 평가를 이해하는 추가 개념

### Learning to Regrasp의 평가 출력 해석

Learning to Regrasp의 제안 네트워크와 평가 네트워크를 구별한다. 다음 내용은 원 논문과 공개 평가 코드의 해설이다.

#### ① 원 논문 Stable / In Contact / Contact Points의 정확한 의미

<figure class="paper-evidence">
<div class="flow">
<div class="flowbox s2">
<strong>Pobj 변환 + Penv</strong><span>각 점에 object/env 구분, 2048×4</span>
</div>
<div class="flowbox s1">
<strong>PointNet++</strong><span>공통 공간 관계 특징</span>
</div>
<div class="flowbox s1">
<strong>Stable</strong><span>배치 전체의 이진 분류 점수</span>
</div>
<div class="flowbox s1">
<strong>In Contact</strong><span>접촉 유무, 보조 학습</span>
</div>
<div class="flowbox s1">
<strong>Contact Points</strong><span>각 점 pᵢ에서 근접 GT 접촉점까지 vᵢ 회귀</span>
</div>
</div>
<figcaption>설명용 재구성. Learning to Regrasp Fig.3, 식 (2)–(4). 디코더가 새로운 전체 점군을 생성하는 것이 아니고 점마다 contact offset을 예측한다.</figcaption>
</figure>

학습 때 세 가지 손실을 묶어 특징 학습을 돕지만 추론 CEM의 목적은 Stable 스코어 하나의 최대화다. 접촉 여부와 침투량을 합산하지 않는다. Appendix Table 3에서 stable-only 정밀도 89.0% → stable+contact+offset 91.0% (정확도 88.8→91.2%, contact-only 추가는 91.8%로 더 높았음). 분류기 정밀도 개선이 모든 지표의 향상을 뜻하지 않는다. [원문 Fig.3](https://arxiv.org/html/2109.08817#S4.F3) · [Table 3](https://arxiv.org/html/2109.08817#S7.T3).

공개 [evaluate_poses.py](https://github.com/touristCheng/Learning2Regrasp/blob/master/evaluate_poses.py)의 실제 평가 코드는 후보를 1cm 위로 올려 물리 시뮬레이터 한 스텝을 수행한 뒤 물체-지지체/바닥의 contactDistance가 −1e−5 m보다 작은지 확인하고, 침투가 기준을 넘으면 실패로 처리한다. 이후 물리 시뮬레이션에서 자세 변화 등을 검사한다. 이는 *공개 평가 코드의 절차*이지 학습 contact label 전체가 동일한 기준이라는 증거는 아니다.

#### ② 관련 개념을 더 읽기

Signed Distance Field는 부호가 있는 기하의 거리 표현이고, CEM은 샘플링 기반 탐색법이다. 확산 모델의 노이즈 제거 반복과 실제 물리 시간의 전이를 예측하는 World Model을 구별해야 한다. 각 방법의 입출력과 평가지표를 함께 비교해 보자.

</div>

교육용 독립 HTML · 원문 링크는 인터넷 필요 · 원문 Figure 발췌 및 설명용 재구성 구분 · 논문 결과와 설명용 예제 구분

</div>

<div id="zoom" class="image-zoom" role="dialog" aria-label="논문 그림 확대">

</div>

<div id="shelf-tech-lab" class="section">

<div class="ey">

TECHNICAL LAB · 계산을 직접 따라가기

</div>

## 접촉과 침투를 구분하는 signed distance

<div class="math">

d(x) = ± minᵧ∈∂Ω ‖x − y‖₂

</div>

x: 질의점 · Ω: 닫힌 물체의 부피 · ∂Ω: 표면 · d\>0은 바깥, d=0은 표면, d\<0은 안쪽이라는 관례다. 단순한 1차원 경계 x=0의 예시 d(x)=x. 이것은 기하 개념 실습이지 실제 안정성 모델이나 안전 판정이 아니다.

질의점의 경계 기준 위치 x (mm) · <span id="shelf-lab-value">3</span>

<div id="shelf-lab-output" class="lab-output" aria-live="polite">

</div>

의사코드 · 계산과 검증 절차

    1. 슬라이더에서 합성 입력 v를 읽는다.
    2. 위 수식과 고정된 정의로 결과를 계산한다.
    3. 입력을 바꿔 어떤 항이 변하고 어떤 항이 고정되는지 확인한다.

실제 학습 모델을 호출하지 않는 교육용 수치 계산이다.

수식·입력·결과는 원리를 설명하기 위한 합성 예제이며 논문 성능이나 실제 장치의 동작을 재현하지 않는다.

</div>

**다음에 연결해서 읽을 자료**<a href="PointCloud.html" class="shelf-inline">점군에서 행동으로 ↗</a><a href="VLM-03.html" class="shelf-inline">VLM 03 · 시각·언어 연결과 토큰 압축 ↗</a><a href="Vision-to-Action-8h.html" class="shelf-inline">시각에서 행동까지 · 8시간 워크북 ↗</a><a href="MotionLM.html" class="shelf-inline">MotionLM · 다중 미래 궤적 ↗</a>

<div class="shelf-copyright">

공개 연구 기반 교육자료. 논문의 원문 도판(허가된 CC BY 4.0)은 본문에 출처·변경 사항을 표시했으며 [라이선스 원문](https://creativecommons.org/licenses/by/4.0/)을 따른다. 원문과 자체 재구성 도식 및 가상 예제는 구별된다. 해당 자료는 실제 산업 프로젝트의 구현·실험 결과가 아니다.  
[연구 서재 홈](../index.html)

</div>
