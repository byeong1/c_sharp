# 📚 03. 제어구조와 메서드

> 프로그램의 흐름을 제어하고 코드를 재사용 가능한 블록으로 만드는 방법을 배워봅시다.

## 🎯 학습 목표

이 단원을 완료하면 다음을 할 수 있습니다:

✅ 조건문(if, switch)을 사용해 프로그램 흐름을 제어할 수 있습니다  
✅ 반복문(for, while, foreach)을 활용해 반복 작업을 수행할 수 있습니다  
✅ 메서드를 정의하고 호출할 수 있습니다  
✅ 매개변수와 반환값을 올바르게 사용할 수 있습니다  
✅ 메서드 오버로딩을 구현할 수 있습니다  
✅ 재귀 함수의 기본 개념을 이해할 수 있습니다  
✅ 완전한 계산기 프로그램을 작성할 수 있습니다  

## 🔀 1. 조건문 (Conditional Statements)

### if-else 문
```csharp
// 기본 if-else 구조
int score = 85;

if (score >= 90)
{
    Console.WriteLine("A학점입니다!");
}
else if (score >= 80)
{
    Console.WriteLine("B학점입니다!");
}
else if (score >= 70)
{
    Console.WriteLine("C학점입니다!");
}
else if (score >= 60)
{
    Console.WriteLine("D학점입니다!");
}
else
{
    Console.WriteLine("F학점입니다!");
}

// 삼항 연산자 (조건 ? 참일때값 : 거짓일때값)
string result = score >= 60 ? "합격" : "불합격";
Console.WriteLine($"결과: {result}");
```

### switch 문
```csharp
// switch 문 기본 사용법
int dayNumber = 3;
string dayName;

switch (dayNumber)
{
    case 1:
        dayName = "월요일";
        break;
    case 2:
        dayName = "화요일";
        break;
    case 3:
        dayName = "수요일";
        break;
    case 4:
        dayName = "목요일";
        break;
    case 5:
        dayName = "금요일";
        break;
    case 6:
    case 7:  // 여러 case를 묶어서 처리
        dayName = "주말";
        break;
    default:
        dayName = "잘못된 입력";
        break;
}

Console.WriteLine($"{dayNumber}번은 {dayName}입니다.");

// switch 표현식 (C# 8.0+)
string dayNameExpression = dayNumber switch
{
    1 => "월요일",
    2 => "화요일", 
    3 => "수요일",
    4 => "목요일",
    5 => "금요일",
    6 or 7 => "주말",
    _ => "잘못된 입력"
};

Console.WriteLine($"표현식 결과: {dayNameExpression}");
```

### 논리 연산자와 조건
```csharp
int age = 20;
bool hasLicense = true;
bool hasInsurance = false;

// AND (&&) 연산자
if (age >= 18 && hasLicense)
{
    Console.WriteLine("운전할 수 있습니다.");
}

// OR (||) 연산자  
if (hasLicense || age >= 21)
{
    Console.WriteLine("일부 조건을 만족합니다.");
}

// NOT (!) 연산자
if (!hasInsurance)
{
    Console.WriteLine("보험이 필요합니다.");
}

// 복합 조건
if (age >= 18 && hasLicense && hasInsurance)
{
    Console.WriteLine("모든 조건을 만족합니다!");
}
else
{
    Console.WriteLine("일부 조건이 부족합니다.");
}
```

## 🔄 2. 반복문 (Loop Statements)

### for 문
```csharp
// 기본 for 문
Console.WriteLine("1부터 10까지:");
for (int i = 1; i <= 10; i++)
{
    Console.Write($"{i} ");
}
Console.WriteLine();

// 역순 for 문
Console.WriteLine("10부터 1까지:");
for (int i = 10; i >= 1; i--)
{
    Console.Write($"{i} ");
}
Console.WriteLine();

// 2씩 증가
Console.WriteLine("짝수만:");
for (int i = 2; i <= 20; i += 2)
{
    Console.Write($"{i} ");
}
Console.WriteLine();

// 중첩 for 문 (구구단)
Console.WriteLine("구구단 2단:");
for (int dan = 2; dan <= 2; dan++)
{
    for (int num = 1; num <= 9; num++)
    {
        Console.WriteLine($"{dan} × {num} = {dan * num}");
    }
}
```

### while 문
```csharp
// 기본 while 문
int count = 1;
Console.WriteLine("while 문으로 1부터 5까지:");
while (count <= 5)
{
    Console.Write($"{count} ");
    count++;
}
Console.WriteLine();

// 사용자 입력을 받는 while 문 예제
Console.WriteLine("숫자를 입력하세요 (0을 입력하면 종료):");
int userInput = 1;  // 초기값 설정 (실제로는 사용자 입력)
while (userInput != 0)
{
    Console.WriteLine($"입력한 숫자: {userInput}");
    // 실제로는 Console.ReadLine()을 사용하여 입력받음
    userInput = 0;  // 예제에서는 한 번만 실행하도록 설정
}
```

### do-while 문
```csharp
// do-while: 최소 한 번은 실행됨
int number = 1;
Console.WriteLine("do-while 문:");
do
{
    Console.Write($"{number} ");
    number++;
} while (number <= 3);
Console.WriteLine();

// 메뉴 시스템 예제
int choice;
do
{
    Console.WriteLine("\n=== 메뉴 ===");
    Console.WriteLine("1. 더하기");
    Console.WriteLine("2. 빼기");
    Console.WriteLine("0. 종료");
    Console.Write("선택: ");
    
    // 실제로는 사용자 입력을 받음
    choice = 0;  // 예제에서는 바로 종료
    
    switch (choice)
    {
        case 1:
            Console.WriteLine("더하기 선택됨");
            break;
        case 2:
            Console.WriteLine("빼기 선택됨");
            break;
        case 0:
            Console.WriteLine("프로그램을 종료합니다.");
            break;
        default:
            Console.WriteLine("잘못된 선택입니다.");
            break;
    }
} while (choice != 0);
```

### foreach 문
```csharp
// 배열과 foreach
int[] numbers = { 10, 20, 30, 40, 50 };
Console.WriteLine("배열의 모든 요소:");
foreach (int num in numbers)
{
    Console.Write($"{num} ");
}
Console.WriteLine();

// 문자열과 foreach
string text = "Hello";
Console.WriteLine("문자열의 각 문자:");
foreach (char c in text)
{
    Console.Write($"{c} ");
}
Console.WriteLine();

// List와 foreach (나중에 자세히 학습)
var fruits = new List<string> { "사과", "바나나", "오렌지" };
Console.WriteLine("과일 목록:");
foreach (string fruit in fruits)
{
    Console.WriteLine($"- {fruit}");
}
```

### break와 continue
```csharp
// break: 반복문 즉시 종료
Console.WriteLine("break 예제 (5에서 멈춤):");
for (int i = 1; i <= 10; i++)
{
    if (i == 5)
        break;
    Console.Write($"{i} ");
}
Console.WriteLine();

// continue: 현재 반복 건너뛰기
Console.WriteLine("continue 예제 (5 건너뛰기):");
for (int i = 1; i <= 10; i++)
{
    if (i == 5)
        continue;
    Console.Write($"{i} ");
}
Console.WriteLine();
```

## 🔧 3. 메서드 (Methods)

### 기본 메서드 정의와 호출
```csharp
// 메서드 정의
static void SayHello()
{
    Console.WriteLine("안녕하세요!");
}

static void SayHelloTo(string name)
{
    Console.WriteLine($"안녕하세요, {name}님!");
}

static int Add(int a, int b)
{
    return a + b;
}

static double Calculate(double num1, double num2, char operation)
{
    switch (operation)
    {
        case '+':
            return num1 + num2;
        case '-':
            return num1 - num2;
        case '*':
            return num1 * num2;
        case '/':
            return num2 != 0 ? num1 / num2 : 0;
        default:
            return 0;
    }
}

// Main 메서드에서 호출
static void Main(string[] args)
{
    // 매개변수가 없는 메서드 호출
    SayHello();
    
    // 매개변수가 있는 메서드 호출
    SayHelloTo("홍길동");
    
    // 반환값이 있는 메서드 호출
    int result = Add(10, 20);
    Console.WriteLine($"10 + 20 = {result}");
    
    // 복잡한 메서드 호출
    double calcResult = Calculate(15.5, 3.2, '+');
    Console.WriteLine($"15.5 + 3.2 = {calcResult}");
}
```

### 매개변수의 다양한 형태
```csharp
// 기본값이 있는 매개변수
static void Greet(string name, string greeting = "안녕하세요")
{
    Console.WriteLine($"{greeting}, {name}님!");
}

// out 매개변수 (여러 값 반환)
static void DivideWithRemainder(int dividend, int divisor, out int quotient, out int remainder)
{
    quotient = dividend / divisor;
    remainder = dividend % divisor;
}

// ref 매개변수 (참조로 전달)
static void SwapNumbers(ref int a, ref int b)
{
    int temp = a;
    a = b;
    b = temp;
}

// params 매개변수 (가변 인수)
static int Sum(params int[] numbers)
{
    int total = 0;
    foreach (int num in numbers)
    {
        total += num;
    }
    return total;
}

// 사용 예제
static void ParameterExamples()
{
    // 기본값 사용
    Greet("김철수");                    // "안녕하세요, 김철수님!"
    Greet("이영희", "반갑습니다");       // "반갑습니다, 이영희님!"
    
    // out 매개변수
    DivideWithRemainder(17, 5, out int q, out int r);
    Console.WriteLine($"17 ÷ 5 = {q} 나머지 {r}");
    
    // ref 매개변수
    int x = 10, y = 20;
    Console.WriteLine($"교환 전: x={x}, y={y}");
    SwapNumbers(ref x, ref y);
    Console.WriteLine($"교환 후: x={x}, y={y}");
    
    // params 매개변수
    int sum1 = Sum(1, 2, 3);
    int sum2 = Sum(1, 2, 3, 4, 5);
    Console.WriteLine($"합계1: {sum1}, 합계2: {sum2}");
}
```

### 메서드 오버로딩
```csharp
// 같은 이름, 다른 매개변수
static int Multiply(int a, int b)
{
    return a * b;
}

static double Multiply(double a, double b)
{
    return a * b;
}

static int Multiply(int a, int b, int c)
{
    return a * b * c;
}

static string Multiply(string text, int count)
{
    string result = "";
    for (int i = 0; i < count; i++)
    {
        result += text;
    }
    return result;
}

// 사용 예제
static void OverloadingExample()
{
    Console.WriteLine(Multiply(3, 4));           // int 버전
    Console.WriteLine(Multiply(3.5, 2.1));      // double 버전  
    Console.WriteLine(Multiply(2, 3, 4));       // 세 개 매개변수 버전
    Console.WriteLine(Multiply("안녕", 3));      // 문자열 버전
}
```

### 재귀 함수
```csharp
// 팩토리얼 계산 (재귀)
static int Factorial(int n)
{
    if (n <= 1)
        return 1;
    else
        return n * Factorial(n - 1);
}

// 피보나치 수열 (재귀)
static int Fibonacci(int n)
{
    if (n <= 1)
        return n;
    else
        return Fibonacci(n - 1) + Fibonacci(n - 2);
}

// 재귀 함수 사용 예제
static void RecursionExample()
{
    Console.WriteLine($"5! = {Factorial(5)}");
    
    Console.Write("피보나치 수열 (10개): ");
    for (int i = 0; i < 10; i++)
    {
        Console.Write($"{Fibonacci(i)} ");
    }
    Console.WriteLine();
}
```

## 🎮 4. 종합 실습 과제

### 과제 1: 완전한 계산기 프로그램
```csharp
using System;

class Calculator
{
    // 계산기 메인 메서드
    static void RunCalculator()
    {
        bool continueCalculating = true;
        
        Console.WriteLine("=== C# 계산기 ===");
        
        while (continueCalculating)
        {
            try
            {
                // 첫 번째 숫자 입력
                Console.Write("첫 번째 숫자를 입력하세요: ");
                double num1 = GetNumber();
                
                // 연산자 입력
                Console.Write("연산자를 입력하세요 (+, -, *, /, %): ");
                char operation = GetOperation();
                
                // 두 번째 숫자 입력
                Console.Write("두 번째 숫자를 입력하세요: ");
                double num2 = GetNumber();
                
                // 계산 수행
                double result = PerformCalculation(num1, num2, operation);
                
                // 결과 출력
                if (double.IsNaN(result))
                {
                    Console.WriteLine("계산할 수 없습니다!");
                }
                else
                {
                    Console.WriteLine($"결과: {num1} {operation} {num2} = {result}");
                }
                
                // 계속할지 묻기
                continueCalculating = AskToContinue();
            }
            catch (Exception ex)
            {
                Console.WriteLine($"오류 발생: {ex.Message}");
                continueCalculating = AskToContinue();
            }
        }
        
        Console.WriteLine("계산기를 종료합니다. 감사합니다!");
    }
    
    // 숫자 입력 받기
    static double GetNumber()
    {
        // 실제로는 사용자 입력을 받아야 하지만, 예제에서는 고정값 사용
        return 10.5;  // Console.ReadLine()을 사용하여 실제 입력 구현
    }
    
    // 연산자 입력 받기
    static char GetOperation()
    {
        // 실제로는 사용자 입력을 받아야 하지만, 예제에서는 고정값 사용
        return '+';  // Console.ReadLine()[0]을 사용하여 실제 입력 구현
    }
    
    // 계산 수행
    static double PerformCalculation(double num1, double num2, char operation)
    {
        switch (operation)
        {
            case '+':
                return Add(num1, num2);
            case '-':
                return Subtract(num1, num2);
            case '*':
                return Multiply(num1, num2);
            case '/':
                return Divide(num1, num2);
            case '%':
                return Modulo(num1, num2);
            default:
                throw new ArgumentException("지원하지 않는 연산자입니다.");
        }
    }
    
    // 기본 연산 메서드들
    static double Add(double a, double b) => a + b;
    static double Subtract(double a, double b) => a - b;
    static double Multiply(double a, double b) => a * b;
    
    static double Divide(double a, double b)
    {
        if (b == 0)
        {
            Console.WriteLine("0으로 나눌 수 없습니다!");
            return double.NaN;
        }
        return a / b;
    }
    
    static double Modulo(double a, double b)
    {
        if (b == 0)
        {
            Console.WriteLine("0으로 나눌 수 없습니다!");
            return double.NaN;
        }
        return a % b;
    }
    
    // 계속할지 묻기
    static bool AskToContinue()
    {
        Console.Write("계속 계산하시겠습니까? (y/n): ");
        // 실제로는 사용자 입력을 받아야 하지만, 예제에서는 고정값 사용
        return false;  // Console.ReadLine()을 사용하여 실제 입력 구현
    }
}
```

### 과제 2: 숫자 맞추기 게임
```csharp
class NumberGuessingGame
{
    static void PlayGame()
    {
        Random random = new Random();
        int targetNumber = random.Next(1, 101);  // 1~100 사이 랜덤 숫자
        int attempts = 0;
        int maxAttempts = 7;
        bool hasWon = false;
        
        Console.WriteLine("=== 숫자 맞추기 게임 ===");
        Console.WriteLine("1부터 100 사이의 숫자를 맞춰보세요!");
        Console.WriteLine($"기회는 {maxAttempts}번입니다.");
        
        while (attempts < maxAttempts && !hasWon)
        {
            attempts++;
            Console.Write($"시도 {attempts}/{maxAttempts}: ");
            
            // 실제로는 사용자 입력을 받음
            int guess = GetUserGuess(); // Console.ReadLine()을 파싱
            
            if (guess == targetNumber)
            {
                hasWon = true;
                Console.WriteLine($"축하합니다! {attempts}번 만에 맞추셨습니다!");
                ShowGameStats(attempts, maxAttempts);
            }
            else if (guess < targetNumber)
            {
                Console.WriteLine("더 큰 숫자입니다!");
                ShowRemainingAttempts(maxAttempts - attempts);
            }
            else
            {
                Console.WriteLine("더 작은 숫자입니다!");
                ShowRemainingAttempts(maxAttempts - attempts);
            }
        }
        
        if (!hasWon)
        {
            Console.WriteLine($"게임 오버! 정답은 {targetNumber}이었습니다.");
        }
        
        OfferNewGame();
    }
    
    static int GetUserGuess()
    {
        // 실제 구현에서는 사용자 입력 검증 포함
        return 50;  // 예제값
    }
    
    static void ShowRemainingAttempts(int remaining)
    {
        Console.WriteLine($"남은 기회: {remaining}번");
    }
    
    static void ShowGameStats(int attempts, int maxAttempts)
    {
        double successRate = ((double)attempts / maxAttempts) * 100;
        Console.WriteLine($"성공률: {successRate:F1}%");
        
        if (attempts <= 3)
            Console.WriteLine("훌륭합니다! 천재시군요!");
        else if (attempts <= 5)
            Console.WriteLine("잘했습니다!");
        else
            Console.WriteLine("아슬아슬했네요!");
    }
    
    static void OfferNewGame()
    {
        Console.Write("다시 플레이하시겠습니까? (y/n): ");
        // 실제로는 사용자 입력 받음
    }
}
```

### 과제 3: 간단한 성적 관리 시스템
```csharp
class GradeManager
{
    static void ManageGrades()
    {
        const int MAX_STUDENTS = 5;
        string[] studentNames = new string[MAX_STUDENTS];
        int[] scores = new int[MAX_STUDENTS];
        int studentCount = 0;
        
        Console.WriteLine("=== 성적 관리 시스템 ===");
        
        // 학생 정보 입력 (예제에서는 샘플 데이터 사용)
        AddSampleStudents(studentNames, scores, ref studentCount);
        
        while (true)
        {
            ShowMenu();
            int choice = GetMenuChoice();
            
            switch (choice)
            {
                case 1:
                    ShowAllGrades(studentNames, scores, studentCount);
                    break;
                case 2:
                    ShowStatistics(scores, studentCount);
                    break;
                case 3:
                    ShowGradeDistribution(scores, studentCount);
                    break;
                case 4:
                    FindTopStudent(studentNames, scores, studentCount);
                    break;
                case 0:
                    Console.WriteLine("프로그램을 종료합니다.");
                    return;
                default:
                    Console.WriteLine("잘못된 선택입니다.");
                    break;
            }
            
            Console.WriteLine("\n계속하려면 Enter를 누르세요...");
            Console.ReadLine();
        }
    }
    
    static void AddSampleStudents(string[] names, int[] scores, ref int count)
    {
        names[0] = "김철수"; scores[0] = 85; count++;
        names[1] = "이영희"; scores[1] = 92; count++;
        names[2] = "박민수"; scores[2] = 78; count++;
        names[3] = "최수진"; scores[3] = 96; count++;
        names[4] = "정하늘"; scores[4] = 88; count++;
    }
    
    static void ShowMenu()
    {
        Console.WriteLine("\n=== 메뉴 ===");
        Console.WriteLine("1. 전체 성적 보기");
        Console.WriteLine("2. 통계 보기");
        Console.WriteLine("3. 학점 분포 보기");
        Console.WriteLine("4. 최고점 학생 찾기");
        Console.WriteLine("0. 종료");
        Console.Write("선택: ");
    }
    
    static int GetMenuChoice()
    {
        return 1; // 예제에서는 고정값
    }
    
    static void ShowAllGrades(string[] names, int[] scores, int count)
    {
        Console.WriteLine("\n=== 전체 성적 ===");
        for (int i = 0; i < count; i++)
        {
            string grade = GetLetterGrade(scores[i]);
            Console.WriteLine($"{names[i]}: {scores[i]}점 ({grade})");
        }
    }
    
    static void ShowStatistics(int[] scores, int count)
    {
        if (count == 0) return;
        
        int sum = 0;
        int max = scores[0];
        int min = scores[0];
        
        for (int i = 0; i < count; i++)
        {
            sum += scores[i];
            if (scores[i] > max) max = scores[i];
            if (scores[i] < min) min = scores[i];
        }
        
        double average = (double)sum / count;
        
        Console.WriteLine("\n=== 통계 ===");
        Console.WriteLine($"총 학생 수: {count}명");
        Console.WriteLine($"평균 점수: {average:F2}점");
        Console.WriteLine($"최고 점수: {max}점");
        Console.WriteLine($"최저 점수: {min}점");
    }
    
    static void ShowGradeDistribution(int[] scores, int count)
    {
        int[] gradeCount = new int[5]; // A, B, C, D, F
        
        for (int i = 0; i < count; i++)
        {
            if (scores[i] >= 90) gradeCount[0]++;
            else if (scores[i] >= 80) gradeCount[1]++;
            else if (scores[i] >= 70) gradeCount[2]++;
            else if (scores[i] >= 60) gradeCount[3]++;
            else gradeCount[4]++;
        }
        
        Console.WriteLine("\n=== 학점 분포 ===");
        string[] gradeNames = { "A", "B", "C", "D", "F" };
        for (int i = 0; i < 5; i++)
        {
            double percentage = count > 0 ? (double)gradeCount[i] / count * 100 : 0;
            Console.WriteLine($"{gradeNames[i]}학점: {gradeCount[i]}명 ({percentage:F1}%)");
        }
    }
    
    static void FindTopStudent(string[] names, int[] scores, int count)
    {
        if (count == 0) return;
        
        int maxScore = scores[0];
        int maxIndex = 0;
        
        for (int i = 1; i < count; i++)
        {
            if (scores[i] > maxScore)
            {
                maxScore = scores[i];
                maxIndex = i;
            }
        }
        
        Console.WriteLine("\n=== 최고점 학생 ===");
        Console.WriteLine($"이름: {names[maxIndex]}");
        Console.WriteLine($"점수: {maxScore}점");
        Console.WriteLine($"학점: {GetLetterGrade(maxScore)}");
    }
    
    static string GetLetterGrade(int score)
    {
        if (score >= 90) return "A";
        else if (score >= 80) return "B";
        else if (score >= 70) return "C";
        else if (score >= 60) return "D";
        else return "F";
    }
}
```

## ✅ 체크리스트

이 단원을 완료하면 다음 항목들을 체크하세요:

- [ ] 조건문 (if, else if, else, switch) 완전 이해 및 사용
- [ ] 반복문 (for, while, do-while, foreach) 자유자재로 활용
- [ ] 메서드 정의와 호출, 매개변수와 반환값 올바른 사용
- [ ] 메서드 오버로딩 구현 경험
- [ ] 재귀 함수 기본 개념 이해
- [ ] break와 continue 적절한 사용
- [ ] 실습 과제 완료: 계산기 프로그램 작성

## 🎉 1단계 완료!

축하합니다! C# 기초 단계를 모두 완료하셨습니다. 이제 다음을 할 수 있습니다:

✅ C# 개발 환경 설정  
✅ 변수와 데이터 타입 활용  
✅ 조건문과 반복문으로 프로그램 제어  
✅ 메서드를 사용한 코드 구조화  
✅ 완전한 콘솔 애플리케이션 작성  

## 🎯 다음 단계

기초를 완벽하게 마스터했습니다! 이제 **[2단계: 중급 (Intermediate)](../02-intermediate/README.md)**으로 진행해봅시다.

---

**💡 팁**: 메서드는 코드 재사용성과 가독성을 높이는 핵심 도구입니다. 비슷한 코드가 반복된다면 메서드로 만들어보세요!