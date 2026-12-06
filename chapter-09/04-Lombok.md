# 單元 4 - Lombok

src/main/java/net/javaguides/lombok/Student.java

```java
package net.javaguides.lombok;

import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
public class Student {

    Integer id;
    String name;
}
```

產生 Getter、Setter、toString、equals、hashCode 與建構子

```java
import lombok.Data;

@Data
public class Student {

    Integer id;
    String name;
}
```

src/main/java/net/javaguides/lombok/StudentController.java

```java
@RestController
public class StudentController {

    @GetMapping("/test")
    public Student test(){
        Student student = new Student();
        student.setId(1);
        student.setName("Judy");

        return student;
    }
}
```

GET http://localhost:8080/test

```
{
    "id": 1,
    "name": "Judy"
}
```
