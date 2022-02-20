<br>

## 1. 필요한 패키지 설치
   ```python
   import boto3
   import io
   import pandas as pd
   from sagemaker import get_execution_role
   ```
   <br>



## 2. S3 데이터 불러오기
 - S3에서 `S3 URL` 확인하기<br><br>
     <img width="652" alt="image" src="https://user-images.githubusercontent.com/77683645/154845849-76b52719-ab48-4056-b91e-166554315c9a.png"><br><br>

 - S3 데이터 불러오기<br><br>
     ```python
     region = boto3.session.Session().region_name

     #S3 데이터 확인
     data = "s3://sagemaker-hhkim/data18/KR7000720003.csv".format(region)
     data = pd.read_csv(data)
     data
     ```
     <br>
     <img width="752" alt="image" src="https://user-images.githubusercontent.com/77683645/154846141-1d3ce7c4-c042-43ad-8080-0856b1fdf129.png">     

