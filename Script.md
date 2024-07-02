### 1-1. Class(클래스)
*   사용자 정의 데이터 유형으로 속성과 함수가 포함되어 있으며, 클래스를 통해 객체를 생성하여 접근하고 사용할 수 있는 집합체입니다.

### 1-2. Variable(변수)
* 데이터를 저장할 수 있는 메모리 공간을 생성하는 것
  ---------------------------------------
  - 예

            bool flag = true;
            char alphabet = 'A';
            int data = 100;
            float pi = 3.14f;
            double health = 125.5;
             
            Console.WriteLine("flag 변수의 값 : " + flag);
            Console.WriteLine("alphabet 변수의 값 : " + alphabet);
            Console.WriteLine("data 변수의 값 : " + data);
            Console.WriteLine("pi 변수의 값 : " + pi);
            Console.WriteLine("health 변수의 값 : " + health);

### 1-2-1. 변수의 자료형
  ---------------------------------------
 데이터를 저장하기 위해 데이터의 형태를 정해주는 것

            자료형 이름  자료형의 크기   값을 저장할 수 있는 범위
               char        1 byte            -128 ~ 127
               bool        1 byte
               byte        1 byte
               short       2 byte            -32,768 ~ 32,767
               int         4 byte            -2,147,483,648 ~ 2,147,483,648
               float       4 byte
               double      8 byte
               decimal     12 byte
------------------------------------------

자료형은 각각의 자료형마다 크기가 정해져 있으며, 자료형의 크기는
바이트 단위로 이루어져 있으며, 자료형의 경우 자료형에 따라 저장할
수 있는 값의 종류와 범위가 결정되어 있다.


### 1-2-2. 변수의 이름 규칙
------------------------------------------

            1. 변수의 경우 중복된 변수의 이름을 허용하지 않는다.
             ex) int x = 10;
             ex) int x = 20;

             2. 변수의 이름은 대소문자를 구분하여 사용할 수 있다.
             ex) int y = 10;
             ex) int Y = 20;

             3. 변수의 이름으로 예약어를 사용할 수 없다.
             ex) int float = 20;

             4. 변수의 이름은 숫자로 시작할 수 없다.
             int directX9 = 0;
             int 5directX = 20;
             변수를 생성하기 위해 메모리 공간의 크기를 지정해주는 자료형을 선언해야 한다.

             5. 변수의 이름으로 공백을 포함할 수 없다.
             ex) int count Down = 10;

             6. 변수의 이름으로 특수 문자는 _만 사용할 수 있다.
             ex) int count_Down = 0;