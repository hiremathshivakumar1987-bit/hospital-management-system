# 医院管理系统

基于 Django 和 MySQL 的医院管理系统。管理员管理科室、医生、患者和药品，患者可以注册、挂号和查询就诊记录，医生可以接诊和记录医嘱。详细功能见 [功能说明](功能说明.txt)。

## 本地运行

1. 准备 MySQL 8.0，创建空数据库 `hospital2`，将 [schema.sql](schema.sql) 导入该数据库。该文件建立项目所用的六张业务表。
2. 在项目目录创建并激活 Python 虚拟环境，再运行 `python -m pip install -r requirements.txt`。压缩包注明使用 Python 3.7。
3. 设置环境变量 `DJANGO_SECRET_KEY` 和 `HOSPITAL_DB_PASSWORD`。可按需设置 `HOSPITAL_DB_NAME`（默认 `hospital2`）、`HOSPITAL_DB_HOST`（默认 `127.0.0.1`）、`HOSPITAL_DB_PORT`（默认 `3306`）和 `HOSPITAL_DB_USER`（默认 `root`）。
4. 运行 `python manage.py migrate` 初始化 Django 自带的表，然后运行 `python manage.py runserver`，打开 [登录页](http://127.0.0.1:8000/login/)。
5. 患者可在登录页注册。使用管理员和医生功能前，需要在本地数据库建立相应账号和科室数据。
