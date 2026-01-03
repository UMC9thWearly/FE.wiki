### 💻 Code Convention

#### 1. 이름 규칙
🏷 **기본**: camelCase  
🏷 **상수**: UPPER_CASE  
🏷 **boolean**: is + camelCase (ex. isHuman = True)  

➕ **연산자**: 앞뒤 공백 사용

#### 2. 함수 및 주석 규칙
중괄호 사용을 준수하며, 함수 작성 시 **KDoc** 주석을 사용합니다.

```kotlin
/**
* 함수 기능 설명
*
* @param[name]
* @param[name]
* @return
*/
```

🔗 KDoc 참고: [기본 사용법](https://dev-jewon.tistory.com/21) / [블록 태그](https://velog.io/@dudgns0507/Kotlin-KDoc으로-코틀린-코드-문서화하기-feat.-Dokka)

  
#### 3. 📂 폴더 구조  
Task별로 폴더를 구성하며 내부 구조는 아래 형식을 따릅니다.

📁 Task (Task명)  
    ├── ui: Activity, Fragment, Adapter

    ├── data: Entity, Dao, Database

    └── network: NetworkUtil

Example:  
📁 Task (로그인)     ├── ui / data / network

📁 Task (옷 사진 등록 & 자동 분류)     ├── ui / data / network