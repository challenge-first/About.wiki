# 1. 선착순 이벤트 성능 개선  
  
<br/>  
  
  
  
</br>     

 
![image](https://github.com/challenge-first/About/assets/134407121/85e99dc6-596e-4f40-95b2-f81e574afc34) <br/>  
  
  
  
</br>   ![image](https://github.com/challenge-first/About/assets/134407121/3a43c2f0-2692-490e-a15b-2fe0e61cb2f7)



  
  
<br/>  
  
  
  
</br>  

- 선착순 이벤트 시나리오대로 짧은 시간안에 많은 요청이 들어왔을 때 서버가 제대로 동작할 수 있는 최대 요청의 개수를 nGrinder를 사용해서 테스트하였습니다.단일 대기열 서버 구성시 동시 27,000개의 요청에서 TPS : 1684.6, MTT 4,863ms, 에러 없이 통과하였습니다. 저희가 목표로하는 20만건의 요청을 견디기 위해 Scale-out을 진행하는 도중, GateWayServer에서 병목현상이 일어나게 되어 Scale-out을 적용해도 성능 향상이 되지않는 문제가 발생하였고 GateWayServer를 Scale-up 하여 해결했습니다. 결과적으로, 대기열 서버 3대로 구성하였을 시 동시 255,000개의 요청에서 TPS : 1991.2 MTT :7136ms, 에러없이 통과하여 목표를 달성하였습니다.
  
  
- [선착순 이벤트 Scheduler 서버 Repository](https://github.com/challenge-first/event-scheduler-server)   
  

- [선착순 이벤트 대기열 Repository](https://github.com/challenge-first/event-waiting-server)  
  

- [선착순 이벤트 쿠폰 서버 Repository](https://github.com/challenge-first/event-coupon-server)   
  
* * *  


# 2. 조회 성능 개선 
<br/>  
  
  
  
</br>   

  
![image](https://github.com/challenge-first/About/assets/134407121/bfe4a5da-ba8b-4f03-9058-e8f641d664f9)     
  
  
<br/>  
  
  
  
</br>  
 
  
- 기존의 조회 방법에서 각각 평균 50초 이상의 속도로 조회가 되었습니다. 상품을 정렬하는 id와 조회에 사용되는 상품명에 인덱스를 적용해 조회 성능을 개선하려 했습니다. 상품의 아이디와 상품 이름을 역순으로 색인을 적용했을때 전체 조회는 평균 52초로 개선되지 않았고 검색어를 통한 조회에서는 평균 34.37초,카테고리와 함께 조회를 했을때는 37.21초로 약간의 성능 개선이 이루어졌지만 원하는 수치에는 도달하지 못했습니다. 조회해야하는 대상이 전체 데이터의 25%가 넘어가면 인덱스가 적용이 되지 않는 것이 원인이었습니다.

 - 이를 no offset 방식을 사용해 전체 검색에서는 평균 0.12초의 성능 개선이 있었고, 검색어와 카테고리 검색에서는 각각 평균 23.77초, 27.07초로 약간의 조회 성능 개선이 있었지만 아직 실제로 서비스에 도입하기에는 부족한 성능이었습니다.

 - 이후 모든 조건절을 같이 색인할 수 있는 커버링 인덱스를 적용해 최종적으로 평균 0.09초, 평균 0.91초, 평균 0.10초로 각각 99% 이상의 성능 개선을 이뤄내고 목표한 조회 시간인 100ms 이내의 조회 속도를 달성할 수 있었습니다.  
  
- [상품 Repository](https://github.com/challenge-first/product-server) 