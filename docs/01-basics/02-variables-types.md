# 📚 02. 변수와 데이터 타입

> 프로그래밍의 기본! 데이터를 저장하고 관리하는 방법을 배워봅시다.

## 🎯 학습 목표

이 단원을 완료하면 다음을 할 수 있습니다:

✅ C#의 기본 데이터 타입들을 이해하고 사용할 수 있습니다  
✅ 변수를 선언하고 값을 할당할 수 있습니다  
✅ 타입 변환을 올바르게 수행할 수 있습니다  
✅ 상수와 readonly의 차이점을 이해할 수 있습니다  
✅ var 키워드를 적절히 사용할 수 있습니다  
✅ 다양한 타입을 사용한 실용적인 프로그램을 작성할 수 있습니다  

## 📊 1. 기본 데이터 타입

### 🔢 숫자 타입

#### 정수 타입
```csharp
// 정수 타입 예제
int age = 25;              // 32비트 정수 (-2,147,483,648 ~ 2,147,483,647)
long population = 8000000000L;  // 64비트 정수 (더 큰 범위)
short temperature = -10;    // 16비트 정수 (-32,768 ~ 32,767)
byte score = 100;          // 8비트 정수 (0 ~ 255)

Console.WriteLine($"나이: {age}");
Console.WriteLine($"인구: {population}");
Console.WriteLine($"온도: {temperature}");
Console.WriteLine($"점수: {score}");
```

#### 실수 타입
```csharp
// 실수 타입 예제
double pi = 3.14159265359;      // 64비트 실수 (높은 정밀도)
float height = 175.5f;          // 32비트 실수 (f 접미사 필요)
decimal money = 1234.56m;       // 128비트 십진수 (m 접미사, 금융 계산용)

Console.WriteLine($"파이 값: {pi}");
Console.WriteLine($"키: {height}cm");
Console.WriteLine($"금액: {money}원");
```

### 📝 문자열과 문자 타입

```csharp
// 문자열과 문자 예제
string name = "홍길동";         // 문자열 (여러 문자)
char grade = 'A';              // 문자 (단일 문자, 작은따옴표)
string empty = "";             // 빈 문자열
string nullString = null;      // null 문자열

Console.WriteLine($"이름: {name}");
Console.WriteLine($"학점: {grade}");
Console.WriteLine($"빈 문자열 길이: {empty.Length}");
Console.WriteLine($"null 문자열: {nullString}");
```

### ✅ 불린 타입

```csharp
// 불린 타입 예제
bool isStudent = true;         // 참
bool isMarried = false;        // 거짓
bool canVote = age >= 18;      // 조건식의 결과

Console.WriteLine($"학생인가요? {isStudent}");
Console.WriteLine($"결혼했나요? {isMarried}");
Console.WriteLine($"투표 가능한가요? {canVote}");
```

## 🏷️ 2. 변수 선언과 초기화

### 기본 선언 방법
```csharp
// 변수 선언의 다양한 방법
int number1;               // 선언만 (기본값 0)
int number2 = 10;          // 선언과 동시에 초기화
int number3 = number2;     // 다른 변수의 값으로 초기화

string firstName = "길동";
string lastName = "홍";
string fullName = firstName + lastName;  // 문자열 연결

Console.WriteLine($"숫자들: {number1}, {number2}, {number3}");
Console.WriteLine($"전체 이름: {fullName}");
```

### 여러 변수 동시 선언
```csharp
// 같은 타입의 여러 변수 선언
int x, y, z;
x = 10;
y = 20;
z = x + y;

// 동시에 초기화
int a = 1, b = 2, c = 3;

Console.WriteLine($"x: {x}, y: {y}, z: {z}");
Console.WriteLine($"a: {a}, b: {b}, c: {c}");
```

## 🔄 3. 타입 변환

### 암시적 변환 (자동 변환)
```csharp
// 작은 타입에서 큰 타입으로 자동 변환
int intValue = 100;
long longValue = intValue;      // int → long (자동)
double doubleValue = intValue;  // int → double (자동)

Console.WriteLine($"int: {intValue}");
Console.WriteLine($"long: {longValue}");
Console.WriteLine($"double: {doubleValue}");
```

### 명시적 변환 (강제 변환)
```csharp
// 큰 타입에서 작은 타입으로 강제 변환
double bigNumber = 123.456;
int smallNumber = (int)bigNumber;  // 소수점 버림
float floatNumber = (float)bigNumber;

Console.WriteLine($"원본: {bigNumber}");
Console.WriteLine($"int 변환: {smallNumber}");
Console.WriteLine($"float 변환: {floatNumber}");
```

### 문자열 변환
```csharp
// 숫자 ↔ 문자열 변환
int age = 25;
string ageString = age.ToString();        // 숫자 → 문자열
string numberText = "123";
int number = int.Parse(numberText);       // 문자열 → 숫자
int number2 = Convert.ToInt32(ageString); // Convert 클래스 사용

Console.WriteLine($"문자열로: '{ageString}'");
Console.WriteLine($"숫자로: {number}");
Console.WriteLine($"Convert로: {number2}");

// 안전한 변환 (실패 시 false 반환)
string invalidText = "abc";
bool success = int.TryParse(invalidText, out int result);
Console.WriteLine($"변환 성공: {success}, 결과: {result}");
```

## 🔒 4. 상수와 읽기 전용 변수

### const (컴파일 시간 상수)
```csharp
// const: 컴파일 시간에 값이 결정되는 상수
const double PI = 3.14159;
const string COMPANY_NAME = "ABC회사";
const int MAX_STUDENTS = 30;

// const는 변경할 수 없음 (컴파일 에러)
// PI = 3.14;  // 에러!

Console.WriteLine($"원주율: {PI}");
Console.WriteLine($"회사명: {COMPANY_NAME}");
Console.WriteLine($"최대 학생 수: {MAX_STUDENTS}");
```

### readonly (런타임 상수)
```csharp
// readonly: 생성자에서만 값을 할당할 수 있는 상수
class Student
{
    readonly string studentId;
    readonly DateTime enrollmentDate;
    
    public Student(string id)
    {
        studentId = id;
        enrollmentDate = DateTime.Now;  // 런타임에 결정
    }
    
    public void ShowInfo()
    {
        Console.WriteLine($"학번: {studentId}");
        Console.WriteLine($"등록일: {enrollmentDate}");
    }
}
```

## 🔍 5. var 키워드

### 타입 추론
```csharp
// var: 컴파일러가 타입을 자동으로 추론
var message = "안녕하세요";     // string으로 추론
var count = 10;               // int로 추론
var price = 29.99;            // double로 추론
var isAvailable = true;       // bool로 추론

Console.WriteLine($"message의 타입: {message.GetType()}");
Console.WriteLine($"count의 타입: {count.GetType()}");
Console.WriteLine($"price의 타입: {price.GetType()}");
Console.WriteLine($"isAvailable의 타입: {isAvailable.GetType()}");

// var 사용 시 주의사항
// var unknown;  // 에러! 초기값 없이 사용 불가
// unknown = 10;
```

### var 사용 가이드라인
```csharp
// 좋은 var 사용 예
var numbers = new List<int>();      // 타입이 명확함
var customer = GetCustomer();       // 메서드 반환 타입이 명확함

// 피해야 할 var 사용 예
var data = GetData();               // 반환 타입이 불명확
var result = Calculate(1, 2);       // 결과 타입을 알기 어려움

// 명시적 타입이 더 나은 경우
List<string> names = new List<string>();  // 타입을 명확히 표현
```

## 🎮 6. 실습 과제

### 과제 1: 개인 정보 프로그램
다양한 타입을 사용해 개인 정보를 저장하고 출력하는 프로그램을 만드세요.

```csharp
// 개인 정보 변수들 선언
string name = "김철수";
int age = 28;
double height = 175.5;
double weight = 70.2;
bool isMarried = false;
char bloodType = 'A';

// 계산된 정보
double bmi = weight / ((height / 100) * (height / 100));
int birthYear = DateTime.Now.Year - age;

// 정보 출력
Console.WriteLine("=== 개인 정보 ===");
Console.WriteLine($"이름: {name}");
Console.WriteLine($"나이: {age}세");
Console.WriteLine($"키: {height}cm");
Console.WriteLine($"몸무게: {weight}kg");
Console.WriteLine($"결혼 여부: {(isMarried ? "기혼" : "미혼")}");
Console.WriteLine($"혈액형: {bloodType}형");
Console.WriteLine($"BMI: {bmi:F2}");
Console.WriteLine($"출생연도: {birthYear}년");
```

### 과제 2: 타입 변환 연습
문자열을 숫자로 변환하고 계산하는 프로그램을 만드세요.

```csharp
// 문자열로 된 숫자들
string number1Str = "15";
string number2Str = "7";
string priceStr = "12.50";

// 문자열을 숫자로 변환
int number1 = int.Parse(number1Str);
int number2 = int.Parse(number2Str);
double price = double.Parse(priceStr);

// 계산 수행
int sum = number1 + number2;
int difference = number1 - number2;
int product = number1 * number2;
double quotient = (double)number1 / number2;

// 결과 출력
Console.WriteLine("=== 계산 결과 ===");
Console.WriteLine($"{number1} + {number2} = {sum}");
Console.WriteLine($"{number1} - {number2} = {difference}");
Console.WriteLine($"{number1} × {number2} = {product}");
Console.WriteLine($"{number1} ÷ {number2} = {quotient:F2}");
Console.WriteLine($"상품 가격: {price:C}");  // 통화 형식으로 출력
```

### 과제 3: 상수 활용 프로그램
수학 상수를 사용한 원의 넓이와 둘레 계산 프로그램을 만드세요.

```csharp
// 상수 정의
const double PI = 3.14159265359;
const string UNIT = "cm";

// 반지름 입력 (실제로는 사용자 입력을 받을 수 있음)
double radius = 5.0;

// 계산
double area = PI * radius * radius;
double circumference = 2 * PI * radius;
double diameter = radius * 2;

// 결과 출력
Console.WriteLine("=== 원의 계산 ===");
Console.WriteLine($"반지름: {radius}{UNIT}");
Console.WriteLine($"지름: {diameter}{UNIT}");
Console.WriteLine($"둘레: {circumference:F2}{UNIT}");
Console.WriteLine($"넓이: {area:F2}{UNIT}²");
Console.WriteLine($"사용된 파이 값: {PI}");
```

## 💡 7. 실용적인 팁

### 문자열 포맷팅
```csharp
double value = 123.456789;

// 다양한 포맷팅 방법
Console.WriteLine($"기본: {value}");
Console.WriteLine($"소수점 2자리: {value:F2}");
Console.WriteLine($"소수점 0자리: {value:F0}");
Console.WriteLine($"퍼센트: {0.85:P}");
Console.WriteLine($"통화: {value:C}");
Console.WriteLine($"천 단위 구분: {value:N}");
```

### 타입 확인
```csharp
var someValue = 42;
Console.WriteLine($"타입: {someValue.GetType()}");
Console.WriteLine($"타입 이름: {someValue.GetType().Name}");

// 타입 검사
if (someValue is int)
{
    Console.WriteLine("정수입니다!");
}
```

## ✅ 체크리스트

이 단원을 완료하면 다음 항목들을 체크하세요:

- [ ] 기본 데이터 타입 (int, double, string, bool) 이해하고 사용
- [ ] 변수 선언과 초기화 방법 숙지
- [ ] 타입 변환 (명시적, 암시적) 올바른 사용
- [ ] 상수(const)와 readonly 키워드 차이점 이해
- [ ] var 키워드 적절한 사용법 이해
- [ ] 실습 과제 완료: 다양한 타입을 사용한 프로그램 작성

## 🔗 참고 자료

- [C# 타입 시스템](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/types/)
- [타입 변환](https://docs.microsoft.com/ko-kr/dotnet/csharp/programming-guide/types/casting-and-type-conversions)
- [문자열 포맷팅](https://docs.microsoft.com/ko-kr/dotnet/standard/base-types/formatting-types)

## 🎯 다음 단계

변수와 타입을 마스터했습니다! 이제 **[제어구조와 메서드](03-control-structures.md)**를 학습해봅시다.

---

**💡 팁**: 타입 변환 시 데이터 손실이 발생할 수 있으니 항상 주의하세요. TryParse 메서드를 사용하면 안전하게 변환할 수 있습니다!