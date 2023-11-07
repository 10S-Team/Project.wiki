

# Code convention

 **읽고, 관리하기 쉬운 코드를 작성하기 위한 코딩 스타일 규약**

## 1. 코드 포매팅

- 임포트는 파일의 가장 위에 써 주세요!

  ​	좋은 예

  - ```swift
    import SwiftUI
    
    struct SomeView: View { ... }
    ```

    나쁜 예

  - ```swift
    import SwiftUI
    
    struct SomeView: View { ... }
    
    import Photokit
    
    struct PhotoPickerView : View { ... }
    ```

- 들여쓰기 ( indent에 관하여)

  - 1번 : 4칸으로 한다. < Xcode 기본 설정
  - 2번 : 2칸으로 한다.

- 띄어쓰기

  - 콜론을 사용할 때는 콜론의 **오른쪽**에만 공백을 둡니다!

    ​	좋은 예

    - ```swift
      var number: Int
      class MyClass: Codable
      struct ContentView: View
      let dict: [String: Int]
      ```

      나쁜 예

    - ```swift
      var number : Int
      class MyClass :Codable
      struct ContentView:View
      let dict: [String:Int]
      ```

  - 삼항연산자의 경우에는 **양 쪽**을 다 띄웁니다!

    - ```swift
      isOpen ? active() : deactive()
      ```

  - **옵셔널 바인딩** 할 때(if let, guard let 등), 구문이 길어지는 경우에는 줄바꿈을 합니다.

    - ```swift
      if let firstValue = self.longlongClassName.longlongClassOptionalValue,
      	let secondValue = self.longlongClassName.longlongClassOptionalFunc(),
         self.longlongClassName.enumValue = .SomeEnum {
           
         }
      ```

  - 콤마 뒤에는 **공백**을 줍니다.

    - ```swift
      let array = [1, 2, 3, 4, 5] // 좋은 예
      let badArray = [1,2,3,4,5] // 나쁜 예
      ```

  - 연산자 앞뒤로는 **공백**을 추가하고, 연산자 우선순위는 명시적으로 **괄호**를 씌웁니다

    - ```swift
      let value = (10 * 8) / (3 + 1) // 좋은 예
      let confusedValue = 20 / 4 * 3 * 2 - 2 // 우선순위가 헷갈릴 수도 있으니 괄호를 해 줍시다.
      ```

  - 리턴 타입 양쪽에는 **공백**을 줍니다.

    - ```swift
      func action(_ var: Int) -> Double {
        //...
      }
      func closure(completion: () -> Void) {
        // ...
      }
      ```

- Static value/funciton에 관하여,,

  - 한 줄에 하나씩만 씁시다.

  - ```swift
    Text("title")
      	.font(.largeTitle)
      	.padding() // 좋은 예
    Text("title").font(.largeTitle).padding() // 나쁜 예
    ```

  - 앞선 value,funcion 고차함수 등에서 Closure를 사용했을 때 **(끝이 {}로 끝난 경우)** 
    클로저 내용이 길어져서 여러 줄인 경우는 **닫힌 중괄호 뒤에 바로 사용**하고
    한 줄인 경우는 다음 줄에 사용합니다.

  - ```swift
    someStructArr
    	.map{SomeStruct($0)} // 한 줄인 경우
    	.map{ value -> String in
          return value.description
      }.filter{!$0.isEmpty} // 여러 줄인 경우
    ```

- Initial

  - Class나 Struct의 init 함수가 길 경우 **여러 줄로 나눠서** 씁니다.

  - ```swift
    struct CarData {
      let id: UUID
      let name: String
      let description: String
      let brand: String
      let images: [UIImage]
      let createdAt: String
    }
    let car = CarDate(id: UUID(),
                     name: "",
                     description: "",
                     brand: "",
                     images: [],
                     createdAt: "") // 좋은 예
    let badCar = CarDate(id: UUID(),name: "",description: "",brand: "",images: [],createdAt: "") // 나쁜 예
    ```

- 조건문

  - Else/ else if의 경우 if문의 중괄호가 끝난 뒤 띄어 쓰기 후 작성합니다.

  - ```swift
    if condition {
      //...
    } else if condition2 {
      //...
    } else {
    	//...
    }
    ```

  - 

## 2. 네이밍

기본적으로 변수/상수, 함수 이름은 **카멜 케이스** (ex. camelCase) 그리고 숫자는 포함 X

클래스나 타입의 이름은 **파스칼 케이스** (ex. PascalCase)

#### 변수와 상수

- 명확한 의미를 담습니다.

  - ```swift
    int i = 10 // i가 어떤 의미인지 명확하지 않음
    
    int studentIndex = 10 // 어떤 의미인지 명확함
    ```

- 쉬운 단어들로 사용합니다.

  - ```swift
    int manipulatCount = 1 // 이렇게 보다는
    int fixCount = 1 //이렇게가 더 간결합니다.
    ```

- Bool의 경우 is를 접두사로 사용합니다.

  - ```swift
    var selected: Bool = true // 나쁜 예
    var isSelected: Bool = true	// 좋은 예
    ```

- Array의 경우 복수형을 활용하거나 명시적으로 Array 혹은 List를 붙여줍니다.

  - ```swift
    let name: String
    let names: [String]
    ```

  - ```swift
    let student: Student
    let studentArray: [Student]
    ```

- Struct 혹은 Class 변수/상수인 경우 의미가 겹치지 않게 주의합시다.

  - ```swift
    struct Profile {
      var profileImage : UIImage // 프로필이라는 구조체명이 있기 때문에 겹친다.
      var image: UIImage // 겹치지 않는다.
    }
    ```

- 타입이 명확한 경우는 생략, 명시적이어야 할 때는 작성

  - ```swift
    let name = "Green"
    var profile: Profile = .init()
    ```

#### 메서드

- 동사 형태가 접두사로 가야 합니다.

  - ```swift
    func makeFunction() {}
    func loadImage() -> UIImage {}
    ```

- 사용될 단어 풀 정해보기

  - make? create?
  - fetch, load
  - 기타 등등

#### 클래스와 타입, 그리고 프로토콜

- 프로토콜 ~~Protocol

- 구조체 : ~~Model

- 뷰모델 클래스 : ~~ViewModel

  - ```swift
    protocol CustomProtocol
    
    struct StudentModel {
      let name: String
      let number: Int
      ...
      
    }
    class SomeViewModel {
      
    }
    ```

#### 뷰 구조체

- 무조건 @@@@View

  - ```swift
    struct ConentView: View { ... }
    struct SomeListCellView: View { ... }
    
    
    ```

- View를 상속받는 Button, Image, Title 을 커스텀하게 할 때는 해당 이름을 뒤에 붙여주기

  - ```swift
    struct SelectionButton: Button { ... }
    struct SelectedImage: Image {...}
    ```

## 3. 프로젝트 스타일

#### 폴더 구조에 대하여

- ReadProductApp.Swift
- Source
  - Extentions
    - ViewExtentions.swift // SwiftUI의 View 프로토콜 관련
    - FoundationExtensions.Swift // 기본 데이터타입들 같은 것들 관련
    - UIKitExtentions.swift // UIKit구성사항 관련
    -  ...
  - Protocols
    - SomeProtocol.swift
    - OtherProtocol.swift
- Models
  - DTO
    - SomeDTO.swift
  - SomeModel.swift
- Views
  - FirstView.swift
  - SecondView.swift
- ViewModels
  - FirstViewModel.swift
  - SecondViewModel.swift
- Resource
  - Font
    - Fonts.otf
  - Asset
    - images.png
  - Configure
    - configur.xcconfig // 노출되지 않을 설정값들
  - ML
    - model.mlmodel
  - Animation
    - animation.json

## 4. 브랜치 전략

#### [Git-Flow란?](https://velog.io/@seongwon97/Git-Git-Flow-%EA%B0%9C%EB%85%90-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)

Github Issue 탭에서 issue를 발급하면, 담당된 사람이 그 issue에 맞춰서 브랜치를 판 후 작업하고 끝나면 develop 브랜치에 Pull Request를 보냅니다. 

큰 단위 개발이 끝나게 되면 develop 브랜치와 master 브랜치를 머지하고 배포합니다.

#### issue의 발급

![image-20231106201615162](https://p.ipic.vip/bpiwvs.png)

깃허브 레포에 들어오면 issues 탭이 있습니다.

![image-20231106201651219](https://p.ipic.vip/633h18.png)

제가 임의로 발급해둔 issue들을 보실 수 있습니다.
새 이슈를 만드실 때는 New Issue를 클릭하시면 됩니다.

![image-20231106201751045](https://p.ipic.vip/astyxo.png)

이슈의 제목과 내용을 작성하시고 우측에 Assignees, Labels, Projects를 설정해주시고 Submit 하면 됩니다.

<img src="https://p.ipic.vip/69xb7q.png" alt="image-20231106201929039" style="zoom:67%;" /><img src="https://p.ipic.vip/px0ngr.png" alt="image-20231106201845845" style="zoom: 67%;" /><img src="https://p.ipic.vip/x2nf0m.png" alt="image-20231106201957717" style="zoom:67%;" />



#### 프로젝트

![image-20231106202044756](https://p.ipic.vip/n9u9zl.png)

프로젝트 탭에 오면 프로젝트를 확인하실 수 있습니다.

<img src="https://p.ipic.vip/e6hus7.png" alt="image-20231106202132783" style="zoom:80%;" />

이런 식으로 issue 들이 프로세스에 배정된 것을 보실 수 있습니다. 

issue를 발급하시면 Todo로 옮겨 두시고,

작업 하실 issue는 in progress에 옮기신 다음 해당 issue에 대응하는 새 branch를 파서 작업을 하시면 되겠습니다.

#### Pull Request와 Code Review

모든 branch들은 머지되기 위해 Pull Request를 보내야 합니다.

동료들의 Code Review가 완료되었을 때만 머지 할 수 있습니다.