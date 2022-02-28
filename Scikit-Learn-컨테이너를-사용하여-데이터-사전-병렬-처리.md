<br>

## 1. 필요한 라이브러리 불러오기
```python
import boto3
import io
import pandas as pd
from sagemaker import get_execution_role
from sagemaker.sklearn.processing import SKLearnProcessor
from sagemaker.processing import ProcessingInput, ProcessingOutput
```
<br>

## 2. `SKLearnProcessor` 객체 만들기
```python
role = get_execution_role()

sklearn_processor = SKLearnProcessor(
    framework_version="0.20.0",
    role=role,
    instance_type="ml.m5.xlarge",  #인스턴스 타입 설정
    instance_count=100             #인스턴스 개수 입력
    )
```
- 인스턴스 타입에 따라 전처리 작업 속도가 다르므로 인스턴스 타입과 개수를 고려하여 `SKLearnProcessor` 객체를 설정한다.<br>
     ( [AWS sagemaker 인스턴스 타입 종류 확인하기](https://aws.amazon.com/ko/sagemaker/pricing/))<br>

   &#8251; 현재 ( 2022-02-04 기준 ) 는 100개가 최대 인스턴스로 되어 있다.<br><br>

>각 인스턴스별로 한 종목 (1995 ~ 2022.01.13 주가 데이터) 전처리 하는 데 소요되는 시간
> |인스턴스 타입|소요 시간|
>|:------|---:|
>|ml.t3.medium|약 2시간|
>|ml.m5.large|약 30~40분|
>|ml.m5.xlarge|약 20~30분|<br><br>
>
<br><br>
## 3. 사전 병렬 처리 Python 스크립트 작성하기
```python
%%writefile preprocessing.py

import argparse
import os
import warnings
import pandas as pd
import numpy as np
from glob import glob

warnings.filterwarnings(action='ignore', category=DataConversionWarning)

if __name__ == "__main__":

    parser = argparse.ArgumentParser()
    args, _ = parser.parse_known_args()

    print("Received arguments {}".format(args))
    files = glob('/opt/ml/processing/input/*.csv')
    
    print("각 인스턴스 처리하는 파일 개수 : ", len(files))
       
    for i, f in enumerate(files):
        code = f[25:]                # ex) 'KR7099520009.csv' 부분만 불러오기
        df = pd.read_csv(f)            # 주가데이터 불러오기


        #불러온 주가데이터 전처리 작업 할 내용 여기에 작성

       
        output_path = os.path.join('/opt/ml/processing/processed_data' , code)    #저장할 경로 설정.
  
        pd.DataFrame(df).to_csv(output_path, index=False)       #csv 파일로 저장
        print('Saving train data {}'.format(output_path))
```
- [작성된 preprocessing.py 확인하기](https://github.com/baeksumin/k-project/blob/main/data_preprocessing/preprocessing.py)
<br><br>
>[ 사전 처리 스크립트 참고 사이트 ]
> - https://github.com/aws/amazon-sagemaker-examples/blob/main/sagemaker_processing/scikit_learn_data_processing_and_model_evaluation/scikit_learn_data_processing_and_model_evaluation.ipynb
> - https://aws.amazon.com/ko/blogs/korea/amazon-sagemaker-processing-fully-managed-data-processing-and-model-evaluation/ 

<br><br>

## 4. `sklearn_processor.run` 작성하기
```python
sklearn_processor.run(
    code="preprocessing.py",     # 3에서 작성한 사전 병렬 처리 Python 스크립트
    inputs=[ProcessingInput(source='s3://sagemaker-kproject/data18/',       # 전처리 작업할 데이터 파일 
                             s3_data_distribution_type='ShardedByS3Key',   # 병렬 처리 설정
                            destination="/opt/ml/processing/input")],     
           

    outputs=[
        ProcessingOutput(source='/opt/ml/processing/processed_data',
                         destination = 's3://sagemaker-kproject/processed_data/')  #전처리 작업 후 데이터 저장될 파일
    ]      
)
```