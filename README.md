# 기계학습 실습 기말 프로젝트

Oxford-IIIT Pet의 흑백 사진을 사용해 고양이와 강아지를 분류한다. 기본 CNN과 스타일 전이, VAE, VAE+Flow Matching 증강을 비교한다.

## Colab 실행 방법

1. [Colab에서 노트북 열기](https://colab.research.google.com/github/s7253/machine-learning-practice-final/blob/main/ml_final.ipynb)를 클릭한다.
2. 런타임 유형에서 GPU를 선택한다.
3. **런타임 → 모두 실행**을 누른다. 첫 셀이 새 작업 폴더를 만든 뒤 제출 데이터와 고정 분할을 GitHub에서 내려받는다.
4. 첫 실행은 모델을 처음부터 학습하므로 시간이 걸린다. 마지막 셀에서 같은 시험 사진 180장에 대한 성능표와 혼동행렬을 확인한다. 중간에 학습을 재개할 때는 같은 런타임에서 중단된 셀부터 실행한다.

## VAE + Flow Matching 재실행 시 참고 사항

Flow 모델은 6×6 특징맵을 12×12로 확대할 때 양선형 보간(`F.interpolate`, `mode="bilinear"`)을 사용한다. [PyTorch 공식 문서](https://docs.pytorch.org/docs/stable/generated/torch.nn.functional.interpolate.html)에 따르면 이 연산은 CUDA 환경에서 역전파할 때 기울기 계산 결과가 실행마다 미세하게 달라질 수 있다. 이 차이가 반복 학습 과정에서 누적되면 같은 데이터 분할과 난수 시드를 사용해도 생성 이미지와 최종 분류 정확도에 차이가 생길 수 있다.

[노트북](ml_final.ipynb) 마지막 셀에 저장된 발표 당시 시험 정확도는 **72.78%**(180장 중 131장)였고, Colab에서 한 차례 재학습했을 때는 **74.44%**(134장)였다. 양선형 보간의 영향은 두 실행을 비교하는 것만으로는 확인하기 어렵다.

## 파일 구성

- `ml_final.ipynb` — 데이터 로드, 모델 학습, 최종 성능 비교
- `data/oxford_pet_gray.npz` — 흑백 96×96 이미지 1,200장과 라벨, 원본 ID
- `data/split_indices.npz` — 학습 840장, 검증 180장, 시험 180장에 대한 인덱스
- `outputs/` — 실행 중 체크포인트와 결과가 저장되는 이번 실행의 임시 폴더

원본 데이터 출처는 [Oxford-IIIT Pet Dataset](https://www.robots.ox.ac.uk/~vgg/data/pets/)이다. 실험용 데이터 파일 합계는 약 7.40 MB다.

데이터 출처: Parkhi, Vedaldi, Zisserman, Jawahar, *Cats and Dogs* (CVPR 2012). 사진의 저작권은 원 소유자에게 있다. 제출 데이터는 원본에서 일부를 선택해 흑백 변환, 크기 조절, 여백 추가를 한 것이며 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)으로 제공한다.
