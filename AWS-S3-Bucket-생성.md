<br>

## 1. S3 Bucket 생성
  - AWS 검색창에 S3 검색 후 `버킷 만들기` 클릭


    <img width="700" alt="image" src="https://user-images.githubusercontent.com/77683645/154714169-46305648-296d-41cb-b63e-2de6c4d0e6a5.png"><br><br>
    <img width="700" alt="image" src="https://user-images.githubusercontent.com/77683645/154714692-81a2c7a3-5e18-4286-9063-33c1eafd7d3c.png"><br><br>

## 2. S3 Bucket 이름 설정
  - sagemaker에서 잘 연동되도록 버킷이름에 `‘sagemaker’` 단어가 들어가도록 해주며, 
          AWS 리전은 `아시아 태평양(서울)ap-northeast-2` 로 설정해준다.<br><br>
    <img width="500" alt="image" src="https://user-images.githubusercontent.com/77683645/154717844-cb204d0a-797c-4f1c-b8d0-588e053ecdcc.png"><br><br>
      &#8251; 버킷 이름 설정 시 주의사항<br>
           https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html<br><br>

## 3. S3 Bucket 데이터 저장<br>


<img width="550" alt="image" src="https://user-images.githubusercontent.com/77683645/154720266-89d3ba74-beb3-4b9f-a877-7c006ed8da04.png"><br><br>
  생성한 S3 Bucket에 다음과 같이 2개 유형의 파일을 만들어준다.<br><br>
   1. 전처리 할 데이터 폴더 (raw data)
      - 세션유지기간, 인스턴스 유형 등을 고려하여 한번에 작업 할 수 있는 양만큼 나누어 파일로 저장한다.<br><br>

   2. 전처리 작업 후 데이터가 저장되는 폴더
      - sagemaker에서 전처리 작업 후 데이터가 저장되는 폴더로 빈 폴더를 생성해준다. 
    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;