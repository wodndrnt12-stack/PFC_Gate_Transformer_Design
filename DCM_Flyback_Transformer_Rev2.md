# 최종 설계 요약 (Rev.2) — DCM Flyback Transformer

---

## A. 입력 사양 (Input Spec)

| 항목 | 값 |
|---|---|
| DC_Vin | 15 V |
| Fsw | 400 kHz |
| VD_F | 0.4 V |
| Pin | 0.41 W |
| Efficiency | 80% |
| Vout | 12 V (×3 tap) |
| Pout | 0.33 W (합산) |
| Dmax | 0.37 (37%) |
| Core | EE1614 |
| Ae | 18.7 mm² |
| Air Gap | ≥ 0.1 mm |
| 권선 가능 높이 | 8.5 mm |
| Wire | TIW, 0.2mm(bare) / 0.4mm(coated) |
| 전류밀도 | 5 A/mm² |
| MOSFET\_[BD7F100HFN] | VDS\_Max = 50 V |
| Diode | 1SS355VMTE-17 |

---

## B. 출력 결과 (Design Output)

| 항목 | 수식 | 결과 |
|---|---|---|
| Lp | Vin²·D²/(2·Pin·Fsw) | **94.0 µH** |
| Ip\_pk | 2·Pin/(Vin·D) | **147.7 mA** |
| Np | √(Lp·lg/(µ₀·Ae)) | **20 T** |
| Ns (각 tap) | Np × n (n=1) | **20 T** |
| lg | µ₀·Np²·Ae/Lp | **0.100 mm** ✓ |
| Bmax | Lp·Ip\_pk/(Np·Ae) | **37.1 mT** |
| D2 | D·Vin/(n·(Vout+VD\_F)) | **0.448** |
| D + D2 | — | **0.818 < 1 → DCM 확인** |
| Ip\_rms | Ip\_pk·√(D/3) | **51.9 mA** |
| Is\_pk (각 tap) | Ip\_pk·n / 3 | **49.2 mA** |
| Is\_rms (각 tap) | Is\_pk·√(D2/3) | **19.0 mA** |
| Skin depth (δ) | 66.2/√f | **0.105 mm** (wire r=0.1mm ≈ δ, OK) |

---

## C. 권선 배치 (Winding Layout)

| Layer | 권선 | Turns | Wire | 폭 (20T×0.4mm) |
|---|---|---|---|---|
| L1 | Primary (Np) | 20 T | TIW 0.2/0.4 | 8.0 mm |
| L2 | Gate\_R (Ns1) | 20 T | TIW 0.2/0.4 | 8.0 mm |
| L3 | Gate\_S (Ns2) | 20 T | TIW 0.2/0.4 | 8.0 mm |
| L4 | Gate\_T (Ns3) | 20 T | TIW 0.2/0.4 | 8.0 mm |

> **20T × 0.4mm = 8.0mm ≤ 8.5mm → 각 권선 1 Layer 감김 가능**
> 총 **4 Layers** (1 Pri + 3 Sec)

---

## D. Margin 판정

| 항목 | 기준 | 설계값 | Margin | 판정 |
|---|---|---|---|---|
| VDS | 50 V | 27.4 V (Vin+Vr) | 45.2% | **PASS** ※ |
| Bmax | 200 mT | 37.1 mT | 81.5% | **PASS** |
| DCM | D+D2 < 1 | 0.818 | 18.2% | **PASS** |
| 전류밀도 (Pri) | 157 mA (5A/mm²) | 147.7 mA | 5.9% | **PASS** |
| 전류밀도 (Sec) | 157 mA | 49.2 mA | 68.7% | **PASS** |
| 권선폭 | 8.5 mm | 8.0 mm | 5.9% | **PASS** |

> ※ VDS 45.2% — Snubber 미적용 상태. Spike 전압 포함 시 재검증 필요.

---

## E. 미결 항목

| 항목 | 상태 |
|---|---|
| Cout 선정 | 미정 (리플 기준 미확정) |
| RCD Snubber 설계 | 이후 설계로 보류 |
| VDS spike 재검증 | Snubber 설계 시 재평가 |
