## Dev.log Database
#### - with mysql, sequelize-cli / [링크 Click Here](https://dbdiagram.io/embed/5f695e567da1ea736e2ec4ca)

### 전체 구조

1. category - post - user 사이의 관계 / user - post 1:N, category - post 1:N
2. comment 추가 / 1:N
3. tag + post_tag 추가 / M:N
4. member_post 추가 / M:N - <N번 user와 관련있는 글>
5. user_scrap_post 추가 / 1:N - <N번 user가 스크랩한 글>

![db diagram](https://user-images.githubusercontent.com/65945933/95242606-5b761700-084a-11eb-9720-19ddacd8e708.gif)

### scenarios

1. 하나의 글이 작성되는 과정 / 포스팅에 실패하는 과정

![post_flow](https://user-images.githubusercontent.com/65945933/95242893-c9224300-084a-11eb-981e-71bb5f066f2d.gif)

2. 태그 생성 단계에 오류가 발생하여 포스팅에 실패하는 과정

![post_error](https://user-images.githubusercontent.com/65945933/95242889-c889ac80-084a-11eb-9967-fc3341843b11.gif)

3. 하나의 글이 작성되고 코멘트가 달리는 과정

![post_and_comment](https://user-images.githubusercontent.com/65945933/95242870-c1fb3500-084a-11eb-94ed-204af90b9818.gif)