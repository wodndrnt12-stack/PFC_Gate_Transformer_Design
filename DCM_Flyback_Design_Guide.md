# DCM Flyback Transformer 설계 가이드 (with Trade-Off)

---

## Phase A. 사용자 입력 (User Input)

---

### STEP 1. 전기적 사양
| 항목 | 값 | 비고 |
|---|---|---|
| Vin | 15 V | DC 입력 |
| Vout | 12 V | ×3 tap (Gate_R/S/T) |
| Pout (합산) | 0.33 W | 각 tap 균등 부하 |
| Fsw | 400 kHz | 스위칭 주파수 |
| η | 80% | 목표 효율 |
| VD_F | 0.4 V | 다이오드 순방향 전압 |
| Dmax 범위 | 20% ~ 50% | Duty 허용 범위 |

> **산출값:** Pin = Pout/η = 0.41W, Pout/tap = 0.11W, Iout/tap = 9.17mA

---

### STEP 2. Core 선정
| 항목 | 값 | 비고 |
|---|---|---|
| Core | EE1614 | 사용자 선정 |
| Ae | 18.7 mm² | 유효 단면적 |
| 권선 가능 높이 | 8.5 mm | Bobbin 기준 |
| Air gap 제약 | ≥ 0.1 mm | 가공 하한 |

> **Trade-off:**
> - Ae ↑ → Bmax ↓, 턴수 여유 ↑, **Size/Cost ↑**
> - Ae ↓ → Bmax ↑, **턴수 여유 ↓**

---

### STEP 3. Wire 선정
| 항목 | 값 | 비고 |
|---|---|---|
| Wire 종류 | TIW (삼중절연) | 사용자 선정 |
| Wire bare 직경 | 0.2 mm | 사용자 선정 |
| Wire OD (피복 포함) | 0.4 mm | 사용자 선정 |
| 전류밀도 기준 | 5 A/mm² | 사용자 선정 |

> **검증값:** Skin depth(δ) = 66.2/√400k = 0.105mm → wire r=0.1mm ≈ δ, OK
> **산출값:** Wire 단면적 = 0.0314mm², 허용전류 = **157mA**

> **Trade-off:**
> - Wire 굵게 → 허용전류 ↑, Copper Loss ↓, **감을 수 있는 턴수 ↓**
> - Wire 가늘게 → 턴수 ↑, **허용전류 ↓**

---

### STEP 4. 소자 선정
| 항목 | 값 | 비고 |
|---|---|---|
| MOSFET\_[BD7F100HFN] | VDS\_Max = 50 V | 사용자 선정 |
| Diode | 1SS355VMTE-17 | 사용자 선정 |
| Cout | 미정 | 리플 기준 필요 |
| RCD Snubber | 미정 | 이후 설계 |

> **Trade-off:**
> - MOSFET 고내압 → Margin ↑, **Rds\_on ↑ → Conduction Loss ↑**
> - Diode 고내압 → **VD\_F ↑ → 효율 ↓**
> - Cout ↑ → 리플 ↓, **Size ↑**

---
---

## Phase B. 설계 출력 (Calculated Output)

---

### STEP 5. 최대 턴수 산출
`입력 ← STEP 2(권선높이), STEP 3(Wire OD)`

| 항목 | 산출 | 결과 |
|---|---|---|
| 최대 턴수 | 8.5 / 0.4 | **21 T (max)** |

> STEP 2(Core) + STEP 3(Wire) 조합으로 결정 — 이후 설계의 **상한 제약**

---

### STEP 6. Turns Ratio (n) 결정
`입력 ← STEP 1(Vin, Vout)`

| 항목 | 산출 | 결과 |
|---|---|---|
| n = Ns/Np | Vout ≈ Vin 수준 | **n = 1** |

> **Trade-off:**
> - n ↑ → Vout 확보 용이, **Is\_pk ↑**
> - n ↓ → Is\_pk ↓, **Duty ↑ → DCM 마진 ↓, VDS 반사전압 ↑**

---

### STEP 7. Np, Ns 확정
`입력 ← STEP 5(max 턴수), STEP 6(n)`

| 항목 | 결과 |
|---|---|
| Np | **20 T** (≤ 21T max, 여유 1T) |
| Ns (Gate\_R) | **20 T** |
| Ns (Gate\_S) | **20 T** |
| Ns (Gate\_T) | **20 T** |

**권선 배치 검증:**

| Layer | 권선 | Turns | Wire | 폭 |
|---|---|---|---|---|
| L1 | Primary (Np) | 20 T | TIW 0.2/0.4 | 8.0 mm |
| L2 | Gate\_R (Ns1) | 20 T | TIW 0.2/0.4 | 8.0 mm |
| L3 | Gate\_S (Ns2) | 20 T | TIW 0.2/0.4 | 8.0 mm |
| L4 | Gate\_T (Ns3) | 20 T | TIW 0.2/0.4 | 8.0 mm |

> **20T × 0.4mm = 8.0mm ≤ 8.5mm → 각 권선 1 Layer 감김 가능, 총 4 Layers**

> **Trade-off:**
> - Np ↑ → lg ↑, Bmax ↓, **권선 공간 ↓**
> - Np ↓ → lg ↓, **Bmax ↑ + Ip\_pk ↑ (이중 악화 주의)**

---

### STEP 8. Duty 설정
`입력 ← STEP 1(Vin, Pin, Fsw, Dmax범위), STEP 7(Np)`

| 항목 | 산출 |
|---|---|
| 선정 Duty | **37%** |
| 선정 근거 | Np=20T, lg=0.100mm 정합 |

> **Trade-off:**
> - D ↑ → Lp ↑, Ip\_pk ↓, **Bmax ↑, DCM 마진 ↓**
> - D ↓ → Bmax ↓, DCM 마진 ↑, **Ip\_pk ↑ → MOSFET 스트레스 ↑**

---

### STEP 9. Lp 산출
`입력 ← STEP 1(Vin, Pin, Fsw), STEP 8(D)`

| 항목 | 산출 |
|---|---|
| 수식 | Vin²·D²/(2·Pin·Fsw) |
| 계산 | 15²×0.37²/(2×0.41×400k) |
| Lp | **94.0 µH** |

> **Trade-off:**
> - Lp ↑ → lg ↑ (Np 고정), **가공 공차 영향 ↑, Fringing ↑**
> - Lp ↓ → **Ip\_pk ↑ → 전류 스트레스 ↑**
> - Lp ∝ D² — STEP 8과 연동

---

### STEP 10. Air Gap (lg) 산출
`입력 ← STEP 2(Ae), STEP 7(Np), STEP 9(Lp)`

| 항목 | 산출 |
|---|---|
| 수식 | µ₀·Np²·Ae / Lp |
| 계산 | 4π×10⁻⁷×20²×18.7e-6 / 94.0e-6 |
| lg | **0.100 mm** ✓ (≥ 0.1mm 충족) |

> **Trade-off:**
> - lg ↑ → Lp ↓, **Fringing ↑, EMI ↑, 가공 공차 ↑**
> - lg ↓ → Lp ↑, **Core 포화 Risk ↑, 가공 한계 (≥0.1mm)**

---

### STEP 11. Bmax 검증
`입력 ← STEP 2(Ae), STEP 7(Np), STEP 9(Lp)`

| 항목 | 산출 |
|---|---|
| Ip\_pk | 2×Pin/(Vin×D) = **147.7 mA** |
| Bmax | Lp·Ip\_pk/(Np·Ae) = **37.1 mT** |
| 기준 | < 200 mT → **PASS** |

> **Trade-off:**
> - Bmax ↑ → Core 활용률 ↑, **Core Loss ↑, 포화 Risk ↑**
> - Bmax ↓ → 여유 ↑, **과잉 설계**
> - 정리: Bmax = Vin·D/(Fsw·Np·Ae)

---

### STEP 12. DCM 검증
`입력 ← STEP 1(Vin, Vout, VD_F), STEP 6(n), STEP 8(D)`

| 항목 | 산출 |
|---|---|
| D2 | D·Vin/(n·(Vout+VD\_F)) = **0.448** |
| D + D2 | 0.37 + 0.448 = **0.818** |
| 판정 | < 1 → **DCM 확인** |

> **Trade-off:**
> - D+D2 여유 ↑ → DCM 안정, **에너지 전달 효율 ↓**
> - D+D2 → 1 접근 시 **CCM 진입 → 설계 전제 붕괴**

---

### STEP 12-1. Vout 역검증
`입력 ← STEP 6(n), STEP 8(D), STEP 12(D2)`

| 항목 | 산출 |
|---|---|
| 수식 | Vout = n × Vin × (D2/D) − VD\_F |
| 역산 | 1 × 15 × (0.448/0.37) − 0.4 |
| Vout | **17.76 − 0.4 = 17.36 V** |

> ※ 개방 루프(무부하) 역산값. 피드백 제어에 의해 **D가 조절되어 Vout = 12V 유지**.
> 역산 Vout > 목표 Vout → 정상 제어 가능 확인

---

### STEP 13. 전류 산출
`입력 ← STEP 1(Pin, Vin), STEP 6(n), STEP 8(D), STEP 12(D2)`

| 항목 | 수식 | 결과 |
|---|---|---|
| Ip\_pk | 2·Pin/(Vin·D) | **147.7 mA** |
| Ip\_rms | Ip\_pk·√(D/3) | **51.9 mA** |
| Is\_pk (각 tap) | Ip\_pk·n/3 | **49.2 mA** |
| Is\_rms (각 tap) | Is\_pk·√(D2/3) | **19.0 mA** |

> **Trade-off:**
> - Ip\_pk ↑ → MOSFET Loss ↑, Copper Loss ↑
> - 탭 수 ↑ → Is 분산 ↓, **층수 ↑ → Leakage ↑**

---

### STEP 14. Margin 판정
`입력 ← STEP 4(소자), STEP 11(Bmax), STEP 12(DCM), STEP 13(전류)`

**VDS 산출:**
> VDS = Vin + (Vout + VD\_F) × (Np/Ns) = 15 + 12.4 × 1 = **27.4 V** (Spike 제외)

| 항목 | 기준 | 설계값 | Margin | 판정 |
|---|---|---|---|---|
| VDS | 50 V | 27.4 V | 45.2% | **PASS** ※ |
| Bmax | 200 mT | 37.1 mT | 81.5% | **PASS** |
| DCM | D+D2 < 1 | 0.818 | 18.2% | **PASS** |
| 전류밀도 (Pri) | 157 mA | 147.7 mA | 5.9% | **PASS** |
| 전류밀도 (Sec) | 157 mA | 49.2 mA | 68.7% | **PASS** |
| 권선폭 | 8.5 mm | 8.0 mm | 5.9% | **PASS** |

> **Trade-off:**
> - VDS Margin ↓ → **Spike 시 MOSFET 파괴**
> - Bmax Margin ↓ → **Core 포화 → 소자 파괴**
> - DCM Margin ↓ → **CCM 진입 → 제어 불안정**

---

## 핵심 Trade-Off 체인
```
Np ↓ → Bmax ↑ + Ip_pk ↑ (이중 악화)
D ↑  → Bmax ↑ + DCM 마진 ↓
D ↓  → Ip_pk ↑ + MOSFET 스트레스 ↑
Wire 굵게 → 전류 여유 ↑ + 턴수 여유 ↓
lg ↑ → Lp ↓ + Fringing/EMI ↑
```

> **설계 균형점: Np, D, Wire의 3요소가 서로 얽혀 있으며, Core Ae가 이 모든 것의 천장을 결정한다.**
