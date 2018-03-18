## 블록의 다국어 지원
```csharp
[GCommand(isTranslated: true)]
[GTranslation("{0}의 모든 공백 정리", Locale.KO_KR)]
[GTranslation("{0}のすべてのスペースを削除", Locale.JA_JP)]
[GTranslation("Clear all whitespace in {0}", Locale.EN_US)]
public static void ClearNullDatas(DataTable data)
{
    return new CsvReader(path, true).Clean();
}
```
위와 같은 방법으로 블록의 다국어 지원이 가능합니다. GCommand Attribute의 isTranslated값을 설정한 후 GTranslation Attribute를 번역하고 싶은 언어의 개수만큼 추가해줍니다. 그다음 해당 Attribute에서 Locale 값을 설정한 후 각 지역에 맞는 언어로 내용을 작성하면 됩니다.