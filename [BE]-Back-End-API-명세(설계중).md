
## 배포 URL

---

## 1. 좌표 기반 숙소 조회
### 1.1) 요청
- `/api/accommodations`로 get 요청
- 쿼리 파라미터 필요
  - minLatitude : 최소 위도(최상단 위도)
  - maxLatitude : 최대 위도(최하단 위도)
  - minLongitude : 최소 경도(좌측 경도)
  - maxLongitude : 최대 경도(우측 경도)
  - checkInDate : 체크인 날짜
  - checkOutDate : 체크아웃 날짜
  - adultCount : 성인 수
  - kidCount : 어린이 수
  - infantCount : 영유아 수

### 1.2) 응답
- accommodationCount : 조건에 부합하는 숙소의 갯수
- accommodations : 조건에 부합하는 숙소들(List)
  - accommodationId : 숙소의 식별자(id)
  - name : 숙소명
  - description : 숙소 설명
  - imageUrl : 숙소 이미지 Url
  - location : 숙소의 위치
    - locationName : 주소명
    - latitude : 위도(y좌표)
    - longitude : 경도(x좌표)
  - facility : 시설 환경
    - roomCount : 방의 갯수
    - bedCount : 침대의 갯수
    - bathRoomCount : 욕실의 갯수
    - hasKitchen : 주방이 있는지 여부(boolean)
    - hasWifi : 무선 인터넷이 되는지 여부(boolean)
    - hasAirConditioner : 에어컨이 있는지 여부(boolean)
    - hasHairDrier : 헤어드라이어가 있는지 여부(boolean)
  - reviewCount : 리뷰 갯수
  - gradeAverage : 평균 평점

## 2. 숙소 가격 통계
### 2.1) 요청
- `/api/accommodation-prices`로 get 요청

### 2.2) 응답

## 3. 예약 생성 폼
- `/api/accommodations/{id}/booking-form`으로 get 요청
- 쿼리파라미터 전달 필요


## 4. 예약 생성
### 4.1) 요청
- `/api/bookings`로 post 요청
- json으로 인자 전달