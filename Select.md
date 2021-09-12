# BTWEEB AND, MONTH(), LIKE

(1) 나이가 20대이고,

(2) 코드잇 피자 가게 사이트에 가입한 달이 7월인 회원들만

```

SELECT * FROM course_rating.memberpizza
WHERE age BETWEEN 20 AND 29
AND MONTH(sign_up_day) LIKE '7'
;

```
<console>

![](https://user-images.githubusercontent.com/89511903/132972985-d8a4e7e2-354c-425e-9168-46d894fe5d77.PNG)


# ORDER BY, LIMIT
review 테이블에서, 좋은 리뷰보다는 안 좋은 리뷰를 위주로 분석해서 현재 서비스에서 개선해야할 부분들을 찾아보고 싶은데요. 

row들을

(1) star(별점) 컬럼을 기준으로 일단 오름차순 정렬하고,

(2) 같은 별점인 경우에는 registration_date(등록일자) 컬럼을 기준으로 내림차순 정렬하려고 합니다.

즉, 안 좋은 리뷰부터, 최근 순으로 볼 겁니다.

그리고 정렬된 결과 중에서도

(3) 5번째 row까지만 일단 추려서 보고 싶습니다.

```
SELECT * FROM copang_main.reviewpizza
ORDER BY star ASC, registration_date DESC
LIMIT 5
;
```

<console>

![](https://user-images.githubusercontent.com/89511903/132973308-8f93f639-cff8-493d-99fa-7f0750222c91.PNG)