설계된 로직의 컴파일을 수행하는 라이브러리 입니다.  
외부 참조를 자동으로 검색하고 최종 소스를 컴파일하여 실행 파일을 생성합니다.

## 기본적인 사용 방법
```csharp
var compiler = new GCompiler
{
    Source = csharpCode,
    XAML = xamlCode
};

var compilerConfig = new GCompilerConfig
{
    IsCompressed = true,
    Title = "My Sample Program",
    Version = "1.0.0.0"
};
```
위와 같은 방법으로 컴파일러를 초기화할 수 있습니다. GCompiler의 Source속성은 컴파일할 소스 코드 문자열이며 그래픽 인터페이스가 존재하는 프로그램의 경우 XAML 속성을 통해 코드를 입력할 수 있습니다. GCompilerConfig은 컴파일 구성을 담은 객체로 프로그램의 어셈블리 정보와 압축등의 여부를 설정할 수 있습니다.

```csharp
compiler.Build(@"C:\MyProgram.exe", compilerConfig);
```
마지막으로 빌드 함수를 통해 최종 실행 파일을 생성할 수 있습니다.