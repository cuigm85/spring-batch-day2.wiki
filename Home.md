Welcome to the spring-batch-day2 wiki!

테스트DB 만들기:

```
docker run -d \
        --name postgres-job-repo \
        -p 5432:5432 \
        -e POSTGRES_DB=db \
        -e POSTGRES_USER=user \
        -e POSTGRES_PASSWORD=password \
        postgres


docker run -d \
        --name postgres-db1 \
        -p 15432:5432 \
        -e POSTGRES_DB=db1 \
        -e POSTGRES_USER=user1 \
        -e POSTGRES_PASSWORD=password1 \
        postgres


docker run -d \
        --name postgres-db2 \
        -p 25432:5432 \
        -e POSTGRES_DB=db2 \
        -e POSTGRES_USER=user2 \
        -e POSTGRES_PASSWORD=password2 \
        postgres
```


## ***참고자료***
### ***MyBatis 연동 관련***
[***[Blog] Spring Batch + MyBatis 연결방법***](https://wrallee.tistory.com/19)

[***[YouTube] 스프링부트 - MyBatis 이거 하나로 끝내자 ! ! !***](https://www.youtube.com/watch?v=4YOk7oLGTKI&t=1210s)
