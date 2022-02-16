<br>

## 1. 노트북 인스턴스 생성
  - AWS 검색창에 sagemaker 검색 후 [노트북 인스턴스 생성] 클릭
   

    <img src = "https://user-images.githubusercontent.com/77683645/154075117-b0a07132-bf6c-4377-a95e-374405fab996.png" width = 750><br><br>
    <img src = "https://user-images.githubusercontent.com/77683645/154074645-5c927457-4f66-44fc-99d9-3a22fbe5ea9f.png" width = 750><br><br>

## 2. 노트북 인스턴스 설정
  - **노트북 인스턴스 이름, 유형 설정**<br><br>
      노트북 인스턴스 유형은 ml.t2.medium으로 가장 기본 유형으로 설정해주었다.

      <img src = "https://user-images.githubusercontent.com/77683645/154287194-681f7ee0-aac6-463a-a25b-a579b21921d1.png" height = 400 ><br><br>

  - **권한 및 암호화 설정**<br><br>
      IAM 역할 생성에서 [지정하는 S3 버킷]에 [모든 S3버킷] 으로 설정해주며,
       [이름에 “sagemaker”가 있는 모든 S3버킷] 에 체크가 되어있는지 확인해준다. 



      <img src = "https://user-images.githubusercontent.com/77683645/154292857-2a38331a-a6fb-4496-a622-766fc13853fc.png" width = 500 ><br><br>
      <img src = "https://user-images.githubusercontent.com/77683645/154306174-23846c09-1410-4372-9465-6a93fd3ece48.png" width = 500 ><br><br>
  - **Git 리포지토리 설정**<br><br>
      노트북 인스턴스와 https://github.com/baeksumin/k-project.git 과 연동시켜주도록 설정한다.


      <img src = "https://user-images.githubusercontent.com/77683645/154308429-8ee9bf7a-8b75-46ea-b981-31c4aef4d79e.png" width = 500 ><br><br>
      