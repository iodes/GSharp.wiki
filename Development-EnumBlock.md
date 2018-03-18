## 열거형 형태 블록

```csharp
[GCommand("모션 열거형")]
public enum GL2DMotion
{
    [GField("대기 모션")]
    IDLE,
    [GField("기본 모션")]
    TAP_BODY,
    [GField("확대 모션")]
    PINCH_IN
}
```
열거형 형태의 블록 또한 제작이 가능합니다. 위의 코드와 같이 기본적인 방법으로 열거형을 정의한 후 GCommand Attribute를 추가하여 해당 열거형이 블록으로 변환될 수 있음을 표시합니다. 그 다음 열거형의 각 요소를 설명하기 위해 GField Attribute를 작성해줍니다.