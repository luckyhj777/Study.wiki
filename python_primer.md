## Python Overview
* 데이터 구조와 알고리즘을 구축하려면 상세한 지침을 컴퓨터에 전달해야 한다.
* 이를 위해 파이쎤과 같은 고 수준 언어를 사용
* 파이썬 프로그래밍 언어는 1990년대 초 Guido van Rossum에 의해 개발됨.
* python2 2000년, python3 2008년 릴리즈됨.
* python2와 python3 사이에 호환되지 않는 부분이 있다.
* 이 책은 python3에 기반함.
* 이 챕터에서 파이썬 프로그래밍 언어에 대해 소개하고, 다음 챕터에서는 객체지향 원리에 초점을 맞춘다.
* 이 책의 독자들은 사전 프로그래밍 경험이 있는 것을 가정한다.

### The Python Interpreter
* 파이썬은 인터프리터 언어이다. 파이썬 인터프리터로 알려진 소프트웨어의 부분을 통해 명령어들이 수행된다.
* 인터프리터는 명령어를 받아, 평가를 수행하고 결과를 리포트한다.
* 인터프리터는 (특히 디버깅 시) 인터랙티브하게 이용될 수 있고, 프로그래머들은 일반적으로 일련의 명령어들을 사전에 정의하고 소스코드나 스크립트와 같은 플레인 텍스트에 저장한다.
* .py prefix
* 파일로 저장된 사전 정의된 스크립트의 명령어들은 argument로 파일명과 함께 인터프리터를 호출하여 실행된다. (ex. python demo.py, 인터랙티브 모드일 때, python -i demo.py)
  
### Preview of a Python Program
* 파이썬의 문법은 화이트 스페이스에 강하게 의존한다.
* 개별 문장들은 new line
* 역슬래쉬 또는 {
* Code Fragment 1.1

## Objects in Python
### Identifiers, Objects, and the Assignment Statement
* 파이썬은 객체지향 언어이고, class가 모든 데이터 타입의 기초 형식이다.
* 파이썬의 객체 모델의 핵심적 측면을 설명하고, 파이썬의 빌트인 클래스들을 소개한다.(int class, float class, str class)
* 가장 중요한 파이썬 명령어는 "assignment statement"이다. (ex> temperature = 98.6)
* temperature : 식별자, equal sign의 오른쪽에 표현된 object(이 경우, 값 98.6을 갖는 부동소수점 객체와 결합)
* temperature 식별자는 값 98.6을 갖는 실수 클래스의 인스턴스를 참조
* 식별자(Identifier)
    * case-sensitive
    * 문자, 숫자, 밑줄 조합
    * 첫번째 제약은 숫자로 시작할 수 없다는 것, 그리고 33가지 예약어 사용 불가
    * 자바, C++의 식별자와 유사
    * 각 식별자들은 명시적으로 그것이 참고하는 객체의 메모리 주소와 결합된다.
    * None 객체는 C++이나 자바의 null과 유사.
    * 자바, C++과는 달리 파이썬은 a dynamically typed language이다. 즉 특정 데이터 유형으로 식별자를 사전 정의하지 않는다. 즉 어떤 유형의 객체와도 결합가능하며 나중에 동일한 또는 다른 유형의 객체로 재할당이 가능하다.
    * 식별자는 명시적인 타입정의가 없지만, 참조하는 객체는 정의된 타입이 있다.
    * 프로그래머는 존재하는 객체에 두번째 식별자를 할당하여 "alias"를 설정할 수 있다.(ex> original = temperature)

### Creating and Using Objects
* Instantiation
    * class의 새로운 인스턴스 만드는 것
    * 일반적으로 오브젝트의 인스턴스화는 클래스의 생성자 호출 (ex> w = Widget())
    * 많은 빌트인 클래스들은 새로운 인스턴스를 설계하는데 literal form을 지원한다.
* Calling Methods
    * 파이썬의 클래스들은 하나 이상의 method들을 정의할 수 있다.(member function) 이는 dot(".") 연산자를 이용하여 호출된다. ex> 파이썬의 리스트 클래스는 sort라는 method를 가지고 있고, data.sort()와 같은 문법으로 호출된다.
    * 또한 (".")연산자를 이용하여 다른 연산의 즉각적인 결과의 method를 호출할 수 있다. ex> response가 string 인스턴스일 때, response.lower().startswith('y') 
    * accessors : 오브젝트의 상태 정보를 반환. 오브젝트의 상태를 변경하지 않음. mutators(update methods) : 오브젝트의 상태를 바꿈. ex> list class의 sort method

### Python’s Built-In Classes
* immutable : bool, int, float, tuple, str, frozenset
* mutable : list, set, dict
* 각 class 설명
    * bool
    * int
    * float
    * sequence types : list, tuple, str
    * set and frozenset
    * dict 

## Expressions, Operators, Precedense
* Logical Operators
* Equality Operators
* Comparison Operators
* Arithmetic Operators
* Bitwise Operators
* Sequence Operators
* Operators for sets and Dicionaries
* Extended Assignment Operators
### Compound Expressions and Operator Precedence

## Control Flow
### Conditionals
### Loops

## Functions
### Information Passing
### Python's Built-in Functions

## Simple Input and Output
### Console Input and Output
### Files

## Exception Handling
* Exception은 프로그램 실행동안, 발생한 기대하지 않은 이벤트이다.
* 파이썬에서 Exceptions(Errors)는 코드에 의해 raised(또는 thrown)되는 오브젝트들이다.
### Raising and Exception

### Catching an Exception

## Iterators and Generators

## Additional Python Conveniences
### Conditional Expressions
### Comprehension Syntax
### Packing and Unpacking of Sequences

## Scopes and Namespaces

## Modules and the Import Statement 
### Exisiting Modules