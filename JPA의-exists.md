시나리오 리팩토링 하다가 JPA의 exists 관련하여 좀 공부하게 된것이 있어서 공유드립니다.  
바쁘신분은 맨밑에 결론만 봐주세요.

DB에서 어떠한 로우의 존재여부를 확인하기 위한 쿼리는 count보단 exists가 더 낫다는건 알고 계실꺼에요.  
이유는 exists경우 조건에 일치하는 로우를 찾는순간 바로 return하게 되고, count의 경우 테이블 전체로우를 다 뒤져보기 때문이죠(숫자를 세야하니까)

시나리오 CRUD중에는 인자로 받은 botId에 대항하는 bot이 테이블에 존재하는지 체크하는 로직이 있습니다.
<img width="529" alt="스크린샷 2020-12-15 오전 8 48 56" src="https://media.github.kakaocorp.com/user/5004/files/61771c80-3eb9-11eb-8140-72aca7fc157b">

리팩토링을 하던 도중 저로직을 굳이 select를 하지 않고 exists로 바꾸면 어떨까 하는 생각이 들었습니다.  
그래서 jpa에서 기본으로 제공해주는 existsById 메서드를 사용했습니다.

<img width="564" alt="스크린샷 2020-12-15 오전 8 49 10" src="https://media.github.kakaocorp.com/user/5004/files/a69b4e80-3eb9-11eb-8dde-456746b035a9">

그리고서 실행을 시켜보니...기대했던 exists 쿼리가 안날라가고...count쿼리가 날라가더라구요
<img width="436" alt="스크린샷 2020-12-15 오전 8 50 01" src="https://media.github.kakaocorp.com/user/5004/files/ccc0ee80-3eb9-11eb-9683-dfc1f81f056d">

그래서 인터넷 찾아보니 jpql에서는 select exists를 사용할수 없어서 대신에 findFirst를 이용하면 limit이 사용되어 동일한 효과를 얻을수 있다는 글을 보게 되었습니다.  
그래서 findFirst로 변경을 해봤어요  
<img width="504" alt="스크린샷 2020-12-15 오전 8 51 06" src="https://media.github.kakaocorp.com/user/5004/files/5670bc00-3eba-11eb-8121-349375ae21eb">

그랬더니 기대한대로 limit을 통한 쿼리를 실행시키더군요~!

<img width="585" alt="스크린샷 2020-12-15 오전 9 47 50" src="https://media.github.kakaocorp.com/user/5004/files/9cc61b00-3eba-11eb-88fb-ee923acc7508">


여기서 끝내면 좋겠지만...저는 궁금해졌습니다. 하이버네이트가 그렇게 멍청한 녀석이 아닐텐데...왜 exists 에 count 쿼리를 사용했을까..
그래서...오랜만에 실행계획을 살펴보기에 이릅니다

### 1. 제공되는 exist 메서드를 사용한 count쿼리
<img width="733" alt="스크린샷 2020-12-15 오전 8 50 32" src="https://media.github.kakaocorp.com/user/5004/files/0cd4a100-3ebb-11eb-94c8-eb76922852b6">

### 2. findFirst를 이용한 limit 쿼리
<img width="688" alt="스크린샷 2020-12-15 오전 8 52 55" src="https://media.github.kakaocorp.com/user/5004/files/3261aa80-3ebb-11eb-926e-d9be52bacc59">

### 3. 기존 findOneById를 이용한 select 쿼리
<img width="693" alt="스크린샷 2020-12-15 오전 8 47 46" src="https://media.github.kakaocorp.com/user/5004/files/997f5f00-3ebb-11eb-80a7-0746e3d8c944">

실행계획을 살펴보니 세가지 모두 pk를 이용한 scan을 사용한다는걸 알수 있었습니다.(성능차이가 없다는 이야기)
하이버네이트에서 where절의 조건이 id값이기에 count쿼리를 사용해도 성능상의 차이가 없다고 추측하여 count쿼리를 사용했다고 생각했습니다.
(실제로 id값이 아닌 다른 컬럼값으로 exists 쿼리를 실행했을경우엔 limit을 이용하더라구요)

<img width="493" alt="스크린샷 2020-12-15 오전 9 11 56" src="https://media.github.kakaocorp.com/user/5004/files/35a96600-3ebc-11eb-87a5-945eb5300c45">
<img width="446" alt="스크린샷 2020-12-15 오전 9 11 48" src="https://media.github.kakaocorp.com/user/5004/files/4063fb00-3ebc-11eb-8d38-2613194f6584">

물론...키값이 아닌 다른 컬럼이 where절에 있는 경우는 count쿼리나 limit 쿼리나 테이블 풀스캔을 하는것은 차이가 없습니다
<img width="714" alt="스크린샷 2020-12-15 오전 10 04 07" src="https://media.github.kakaocorp.com/user/5004/files/edd70e80-3ebc-11eb-909e-945662fb39b7">
<img width="691" alt="스크린샷 2020-12-15 오전 10 01 50" src="https://media.github.kakaocorp.com/user/5004/files/bc5e4300-3ebc-11eb-8ac3-9c8a94717dcb">

그러나 서두에서 말씀드렸다시피 테이블의 데이터를 모두다 보고 count값을 반환하는것과, 조건에 일치하는 로우를 찾았을때 더이상 검색하지 않는것은 성능상의 분명한 차이가 있습니다.

## 결론
### 1. 데이터의 존재여부를 확인할때는 count가 아닌 exists 쿼리가 성능이 더 좋다
### 2. 조건이 간단한 존재여부 확인을 위해서는 jpa에서 제공해주는 쿼리메소드의 exists를 사용하면 상황에 따라 알아서 적절한 쿼리를 생성해준다
### 3. 조건의 복잡한경우엔 jpa에서 exists 쿼리는 사용이 불가능하므로, findFirst 를 사용하자

레퍼런스  
https://jojoldu.tistory.com/516  
https://denodo1.tistory.com/306