## 정적 파일 관리
### static 파일
> 파일은 크게 static file과 dynamic file로 나눌 수 있습니다. Static 파일은 `정적 파일`이라고 부르기도 하며, 미리 서버에 저장되어 있는 파일을 의미합니다. dynamic file은 `동적 파일`이라고 부르기도 하며, 서버에 있던 정보가 가공되어 제공되는 파일을 의미합니다. 
>
> 여기서 정적 파일은 다시 두 가지로 나뉘게 됩니다. 미리 서버에 저장되어 있는 파일 중 개발자가 미리 등록한 파일을 `static`이라고 하며, 서비스의 사용자들이 등록하는 파일을 `media`이라고 합니다. 따라서 우리가 배우는 `정적 파일`은 미리 서버에 저장되어 있는 파일 중 개발자가 미리 등록한 파일이라고 생각하시면 됩니다!

`seminar/settings.py`의 끝 부분에 초록색으로 된 코드를 추가해 주세요. +는 빼고 추가하셔야 합니다 !! (지난 숙제를 위해 하신 분들도 있을거에요 ! )
```diff
...
  STATIC_URL = '/static/'
+ STATIC_ROOT =  os.path.join(BASE_DIR, 'static')
+ STATICFILES_DIRS = (os.path.join(BASE_DIR, 'seminar', 'static'),) 

  LOGIN_REDIRECT_URL = "/feeds/"
...
```
이 코드는 `/templates` 폴더와 같이 각 앱마다 static 파일들을 담아 놓을 폴더의 이름을 정해 주는 것입니다. 

이제 `seminar/urls.py`도 수정해줍니다.

``` python
# seminar/urls.py
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    # ... the rest of your URLconf goes here ...
] + static(settings.STATIC_URL, document_root=settings.STATIC_ROOT) # 추가
```

이제 `/feedpage` 앱 폴더 바로 아래에 `/static`이라는 폴더를 만들어 줍시다. 그리고 그 아래에 다시 `/feedpage`라는 이름을 가진 폴더를 만들어 줍시다. 

즉, `/feedpage/static/feedpage` 폴더를 만들어주세요 !! (/feedpage/templates/feedpage 폴더를 만들 때와 같은 이유입니다!)

그리고 폴더 안에 css 파일을 만들어 봅시다. 방금 만든 `/feedpage` 폴더 안에 `style.css` 파일을 만들어 줍니다. 피드 페이지의 배경 색을 바꿔보겠습니다. css를 이용하여 꾸미는 과제를 하신 분들은 참고만 해주세요 :-)

```css
/* seminar/feedpage/static/feedpage/style.css */
body  {
	background-color:  lightgray;
}
```

만든 css 파일을 `seminar/feedpage/templates/base.html` 에 연결해 줍시다. 초록색 코드를 + 부분만 제외하고 추가해주세요 :-)
```diff
/* seminar/feedpage/templates/base.html */
+ {% load  static %} 

  <!DOCTYPE html>
  <html>
    <head>
      <meta  charset="utf-8">
      <title>snulion</title>
+     <link  rel="stylesheet"  href="{% static 'feedpage/style.css' %}" />
    </head>
  ...
```
이제 서버를 켜서 배경 색이 바뀐 것을 확인해 봅시다! 혹시 이미 서버를 켜 두셨다면, 서버를 껐다 다시 켜 주셔야 변경 사항이 반영됩니다. 

새로고침을 해서 새롭게 바뀐 배경 색을 확인해 봅시다. 혹시 새로고침을 해도 변경사항이 적용되지 않았다면, 브라우저 캐시를 지우고 새로고침을 해보세요.
(크롬의 개발자 모드가 켜진 상태에서 새로고침 버튼 우클릭 > `캐시 비우기 및 강력 새로고침`)

### media 파일
> **media 파일이란?** 사용자가 업로드하는 파일입니다. 구글 드라이브에서 `새로 만들기` > `파일 업로드`를 누르면 나오는 창을 통해서 업로드 하는 경우에 해당합니다. 

현재 피드에는 텍스트로 된 제목과 내용만 있습니다. 이제 피드를 만들 때 이미지 또한 업로드할 수 있게 코드를 수정해 봅시다. 

settings.py에 초록색으로 된 코드 두 줄을 추가해주세요. 이번에도 맨 앞의 +는 빼고 추가해주시면 됩니다.

```diff
# seminar/seminar/settings.py
...
  STATIC_URL = '/static/'
  STATIC_ROOT =  os.path.join(BASE_DIR, 'static')
  STATICFILES_DIRS = (
  	os.path.join(BASE_DIR, 'seminar', 'static'),
  )

+ MEDIA_URL = '/media/'
+ MEDIA_ROOT = os.path.join(BASE_DIR, 'media')

  LOGIN_REDIRECT_URL = "/feeds/"
```
`Feed` 모델에 `photo` 필드를 추가해 줍시다. `feedbag/models.py`를 수정하겠습니다.

```diff
# seminar/feedpage/models.py
...
 class Feed(models.Model):
     title = models.CharField(max_length=256)
     content = models.TextField()
     created_at = models.DateTimeField(default=timezone.now)
     updated_at = models.DateTimeField(blank=True, null=True)
     author = models.ForeignKey(User, null=True, on_delete = models.CASCADE)
     like_users = models.ManyToManyField(User,blank=True, related_name='like_feeds',through='Like')
+    photo = models.ImageField(blank=True, upload_to='feed_photos')
...
```

그 다음에는 저장된 미디어 파일들을 제공해 주는 url들을 추가해 줍니다. 
```diff
<!-- seminar/seminar/urls.py-->
  from django.contrib import admin
  from django.urls import path
  from django.conf.urls import include
  import feedpage.views
  import accounts.views
+ from django.conf import settings
+ from django.conf.urls.static import static


  urlpatterns = [
      path('admin/', admin.site.urls),
      path('',feedpage.views.index, name='index'),
      path('feeds/',include('feedpage.urls')),
      path('accounts/', include('django.contrib.auth.urls')),
      path('accounts/signup/', accounts.views.signup, name='signup'),
      path('accounts/mypage/', accounts.views.mypage, name='mypage'),
      path('accounts/<int:pk>/follow/', accounts.views.follow_manager, name='follow'),
  ]+ static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)

+ urlpatterns +=  static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```
장고에서 `ImageField`를 사용하기 위해서는, `pillow`라는 파이썬 모듈을 설치해 주어야 합니다. 

여러분이 Django 개발을 할 때 사용하는 가상환경에 들어와 있는지 꼭 확인한 후, 터미널에 다음 명령을 입력하여 pillow 모듈을 설치합니다.
```cmd
> pip install pillow
```

모델을 수정했으니 마이그레이션을 진행하겠습니다.
1. `db.sqlite3`파일을 삭제하고,

2. 터미널에 아래 명령어를 입력해주세요.
```cmd
> python manage.py makemigrations
> python manage.py migrate
```


이제 템플릿과 뷰 함수를 수정하여 새 피드를 만들 때 이미지 추가가 가능하게 만들어 줍시다.

`new.html` 템플릿 먼저 수정해줍시다.

```diff
<!-- ./feedpage/templates/feedpage/new.html -->
...
    <h1>new feed</h1>
+   <form enctype="multipart/form-data" action="/feeds/" method="POST">
      {% csrf_token %}
      <p>title</p>
      <input name="title" /> <br />
      <p>content</p>
      <input name="content" /> <br />
+     <p>photo</p>
+     <input name="photo" type="file" /> <br />
      <input type="submit" value="submit" />
    </form>
{% endblock content %}
```

이제 `view.py`를 수정합니다.
view에서 이미지 파일은 텍스트와 다르게 `FILES`로 받습니다. 

```diff
# seminar/feedpage/views.py
...
 def index(request):
     if request.method == 'GET':
         feeds = Feed.objects.all()
         return render(request,'feedpage/index.html',{'feeds':feeds})
     elif request.method == 'POST':
         title = request.POST['title']
         content = request.POST['content']
+        photo =  request.FILES.get('photo', False)
+        Feed.objects.create(title=title, content=content, author= request.user, photo=photo)
         return redirect('/feeds')
... 
```

이제 저장한 이미지를 템플릿에서 보여 줍시다. `index.html`과 `show.html`를 각각 수정해줍니다.

```diff
<!-- seminar/feedpage/templates/feedpage/index.html -->
...
 {% for feed in feeds %} 
      <div style="border: 1px solid grey;">
        <a href="/feeds/{{ feed.id }}/like">{{ feed.like_users.count }} Likes</a>
        <a href="/feeds/{{ feed.id }}">더보기</a>
        {% if request.user == feed.author %}    
          <a href="/feeds/{{ feed.id }}/delete" onclick="return confirm('정말 삭제하시겠습니까?')">삭제</a>
        {% endif %} 
        <p>{{ feed.title }}</p>
        <p>{{ feed.content }}</p>
+       {% if  feed.photo %}
+         <img  src="{{ feed.photo.url }}"  alt="" width="30%" height="20%">
+       {% endif %}
        <p>작성자:<strong>{{feed.author.username}}</strong>
...
```


```diff
<!-- seminar/feedpage/templates/feedpage/show.html -->
...
    <div>
      <a href="/feeds">home</a>
      <a href="/feeds/{{feed.id}}/edit">edit</a>
      <p>{{ feed.title }}</p>
      <p>{{ feed.content }}</p>
+     {% if  feed.photo %}
+       <img  src="{{ feed.photo.url }}"  alt="" width="30%" height="20%">
+     {% endif %}
    </div>
...
```


## Django에서 SCSS 사용하기 (출처: 멋사 4기 송재윤님의 [블로그 포스트](https://blog.jaeyoon.io/2017/10/django-sass.html)!)
> **SCSS란?** <br />
HTML과 CSS에 관심이 있는 분이라면 Sass, Stylus, Less 등을 보았을 것입니다!
이는 CSS가 동작하기 전에 사용하는 CSS Preprocessor(전처리기)로 CSS로 동작하는 웹에서 CSS만 사용하면 불편하기 때문에 이용하는 것입니다.
CSS는 쉽고 간단하지만 시간이 지날수록 요구사항과 사양이 복잡해지고 있으며, 그에 따라 유지 보수가 쉽지 않습니다.
반면에 Sass 등은 변수, 함수, 확장 혹은 상속 등의 기능을 추가해 구현을 간편하게 해줍니다! 

* Sass와 SCSS의 차이점은 뭔가요? <br />
Sass(Syntactically Awesome Style Sheets)의 3버전에서 새롭게 등장한 SCSS는 CSS 구문과 완전히 호환되도록 새로운 구문을 도입해 만든 Sass의 모든 기능을 지원하는 CSS의 상위집합(Superset) 입니다.
즉, SCSS는 CSS와 거의 같은 문법으로 Sass 기능을 지원한다는 사실!


### 설치
Django 개발용 가상환경을 켠 상태에서, 터미널에 다음과 같은 명령을 입력해 줍니다. 한꺼번에 세 개의 파이썬 패키지를 설치하는 명령어입니다. 
```cmd
> pip install libsass django-compressor django-sass-processor
```

### 환경 설정
```python
# ./snuliont8th/settings.py
...
SASS_PROCESSOR_ENABLED =  True
SASS_PROCESSOR_ROOT =  os.path.join(BASE_DIR, 'feedpage', 'static')
```
style.css와 같은 위치에 main.scss 파일을 만들어 줍니다. style.css의 코드를 main.scss에 복사해 와 주세요.

```python
# feedpage/templates/base.html
<head>
...
{% load static %} 
{% load sass_tags %} # <-- 추가! 
<link href="{% sass_src 'feedpage/main.scss' %}" rel="stylesheet" type="text/css" /> # <-- 추가!
...
</head>
```

scss에는 편리한 기능이 아주 많이 있지만, 오늘은 몇 가지만 확인하고 넘어가도록 하겠습니다. <br />
직접 더 찾아보세요!

### 변수
```scss
$myorange: rgb(255, 177, 59);

header {
    // background-color: #ffb03b; // 아래 코드로 대체! 
    background-color: $myorange;
    width: 100%;
    padding: 5px;
    border-radius: 10px;
    display: inline-block;
}
...
```
### 중첩
이런 css 코드를
```css
div {
 color: black;
 beckground-color: ghostwhite;
}

div > a {
 text-decoration: none;
}

div > span {
 color: green;
}
```
이런 scss 코드로 다시 쓸 수 있습니다. 코드가 보다 직관적이 되고 반복되는 코드가 줄어든 것을 볼 수 있습니다. 
```scss
div {
 color: black;
 background-color: ghostwhite;
	
 a {
  text-decoration: none;
 }
 
 span {
  color: green;
 }
}
```

### 속성 중첩
```css
.box {
  font-weight: bold;
  font-size: 10px;
  font-family: sans-serif;
  margin-top: 10px;
  margin-left: 20px;
  padding-bottom: 40px;
  padding-right: 30px;
}
```
이랬던 코드를 SCSS로 바꾸면
```scss
.box {
  font: {
    weight: bold;
    size: 10px;
    family: sans-serif;
  };
  margin: {
    top: 10px;
    left: 20px;
  };
  padding: {
    bottom: 40px;
    right: 30px;
  };
}
```
훨씬 코드가 정리되어 보이시나요?

더 많은 scss의 기능들은 스스로 찾아보세요! <br />
인스타그램 클론코딩을 할 때에도, scss를 활용하면 훨씬 코드다운 코드를 작성할 수 있답니다! <br />
그럼 모두 화이팅 >___<