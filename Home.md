# Python_playground
파이썬에 익숙해지고 학습하기 위한 공간
***
## Class
### 220731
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
### 220803
* Inheritance (상속)
    * 상속 받기
       ```
       Class Person:
          def __init__(self, ...):
             ...
          def method(self, ...):
             ...

       Class Student(Person):
          pass
       ```
       Student 클래스는 Person 클래스의 인자 받는 방식과 init 정책 및 method를 사용할 수 있다.
    * Super
       - Super를 사용하면 부모 클래스의 초기화 법과 함수를 이어받고, 추가로 인자를 추가하여 init할 수 있다.
       ```
       Class Student(Person):
          def __init__(self, ..., aaa):
             super().__init__(self, ...)
             self.aaa = aaa
       ```
    * 새로운 method 추가
       - 상속을 받아도 자식 클래스 내에서만 사용할 수 있는 method를 생성 할 수 있다.
       ```
       Class Student(Person):
          def __init__(self, ..., aaa):
             super().__init__(self, ...)
             self.aaa = aaa
          def newprint(self):
             # Can use self.aaa and parent variables ..."
       ```
       super()의 init 인자는 부모의 인자 그대로 입력해서 써야한다.