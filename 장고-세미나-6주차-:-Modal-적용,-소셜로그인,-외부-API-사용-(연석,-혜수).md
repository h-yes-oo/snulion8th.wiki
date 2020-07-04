

이번주 세미나는 Modal을 이용해서 정보를 입력할 때 새로운 페이지로 이동하지 않도록 꾸며 보겠습니다.
지난 세미나에 이어서 공통 프로젝트를 클론받아 세미나를 이어가겠습니다.

오늘 세미나는 다음 순으로 진행됩니다.
#### 1. 모달을 이용해서 ajax 요청 보내기 (feed 생성, 회원가입, 로그인)
#### 2. 소셜로그인(네이버)
#### 3. 네이버 지도 API 사용하기
<details>
<summary>지난 세미나 내용</summary>

![](https://github.com/demun/FrontEndStudy/raw/master/document/Javascript/images/seongeun_01.jpg)

- **동기 처리 모델 (synchronouse processing model)** 의 경우, <br />
  브라우저가 요청에 대한 응답이 돌아올 때까지 기다려주는 방식입니다. 커피가 나올 때까지 손님과 종업원이 함께 기다리는 경우죠.
- **비동기 처리 모델 (asynchronouse processing model)** 의 경우, <br />
  브라우저가 서버에 데이터를 요청하면, 작업이 완료되는 것을 기다리지 않고 나머지 페이지를 계속해서 로드하고 사용자와의 상호작용을 처리합니다. 커피를 주문하면 진동벨을 받는 경우입니다. 이 경우 종업원은 다른 손님의 주문을 계속 받고, 손님은 하던 일을 하면 됩니다.

비동기 통신에서는 먼저 보낸 요청이라고 먼저 응답을 받는 것은 아닙니다. 이렇게 응답 간에 순서는 상관이 없을 수 있지만, 한 요청과 응답의 관점에서 본다면 분명 순서가 있습니다.<br />
예를 들면 카페에서 진동벨이 울려야 음료를 받을 수 있는 것처럼 말이죠. 그리고 이 진동벨의 역할을 해주는 것이 바로 Callback function입니다.<br />
jQuery를 사용하면서 이미 우리는 Callback function을 사용했습니다. Eventhandler를 보면

```javascript
var callback_fn = function () {
  // Execute code here when .example-class is clicked
}
$('.example-class').on('click', callback_fn)

// es5
$('.example-class').on('click', function () {
    // Execute code here when .example-class is clicked
});

//es6
$('.example-class').on('click', () => {
    // Execute code here when .example-class is clicked
});
```
</details>

---
## 1. 모달을 이용해서 Ajax 사용하기
<img width="600" src="https://user-images.githubusercontent.com/42382027/86462880-5f842b80-bd67-11ea-983c-d2d2c6dc2b6e.png">

어떤 페이지가 더 사용하기 편할까요? 당연히 모달을 사용하는게 훨씬 편하겠죠?
우리도 피드를 생성하거나, 로그인할 때 새로운 html로 이동하지 않고, 모달을 이용해서 바로 폼 입력을 할 수 있도록 만들어보겠습니다.

Modal 템플릿을 직접 작성하면 당연히 좋겠지만, 많은 시간과 노가다가 들어갈 것이기 때문에 시간이 소중한 저희는 일전에도 소개해드린 적이 있는 부트스트랩의 모달 템플릿을 사용하겠습니다.
먼저 부트스트랩을 사용하기 위해서 cdn을 복사해서 base.html의 head부분에 추가해줍니다.

```diff
// base.html

  <head>
    <meta charset="utf-8">
    <title>snulion</title>
    <link  rel="stylesheet"  href="{% static 'feedpage/style.css' %}" />
    <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
    <link rel="stylesheet" href="https://code.getmdl.io/1.3.0/material.indigo-pink.min.css">
    <link rel="stylesheet" href="https://code.getmdl.io/1.3.0/material.orange-amber.min.css" />
+   <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">
    <script src="https://code.jquery.com/jquery-3.5.1.min.js" integrity="sha256-9/aliU8dGd2tb6OSsuzixeV4y/faTqgFtohetphbbj0=" crossorigin="anonymous"></script>
+   <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
    <script defer src="https://code.getmdl.io/1.3.0/material.min.js"></script>
  </head>
...
```
> bootstrap script cdn은 jquery cdn 밑에 추가해줘야 합니다!

먼저 [Modal - Bootstrap](https://getbootstrap.com/docs/4.0/components/modal/#varying-modal-content)사이트에 들어가서 다음 코드를 복사하여 base.html의 body태그가 끝나기 전의 위치에 붙여넣어 줍니다.

``` html
// base.html
...
</main>
<div class="modal fade" id="exampleModal" tabindex="-1" role="dialog" aria-labelledby="exampleModalLabel" aria-hidden="true">
  <div class="modal-dialog" role="document">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title" id="exampleModalLabel">New message</h5>
        <button type="button" class="close" data-dismiss="modal" aria-label="Close">
          <span aria-hidden="true">&times;</span>
        </button>
      </div>
      <div class="modal-body">
        <form>
          <div class="form-group">
            <label for="recipient-name" class="col-form-label">Recipient:</label>
            <input type="text" class="form-control" id="recipient-name">
          </div>
          <div class="form-group">
            <label for="message-text" class="col-form-label">Message:</label>
            <textarea class="form-control" id="message-text"></textarea>
          </div>
        </form>
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" data-dismiss="modal">Close</button>
        <button type="button" class="btn btn-primary">Send message</button>
      </div>
    </div>
  </div>
</div>
</body>
...

```
> 참고로 모달의 옵션 기능이 정상적으로 동작하기 위해서는 가장 상위 엘리먼트에 위치하여야 합니다. body 태그가 끝나기 전에 붙여주는게 best practice라고 합니다.
>
> <img width="729" alt="Screen Shot 2020-06-30 at 10 32 27 AM" src="https://user-images.githubusercontent.com/42382027/86321820-b3faae80-bc74-11ea-880f-9245053f4ca6.png">


이제 모달 창을 클릭으로 토글할 수 있는 버튼을 만들어야겠죠. 먼저 현재 new.html로 이동하고 있는 feed생성 버튼을 찾아야합니다.

``` html
<!-- create new feed button -->
...
// index.html

<a href="/feeds/new" class="mdl-button mdl-js-button mdl-button--fab mdl-js-ripple-effect mdl-button--colored">
  <i class="material-icons">add</i>
</a>
...
```

현재는 a 태그를 이용해서 새로운 Feed를 생성할 수 있는 입력폼이 정의된 new.html로 이동하고 있군요. 위 코드 자리에 모달을 띄울 수 있는 버튼 엘리먼트로 교체해줍니다.

``` html
<!-- create feed modal button -->

<button type="button" data-toggle="modal" data-target="#createModal" class="mdl-button mdl-js-button mdl-button--fab mdl-js-ripple-effect mdl-button--colored">
  <i class="material-icons">add</i>
</button>
```

위 버튼과 같이 모달의 버튼의 속성을 설정합니다. **`data-toggle="modal"`**, **`data-target="#createModal"`** 로 모달 엘리먼드를 연결시켜 주면 됩니다.

이제 우리가 복사해 온 모달 엘리먼트의 이름을 위에서 정의한 속성의 data-target 이름과 똑같이 맞춰줍니다.

``` diff
// base.html  
....

+   <div class="modal fade" id="createModal" tabindex="-1" role="dialog" aria-labelledby="createModalLabel" aria-hidden="true">  //** id, labelledby 수정
      <div class="modal-dialog" role="document">
        <div class="modal-content">
          <div class="modal-header">
+           <h5 class="modal-title" id="createModalLabel">New Feed</h5>   //** createModalLabel 수정
            <button type="button" class="close" data-dismiss="modal" aria-label="Close">
              <span aria-hidden="true">&times;</span>
            </button>
           </div>
          
         ....   
```

이제 아까 만들어놓은 버튼을 클릭해보면 부트스트랩에 정의된 css에 의해 예쁜 모달이 뜨는 것을 볼 수 있습니다. esc나 배경을 눌렀을 때 모달이 사라지는지도 확인해봅시다!

정상적으로 동작한다면, 이제 우리가 생성할 피드에 맞게 모달 폼 내용을 커스텀하고 Ajax를 사용해서 실제로 Feed를 추가해보겠습니다. 먼저 아까 작성한 base.html의 모달 엘리먼트로 돌아가서 폼 내용을 수정봅시다.

``` html
// base.html

...

    <div class="modal fade" id="createModal" tabindex="-1" role="dialog" aria-labelledby="createModalLabel" aria-hidden="true">
      <div class="modal-dialog" role="document">
        <div class="modal-content">
          <div class="modal-header">
            <h5 class="modal-title" id="createModalLabel">새로운 피드 생성하기</h5>    //** Modal 헤더 내용 수정
            <button type="button" class="close" data-dismiss="modal" aria-label="Close">
              <span aria-hidden="true">&times;</span>
            </button>
          </div>
          <div class="modal-body">
            <form id='feed-create' data-csrfmiddlewaretoken="{{ csrf_token }}">  //** form태그에 id와 datascrfmiddlewaretoken을 추가
              <div class="form-group">                                           //** Recipient를 모두 title로 변경하고, input 태그에 name속성 추가
                <label for="title" class="col-form-label">Title</label>
                <input type="text" name="title" class="form-control" id="title">
              </div>
              <div class="form-group">                                           //** Message 모두 content로 변경하고, input 태그에 name속성 추가
                <label for="content" class="col-form-label">Content</label>
                <textarea class="form-control" name="content" id="content"></textarea>
              </div>

              <!-- Modal footer를 form 태그 안으로 이동 -->
              <div class="modal-footer">
                <button type="button" class="btn btn-secondary" data-dismiss="modal">취소</button> //** 버튼내용 수정
                <button type="submit" class="btn btn-primary">만들기</button>                      //** 버튼내용 수정
              </div>
              <!-- 여기까지 -->
            </form>
          </div>
        </div>
      </div>
    </div>
...
```
이렇게 모달의 내용을 수정하면 버튼을 눌렀을 때 우리가 원하는 대로 폼의 내용이 변경된 것을 확인할 수 있습니다.

<img src="https://user-images.githubusercontent.com/42382027/86465803-54cc9500-bd6d-11ea-8a7a-338436e9f4cd.png" width="550">


이렇게 나오면 성공입니다. 현재는 제목과 내용을 입력하고, 만들기 버튼을 누르면 새로고침이 되지만 실제론 아무일도 일어나지 않습니다. 

아직 모달안에 정의된 form과 submit 버튼에 아무런 액션을 바인딩해주지 않았기 때문이죠. 그럼 이제 Ajax를 사용해서 액션을 걸어보겠습니다.

myjs.js는 지난 세미나 코드 내용이 많으니 새로운 js 파일에 작성하겠습니다. 같은 위치에 modal.js 파일을 생성하고, base.html에 import해줍니다.

``` diff
  </div>
+ <script src="{% static 'feedpage/modal.js' %}"></script>
  <script src="{% static 'feedpage/myjs.js' %}"></script>
  </body>
</html>
```

form의 id를 '`#feed-create`'으로 정의했으니 해당 id를 가지고 js 파일에서 dom을 정의하고 만들고 이벤트와 빈 콜백함수까지 만들면 다음과 같은 형태가 됩니다.


``` jsx
// modal.js

$('#feed-create').submit((e) => {
    // ...
    // 콜백함수 내용!!
  	// ...
})
```

우리는 제출버튼을 누르면 실제로 feed를 만드는 API를 호출해야하기 때문에 콜백함수에 Ajax를 추가해줘야합니다. 다음과 같이 콜백함수를 채워보겠습니다.

``` jsx
$('#feed-create').submit((event) => {
  event.preventDefault() 
  
  $.ajax({
    url: '/feeds/',  // feed create을 POST 받는 url과, view함수는 "/feeds/"였습니다. 
    method: 'POST',
    data: {  // 요청(request)로 함께 보낼 데이터 정의
      title: $(`input#title`).val(),
      content: $(`textarea#content-text`).val(),
      csrfmiddlewaretoken: $(event.currentTarget).data('csrfmiddlewaretoken')   // 장고 security와 관련해서 아무나 feed를 생성하지 못하도록 form 액션을 할 때는, csrf_token이 필요
    },
    dataType: "json",  // json => "javascript object notation"
    success(response) {
      console.log(response)
      window.location.href = '/feeds/'   //** redirect
    },
    error(response, status, error) {
      console.log(response, status, error);
    }
  })
})
```

> e.preventDefault()를 넣는 이유는 html 태그의 기본 이벤트 동작을 막기 위해서 인데요. form태그는 기본동작이 submit을 했을 때 바로 새로고침이 되어 오류가 생깁니다.
>
> 따라서 e.preventDefault()를 적어주면 코드로 직접 작성한 방식대로만 안전하게 이벤트를 컨트롤할 수 있습니다.

여기 까지 코드를 작성하고 다시 한번 모달을 띄워서 form에 내용을 채우고 만들기 버튼을 눌러보겠습니다.

<img src="https://user-images.githubusercontent.com/42382027/86466896-72026300-bd6f-11ea-92cf-41b9be708771.png" width="650">

만들기 버튼을 눌렀을 때 모달이 꺼지면서 자동으로 feed 페이지로 리다이렉트가 되네요. 정상적으로 index.html에 방금 만든 피드가 추가된 것을 확인할 수 있습니다.! 

지난 세미나에서 적용했던 Comment 처럼 리다이렉트나 새로고침 없이도 feed가 추가되도록 할 수 있지만, 보통 모달을 닫을 때 리다이렉트 되는 것은 사용자 입장에서 크게 거부감이 없습니다. 또한 Comment처럼 할려면 (str 변수에 html 내용을 바인딩해주었던 것 처럼) template 리터럴을 따로 정의해서 import 해주어야 하는데, 이 부분은 현재 코드에서는 피드 한 개에 정의된 코드의 양이 많아 수정이 복잡해지기 때문에 리다이렉트 방식으로 간단히 넘어가도록 하겠습니다.

그러고 보니 모달의 길이가 길어서 현재 base.html의 길이도 함께 길어져버렸네요. 모달부분을 html로 추출하고, import 하는방식으로 수정하겠습니다.

``` html
  <div class="modal fade" id="createModal" tabindex="-1" role="dialog" aria-labelledby="createModalLabel" aria-hidden="true">
    <div class="modal-dialog" role="document">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title" id="createModalLabel">새로운 피드 생성하기</h5>   
          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>
        <div class="modal-body">
          <form id='feed-create' data-csrfmiddlewaretoken="{{ csrf_token }}">  
            <div class="form-group">                                          
              <label for="title" class="col-form-label">Title</label>
              <input type="text" name="title" class="form-control" id="title">
            </div>
            <div class="form-group">                                         
              <label for="content" class="col-form-label">Content</label>
              <textarea class="form-control" name="content" id="content"></textarea>
            </div>

            <!-- Modal footer를 form 태그 안으로 이동 -->
            <div class="modal-footer">
              <button type="button" class="btn btn-secondary" data-dismiss="modal">취소</button> 
              <button type="submit" class="btn btn-primary">만들기</button>                      
            </div>
            <!-- 여기까지 -->
          </form>
        </div>
      </div>
    </div>
  </div>
```
new.html안의 내용을 모달 내용으로 변경하고, base.html body 태그 부분에는 아래 include를 넣어줍니다.
``` diff
// base.html
...
+ {% include 'feedpage/new.html' %}
  <script src="{% static 'feedpage/modal.js' %}"></script>
  <script src="{% static 'feedpage/myjs.js' %}"></script>
  </body>
</html>
```
> 201 코드 확인

여전히 정상적으로 동작하네요 :)

<details>
<summary>TDD로 FEED 수정하기</summary>
 <img src="https://user-images.githubusercontent.com/42382027/86503973-699d3d00-bdee-11ea-8eb5-691824e05c62.png" width="800">

``` python
from django.test import TestCase
from django.test import Client
from .models import Feed
import json

class FeedTest(TestCase):

    def test_update(self):
        feed = Feed.objects.create(title="test_title", content="test_content")

        feed.update_feed("changed_title", "changed_content")
        
        assert feed.title is "changed_title"
        assert feed.content is "changed_content"
```
feedpage/test.py에 위 코드를 작성하고 `python manage.py test`를 실행해보면 테스트가 실패합니다.
이 테스트를 통과하도록 model 또는 view에 로직을 추가해주겠습니다.

간단하게 models.py에 update_feed 함수를 추가해보겠습니다.
``` python 
class Feed(models.Model):
 ...

    def update_feed(self, title, content):
        self.title = title
        self.content = content
...

```

이 다음 다시 테스트를 실행시켜보면 테스트가 성공합니다. 
이런 방식으로 우리가 원하는 input/output을 정해놓고 실패하는 테스트를 먼저 작성한 뒤, 이 테스트가 성공하도록 main로직을 리팩토링하는 것을 TDD라고 합니다.

TDD는 현업에서도 많이 사용되고 있는 추세이니 관심있는 사람은 django 공식문서를 참고해보세요
[testing tool](https://docs.djangoproject.com/en/3.0/topics/testing/tools/)
</details>
모달을 몇 개 더 사용해보죠.
현재는 회원가입/로그인 기능도 별도의 페이지로 이동하여 폼을 입력하고 있네요.

회원가입/로그인 기능도 모달을 띄워 간편하게 회원가입/로그인할 수 있도록 코드를 적용해보겠습니다.

먼저 회원가입/로그인 페이지로 이동하는 버튼에 클릭 시 모달을 띄울 수 있도록 <nav> 부분을 변경해보겠습니다.

```html
// base.html
...
        <nav class="mdl-navigation mdl-layout--large-screen-only">
          {% if user.is_authenticated %}  
            {{ user.username }}님, 안녕하세요
            <br>
            학교: {{ user.profile.college }}
            <br>
            전공: {{ user.profile.major }}
            <br>
            <div style="text-align: right">                
              내가 좋아한 글 : {{ user.like_feeds.count }}개    
            </div>
-           <a href="{% url 'logout'%}?next={{request.path}}">로그아웃</a>
+           <a href="#logoutModal" data-toggle="modal">로그아웃</a> 
          {% else %}
-         <a href="{% url 'signup' %}"> 회원가입 </a>
-         <a href="{% url 'login'%}?next={{request.path}}"> 로그인 </a>
+         <a href="#signupModal" data-toggle="modal">회원가입</a>
+         <a href="#loginModal" data-toggle="modal">로그인</a>
          {% endif %}
        </nav>
...
```

new.html을 만들었던 것처럼, signup.html, login.html, logout.html을 만들어주겠습니다.
위치는 `accounts/template/account/~~* `이 위치입니다.

``` html
// account/signup.html

<div class="modal fade" id="signupModal" tabindex="-1" role="dialog" aria-labelledby="myModalLabel" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-header text-center">
            <h4 class="modal-title">회원 가입</h4>
            <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                <span aria-hidden="true">&times;</span>
            </button>
            </div>
            <div class="modal-body mx-3">
            <form id="signup-form" method="post" data-csrfmiddlewaretoken="{{ csrf_token }}">
                {% csrf_token %}
                <div class="form-group">
                <label for="username" class="col-form-label">사용자 이름</label> 
                <input type="text" class="form-control" name="username" id="username" required="required">		
                </div>
                <div class="form-group">
                    <i class="fas fa-envelope prefix grey-text"></i>
                    <label for="email" class="col-form-label">이메일</label>
                    <input type="email" id="email" class="form-control validate">            
                </div>
                <div class="form-group">
                <label for="password1" class="col-form-label">비밀 번호</label>
                <input type="password" class="form-control" name="password1" id="password1" required="required">	
                </div>
                <div class="form-group">
                <label for="password2" class="col-form-label">비밀 번호 확인</label>
                <input type="password" class="form-control" name="password2" id="password2" required="required">	
                </div>   
                <div class="form-group">
                <label for="college" class="col-form-label">학교</label>
                <input type="text" class="form-control" name="college" id="college">	
                </div>     
                <div class="form-group">
                <label for="major" class="col-form-label">전공</label>
                <input type="text" class="form-control" name="major" id="major">	
                </div>                
                <div class="form-group">
                <button type="submit" class="btn btn-warning btn-lg btn-block login-btn">가입하기</button>
                </div>
            </form>
            </div>
        </div>
    </div>
</div>
```

``` html
// account/login.html
<div id="loginModal" class="modal fade">
    <div class="modal-dialog modal-login">
      <div class="modal-content">
        <div class="modal-header text-center">				
          <h4 class="modal-title">로그인</h4>	
            <button type="button" class="close" data-dismiss="modal" aria-hidden="true">&times;</button>
        </div>
        <div class="modal-body">
          <form id="login-form" method="post" data-csrfmiddlewaretoken="{{ csrf_token }}">
            {% csrf_token %}
            <div class="form-group">
              <label for="login-username" class="col-form-label">사용자 이름</label> 
              <input type="text" class="form-control" name="login-username" id="login-username" placeholder="Username" required="required">		
            </div>
            <div class="form-group">
              <label for="password" class="col-form-label">비밀 번호</label> 
              <input type="password" class="form-control" name="password" id="password" placeholder="Password" required="required">	
            </div>        
            <div class="form-group">
              <button type="submit" class="btn btn-warning btn-lg btn-block login-btn">로그인 하기</button>
            </div>
          </form>
        </div>
      </div>
    </div>
</div>    
```

``` html
// account/logout.html
<div class="modal" id="logoutModal" tabindex="-1" role="dialog">
    <div class="modal-dialog" role="document">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">로그아웃</h5>
          <button type="button" class="close" data-dismiss="modal" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>
        <form method="POST" action="{% url 'account_logout' %}">
            {% csrf_token %}
            <div class="modal-body">
            <p>정말 로그아웃 하시겠습니까?</p>
            </div>
            <div class="modal-footer">
            <button type="submit" id="logout-button" class="btn btn-primary">로그아웃</button>
            <button type="button" class="btn btn-secondary" data-dismiss="modal">취소</button>
            </div>
        </form>
      </div>
    </div>
</div>
```

base.html에도 위 html 모달내용을 import 할 수 있도록 include를 작성해줍니다.
``` diff
   {% include 'feedpage/new.html' %}
+  {% include 'account/signup.html' %}
+  {% include 'account/login.html' %}
+  {% include 'account/logout.html' %}
   <script src="{% static 'feedpage/modal.js' %}"></script> 
   <script src="{% static 'feedpage/myjs.js' %}"></script>
   </body>
</html>
```

다시 페이지로 돌아가보면 다음과 같은 오류가 뜰겁니다.
#### 에러 페이지!!
<img src="https://user-images.githubusercontent.com/42382027/86468773-1639d900-bd73-11ea-8b3b-dfe7f3d3d253.png" width="660">

이는 우리가 allauth 패키지를 쓰고 있는데 아직 allauth를 사용하지 않고 있기 때문입니다. 다음 파트인 소셜 로그인에서도 필요한 내용이지만, 미리 설치하고 이 오류를 해결해보겠습니다.

```bash
$ python manage.py shell
> pip install django-allauth
```

설치가 다 되면, seminar/settings.py에서 소셜 로그인을 위한 설정을 추가합니다.

```diff
#settings.py
...

 INSTALLED_APPS = [
     'django.contrib.admin',
     'django.contrib.auth',
+    'django.contrib.sites',
     'django.contrib.contenttypes',
     'django.contrib.sessions',
     'django.contrib.messages',
     'django.contrib.staticfiles',
     'feedpage.apps.FeedpageConfig',
     'accounts.apps.AccountsConfig',
     'sass_processor',

+    #allauth
+    'allauth',
+    'allauth.account',
+    'allauth.socialaccount',
 ]

...

  LOGIN_REDIRECT_URL = "/feeds/"

  SASS_PROCESSOR_ENABLED =  True
  SASS_PROCESSOR_ROOT =  os.path.join(BASE_DIR, 'feedpage', 'static')


+ AUTHENTICATION_BACKENDS = (
+     'django.contrib.auth.backends.ModelBackend',
+     'allauth.account.auth_backends.AuthenticationBackend',
+ )

+ SITE_ID = 1

+ ACCOUNT_LOGOUT_ON_GET = True 
```

다음으로, urls.py에서 allauth를 include하는 url을 추가합니다.

```diff
#urls.py

 from django.contrib import admin
 from django.urls import path
 from django.conf.urls import include
 import feedpage.views
 import accounts.views
 from django.conf import settings
 from django.conf.urls.static import static


  ...
 urlpatterns = [
    path('admin/', admin.site.urls),
    path('',feedpage.views.index, name='index'),
    path('feeds/',include('feedpage.urls')),
-   path('accounts/signup/', accounts.views.signup, name='signup'),
+   path('accounts/signup/', accounts.views.signup, name='account_signup'),
-   path('accounts/', include('django.contribe.auth.urls')),
+   path('accounts/', include('allauth.urls')),
    path('accounts/mypage/', accounts.views.mypage, name='mypage'),
    path('accounts/<int:pk>/follow/', accounts.views.follow_manager, name='follow'),
 ] + static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)
...
```

변경 사항을 migrate 해줍니다.

아직도 로그인 회원 가입이 안되는군요. 

modal.js에 ajax 코드를 적어보겠습니다.
``` jsx
...

$('#signup-form').submit((event) => {
    event.preventDefault()
    $.ajax({
        url: '/accounts/signup/',
        method: 'POST',
        dataType: 'json',
        data: {
            csrfmiddlewaretoken: $(event.currentTarget).data('csrfmiddlewaretoken'),
            username: $(`input#username`).val(),
            email: $(`input#email`).val(),
            password1: $(`input#password1`).val(),
            password2: $(`input#password2`).val(),
            college: $(`input#college`).val(),
            major: $(`input#major`).val()
        },
        success(response) {
            console.log(response)
            window.location.href='/feeds/'
        },
        error(response, status, error) {
            console.log(response, status, error)
        }
    })

    
})


$('#login-form').submit((event) => {
    event.preventDefault()
    $.ajax({
        url: '/accounts/login/?next{{request.path}}',
        method: 'POST',
        data: {
            login: $(`input#login-username`).val(),
            password: $(`input#password`).val(),
            csrfmiddlewaretoken: $(event.currentTarget).data('csrfmiddlewaretoken')
        },
        dataType: "json",
        success(res) {
            console.log(res)
            window.location.href='/feeds/'
        },
        error(response, status, error) {
            console.log(response, status, error)
        }
    })
})

``` 

``` diff
// accounts/views.py

from django.shortcuts import render, redirect
from django.contrib.auth.models import User
from .models import Profile, Follow
+ from django.contrib.auth import login as django_login
+ from django.contrib.auth import authenticate as django_authenticate
+ from django.http import JsonResponse


+ def signup(request):
+    if request.method == "POST":
+        username = request.POST["username"]
+        email = request.POST["email"]
+        password = request.POST["password1"]
+        college = request.POST["college"]
+        major = request.POST["major"]

+        user = User.objects.create_user(username=username, email=email, password=password)
+        user.profile.college = college
+        user.profile.major = major
+        user.save()

+        login_user = django_authenticate(username=username, password=password)
+        django_login(request, login_user)
+        return JsonResponse({"response": "signup success"})

- def signup(request):
-     if request.method  == 'POST':
-         if request.POST['password1'] == request.POST['password2']:
-             user = User.objects.create_user(username=request.POST['username'], password=request.POST['password1'])
-             user.profile.college = request.POST['college']
-             user.profile.major = request.POST['major']
-             auth.login(request, user)
-             return redirect('/feeds/')
-     return render(request, 'accounts/signup.html')

...
```

여기까지하면 될 것같지만 회원가입이 정상적으로 되지 않을 수도 있습니다. 콘솔 창을 보면 Internal Server Error가 뜨면서 말이죠

<img src="https://user-images.githubusercontent.com/42382027/86500609-4ca44200-bdcd-11ea-98f0-7fdb7b3a36d9.png" width="600">

이는 allauth가 회원가입할 때 SMTP를 이용해서 유저의 이메일 주소로 메일을 보내는 시도를 하기 때문입니다. 이를 위해서는 settings.py에 다음을 추가해줍니다.

``` diff
// settings.py
+ EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
```

이렇게 해주고 다시 회원가입, 로그인을 해봅시다. 

#### 회원가입 모달
<img src="https://user-images.githubusercontent.com/42382027/86500917-93933700-bdcf-11ea-8ec0-6e953b97240d.png" width="600">

#### 회원가입 자동 로그인
<img src="https://user-images.githubusercontent.com/42382027/86500928-ad347e80-bdcf-11ea-9fef-a63472d46991.png" width="400">

정상적으로 동작하네요 ~

여기 까지 모달을 사용하여 페이지 이동없이 폼 처리하기를 마무리하겠습니다.

이제 소셜로그인 파트로 넘어가봅시다.


---


## 2. 소셜로그인

우리가 사용하는 많은 사이트들에서 구글,네이버 등을 이용한 소셜 로그인을 지원합니다. 우리의 Feedpage에서도 소셜로그인 사용이 가능하도록 구현해봅시다 :-)

소셜로그인은 allauth라는 장고 패키지를 사용합니다.


### django-allauth 설치 & 소셜로그인 구현을 위한 준비 

이제 admin 페이지에서 소셜로그인을 추가해 줄 차례입니다.
admin 페이지에 접속하기 전에, 쉘에서 superuser를 만들어줍니다.

```bash
$ python manage.py createsuperuser
```

이제 서버를 켜고, localhost:8000/admin 으로 접속하고, superuser로 로그인합니다.

<img width="900" alt="스크린샷 2020-07-02 오후 4 24 05(2)" src="https://user-images.githubusercontent.com/43427306/86428045-c7fee880-bd26-11ea-92a1-6ebb6d9afd06.png">

네 번째, 사이트들에 들어갑니다. 현재는 example.com 이라고 되어있는 주소를 **127.0.0.1:8000** 로 변경해줍니다.

<img width="900" alt="스크린샷 2020-07-02 오후 4 25 16" src="https://user-images.githubusercontent.com/43427306/86428122-fd0b3b00-bd26-11ea-8fb1-ac2e72e6d59b.png">


### 구글 계정으로 로그인하기 구현

이제 소셜 로그인을 구현할 준비가 되었습니다. 

allauth 패키지에서는 google, naver 등의 소셜 계정을 이용한 로그인을 provider라는 이름으로 제공합니다. settings.py에 provider로 google을 추가합니다.

```diff
#seminar/settings.py

...

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.sites',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'feedpage.apps.FeedpageConfig',
    'accounts.apps.AccountsConfig',
    'sass_processor',

    #allauth
    'allauth',
    'allauth.account',
    'allauth.socialaccount',

+   #provider
+   'allauth.socialaccount.providers.google',

]

...

```

이제 google의 개발자 페이지로 접속하여 client ID와 secret key 등을 얻어옵니다.

http://console.developers.google.com 에 접속한 후, 원하는 이름으로 새 프로젝트를 생성합니다. 

<img width="900" alt="스크린샷 2020-07-03 오후 12 23 17" src="https://user-images.githubusercontent.com/43427306/86428542-fb8e4280-bd27-11ea-8735-c93c47c7fb2f.png">

프로젝트가 생성되면, 좌측 메뉴에 사용자 인증정보를 클릭한 후, OAuth 클라이언트 ID를 클릭합니다. 

<img width="900" alt="스크린샷 2020-07-02 오후 4 29 06" src="https://user-images.githubusercontent.com/43427306/86428659-44de9200-bd28-11ea-8077-a8ec22732dd0.png">

동의 화면 구성을 클릭합니다.

<img width="900" alt="스크린샷 2020-07-02 오후 4 29 15" src="https://user-images.githubusercontent.com/43427306/86428757-7e170200-bd28-11ea-9587-81e967ee120f.png">

내부와 외부 중 외부를 선택한 후,

<img width="900" alt="스크린샷 2020-07-02 오후 9 47 17" src="https://user-images.githubusercontent.com/43427306/86428807-9f77ee00-bd28-11ea-8652-7c869de58a58.png">


승인된 도메인에 Localhost.com 을 입력한 후 저장 버튼을 눌러주세요.

이제 다시 OAuth 클라이언트 ID 만들기를 선택한 후, 유형으로는 웹 애플리케이션을 선택합니다.

<img width="900" alt="스크린샷 2020-07-02 오후 9 55 15" src="https://user-images.githubusercontent.com/43427306/86428930-f41b6900-bd28-11ea-8e20-ada0007cc843.png">

승인된 자바스크립트 원본과 리디렉션 URL에 우선 https://127.0.0.1:8000 를 입력하면..

<img width="900" alt="스크린샷 2020-07-02 오후 10 02 47" src="https://user-images.githubusercontent.com/43427306/86429014-347ae700-bd29-11ea-9d74-af666139428c.png">

id와 key가 생성됩니다 !!! 자 이 화면을 유지한채, localhost:8000/admin으로 들어가주세요.

<img width="900" alt="스크린샷 2020-07-02 오후 10 02 52" src="https://user-images.githubusercontent.com/43427306/86429093-6e4bed80-bd29-11ea-96b2-1c1f9df592b5.png">

admin 페이지에서 소셜 계정 > 소셜 어플리케이션으로 들어갑니다. 

<img width="900" alt="스크린샷 2020-07-02 오후 10 03 20" src="https://user-images.githubusercontent.com/43427306/86429151-a0f5e600-bd29-11ea-8f87-7cdd3a632694.png">

위에 추가 버튼을 누른 후, Google을 선택하고 아까 google에서 얻은 id와 key를 붙여넣습니다.

<img width="900" alt="스크린샷 2020-07-02 오후 10 04 03" src="https://user-images.githubusercontent.com/43427306/86429156-a6ebc700-bd29-11ea-8e7b-7397b045d50f.png">

이제 우리의 feedpage가 google과 연동되었습니다 !!! base.html에 google로 로그인 할 수 있는 버튼을 만들어 줍시다.

```html
<!-- feedpage/templates/base.html -->
{% load  static %}
{% load socialaccount %}   <!--이 두 줄을 추가해주세요 !!!-->
{% providers_media_js %}   <!--이 두 줄을 추가해주세요 !!!-->
<!DOCTYPE html>
<html>
  <head >

...
          {% else %}
            <a href="#signupModal" data-toggle="modal">회원가입</a>
            <a href="#loginModal" data-toggle="modal">로그인</a>
            <a href="{% provider_login_url 'google'%}">구글 로그인</a>     <!--구글 로그인 버튼 추가 !!!-->
          {% endif %}
...
```

자 이제 서버를 켜보면, 로그인 버튼 옆에 구글 로그인 버튼이 생겼습니다. 눌러서 로그인을 하려는 순간 !!!

<img width="570" alt="스크린샷 2020-07-02 오후 10 42 44(2)" src="https://user-images.githubusercontent.com/43427306/86429394-5c1e7f00-bd2a-11ea-9033-a26dfeb32951.png">

이런 에러가 뜹니다. 여기서 두번째 줄의 url을 복사해주세요.

<img width="900" alt="스크린샷 2020-07-02 오후 10 43 31" src="https://user-images.githubusercontent.com/43427306/86429446-7bb5a780-bd2a-11ea-9e79-2a737de60351.png">

복사한 url을 google OAuth 클라이언트 설정의 승인된 redirect url 설정에 추가해주세요.

다시 한번 구글 로그인을 시도하면 !!! 무사히 되는 것을 확인할 수 있나요 ? :-)


### 네이버 계정으로 로그인하기 구현

비슷한 방법으로 네이버로 로그인하기를 구현해 봅시다. 우선 아까와 같이 settings.py에 provider로 naver를 추가해줍니다.

```diff
#seminar/settings.py

...

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.sites',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'feedpage.apps.FeedpageConfig',
    'accounts.apps.AccountsConfig',
    'sass_processor',

    #allauth
    'allauth',
    'allauth.account',
    'allauth.socialaccount',

    #provider
    'allauth.socialaccount.providers.google',
+   'allauth.socialaccount.providers.naver',
]

...

```

다음으로는 네이버 개발자 페이지에서 아까와 같이 id와 key를 가져와야합니다. https://developers.naver.com/products/login/api/ 에서 오픈 API 이용 신청을 클릭합니다.

<img width="900" alt="스크린샷 2020-07-03 오전 9 14 23" src="https://user-images.githubusercontent.com/43427306/86430225-af91cc80-bd2c-11ea-942f-355df68683b8.png">

원하는 어플리케이션 이름을 입력해주세요. **로그인 오픈 API 서비스 환경**에 PC 웹을 추가하고, 서비스 URL과 네이버아이디로 로그인 Callback URL에 https://localhost:8000 를 입력해주세요 !!

<img width="900" alt="스크린샷 2020-07-03 오후 1 01 42" src="https://user-images.githubusercontent.com/43427306/86430484-5aa28600-bd2d-11ea-8bf6-9077bdc678f2.png">

등록하기 버튼을 누르면 Client ID와 Client Secret을 받습니다. 

<img width="900" alt="스크린샷 2020-07-03 오전 9 18 11" src="https://user-images.githubusercontent.com/43427306/86430525-80c82600-bd2d-11ea-8e24-966f5cb0087c.png">

아까와 마찬가지로 localhost:8000/admin 의 소셜 계정 > 소셜 어플리케이션에서 추가 버튼을 눌러주세요. 제공자로 naver를 선택하고, 아까 얻은 ID와 key를 입력합니다.

<img width="900" alt="스크린샷 2020-07-03 오전 9 19 18" src="https://user-images.githubusercontent.com/43427306/86430590-a7865c80-bd2d-11ea-97bc-2debd354e2c8.png">

이제 우리의 Feedpage와 네이버 로그인이 연동되었습니다 !! 아까와 마찬가지로 base.html에 네이버로 로그인하기 버튼을 추가해주겠습니다.

```html
...
          {% else %}
            <a href="#signupModal" data-toggle="modal">회원가입</a>
            <a href="#loginModal" data-toggle="modal">로그인</a>
            <a href="{% provider_login_url 'google'%}">구글 로그인</a>
            <a href="{% provider_login_url 'naver'%}">네이버 로그인</a>    <!--네이버 로그인 버튼 추가 !!!-->
          {% endif %}
...
```

이제 서버를 켜보면, 구글 로그인 버튼 옆에 네이버 로그인 버튼이 생겼습니다. 버튼을 눌러 로그인 해볼까요 ??

<img width="900" alt="스크린샷 2020-07-03 오전 9 20 49" src="https://user-images.githubusercontent.com/43427306/86430940-6478b900-bd2e-11ea-81bc-23987e057f61.png">

이런 에러가 뜰 수 있습니다 !! 네이버에서 제공하는 해결방법을 적용해보겠습니다. 개발자 도구를 켠 후, console에 다음 명령어를 입력해보세요

```bash
new URL(document.referrer).searchParams.get("redirect_url")
```

<img width="900" alt="스크린샷 2020-07-03 오전 9 21 42" src="https://user-images.githubusercontent.com/43427306/86431007-8f630d00-bd2e-11ea-8d83-99050903507b.png">

이 때 return 되는 주소를 네이버 API 설정 페이지에서 Callback URL로 추가합니다.

<img width="900" alt="스크린샷 2020-07-03 오전 9 25 40" src="https://user-images.githubusercontent.com/43427306/86430252-c89a7d80-bd2c-11ea-8c75-eacb31312c12.png">

그리고 다시 네이버 로그인을 시도해보세요 !!! 잘 되시나요 ?? :-)

### 모달에 소셜 로그인 버튼 만들기

위에서 구글과 네이버 계정을 이용한 로그인을 구현했습니다 !! 지금은 로그인 버튼 옆에 따로 a 태그로 버튼을 작성해주었지만, 이제 로그인 모달 안에 소셜 로그인 버튼을 넣어보겠습니다.

구글, 네이버 등 소셜 로그인을 제공하는 플랫폼에서 직접 로그인 버튼 이미지를 제공하고 있습니다. 이 이미지를 이용하겠습니다. 

구글 로그인 버튼 이미지 다운 받기 : https://developers.google.com/identity/branding-guidelines?hl=ko

네이버 로그인 버튼 이미지 다운 받기 : https://developers.naver.com/docs/login/bi/

각각 이미지를 다운 받고, 원하는 버튼을 하나씩 seminar/media 폴더에 넣어주세요 !! 

base.html에서 기존에 추가한 a 태그를 삭제하고, 아래쪽의 login 모달 코드에서, 로그인 하기 버튼 아래에 두 버튼을 추가해줍니다.

각자 추가한 버튼 이미지에 따라 아래 코드의 src 내용은 달라질거에요 ! 이미지의 relative path를 활용해서 넣어주세요.


```diff
<!--base.html-->
...
          {% else %}
            <a href="#signupModal" data-toggle="modal">회원가입</a>
            <a href="#loginModal" data-toggle="modal">로그인</a> 
-           <a href="{% provider_login_url 'google'%}">구글 로그인</a>
-           <a href="{% provider_login_url 'naver'%}">네이버 로그인</a>
          {% endif %}
...
```


login.html에 다음 코드를 추가해주세요

```diff
          <form action="/accounts/login/?next={{request.path}}" method="post">
            {% csrf_token %}
            <div class="form-group">
              <label for="username" class="col-form-label">사용자 이름</label> 
              <input type="text" class="form-control" name="username" id="username" placeholder="Username" required="required">		
            </div>
            <div class="form-group">
              <label for="password" class="col-form-label">비밀 번호</label> 
              <input type="password" class="form-control" name="password" id="password" placeholder="Password" required="required">	
            </div>        
            <div class="form-group">
              <button type="submit" class="btn btn-warning btn-lg btn-block login-btn">로그인 하기</button>
+             <a href="{% provider_login_url 'google'%}">
+               <img src="/media/btn_google_signin_light_normal_web@2x.png" style="width: 200px; height: auto;"/></a>
+             <a href="{% provider_login_url 'naver'%}">
+               <img src="/media/Log in with NAVER_Official_Green.PNG" style="width: 200px; height: auto;"/></a>
            </div>
          </form>
...
```

서버를 켜고, 모달에 버튼이 추가되었는지, 추가한 버튼이 잘 동작하는지 확인해주세요 !! :-)


## 3. 외부 API 적용하기

이번에는 API가 무엇인지 알아보고 이를 적용해보도록 하겠습니다 :)

API란, Application Programming Interface의 줄임말로, 우리가 개발한 프로젝트에 다양한 외부기능들을 사용할 수 있게끔 해주는 연결통로입니다 !!

네이버, 카카오, 페이스북, 인스타그램 등 다양한 서비스에서 api를 제공하고 있으며, 여러분이 앞으로 원하는 서비스를 만들때에 외부 api는 거의 필수적으로 사용하게 될 거에요

그래서 Feedpage의 맥락에는 약-간 쌩뚱맞게 느껴질 수는 있지만, 외부 api 적용을 연습해보는 차원에서 네이버가 제공하는 지도 API를 사용해보겠습니다 :-)


https://www.ncloud.com 에 접속하면 다양한 서비스를 확인할 수 있습니다. 서비스 > Application Service 에서 Maps를 선택해주세요.

<img width="800" alt="스크린샷 2020-07-03 오후 2 01 40(2)" src="https://user-images.githubusercontent.com/43427306/86433480-dbfe1680-bd35-11ea-8768-590a8070dfba.png">

이용 신청하기를 누르고, 콘솔 창에서 Products & Services > AI-NAVER-API를 클릭합니다.

<img width="800" alt="스크린샷 2020-07-03 오후 2 28 31(2)" src="https://user-images.githubusercontent.com/43427306/86434923-af4bfe00-bd39-11ea-8acc-27084e77c513.png">

Application 에서 application 등록을 누르고,Application 이름을 설정한 후 Web Dynamic Map 을 선택해주세요 (무료 서비스이니 걱정하지 마세요 !!)
 
<img width="800" alt="스크린샷 2020-07-03 오후 2 32 47" src="https://user-images.githubusercontent.com/43427306/86435082-149fef00-bd3a-11ea-8ab4-c534ee7f4c85.png">

등록을 누른 후 인증 정보를 클릭하면, Client ID 와 Client Secret을 얻을 수 있습니다. Client ID를 복사해주세요.

<img width="800" alt="스크린샷 2020-07-03 오후 2 32 59(2)" src="https://user-images.githubusercontent.com/43427306/86435262-8d9f4680-bd3a-11ea-996f-be37e1ce3ef6.png">

서비스 구분 아래에 있는 작은 아이콘을 클릭하고, Web Dynamic Map v3 사이트 바로가기 > 를 클릭해주세요. 시작하기를 누르면, 예제코드를 볼 수 있습니다.

<img width="800" alt="스크린샷 2020-07-03 오후 2 38 28" src="https://user-images.githubusercontent.com/43427306/86435424-de16a400-bd3a-11ea-9a53-a2e7b8139ecf.png">

코드를 잘 보면, 지도를 로드하는 head 태그 내부의

```html
<script type="text/javascript" src="https://openapi.map.naver.com/openapi/v3/maps.js?ncpClientId=YOUR_CLIENT_ID"></script>
```

첫번째 코드와,

지도를 실제로 표시하는 body 태그 내부의

```html

<div id="map" style="width:100%;height:400px;"></div>

<script>
var mapOptions = {
    center: new naver.maps.LatLng(37.3595704, 127.105399),
    zoom: 10
};

var map = new naver.maps.Map('map', mapOptions);
</script>

```

두번째 코드 덩어리로 이루어진 것을 알 수 있습니다 !!! 그럼 우리는 base.html의 head 태그 안에 첫번째 코드를, 그리고 지도를 보여주고 싶은 템플릿의 body 태그 안에 두번째 태그를 넣고자 합니다.

우선, base.html의 head 태그 안에 첫번째 코드를 넣겠습니다.

```html
<!-- feedpage/templates/base.html -->
{% load  static %}
{% load socialaccount %}
{% providers_media_js %}
<!DOCTYPE html>
<html>
  <head >
    <meta charset="utf-8">
    <title>snulion</title>
    <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
    <link rel="stylesheet" href="https://code.getmdl.io/1.3.0/material.orange-amber.min.css" />
    <script defer src="https://code.getmdl.io/1.3.0/material.min.js"></script>
    <script src="https://code.jquery.com/jquery-3.5.1.min.js" integrity="sha256-9/aliU8dGd2tb6OSsuzixeV4y/faTqgFtohetphbbj0=" crossorigin="anonymous"></script>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">
    <link  rel="stylesheet"  href="{% static 'feedpage/style.css' %}" />
    <script type="text/javascript" src="https://openapi.map.naver.com/openapi/v3/maps.js?ncpClientId=YOUR_CLIENT_ID"></script> <!--이 코드를 추가합니다 !!!!-->
  </head>

...

```

위 코드를 그대로 넣으시면 안되고, YOUR_CLIENT_ID에 여러분이 발급받은 각자의 client id를 넣어주세요 !!!

그리고 우리는 지도를 새로운 페이지에서 보여주려고 합니다. 지금 메인페이지에서 왼쪽 상단의 메뉴 버튼이 하는 일이 없습니다. 위의 메뉴 버튼을 활용해보겠습니다. base.html 부터 고쳐주겠습니다.

```html
<!-- feedpage/templates/base.html -->
...
    <div class="mdl-layout__drawer">
      <span class="mdl-layout-title">FeedPage</span>        <!-- Title을 Feedpage 혹은 원하는 이름으로 바꾸어주세요 -->
      <nav class="mdl-navigation">
        <a class="mdl-navigation__link" href="/feeds/">메인 페이지</a>     <!-- href를 "/feeds/"로 바꾸고 Link 대신 메인페이지라고 표시해주세요 -->
        <a class="mdl-navigation__link" href="/feeds/map/">지도 보기</a>   <!-- href를 "/feeds/map/"로 바꾸고 Link 대신 메인페이지라고 표시해주세요 -->
      </nav>
    </div>
    <main class="mdl-layout__content">
      <div class="page-content">
        {% block content %}
        {% endblock %}
      </div>
    </main>
...
```

메뉴 버튼을 누르면, 메인 페이지 혹은 지도 보기 페이지로 이동할 수 있습니다. 지도를 볼 수 있는 /feeds/map/를 담당하는 url, template, view를 만들어야합니다 !!

feedpage/urls.py 에 새로운 url을 추가합니다.

```diff
from django.urls import path
from feedpage import views

urlpatterns = [
    path('', views.index, name='index'),
    path('new/',views.new,name='new'),
    path('<int:id>', views.show, name='show'),
    path('<int:id>/edit',views.edit, name='edit'),
    path('<int:id>/delete',views.delete,name='delete'),
    path('<int:id>/comments/',views.create_comment, name='create_comment'),
    path('<int:id>/comments/<int:cid>/',views.delete_comment,name='delete_comment'),
    path('<int:pk>/like/',views.feed_like, name='like'),
+   path('map/',views.map, name='map'),
]
```

views.py에 map 함수를 추가합니다.

```python
from django.shortcuts import render
from .models import Feed, FeedComment , Like
from django.shortcuts import redirect
from django.contrib.auth.models import User
from django.http import JsonResponse

...

def map(request):                                #추가
    return render(request,'feedpage/map.html')   #추가
```

마지막으로, feedpage/templates/feedpage 안에 map.html을 추가합니다.

```html
{% extends 'base.html' %}

{% block content %}
    <div id="map" style="width:100%;height:700px;"></div>    <!--height를 700px로 늘려주었습니다-->

    <script>
    var mapOptions = {
        center: new naver.maps.LatLng(37.3595704, 127.105399),
        zoom: 10
    };

    var map = new naver.maps.Map('map', mapOptions);
    </script>
{% endblock content %}
```

이제 다 됐습니다 :) 서버를 켜고 확인해보세요 !!!!


<img width="900" alt="스크린샷 2020-07-03 오후 3 22 16" src="https://user-images.githubusercontent.com/43427306/86438173-00abbb80-bd41-11ea-8ea2-308838d0ba50.png">

이런 식으로 외부 api를 사용할 수 있습니다 !! 수고하셨습니다 :-)

---

### 과제 공지
- 다음 주는 마지막 세미나이자 최종 배포 세미나가 있을 예정입니다. 그 전까지 자신의 세미나 장고 프로젝트에 오늘 배운 내용을 적용해주세요. (모달, 소셜로그인, 외부 API)
- 다다음 주는 개인 기획서 최종 발표 및 팀빌딩이 있을 예정입니다. 저번에 마크다운으로 작성한 기획서에 다음 내용이 포함되도록 추가해주세요.
  - [x] 주제
  - [x] 시장조사
  - [ ] 1순위 페르소나
  - [ ] 유저 시나리오
- [유저 시나리오 작성법](https://medium.com/@hyey1993/ux-practice-14-%EC%9C%A0%EC%A0%80-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-76a64d6147fc)을 참고하여 각자의 서비스에 맞는 시나리오를 작성해주세요. (유저의 니즈와 서비스의 기능 요구사항을 도출할 수 있어야합니다.)

#### 참고자료
- [페르소나와 사용자 모델링](http://ux.uracle.co.kr/wordpress/blog/6%EC%9E%A5-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%B6%84%EC%84%9D-5%ED%8E%98%EB%A5%B4%EC%86%8C%EB%82%98-%EA%B8%B0%EB%B2%95%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%B6%84%EC%84%9D1/)
- [UX 시나리오](https://cmos00.tistory.com/1980?category=699355)
