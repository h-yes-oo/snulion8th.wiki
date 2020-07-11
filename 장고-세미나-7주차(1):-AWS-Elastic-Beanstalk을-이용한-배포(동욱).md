# Deployment

### 1. Elastic Beanstalk(EB)?

EB는 포괄적인 웹 애플리케이션(우리가 만든 django app이 하나의 예) 관리를 도와주는 AWS의 서비스입니다. 

AWS의 EB를 이용하면 압축해서 올리는 방식으로 쉽고 빠르게 배포할 수 있습니다! 

다양한 언어 및 프레임워크 지원합니다. (python-django, ruby-rails ...)

용량 프로비저닝, 로드 밸런싱, 자동 조정 웹 애플리케이션 상태 모니터링에 이르는 배포 작업을 자동으로 처리합니다.

용량 프로비저닝(서버의 메모리, cpu, 용량을 쉽게 변경)

로드 밸런싱(사용자의 요청을 여러 서버로 분산함)

자동 조정(사용하는 프레임워크에 마이너 버전 업데이트가 있을때 자동으로 업데이트함)

웹 애플리케이션 상태 모니터링(서버가 에러가 났는지 정상적으로 돌고 있는지 실시간으로 확인)

### 2. 배포 준비하기

1) 최상위 seminar 폴더로 이동합니다.

2) `requirments.txt` 만들기 (pip freeze > requirements.txt로 만들 수 있는데, 장고 버전만 빼고 아래의 내용과 같으니 복붙하셔도됩니다

```python
asgiref==3.2.10
certifi==2020.6.20
chardet==3.0.4
defusedxml==0.6.0
Django==3.0.3
django-allauth==0.42.0
django-sass-processor==0.8
fake-factory==9999.9.9
Faker==4.1.1
idna==2.10
oauthlib==3.1.0
Pillow==7.2.0
python-dateutil==2.8.1
python3-openid==3.2.0
pytz==2020.1
requests==2.24.0
requests-oauthlib==1.3.0
six==1.15.0
sqlparse==0.3.1
text-unidecode==1.3
urllib3==1.25.9
```

3) `.ebextensions` 폴더를 만들고, 그 안에  `django.config` 파일 만들어서 아래의 내용 추가합니다. (seminar 폴더의 wsgi.py에서 application을 찾습니다)

```yaml
option_settings:
   aws:elasticbeanstalk:container:python:
     WSGIPath: seminar.wsgi:application
```

4) 2~3에서 만든 파일들은 EB가 프로젝트가 의존하고 있는 라이브러리를 설치하고, 장고로 만든 서비스를 찾아 외부와 연결해줍니다.

5) mac finder를 통해 seminar 폴더로 들어갑니다. (두번째 아니고 첫번째 seminar 입니다.)

6) shift + cmd + . 을 눌러서 .ebextensions 폴더가 보이도록 합니다.

5) seminar 폴더 안의 내용을 드래그해서 압축합니다. (폴더 안의 내용이 아니라 폴더를 압축할 경우 seminar.wsgi:application을 찾을 수 없다는 로그와 함께 502에러가 발생하니 주의해주세요)

### 3. EB를 이용해서 django 배포하기

1) AWS 웹사이트로 이동해서 로그인 후 elastic beanstalk을 검색 또는 아래의 링크로 이동합니다.

[AWS EB](https://ap-northeast-2.console.aws.amazon.com/elasticbeanstalk)

2) 오른쪽 위에 지역이 서울인지 확인 (EB는 지역마다 서버가 다르기 때문에, 한국이 아닐 경우 접속이 매우 느릴 수 있음)

3) 새 애플리케이션 생성 버튼 클릭

4) 애플리케이션 이름 넣기 (ex snulion-django)

5) 새환경 생성 클릭 > 웹서버환경 선택

8) 플랫폼 브랜치 **Python3.7 선택**

9) 플랫폼 버전 **django 3.0.3** 선택

10) 애플리케이션 코드 탭에서 코드업로드 클릭 후 파일선택으로 이전에 만든 압축파일을 넣습니다.

11) 애플리케이션 생성 클릭

12) 환경 생성이 완료되면, EB 도메인으로 접근가능합니다. elasticbeanstalk.com으로 끝나는 주소가 생성됩니다.

애플리케이션은 큰 범주로 생각하고 환경은 작동하는 서비스 단위라고 생각하면 됩니다. 예를 들면 애플리케이션 이름을 instagram, 환경이름을 production, staging, test로 부여합니다.

### 4. DisallowedHost 문제 해결

3의 과정으로 배포를 한후, 주어진 주소(elasticbeanstalk.com으로 끝나는 주소)로 접근을 하면 에러를 발견하게 됩니다. 보안상의 이유로 장고가 외부로 노출 될때(localhost가 아닐때) allowed_host를 명시해주지 않으면 위와 같이 에러가 발생합니다.

seminar/settings.py의 파일에서 ALLOWED_HOSTS를 찾아서 아래와 같이 EB의 주소를 입력해줍시다. (배포된 EB의 주소는 당연하게도 사람마다 다릅니다. 그대로 복사하면 안됩니다.)

```python
ALLOWED_HOSTS = [
  'test.eba-witghm72.ap-northeast-2.elasticbeanstalk.com'
]
```

수정한 후, 다시 압축해서 배포해주면 됩니다.

EB > 환경 > 3에서 생성한 환경의 이름 클릭 > 업로드 및 배포 > 파일 선택 후 배포 클릭

배포를 기다려봅니다. 잘 배포가 된것 같은데, 좀 이상한점이 있습니다!

### 5. CSS, JS 파일이 로드가 안되는 문제 해결하기

4의 문제를 해결후 도메인으로 접속해서 개발자도구를 켜보면 css파일과 js파일에 대해 모두 404에러를 확인 할 수 있습니다. 우리가 배포한 EB 환경은 css, js 파일을 따로 접속자에게 제공하고 있지 않기 때문입니다. 

최상위 seminar 폴더로 이동합니다. `python manage.py collectstatic` 을 입력해서 정적파일을 static 폴더에 모아줍니다. 그 후 압축해서 다시 배포해줍니다.

(collectstatic 명령어가 static 폴더를 찾을 수없다라는 말로 에러가 발생할 수 있는데, settings.py에서 STATICFILES_DIRS = (os.path.join(BASE_DIR, 'seminar','static'),)를 지워주면 해결할 수 있습니다)

static 파일들은 명령어 한줄로 생성할 수 있고, 우리가 작업할때 이 파일을 직접 수정하는게 아니기 때문에, gitignore에 넣어주는게 좋습니다.

### 6. 개발환경(localhost)과 배포환경(EB) 분리하기

지금 로컬 프로젝트를 돌려보면, disallowd host 문제가 발생합니다. localhost가 ALLOWED_HOSTS에 없기 때문입니다. 그렇다면 이 주소를 추가해도 좋을까요? localhost를 배포 환경에 추가하는 것은 뭔가 보안상에 문제가 있어보입니다. 따라서 배포환경과 개발환경일 때의 ALLOWED_HOSTS를 다른 값을 사용하도록 구현하면 됩니다. 

이를 위해 "환경변수"를 사용합니다. 환경변수는 소프트웨어(여기서는 장고)에 있는 변수가 아니고, OS에 있는 변수를 의미합니다. mac terminal에서 printenv를 입력하면 mac os가 가지고 있는 환경변수를 출력할 수 있습니다.

1) `settings.py` 수정하기

```python
# 1. SECRET_KEY를 변경합니다. 첫번째 인자는 env 이름이고 두번째 인자는 기본값입니다.
SECRET_KEY = os.environ.get('SECRET_KEY', "test_secret_key")

# 2. ALLOWED_HOSTS를 변경합니다. (주소,주소 형식으로 넣을 예정입니다)
ALLOWED_HOSTS = os.getenv('ALLOWED_HOSTS', 'localhost').split(',')

# 3. DEBUG 모드는 프로덕션에서는 꺼야합니다. (환경변수는 모두 문자열이므로 'True', False'로 받습니다.)
DEBUG = os.getenv('DEBUG', 'True') == 'True'
```

2) EB test환경 > 구성 > 소프트웨어 편집 > 환경속성 > SECRET_KEY는 기존에 복잡한 비밀키 또는 아무 값을 넣고, ALLOWED_HOSTS에는 EB의 주소를, DEBUG는 아직 쓸일이 많기 때문에 True로 만들어주세요. > 적용하기 클릭

3) 압축 후 배포합니다.

### 7. 데이터베이스 연결하기 RDS

지금 우리의 database는 db.sqlite3 파일로 관리되고 있습니다. 서버가 다운되거나, 이 파일을 분실할 경우 우리의 데이터는 몽땅 사라지게 됩니다. 이런 위험에서 벗어나기 위해서는, 데이터베이스를 서버로 부터 분리합니다. AWS의 RDS를 사용하면 어렵지 않게 데이터베이스를 만들 수 있습니다.

**RDS 만들기**

1) EB의 test 환경 > 구성 > 데이터베이스로 이동합니다.

2) 엔진 mysql, 버전 8.0.19(최신) 선택

3) 사용자이름/비밀번호 적기

4) 보존 삭제 선택 (실제 서비스를 배포할 때는 스냅샷 생성을 선택하는게 좋습니다.) 

5) 가용성 낮음 선택

6) 적용하기 버튼 클릭

7) RDS 생성에는 시간이 조금 소요됩니다. 

**DB 연결하기**

1) requirements.txt에 mysqlclient 추가하기

```python
mysqlclient==2.0.1 
```

2) settings.py 수정하기. databases 변수를 아래와 같이 변경해줍니다. (EB에서 RDS를 만들면 DB 정보를 환경변수로 만들어 줍니다)

```python
def get_db():
     try:
         return {
            'default': {
                'ENGINE': 'django.db.backends.mysql',
                'NAME': os.environ['RDS_DB_NAME'],
                'USER': os.environ['RDS_USERNAME'],
                'PASSWORD': os.environ['RDS_PASSWORD'],
                'HOST': os.environ['RDS_HOSTNAME'],
                'PORT': os.environ['RDS_PORT'],
            }
         }
     except:
         return {
             'default': {
                 'ENGINE': 'django.db.backends.sqlite3',
                 'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
             }
         }

 DATABASES = get_db()
```

3) .ebextensions/packages.config 생성하기 (mysql과 연결할 때 필요한 패키지를 설치합니다. mysql-devel은 eb에서 설치 오류가 있어 marinadb를 대신 사용합니다.)

```python
packages:
   yum:
     python3-devel: []
     mariadb-devel: []
```

4) .ebextensions/task_lists.config 생성하기 

아래와 같이 작성할 경우 서버로 배포할때마다 static 파일을 생성하고, migrate를 진행합니다.

새로 생성한 mysql에는 한번도 마이그레이션 한적 없기 때문에 해주어야합니다! 

02_migrate의 leader_only는 서버가 여러대일 때 하나의 서버에서만 마이그레이션을 실행하도록 하는 옵션입니다.

아래와같이 작성하면 css파일을 수정후 배포 할때 collectstatic을 입력하지 않아도 배포할때마다 서버에서 해당 커맨드를 입력해줍니다. (따라서 로컬의 static 폴더는 이제 지워도됩니다)

```yaml
container_commands:
  01_static:
    command: "source $(find /var/app/venv/ -name activate) && python manage.py collectstatic --noinput"
  02_migrate:
    command: "source $(find /var/app/venv/ -name activate) && python manage.py migrate --noinput"
    leader_only: true
option_settings:
  aws:elasticbeanstalk:application:environment:
    DJANGO_SETTINGS_MODULE: seminar.settings
```

5) 압축 후 배포합니다.

### 8. 배포 요약

**배포 준비하기**

1) requirments.txt (by pip freeze > requiremnts.txt, django 버전 3.0.3에 맞추기)

2) .ebextensions/django.config

3) .ebextensions/task_lists.config

4) .ebextensions/packages.config

5) settings.py 수정하기(DEBUG, ALLOWED_HOSTS, SECRET_KEY, DATABASES)

6) 압축하기 

**EB에 배포하기**

1) 애플리케이션 생성하기

2) python 3.7, django 3.0.3을 선택하고, 소스코드 올리기

3) EB 구성 > 소프트웨어 > 환경속성 추가하기(DEBUG, ALLOWED_HOSTS, SECRET_KEY)

**데이터 베이스 연결하기**

4) EB 구성 > 데이터베이스 편집 > mysql 8버전중 최신버전으로 생성

### 9. 보너스! 압축해서 올리는 것조차 귀찮다!(Continuous Delivery)

github actions을 사용하면, 특정 브랜치에 커밋이 생성될 때마다 명령어를 실행할 수 있습니다!


**배포 권한을 갖는 IAM 유저 만들기**

1) AWS IAM 페이지로 이동합니다. (IAM은 사용자의 권한의 일부를 가지는 유저를 만들어 주는 서비스입니다.)

2) 왼쪽 메뉴에서 사용자를 선택합니다.

3) 사용자 추가를 누릅니다.

4) 사용자 이름을 넣습니다. (ex insta_deployer)

5) 이 사용자는 아이디/비밀번호로 접근할 계정이 아니기 때문에, 프로그래밍 액세스 방식만 체크합니다. 

6) "다음 권한"을 클릭 후 기존정책직접연결을 클릭합니다.

7) "elasticbeanstalkfullaccess"를 검색 후 체크합니다.

8) "다음 태그", "다음 검토", "사용자 만들기"를 클릭합니다.

9) csv파일을 다운 받거나, 비밀 액세스키 표시를 눌러 값을 확인합니다.


**github actions 설정하기**

1) 본인의 snulion github repo로 이동합니다.

2) actions를 클릭합니다.

3) set up a workflow yourself를 클릭합니다.

4) 파일이름을 main.yml에서 deploy.yml로 변경합니다. (이름은 자유)

5) 아래의 내용을 복사 붙여넣기 후 저장합니다. (application_name과 environment_name은 본인의 것에 맞게 수정해주세요)

```yaml
name: Deploy master
on:
  push:
    branches:
    - master
    
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    
    - name: Checkout source code
      uses: actions/checkout@v1

    - name: Generate deployment package
      run: (cd seminar && zip -r ../deploy.zip .)
    
    - name: Declare variables
      id: vars
      shell: bash
      run: |
        echo "GITHUB_SHA: ${GITHUB_SHA}"
        echo "::set-output name=sha::$(git rev-parse --short HEAD)"
      
    - name: Deploy to EB
      uses: einaregilsson/beanstalk-deploy@v10
      with:
        aws_access_key: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws_secret_key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        application_name: instagram
        environment_name: Instagram-test
        region: ap-northeast-2
        version_label: ${{ steps.vars.outputs.sha }}
        deployment_package: deploy.zip
```

6) repo의 settings 메뉴를 클릭 후 secret을 클릭합니다.

7) new secret를 눌러 AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY에 위에서 만든 iam 유저의 키로 넣고 생성합니다.

8) 새로운 커밋을 만들면, 위 스크립트가 실행되고 eb에 배포됩니다.

### Reference

[Django 애플리케이션을 Elastic Beanstalk에 배포](https://docs.aws.amazon.com/ko_kr/elasticbeanstalk/latest/dg/create-deploy-python-django.html)

[파이썬에서 환경 변수 읽어오기 (os.environ)](https://www.daleseo.com/python-os-environ/)

[Amazon RDS DB 인스턴스를 Python 애플리케이션 환경에 추가](https://docs.aws.amazon.com/ko_kr/elasticbeanstalk/latest/dg/create-deploy-python-rds.html#python-rds-connect)

[mysqlclient installation error in AWS Elastic Beanstalk](https://stackoverflow.com/questions/62111066/mysqlclient-installation-error-in-aws-elastic-beanstalk)

[Deploying Django + Python 3 + PostgreSQL to AWS Elastic Beanstalk - Real Python](https://realpython.com/deploying-a-django-app-and-postgresql-to-aws-elastic-beanstalk/)

[Deploy a Django 3.0 Application with Celery to AWS EB](https://igonato.com/django-3-celery-aws-elastic-beanstalk/)

[Deploy to Beanstalk using GitHub Actions](https://medium.com/commutatus/deploy-to-beanstalk-using-github-actions-20c03e094bf9)
