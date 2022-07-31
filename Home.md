# Python_playground
파이썬에 익숙해지고 학습하기 위한 공간
***
## Class
### 220721
* Class 기초
    * "_\_init__()": 용도 파악 및 사용
        ```
        Class Person:
            def __init__(self, name, age):
                self.name = name
                self.age = age
        ```
    * self: 의미 및 사용
        ```
        Class Person:
            def __init__(aaa, name, age):
                aaa.name = name
                aaa.age = age
        ```
    * Class method 생성
        ```
        Class Person:
            def __init__(self, name, age):
                aaa.name = name
                aaa.age = age
            def myfunc(self):
                ...
        ```
    * 멤버 변수 편집 및 삭제
        ```
        p1 = Person("John", 30)
        p1.age = 40
        del p1.age
        ```
* 예외처리
    * try, except 사용
       ```
       try:
           val = p1.age
       except AttributeError as att:
           print(att)
       ```
       결과
       > 'Person' object has no attribute 'age'