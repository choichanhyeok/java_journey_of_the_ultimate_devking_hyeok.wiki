<br>

## 생성자를 필요에 의해 private로 바꾸는 경우

- 싱글톤 패턴

- 팩토리 메서드 패턴

 ...


자바 기본 공부를 하는 중에 **"생성자를 필요에 의해 priavte로 바꾸는 경우는 흔하다."** 라는 설명을 들었다. <br>
처음에는 "아니 그럴거면 생성자가 왜 필요해?"라는 생각을 했는데 필요한 경우가 많았다. 간략하게 설명하기 위해 아래 싱글 톤사례를 가져왔다. <br>


### 싱글톤 패턴

Singleton.java
```
public class Singleton {
    private static final Singleton INSTANCE = new Singleton();

    private Singleton() {
        // 생성자를 private으로 선언
    }

    public static Singleton getInstance() {
        return INSTANCE;
    }
}

```

위 코드를 보면 생성자는 private로 되어 있다. 근데 static final로 멤버 변수에 해당 싱글톤의 객체를 생성해 넣어주고 <br>
해당 static instance를 get 하는 방식으로만 외부에서 사용할 수 있도록 해 싱글톤을 보장한다. <br>
<br>
이 처럼 디자인 패턴을 위해 생성자를 private 하게 사용하는 경우가 생각보다 흔했다.