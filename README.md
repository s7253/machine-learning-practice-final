# 기계학습 실습 기말 프로젝트

Oxford-IIIT Pet의 흑백 사진을 사용해 고양이와 강아지를 분류한다. 기본 CNN과 스타일 전이, VAE, VAE+Flow Matching 증강을 비교한다.

## Colab 실행 방법

1. [Colab에서 노트북 열기](https://colab.research.google.com/github/s7253/machine-learning-practice-final/blob/main/ml_final.ipynb)를 클릭한다.
2. 런타임 유형에서 GPU를 선택한다.
3. **런타임 → 모두 실행**을 누른다. 첫 셀이 새 작업 폴더를 만든 뒤 제출 데이터와 고정 분할을 GitHub에서 내려받는다.
4. 첫 실행은 모델을 처음부터 학습하므로 시간이 걸린다. 마지막 셀에서 같은 시험 사진 180장에 대한 성능표와 혼동행렬을 확인한다. 중간에 학습을 재개할 때는 같은 런타임에서 중단된 셀부터 실행한다.

## 파일 구성

- `ml_final.ipynb` — 데이터 로드, 모델 학습, 최종 성능 비교
- `data/oxford_pet_gray.npz` — 흑백 96×96 이미지 1,200장과 라벨, 원본 ID
- `data/split_indices.npz` — 학습 840장, 검증 180장, 시험 180장에 대한 인덱스
- `outputs/` — 실행 중 체크포인트와 결과가 저장되는 이번 실행의 임시 폴더

원본 데이터 출처는 [Oxford-IIIT Pet Dataset](https://www.robots.ox.ac.uk/~vgg/data/pets/)이다. 실험용 데이터 파일 합계는 약 7.40 MB다.

데이터 출처: Parkhi, Vedaldi, Zisserman, Jawahar, *Cats and Dogs* (CVPR 2012). 사진의 저작권은 원 소유자에게 있다. 제출 데이터는 원본에서 일부를 선택해 흑백 변환, 크기 조절, 여백 추가를 한 것이며 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)으로 제공한다.
