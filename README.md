# MOM-TOM: Research Proposal & Experimental Plan

## 1) 논문 개요
- **제목**: *MOM-TOM: A Mixture of Models Framework for Enhancing Theory of Mind in Multi-Agent Systems*
- **핵심 목표**: 멀티 에이전트 시스템에서 ToM 추론을 확장 가능하고(Scalable), 논리적으로 일관되게(Consistent) 수행하는 모듈형 프레임워크 제안.

## 2) 연구 배경 및 문제 정의
기존 ToM 연구는 아래 두 한계가 반복적으로 보고됨.
1. **수동 설정 의존성**: 에이전트 모델 사양을 사람 연구자가 직접 지정해야 하며, 환경이 복잡해질수록 설정 비용이 급증함.
2. **정신 상태 통합 미흡**: Belief, Intention, Higher-order reasoning이 통합적으로 표현되지 않아 추론 충돌이 발생하기 쉬움.

이로 인해 다음 문제가 발생함.
- **확장성 저하**: 복잡한 멀티 에이전트 시나리오에서 계산량 증가 및 설계 난이도 상승.
- **논리 충돌**: 정신 상태를 결합하는 과정에서 모순된 결론이 산출될 위험.

## 3) 제안 방법: MoM-ToM
MoM-ToM은 추론을 3개 인지 도메인으로 분해하고, 도메인별 사후분포를 Mixture of Models로 통합함.

### 3.1 세 가지 전문 인지 도메인
1. **Belief**: 관찰 이력으로부터 에이전트의 믿음 상태를 추정.
2. **Social Goal**: 행위 패턴을 기반으로 의도/목표를 역추론.
3. **Recursive Reasoning**: "A는 B가 C를 어떻게 생각하는지"와 같은 고차 추론을 처리.

### 3.2 핵심 파이프라인
1. **Classification**
   - 입력 질문을 Belief / Social Goal / Recursive reasoning으로 분류.
2. **Bayesian Inverse Planning (BIP)**
   - 각 도메인에서 가설 샘플링 수행.
   - 우도 기반으로 도메인별 사후 확률 분포 계산.
3. **Mixture of Models (MoM)**
   - 독립된 도메인 사후분포를 가중합하여 최종 추론 분포 생성.
4. **Dual-Phase Verification**
   - **통계 검증**: 엔트로피 기준 \(H(P_{final}) < r\) 충족 여부 확인.
   - **논리 검증**: 추론 증거 \(E\)와 기대 증거 \(\hat{E}\)의 정렬성 \(E \approx \hat{E}\) 점검.
   - 실패 시 **Feedback Loop**를 통해 가설/가중치 재조정.

## 4) 연구 기여
- **효율성 향상**: 인지 영역 분해로 추론 병렬화 및 계산 효율 개선.
- **수학적 통합 공식화**: 분산된 추론 결과를 MoM 기반 단일 합의로 결합.
- **신뢰성 강화**: 이중 검증 + 피드백 루프로 오류 감지 및 수정.

---

## 5) 실험 계획 (AutoToM 프로토콜 기반)
아래 실험은 AutoToM 논문의 평가 방식(동일/유사한 데이터셋 구성, 동일 지표 보고)을 최대한 따르는 것을 원칙으로 함.

### 5.1 평가 대상
- **주요 비교군 (LLM only)**
  - GPT-5
  - Gemini 3.0 Pro
  - Llama-3.3-70B-Instruct
  - Qwen-2.5-7B-Instruct
- **기존 ToM 방법론 비교군**
  - SymbolicToM
  - SimToM
  - BIP-ALM
  - LIMP
  - AutoToM
- **제안 모델**
  - **MoM-ToM (GPT-5)**

### 5.2 벤치마크
- ToMi
- BigToM
- MMToM-QA
- MuMA-ToM
- Hi-ToM
- All (macro/weighted aggregate는 AutoToM 기준 재현)

### 5.3 평가지표
- 기본 지표: 정확도(Accuracy, %)
- 종합 지표: 전체 평균(All)
- 추가 분석(권장):
  - 도메인별 성능(Belief/Social goal/Recursive)
  - 검증 루프 활성화 비율
  - 불확실성 임계치 \(r\)에 따른 성능 민감도

### 5.4 결과 표 템플릿
아래 표에서 `xx.xx` 및 빈칸은 실험 후 채움.

| Method | ToMi | BigToM | MMToM-QA | MuMA-ToM | Hi-ToM | All |
|---|---:|---:|---:|---:|---:|---:|
| GPT-5 | 77.00 | 82.42 | 44.00 | 63.55 | 50.00 | 63.39 |
| Gemini 3.0 Pro |  |  |  |  |  |  |
| Llama-3.3-70B-Instruct |  |  |  |  |  |  |
| Qwen-2.5-7B-Instruct |  |  |  |  |  |  |
| SymbolicToM | 98.60 | - | - | - | 44.50 | - |
| SimToM | 79.90 | 77.50 | 51.00 | 47.63 | 71.00 | 65.41 |
| BIP-ALM | 55.60 | 50.33 | 56.17 | 33.90 | 14.50 | 42.10 |
| LIMP | 44.60 | 61.67 | 55.33 | 76.60 | 6.50 | 48.94 |
| AutoToM | 88.30 | 86.92 | 83.00 | 81.44 | 72.50 | 82.43 |
| **MoM-ToM (GPT-5)** | **xx.xx** | **xx.xx** | **xx.xx** | **xx.xx** | **xx.xx** | **xx.xx** |

### 5.5 실행 순서
1. AutoToM 설정 기준으로 데이터셋 전처리 및 split 고정.
2. 동일 프롬프트/동일 채점 규칙으로 baseline 재측정.
3. MoM-ToM의 3도메인 분해 + BIP + MoM 통합 실행.
4. Dual-phase verification 및 feedback loop 활성화.
5. 최종 표 기입 + ablation(모듈 제거 실험) 수행.

### 5.6 Ablation (권장)
- `w/o Belief`
- `w/o Social Goal`
- `w/o Recursive reasoning`
- `w/o Dual-phase verification`
- `w/o Feedback loop`
- `MoM weights uniform` vs `learned/optimized`

### 5.7 재현성 체크리스트
- 모델 버전, decoding 파라미터 고정
- 랜덤 시드 및 샘플링 횟수 기록
- 프롬프트/채점 스크립트 버전 관리
- 실패 케이스 로그 저장(추론 경로 + 검증 실패 원인)

## 6) 현재 상태
- Mixture of Models 과정 비교 실험: **완료(표의 일부 값 확보)**
- MoM-ToM 최종 행(`xx.xx`) 및 일부 baseline 빈칸: **실험 진행 예정**
- 향후: AutoToM 프로토콜 기준으로 전체 표 완성 및 ablation 보고.
