1. 프로젝트 생성
- django-admin startproject mysite
> mysite/mysite 구조가 싫으면 
>> mkdir mysite, cd mysite, django-admin startproject config .

2.실행
- python manager. runserver

3. app 추가
- django-admin startapp pybo

4.장고 앱 migrate
- python manage.py migrate

5. 테이블 생성 추가
- python manage.py makemigrations
- python manage.py sqlmigrate pybo 0001

6. migrate
- python manage.py migrate

7. 모델 사용
- python manage.py shell

>>> from pybo.models import Question, Answer
>>> from django.utils import timezone
>>> q = Question(subject='pybo가 무엇인가요?', content='pybo에 대해서 알고 싶습니다.', create_date=timezone.now())
>>> q.save()


8. index.html 연결
from django.contrib import admin
from django.urls import path, include
from django.views.generic import TemplateView

# templates 폴더 밑 index.html 위치
urlpatterns = [
    path("admin/", admin.site.urls), 
    path("pybo/", include("pybo.urls")),
    path("", TemplateView.as_view(template_name="index.html")),
    ]
    
    


9. publicPath /static 추가 하려면
vue.config.js 

module.exports = {
  publicPath: '/static/', // 정적 파일에 추가할 정적 접두사
};


10. static 파일 설정 setting.py

STATIC_URL = "static/"
STATICFILES_DIRS = [BASE_DIR.joinpath('static')]




frontend - resizable drawer

https://codepen.io/oze4/pen/mojrZM?editors=1010
