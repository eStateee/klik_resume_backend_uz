# Бэкенд Klik Resume — Узбекистан

Клон [klik_resume_backend](https://github.com/eStateee/klik_resume_backend) для платформы klik-platform.uz.
Отличия от исходного:
- часовой пояс `Asia/Tashkent` (переменная `DJANGO_TIME_ZONE`);
- группы синхронизируются только по филиалам, заведённым в базе (в исходном — по зашитому списку 1–4), поэтому филиал CRM, которого нет в админке, на платформу не попадает.

Изменения из исходного репозитория подтягиваются так: `git fetch upstream && git merge upstream/master`.

### Авторизация через PowerShell
```powershell
Invoke-RestMethod -Uri http://localhost:8000/api/auth/login/ -Method POST -Headers @{"Content-Type"="application/json"} -Body '{"phone_number": "375447123218"}'

docker compose down -v # -v удаление и очистка БД!!!!!
docker compose down # Просто остановить 
docker compose up -d --build
docker compose exec backend python manage.py createsuperuser # суперюзер
docker compose exec backend python manage.py migrate_from_sqlite
docker compose exec backend python manage.py sync_locations
docker compose exec backend python manage.py sync_tutors
docker compose exec backend python manage.py sync_groups
docker compose exec backend python manage.py sync_students
docker compose exec backend python manage.py reset_resume_statuses # Сброс статуса резюме 
docker compose exec backend python manage.py sync_groups_remove
docker compose exec backend python manage.py sync_students_remove
