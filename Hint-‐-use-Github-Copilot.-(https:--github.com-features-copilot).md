# Hint - Korean language.
코드를 살펴보니, `tablesMap`이 익명 클래스로 초기화되어 있습니다. 이 익명 클래스는 `Map` 인터페이스의 모든 메서드를 오버라이드하고 있지만, 대부분의 메서드가 기대하는 동작을 수행하지 않고 있습니다. 특히 `put` 메서드는 새로운 값을 맵에 추가하지 않고, 대신 빈 문자열 배열을 반환합니다. 이로 인해 `tablesMap`에 데이터를 추가하려고 해도 실제로는 아무런 데이터도 추가되지 않습니다.

따라서, `tablesMap`을 표준 `HashMap`으로 초기화하면 문제가 해결될 것입니다. 아래는 수정된 코드입니다:

```java
import java.util.HashMap;

// ...

this.tablesMap = new HashMap<>();

tablesMap.put("ADMIN", new String[]{"user_info", "user"});
tablesMap.put("SHOPPER", new String[]{"shop_info"});
tablesMap.put("USER", new String[]{"service1Name", "service2Name", "service3Name"});

if("ADMIN".equals(key)) {
    resultUsingTables = tablesMap.get("ADMIN");
    for(int i=0 ; i< resultUsingTables.length ; i++) {
        System.out.println(resultUsingTables[i]);
    }
} else if("SHOPPER".equals(key)) {
    // ...
}
```

이렇게 수정하면 `tablesMap`에 데이터를 추가할 수 있고, `System.out.println`을 통해 출력도 가능해집니다.


***
# Hint - English language.
The issue with your code is that you're initializing `tablesMap` as an anonymous class that implements the `Map` interface. However, most of the methods in this anonymous class do not perform the expected operations. Specifically, the `put` method does not actually add any data to the map, but instead returns an empty string array. As a result, when you try to add data to `tablesMap`, nothing is actually added.

To fix this issue, you should initialize `tablesMap` as a standard `HashMap`. Here's the corrected code:

```java
import java.util.HashMap;

// ...

this.tablesMap = new HashMap<>();

tablesMap.put("ADMIN", new String[]{"user_info", "user"});
tablesMap.put("SHOPPER", new String[]{"shop_info"});
tablesMap.put("USER", new String[]{"service1Name", "service2Name", "service3Name"});

if("ADMIN".equals(key)) {
    resultUsingTables = tablesMap.get("ADMIN");
    for(int i=0 ; i< resultUsingTables.length ; i++) {
        System.out.println(resultUsingTables[i]);
    }
} else if("SHOPPER".equals(key)) {
    // ...
}
```

With this modification, you should be able to add data to `tablesMap` and print it out using `System.out.println`.