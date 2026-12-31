# GPTQ와 헤시안 행렬

[HTML 교재](GPTQ-Hessian.html) · [연구 서재](../index.html)

<div id="rl-overview">

<div class="rl-kicker">

RESEARCH NOTES · 기초·모델 효율 · ALPAMAYO-STYLE

</div>

# GPTQ와 헤시안 행렬

2026-12-30 · 그림 중심 읽기 / 수식과 의사코드 / 상세 모드

<div class="rl-question">

핵심 질문 · 한 가중치의 양자화 오차를 다른 가중치 조정으로 왜 보상할 수 있는가?

</div>

## 01 · 원전부터 확인하기

<div class="rl-source-list">

<div class="rl-paper-card">

<div>

<div class="rl-kicker">

RESEARCH PAPER

</div>

**GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers**

원문 첫 페이지 / 게재본 직접 열기 · 공개 재사용 권리 및 확보 여부에 따라 캡처 대신 원문 연결

<a href="https://arxiv.org/pdf/2210.17323#page=1" target="_blank" rel="noopener">원문/첫 페이지 열기 ↗</a> · [본문 해설 ↓](#objective)

</div>

</div>

</div>

## 02 · 전체 구조와 입출력

원문 그림은 위 원전 링크에서 확인. 아래 흐름은 설명용 자체 구성도이며 원문 도판의 복제가 아니다.

<div class="rl-flow" aria-label="설명용 데이터 흐름">

<div>

**보정 데이터 X**<span class="small">입력 활성값</span>

</div>

<div>

**H≈2XXᵀ**<span class="small">출력 민감도</span>

</div>

<div>

**Quantize**<span class="small">가중치 고정</span>

</div>

<div>

**Residual update**<span class="small">남은 가중치 보정</span>

</div>

</div>

설명용 구조도. 실제 논문 파라미터·입력 조건·학습 방법은 각 원문과 본문을 참고한다.

## 03 · 기술 심화 \| 수식과 텐서 흐름

<div class="rl-equation" role="math">

L(δw)=δwᵀXXᵀδw; H=2XXᵀ; δw\* = e · H⁻¹\[:,i\] / H⁻¹\[i,i\]

</div>

X  
입력 activation을 열로 모은 행렬 \[d_in,N\]. 행렬 방향은 본 예제의 관례.

δw  
가중치 변화 벡터 \[d_in\]. e=q(w_i)−w_i는 i번째 가중치의 고정된 반올림 오차.

H  
출력 재구성 제곱 오차의 Hessian. 입력 공분산에 비례하며 damping으로 역행렬 안정화를 돕는다.

H⁻¹\[:,i\]  
i번째 가중치 변화에 대응하는 최적 보정 방향. 보정은 아직 고정되지 않은 자유 변수에 적용.

계산 예시 · 의사코드 자세히

H=\[\[4,2\],\[2,3\]\]에서 i=1(첫 번째 요소), e=−0.4라면 H⁻¹의 첫 열은 \[3/8,−2/8\]. δw₂=e×(−2/3)=+0.2667. H의 상관항 때문에 두 번째 가중치를 움직이면 출력 오차를 일부 상쇄한다. 책의 toy 사례와 별개의 숫자 예시다.

    H = 2 * X @ X.T + damping * I
    # 현재 아직 양자화하지 않은 변수 집합 F에서
    for i in chosen_order:
        e = quantize(w[i]) - w[i]
        delta = e * Hinv[:, i] / Hinv[i, i]
        w[F] += delta[F]  # i를 포함한 자유 변수
        # i를 고정하고 다음 자유 변수에 대한 factor를 갱신

입출력 및 계산 흐름을 설명하기 위한 의사코드이며 모델 전체의 실제 구현 또는 검증 결과가 아니다.

<div class="rl-caution">

**헷갈리기 쉬운 핵심**  
결정한 weight의 오차를 이전 weight까지 무분별하게 역전파하지 않는다. 실제 GPTQ는 블록화·Cholesky 등의 구현을 사용한다. 모델 가중치 양자화와 KV 캐시 양자화는 별도 문제.

</div>

관련 개념: [QKV 입문](QKV.html) · [KV 캐시 특집](KV-Cache.html)

[본문으로 이어서 읽기 ↓](#inverse)

</div>

<div class="rl-reading-divider">

DETAILED PAPER WALKTHROUGH · 원문 그림, 방법, 실험과 해석

</div>

<div class="shelf-bar">

[← 연구 서재](../index.html)기초·모델 효율 · 2026-12-30[연관 교재 ↓](#shelf-related-end)

</div>

<div>

<span class="small">MODEL COMPRESSION   /   GPTQ</span>

# GPTQ 양자화와 헤시안 행렬

가중치 0.4를 0으로 반올림했을 때, 옆에 있는 또 다른 0.4를 왜 0.72로 바꿀까? 입력 데이터에서 출발해 보정량 0.32를 직접 계산해 본다.

[보정 실험으로 이동 ↓](#lab)

</div>

<div role="main">

<div id="objective" class="section">

## 가중치의 차이가 출력에 미치는 영향

<div class="rl-source-mini">

**원전 · GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers**  
<a href="https://arxiv.org/pdf/2210.17323#page=1" target="_blank" rel="noopener">원문/공식 자료 직접 열기 ↗</a>

</div>

**연결해서 읽기**<a href="KV-Cache.html#memory" class="shelf-inline">KV 캐시 특집 ↗</a>

선형 레이어의 출력이 $y = w_{1}x_{1} + w_{2}x_{2}$라고 하자. 입력이 $x_{1} = 100$, $x_{2} = 0.1$일 때 두 가중치를 각각 0.01만큼 바꾸면 어떻게 될까?

| 변경한 가중치 | 출력 변화          | 출력 제곱 오차 |
|---------------|--------------------|----------------|
| 첫 번째       | 0.01 × 100 = 1     | 1              |
| 두 번째       | 0.01 × 0.1 = 0.001 | 0.000001       |

같은 크기의 반올림 오차가 출력에서는 1,000배 차이로 나타난다. GPTQ는 실제 입력을 대표하는 보정용 데이터인 **Calibration Data**를 모델에 통과시켜 각 레이어가 받는 입력을 수집한다.

### 행렬로 표현한 선형 레이어

<div class="eq">

$$Y = WX,\qquad\hat{Y} = \hat{W}X$$

</div>

| 기호        | 크기                    | 의미                                  |
|-------------|-------------------------|---------------------------------------|
| $X$         | $d_{in} \times N$       | 입력 벡터 N개를 열로 쌓은 행렬        |
| $W,\hat{W}$ | $d_{out} \times d_{in}$ | 원본 가중치와 양자화 후 복원한 가중치 |
| $Y,\hat{Y}$ | $d_{out} \times N$      | 두 가중치로 계산한 출력               |

Transformer에서는 한 열이 한 토큰 위치의 입력 벡터에 해당한다. 두 출력에서 동일한 편향은 차를 구할 때 사라진다. 양자화 가능한 가중치 행렬의 집합을 $\mathcal{Q}$로 두자.

### RTN과 GPTQ의 목적함수

RTN(Round-to-Nearest)은 고정된 양자화 격자에서 각 가중치와 가장 가까운 값을 고른다.

<div class="eq">

$$\min_{\hat{W} \in \mathcal{Q}}\| W - \hat{W}\|_{F}^{2}$$

</div>

GPTQ는 동일한 입력에 대한 레이어 출력의 제곱 오차를 줄인다. 아래 식에서 F는 모든 행렬 원소를 제곱해 합하는 프로베니우스 노름 제곱을 나타내는 표기다.

<div class="eq">

$$\min_{\hat{W} \in \mathcal{Q}}\| WX - \hat{W}X\|_{F}^{2}$$

</div>

<div class="eq">

$$\mathcal{L} = \|(\hat{W} - W)X\|_{F}^{2} = \|\Delta WX\|_{F}^{2}$$

</div>

> 가중치의 변화량 $\Delta W$에 입력 $X$를 곱하는 순간, 각 입력 특성의 크기와 특성 사이의 관계가 평가에 반영된다.

</div>

<div id="hessian" class="section">

## 헤시안이 입력만으로 계산되는 이유

전체 출력 오차는 출력 뉴런별 제곱 오차의 합이다. 따라서 가중치 행렬에서 한 행을 꺼내 열벡터로 세워도 된다. 원본을 $w_{0}$, 변경한 값을 $w$, 둘의 차이를 $\Delta w = w - w_{0}$로 둔다.

### ① 제곱 오차 전개

<div class="eq">

$$\mathcal{L}(w) = \| X^{T}(w - w_{0})\|_{2}^{2}$$

</div>

<div class="eq">

$$= (X^{T}\Delta w)^{T}(X^{T}\Delta w)$$

</div>

<div class="eq">

$$= \Delta w^{T}XX^{T}\Delta w$$

</div>

벡터의 제곱 노름은 자기 자신과의 내적이다. 곱을 전치하면 순서가 바뀌므로 가운데에 $XX^{T}$가 남는다.

### ② 한 번 미분하면 기울기, 두 번 미분하면 곡률

$A = XX^{T}$는 대칭행렬이다. 제곱식을 펼치면 다음과 같다.

<div class="eq">

$$\mathcal{L} = w^{T}Aw - 2w_{0}^{T}Aw + w_{0}^{T}Aw_{0}$$

</div>

<div class="eq">

$$g = \nabla_{w}\mathcal{L} = 2A(w - w_{0})$$

</div>

<div class="eq">

$$H = \nabla_{w}^{2}\mathcal{L} = 2A = 2XX^{T}$$

</div>

원본에서는 출력이 정확히 일치해 기울기가 0이다. 하지만 곡률은 남아 있으므로 어느 방향으로 움직일 때 오차가 빨리 커지는지 계산할 수 있다.

### ③ 테일러 전개와 연결

<div class="eq">

$$\mathcal{L}(w_{0} + \Delta w) = \mathcal{L}(w_{0}) + g_{0}^{T}\Delta w + \frac{1}{2}\Delta w^{T}H\Delta w$$

</div>

첫 항은 원점에서의 재구성 오차, 두 번째 항은 기울기에 따른 변화, 마지막 항은 곡률에 따른 변화다. 여기서는 앞의 두 항이 0이며 목적함수가 정확히 2차식이라 나머지 항도 없다.

<div class="eq">

$$\mathcal{L} = \frac{1}{2}\Delta w^{T}H\Delta w$$

</div>

> 이 헤시안은 선형 레이어의 출력 재구성 오차에 대해 정확하다. 모델 전체의 언어 예측 손실을 레이어별 재구성 오차로 대신하는 과정에는 근사가 들어간다.

### ④ 행렬의 각 원소 해석

<div class="eq">

$$H_{ij} = \frac{\partial^{2}\mathcal{L}}{\partial w_{i}\partial w_{j}} = 2\sum\limits_{n = 1}^{N}x_{in}x_{jn}$$

</div>

**대각 원소**는 입력 특성 하나의 제곱합에 2를 곱한 값이다. 다른 가중치를 그대로 두고 해당 가중치만 바꿨을 때의 민감도를 나타낸다.

**비대각 원소**는 두 특성의 관측 벡터 사이의 내적에 2를 곱한 값이다. 이 값이 양수이면 두 가중치를 반대 방향으로 움직일 때 교차항이 음수가 된다.

$XX^{T}$는 그람 행렬이다. N으로 나누면 비중심 2차 모멘트가 되며, 평균이 0일 때만 분모를 N으로 둔 공분산과 일치한다.

</div>

<div id="lab" class="section">

## 두 번째 가중치를 얼마나 움직여야 할까?

입력 두 개와 원본 가중치 한 행을 다음과 같이 정한다. 이후 계산은 모두 이 예제를 사용한다. 양자화 간격은 설명을 위해 1로 두었다.

<div class="eq">

$$X = \begin{bmatrix}
1 & 2 \\
2 & 1
\end{bmatrix},\quad W = \lbrack 0.4,0.4\rbrack$$

</div>

<div class="eq">

$$H = 2XX^{T} = \begin{bmatrix}
10 & 8 \\
8 & 10
\end{bmatrix}$$

</div>

첫 번째와 두 번째 가중치의 변화량을 각각 $u,v$라 하자. 행렬곱을 전개하면 두 제곱항 사이에 교차항이 나타난다.

<div class="eq">

$$\mathcal{L} = 5u^{2} + 8uv + 5v^{2}$$

</div>

첫 번째 0.4를 0으로 반올림하면 $u = - 0.4$로 고정된다. 남은 변수는 $v$ 하나다.

<div class="eq">

$$\mathcal{L}(v) = 0.8 - 3.2v + 5v^{2}$$

</div>

<figure>
<strong>두 번째 가중치 변화량과 출력 제곱 오차</strong> 변화량 v  
0.00
<div aria-live="polite">
두 번째 가중치
0.40
 ·  출력 오차 합계
0.800
</div>
</figure>

최솟값에서 미분값은 0이다.

<div class="eq">

$$\left. \frac{d\mathcal{L}}{dv} = - 3.2 + 10v = 0\quad\Rightarrow\quad v = 0.32 \right.$$

</div>

따라서 두 번째 가중치를 0.4에서 **0.72**로 올린다. 이때 오차는 0.800에서 0.288로 줄어든다. 0.72는 아직 실수이므로 마지막에 한 번 더 양자화해야 한다.

</div>

<div id="inverse" class="section">

## 역헤시안으로 보정 방향 구하기

입력 차원이 4,096이라면 한 가중치를 고정한 뒤 최대 4,095개의 보정량을 동시에 구해야 한다. 앞의 미분 과정을 벡터로 확장해 보자.

### ① 남아 있는 가중치에 제약 걸기

$F$는 아직 양자화하지 않은 좌표의 집합이다. $H_{F} = 2X_{F}X_{F}^{T}$는 그 좌표에 해당하는 헤시안이다. 이번 단계의 변화 벡터를 $\delta$로 쓴다. 이전 단계에서 남은 좌표를 연속 최적점으로 보정했으므로 이 좌표들의 기울기는 0이다.

<div class="eq">

$$r = Q(w_{q}) - w_{q},\qquad e_{q}^{T}\delta = r$$

</div>

$Q$는 양자화 격자에서 가장 가까운 값을 고르는 함수다. $e_{q}$는 q번째 원소만 1인 단위벡터다. 따라서 위 제약은 q번째 변화량만 정확히 r로 고정한다.

<div class="eq">

$$\min_{\delta}\;\frac{1}{2}\delta^{T}H_{F}\delta\quad{s.t.}\quad e_{q}^{T}\delta = r$$

</div>

### ② 라그랑주 승수로 연립방정식 풀기

<div class="eq">

$$\mathcal{J} = \frac{1}{2}\delta^{T}H_{F}\delta + \mu(e_{q}^{T}\delta - r)$$

</div>

<div class="eq">

$$\nabla_{\delta}\mathcal{J} = H_{F}\delta + \mu e_{q} = 0$$

</div>

역행렬이 존재한다고 가정하고 $K = H_{F}^{- 1}$로 두자. 위 식의 양변에 K를 곱한 후 제약식에 대입한다.

<div class="eq">

$$\delta = - \mu Ke_{q}$$

</div>

<div class="eq">

$$r = - \mu e_{q}^{T}Ke_{q} = - \mu K_{qq}$$

</div>

<div class="eq">

$$\mu = - \frac{r}{K_{qq}}$$

</div>

### ③ 최적 보정 벡터

<div class="eq">

$$\delta = \frac{Q(w_{q}) - w_{q}}{K_{qq}}K_{:,q}$$

</div>

| 항                 | 계산에서 맡는 역할                                              |
|--------------------|-----------------------------------------------------------------|
| $Q(w_{q}) - w_{q}$ | 반올림이 강제한 변화량이다. 부호까지 포함한다.                  |
| $K_{:,q}$          | 역헤시안의 q번째 열이다. 남은 좌표들이 함께 움직일 방향을 준다. |
| $K_{qq}$           | 열 전체를 이 값으로 나누면 q번째 보정 비율이 1이 된다.          |

### ④ 보상할 수 있는 정도와 최소 비용

구한 벡터를 제곱 오차 식에 대입하고 $KH_{F}K = K$를 사용한다.

<div class="eq">

$$\Delta\mathcal{L}_{min} = \frac{r^{2}}{2K_{qq}^{2}}e_{q}^{T}KH_{F}Ke_{q} = \frac{r^{2}}{2K_{qq}}$$

</div>

> 다른 좌표를 고정하면 민감도는 $H_{qq}$다. 남은 가중치를 최적으로 움직일 수 있으면 유효 민감도는 $1/K_{qq}$다. 같은 반올림 오차라면 $K_{qq}$가 클수록 보정 후 비용이 작다.

기존 OBQ는 이 비용이 작은 가중치부터 골랐다. GPTQ는 모든 출력 행에 같은 열 순서를 적용해 보정 방향을 공유한다. 한 단계의 연속 최적해를 구해도 전체 이산 조합의 전역 최적해가 보장되지는 않는다.

</div>

<div id="example" class="section">

## 0.4가 0.72를 거쳐 1이 되는 과정

실험에서 사용한 헤시안의 역행렬을 직접 구한다. 행렬식은 100 − 64 = 36이다.

<div class="eq">

$$K = \frac{1}{36}\begin{bmatrix}
10 & {- 8} \\
{- 8} & 10
\end{bmatrix}$$

</div>

첫 열을 첫 대각 원소로 나누면 보정 비율은 1과 −0.8이다. 첫 번째 변화량 −0.4를 곱해 보자.

<div class="eq">

$$\delta = - 0.4\begin{bmatrix}
1 \\
{- 0.8}
\end{bmatrix} = \begin{bmatrix}
{- 0.4} \\
0.32
\end{bmatrix}$$

</div>

첫 번째 가중치를 0으로 고정하고 두 번째를 0.72로 보정한다. 남은 좌표가 하나뿐이므로 0.72를 가장 가까운 정수 1로 바꾸면 끝이다.

| 단계       | 가중치       | 출력           | 제곱 오차 합 |
|------------|--------------|----------------|--------------|
| 원본       | \[0.4, 0.4\] | \[1.2, 1.2\]   | 0            |
| RTN        | \[0, 0\]     | \[0, 0\]       | 2.880        |
| 첫 열 고정 | \[0, 0.4\]   | \[0.8, 0.4\]   | 0.800        |
| 연속 보정  | \[0, 0.72\]  | \[1.44, 0.72\] | 0.288        |
| GPTQ 최종  | \[0, 1\]     | \[2, 1\]       | **0.680**    |

가중치 자체의 제곱 오차는 RTN의 0.32에서 GPTQ의 0.52로 커졌다. 반면 출력 제곱 오차는 2.88에서 0.68로 **약 76.4% 감소**했다. 이 수치는 위 두 샘플에 한정된다.

</div>

<div id="implementation" class="section">

## 수식에서 실제 GPTQ 구현으로

### 행마다 같은 헤시안을 재사용한다

입력 차원이 4,096이면 헤시안은 4,096 × 4,096이고 FP32 저장 공간은 64 MiB다. 모든 출력 뉴런이 입력을 공유하므로 한 번 구한 보정 비율을 열 전체에 적용할 수 있다.

### 고정된 가중치는 이후 보정에서 제외한다

역행렬에서 행과 열만 지우면 일반적으로 남은 헤시안의 역행렬을 얻을 수 없다. q번째 좌표를 고정한 뒤에는 다음 식으로 갱신해야 한다. 아래의 −q는 해당 행과 열을 제거한다는 뜻이다.

<div class="eq">

$$K_{new} = \left( K - \frac{K_{:,q}K_{q,:}}{K_{qq}} \right)_{- q, - q}$$

</div>

### 댐핑과 촐레스키 분해

입력 특성이 선형 종속이면 헤시안의 역행렬이 존재하지 않을 수 있다. 대각에 작은 양수 λ를 더하면 수치적으로 안정되고 큰 보정에 비용이 부과된다. 원 논문은 대각 평균의 1%를 사용했다.

<div class="eq">

$$H_{d} = H + \lambda I,\qquad H_{d}^{- 1} = U^{T}U$$

</div>

U는 상삼각행렬이다. 각 단계에서 필요한 역행렬 갱신 정보를 이 행렬에 미리 담는다. 공식 구현의 `Hinv`에는 최종적으로 U가 들어간다.

<div class="eq">

$${\hat{W}}_{:,j} = Q(W_{:,j})$$

</div>

<div class="eq">

$$E_{:,j} = \frac{W_{:,j} - {\hat{W}}_{:,j}}{U_{jj}}$$

</div>

<div class="eq">

$$\left. W_{:,j:}\leftarrow W_{:,j:} - E_{:,j}U_{j,j:} \right.$$

</div>

마지막 항은 열벡터와 행벡터의 외적이다. j번째 열은 정확히 양자화 값이 되고 뒤쪽 열들은 보정된다. 실제 구현은 블록 안에서 순차적으로 보정하고 블록 바깥의 갱신은 모아 행렬곱으로 처리한다.

### NumPy로 예제 재현

아래 코드는 유도를 따라가기 위해 각 단계의 역행렬을 새로 계산한다. 예제의 헤시안은 가역이므로 댐핑을 생략했다. 실제 저비트 포맷의 스케일 계산과 비트 패킹도 생략했다.

    import numpy as np

    W = np.array([[0.4, 0.4]])
    X = np.array([[1., 2.], [2., 1.]])
    Y = W @ X
    H = 2 * X @ X.T
    work = W.copy()

    for j in range(W.shape[1]):
        # 남은 좌표만으로 구성한 헤시안의 역행렬
        K = np.linalg.inv(H[j:, j:])
        w = work[:, j].copy()
        r = np.round(w) - w
        direction = K[:, 0] / K[0, 0]
        work[:, j:] += np.outer(r, direction)
        print(work)

    def loss(A):
        return np.sum((Y - A @ X) ** 2)

    print("RTN", loss(np.round(W)))  # 2.88
    print("GPTQ", loss(work))        # 0.68

</div>

<div id="summary" class="section">

## SLAM의 최소제곱 문제와 연결하기

ICP에서 자세 변화가 잔차에 미치는 영향을 야코비안으로 기술하듯, 여기서는 가중치 변화가 출력에 미치는 영향을 기술한다.

<div class="eq">

$$r(w) = X^{T}(w - w_{0}),\quad J = X^{T}$$

</div>

<div class="eq">

$$H = 2J^{T}J = 2XX^{T}$$

</div>

ICP에서는 잔차가 자세에 대해 비선형일 수 있어 Gauss–Newton 헤시안이 근사치다. 여기서는 잔차가 가중치에 대해 선형이라 정확하다. 앞의 2는 제곱합에 ½을 붙이지 않은 데서 나온다.

고유벡터를 $v_{i}$, 고유값을 $\lambda_{i}$로 쓰면 각 방향의 비용을 따로 볼 수 있다.

<div class="eq">

$$\mathcal{L} = \frac{1}{2}\sum\limits_{i}\lambda_{i}(v_{i}^{T}\Delta w)^{2}$$

</div>

긴 복도에서 진행 방향 이동이 잘 관측되지 않는 것처럼, 보정 데이터로는 변화가 드러나지 않는 가중치 조합이 있을 수 있다. 고유값이 0인 방향은 수집한 입력에서 출력을 바꾸지 않는다. 새로운 입력에서도 같은 성질이 유지된다는 보장은 없다.

보정 데이터에 따라 결과가 달라질까?

입력이 바뀌면 그람 행렬과 보정 비율도 달라질 수 있다. 실제 배포 시 자주 등장하는 입력 유형을 보정 데이터에 포함하고, 별도 평가 데이터에서 성능을 확인하는 이유다.

비대각 원소가 모두 0이면 어떻게 될까?

역행렬도 대각행렬이므로 다른 가중치로 전달되는 보정량은 0이다. 격자와 반올림 규칙이 고정되어 있으면 RTN과 같은 결과를 얻는다.

역전파나 정답 라벨이 필요할까?

해당 선형 레이어의 원본 출력을 기준으로 삼으므로 입력 활성값만으로 헤시안을 구성할 수 있다. 전체 모델의 교차 엔트로피를 역전파할 필요가 없다.

> **핵심 정리**  
> 헤시안은 가중치 변화가 출력에 미치는 비용을 나타낸다. 역헤시안의 한 열을 대각 원소로 나누면, 하나의 가중치를 고정했을 때 다른 가중치가 움직여야 할 비율을 얻는다.

</div>

**원문과 구현**[Frantar et al. · GPTQ, ICLR 2023 · 식 (1)–(5), 알고리즘 1](https://arxiv.org/pdf/2210.17323)[공식 구현 · gptq.py의 add_batch와 fasterquant](https://github.com/IST-DASLab/gptq/blob/main/gptq.py)[맨 위로 ↑](#)

</div>

**다음에 연결해서 읽을 자료**<a href="QKV.html" class="shelf-inline">QKV 입문 ↗</a><a href="KV-Cache.html" class="shelf-inline">KV 캐시 특집 ↗</a>

<div class="shelf-copyright">

공개 연구 기반 교육자료. 논문의 원문 도판(허가된 CC BY 4.0)은 본문에 출처·변경 사항을 표시했으며 [라이선스 원문](https://creativecommons.org/licenses/by/4.0/)을 따른다. 원문과 자체 재구성 도식 및 가상 예제는 구별된다. 해당 자료는 실제 산업 프로젝트의 구현·실험 결과가 아니다.  
[연구 서재 홈](../index.html)

</div>
