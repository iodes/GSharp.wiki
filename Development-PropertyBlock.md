## 속성 형태 블록

```csharp
[GCommand("제목 태그")]
public static string TagTitle
{
    get
    {
        return tagFile?.Tag.Title;
    }
}

```
반환 값이 존재하는 블록 역시 기존의 기본 형태의 블록과 동일하게 읽기 전용의 정적 속성을 구현한 다음 GCommand Attribute를 추가하여 블록으로 변환할 수 있습니다. 단 속성 형태의 블록은 읽기 전용이므로 인자를 받거나 위치를 정의하는 것은 불가능합니다.