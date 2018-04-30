파일들로부터 패키지를 생성하고 읽을 수 있는 라이브러리 입니다.  
모듈 빌더와 모듈 설치 관리자에 사용되며 독립적으로 동작할 수 있습니다.

## 패키지 생성 방법
```csharp
// 패키지 빌더 생성
var builder = new PackageBuilder
{
	Title = "Sample Package",
	Author = "Sample Package Author",
	Version = "1.0.0.0"
};

// 파일 추가
builder.Add(@"C:\Commons\File.dat");

// 폴더의 모든 파일 추가
builder.Add(@"C:\Datas\Dependencies");

// 폴더 그대로 추가
builder.Add(new PackageDirectory(@"C:\Samples"));

// 파일 스트림 추가
builder.Add(new PackageFile("Stream.dat", fileStream));

// 패키지 생성
builder.Create(@"C:\Package.pak");
```