지난주차 심화과제 중

**3. 댓글 좋아요, 댓글 삭제, 팔로워 추가/취소 등도 ajax로 구현해주세요! 어려운 과제입니다. ajax에 도전해보고 싶으신 분들은 한번 해보시길 추천드립니다 :D**

부분을 생각보다 많은 분들이 도전해주셔서(감동)

운영진도 해보았습니다.댓글 삭제에서 어려움이 많은 것 같아서, 그 부분만 일단 작성해보았습니다!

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

그리고 javascript 코드의 경우, 아마 대부분 이렇게 하셨겠죠?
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

기존 댓글들에 대해서만 새로고침 없는 삭제가 작동하고, ajax를 이용하여 방금 막 단 댓글에 대해서는 삭제가 이루어지지 않고 


![스크린샷 2020-07-07 오전 11 07 35](https://user-images.githubusercontent.com/44080404/86689606-1ae7e100-c042-11ea-9a87-537e8db6c676.png)

이런 절망적인 상태,

즉 `comment-delete`에 대하여 `e.preventDefault()`가 작동하지 않고 JsonResponse를 보여주는 상황이 발생하고 있는 것 같습니다.

그런가요? 👀

### 문제를 해결해 봅시닷






