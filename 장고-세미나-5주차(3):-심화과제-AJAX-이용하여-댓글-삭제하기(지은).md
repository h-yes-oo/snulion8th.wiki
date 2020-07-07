지난주차 심화과제 중

**3. 댓글 좋아요, 댓글 삭제, 팔로워 추가/취소 등도 ajax로 구현해주세요! 어려운 과제입니다. ajax에 도전해보고 싶으신 분들은 한번 해보시길 추천드립니다 :D**

부분을 생각보다 많은 분들이 도전해주셔서(감동)

운영진도 해보았습니다. 댓글 삭제에서 어려움이 많은 것 같아서, 그 부분만 일단 작성해보았습니다!

완벽한 답안은 아닐 수 있으니, 또 다른 좋은 솔루션이 있다면 알려주세요! 🤓

우선 템플릿은 다음과 같습니다.

```diff
# feedpage/templates/feedpage/index.html
{% for c in feed.feedcomment_set.all %}
  {% if c.id == feed.feedcomment_set.all.last.id %} 
    <div class="toggle-comment last-comment"> 
      <p>{{c.author.username}}: {{ c.content }}</p> 
+     <form action="/feeds/{{ feed.id }}/comments/{{ c.id }}/" method="POST" class="comment-delete" data-fid="{{ feed.id }}" data-cid="{{ c.id }}" data-csrfmiddlewaretoken="{{ csrf_token }}">
        {% csrf_token %}
        <button class="mdl-button mdl-js-button mdl-button--icon">
          <i class="material-icons">clear</i>
        </button>
      </form>
      <br/>
    </div>
  {% else %}
    <div class="toggle-comment" style="display: none;"> 
      <p>{{c.author.username}}: {{ c.content }}</p> 
+      <form action="/feeds/{{ feed.id }}/comments/{{ c.id }}/" method="POST" class="comment-delete" data-fid="{{ feed.id }}" data-cid="{{ c.id }}" data-csrfmiddlewaretoken="{{ csrf_token }}">
        {% csrf_token %}
        <button class="mdl-button mdl-js-button mdl-button--icon">
          <i class="material-icons">clear</i>
        </button>
      </form>
      <br/>
    </div> 
  {% endif %}
{% endfor %}
```

`comment-wrapper`안의 2종류의 댓글(last-comment인지, 아닌지)이 갖고 있는 삭제버튼(clear)에 대하여 form에 class와 dataset들을 넣어줍니다.

** 여기서 dataset이란, data-fid, data-cid, data-csrfmiddlewaretoken을 의미하겠죠?

그리고 javascript 코드의 경우, 아마 대부분 이렇게 하셨을 거예요.
````javascript
# feedpage/static/feedpage/myjs.js
$('.comment-delete').submit((e) => {
    e.preventDefault();
    const $this = $(e.currentTarget);
    const fid = $this.data('fid');
    const cid = $this.data('cid');
    const csrfmiddlewaretoken = $this.data('csrfmiddlewaretoken');

    $.ajax({
        type: 'POST',
        url: `/feeds/${fid}/comments/${cid}/`,
        data: {
            fid: fid,
            csrfmiddlewaretoken: csrfmiddlewaretoken,
        },
        dataType: 'json',
        success: function(response) {
            console.log(response);
            $this.parent().remove(); // 이 부분에서 삭제가 이루어짐 
        },
        error: function(response, status, error) {
            console.log(response, status, error);
        },
        complete: function(response) {
            console.log(response);
        },
    })
})
````

````diff
$('.comment-submit').submit((e) => {
  (...중략...)
  $.ajax({
    (...중략...)
    success: function(response) { 
            console.log(response);
            const str = `
                <div class="toggle-comment last-comment">
                    <p>${response.username}: ${response.content}</p>
+                    <form action="/feeds/${fid}/comments/${response.id}/" class="comment-delete" method="POST" data-fid=${fid} data-cid=${response.id} data-csrfmiddlewaretoken=${csrfmiddlewaretoken}>
                        <input type="hidden" name="csrfmiddlewaretoken" value=${csrfmiddlewaretoken}>
                        <button class="mdl-button mdl-js-button mdl-button--icon">
                            <i class="material-icons">clear</i>
                        </button>
                    </form>
                </div>
            `;
    (...생략...)
````

그리고 views.py는 이렇게 작성했을 것 같군요!

````python
# feedpage/views.py
def delete_comment(request, id, cid):
    c = FeedComment.objects.get(id=cid)
    c.delete()

    # context는 지금 아무거나 들어간 상태입니다. 크게 중요한 부분은 아닙니다 :D 
    context = {
        'cid': c.id
    }
    return JsonResponse(context)
````

### 그런데?!

기존 댓글들에 대해서만 새로고침 없는 삭제가 작동하고, ajax를 이용하여 방금 막 단 댓글에 대해서는 삭제가 되는 대신

![스크린샷 2020-07-07 오전 11 07 35](https://user-images.githubusercontent.com/44080404/86709611-12e56c80-c055-11ea-9a49-79897a34a41a.png)


이런 절망적인 상태,

즉 `comment-delete`에 대하여 `e.preventDefault()`가 작동하지 않고 JsonResponse를 보여주는 상황이 발생하고 있는 것 같습니다.

그런가요? 👀

### 문제를 해결해 봅시닷

ajax를 이용해 새로 단 댓글들은, 장고 템플릿을 이용하여 다음과 같이 for문 안에서 도는 것이 아니라, 

````html
{% for c in feed.feedcomment_set.all %}
  {% if c.id == feed.feedcomment_set.all.last.id %} 
    <div class="toggle-comment last-comment"> 
      (...중략...)
    </div>
  {% else %}
    <div class="toggle-comment" style="display: none;"> 
      (...중략...)
    </div>
  {% endif %}
{% endfor %}
````

for문 밖에 달려있습니다! 

콘솔을 통해 확인해 보죠.

![스크린샷 2020-07-07 오전 11 16 49](https://user-images.githubusercontent.com/44080404/86696495-75843b80-c048-11ea-82d1-5af5a3fc8db9.png)

파란색 댓글 부분은 이미 단 댓글이고,

빨간색 댓글이 ajax로 새로 추가한 댓글이죠. 

주황색 부분에 주목해 볼까요?

콘솔에서는 장고 템플릿 코드 `for ~ endfor`를 직접 확인할 수 없어서, 임시로 `<!-- 댓글 달기 -->`를 추가하여 for문이 끝나는 지점을 구분해보았습니다.

즉, 제 코드는 다음과 같이 생겼습니다.

````html
# index.html
{% for c in feed.feedcomment_set.all %}
  {% if c.id == feed.feedcomment_set.all.last.id %} 
    <div class="toggle-comment last-comment"> 
      (...중략...)
    </div>
  {% else %}
    <div class="toggle-comment" style="display: none;"> 
      (...중략...)
    </div>
  {% endif %}
{% endfor %}

<!-- 댓글 달기 -->
<form action="/feeds/{{ feed.id }}/comments/" method="POST" class="comment-submit" data-fid="{{ feed.id }}" data-csrfmiddlewaretoken="{{ csrf_token }}">
````

ajax를 이용해서 댓글을 다는 코드를 보면, `e.preventDefault()`를 통해 form의 기본 action을 1차적으로 막아주지만

그 이후 다시 ajax 안에서 원래 form의 action이 갈 url로 요청을 보내주죠.

````javascript
$('.comment-submit').submit((e) => {
    e.preventDefault(); # form의 기본 전송 action은 막지만,
    console.log('form submitted');
    const $this = $(e.currentTarget);
    const fid = $this.data('fid');
    const csrfmiddlewaretoken = $this.data('csrfmiddlewaretoken');

    $.ajax({
        type: 'POST',
        url: `/feeds/${fid}/comments/`, # 여기서 ajax로 다시 전송 보내줌!
        (...생략) 
````

그렇기에 ajax로 단 댓글은 단지 눈으로만 보이는 것 뿐만 아니라, views.py를 한번 거쳐 DB에도 저장됩니다.

다만 댓글을 방금 막 단 상태에서는 위에서 말했듯이 템플릿(index.html)에서 for문 안에 들어갈 수는 없죠. 새로고침을 하면 for문 안에 들어가게 될 거예요! DB에는 들어가 있으니까요.

### 그래서 문제가 뭐라고 🤨

투머치토커네요... 

문제는, 

**ajax 코드 안에서 form submit이 발생하고 있고, 이 경우 `e.preventDefault()`가 먹히지 않는다!**

는 것입니다.

즉 comment-submit 선택자를 이용해 작성한 javascript 코드 내의 ajax 안의 form에서 다시 ajax call이 발생하고 있죠!

↑↑ 이 부분이 가장 중요한 포인트인 듯 한데, 이해가 가시나요? ~.~ 여러분들은 똑똑하니까... 🙃

> 참고한 StackOverFlow 코드
https://stackoverflow.com/questions/22763746/jquery-preventdefault-not-working-inside-ajax-call


### 알겠으니까 해결해 봐😠

네

javascript의 **이벤트 위임** 즉 **event delegation**이라는 방법을 사용할 수 있습니다!

일단 코드부터 보고 시작할게요

````javascript
# myjs.js
$(document).on('submit', '.comment-delete', function(e) {
    e.preventDefault();
    console.log('delete comment');
    const $this = $(e.currentTarget);
    const fid = $this.data('fid');
    const cid = $this.data('cid');
    const csrfmiddlewaretoken = $this.data('csrfmiddlewaretoken');

    $.ajax({
        type: 'POST',
        url: `/feeds/${fid}/comments/${cid}/`,
        data: {
            fid: fid,
            csrfmiddlewaretoken: csrfmiddlewaretoken,
        },
        dataType: 'json',
        success: function(response) {
            console.log(response);
            $this.parent().remove();
        },
        error: function(response, status, error) {
            console.log(response, status, error);
        },
        complete: function(response) {
            console.log(response);
        },
    })
})
````

이렇게 작성되어 있습니다! 내용은 똑같은데, 시작 부분이 조금 다르죠.

자바스크립트 코드(여기서는 우리가 사용해왔던 jquery 코드)는 event handler를 이용하여 이벤트를 처리합니다.

우리가 셀렉터 뒤에 썼던 'click', 'submit'등의 메소드가 바로 이에 해당하죠.

그런데, 나중에 추가된 요소들에 대해서는 자동으로 이벤트 핸들러를 붙여주지 않습니다!

따라서 우리가 ajax로 추가한 댓글에 대해서는, 그 아이도 물론 class로 'comment-delete'를 갖고 있긴 하지만 javascript 이벤트를 처리할 수 없는 것이죠. 😢

이때 쓰는 방법이 자바스크립트의 이벤트 위임입니다.

**이벤트의 위임을 이용하면 현재 존재하는 자손 요소뿐만 아니라, 나중에 추가되는 자손 요소까지도 모두 자동으로 연결됩니다.**

대박적

바뀐 코드 부분을 다시 봅시다.
````javascript
$(document).on('submit', '.comment-delete', function(e) {
  (...생략...)
````

on() 메소드는 해당 요소에 첫 번째 인수로 전달받은 이벤트가 전파되었을 때, 그 이벤트를 발생한 요소가 두 번째 인수로 전달받은 선택자와 같은지를 검사합니다.
만약 이벤트가 발생한 요소와 두 번째 인수로 전달받은 선택자가 같으면, 연결된 이벤트 핸들러를 실행하게 되죠!

`document` 즉 우리의 창 전체에서, `submit` 이벤트가 발생했다!

근데 어디서? `comment-delete`에서!

그러면 다음 콜백함수를 실행하렴! (콜백함수는 갓연석회장님이 설명을 잘 해주셨을 거라 믿어요!)

+ `$(document)` 대신 `$(".comment-wrapper")` 등의 선택자로 시작해도 됩니다. `comment-delete`를 감싸고 있는 상위 요소(부모)기만 하면 되겠죠?


참고로, 

````javascript
$(document).on('submit', '.comment-delete', function(e) {
````

이 시작 부분을, 우리가 기존에 사용했던
````javascript
$(document).on('submit', '.comment-delete', (e) => {
````
화살표 함수로 사용해도 문제없이 작동합니다. 하지만 위와 같은 문법에서는 딱히 보기 예쁘지 않고, 다른 많은 소스들을 따라서 일반적인 문법을 사용했습니다!


이제 댓글 삭제가 잘 되시나요??

해보지도 않고 무리한 과제를 내서 죄송하다는 말씀 드리며,,,

언제든지 피드백과 더 나은 솔루션 논의는 환영입니다 🤗

다들 재미있게 과제 하세요!
