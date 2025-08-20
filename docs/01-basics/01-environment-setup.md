# 📚 01. 환경설정 & Hello World

> C# 개발을 시작하기 위한 환경을 설정하고 첫 번째 프로그램을 작성해봅시다.

## 🎯 학습 목표

이 단원을 완료하면 다음을 할 수 있습니다:

✅ .NET 8.0 SDK를 설치하고 설정할 수 있습니다  
✅ Cursor 에디터에서 C# 개발 환경을 구성할 수 있습니다  
✅ 첫 번째 C# 프로그램을 작성하고 실행할 수 있습니다  
✅ C# 프로젝트의 구조를 이해할 수 있습니다  
✅ 컴파일과 실행 과정을 이해할 수 있습니다  

## 🛠️ 1. 개발 환경 설정

### 💻 .NET 8.0 SDK 설치

#### 🍎 Mac에서 설치
```bash
# Homebrew를 사용한 설치 (권장)
brew install dotnet

# 또는 공식 사이트에서 다운로드
# https://dotnet.microsoft.com/download/dotnet/8.0
```

#### 🪟 Windows에서 설치
1. [.NET 8.0 다운로드 페이지](https://dotnet.microsoft.com/download/dotnet/8.0) 접속
2. "Download .NET 8.0" 클릭
3. SDK 설치 파일 다운로드 및 실행
4. 설치 마법사 따라 진행

### ✅ 설치 확인

터미널(Mac) 또는 명령 프롬프트(Windows)에서 다음 명령어 실행:

```bash
# .NET 버전 확인
dotnet --version

# 설치된 SDK 목록 확인
dotnet --list-sdks
```

**예상 출력**:
```
8.0.100
8.0.100 [/usr/local/share/dotnet/sdk]
```

### 🔧 Cursor 에디터 설정

#### 확장 프로그램 설치
Cursor에서는 C# Dev Kit이 지원되지 않으므로 다음과 같이 설정합니다:

1. **C# Extensions**: 기본 C# 문법 하이라이팅
2. **.NET Install Tool**: .NET SDK 관리

#### 실행 방법
Cursor에서는 통합 터미널을 사용하여 `dotnet run` 명령어로 실행합니다.

## 🚀 2. 첫 번째 C# 프로그램

### 📁 프로젝트 생성

현재 우리는 이미 생성된 프로젝트를 사용하고 있습니다:

```
csharp_test/
├── Program.cs          ← 메인 프로그램 파일
├── csharp_test.csproj  ← 프로젝트 설정 파일
├── bin/               ← 컴파일된 파일들
└── obj/               ← 빌드 임시 파일들
```

### 📝 Hello World 프로그램

현재 `Program.cs` 파일의 내용을 확인해봅시다:

```csharp
using System;

namespace Test
{
    class Test
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World");
        }
    }
}
```

### 🔍 코드 분석

```csharp
using System;           // System 네임스페이스 사용 선언
```
- C#의 기본 클래스들이 포함된 System 네임스페이스를 사용하겠다는 선언
- Console 클래스를 사용하기 위해 필요

```csharp
namespace Test          // 네임스페이스 정의
{
    // 코드 블록
}
```
- 네임스페이스는 관련된 클래스들을 그룹화하는 방법
- 코드의 구조를 명확하게 하고 이름 충돌을 방지

```csharp
class Test              // 클래스 정의
{
    // 클래스 멤버들
}
```
- 모든 C# 코드는 클래스 안에 작성됩니다
- 클래스는 객체지향 프로그래밍의 기본 단위

```csharp
static void Main(string[] args)  // 메인 메서드
{
    Console.WriteLine("Hello World");
}
```
- `Main` 메서드는 프로그램의 시작점 (진입점)
- `static`: 객체를 생성하지 않고도 호출 가능
- `void`: 반환값이 없음
- `string[] args`: 명령줄 인수를 받는 매개변수

## ▶️ 3. 프로그램 실행

### 실행 방법 1: 터미널 사용
```bash
# 프로젝트 디렉터리로 이동
cd /Users/byeong_il/code/csharp_test

# 프로그램 실행
dotnet run
```

### 실행 방법 2: Cursor 통합 터미널
1. Cursor에서 `Ctrl + `` (백틱) 또는 `View > Terminal` 메뉴
2. 터미널에서 `dotnet run` 명령어 실행

**예상 출력**:
```
Hello World
```

## 🔧 4. 프로젝트 구조 이해

### 📄 csharp_test.csproj 파일
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>           <!-- 실행 파일 타입 -->
    <TargetFramework>net8.0</TargetFramework>  <!-- .NET 8.0 사용 -->
    <ImplicitUsings>enable</ImplicitUsings>    <!-- 자동 using 문 -->
    <Nullable>enable</Nullable>                <!-- Null 안전성 -->
  </PropertyGroup>
</Project>
```

### 📁 디렉터리 구조
- **bin/**: 컴파일된 실행 파일들이 저장되는 폴더
- **obj/**: 빌드 과정에서 생성되는 임시 파일들
- **Program.cs**: 실제 C# 소스 코드 파일

## 🎮 5. 실습 과제

### 과제 1: 메시지 변경하기
`Program.cs`에서 "Hello World" 메시지를 다른 내용으로 변경해보세요.

```csharp
Console.WriteLine("안녕하세요, C# 세계에 오신 것을 환영합니다!");
```

### 과제 2: 여러 줄 출력하기
여러 개의 `Console.WriteLine`을 사용해 여러 줄을 출력해보세요.

```csharp
Console.WriteLine("첫 번째 줄");
Console.WriteLine("두 번째 줄");
Console.WriteLine("세 번째 줄");
```

### 과제 3: 사용자 이름 출력하기
자신의 이름을 포함한 인사말을 출력해보세요.

```csharp
Console.WriteLine("안녕하세요!");
Console.WriteLine("저는 [당신의 이름]입니다.");
Console.WriteLine("C# 학습을 시작합니다!");
```

## 🔍 6. 컴파일과 실행 과정

### 컴파일 과정
1. **소스 코드 작성**: Program.cs 파일에 C# 코드 작성
2. **컴파일**: `dotnet build` 또는 `dotnet run` 시 자동 컴파일
3. **IL 코드 생성**: C# 코드가 중간 언어(IL)로 변환
4. **실행 파일 생성**: bin 폴더에 실행 가능한 파일 생성

### 실행 과정
1. **JIT 컴파일**: IL 코드가 기계어로 변환
2. **프로그램 실행**: Main 메서드부터 시작
3. **출력**: Console.WriteLine의 내용이 터미널에 표시

### 수동 빌드와 실행
```bash
# 빌드만 하기
dotnet build

# 빌드된 파일 직접 실행 (예시)
./bin/Debug/net8.0/csharp_test
```

## ✅ 체크리스트

이 단원을 완료하면 다음 항목들을 체크하세요:

- [ ] .NET 8.0 SDK 설치 완료 (`dotnet --version` 확인)
- [ ] Cursor 에디터 설정 완료
- [ ] 첫 번째 C# 프로그램 작성 및 실행 성공
- [ ] 프로젝트 구조 이해 (Program.cs, .csproj 파일 역할)
- [ ] 컴파일과 실행 과정 이해

## 🔗 참고 자료

- [.NET 공식 사이트](https://dotnet.microsoft.com/)
- [C# 프로그래밍 가이드](https://docs.microsoft.com/ko-kr/dotnet/csharp/programming-guide/)
- [.NET CLI 명령어](https://docs.microsoft.com/ko-kr/dotnet/core/tools/)

## 🎯 다음 단계

환경 설정이 완료되었습니다! 이제 **[변수와 데이터 타입](02-variables-types.md)**을 학습해봅시다.

---

**💡 팁**: 에러가 발생하면 당황하지 말고 에러 메시지를 잘 읽어보세요. 에러 메시지는 문제를 해결하는 중요한 단서입니다!