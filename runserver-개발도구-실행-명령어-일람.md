## 주의사항
GIT 프로젝트 폴더 기준으로 터미널이 열렸을 때는 전체 코드가 동작하지 않습니다.

******
### django 프로젝트 폴더 기준으로 터미널이 열렸을 때, (파이썬 환경변수가 등록되어 있을 때)

- python manage.py makemigrations
- python manage.py migrate
- python manage.py runserver


### django 프로젝트 폴더 기준으로 터미널이 열렸을 때, (파이썬 환경변수가 등록되어 있지 않을 때)

- <<python.exe 절대경로>> manage.py makemigrations
- <<python.exe 절대경로>> manage.py migrate
- <<python.exe 절대경로>> manage.py runserver

<br>

******
콘솔에 순차적으로 한 줄씩 입력하시면 됩니다.

