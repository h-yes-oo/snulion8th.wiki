## 정적 파일 관리
### static 파일
> 파일은 크게 static file과 dynamic file로 나눌 수 있습니다. Static 파일은 `정적 파일`이라고 부르기도 하며, 미리 서버에 저장되어 있는 파일을 의미합니다. dynamic file은 `동적 파일`이라고 부르기도 하며, 서버에 있던 정보가 가공되어 제공되는 파일을 의미합니다. 
>
> 여기서 정적 파일은 다시 두 가지로 나뉘게 됩니다. 미리 서버에 저장되어 있는 파일 중 개발자가 미리 등록한 파일을 `static`이라고 하며, 서비스의 사용자들이 등록하는 파일을 `media`이라고 합니다. 따라서 우리가 배우는 `정적 파일`은 미리 서버에 저장되어 있는 파일 중 개발자가 미리 등록한 파일이라고 생각하시면 됩니다!

`snulion7th/settings.py`를 살펴봅시다. 끝 부분에 이런 코드를 추가해 주세요. 
```python
...
# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/2.1/howto/static-files/

STATIC_URL = '/static/'
STATIC_ROOT =  os.path.join(BASE_DIR, 'static') # 추가
STATICFILES_DIRS = (
	os.path.join(BASE_DIR, 'feedpage', 'static'),
) # 추가
...
```
이 코드는 마치 `/templates` 폴더처럼 각 앱마다 static 파일들을 담아 놓을 폴더의 이름을 정해 주는 것입니다. 

이제 `/feedpage` 앱 폴더 바로 아래에 `/static`이라는 폴더를 만들어 줍시다. 그리고 그 아래에 다시 `/feedpage`라는 이름을 가진 폴더를 만들어 줍시다. (템플릿 파일을 만들 때와 같은 이유입니다!)

그리고 우리 프로젝트의 첫 css 파일을 만들어 봅시다. 방금 만든 `/feedpage` 폴더 안에 `style.css` 파일을 만들어 줍니다. 피드 페이지의 배경 색이 바뀌는지 실험해 봅시다. 
```css
/* ./feedpage/static/feedpage/style.css */
body  {
	background-color:  lightgray;
}
```
만든 css 파일을 html 코드에 연결해 줍시다.  코드 두 줄만 추가해 주면 됩니다. 
```django
<!-- ./feedpage/templates/base.html -->
{% load  staticfiles %} <!-- 파일 맨 상단에 추가 -->

<!DOCTYPE html>
<html>
  <head>
    <meta  charset="utf-8">
    <title>snulion</title>
    <link  rel="stylesheet"  href="{% static 'feedpage/style.css' %}" /> <!-- 추가 -->
  </head>
  ...
```
이제 서버를 켜서 배경 색이 바뀐 것을 확인해 봅시다! 혹시 이미 서버를 켜 두셨다면, 서버를 껐다 다시 켜 주셔야 변경 사항이 반영됩니다. 

배경 색을 바꿔 봅시다. 색깔 이름은 [여기](https://www.w3schools.com/cssref/css_colors.asp)를 참고하실 수도 있고, RGB 컬러를 사용할 수도 있습니다. 

새로고침을 해서 새롭게 바뀐 배경 색을 확인해 봅시다. 혹시 새로고침을 해도 변경사항이 적용되지 않았다면, 브라우저 캐시를 지우고 새로고침을 해보세요.
(크롬의 개발자 모드가 켜진 상태에서 새로고침 버튼 우클릭 > `캐시 비우기 및 강력 새로고침`)

### media 파일
> **media 파일이란?** 사용자가 업로드하는 파일입니다. 구글 드라이브에서 `새로 만들기` > `파일 업로드`를 누르면 나오는 창을 통해서 업로드 하는 경우에 해당합니다. 우리가 저런 창을 띄우는 것은 의외로 어렵지 않습니다! 이미 알고 있는 html tag를 활용하면 간단히 구현할 수 있습니다.

![image](https://user-images.githubusercontent.com/37106318/57562999-77feed00-73d3-11e9-9a78-672c6cfa8afc.png)

피드를 만들 때 이미지를 업로드할 수 있게 코드를 수정해 봅시다. 
```python
# ./snulion7th/settings.py
...
MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```
`Feed` 모델에 `photo` 필드를 추가해 줍시다. 
```python
# ./feedpage/models.py
...
photo = models.ImageField(blank=True, upload_to='feed_photos')
...
```
그 다음에는 저장된 미디어 파일들을 제공해 주는 url들을 추가해 줍니다. 
```
<!-- ./snilion7th/urls.py 특정 앱 안의 urls.py에 넣지 마세요! -->
...python
from django.conf import settings # 추가
from django.conf.urls.static import static # 추가
...
urlpatterns +=  static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```
Django `ImageField`를 사용하기 위해서는, `pillow`라는 파이썬 모듈을 설치해 주셔야 합니다. 반드시 여러분이 Django 개발을 할 때 사용하는 가상환경 내에서 설치해 주세요! 
```cmd
> pip install pillow
```
모델을 수정했으면 해 줘야 하는 일이 있죠! 
1. 루트 경로에 있는 `db.sqlite3`파일을 삭제한다. 

2. 터미널에 아래 명령어 두 줄을 입력한다. 
```cmd
> python manage.py makemigrations
> python manage.py migrate
```
그리고 다시 프론트엔드로 돌아와서, 새 피드를 만들 때 이미지 추가가 가능하게 만들어 줍니다. 
```django
<!-- ./feedpage/templates/feedpage/new.html -->
...
<form enctype="multipart/form-data"
  ...
  <input name="photo" type="file" />
  ...
```
view에서 이미지 파일은 텍스트와 다르게 `FILES`로 받습니다. 
```python
# ./feedpage/views.py
...
# Create your views here.

def  index(request):
	if request.method ==  'GET': # index
		feeds =  Feed.objects.all()
		return  render(request, 'feedpage/index.html', {'feeds': feeds})
	elif request.method ==  'POST': # create
		title = request.POST['title']
		content = request.POST['content']
		photo =  request.FILES.get('photo', False) # 추가
		Feed.objects.create(
			title=title,
			content=content,
			author=request.user,
			photo=photo # 추가
		)
		return  redirect('/feeds')
... 
```
저장한 이미지를 웹사이트에서 보여 줍시다. 
```django
<!-- ./feedpage/templates/feedpage/show.html -->
...
{% if  feed.photo %}
  <img  src="{{ feed.photo.url }}"  alt="">
{% endif %}
...
```