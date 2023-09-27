# 1. Idea Brainstorming

<details>
<summary> 아이디어 브레인스토밍 </summary> 
    
- 동시성( 제한된 자원 - 선착순 / 결제(포인트) / 쿠폰 )
- 조회 성능 최적화 ( 검색 성능 최적화 - DB(인덱스) , 쿼리 최적화 )
- 대용량 트래픽 처리 - 높은 부하에도 견디는 강인함 DB - 서버 - 사용자 => 목록이 있는 애플리케이션
    
- 이커머스 ( 이미지 처리, 동영상, 선착순, 상품 검색 목록 결제 포인트 쿠폰 )
- 경매
- 시간 단위 캐싱
- 실시간 순위
- 상품 찜 수(좋아요)
- 카테고리 별 최저가 순위 ( 정렬기능 )
- 카테고리, 검색어별 검색기능
- 배송 여부에 따른 취소 가능
- ~~게시판~~
- ~~동영상 ( 동영상(높은 트래픽) 처리 - 네트워크 사용자가 불편하지 않게 버퍼링 안걸리고)~~
- ~~숙박 예약~~
- ~~음악 스트리밍 - 높은 트래픽~~
- ~~웹툰? / 웹소설?~~
- ~~클라우드 펀딩(동네 주민 전시회 펀딩)~~
- ~~채팅~~
- ~~장바구니~~
    - 기술적인 도전에 초점이 맞춰져서 기각
- ~~사용자 별 조회 이력~~
    - 프론트 측 기술로 판명 기각
- ~~주식, 코인 실시간 그래프/ 데이터 가공 도식화~~
- ~~해당 상품을 구매한 유저만 리뷰 작성 가능~~
- ~~연관 검색 추천~~
- ~~음식 레시피 카테고리 -> (재료들) 가격에 따른 추천~~
- ~~이걸 구매한 유저가 많이 같이 산거~~
- ~~이거 살때 되지 않았니? 구매 사이클 예측 알림 전송 → 후순위 개발~~
- ~~연령대별~~
- ~~중고거래 (유형의 물품 / 재능)~~
- ~~중고거래 (반품된 물품)~~
- ~~공간대여~~
- ~~판매처구독~~
- ~~인력시장 채용~~  
</details> 

* * *  

# 2. Idea extraction

<details>
<summary> 아이디어 추출 </summary>  


   - 이커머스 ( 컴퓨터, 노트북, 컴퓨터 부품 -> 추후 데이터 확보를 위해 상품 종류 변경 )  
   - 상품 목록  
   - 카테고리, 검색어별 검색기능  
   - 경매  
   - 선착순 이벤트  
   - 결제  
</details>  

<details>
<summary> 각 서비스 최소 기능 식별 </summary>  

    
검색   
   - 검색어별 순위
   - 검색어 + 카테고리
   - 대용량 데이터에서의 검색 최적화 목표
        
상품 목록 조회
   - 카테고리별
        
경매
   - 같은 금액 입찰 시도 시 동시성 문제 발생 예상
   - 금액을 표시하는 주기에 대해 고민 중
   - 동시성 제어
        
선착순 이벤트 
   - 선착순 동시성 문제 재어
   - 동시성 및 대규모 트래픽 핸들링
   - 대기열 생성
        
결제
   - 포인트 충전식 진행
</details>  

* * *  
# 3. Userflow

<details>
<summary> 유저플로우 </summary>
![image](https://github.com/challenge-first/.github/assets/134407121/ea426a6b-87f4-4ee6-9aa7-2a17e7b0916c)
</details>  

* * *  

# 4. Requirements definition  

<details>
<summary> 요구사항 정립 </summary>
[MaybeZone 요구사항 정립.pdf](https://github.com/challenge-first/.github/files/12743041/MaybeZone.pdf)
</details>  

* * *  

# 5. Domain Driven Design  

<details>
<summary> 이벤트스토밍 </summary>
![image](https://github.com/challenge-first/.github/assets/134407121/6eda8274-429a-4386-9d76-c68cf1d83844)
</details>  
 
 
<details>
<summary> 컨텍스트 매핑 </summary>
![image](https://github.com/challenge-first/.github/assets/134407121/9cd519d3-63bc-4b85-a39f-1b90d2ad61e4)
</details>  

<details>
<summary> 도메인 분리 </summary>
![image](https://github.com/challenge-first/.github/assets/134407121/2184c7ae-0fee-4034-862b-8c357aa4c9f6)
</details>

<details>
<summary> 도메인 분리 </summary>
![image](https://github.com/challenge-first/.github/assets/134407121/3f813f99-be0e-44f8-bb5a-75d423ea0003)
</details>




