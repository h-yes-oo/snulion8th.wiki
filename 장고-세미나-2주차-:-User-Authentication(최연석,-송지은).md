# 지난주 내용 짚고가기

> 2주차에 배운 CRUD 내용 중에 어려웠던 부분, 질문이 많았던 부분들을 한 번 더 짚고 넘어가요!

우선 지난주 세미나와 과제 내용을 commit, push하지 않은 분들은 하고 시작해요!

```bash
git add .
git commit -m "2-CRUD-homework"
git push
```



## 숲을 보자

지난주에 짠 코드를 다시 살펴보면서, 각 부분이 어디에 해당하는지 큰 그림과 연결지어봅시다.

![django flow](http://1.bp.blogspot.com/-8lXU9M4m_sk/VWWMHFSSLOI/AAAAAAAAAEI/fL_JeVFMuCM/s640/djangoExample.png)

## 나무를 보자

### render vs redirect?

지난 주에 작성한 view 함수를 보면 로직이 끝나는 마지막에 render 함수를 리턴하거나, redirect 함수를 리턴하는 코드를 보셨을 겁니다. 둘다 페이지를 보여주는 명령인 것 같은데, 차이는 무엇일까요? 

index 함수를 예시로 알아볼게요

``` Python
def index(request):
    if request.method == 'GET':
        feeds = Feed.objects.all()
        return render(request, 'feedpage/index.html', {'feeds': feeds})

    if request.method == 'POST':
        title = request.POST['title']
        content = request.POST['content']
        Feed.objects.create(title=title, content=content)
        return redirect('/feeds')
```

GET 방식의 요청이 들어오면, 함수는 'feedpage/index.html' 경로의 파일을 인자로 받아서 브라우저로 보내줍니다.

즉, 가운데 보이는 경로는 프로젝트 폴더 안에서의 template 파일의 상대 경로를 의미하고있습니다. 세번째 인자로는 해당 템플릿 안에 어떤 데이터를 뿌려줄 것인지를  dictionary 형태로 주입해주고 있네요.

그럼 이번에는 redirect를 알아보죠. POST 방식으로 요청이 들어오게 되면,  데이터를 db에 저장하고 redirect 함수를 리턴하고 있습니다.  redirect 함수 안에도 인자로 경로가 들어있네요. 하지만 위에서 본 경로랑 생김새가 조금 다릅니다.

이 경로는 우리가 urls.py에 브라우저에서 url 주소를 매핑하는 주소입니다. http request 자원의 경로와 파일의 경로는 아주 다른 것이죠. 그럼 '/feeds'를 요청하면 어디로 가게 될까요? 기본적으로 redirect에 적힌 url은 GET 방식의 request로 전달이 되고 '/feeds'와 매핑이 되어있는 index함수가 다시 실행이 됩니다.

그럼 결과적으로 위에서 작성된 render함수가 이제서야 불리게 되어 이번에는 feed가 하나 추가된 채로 페이지를 브라우저에 띄울수 있게 된 것입니다. 



### alert 메세지 넣기

삭제와 같은 파괴적인 행위를 할 때는 사용자에게 경고를 주는 것이 좋습니다. 피드를 삭제할 때 경고창이 뜨도록 해봅시다. confirm은 자바스크립트 코드이지만 맛보기로 사용해봅시다!

```html
<!-- index.html -->
<a href="/feeds/{{ feed.id }}/delete" onclick="return confirm('정말 삭제하시겠습니까?')">삭제</a>
```

<br>



---

# User Authentication

오늘 세미나 주제는 유저 인증입니다! 

대부분의 웹 어플리케이션은 기본적으로 사용자를 식별하는 기능을 가지고 있습니다. 사용자는 사이트에서 본인만의 정보를 입력하여 회원가입을하고 그 때 생성한 계정으로 로그인이라는 기능을 통해 다양한 웹 서비스를 이용할 수 있습니다.

서버 입장에서도 사용자들에게 차별화된 서비스를 제공하기 위해서 그들을 식별할 필요가 있겠죠?

하지만 이 유저 인증은 보안과 관련되어 있기 때문에 생각보다 쉬운게 아닙니다.

아마 이 인증과 인가의 과정과 흐름을 보신다면 여러분들도 동의하시게 될 겁니다.

![authentication se](https://user-images.githubusercontent.com/42382027/82104470-0548f000-9752-11ea-9e4f-134476080a18.png)


아이디랑 비밀번호만 확인하면 되는 건줄 알았는데 서버단에선 저렇게 복잡한 인증과정이 일어나고 있었네요. 원래는 token을 다루는 방법까지 전부 개발자의 몫이지만 걱정하실 필요없습니다. 우리에겐 장고가 있기 때문이죠!

장고는 웹 개발에 필요한 많은 것들을 제공한다고 했었죠?  유저 모듈 또한 장고가 제공해주는 기본 옵션에 해당합니다. 

그러니 사용법을 간단히 익힌다면 손쉽게 유저 모델을 다루 실 수 있습니다!



## 오늘의 목표

지금 우리의 feed page는 다음과 같은 특징을 갖습니다.

- 누구나 feed를 작성하고, 수정하고, 볼 수 있다.

- 사용자를 구분하지 않기 때문에, 어떤 feed를 누가 작성했는지 알 수 없다.

<br>



페이스북이나 인스타그램처럼 사용자가 계정을 생성하고, 계정을 이용하여 활동할 수 있도록 지금의 feed page를 바꾸어 봅시다.

오늘 세미나를 무사히 따라오신다면, 다음과 같은 기능들이 완성되어 있을 거에요.

- 회원가입을 통해 계정을 생성할 수 있다.
- 가입한 계정으로 로그인, 로그아웃할 수 있다.

<br>



다음시간에 1:N을 배우고 나면, 다음과 같은 기능까지 더할 수 있어요.

- feed의 작성자가 자동으로 저장되고 보여진다.

- 내가 작성한 feed는 나만 수정, 삭제할 수 있다.
- (로그인한 사용자만 feed page를 볼 수 있다.) ???

<br>



## Django Authentication

Django는 기본적으로 **인증 체계(authentication system)**를 내장하고 있습니다. 이 시스템에는 다음과 같은 두 가지 부분이 모두 포함되어있습니다.

- **인증** *authentication*
  - 사용자가 자신이 주장하는 사람이 맞는지 확인한다. *"나 누구인데 확인 좀..."*
  - 로그인, 로그아웃, 회원가입
- **권한** *authorization*
  - 신원이 확인된 사용자가 무엇을 할 수 있도록 허락할지를 설정한다. *"나 이거 해도 돼요?"*
  - 내 글만 수정/삭제할 수 있음, 그룹 멤버만 포스트 접근 권한이 있는 경우, ...

<br>



Django auth가 어디에 들어있는지 직접 눈으로 확인해봅시다. 

`settings.py` 안에서 찾아볼 수 있는 아래 부분들이 모두 authentication과 관련된 부분입니다. 

```python
# settings.py
INSTALLED_APPS = [
    ...
    'django.contrib.auth',  # Core authentication framework and its default models
    'django.contrib.contenttypes',  # Django content type system (allows permissions to be associated with models)
    ....

MIDDLEWARE = [
    ...
    'django.contrib.sessions.middleware.SessionMiddleware',  # Manages sessions across requests
    ...
    'django.contrib.auth.middleware.AuthenticationMiddleware',  # Associates users with requests using sessions
    ....
```

<br>



## User Model 사용하기

Django auth에는 `User` 모델도 만들어져 있습니다. 먼저 shell을 켜고 `User` Model을 불러와서 사용해봅시다. 

(터미널에서 가상환경을 켜고 시작하는 것 잊지 마세요!)


```bash
$ python manage.py shell

>>> from django.contrib.auth.models import User # 장고가 제공해주는 User 모델 사용!
>>> user1 = User.objects.create_user('user1', 'a@a.com', 'user1111')
>>> user2 = User.objects.create_user('user2', 'b@b.com', 'user2222')
>>> user3 = User.objects.create_user('user3', 'c@c.com', 'user3333')
>>> exit()
```

`create_user`는 **`User`를 생성할 때 사용하는 특별한 함수(helper function)입니다.** 

여기서 `username` 은 반드시 넣어주어야 하고, `password` 는 필수가 아니지만 특수한 경우가 아니라면 넣어주는 것이 좋습니다. 

<details>
  <summary>왜 create()가 아니라 create_user()를 사용해야하나요?</summary><br>
  <ol>
    <li><strong>Password를 암호화하여 저장해야 한다</strong><br>
      Django는 password를 저장할 때 날 것의 string을 저장하는 것이 아니라, <a href="https://docs.djangoproject.com/en/2.2/topics/auth/passwords/">그에 해당되는 hash만 저장합니다</a>(암호화). create_user()는 이러한 과정을 해주기 때문에 create() 대신 create_user()를 사용해야 합니다.</li>
    <li><strong>Password를 명시하지 않고 create하는 경우 문제가 생긴다</strong><br>create()를 사용하면, password를 명시하지 않는 경우 <a href="https://stackoverflow.com/questions/11544398/user-manager-methods-create-and-create-user">문제가 생길 수 있습니다</a>. create_user()의 경우 set_unusable_password()라는 함수가 실행되어 이러한 문제가 생기지 않습니다.</li>
  </ol>
  (자세한 내용은 연결된 링크를 확인해보세요)
</details>

<br>

User model이 갖고 있는 주요 **field**와 **method**들은 다음과 같습니다.

### 주요 field

- `username` (필수)
- `password` (필수)
- `email`
- `first_name`
- `last_name`

### 주요 method

- **set_password(*raw_password*)**: `raw_password`를 암호화(hash)해서 `password`에 저장한다
- **check_password(*raw_password*)**: `raw_password`가 사용자의 암호가 맞는지 비교한 결과를 `True` 또는 `False`로 알려준다.

장고가 제공해주는 이 User 모델에 대해서 더 궁금하다면 아래 공식문서를 참조해주세요!

[User model 파헤치기](https://docs.djangoproject.com/en/2.2/ref/contrib/auth/#user-model)

<br>



## superuser 생성하기

**superuser**란 모든 권한을 갖는 관리자 계정으로, 근본적으로는 특별한 attribute들을 갖고 있는 `User` 객체입니다. 

아래 사진을 보면 웹 어플리케이션이 인증(Authentication)하는 유저는 4명이 있지만 각각이 할 수 있는 권한(Authorization)은 다릅니다. 

admin 계정으로는 데이터를 생성, 제거, 상세, 수정하는 작업이  모두 가능하겠지요. 

![admin ](https://user-images.githubusercontent.com/42382027/82104496-2ad5f980-9752-11ea-8129-5ed7913a783e.png)
이 관리자 계정 역시도 장고는 제공해주는데요, 다음을 유념하며 터미널에서 `superuser`를 하나 생성해봅시다.

- `password`를 입력할 때 화면에 보이지 않아도 입력되고 있으니 걱정하지 마세요!

- 개인적으로 `password`는 기억하기 쉬운 `q123123123`를 추천합니다. 

```bash
$ python manage.py createsuperuser

사용자 이름: superuser1
이메일 주소: super@super.com // email은 입력하지 않아도 됩니다.
Password: 
Password (again): 
Superuser created successfully.
```

<br>

`superuser`가 진짜 `User` 객체인지 shell을 켜서 확인해봅시다.

```bash
$ python manage.py shell

>>> from django.contrib.auth.models import User
>>> superuser1 = User.objects.get(id=4)
>>> user1 = User.objects.get(id=1)
>>> user1.is_superuser
>>> superuser1.is_superuser
>>> exit()
```

<br>



서버를 켜서 `/admin` url로 접속해보면, 관리자 페이지가 나올 거에요.

방금 만든 username과 password를 입력하여 로그인해봅시다.

<br>



장고에서는 이처럼 컨텐츠를 편집할 수 있는 통합적인 admin 인터페이스를 자동으로 만들어줍니다.  

이 페이지는 사이트 방문자를 위한 것이 아니라, *사이트 관리자(우리들!!)를 위한 것*입니다. 이 페이지에서는 관리자 계정으로 (코딩 없이) **모델 객체(object)를 추가, 수정, 삭제하는 등의 작업**을 편리하게 할 수 있습니다. 

>  다른 웹프레임워크를 사용하면 admin 페이지를 별도로 만들어야 합니다. 때문에 장고가 제공하는 admin 페이지는 다른 프레임워크와 차별화되는 장고의 강력한 장점이라고 할 수 있겠죠.

<br>



이전 시간에 db에 데이터(객체)를 저장하는 방법이 3가지가 있다고 했죠? 

- django-shell을 통해서
- 프론트의 입력 폼을 통한 통신을 통해서
- **admin 페이지를 통해서**

자, 그럼 이번에는 마지막 방법으로 admin 페이지에 우리가 직접 관리할 모델을 등록하고 가장 쉽게 CRUD를 실습해봅시다.

먼저, feedpage 앱 폴더 안에 있는 `admin.py`파일에 다음과 같이 모델을 등록해주세요. 

```python
# admin.py
from django.contrib import admin
from .models import Feed   # 추가

admin.site.register(Feed)   # 추가
```

다시 `/admin`에 접속해보면, `Feed` 객체들을 자유롭게 열람하고, 생성, 수정, 삭제할 수 있습니다.
(User 객체도 shell에서 코딩을 하지 않고 여기서 생성 및 관리할 수 있겠죠?)

<br>

## User Model 확장하기

Django auth가 제공하는 `User` Model은 단 하나입니다. 이 `User` Model은 훌륭하지만, 최소한의 기본적인 기능만 제공하기 때문에 각각의 웹 어플리케이션 설계에 맞춰 *수정해야 할 일이 생기기도 합니다*. 하지만 이 `User` Model을 수정하는 것은 생각만큼 쉽지 않습니다. 

<details>
  <summary>왜요?</summary><br>
  다음과 같은 이유에서 django 소스 파일은 직접 고쳐서 쓰지 않는 게 좋습니다. 
  <ul>
    <li>Django가 업그레이드되어 새로운 버전이 올라올 때마다 수정한 부분을 매번 직접 챙겨야한다.</li>
    <li>연계되어 동작하는 다른 기능에 부작용을 일으킬 여지가 있다.</li>
  </ul>
</details>


따라서 커스터마이징이 필요한 경우, `User` Model을 변경하지 않고 **확장**해야 합니다.

우리는  `One-To-One` 모델링을 이용하여 기존의 `User` 모델에는 정의되지 않은 `college`와 `major`라는 **field를 추가**해보도록 하겠습니다. 



그 전에 우리는 유저인증과 회원관리 기능을 담당하는 모듈을 따로 만들기 위해서 accounts라는 앱을 생성해 보겠습니다.

``` shell
django-admin startapp accounts
```

앱을 만들어준 후 `settings.py`에서 project에 추가해줍시다.

``` python
# seminar/settings.py
INSTALLED_APPS = [
    ...
    'accounts.apps.AccountsConfig', #추가
]
```

```python
# accounts/models.py
from django.db import models
from django.utils import timezone
from faker import Faker
from django.contrib.auth.models import User   # 추가

...
class Profile(models.Model):   # 추가
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    college = models.CharField(max_length=20, blank=True)
    major = models.CharField(max_length=20, blank=True)
```

### 코드 뜯어보기

- `OneToOneField`

`Profile` 모델은 단순히 `User` 모델에 field를 추가하기 위해 사용한 것이므로, **하나의 유저는 반드시 하나의 프로필만을 갖게 됩니다**. 이런 경우에는 `OneToOneField` 를 사용합니다.

위와 같이 코드를 작성하면 데이터베이스에는 **User이라는 테이블과 Profile이라는 테이블이 존재**하며, `Profile` 테이블의 객체는 `User` 테이블의 객체와 **반드시 한 번만 매칭**됩니다.



![onetoone](https://user-images.githubusercontent.com/42382027/82104473-0843e080-9752-11ea-98b2-8bea1fd9f01a.jpg)



여기서 `Profile` 객체 `profile1`이 `User` 객체 `user1`과 매칭되어 있다면, `profile1.user` 을 통해 `user1`에 접근할 수 있을 뿐만 아니라, `user1.profile` 을 통해 `profile1`을 데려올 수 있게 됩니다. `User` 모델에 `profile = models.OneToOneField(Profile, on_delete=models.CASCADE)` 와 같은 *field를 추가하지 않아도*, `Profile` 모델에 작성한 `OneToOneField`가 알아서 이러한 접근(`.profile`)이 가능하게 해주는 것이죠!

- `on_delete=models.CASCADE`

 `Profile` 객체와 연결되어있는 `User` 객체가 삭제되는 경우, 그 `Profile` 객체도 삭제되도록 합니다.

<br>



모델 객체를 출력할 때 우리가 원하는 정보를 예쁘게 보여주기 위해 다음과 같은 `__str__` 함수도 추가해봅시다. 

```python
# accounts/models.py
...
class Profile(models.Model):
    ...
    
    def __str__(self):   # 추가
        return 'id=%d, user_id=%d, college=%s, major=%s' % (self.id, self.user.id, self.college, self.major)
        # 아래 코드와 동일함
        # return 'id=' + self.id + 'user_id=' + self.user.id + ', ' + 'college=' + self.college + ', ' + 'major=' + self.major
```

> *[python 알고가기]* 
>
> **String Formatting이란?**  python 문법으로, 문자열 내에 어떤 값을 삽입할 때 사용하는 방법입니다. `%d`는 정수를 삽입할 때, `%s`는 문자열을 삽입할 때 사용합니다. 
>
> 위 코드에서 주석처리된 부분처럼 문자열을 연결하는 방식(*string concatenation*)을 사용해도 되지만, 코드가 복잡할수록 **가독성과 편리함**의 측면에서 string formatting을 사용하는 것이 좋습니다. 

<br>

그럼 다시 한번 User 모델을 만들어 보겠습니다. 

새로운 모델을 만들었으니, 테이블을 만들기 위한 작업으로 migration을 해줘야겠죠?

```
python manage.py makemigrations
python manage.py migrate
```

``` shell
python manage.py shell
from django.contrib.auth.models import User 
from accounts.models import Profile

user123 = User.objects.create_user("ys", "ys@ys.com", "123123")
User.objects.all()

Profile.objects.all() # 빈 값. 프로필 객체를 생성한 뒤 두 객체를 이어주자.
profile123 = Profile.objects.create(user=user123) # college와 major은 blank=true이니 없어도 객체 생성 가능

profile123.user # user123
user123.profile # profile123

# Profile123에 college, major를 update 쿼리로 채워넣어보자
Profile.objects.update(user=user123, college="snu", major="naoe")

user123.profile.college # "snu"
user123.profile.major # "naoe"
```

`User`와 `Profile`을 각각 생성하여 직접 둘을 연결 시켜주었습니다. 불편하지 않으신가요?

`OneToOneField`를 사용하여 `User`과 `Profile`을 연결시켜주었지만, `User` 객체가 생성되었을 때 자동으로 이와 연결된 `Profile` 객체가 생성되지는 않습니다. `User` 객체를 생성했을 때 자동으로 `Profile`을 생성해준다면 얼마나 좋을까요?

이렇게 되도록 하기 위해서 `User` 객체가 생성 또는 수정될 때마다, 그에 대응되는 `Profile` 객체도 생성 또는 수정되도록 하는 함수를 만들어봅시다.

```python
# accounts/models.py
from django.db import models
...
from django.db.models.signals import post_save  # 추가
from django.dispatch import receiver   # 추가

class Profile(models.Model):
    ...
    
  # 아래 코드 추가
  @receiver(post_save, sender=User)
  def create_user_profile(sender, instance, created, **kwargs):  
      if created:
          Profile.objects.create(user=instance)

  @receiver(post_save, sender=User)
  def save_user_profile(sender, instance, **kwargs):  
      instance.profile.save()
```

~~생소한 코드가 많이 나와서 당황스럽나요?! 지금은 다 이해되지 않아도 괜찮아요!!~~

지금은 그저 User가 post 요청으로 생성될 때 어떤 신호를 보내게 되고, 이 신호를 Profile이 받아서 해당 user를 참조하는 Profile 객체를 생성하는 쿼리가 실행된다는 정도만 이해하셔도 충분합니다. :)

### 코드 파헤치기


Django는 **signal dispatcher**를 내장하고 있습니다. Signal은 어떤 일이 일어날 때, 프레임워크 내에 다른 곳에 있는 친구에게 이 *일이 수행되었다는 신호를 보내는 역할*을 합니다. 

즉, 관련된 특정한 *sender*가 *reciever*들에게 어떤 종류의 행위가 수행되었음을 알릴 수 있도록 해줍니다. 프로젝트 곳곳의 코드들이 하나의 사건과 관련되어있는 경우 유용하게 쓸 수 있겠죠?

[Django Signal 파헤치기](https://docs.djangoproject.com/en/2.2/topics/signals/)

- `@receiver(post_save, sender=User)` 

바로 아래 정의된 함수가 **User의 save()가 호출될 때마다 그 직후에** 호출되도록 해줍니다. 

[직역] 이 부분은 신호를 받는 부분(`reciever`)이다. 누가 보낸 건가(`sender`)? `User`가. 언제 수행되는가? `User`가 save된 다음에(`post_save`). 

- `create_user_profile`

어떤 `User` 객체에 대해 `save()`가 실행되었을 때 함수가 호출되는데, 이 때 이 객체가 생성된 것일 수도, 수정된 것일 수도 있습니다. 따라서 `if`문에서는 생성된 경우인지 확인해주고, 맞다면 그 객체를 `user`로 하는 `Profile` 객체를 생성합니다.

- `save_user_profile`

`save()`가 실행된 `User` 객체에 대응되는 `profile`을 저장해줍니다.
</details>


Django는 **signal dispatcher**를 내장하고 있습니다. Signal은 어떤 일이 일어날 때, 프레임워크 내에 다른 곳에 있는 친구에게 이 *일이 수행되었다는 신호를 보내는 역할*을 합니다. 

즉, 관련된 특정한 *sender*가 *reciever*들에게 어떤 종류의 행위가 수행되었음을 알릴 수 있도록 해줍니다. 프로젝트 곳곳의 코드들이 하나의 사건과 관련되어있는 경우 유용하게 쓸 수 있겠죠?

[Django Signal 파헤치기](https://docs.djangoproject.com/en/2.2/topics/signals/)

- `@receiver(post_save, sender=User)` 

바로 아래 정의된 함수가 **User의 save()가 호출될 때마다 그 직후에** 호출되도록 해줍니다. 

[직역] 이 부분은 신호를 받는 부분(`reciever`)이다. 누가 보낸 건가(`sender`)? `User`가. 언제 수행되는가? `User`가 save된 다음에(`post_save`). 

- `create_user_profile`

어떤 `User` 객체에 대해 `save()`가 실행되었을 때 함수가 호출되는데, 이 때 이 객체가 생성된 것일 수도, 수정된 것일 수도 있습니다. 따라서 `if`문에서는 생성된 경우인지 확인해주고, 맞다면 그 객체를 `user`로 하는 `Profile` 객체를 생성합니다.

- `save_user_profile`

`save()`가 실행된 `User` 객체에 대응되는 `profile`을 저장해줍니다.

<br>

이제 다시 한번 migration을 해주고 shell을 켜서 자동으로 저장되는지 확인해봅시다.

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py shell

from django.contrib.auth.models import User 
from accounts.models import Profile

user007 = User.objects.create_user("james", "js@js.com", "00700")
user.profile
```

<br>



### Profile 데이터 갖고 놀기 (퀴즈)

먼저 이미 존재하는 `user1`, `user2`, `user3`, `superuser1`에 대응하는 `Profile` 객체를 만들어줍시다.

```bash
from accounts.models import Profile
from django.contrib.auth.models import User

user1 = User.objects.get(id=1)
user2 = User.objects.get(id=2)
user3 = User.objects.get(id=3)
superuser1 = User.objects.get(id=4)

profile1 = Profile.objects.create(user=user1, college="서울대학교", major="자유전공학부")
profile2 = Profile.objects.create(user=user2, college="낙성대학교", major="자유전공학부")
profile3 = Profile.objects.create(user=user3, college="서울대학교", major="건설환경공학부")
profile4 = Profile.objects.create(user=superuser1, college="낙성대학교", major="건설환경공학부")
```

`OneToOneField` 덕분에 우리는 `User` 객체에서도 `.profile`을 이용하여 `profile`에 접근할 수 있다고 했었죠!

```bash
user1.profile
```

`user1`의 전공을 알고 싶다면?

```bash
user1.profile.major
```

<br>



`filter()`를 사용하면 특정한 모델 객체들 중 어떤 조건을 만족하는 객체들만 골라서 QuerySet으로 가져올 수 있습니다.

전공이 자유전공학부인 `profile`들을 데려오고 싶다면?

```bash
Profile.objects.filter(major="자유전공학부")
```

<br>



반대로 `exclude()`를 사용하면 특정한 모델 객체들 중 어떤 조건을 만족하는 객체들을 제외한 나머지 객체들을 QuerySet으로 가져올 수 있습니다.

전공이 기계공학부가 아닌 `profile`들을 데려오고 싶다면?

```bash
Profile.objects.exclude(major="기계공학부")
```

<br>



서울대학교에 재학중인 `user`들을 데려오고 싶다면? 

```bash
User.objects.filter(profile__college='서울대학교')
```

<br>


**퀴즈1)** superuser인 `user`들을 데려오고 싶다면?

```bash
User.objects.filter(is_superuser=True)
```

<br>



**퀴즈2)** 학교는 서울대학교이고, 전공은 자유전공학부가 아닌 모든 `user`들을 데려오고 싶다면?

```bash
User.objects.filter(profile__college="서울대학교").exclude(profile__major="자유전공학부")
```

<br>



이제 새로운 `User` 객체를 생성해보고, 이에 대응하는 `Profile` 객체가 **자동으로 생성되는지** 확인해봅시다.

```bash
from django.contrib.auth.models import User

user4 = User.objects.create_user('user4', 'd@d.com', 'user4444')
profile4 = user4.profile
profile4.college = "워털루대학교"
user4.profile.major = "컴퓨터공학부"
user4.save()
```

<br>

마지막으로 admin 페이지에서 `Profile`의 관리도 가능하도록 등록해줍시다.

```python
# admin.py
from django.contrib import admin
from .models import Feed, Profile   # 추가

admin.site.register(Feed)
admin.site.register(Profile)   # 추가
```

<br>

<details>
  <summary>User model을 커스터마이징하는 다른 방법 알아보기</summary><br>
  Profile 모델을 만드는 방법 이외에도, 상황에 따라 다음과 같은 방법들을 사용할 수 있어요.<br>
  <ol>
    <li><strong>Proxy Model을 이용한 확장</strong><br>
    <blockquote>
      <i>Proxy Model이란?</i> 이미 존재하는 모델을 그대로 받아들이면서 새로운 기능을 추가하는 상속의 한 가지 방법이다. <a href="https://docs.djangoproject.com/en/2.2/topics/db/models/#model-inheritance">장고 모델 상속의 세 가지 방법</a>
    </blockquote>
  데이터베이스에 새로운 column, 테이블 등을 전혀 만들지 않고(추가 정보를 저장할 필요가 없을 때) 기존 모델의 동작을 변경하는 데 사용합니다.<br>
    <li><strong>AbstractBaseUser를 이용한 확장</strong><br>
    User 모델과 별개의 완전히 새로운 모델을 만듭니다. 인증 과정에서 특별한 요구사항이 있는 경우에 사용합니다. 프로젝트 초기에 완료하는 게 좋습니다.
    </li>
    <li><strong>AbstractUser를 이용한 확장</strong><br></li>
    위의 방법과 유사하지만, 인증 과정에서 특별한 요구사항이 없을 때 사용합니다.
  </ol>
  <a href="https://simpleisbetterthancomplex.com/tutorial/2016/07/22/how-to-extend-django-user-model.html">User Model 확장 파헤치기</a><br><br>
</details>


<details>
  <summary>User의 field를 필수로 지정하기</summary><br>
  <strong>누군가의 질문</strong><br>
  <i>동영상에 있는 회원가입 예제에서는 User안에 username이랑 password만으로 사용자가 생성되던데, 다른 것도 필수요소로 지정할 수 있나요?(이메일주소 등)</i><br><br>
  <strong>답변</strong><br>
  위에서 배웠듯이, 엄밀하게는 username field만 필수입니다.<br>
  model 수준에서 다른 field를 필수로 지정하려면, 위의 <i>User model 커스터마이징하기</i>에서 3번 방법을 사용할 수 있습니다.<br>  
  개발자가 아닌, 사이트 사용자가 회원가입 등의 과정에서 field를 누락하지 않도록 하는 방법은 조금 이따 만들어볼 회원가입 template에서도 충분히 가능합니다. (html input에 required attribute 추가)
</details>


<br>



여기까지 하고 잠시 git commit을 하고 다시 달려보아요~!

```bash
git add .
git commit -m "3-User_model-seminar"
```

<br>



# 회원가입 실습!

## 회원가입

회원가입을 만들어보겠습니다. 사용자에게 회원가입을 하는 방법을 알려줘야겠죠. feedpage/templates/base.html에 회원가입 버튼을 넣어봅시다.

```html
<!-- feedpage/templates/base.html -->
...
<header>
    <a href="{% url 'signup' %}">회원가입</a>
    Snulion Feeds
</header>
...
```

회원가입을 눌렀을 때 어떤 함수를 찾아가야하는지 알려줍시다!

```python
# seminar/urls.py
urlpatterns = [
    ...
    path('accounts/', include('accounts.urls')), #추가
]
```

accounts 폴더에 urls.py 파일을 만들어줍니다.

```python
# accounts/urls.py
from django.conf.urls import include
from django.urls import path
from accounts import views

urlpatterns = [
    path('signup/', views.signup, name='signup'),
]
```

`urls.py`에서 알려준 곳에서는 해당 함수를 찾을 수 있어야겠죠.

```python
# accounts/views.py
from django.shortcuts import render

def signup(request):
		return render(request, 'accounts/signup.html')

```

signup 함수가 `signup.html`을 render하는군요!

feedpage앱에서 했던것과 마찬가지로, accounts폴더에 templates폴더를 만들고, 그 안에 accounts 폴더를 만든 후 그 안에 signup.html파일을 생성합니다.

```html
<!-- accounts/templates/accounts/signup.html -->
<h1> Sign Up! </h1>

<form method="POST" action="{%url 'signup'%}">
    {% csrf_token %}
    사용자 이름:
    <br>
    <input name="username" type="text" value="">
    <br>
    <br>
    비밀번호:
    <br>
    <input name="password1" type="password" value="">
    <br>
    <br>
    비밀번호 확인:
    <br>
    <input name="password2" type="password" value="">
    <br>
    <br>
    <input type="submit" value="Sign Up!">
</form>
```

`signup.html`에 간단한 form을 만들어 보았습니다. 이름과 비밀번호, 확인 비밀번호를 입력하는 창이 있고 제출 버튼이 있습니다. 강의에서도 들으셨겠지만 {% csrf_token %}은 보안을 위해 적어줍니다. (난수를 발생시켜 세션에 저장된 난수와 요청의 난수가 일치 여부를 통해 다른 사이트의 요청인지 검증하는 방법입니다 - 지금은 중요하지 않아요!) 여기서 method는 POST로 지정해주었습니다.

```python
# accounts/views.py
from django.shortcuts import render
from django.contrib.auth.models import User
from django.contrib import auth
from django.shortcuts import redirect

def signup(request):
    if request.method  == 'POST':
        if request.POST['password1'] == request.POST['password2']:
            user = User.objects.create_user(username=request.POST['username'], password=request.POST['password1'])
            auth.login(request, user)
            return redirect('/feeds')
    return render(request, 'accounts/signup.html')
```

폼을 제출하는 버튼을 누르면 다시 signup 함수로 돌아오는 것을 알 수 있습니다. 이번에는 회원가입 화면으로 돌아가면 안되겠죠! method가 POST일 때의 logic을 짜줍니다. 로그인이 되면 다시 feeds 페이지로, 잘못 입력했다면 회원가입 페이지에 머물게 됩니다.

<br>



## 로그인

User를 만들었으니 로그인을 해봅시다!

로그인은 보통 로그인 버튼을 누르게 되면 시작되죠.

```html
<!-- feedpage/templates/base.html -->
<header>
    <div style="text-align: right;">
        {% if user.is_authenticated %}
             {{ user.get_username }}님, 안녕하세요
             <a href="{% url 'logout'%}?next={{request.path}}">로그아웃</a>
        {% else %}
             <a href="{% url 'signup' %}">회원가입</a>
             <a href="{% url 'login'%}?next={{request.path}}">로그인</a>
        {% endif %}
    </div>
    Snulion Feeds
</header>
```

이제는 로그인 링크를 눌렀을 때 어떤 함수를 찾아가야하는지 알려줄 친구가 필요할 것입니다.


```python
# accounts/urls.py
from django.conf.urls import include
from django.urls import path
from accounts import views

urlpatterns = [
    path('signup/', views.signup, name='signup'),
    path('login/', views.login, name='login'),
    path('logout/', views.logout, name='logout'),
]
```

`urls.py`에서 알려준 곳에서는 해당 함수들을 찾을 수 있어야합니다.

```python
# accounts/views.py
from django.shortcuts import render
...
def login(request):
    return render(request, 'accounts/login.html')

def logout(request):
    return render(request, 'accounts/logout.html')
```

login 함수가 `login.html`을 render하는군요!
그럼 accounts/templates/accounts/에 login.html 파일을 만들어봅시다.

```html
<!-- accounts/templates/accounts/login.html -->
<h1>로그인</h1>
<form method="post" action="{% url 'login' %}">
    {% csrf_token %}
    <p>
	사용자 이름:
        <input type="text" name="username" value="">
  	</p>
  	<p>
        비밀번호:
	<input type="password" name="password" value="">
  	</p>
    <input type="submit" value="로그인" />
</form>
```



### 직접 해보기 

`login.html`에 간단한 form을 만들어 보았습니다. 이름과 비밀번호를 입력하는 창이 있고 제출 버튼이 있습니다.
폼을 제출하는 버튼을 누르면 다시 login 함수로 돌아오는 것을 알 수 있습니다. 

이번에는 login 화면으로 돌아가면 안되겠죠! method가 POST일 때의 logic을 짜줍니다. 

``` python
# accounts/views.py
from django.shortcuts import render
from django.contrib.auth.models import User
from django.contrib import auth
from django.shortcuts import redirect
...
def login(request):
    # 로직 구현
    # ...
    # ...
    # ...
    
    return render(request, 'accounts/login.html')
...
```



모두들 잘 구현해보셨나요? 로그인이 되면 다시 feeds 페이지로, 정보가 틀리다면 로그인 페이지에 머물게 됩니다.

이렇게 로그인을 구현해봤습니다. 정석적인 방법이지만 사실 장고는 편리한 기능들을 이미 가지고 있습니다. 

이제부터는 장고의 기능들을 활용하여 로그인/로그아웃을 구현해봅시다~

장고는 로그인/로그아웃을 위해 기본적인 url들을 제공합니다.

```python
# seminar/urls.py
# Add Django site authentication urls (for login, logout, password management)
...
import feedpage.views
import accounts.views
urlpatterns += [
...
    path('accounts/', include('django.contrib.auth.urls')),
    path('accounts/signup/', accounts.views.signup, name='signup'),
]
```

회원가입은 기존의 방법대로 놔두기 위해 따로 써주었습니다. 이제 우리가 작성했던 `urls.py`는 삭제해도 괜찮습니다. 

이렇게 바꾼 뒤 `http://localhost:8000/accounts/login/`에 접속해보면 놀랍게도 page not found(404 error) 가 아닌

```
TemplateDoesNotExist at /accounts/login/
registration/login.html
```

가 뜨는 것을 확인할 수 있습니다. 또한 여기서 이 url은 `registration/login.html` 이라는 template을 찾고 있다는 것 또한 알 수 있죠.
어떤 url들이 추가되었는지는
`http://localhost:8000/accounts/` (accounts 뒤에 아무거나 붙여도 무방)에 접속해보면

```
admin/
feeds/
[name='index']
accounts/ login/ [name='login']
accounts/ logout/ [name='logout']
accounts/ password_change/ [name='password_change']
accounts/ password_change/done/ [name='password_change_done']
accounts/ password_reset/ [name='password_reset']
accounts/ password_reset/done/ [name='password_reset_done']
accounts/ reset/<uidb64>/<token>/ [name='password_reset_confirm']
accounts/ reset/done/ [name='password_reset_complete']
```

이렇게 추가된 url들의 목록을 확인할 수 있습니다.

그럼 `http://localhost:8000/accounts/login/`가 **요구하는 template**을 만들어봅시다!
accounts폴더 안의 templates 안에 registration 폴더를 만들고 accounts 폴더의 `login.html`을 registration 으로 옯기면 아까 만들어두었던 template으로 연결되는 것을 확인할 수 있습니다. 기존의 `login.html`은 이렇게 되어있죠.

```html
<!-- login.html -->
<h1>로그인</h1>
<form method="post" action="{% url 'login' %}">
    {% csrf_token %}
    <p>
	사용자 이름:
        <input type="text" name="username" value="">
  	</p>
  	<p>
        비밀번호:
	<input type="password" name="password" value="">
  	</p>
    <input type="submit" value="로그인" />
</form>
```

장고는 생각보다 많은 것을 제공해줍니다. 여기에서도 `form`을 다 일일이 작성하지 않고 `django.contrib.auth.forms`에서 기본적으로 제공하는 form을 사용할 수도 있죠.

```html
<!-- login.html -->
<h1>로그인</h1>
<form method="post" action="{% url 'login' %}">
    {% csrf_token %}
    {{ form.as_p }}
    <input type="submit" value="로그인" />
</form>
```

여기서 `form`안에 AuthenticationForm이 저절로 담겨오는 것입니다.
`.as_p`하면 `<p>`안에 각 field label과 input들을 예쁘게 넣어줄 수 있게 해줍니다. (개발자 도구로 확인 가능)

로그인이 완료되면 index 페이지로 가도록 설정해줍시다.

```python
# snulion8th/settings.py
# Redirect to home URL after login (Default redirects to /accounts/profile/)
LOGIN_REDIRECT_URL = "/feeds/"
```

아까 작성해두었던 `accounts/views.py`의 login과 logout 함수는 적용이 안되고 있으니 지워버려도 상관 없습니다. 그런데도 만들어둔 유저로 로그인해보면 알아서 authenticate한 후 login 이 됩니다.

[무슨 일이 일어났지](https://blog.hannal.com/2015/06/start_with_django_webframework_08/)  

<br>



## 로그아웃

같은 방법으로 계속 진행해봅시다. 로그아웃된 페이지 `/accounts/logout/`에 들어가면 admin이 로그아웃한 페이지가 나옵니다.  이걸 overriding하려면 templates/registration에 `logout.html`을 생성하면 됩니다.

```html
<!-- logout.html -->
<p>로그아웃되었습니다.</p>
<a href="{% url 'login' %}">다시 로그인하기</a>
```

원래라면 로그아웃하는 함수를 `views.py`에 짜주는 등의 수고를 해야 하겠지만, 장고의 내장 기능을 활용하면 지금처럼 바로 로그인과 로그아웃이 구현되는 것을 볼 수 있습니다.

이제 로그인/로그아웃 뒤에 어떤 화면을 보여줄지 지정해봅시다.

```html
<!-- base.html -->
...
<header>
    <div style="text-align: right;">
        {% if user.is_authenticated %}
             {{ user.get_username }}님, 안녕하세요
             <a href="{% url 'logout'%}?next={{request.path}}">로그아웃</a>
        {% else %}
             <a href="{% url 'signup' %}">회원가입</a>
             <a href="{% url 'login'%}?next={{request.path}}">로그인</a>
        {% endif %}
    </div>
    Snulion Feeds
</header>
...
```

`next`는 유저가 어떤 페이지에 접근했는데, 다른 페이지로 리다이렉트 되었을 때 url에 등장합니다.
GET방식에서 ?title=제목&body=내용 처럼 url을 이용했던 정보통신이라고 보시면 될 것 같습니다.
우리는 login이 완료되면 원래 있던 페이지로 돌아오는 것을 원합니다. 다시 돌아오기 위해 `next` parameter에 돌아올 곳을 넘겨주는 것입니다. (`@login_required`을 사용하면 이는 자동으로 설정됩니다)
이 `next` parameter을 로그인 페이지에서 받아오므로 여기서 다시 form을 제출할 때 쏴주려면

```html
<!-- login.html -->
...
    {{ form.as_p }}
    <input type="hidden" name="next" value="{{next}}" />  # 추가
    <input type="submit" value="로그인" />
...
```

위와 같이 작성하면 login 후에는 원래 머물고 있던 페이지로 돌아오겠군요!

<br>



# HTTP method

request를 보낼 때 항상, url과 method를 함께 보내주는 것을 보았습니다 (default는 GET). HTTP method에는 8가지 종류가 있는데 통신의 방법이 각자 다르고 주로 사용되는 상황이 있습니다. (Ex> DELETE는 삭제할 때 사용)

| HTTP Method |    요약    |                             설명                             |
| :---------: | :--------: | :----------------------------------------------------------: |
|   **GET**   |    줘라    | url에 정보를 담아 보내게 되는데, 데이터를 보낼 때 권장되는 방법은 아님<br />(URL뒤에 ?가 생기면서 파라미터들이 붙는데 이를 쿼리스트링이라 함) |
|  **POST**   | 만들어달라 | POST는 데이터가 숨겨져서(body안) 보내진다. 많은 양의 데이터를 보내는 데에 적합 |
|   **PUT**   |  바꿔달라  | POST와 유사한 구조를 가진다. 전체 교체, 자원내 모든 필드영역 필요 |
| **DELETE**  |  지워달라  |                    지정한 리소스를 삭제함                    |
|  **PATCH**  |  바꿔달라  |             부분 교체, 자원내 일부 필드영역 필요             |

이 정도가 자주 쓰이는데 최소 요약 정도는 숙지하고 있는 것을 추천합니다. :—)

<br>



# Session/Cookie, Token

회원가입을 진행하면서 인증의 절차를 경험해 보았습니다. 우리가 어떤 절차를 통해 인증을 하고 있는지 간략하게 알아보겠습니다. 
로그인이 되어있는 상태로 개발자도구 > Application > Cookies 를 들어가보면 sessionid라는 친구가 있는 것을 알 수 있습니다.

![](https://scontent-icn1-1.xx.fbcdn.net/v/t1.15752-9/s2048x2048/56564577_407332440050708_6600554591450824704_n.png?_nc_cat=102&_nc_ht=scontent-icn1-1.xx&oh=bad1cdb66b5c163b99938deca98e274b&oe=5D4CDDC2)

이 친구를 지워볼까요? 지운 뒤에 새로고침을 하면 분명 로그아웃을 한 적이 없는데 로그아웃이 된 것을 확인할 수 있습니다. 기묘합니다. 이는 우리의 프로젝트가 이 세션아이디 쿠키로 인증 여부를 판단하기 때문입니다.

가장 많이 사용되고 있는 인증 방식에는 Session/Cookie 방식과 JWT(JSON Web Token)을 사용하는 방식이 있습니다.

### Session/Cookie

Session/Cookie 방식은 사용자의 정보를 서버(의 세션저장소)에 세션이라고 불리는 사용자의 정보를 저장합니다. 그리고 클라이언트에게는 Session ID를 발급합니다. 클라이언트는 이 정보를 쿠키에 저장합니다. 이제 매 요청마다 이 Session ID를 함께 보내게 되는데 ID가 일치하면 서버에서 사용자를 인식하고 정보를 주게 됩니다. 주요한 정보가 다 서버쪽에 남을 수 있다는 것이 큰 장점입니다.

![](https://t1.daumcdn.net/cfile/tistory/994BEA345B53368401)

<br>



## 토큰(JWT)

JWT를 사용하는 방식에서는 서버에 정보를 저장하지 않습니다. 사용자에게 Access Token이라는 것을 발급하는데 사용자는 매 요청마다 이 토큰을 헤더(요청의 한 영역)에 담아 보냅니다. 서버는 이 토큰을 해독한 뒤 검증이 완료되면 응답을 보내줍니다. 서버에 정보가 저장되지 않기 때문에 서버를 확장하는 데에 강점을 가집니다.

![](https://t1.daumcdn.net/cfile/tistory/995EC2345B53368912)
<br>

***

# 과제

1. 지금 `User` 객체가 생길 때마다 `Profile` 객체도 생성되고 있지만, 우리 페이지에서 눈으로 확인할 수는 없는 상태입니다. 사용자가 **회원가입 페이지에서** 기존에 입력하던 정보에 더해 학교와 전공을 입력할 수 있게 하고, 이렇게 입력된 정보가 회원가입 후 생성된 `User` 객체에 대응되는 `Profile` 객체에 저장되도록 구현해주세요. 그 후 아래와 같이 페이지 header에 사용자의 학교와 전공 정보도 보이게 해주세요. 
   ![image](https://user-images.githubusercontent.com/37107740/55684262-2999a100-5984-11e9-8879-a4bfd5c30886.png)

  

2. `Profile` 모델에 `college`, `major` 외에도 생년월일, SNS 주소 등 자유롭게 원하는 field를 추가해보세요. 

3. 프리세미나 때 배운 html/css 실력으로 자신의 Feedpage를 멋지게 꾸며보세요. 1학기 세미나 종료 후 투표를 통해 가장 멋진 페이지로 선발되신 분에게는 상품과 함께 시상을 하도록 하겠습니다~ 
(장고는 css, js 와 같은 static 파일들을 사용하려면 추가적인 경로 설정을 해주어야 합니다. 자세한 내용은 다른 세미나에서 설명할 예정이지만 우선적으로 css파일을 연동하여 사용하고 싶은 경우 아래 설정방식을 참고해주세요~!)


#### static file 설정하는 방법 

``` python
# seminar/settings.py

# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/3.0/howto/static-files/

STATIC_URL = '/static/'
STATIC_ROOT =  os.path.join(BASE_DIR, 'static') # 추가
STATICFILES_DIRS = (
	os.path.join(BASE_DIR, 'seminar', 'static'),
) # 추가
```



``` python
# seminar/urls.py
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    # ... the rest of your URLconf goes here ...
] + static(settings.STATIC_URL, document_root=settings.STATIC_ROOT) # 추가
```

위 와 같이 설정해 주시고 각 앱에서 templates를 폴더를 따로 만든 것처럼

static 폴더를 만들고 하위폴더로 namespace 역할을 하는 앱의 이름으로된 폴더를 하나 더 만듭니다.

feedpage앱의 경우 feedpage/static/feedpage/ 가 되겠죠?

그 안에 style.css 파일을 생성합니다.



이번엔 style.css 파일을 django-html에 import 하는 법을 보겠습니다.

``` html
    ...

    <head>
        <meta charset="utf-8">
        <title>snulion</title>
        {% load static %} <!-- 추가 --> 
        <link rel="stylesheet" href="{% static 'feedpage/style.css' %}"> <!-- 추가 --> 
    </head>
    ...

```

html의 head 부분에 static 을 import 하겠다는 선언과 동시에 link를 통해 css 파일이 있는 것을 맵핑해줍니다. 이제 css file 안에 자유롭게 css 속성을 부여할 수 있습니다.



## 도전과제

도전과제는 심화과제까지 마친 분들을 위해 제안드리는 챌린지입니다! ~~운영진의 도움을 기대하지 마시고~~ 구글과 함께 코딩의 세계에 빠져보세요~!

1. 내 정보 수정 페이지를 구현해보세요.
2. 2주차에 배운 `Faker`를 이용하여 `User` 객체와, 이에 대응하는 `Profile` 객체를 seed로 자동생성할 수 있는 코드를 짜보세요. (`Profile`의 `college`와 `major`에도 `Faker`가 생성한 데이터가 저장되게 해보세요!)

✓ Faker 에 대한 내용은 지난 주 위키내용의 [시드 데이터를 일일이 만들기 귀찮다면?](https://github.com/hyesoo5115/snulion8th/wiki/%EC%9E%A5%EA%B3%A0-%EC%84%B8%EB%AF%B8%EB%82%98-1%EC%A3%BC%EC%B0%A8-:-%EC%9E%A5%EA%B3%A0-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0,-MTV,-CRUD-(%EC%86%A1%EC%A7%80%EC%9D%80,-%EC%9D%B4%EC%9E%AC%EC%9D%80,-%EA%B9%80%EB%AF%BC%EA%B8%B0)#faker%EC%82%AC%EC%9A%A9) 부분을 참고해주세요!

***


