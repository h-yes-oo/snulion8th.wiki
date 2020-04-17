## 실습할 html 파일 만들어보기
모두들 코드아카데미 연습 잘 했나요?

오늘은 연습했던 Html, CSS를 활용해 간단한 인스타그램 페이지를 클로닝 해볼게요!

그럼 먼저 원하는 위치에 html 파일을 만들어봅시다😊

우선 지난 번에 설치했던 vscode를 켠 다음, 지난 시간 복습차 터미널을 이용해서 바탕화면에 practice-instagram 이라는 폴더를 만들어 봅시다!

<img width="494" alt="스크린샷 2020-04-14 오후 7 02 40" src="https://user-images.githubusercontent.com/48688233/79212410-8fb3e080-7e82-11ea-9976-fd5786e5ba97.png">

여기서 지난 시간에 사용했던 vim 편집기를 이용해서 html, css 파일을 작성할 수도 있지만, vscode를 이용해서 코딩을 하는 것이 훨씬 가독성이 좋으니, open folder 버튼을 클릭해서 방금 만든 practice-instagram 이라는 폴더를 열어줍니다!

그 다음 아래 사진에 표시된 버튼을 이용해서 index.html이라는 파일을 만들어보겠습니다

<img width="1009" alt="스크린샷 2020-04-14 오후 6 55 16" src="https://user-images.githubusercontent.com/48688233/79213443-27fe9500-7e84-11ea-8c0d-5420bdfafced.png">

# Html 작성해보기

숙제로 들어온 Codecademy 강의 내용을 떠올리며 적고 싶은 말을 파일에 적어봅시다!

```html
# index.html

<h1>Welcome Lions!</h1>

```

이제 각자의 파일을 브라우저에서 확인해봅시다!

바탕화면에 만들어 둔, practice-instagram 폴더를 들어가서 index.html 파일을 우클릭해서 자주 사용하는 브라우저로 열어주면 지금까지 코딩한 내용을 확인해볼 수 있습니다!

<img width="567" alt="스크린샷 2020-04-14 오후 7 40 39" src="https://user-images.githubusercontent.com/48688233/79216317-eff95100-7e87-11ea-9442-2cb69cd3b4a7.png">


이제 본격적으로 html, css를 이용한 페이지를 작성해봅시다.

오늘 우리가 최종적으로 만들어볼 페이지는 바로 간단한 버전의 instagram 입니다!(아래 그림 참고)

<img width="auto" height="600" alt="스크린샷 2020-01-02 오후 11 36 09" src="https://user-images.githubusercontent.com/48682172/71672351-012ac000-2db9-11ea-80f3-35f51b15d580.png">

***
## Html의 구조

```html
# index.html

<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Page Title</title>
  </head>
  <body>
    <div>Welcome Lions!</div>
  </body>
</html>
```

* !DOCTYPE html은 이 문서가 HTML 5 버전으로 작성되어져 있음을 선언해주는 부분입니다.
* meta charset 은 웹브라우저 인코딩이 부정확 할 때, 한글이 깨져 보이지 않기 위해 써 주는 코드입니다.
* html은 HTML 페이지에 기본적으로 필요한 태그입니다
* head는 문서에 직접적으로 보여지진 않지만, 필요한 정보들인 meta information 을 적어두는 태그입니다.
* title은 문서의 제목을 적어두는 태그입니다.
* body는 눈에 보이는 요소들을 적는 태그입니다.
* div는 영역을 구분해주는 태그로 가장 자주 사용하게 될 태그입니다.

## div의 부모, 자식 개념
```html
<div>1반</div>
<div>김민기</div>
<div>이수민</div>
```
이와 같은 방법으로 3개의 독립적인 영역을 만들어 줄 수 도 있지만, 
```html
<div>
  1반
  <div>김민기</div>
  <div>이수민</div>
</div>
```
이와 같이 하나의 영역 안에 또 다른 영역을 형성해서, 영역 간에 부모 자식 관계를 형성해줄 수도 있습니다.

## 태그의 속성
또한 태그들은 속성을 가질 수도 있는데, 태그의 종류에 따라서 달라지지만 가장 기본적인 속성으로는 class 라는 속성이 있습니다.
class라는 속성을 이용해서 각 태그의 이름을 정해줄 수 있고, 이는 추후에 css나 javascript를 적용시킬 때, 원하는 태그들을 지칭하기 용이하게 해줍니다.
위의 예시에 class를 지정해준 예시는 다음과 같습니다.
```html
<div class="class-number">
  1반
  <div class="student">김민기</div>
  <div class="student">이수민</div>
</div>
```

태그와 클래스를 이용해서 우리가 작성할 웹의 레이아웃을 작성하게 됩니다.

## 웹의 레이아웃
<img width="700" alt="div설명" src="https://user-images.githubusercontent.com/48682172/71673799-0e49ae00-2dbd-11ea-80f2-fa42c4921868.jpg">

우리가 사용하는 웹은 다양한 레이아웃으로 구성됩니다. HTML5는 Header, Nav, Section, Article 등 여러가지 요소가 있으며, 이를 어떻게 부모 자식 관계로 구성하냐에 따라 웹의 레이아웃이 달라집니다. 

효율적인 프론트 개발을 위해서는 자기가 만들 웹의 레이아웃을 먼저 그리고 div를 어떻게 구성할지 생각해보는 것이 중요합니다.

우리가 실습해 볼 인스타그램 레이아웃을 div로 나누면 아래와 같습니다.


***

<img width="800" alt="div설명" src="https://user-images.githubusercontent.com/48682172/71673236-975fe580-2dbb-11ea-8867-ef5c03700c97.png">

그럼 이제 html을 작성해볼까요?
가장 먼저 head의 title을 달아줍니다.

```html
# index.html

<head> 
    <title>Liongram</title>
</head>
```
head 태그 밑에 body태그를 만들어 주고 가장 큰 부모 div인 header와 feed div를 만들어줍니다.

```html
# index.html

<head> 
    <title>Liongram</title>
</head>

<body>
    <div class = "header"></div>
    <div class = "feed"></div>
</body>
```

먼저 header div 내의 자식 div들을 구성해보겠습니다. header div내에 로고, 검색바, 버튼 부분을 감싸는 header_inner라는 div를 만들고 그 안에 각 logo, search, button div를 넣습니다.

```html
# index.html

<body>
    <div class = "header">
        <div class = "header_inner">
            <div class = "logo"></div>
            <div class = "search"></div>
            <div class = "button"></div>
        </div>
    </div>
    <div class = "feed"></div>
</body>
```

button div에는 (알람, 좋아요, 프로필) 3가지의 버튼으로 구성되어 있으니 3개의 div를 만들어주면 되겠죠?

3개의 버튼은 속성이 같기 때문에 똑같은 class이름을 지정해주면 css를 적용할때 효율적입니다.

```html
# index.html

<body>
    <div class = "header">
        <div class = "header_inner">
            <div class = "logo"></div>
            <div class = "search"></div>
            <div class = "button">
                <div class = "icon"></div>
                <div class = "icon"></div>
                <div class = "icon"></div>
            </div>
        </div>
    </div>
    <div class = "feed"></div>
</body>
```

밑의 feed div 부분을 만드는 과정은 과제이기 때문에, 코드를 적지 않은채로 넘어가겠습니다. 위의 레이아웃을 참고해서 과제를 완성해주시면 됩니다.

## 태그의 종류

이렇게 웹의 레이아웃을 어느정도 짜고 나면, 안에 들어갈 내용들을 채워넣어야 합니다.

이 때 알아두어야 할 내용이 바로, 태그의 종류입니다. 앞서 설명한 <div> 태그 이 외에도 HTML에는 무수희 많은 종류의 태그들이 있지만, 우선은 이번 실습때 사용하게 될 기본적인 태그들에 대해서만 알아봅시다.

* div 태그 : 영역을 구분해주는 태그입니다
* span 태그 : div 태그와 유사하지만, 가장 큰 차이점은 연속해서 사용해도 줄바꿈이 되지 않습니다.
* a 태그 : 링크를 설정해주는 태그입니다
* img 태그 : 이미지를 달아주는 태그입니다
* input 태그 : 유저가 입력하는 값을 적을 수 있는 태그(짧은 내용)
* textarea 태그 : 유저가 입력하는 값을 적을 수 있는 태그(여러 줄의 긴 내용)
* button 태그 : 버튼으로 사용될 수 있는 태그
 
cf: html에서 사용하는 태그들은 예외적인 태그(ex: input)들을 제외하고 나서는 사용 후 /가 붙은 태그들로(ex: </div>, </span> ..) 꼭 마무리를 해주셔야합니다!

이제 위에서 배운 태그들을 이용해 레이아웃 내부에 컨텐츠들을 채워봅시다.

***

## 태그 실습해보기

먼저 header div 내의 로고, 검색바, 버튼에 사용하는 태그 종류는 아래와 같습니다.

<img width="900" alt="스크린샷 2020-01-03 오전 1 45 44" src="https://user-images.githubusercontent.com/48682172/71679484-085ac980-2dcb-11ea-9480-1ddcb2feb051.png">


### 홈 로고 넣기

로고부분을 클릭하면 홈 화면으로 이동하게 하기 위해 a tag에 홈 링크를 걸고 img를 안에 넣어줍니다.


```html
<a href = "링크">
```

```html
<img class="이름" src="이미지 경로">
```

```html
<body>
    <div class = "header">
        <div class = "header_inner">
            <div class = "logo">
                <a href = "https://www.instagram.com/">
                    <img class="logo_img" src="/Users/sumin/Desktop/seminar1/snulion-html-css-seminar/images/logo_img.png">
                </a>
            </div>
```

* 이미지 경로 찾는 방법

<img width="372" alt="스크린샷 2020-01-03 오전 1 24 39" src="https://user-images.githubusercontent.com/48682172/71678154-d7c56080-2dc7-11ea-80a3-7ba1f4cffcb0.png">

### 검색바 만들기

input type "text"를 이용해 검색어를 입력할 수 있는 검색창을 만들어봅시다.

input text의 placeholder은 검색창에 기본으로 띄우는 단어입니다. (클릭시 사라집니다.)

```html
...
<div class = "search">
   <input class="search_box" type="text" placeholder="검색">
</div>
```

### 버튼 만들기

알람, 좋아요, 프로필 버튼은 위의 홈로고 버튼과 똑같이 a tag와 img를 통해 만들 수 있습니다.

```html
            <div class = "button">
                <div class = "icon">
                    <a href = "https://www.instagram.com/">
                        <img src="/Users/sumin/Desktop/seminar1/snulion-html-css-seminar/images/bell-regular.svg"/>
                    </a>
                </div>
                <div class = "icon">
                    <a href = "https://www.instagram.com/">
                        <img src="/Users/sumin/Desktop/seminar1/snulion-html-css-seminar/images/heart-regular.svg"/>
                    </a>
                </div>
                <div class = "icon">
                    <a href = "https://www.instagram.com/">
                        <img src="/Users/sumin/Desktop/seminar1/snulion-html-css-seminar/images/user-solid.svg"/>
                    </a>
                </div>
            </div>
```

* 아이콘 쉽게 찾는 방법

매번 필요한 아이콘을 만들기 어렵다면 위 링크의 무료 아이콘을 사용해보세요!

`https://fontawesome.com/icons`

> **fontawesome 아이콘 사용법**

1. 회원가입 후 마이페이지에서 자신의 kit을 확인한다.
<img alt = "fontcode" src="https://github.com/yeonnseok/prep-snulion8th/blob/sumin/font.png">

2. script 코드를 복사 한 뒤 자신의 html 파일 head 태그에 넣어준다.
````html
<head>
    <meta charset="utf-8">
    <title>Page Title</title>
    <script src="https://kit.fontawesome.com/55af2b838e.js" crossorigin="anonymous"></script>
</head>
````
3. 넣고 싶은 곳에 아이콘의 i 태그를 복붙해서 넣는다.
<img width="400" alt="스크린샷 2020-01-03 오전 1 42 00" src="https://user-images.githubusercontent.com/48682172/71679294-9a160700-2dca-11ea-8dd0-abbe07a90060.png">

````html
<a href = "https://www.instagram.com/">
    <i class="fas fa-bell"></i>
</a>
````

그럼 이제, 지금까지 작성해본 html 파일을 직접 확인해보도록 합시다!

# CSS 들어가기
지금까지는 웹의 레이아웃을 짜고, 내부 Html을 넣는 작업을 했습니다.

아마 화면에 보이는 결과물은, 우리가 알고 있는 instagram의 화면과는 꽤나 거리가 있을거에요.

그 갭을 메꿔줄 녀석주는 역할을 하는 것이 바로 css(Cascading Style Sheets)입니다.

css는 HTML 문서의 스타일을 꾸밀 때 사용하는 스타일 시트 언어로, 글꼴이나, 배경색, 너비와 높이 등을 지정해줄 수 있습니다.

## 스타일 적용 방법
이 때, 스타일을 꾸미는 방법은 크게 세 가지가 있는데요,
1. 태그에 style 속성을 부여해서 적용하는 방법

```html
  <div style=“background-color:blue; width: 100px; height: 100px”></div>
```

2. <head>태그 내부에 style 태그를 사용하는 방법
```html
  <head>
  …
    <style type=“text/css”>
    div {
      background-color : blue;
      width: 100px;
      height: 100px;
    }
    </style>
    …
    </head>
```

3. Css 파일을 별도로 만들어 html 문서와 연결하는 방법이 있습니다.
```css
#index.css

div {
  background-color : blue;
  width: 100px;
  height: 100px;
}
```
```html
#index.html
<head>
…
<link rel=“stylesheet” type=“text/css” href=“index.css” />
…
</head>
```
모두 같은 결과를 나타나게 하는 코드들입니다.

당장에는 3번째 방법이 제일 번거로워 보이지만, 코드의 가독성을 위해서는 파일을 분리해서 적용하는 것이 좋습니다.

이제 index.css 파일에 가서 작성해둔 html 코드들을 본격적으로 꾸며볼텐데요, 그러기 위해서는 우리가 원하는 태그들만 선택해서 지칭하는 방법을 알아야 하고, 이 때 class라는 속성을 이용합니다.

앞의 예제처럼 css 파일에서 class 명 앞에 .을 붙여주면 해당 이름을 클래스로 가지는 태그들을 전부 지칭할 수 있게 되고, 여기서 스타일을 지정해주면 해당 태그들의 스타일을 동시에 설정할 수 있습니다.

이제 본격적으로 html 문서를 꾸며봅시다.

우선 지금은 삽입해 둔 이미지들의 크기가 너무 크기 때문에, 이 이미지들의 크기를 먼저 조정해봅시다.

codecademy 강의를 들었다면 한번쯤 봤을테지만, css 작업을 할 때 자주 사용되는 주요 속성들에 대해 다시 한 번 간략히 설명하겠습니다.

* position : 태그의 위치 및 태그 간의 관계 등을 설정
* display : 자식 태그들의 배열 속성을 설정 
* border : 태그의 테두리 두께 및 색상 등을 설정
* font-~ : size, color, weight 등으로 글꼴 관련 스타일 설정
* padding : 태그의 안쪽 여백을 설정
* margin : 태그의 바깥쪽 여백을 설정

(padding과 margin의 차이를 더 알고 싶다면?) `https://coding-factory.tistory.com/187`

첫 번째로 로고가 들어갈 div의 사이즈와 그 내부의 이미지의 크기를 조정해줍니다.

```css
#index.css

.logo {
    height: 46px;
    width: auto; /* 위에서 지정해준 높이에 맞게 넓이를 자동으로 맞추어주는 속성 */
    flex: 1 9999 0%; /* flex 속성에 대해서는 아래 css 이모저모 파트에서 자세하게 다룸 */
}

.logo_img {
    height: 100%; /* 해당 요소가 속한 div 의 height의 100% 크기로 높이를 설정함 */
    width: auto;
}
```
아래 코드를 적용해보면 인스타그램의 로고 크기가 알맞게 줄어든 것을 볼 수 있습니다!

다른 class의 div들도 같은 방법으로 꾸며주면 됩니다!

같은 방법으로 서치 박스가 들어갈 div의 크기와 서치 박스의 속성들도 작성해줍니다.
```css
#index.css

.search {
    height: 28px;
    width: 215px;
    margin: auto;
}

.search_box {
    height: 100%;
    width: 100%;
    background: #fafafa; /* 배경색 지정 */
    border: solid 1px #dbdbdb; /* 테두리의 패턴/ 굵기/ 색상 지정 */
    border-radius: 3px; /* 박스의 모서리 곡률 지정 */
    color: #999; /* 글씨체 색상 지정 */
    cursor: text;
    font-size: 14px; /* 글씨체 크기 지정 */
    font-weight: 300; /* 글씨체 굵기 지정 */
    text-align: center; /* 글 나열 방식 지정 */
}
```
마지막으로 헤더의 오른쪽에 위치하는 아이콘들의 크기를 조정해줍니다!

```css
#index.css

.button {
    height: 24px;
    margin-top: auto;
    margin-bottom: auto;
}

.icon {
    width: 22px;
    height: 22px;
    position: relative;
    margin-left: 15px;
    margin-right: 15px;
}
``` 
이렇게 해주면 아이콘들이 실제 인스타그램에서의 크기와 많이 유사해졌음을 확인할 수 있습니다!

하지만 여전히 header는 정렬이 되지 않아 어설픈 상태로 존재하고 있음을 확인할 수 있습니다. 

이 정렬을 예쁘게 해주기 위해서는 header의 item들을 감싸고 있는 header_inner div 과 button들에 flex라는 속성을 지정해주어야 합니다.

flex라는 속성은 css에서 매우 중요하지만, codecademy에서는 제대로 설명되어있지 않기 때문에, 이를 비롯해 꼭 짚고 넘어가면 좋을 중요한 개념들을 함께 배워봅시다!

## CSS 속성 이모저모
### Position : 개체 위치 설정

position 속성에는 아래의 값들을 사용할 수 있습니다.
* initial
* inherit
* static
* fixed
* relative
* absolute
* sticky

이 값 들중 initial 이나 inherit 은 다른 요소에서도 동일하게 적용되는 것들이니 따로 기록으로 남기지 않겠습니다. 또한 sticky 의 경우 아직 정식적으로 모든 브라우저가 지원하는 케이스가 아니니 이 또한 기록으로 남기지 않고, 나머지 4개( static | fixed | relative | absolute )에 대해서만 알아보겠습니다.

#### static
position 을 아무것도 지정하지 않으면 사용되는 기본 값입니다. position 속성을 static 으로 지정하면 위치가 지정된 것이 아니라 그냥 HTML 문서에 따라 위치가 정해졌다고 보면 됩니다. 기본 값이기 때문에 보통의 경우 잘 쓰이지 않는 값입니다.
````
.static {
    position: static;
}
````

#### fixed
position 을 fixed 로 지정하면 해당 요소의 위치를 사용자의 브라우저를 기준으로 설정할 수 있습니다. 스크롤을 내려도 항상 같은 곳에 위치하는 상단바, 하단바, 광고 등이 이 속성을 이용하는 것입니다.

이를 위해서는 top, bottom, left, right 등으로 위치를 지정하고 width 와 height 로 요소의 크기를 지정할 수 있습니다. 예를 들어 스크롤을 내려도 하단에 항상 고정되어 있는 하단바를 만들기 위해서는 아래와 같이 position 속성을 사용할 수 있습니다.
````
.footer-bar { 
    position:   fixed;
    left:       0;
    bottom:     0;
    width:      100%;
    height:     32px;
}
````
#### relative
position 을 relative 로 지정하면 해당 요소가 기본적으로 표시된 위치를 기준으로 새로운 위치를 지정 할 수 있습니다. 이 말을 다른 말로 하면 position 을 relative 로 지정하더라도 top 이나 left 등으로 새로운 위치를 지정하지 않는 이상 기본적으로 표시된 위치와 다르지 않음을 이야기 하는 것입니다.
````
.relative {
    position:   relative;
    left:       100px;
    top:        -100px;
}
````
#### absolute
position 을 absolute 로 지정하는 것은 fixed 와 비슷하지만 다릅니다. 무슨 말인고 하니 fixed 는 사용자의 브라우저를 기준으로 위치를 고정시키는 것이지만, absolute 는 해당 요소의 위치가 지정된 부모 요소를 기준으로해서 fixed 시키는 것과 같다고 생각하면 됩니다.

위치가 지정된 부모요소라는 것은 결국 position 속성이 static 이 아닌 다른 값으로 지정 되어야 함을 의미합니다.
````
.parent { 
    position:   relative;
}
.child { 
    position:   absolute;
    top:        0;
    left:       0;
    width:      100%;
    height:     100%;
}
````
> Position 그림으로 정리하기

![](https://miro.medium.com/max/1200/1*3nHXvVEEbQziTats5DlZOA.png)

### Display : 개체 위치 설정
Display 속성으로는 다양한 값들을 사용할 수 있지만, 가장 주요한 속성들은 아래의 값들이 있습니다.
* none
* block
* inline
* inline-block
* flex

#### none
Display 를 none 으로 지정하면 해당 요소가 보이지 않게됩니다. 아무 의미가 없어보일 수 있지만, 추후에 javascript를 이용하면 modal 버튼을 구현하는데 응용될 수도 있습니다. 

#### block
Display 를 block 으로 지정하면 요소를 block처럼 표시합니다. 따라서, 요소 앞 뒤로 줄바꿈됩니다.

#### inline
Display 를 inline 으로 지정하면 요소 앞뒤로 줄바꿈이 일어나지 않습니다.

#### inline-block
Display 를 inline-block 으로 기본적으로 inline 형태로 나열되지만(요소 앞뒤로 줄바꿈 X), 요소 각각은 block 처럼 표시됩니다.


> Display 그림으로 정리하기

![](https://i1.wp.com/www.tutorialbrain.com/wp-content/uploads/2019/06/CSS-Display.png?fit=474%2C379&ssl=1)

#### FLEX
Display 를 flex(flexible box)로 설정해두는 경우에는 다양한 변형이 가능해집니다. 그렇기에 내용이 많지만 css 작업을 할 때, 매우 중요한 개념이기 때문에 짚고 넘어가봅시다.

대부분 사이트는 전체 레이아웃이 수직 구성이며 ‘위-아래’로 스크롤 하여 사용합니다.

레이아웃을 구성할 때 가장 많이 사용하는 요소(Elements)들이 기본적으로 앞에서 설명한 블록(Block) 개념으로 표시되며 이는 뷰에 수직(위에서 아래로)으로 쌓이기 때문에 수직 구성은 상대적으로 쉽게 만들 수 있습니다.

하지만 수평(왼쪽에서 오른쪽으로) 구성의 경우는 상황이 조금 다릅니다.

그 이유는 수평 구조를 만드는 속성이 명확하지 않았기 때문입니다.

물론 <table> 태그나, css의 float 속성, display 속성 값을 inline-block으로 설정해두는 등의 방법을 사용하면, 수평적인 레이아웃을 만들어낼 수는 있지만 이러한 방법들은 다양한 문제(Clear, White space ..)를 가지고 있기 때문에, 수평 레이아웃 구성의 차선책 정도로 생각해주는 것이 좋습니다.

여기서 다른 부수적인 문제점들이 발생하지도 않으며 손쉽게 수평 구조 레이아웃을 구성할 수 있는 방법이 있는데, 그게 바로 flex를 이용한 방법입니다.

물론 flex라는 개념을 이용하면, 수평 구조 뿐만 아니라 수직 구조 레이아웃도 손쉽게 만들 수 있습니다.

Flex는 2개의 개념으로 나뉘는데, 첫 번째는 Container 두 번째는 Items 입니다.
위에서 살펴본 바와 같이 Container는 Items를 감싸는 부모 요소이며, 각 Item을 정렬하기 위해선 Container가 필수입니다.

<img width="885" alt="스크린샷 2020-03-06 오후 5 35 48" src="https://user-images.githubusercontent.com/48688233/76066597-42199d80-5fd1-11ea-93d2-c629e22a2ae5.png">

Container와 Items에 적용하는 속성이 구분되어 있다는 점을 유의해서 사용하면 됩니다.
자주 사용되는 속성들에 대해 정리한 내용은 다음과 같습니다.

- display : flex 개념 안의 다른 속성들을 사용하기 위해서는 Container의 display의 속성값을 flex 또는 inline-flex로 설정해두어야 합니다
- flex-direction: Container 내부에 item 들이 어느 방향으로 쌓일지를 결정해주는 속성입니다. (기본값: row)
- justify-content: 정렬 방법을 설정합니다(flex-start, flex-end, center 등등의 값이 있음)

위 3가지 속성은 모두 Container에 해당하는 요소에 적용해주면 되고, 보다 세밀한 조절이 필요한 경우에는 이외의 다른 속성들까지 이용하면 됩니다.

> flex는 CSS 속성 중에서도 가장 중요하지만 까다로운 개념입니다. 지금 이해가 되지 않아도 걱정하지 말아요! flex를 좀 더 익히고 싶은 8기분들은 귀여운 개구리 옮기기 게임으로 연습해보아요😊

[게임으로 연습하기](https://flexboxfroggy.com/#ko)

[flex에 대한 자세한 내용 참고하기](https://heropy.blog/2018/11/24/css-flexible-box/)

***
방금 배운 flex라는 속성을 이용해서 button, header와 header_inner div의 속성을 지정해주는 코드는 다음과 같습니다.

```css
#index.css

.button {
    display: flex; /* 추가 */
    flex-direction: row; /* 추가 : 정렬 방향이 row 형태로 되게 하는 속성 */
    flex: 1; /* 추가 : 컨텐츠들의 크기를 전체 div에 맞게 크기를 조절해주는 속성  */
    justify-content: flex-end; /* 추가 :  cotents들을 div 끝에 맞춰 정렬해주는 속성 */
    height: 24px;
    margin-top: auto;
    margin-bottom: auto;
}

.header {
    height: 77px; 
    width: 100%; /* 화면 넓이에 꽉 차게 하는 속성 */
    position: fixed; /*스크롤해도 항상 위에 고정시키는 속성 */
    top: 0; /*화면 가장 위에 위치시키는 속성 */
    z-index: 1; /* 배치 순서를 나타내는 속성, 숫자가 클 수록 앞에 보이게 됨 */
    background-color: white;
    border-bottom: 1px solid rgba(var(--b6a,219,219,219),1); /*1px은 테두리의 크기,solid는 테두리의 패턴,rgba~는 색상정보*/
}

.header_inner {
    max-width: 1010px;
    padding: 16px; 
    margin: auto;
    width: 100%;
    display: flex;
}
```
* **flex direction** : 정렬의 방향을 지정해줍니다. row, column, initial 등이 있습니다. > [직접 실험해보기](https://www.w3schools.com/cssref/playit.asp?filename=playcss_flex-direction&preval=row)

* **flex (값)** : Item의 너비(증가, 감소, 기본)를 설정하는 단축 속성입니다. > [직접 실험해보기](https://developer.mozilla.org/ko/docs/Web/CSS/flex)

* **justify-content** : div 내에 남는 공간이 있을때 content들을 어디 기준으로 정렬할까에 대한 속성입니다. > [직접 실험해보기](https://css-tricks.com/almanac/properties/j/justify-content/)


이렇게 하면 header 내부의 요소들이 알맞게 잘 정렬되는 것을 알 수 있습니다.

이제는 정말 인스타그램과 비교해도 비슷할 법한 정도로 헤더가 완성이 되었습니다.

## 폰트 적용하기

이제 마지막으로 instagram 과 좀 더 비슷하게 꾸며주기 위해서 글씨체를 바꿔보도록 하겠습니다.

우선 기본적으로 태그들에 들어가 있는 글씨체들을 지정해주겠습니다.

웹 상에서 보여지는 글씨체를 설정해주는 가장 쉽고 보편적인 방법은 구글 폰트 api를 사용하는 것 입니다.
(구글 폰트) `https://fonts.google.com/` 들어가기

<img width="1432" alt="스크린샷 2020-01-03 오전 2 24 04" src="https://user-images.githubusercontent.com/48688233/71681642-8f5e7080-2dd0-11ea-867c-088d7f7c66dc.png">

그림에 나와 있는 순서대로 원하는 글씨체를 선택한 뒤, 코드를 복사해 html의 head태그에 복사해줍니다.

```html
#index.html

<head>
  ...
  <link href="https://fonts.googleapis.com/css?family=Nanum+Gothic&display=swap&subset=korean" rel="stylesheet">
  ...
</head>
```

```css
#index.css

* {
    font-family: 'Nanum Gothic', sans-serif;
}
```
이렇게 하면 브라우저 상에 보이는 글꼴이 바뀐 것을 확인할 수 있습니다!


이제까지 배운 속성들을 이용해서 작성해둔 html 코드를 꾸며줄 css 코드를 완성한 예시는 아래와 같습니다.
```css
#index.css
* {
    font-family: 'Nanum Gothic', sans-serif;
    margin: 0;
    padding: 0;
}

.header {
    height: 77px; 
    width: 100%; /* 화면 넓이에 꽉 차게 하는 속성 */
    position: fixed; /*스크롤해도 항상 위에 고정시키는 속성 */
    top: 0; /*화면 가장 위에 위치시키는 속성 */
    z-index: 1; /* 배치 순서를 나타내는 속성, 숫자가 클 수록 앞에 보이게 됨 */
    background-color: white;
    border-bottom: 1px solid rgba(var(--b6a,219,219,219),1);
}

.header_inner {
    max-width: 1010px;
    padding: 16px; 
    margin: auto;
    width: 100%;
    display: flex;
}

.logo {
    height: 46px;
    width: auto;
    flex: 1 9999 0%;
}

.logo_img {
    height: 100%;
    width: auto;
}

.search {
    height: 28px;
    width: 215px;
    margin: auto;
}

.search_box {
    height: 100%;
    width: 100%;
    background: #fafafa;
    border: solid 1px #dbdbdb;
    border-radius: 3px;
    color: #999;
    cursor: text;
    font-size: 14px;
    font-weight: 300;
    text-align: center;
}

.button {
    display: flex; 
    flex-direction: row;
    flex: 1;
    justify-content: flex-end; 
    height: 24px;
    margin-top: auto;
    margin-bottom: auto;
}

.icon {
    width: 22px;
    height: 22px;
    position: relative;
    margin-left: 15px;
    margin-right: 15px;
}
```

이렇게 하면 instagram 페이지의 html , css 작업이 완성되었습니다!

같은 방법으로 feed 부분에 해당되는 html 코드를 추가하고 css 작업을 진행해주면 인스타그램 클론 코딩을 완성할 수 있습니다!

***
## 2주차 과제 안내

**1. 개인과제**

아래 이미지를 참고해서 오늘 만든 header 아래에 instagram 의 feed 부분에 해당하는 html, css 코드를 추가한 뒤, 깃헙에 푸쉬하기!

<img width="1000" alt="개인과제.png" src="https://github.com/yeonnseok/prep-snulion8th/blob/sumin/%E1%84%80%E1%85%A2%E1%84%8B%E1%85%B5%E1%86%AB%E1%84%80%E1%85%AA%E1%84%8C%E1%85%A6.png">


**2. 팀별과제**

2주 휴식기간 동안 html, css 마스터가 되어 볼까요?😊

인스타그램 클론 코딩을 한 경험을 바탕으로 인프런 사이트의 메인 페이지를 팀원들과 같이 만들어보아요.
에어비앤비 사이트 바로가기 > https://www.airbnb.co.kr/

에어비앤비의 메인페이지와 숙소를 검색했을 때 나오는 숙소리스트 화면을 팀원들과 협업해서 만들어보아요! 아래 이미지를 참고해서 팀원들과 파트를 나누고 레포지토리를 만들어서 협업해봅시다.

**메인뷰_1**

<img alt="클로닝과제1.png" src="https://github.com/yeonnseok/prep-snulion8th/blob/sumin/%E1%84%8B%E1%85%A6%E1%84%8B%E1%85%A5%E1%84%87%E1%85%B5%E1%84%8B%E1%85%A2%E1%86%AB%E1%84%87%E1%85%B51.png">

***

**메인뷰_2**

<img alt="클로닝과제2.png" src="https://github.com/yeonnseok/prep-snulion8th/blob/sumin/%E1%84%8B%E1%85%A6%E1%84%8B%E1%85%A5%E1%84%87%E1%85%B5%E1%84%8B%E1%85%A2%E1%86%AB%E1%84%87%E1%85%B52.png">

***

**메인뷰_3**

<img alt="클로닝과제3.png" src="https://github.com/yeonnseok/prep-snulion8th/blob/sumin/%E1%84%8B%E1%85%A6%E1%84%8B%E1%85%A5%E1%84%87%E1%85%B5%E1%84%8B%E1%85%A2%E1%86%AB%E1%84%87%E1%85%B53.png">

***

**숙소리스트뷰_1**

<img alt="클로닝과제4.png" src="https://github.com/yeonnseok/prep-snulion8th/blob/sumin/%E1%84%8B%E1%85%A6%E1%84%8B%E1%85%A5%E1%84%87%E1%85%B5%E1%84%8B%E1%85%A2%E1%86%AB%E1%84%87%E1%85%B54.png">
