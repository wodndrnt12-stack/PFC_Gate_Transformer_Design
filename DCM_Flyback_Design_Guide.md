# DCM Flyback Transformer 설계 가이드 (with Trade-Off)

---

## STEP 1. Spec 확정
`출력 → STEP 2, 3, 5, 7`

| 항목 | 값 |
|---|---|
| Vin | 15 V |
| Vout | 12 V (×3 tap) |
| Pout (합산) | 0.33 W |
| Pout (각 tap) | 0.11 W |
| Iout (각 tap) | 0.11/12 = **9.17 mA** |
| Pin | 0.41 W |
| Fsw | 400 kHz |
| η | 80% |
| VD_F | 0.4 V |

> 고정 구속 조건 — Trade-off 없음

---

## STEP 2. Core 선정
`입력 ← STEP 1(Pout) | 출력 → STEP 4, 9, 10`

| 항목 | 값 |
|---|---|
| Core | EE1614 |
| Ae | 18.7 mm² |
| 권선 가능 높이 | 8.5 mm |

> **Trade-off:**
> - Ae ↑ → Bmax ↓, 턴수 여유 ↑, **Size/Cost ↑**
> - Ae ↓ → Bmax ↑, **턴수 여유 ↓**

---

## STEP 3. Wire 선정
`입력 ← STEP 1(Fsw) | 출력 → STEP 4, 12`

| 항목 | 산출 |
|---|---|
| Skin depth (δ) | 66.2/√400k = **0.105 mm** |
| Wire bare 직경 | 0.2 mm (r=0.1mm ≈ δ, OK) |
| Wire OD (TIW) | 0.4 mm |
| Wire 단면적 | π×0.1² = 0.0314 mm² |
| 허용 전류 (5A/mm²) | **157 mA** |

> **Trade-off:**
> - Wire 굵게 → 허용전류 ↑, Copper Loss ↓, **감을 수 있는 턴수 ↓**
> - Wire 가늘게 → 턴수 ↑, **허용전류 ↓**

---

## STEP 4. 최대 턴수 산출
`입력 ← STEP 2(권선높이), STEP 3(Wire OD) | 출력 → STEP 6`

| 항목 | 산출 |
|---|---|
| 권선 가능 높이 | 8.5 mm |
| Wire OD | 0.4 mm |
| 최대 턴수 | 8.5 / 0.4 = **21 T (max)** |

> **Trade-off:**
> - STEP2(Core)와 STEP3(Wire)의 결과로 결정 — 이후 설계의 **상한 제약**
> - Wire OD ↓ → 턴수 ↑, but 허용전류 ↓

---

## STEP 5. Turns Ratio (n) 결정
`입력 ← STEP 1(Vin, Vout) | 출력 → STEP 6, 11`

| 항목 | 산출 |
|---|---|
| n = Ns/Np | Vout ≈ Vin 수준 → **n = 1** |
| Np = Ns | 동일 턴수 구조 |

> **Trade-off:**
> - n ↑ → Vout 확보 용이, **Is\_pk ↑**
> - n ↓ → Is\_pk ↓, **Duty ↑ → DCM 마진 ↓, VDS 반사전압 ↑**

---

## STEP 6. Np, Ns 확정
`입력 ← STEP 4(max 턴수), STEP 5(n) | 출력 → STEP 7, 8, 9, 10`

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

## STEP 7. Duty 설정
`입력 ← STEP 1(Vin, Vout), STEP 6(Np) | 출력 → STEP 8, 11`

| 항목 | 산출 |
|---|---|
| Dmax 범위 | 20% ~ 50% |
| 선정 Duty | **37%** |
| 선정 근거 | Np=20T, lg=0.100mm 정합 |

> **Trade-off:**
> - D ↑ → Lp ↑, Ip\_pk ↓, **Bmax ↑, DCM 마진 ↓**
> - D ↓ → Bmax ↓, DCM 마진 ↑, **Ip\_pk ↑ → MOSFET 스트레스 ↑**

---

## STEP 8. Lp 산출
`입력 ← STEP 1(Vin, Pin, Fsw), STEP 7(D) | 출력 → STEP 9, 10`

| 항목 | 산출 |
|---|---|
| 수식 | Vin²·D²/(2·Pin·Fsw) |
| 계산 | 15²×0.37²/(2×0.41×400k) |
| Lp | **94.0 µH** |

> **Trade-off:**
> - Lp ↑ → lg ↑ (Np 고정), **가공 공차 영향 ↑, Fringing ↑**
> - Lp ↓ → **Ip\_pk ↑ → 전류 스트레스 ↑**
> - Lp ∝ D² — STEP 7과 연동

---

## STEP 9. Air Gap (lg) 산출
`입력 ← STEP 2(Ae), STEP 6(Np), STEP 8(Lp) | 출력 → 가공 사양`

| 항목 | 산출 |
|---|---|
| 수식 | µ₀·Np²·Ae / Lp |
| 계산 | 4π×10⁻⁷×20²×18.7e-6 / 94.0e-6 |
| lg | **0.100 mm** ✓ (≥ 0.1mm 충족) |

> **Trade-off:**
> - lg ↑ → Lp ↓, **Fringing ↑, EMI ↑, 가공 공차 ↑**
> - lg ↓ → Lp ↑, **Core 포화 Risk ↑, 가공 한계 (≥0.1mm)**

---

## STEP 10. Bmax 검증
`입력 ← STEP 2(Ae), STEP 6(Np), STEP 8(Lp) | 출력 → STEP 13`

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

## STEP 11. DCM 검증
`입력 ← STEP 1(Vin, Vout, VD_F), STEP 5(n), STEP 7(D) | 출력 → STEP 12, 13`

| 항목 | 산출 |
|---|---|
| D2 | D·Vin/(n·(Vout+VD\_F)) = **0.448** |
| D + D2 | 0.37 + 0.448 = **0.818** |
| 판정 | < 1 → **DCM 확인** |

> **Trade-off:**
> - D+D2 여유 ↑ → DCM 안정, **에너지 전달 효율 ↓**
> - D+D2 → 1 접근 시 **CCM 진입 → 설계 전제 붕괴**

---

## STEP 11-1. Vout 역검증
`입력 ← STEP 5(n), STEP 7(D), STEP 11(D2)`

| 항목 | 산출 |
|---|---|
| 수식 | Vout = n × Vin × (D2/D) − VD\_F |
| 역산 | 1 × 15 × (0.448/0.37) − 0.4 |
| Vout | **17.76 − 0.4 = 17.36 V** |

> ※ 개방 루프(무부하) 역산값. 실제 정상 동작 시 피드백 제어에 의해 **D가 조절되어 Vout = 12V 유지**.
> 역산 Vout > 목표 Vout → 정상 제어 가능 확인 (Duty 줄여서 12V 도달)

---

## STEP 12. 전류 산출
`입력 ← STEP 1(Pin, Vin), STEP 5(n), STEP 7(D), STEP 11(D2) | 출력 → STEP 13`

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

## STEP 13. Margin 판정
`입력 ← STEP 10(Bmax), STEP 11(DCM), STEP 12(전류), STEP 14(소자) | 출력 → 최종 판정`

**VDS 산출 수식:**
> VDS = Vin + (Vout + VD\_F) × (Np/Ns) = 15 + (12 + 0.4) × 1 = **27.4 V** (Snubber 미적용, Spike 제외)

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

## STEP 14. 소자 선정
`입력 ← STEP 12(전류), STEP 13(Margin) | 출력 → 최종 BOM`

| 항목 | 선정 | 상태 |
|---|---|---|
| MOSFET\_[BD7F100HFN] | VDS\_Max = 50 V | 확정 |
| Diode | 1SS355VMTE-17 | 확정 |
| Cout | 미정 | 리플 기준 필요 |
| RCD Snubber | 미정 | 이후 설계 |

> **Trade-off:**
> - MOSFET 고내압 → Margin ↑, **Rds\_on ↑ → Conduction Loss ↑**
> - Diode 고내압 → **VD\_F ↑ → 효율 ↓**
> - Cout ↑ → 리플 ↓, **Size ↑**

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
