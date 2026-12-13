# AI_study_computational_structural_biology

[English](README.md) | 한국어

## 프로젝트 소개

계산구조생물학, 생물물리학, 생물정보학 및 인공지능을 논문 기반으로 학습하는 개인 연구 포트폴리오입니다. 기초 과학 원리와 현대 연구를 재현 가능한 소규모 Python 실습으로 연결합니다.

## 학습 목표

- 단백질 구조, 서열, 진화 및 분자 간 상호작용 이해
- 계산생물학에 필요한 수학적·물리학적 기초 학습
- 핵심 알고리즘 직접 구현 및 한계 평가
- 구조 예측, 분자 도킹, 결합 친화도 예측 및 생성형 단백질 설계 학습
- Git과 GitHub를 활용한 재현 가능한 연구 기록 구축

## 학습 현황

**완료: 1/15 (6.7%, 프로젝트 개수 기준)**

현재: Project 01 완료 → Project 02 학습 예정

주당 2~2.5시간, 남은 예상 기간 53주(106~132.5시간). 일정은 유동적입니다.

## 전체 로드맵

| 번호 | 프로젝트 | 핵심 개념 | 상태 | 예상 주수 |
| --- | --- | --- | --- | --- |
| 01 | 단백질 구조 표현 | PDB, 거리 행렬, 접촉 지도 | 완료 | — |
| 02 | 구조 정렬 | RMSD, 회전행렬, SVD, Kabsch | 다음 학습 | 3 |
| 03 | 단백질 기하학 | 이면각, Ramachandran plot | 예정 | 3 |
| 04 | 서열 정렬과 진화 | 동적 계획법, MSA, 공진화 | 예정 | 4 |
| 05 | 단백질 에너지 | 퍼텐셜 에너지, Force field | 예정 | 3 |
| 06 | 단백질 동역학 | MD, NMA, PCA | 예정 | 4 |
| 07 | 결합 열역학 | Kd, 자유에너지, 엔트로피 | 예정 | 3 |
| 08 | 분자 도킹 | 결합 자세 탐색, 점수 함수, 평가 | 예정 | 4 |
| 09 | 분자 머신러닝 | 분자 특성, 회귀, 검증 | 예정 | 3 |
| 10 | 그래프 신경망 | 분자 그래프, Message passing | 예정 | 4 |
| 11 | Transformer와 단백질 언어 모델 | Attention, Embedding | 예정 | 4 |
| 12 | 단백질 구조 예측 | AlphaFold2, ESMFold, 신뢰도 | 예정 | 4 |
| 13 | 생성형 AI와 단백질 설계 | ProteinMPNN, RFdiffusion, AlphaFold3(복합체 구조 예측) | 예정 | 4 |
| 14 | AI 결합 친화도 및 자세 예측 | BA-Pred, RMSD-Pred, Benchmark | 예정 | 4 |
| 15 | 독립 연구 | 가설, 검증, 재현성 | 예정 | 6 |

## Project 01. 단백질 구조 표현

**상태: 완료 (거리 행렬 및 접촉 지도 구현)**

### 목표

- PDB 구조에서 Cα 좌표 추출
- 원자 간 거리 행렬 계산
- 잔기 접촉 지도 생성
- 분자 그래프 표현의 기초 확립

### 데이터

기존 프로젝트 README에 기록된 PDB ID: 3BTA. 이후 실습에는 라이소자임, 유비퀴틴 등 공개 비독소 모델 단백질을 사용합니다.

### 사용 도구

Biopython, NumPy, Pandas, Matplotlib.

## 다음 학습: Project 02. 구조 정렬

- [ ] RMSD 직접 구현 및 평행이동 효과 분석
- [ ] 중심화와 회전행렬 이해
- [ ] SVD 기반 Kabsch 알고리즘 구현 및 검증

## 주요 학습 논문


### 기초 연구

- Kabsch (1976). A solution for the best rotation to relate two sets of vectors. https://doi.org/10.1107/S0567739476001873
- Ramachandran et al. (1963). Stereochemistry of polypeptide chain configurations. https://doi.org/10.1016/S0022-2836(63)80023-6
- Needleman and Wunsch (1970). A general method applicable to the search for similarities in the amino acid sequence of two proteins. https://doi.org/10.1016/0022-2836(70)90057-4
- Tirion (1996). Large amplitude elastic motions in proteins from a single-parameter, atomic analysis. https://doi.org/10.1103/PhysRevLett.77.1905
- Trott and Olson (2010). AutoDock Vina. https://doi.org/10.1002/jcc.21334

### 머신러닝 및 현대 단백질 연구

- Gilmer et al. (2017). Neural Message Passing for Quantum Chemistry. https://proceedings.mlr.press/v70/gilmer17a.html
- Vaswani et al. (2017). Attention Is All You Need. https://arxiv.org/abs/1706.03762
- Jumper et al. (2021). Highly accurate protein structure prediction with AlphaFold. https://doi.org/10.1038/s41586-021-03819-2
- Lin et al. (2023). Evolutionary-scale prediction of atomic-level protein structure with a language model. https://doi.org/10.1126/science.ade2574
- Dauparas et al. (2022). Robust deep learning-based protein sequence design using ProteinMPNN. https://doi.org/10.1126/science.add2187
- Watson et al. (2023). De novo design of protein structure and function with RFdiffusion. https://doi.org/10.1038/s41586-023-06415-8
- Abramson et al. (2024). Accurate structure prediction of biomolecular interactions with AlphaFold 3. https://doi.org/10.1038/s41586-024-07487-w
- Sim and Lee (2026). BA-Pred and RMSD-Pred. https://doi.org/10.1021/acs.jcim.5c02591

## 학습 방법

연구 질문 → 논문 리뷰 → 수학·물리학 배경 → Python 구현 → 검증 → 결과 해석 → Git Commit.

기초 학습 및 구현 70%, 현대 핵심 논문 20%, 최신 연구 탐색 10%를 권장합니다. 매월 최신 논문 한 편의 초록과 주요 그림을 살펴봅니다.

## 재현성 및 한계

이 저장소는 교육용 포트폴리오이며 출판된 모델의 완전한 재현을 주장하지 않습니다. 예정된 프로젝트는 완료된 연구 결과가 아닙니다. 데이터 출처, 소프트웨어 의존성, 가정과 한계를 기록하며 회사의 기밀 데이터는 포함하지 않습니다. 논문 목록은 새로운 연구에 따라 갱신합니다.
