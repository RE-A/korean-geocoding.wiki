# 목차

1. [기본 세팅](https://github.com/RE-A/korean-geocoding/wiki/_new#%EA%B8%B0%EB%B3%B8-%EC%84%B8%ED%8C%85)
2. [기본 메소드](https://github.com/RE-A/korean-geocoding/wiki/_new#%EA%B8%B0%EB%B3%B8-%EB%A9%94%EC%86%8C%EB%93%9C)
3. [Naver API 활용 메소드](https://github.com/RE-A/korean-geocoding/wiki/_new#naver-geocoding-api-%EA%B8%B0%EB%B0%98-%EB%A9%94%EC%86%8C%EB%93%9C)


## 기본 세팅


### 라이브러리 설치

아래와 같이 라이브러리를 설치합니다. python 3.5 미만은 지원하지 않으며, Python 3.7 이상을 권장합니다. 
또, pip 20.x 이상을 권장합니다. 만약 라이브러리 설치하다가 오류가 나면 pip를 업데이트해 주세요.

`pip install korean-geocoding`


### 인스턴스 불러오기

```python
from korean_geocoding.geocoding import KoreanGeocoding as Kg
kg = Kg()
```

kg 인스턴스를 이용하여 해당 라이브러리의 기능을 이용할 수 있습니다. 아래의 모든 메소드를 호출 전에 위와 같이 인스턴스를 만들어 주세요.

------------------------------------------------

## 기본 메소드

### **get_coordinates(query: str, delimiter=' ', just_fit=True)**

주어진 행정구역의 위도/경도 좌표를 반환합니다. (<위도>, <경도>)의 Tuple 형태로 반환됩니다.

- query(Required) : 검색할 행정구역명. 각 구역은 기본적으로 띄어쓰기 하나로 구분하며 현재는 시군구/리 까지만 지원합니다. (Ex: 부산광역시 동구 범일동, 부산광역시 기장군 일광면 용천리)
도로명까지의 세부 주소를 넣지 말아주세요.

- delimiter : 각 행정구별 구분자. 기본적으로 공백 하나로 구분합니다. 만약 '부산광역시|동구|범일동' 이라는 쿼리를 넣고 싶다면, delimiter='|'로 값을 넣음으로써 정상적으로 ['부산광역시', '동구', '범일동'] 으로 인식됩니다.

- just_fit : T/F 값을 가집니다. False라면 중간에 알 수 없는 행정구역 이름이 들어온 경우, 여기까지 인식된 곳의 주소만 가지고 좌표를 계산합니다. "부산광역시 동구 알수없는동"이라고 입력한다면, '알수없는동'은 인식할 수 없으므로 "부산광역시 동구"의 좌표를 반환합니다.

#### Example
```python
print(kg.get_coordinates('서울특별시 종로구'))
print(kg.get_coordinates('서울특별시:종로구', delimiter=':'))
print(kg.get_coordinates('서울특별시 종로구 알수없는동', just_fit=False))

```

```
(37.5735207, 126.9788345)
(37.5735207, 126.9788345)
(37.5735207, 126.9788345)
```

### **get_under_districts(query, delimiter=' ', just_fit=True)**

주어진 행정구역의 하위 행정구역의 list를 반환합니다.  

__***주의: 현재 [행정동과 법정동](https://www.yna.co.kr/view/AKR20180521134900061)이 구분되어 있지 않아, 특히 광역시나 특별시의 하위 구에서 이 함수를 사용할 시 행정동과 법정동이 섞여서 출력되고 있습니다. 주의해 주세요. 추후 이 문제는 태깅을 통해 수정할 예정입니다. ㅠ.ㅠ 시군구나 읍면리는 정상적으로 이용 가능합니다.***__

파라미터는 위와 동일합니다.

#### Example
```python
from korean_geocoding.geocoding import KoreanGeocoding as Kg
kg = Kg()

print(kg.get_under_districts('서울특별시'))
print(kg.get_under_districts('부산광역시 기장군'))
print(kg.get_under_districts('세종특별자치시'))
```

```
['종로구', '중구', '용산구', '성동구', '광진구', '동대문구', '중랑구', '성북구', '강북구', '도봉구', '노원구', '은평구', '서대문구', '마포구', '양천구', '강서구', '구로구', '금천구', '영등포구', '동작구', '관악구', '서초구', '강남구', '송파구', '강동구']
['기장읍', '장안읍', '정관읍', '일광면', '철마면']
['조치원읍', '연기면', '연동면', '부강면', '금남면', '장군면', '연서면', '전의면', '전동면', '소정면', '한솔동', '새롬동', '도담동', '아름동', '종촌동', '고운동', '소담동', '보람동', '대평동', '반곡동', '가람동', '나성동', '다정동', '어진동']
```


### **get_distance(query1, query2, delimiter=' ', just_fit=True)**

주어진 두 점 간의 거리를 km 단위로 반환합니다. 지구는 구형이므로, 구형의 표면에서의 두 점간의 거리를 구할 수 있는 haversine 공식을 이용하여 구합니다. query1과 query2는 (위도, 경도) 형태의 Tuple이나, get_coordinates()와 동일한 방식으로 행정구역명을 담은 문자열을 받습니다. 문자열과 튜플의 방식을 혼용해도 됩니다. 튜플에 담긴 좌표는 특정 행정구역의 좌표가 아닌 임의의 좌표여도 됩니다. 이외의 just_fit이나 delimiter는 문자열 형태의 주소를 받을 때에만 사용되며, 사용법은 위와 동일합니다.
결과값은 소수 셋째자리까지 표시됩니다.

#### Example
```python
from korean_geocoding.geocoding import KoreanGeocoding as Kg
kg = Kg()
# (37.5325225, 126.9950384) = 서울특별시 용산구 이태원동
# (37.563275, 126.973425) = 서울특별시 중구 서소문동

kg.get_distance("서울특별시 용산구 이태원동", "서울특별시 중구 서소문동")
kg.get_distance("서울특별시 용산구 이태원동", (37.563275, 126.973425))
kg.get_distance((37.5325225, 126.9950384), (37.563275, 126.973425))
kg.get_distance((34.123142, 36.333213), "서울특별시 용산구 이태원동") # 앞의 튜플은 임의의 좌표입니다..
```

```
3.915
3.915
3.915
215.486
```

---------------

## Naver Geocoding API 기반 메소드

 이 섹션의 메소드들은 Naver Cloud Platform(NCP)에서 제공하는 Geocoding API를 래핑 및 활용하는 메소드들입니다. 다른 기능들은 NCP 계정을 세팅하지 않아도 사용 가능하지만, 이 챕터의 기능을 사용하려면 세팅이 필요합니다. https://www.ncloud.com/?language=ko-KR 에서 계정 로그인 후, Naver Geocoding 서비스를 활성화 합니다.  
자세한 방법은 [공식 문서](https://guide.ncloud-docs.com/docs/naveropenapiv3-application)를 참조해 주세요.  

 참고로 2022.4월 현재 Geocoding API는 완전 무료이지만 **월 300만건 한도 제한**이 있습니다. 이 점 주의해 주세요.

### **set_naver_api(client_id, client_secret)**
 NCP에서 발급받은 클라이언트 키와 비밀키를 세팅하여, NCP에 API를 호출할 수 있도록 합니다. 해당 함수 호출 후, Naver API를 사용하는 함수들을 호출할 수 있습니다.  

_주의: 만약 Github과 같은 공개된 장소에 코드를 올릴 떄, NCP에서 발급받은 client key와 client secret key가 유출되지 않도록 유의해 주세요._

```python
from korean_geocoding.geocoding import KoreanGeocoding as Kg
kg = Kg()
# 위는 기존 세팅과 동일합니다.
kg.set_naver_api(<NAVER_CLIENT_ID>, <NAVER_CLIENT_SECRET>)
```





### get_coordinates_by_api(query: str, delimiter=' ', ignore_empty=False, detailed=False)



이외의 just_fit이나 delimiter는 문자열 형태의 주소를 받을 때에만 사용되며, 사용법은 위와 동일합니다.
결과값은 소수 셋째자리까지 표시됩니다.

#### Example
```python
from korean_geocoding.geocoding import KoreanGeocoding as Kg
kg = Kg()
# (37.5325225, 126.9950384) = 서울특별시 용산구 이태원동
# (37.563275, 126.973425) = 서울특별시 중구 서소문동

kg.get_distance("서울특별시 용산구 이태원동", "서울특별시 중구 서소문동")
kg.get_distance("서울특별시 용산구 이태원동", (37.563275, 126.973425))
kg.get_distance((37.5325225, 126.9950384), (37.563275, 126.973425))
kg.get_distance((34.123142, 36.333213), "서울특별시 용산구 이태원동") # 앞의 튜플은 임의의 좌표입니다..
```

```
3.915
3.915
3.915
215.486
```