## Django 시작하기

VS Code를 실행하고, file>open... 버튼을 통해 지난 번 세미나 때 만든 snulion8th 폴더를 열어주세요!

그리고 터미널을 열어주신 후, Django를 설치한 가상환경을 켜 주세요!

윈도우
```cmd
> workon seminar
```
맥
```bash
$ pyenv activate seminar
```

지난 시간, 과제 제출을 위한 세팅에서 원격 저장소와 연결한 snulion8th폴더로 이동합니다.
```cmd
(seminar) > pwd   <-- 현재 경로 확인
...
(seminar) > cd snulion8th
```

그리고 여러분의 브랜치로 이동해주세요 !!

```cmd
(seminar) > git checkout 자기이름
```

이제 seminar 라는 이름의 프로젝트를 시작합니다. 

```cmd
(seminar) > django-admin startproject seminar
```

그럼 snulion8th 폴더 아래에 seminar라는 폴더가 생기고, 그 안에는 manage.py를 비롯한 여러 파일들이 포함된 seminar라는 폴더가 하나 더 생기게 될거에요.

<img width="300" alt="스크린샷 2020-04-19 오후 4 55 10" src="https://user-images.githubusercontent.com/43427306/79682611-a4b3b980-825e-11ea-8d21-d051fd07a04f.png">

우선은 seminar 폴더로 들어가서, manage.py 파일을 이용하여 서버를 켜봅시다.
(이 때 터미널 상의 위치는 ls를 입력했을 때, manage.py 가 뜨는 위치여야 합니다! 그렇지 않으면 manage.py 라는 파일을 찾을 수 없다는 에러가 뜰거에요) 

```cmd
(seminar) > cd seminar
(seminar) > python manage.py runserver
```

웹브라우저에서 주소창에 localhost:8000을 입력합니다. 다음과 같은 화면이 생겼나요 ?

![image](https://user-images.githubusercontent.com/43427306/74297717-0f420800-4d8b-11ea-83ab-b488a8aaeeca.png)<br>

혹시 다음과 같은 에러가 뜨는 분들은, <br>

![migration error](https://user-images.githubusercontent.com/44080404/81030388-9d79e600-8ec3-11ea-9baf-f0d74c4d5531.png)

다음과 같이 입력한 후, 다시 서버를 켜시면 됩니다. (아직은 위의 에러에 대해서 크게 신경쓰지 않으셔도 괜찮습니다. 이 에러가 발생하는 이유에 대해서는 조금 있다가 더 자세히 알아볼게요!)

```cmd
(seminar) > python manage.py migrate
```

만들어진 프로젝트의 구조를 자세히 보면 다음과 같이 생겼습니다. 

<img width="200" alt="스크린샷 2020-04-19 오후 5 11 20" src="https://user-images.githubusercontent.com/43427306/79682868-cc0b8600-8260-11ea-81c4-8771f73e252c.png">

'seminar/seminar'폴더 안에는 manage.py 파일 외에도 settings.py, urls.py 등의 파일들이 생겼는데요, 프로젝트가 동작하기 위해서 필수적인 파일들을 Django에서 자동적으로 생성해준 것입니다. 앞으로 크게 건드리지 않아도 되는 파일들도 존재하긴 하지만, 각각의 역할이 궁금하다면 아래의 간단한 설명을 참고해주세요! 

> __init__.py : Python으로 하여금 이 디렉토리를 패키지처럼 다루라고 알려주는 용도의 단순한 빈 파일<br>
> asgi.py / wsgi.py : 장고와 웹 서버가 통신을 하기 위한 규약들을 지원해주는 파일 (HTTP, HTTP/2 및 WebSocket 등의 프로토콜을 지원)<br>
> settings.py : 장고 프로젝트의 설정을 기록/변경 가능한 파일<br>
> urls.py : 장고로 접근하는 URL을 URL 규칙을 보고 그에 맞는 View를 연결시켜주는 기능을 하는 파일<br>
> manage.py : 장고의 다양한 명령어를 실행하기 위한 파일<br>
> db.sqlite3 : 장고에서 기본적으로 제공해주는 데이터베이스<br>

이 중 `settings.py` 에서는 프로젝트 설정과 관련해서 할 수 있는 일들이 많습니다. 우리 프로젝트의 언어와 시간대를 한국에 맞추어 봅시다. 

이렇게 쓰여 있는 코드 두 줄을
```python
# settings.py
...
LANGUAGE_CODE =  'en-us'

TIME_ZONE =  'UTC'
...
```
이렇게 바꿔 주시면 됩니다!
```python
# settings.py
...
LANGUAGE_CODE =  'ko'

TIME_ZONE =  'Asia/Seoul'
...
```
저장한 후 페이지를 새로고침해 보면
![image](https://user-images.githubusercontent.com/43427306/74297891-8aa3b980-4d8b-11ea-81af-3e8eca0e0510.png)
프로젝트의 언어가 한국어로 바뀐 것을 확인할 수 있습니다. 

### 새 앱 만들기
> **Django 앱이란?** 프로젝트를 기능 단위로 쪼갠 덩어리입니다. 하나의 프로젝트 안에는 하나의 웹사이트를 구성하는 여러 앱이 존재할 수 있습니다.

`feedpage`라는 이름의 앱을 만들어 봅시다. 만들기 전에 control-C를 눌러 서버를 잠시 꺼 주세요!

```cmd
(seminar) > django-admin startapp feedpage
```

`snulion8th/settings.py`에 이 프로젝트에서 `feedpage`라는 앱을 사용할 것이라고 알려 줍시다.
```python
# settings.py
...
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'feedpage.apps.FeedpageConfig',  #추가, 줄여서 'feedpage'라고만 적어도 된다는 비밀 아닌 비밀
]
...
```
자 다음으로는 MTV라는 개념에 대해서 맛보기를 해볼텐데요, 당장은 이해가 안되는 개념이 있더라도 그러려니 하고 따라와주세요 :) 금방 자세한 설명을 해드리겠습니다! 

#### template
![image](https://user-images.githubusercontent.com/43427306/74299303-92655d00-4d8f-11ea-955c-483b85eacb4d.png)<br>

`feedpage` 폴더 안에 `templates` 폴더를 만들고, 다시 그 안에 `feedpage` 폴더를 만든 다음 `index.html` 파일을 만들어 줍니다. 

> **왜 굳이 `feedpage`라는 폴더를 또 만드나요?**
> 
> `feedpage/templates/feedpage` 라고 만들 필요 없이, 그냥 `feedpage/templates` 에 넣어도 되지 않을까? 라고 생각할지도 모릅니다. 그러나 이것은 별로 좋은 생각이 아닙니다. Django 는 이름이 일치하는 첫번째 template 을 선택하는데, 만약 동일한 template 이름이 다른 어플리케이션에 있을 경우 Django 는 이 둘간의 차이를 구분하지 못합니다. Django 에게 정확한 template 을 지정하기 위해서 가장 편리한 방법은 _이름공간_ 으로 구분짓는 것인데, 어플리케이션의 이름으로 된 디렉토리에 이러한 template 들을 넣으면 됩니다. [출처](https://docs.djangoproject.com/ko/2.1/intro/tutorial03/)

`index.html` 안에는 쓰고 싶은 말을 써 줍시다. 지금까지 공부한 html 지식을 활용해 보아요! 

```html
<!-- index.html -->

<!DOCTYPE html>
<html>
  <head>
    <meta charset='utf-8'>
    <title>snulion</title>
  </head>
  <body>
    <h1>Hello World!</h1>
  </body>
</html>
```

#### view
다음으로는 Django에게 방금 만든 Hello World를 보여 달라고 요청하는 view를 만들어 봅시다.
```python
# feedpage/view.py
...
def index(request):
    return render(request, 'feedpage/index.html')
```
#### url
```python
# seminar/urls.py
...
from django.contrib import admin
from django.urls import path
import feedpage.views      #추가

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', feedpage.views.index, name='index'),   #추가
]
```
여기까지 작업한 내용을 저장해주세요(auto save를 켜두면 편리해요 ! )

다음 명령으로 서버를 다시 켜봅시다.
```bash
$ python manage.py runserver
```
그리고 localhost:8000에 들어가서 방금 index.html에 적은 코드가 뜨는 것을 확인해 주세요.

![image](https://user-images.githubusercontent.com/22510942/54982555-6bbefc00-4fee-11e9-9aa9-59c59029e85b.png)

## Github에 내 프로젝트 올리기
자 이제 작업한 내용을 github에 올려봅시다.
먼저 현재 위치에서 `.gitignore`라는 이름의 파일을 만들어 줍니다. 파일 안에는 아래와 같은 내용들을 적어 주세요.
* [`.gitignore`가 왜 필요한가요?](https://help.github.com/en/articles/ignoring-files#create-a-local-gitignore)<br>
* 참고) https://gitignore.io/api/django


```cmd
$ vim .gitignore
```

```.gitignore
*.log
*.pot
*.pyc
__pycache__/
local_settings.py
db.sqlite3
media
```

이제 지금까지 만든 프로젝트를 깃허브에 올려 봅시다. 현재 본인 이름으로 된 브랜치에서 작업하고 있는지 다시한번 확인해주세요 !

```cmd
(seminar) > git add .
(seminar) > git commit -m "1-django-seminar project seminar created"
(seminar) > git push
```
다시 여러분의 `snulion8th` 레포지토리 페이지의 여러분 브랜치에 보면, 여러분이 방금 만든 프로젝트의 코드가 올라와 있는 것을 보실 수 있을 거예요! 

## MTV 개념 설명
[MTV, CRUD 뿌시기](https://drive.google.com/file/d/1_Sf0NHRT5KblLDGxWyILVw0KnW27wKlI/view?usp=sharing)

## MTV 패턴 실습
#### 시작 전에
`feeds/`로 시작하는 url로 들어오는 요청은 모두 feedpage 앱에서 처리하도록 합시다. 장고에서는 반드시 경로의 끝에 `/`를 써 주어야 합니다.  
```python
# seminar/seminar/urls.py 
...
from django.contrib import admin
from django.urls import path
import feedpage.views
from django.conf.urls import include # 새로 추가

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', feedpage.views.index, name='index'),
    path('feeds/', include('feedpage.urls')), # 항상 끝에도 쉼표를 붙여 줍시다
]
```
include() 함수는 다른 URLconf 들을 참조할 수 있도록 도와줍니다. Django 가 함수 include() 를 만나게 되면, URL 의 그 시점까지 일치하는 부분을 잘라내고, 남은 문자열 부분을 후속 처리를 위해 include 된 URLconf 로 전달합니다. <br><br>
이제 에디터에서 혹은 터미널에서 `feedpage/urls.py` 를 생성합니다.
```python
# seminar/feedpage/urls.py
from django.urls import path
from feedpage import views

urlpatterns = [
    path('', views.index, name='index'),
]
```
#### Model
```python
# seminar/feedpage/models.py
from django.db import models
from django.utils import timezone # 장고는 created_at과 updated_at을 알아서 만들어 주지 않음. id는 만들어 줌

# Create your models here.
class Feed(models.Model): # 모델 클래스명은 단수형을 사용 (Feeds(x) Feed(O))
    # id는 자동 추가
    title = models.CharField(max_length=256)
    content = models.TextField()
    created_at = models.DateTimeField(default=timezone.now)
    updated_at = models.DateTimeField(blank=True, null=True)

    def update_date(self): # 나중에 수정할 때 사용
        self.updated_at = timezone.now()
        self.save()

    def __str__(self):
        return self.title
```
<details>
<summary>MTV 패턴에서 "속성"과 "행동"을 보았습니다. Feed의 "속성"과 "행동"은 무엇일까요?</summary>
<br>
<div markdown="1">
Feed의 "속성": title, content, created_at, updated_at <br>
Feed의 "행동": update_date(self), __str__(self)
</div>
</details>

모델을 수정했으니 터미널에서 migrate를 해 줍시다. 
> **migrate를 하는 이유?** <br><br>
> 모델에 맞게 데이터베이스를 변화시켜주기 위함입니다!

```bash
$ python manage.py makemigrations  # 내가 짠 파이썬 코드를 DB가 알아들을수 있게 번역하는 명령어
$ python manage.py migrate  # migrate는 DB에 그 내용을 적용하라는 명령어
```


#### View
```python
# seminar/feedpage/views.py
from django.shortcuts import render
from .models import Feed # 추가. (참고: .models == feedpage.models)

def index(request): # 원래 있던 index 함수 수정.
    feeds = Feed.objects.all()
    return render(request, 'feedpage/index.html', {'feeds': feeds})
```

render의 세 번째 인자인 {'feeds': feeds} 는 context(optional)로서, dict type 객체를 사용하고 있습니다.<br>
view에서 사용하던 python 변수를 html 템플릿으로 넘겨주는 역할을 합니다.(key: 템플릿 변수, value: view의 python 변수)

#### Template
```html
<!-- seminar/feedpage/templates/feedpage/index.html -->
...
<body>
    <h1>feed page</h1>
    {% for feed in feeds %} 
      <div style="border: 1px solid grey;">
        <a href="/feeds/{{ feed.id }}">더보기</a>
        <p>{{ feed.title }}</p>
        <p>{{ feed.content }}</p>
      </div>
    {% endfor %} <!-- for를 end시킨다는 뜻! 여기서는 들여쓰기로 끝을 못 내니 -->
</body>
...
```
#### seeding <br>
자 MTV를 만졌으니 이제 서버를 켜서 확인해볼까요 ??

```cmd
$ python manage.py runserver

서버를 켜서 확인해 봐도 feedpage라는 제목밖에 안 보입니다. 아직 feed 데이터가 없기 때문이에요! Django 쉘에서 직접 데이터를 추가해 봅시다. 우선 터미널에서 control-C를 눌러 서버를 꺼주세요

```bash
$ python manage.py shell
>>> from feedpage.models import Feed
>>> Feed.objects.all()
>>> Feed.objects.create(title='title1', content='hello1')
>>> Feed.objects.get(id=1)
...
>>> exit()
```
다시 서버를 켜서 피드 목록이 잘 뜨는지 확인해 봅시다. 
```bash
$ python manage.py runserver
```

#### Faker사용!
<details>
<summary>시드 데이터를 일일이 만들기 귀찮다면?</summary>
<br>
<div markdown="1">
이럴 때 쓰는게 faker 라는 패키지입니다.
코딩을 할 때 필수적으로 알아야하는 것은 아니지만, 
가짜 데이터를 마구 생성해주는 기능을 가지고 있어서 
방대한 데이터로 웹사이트를 시뮬레이션 하는 것이 필요할 때 특히 유용하게 쓰일 수 있겠죠. 

가상환경에 들어와 있는 상태에서, 터미널에 다음과 같이 입력해 주세요.
```bash
$ pip install faker
```
잘 설치가 되었다면 faker가 어떻게 돌아가는지 한 번 구경해 볼게요.
```bash
$ python manage.py shell
```
```python
>>> from faker import Faker 
>>> myfake = Faker()
>>> myfake.name()
'Danielle Wilson'
>>> myfake.address()
'930 Adams Junction Apt. 939\nDennisshire, GA 59836'
>>> myfake.text()
'Head expert station American among attack. Resource kitchen public list production by such information. Room world guess animal anyone always.'
```

한국어도 가능합니다.
```python
>>> myfake_kr = Faker('ko_KR')
>>> myfake_kr.address()
'서울특별시 종로구 역삼로 (유진최동)'
>>> myfake_kr.name()
'안수진'
```
그러면 이제 한국어로 임의의 Feed를 생성할 수도 있습니다.
```python
>>> from feedpage.models import Feed
>>> Feed.objects.create(title=myfake_kr.bs(), content=myfake_kr.text())
<Feed: 장려하는 24/7 매트릭스>
```
이제 쉘을 끄겠습니다.
```python
>>> exit()
```
다시 서버를 켜서 faker로 만든 피드를 확인합니다. 
```bash
$ python manage.py runserver
```
피드 100개, 1000개를 한꺼번에 만들고 싶다면 어떻게 할까요? 
```python
# seminar/feedpage/models.py
...
from faker import Faker # 추가

class Feed(models.Model):
    ...
    def seed(count): # 추가
            myfake = Faker('ko_KR')
            for i in range(count):
                Feed.objects.create(
                    title=myfake.bs(),
                    content=myfake.text()
                )
...
```
```bash
$ python manage.py shell
>>> from feedpage.models import Feed
>>> Feed.seed(20)
>>> exit()
```
다시 서버를 켜서 새로 생긴 피드 20개를 확인해 봅시다!

[faker 더 알아보기](https://github.com/joke2k/faker) <br>
위의 링크로 들어가시면 더 많은 faker 메소드들을 보실 수 있습니다.
</div>
</details>

## CRUD 구현하기
> **CRUD란?** <br><br>
> 대부분의 컴퓨터 소프트웨어가 가지는 기본적인 데이터 처리 기능인 Create(생성), Read(읽기), Update(갱신), Delete(삭제)를 묶어서 일컫는 말이다. 사용자 인터페이스가 갖추어야 할 기능(정보의 참조/검색/갱신)을 가리키는 용어로서도 사용된다. (출처: 위키피디아) <br><br>

#### Create(new)
`index.html` 파일에 새 feed를 만들 수 있는 페이지로 가는 경로를 추가합니다.
```html
# feedpage/templates/feedpage/index.html
...
<body>
    <h1>feed page</h1>
    <a href="/feeds/new">new feed</a> 
...
```
하지만 아직 `/new` 경로가 존재하지 않죠. `feedpage/urls.py`에서 새 경로를 추가해 봅시다. 
```python
# feedpage/urls.py
...
urlpatterns = [
    path('', views.index, name='index'),
    path('new/', views.new, name='new'), # 추가
]
```

<details>
<summary>url patterns에 name을 쓰는 이유?</summary>

```python
# feedpage/urls.py
...
path('new/', views.new, name='new') # 이렇게 했을 때 
```

```html
# index.html
...
<a href="/feeds/new">new feed<a> # 이렇게 하는 대신
<a href="{% url 'new' %}">new feed</a> # 이렇게 사용 가능
```

</details>

`/new`로 들어오는 요청을 처리해 주는 함수를 만들어 주세요. 
```python
# feedpage/views.py
...
def new(request):
    return render(request, 'feedpage/new.html')
```
에디터에서 혹은 터미널에서 `feedpage/templates/feedpage/new.html` 파일을 생성해 주세요. 
```html
<!-- ./feedpage/templates/feedpage/new.html -->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>snulion</title>
  </head>
  <body>
    <h1>new feed</h1>
    <form action="/feeds/" method="POST">
      {% csrf_token %}
      <p>title</p>
      <input name="title" /> <br />
      <p>content</p>
      <input name="content" /> <br />
      <input type="submit" value="submit" />
    </form>
  </body>
</html>
```

> **http 메소드란?** 클라이언트와 서버 사이에 이루어지는 요청(Request)과 응답(Response) 데이터를 전송하는 방식

> **csrf_token이란?** CSRF 공격(Cross Site Request Forgery)은 웹 어플리케이션 취약점 중 하나로, 인터넷 사용자(희생자)가 자신의 의지와는 무관하게 공격자가 의도한 행위(수정, 삭제, 등록 등)를 특정 웹사이트에 요청하게 만드는 공격

```python
# feedpage/views.py
from django.shortcuts import render
from .models import Feed
from django.shortcuts import redirect # 추가
...
# index 함수 코드 변경
def index(request):
    if request.method == 'GET': # index
        feeds = Feed.objects.all()
        return render(request, 'feedpage/index.html', {'feeds': feeds})
    elif request.method == 'POST': # create(form을 이용하여 submit한 형태) 
        title = request.POST['title']
        content = request.POST['content']
        Feed.objects.create(title=title, content=content)
        return redirect('/feeds') 
```
참고로 
```python
Feed.objects.create(title=title, content=content)
```
이 코드를
```python
new_feed = Feed(title=title, content=content)
new_feed.save()
```
이렇게 바꾸셔도 똑같이 작동합니다.

> **render? redirect?** <br><br>
> render는 템플릿을 불러오고, redirect는 url로 이동


#### Read(show)
```python
# feedpage/urls.py
...
urlpatterns = [
    path('', views.index, name='index'),
    path('new/', views.new, name='new'),
    path('<int:id>/', views.show, name='show'), # 추가
    # path를 불러온 후, <converter:name> 형태로 사용
]
```
```python
# feedpage/views.py
...
def show(request,id):
    feed=Feed.objects.get(id=id)
    return render(request,'feedpage/show.html',{'feed':feed})

```
에디터 혹은 터미널에서 `feedpage/templates/feedpage/show.html` 생성
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>snulion</title>
  </head>
  <body>
    <div>
      <a href="/feeds">home</a>
      <p>{{ feed.title }}</p>
      <p>{{ feed.content }}</p>
    </div>
  </body>
</html>
```

#### Delete(delete)
> 현재 html form은 GET, POST만 지원합니다. 
```python
# feedpage/urls.py
...
urlpatterns = [
    path('', views.index, name='index'),
    path('new/', views.new, name='new'),
    path('<int:id>/', views.show, name='show'),
    path('<int:id>/delete', views.delete, name='delete'), # 추가
]
```
```python
# feedpage/views.py
...
def delete(request, id):
    feed = Feed.objects.get(id=id)
    feed.delete()
    return redirect('/feeds')
```
```html
<!-- feedpage/templates/feedpage/index.html -->
<h1>feed page</h1>
<a href="/feed/new">new feed</a>
{% for feed in feeds %}
  <div style="border: 1px solid grey;">
    <a href="/feeds/{{ feed.id }}">더보기</a>
    <a href="/feeds/{{ feed.id }}/delete">삭제</a> <!-- 추가 -->
...
```

#### 템플릿 상속
`index.html`, `new.html`, `show.html` 세 파일에서 중복되는 코드가 많이 있습니다. html 파일을 만들 때마다 그것들을 일일이 써 줘야 하는 것은 매우 귀찮은 일이기 때문에, Django에서는 **템플릿 상속**이라는 기능을 제공합니다. 

`templates` 폴더 **바로 아래** 에 `base.html`이라는 파일을 만들어 주세요. 그리고  재사용할 코드를 적어 줍시다. 
```html
<!-- feedpage/templates/base.html -->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>snulion</title>
  </head>
  <body>
  {% block content %}
  {% endblock %}
  </body>
</html>
```
`index.html`, `new.html`, `show.html`에서 `base.html`파일과 중복되는 코드를 지우고 남은 코드 위아래에 다음과 같은 코드를 적어 줍시다.
```html
{% extends 'base.html' %}

{% block content %}
<-- 보여줄 코드 -->
{% endblock content %}
```
`base.html`에서 `<body>` 태그 안의 코드들도 상속받을 수 있습니다. 깃허브나 스택오버플로우에서 볼 수 있는 헤더를 만들어 봅시다.
```html
<!-- feedpage/templates/base.html -->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>snulion</title>
  </head>
  <!-- 추가 -->
  <header style="width: 100%; background-color: mediumslateblue; color: white; text-align: left;">Snulion Feed Page</header>
  <body>
  {% block content %}
  {% endblock %}
  </body>
</html>
...
```

이제 서버를 켜서 제대로 작동되는지 한번 확인해보세요. 
```bash
$ python manage.py runserver
```

마지막으로 여러분이 지금까지 작업한 내용을 커밋&푸시하고 마치겠습니다.

```bash
$ git add .
$ git commit -m "1-django-seminar CRUD"
$ git push
```

## HTTP method

request를 보낼 때 항상, url과 method를 함께 보내주는 것을 보았습니다 (default는 GET). HTTP method에는 8가지 종류가 있는데 통신의 방법이 각자 다르고 주로 사용되는 상황이 있습니다. (Ex> DELETE는 삭제할 때 사용)

| HTTP Method |    요약    |                             설명                             |
| :---------: | :--------: | :----------------------------------------------------------: |
|   **GET**   |    줘라    | url에 정보를 담아 보내게 되는데, 데이터를 보낼 때 권장되는 방법은 아님<br />(URL뒤에 ?가 생기면서 파라미터들이 붙는데 이를 쿼리스트링이라 함) |
|  **POST**   | 만들어달라 | POST는 데이터가 숨겨져서(body안) 보내진다. 많은 양의 데이터를 보내는 데에 적합 |
|   **PUT**   |  바꿔달라  | POST와 유사한 구조를 가진다. 전체 교체, 자원내 모든 필드영역 필요 |
| **DELETE**  |  지워달라  |                    지정한 리소스를 삭제함                    |
|  **PATCH**  |  바꿔달라  |             부분 교체, 자원내 일부 필드영역 필요             |

이 정도가 자주 쓰이는데 최소 요약 정도는 숙지하고 있는 것을 추천합니다. :—)

## 장고 1주차 과제 안내
### Update(edit) 구현하기
**1. index.html에 '더보기'를 클릭하면**
![edit1](https://user-images.githubusercontent.com/44080404/81252619-54f82f00-9061-11ea-8cec-8627256531ed.png)
**2. 각 피드별로 ```home```버튼 옆에 ```edit``` 버튼을 만들고, 이를 클릭하면**
![edit2](https://user-images.githubusercontent.com/44080404/81252621-56c1f280-9061-11ea-8716-135afe4fa267.png)
**3. title, content를 수정하여 저장할 수 있게끔!**
![edit3](https://user-images.githubusercontent.com/44080404/81252624-57f31f80-9061-11ea-8424-e779248a781f.png)


